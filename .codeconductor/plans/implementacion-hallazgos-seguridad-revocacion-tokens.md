# Plan: hallazgos de seguridad en auth + revocación de tokens

## Question

Planificar la implementación de los 12 hallazgos de la auditoría de
autenticación y seguridad de usuarios (H1–H5, M1–M7), con diseño detallado
de la revocación segura de tokens JWT.

Origen: auditoría del turno anterior sobre `AuthController` → `AuthService` →
`JwtService` → `JwtAuthenticationFilter`, gestión de usuarios, `SecurityConfig`,
CORS, validaciones y configuración por entorno.

## What the code does today

Autenticación y JWT:

- `src/main/kotlin/.../features/auth/AuthController.kt` expone `POST /api/v1/auth/login`
  (público). Valida `LoginRequest` con Bean Validation y retorna `LoginResponse(token)`.
- `src/main/kotlin/.../features/auth/AuthService.kt` busca por email exacto,
  verifica `isActive` y compara BCrypt. Falla con `InvalidCredentialsException`
  (mensaje genérico, 401). No deja logs.
- `src/main/kotlin/.../config/security/JwtService.kt` emite JWT HS256 con
  `subject=email`, claim `roles`, issuer `springboot-course`, TTL 15 min.
  Sin `jti`, sin claim de versión, sin refresh tokens. `parseAuthentication`
  retorna `Authentication?` y traga `JwtException`/`IllegalArgumentException`
  con `null`.
- `src/main/kotlin/.../config/security/JwtAuthenticationFilter.kt` confía solo
  en la firma: no consulta BD, no revalida `isActive` ni rol. Un usuario
  desactivado o con rol cambiado conserva un token válido hasta 15 min.
- `src/main/kotlin/.../config/security/JwtProperties.kt` exige secreto ≥ 256 bits
  desde `JWT_SECRET` (entorno). `application-test.yaml` usa secreto fijo de test.
- No existe logout, denylist, ni endpoint de refresh/rotación.

Autorización y usuarios:

- `src/main/kotlin/.../config/security/SecurityConfig.kt`: `POST /auth/login` y
  `POST /users` públicos; `GET /users/{id}` solo `authenticated()` (sin control
  a nivel de objeto); `GET /users` y `PUT/DELETE /users/**` solo admin;
  `/actuator/**` solo `ROLE_ADMIN`. `@EnableMethodSecurity` activo pero sin
  ningún `@PreAuthorize` en el código. Sin `.cors()` en la cadena y sin
  security headers.
- `src/main/kotlin/.../features/users/UserController.kt` fuerza `UserRole.GUEST`
  en registro (el cliente no elige rol).
- `src/main/kotlin/.../features/users/PasswordEncoder.kt` usa `BCryptPasswordEncoder()`
  con cost default 10.
- `src/main/kotlin/.../features/users/valueobjects/Password.kt`: regex `.{8,}`
  sin máximo (bcrypt trunca a 72 bytes en silencio).
- `src/main/kotlin/.../features/users/dto/CreateUserRequest.kt`: password solo
  con `@Pattern`, sin `@NotBlank` ni `@Size(max=72)`.
- `src/main/kotlin/.../features/auth/dto/LoginRequest.kt`: password sin `@Size`.
- `src/main/kotlin/.../features/users/valueobjects/Email.kt`: sin normalización
  a minúsculas; `UserJpaRepository.findByEmail` es match exacto.
- `DuplicateEmailException` incluye el email y mapea a 409 (permite enumerar
  cuentas; el email llega a logs y Sentry).

CORS, errores e infra:

- `src/main/kotlin/.../config/WebConfig.kt` + `CorsConstants` (en
  `common/constants/AppConstants.kt`): orígenes localhost, métodos amplios,
  `allowedHeaders = listOf("*")` con `allowCredentials = true`.
- `GlobalExceptionHandler` mapea `InvalidCredentialsException` a 401 genérico.
- `docker-compose.yml`: solo Postgres + app. Sin Redis. `build.gradle.kts` sin
  dependencias de caché, rate limiting ni Redis (solo mención residual de
  `spring.data.redis` en `application-migration.yaml`).
- Migraciones: `V3__Add_Users_Table.sql` (`password_hash varchar(60)`,
  `is_active boolean`, sin `token_version`); `V4__Add_Roles_Authorities.sql`
  (tablas roles/authorities existentes pero el runtime usa el enum `UserRole`).

## Decision already in the code

- JWT stateless HS256, TTL 15 min, issuer verificado, secreto por entorno.
- BCrypt para hashes; `varchar(60)` es compatible con cost 12 (el hash sigue
  ocupando 60 caracteres).
- Registro público con rol fijo `GUEST`; administración de usuarios solo admin.
- Actuator restringido a `ROLE_ADMIN`, Swagger desactivado en prod,
  `open-in-view: false`, Flyway `validate` en prod.
- Respuestas de error genéricas en login (no distingue email inexistente).

## Assumptions

- Se mantiene JWT stateless como mecanismo principal; no se migra a sesiones
  de servidor ni a OAuth2 externo en este plan.
- Escala de proyecto curso (una app + Postgres): se prefiere no añadir
  infraestructura nueva (sin Redis) salvo que una fase posterior lo justifique.
- `password_hash varchar(60)` no necesita migración para cost 12.
- Los clientes toleran un cambio de contrato JWT (`sub` pasa de email a userId;
  email queda como claim) o se coordinan en la misma entrega.
- Refresh tokens con rotación quedan fuera del alcance mínimo; se dejan como
  fase opcional posterior.

## Suggested change

Sugerencia organizada en 7 paquetes. Cada paquete lista archivos y qué
cambiaría; el orden propuesto es WS0 → WS1 → WS2 → WS4 → WS5 → WS6 → WS3 → WS7
(revocación y autorización primero por riesgo).

### WS0 — Base JWT (prerrequisito de revocación)

Archivos:

- `config/security/JwtService.kt`: emitir `sub=userId`, claims `email`, `roles`,
  `jti` (UUID v4), `v` (token_version del usuario). Añadir `clockSkewSeconds`
  (60 s) al parser. Retornar objeto tipado `ParsedToken(jti, userId, email,
  roles, version, expiresAt)` en vez de solo `Authentication`, para que el
  filtro decida con todos los datos. Corregir M4:
  `claims.get(ROLES_CLAIM, List::class.java) ?: emptyList<Any>()`.
- `features/auth/AuthService.kt`: pasar `user.id`, `user.email`,
  `user.role.allGrantedAuthorities()`, `user.tokenVersion` al generar el token.
- `features/users/User.kt` + `UserEntity.kt` + `UserMapper.kt`:
  nuevo campo `tokenVersion: Long` (default 0) con método `bumpTokenVersion()`.
- `db/migration/V9__Add_Token_Version.sql`:
  `alter table users add column token_version bigint not null default 0;`
- Tests: `JwtServiceTest` (jti único por emisión, claims `v`/`sub`, clock skew,
  token sin `roles` no rompe); `UserTest` (bump incrementa).

### WS1 — Revocación segura de tokens (diseño detallado)

Dos mecanismos complementarios, sin infra nueva:

1. Revocación individual por token (logout): denylist en Postgres.
2. Revocación masiva por usuario (desactivación, cambio de rol, cambio de
   password): `token_version` en `users` comparado con el claim `v`.

DDL — `db/migration/V10__Add_Revoked_Tokens.sql`:

```sql
create table revoked_tokens (
    jti uuid primary key,
    user_id bigint not null references users(id) on delete cascade,
    expires_at timestamptz not null,
    revoked_at timestamptz not null default now(),
    reason varchar(20) not null
);
create index idx_revoked_tokens_expires_at on revoked_tokens(expires_at);
```

Nuevos archivos:

- `features/auth/TokenRevocationPort.kt` (puerto): `isRevoked(jti)`,
  `revoke(jti, userId, expiresAt, reason)`, `purgeExpired(now)`.
- `features/auth/RevokedTokenEntity.kt` + `RevokedTokenJpaRepository.kt`
  (con `deleteByExpiresAtBefore`) + `TokenRevocationAdapter.kt`.
- `features/auth/RevokedTokenCleanupJob.kt`: `@Scheduled(cron = "0 0 3 * * *")`
  que purga expirados. Requiere `@EnableScheduling` (nueva clase
  `config/SchedulingConfig.kt` o anotación en la aplicación).
- `features/auth/LogoutService.kt` + endpoint `POST /api/v1/auth/logout`
  (autenticado) en `AuthController.kt`: revoca el `jti` del token actual con
  `reason=LOGOUT`. Idempotente: revocar dos veces retorna 204 igual.
  Respuesta 204 sin cuerpo.

Flujo del filtro (`JwtAuthenticationFilter.kt` + `JwtService.kt`):

1. Firma + issuer + expiración (como hoy).
2. `TokenRevocationPort.isRevoked(jti)` → si sí, sin autenticación (401).
3. Cargar usuario por id con caché Caffeine (TTL 60 s, máximo 10 000 entradas;
   nueva dependencia `com.github.ben-manes.caffeine:caffeine` +
   `spring-boot-starter-cache` + `config/CacheConfig.kt`).
4. Si usuario inexistente, `isActive=false`, o `tokenVersion != claim v` →
   sin autenticación (401).
5. Si pasa, `UsernamePasswordAuthenticationToken(userId, null, authorities)`
   con `details` = email.

Revocación masiva: `UpdateUserUseCase.deactivate`, futuro cambio de rol y
futuro cambio de password llaman a `bumpTokenVersion()` antes de guardar.
Esto invalida todos los tokens del usuario sin escribir una fila por token.

Propiedades de seguridad del diseño:

- `jti` aleatorio de 122 bits, impredecible; la denylist solo guarda `jti`,
  `user_id`, expiración y motivo (sin PII sensible).
- Cada fila de denylist muere con el token (`expires_at` = `exp` del JWT) más
  purga diaria: tabla acotada a ~15 min de logouts.
- Logout idempotente y respuesta genérica (no revela si el token ya estaba
  revocado).
- Ventana de inconsistencia: 60 s por la caché de usuario + 0 s para logouts
  (la denylist no se cachea, se consulta siempre: es un lookup por PK).
- `SecurityConfig.kt`: `POST /api/v1/auth/logout` → `authenticated()`.

Tests: unitarios del adapter (revocar, consultar, purgar); filtro con token
revocado / usuario inactivo / versión distinta / versión igual; IT de logout
(login → logout → request con el token → 401); IT de deactivate (token viejo
→ 401 tras limpiar caché); IT de purga.

### WS2 — Autorización a nivel de objeto (H2)

- `features/users/UserController.kt#getById`: añadir
  `@PreAuthorize("hasRole('ADMIN') or #id == authentication.principal")`
  (funciona porque WS0 pone `userId` como principal; el `id` del path es `Long`
  y el principal debe exponerse como `Long`, no `String`).
- Alternativa sin cambiar el principal: chequeo en `GetUserUseCase` comparando
  el email autenticado con el email del usuario cargado. Preferir la primera.
- Tests: `UserRoleAuthorizationTest` (guest lee su propio perfil 200, perfil
  ajeno 403, admin lee cualquiera 200).

### WS3 — Rate limiting en auth (H1)

- Nueva dependencia Bucket4j (`com.bucket4j:bucket4j-spring-boot-starter`)
  o filtro casero con Caffeine. Sugerido: Bucket4j con backend en memoria.
- Nuevo `config/security/RateLimitFilter.kt` (`OncePerRequestFilter`,
  orden antes de `JwtAuthenticationFilter`): aplica a
  `POST /api/v1/auth/login` y `POST /api/v1/users`, 5 req/min por IP,
  respuesta 429 con `Retry-After`.
- Decisión consciente: en memoria pierde estado al reiniciar y no coordina
  réplicas; suficiente para esta escala (ver alternativas rechazadas).
- Tests: IT con 6 logins seguidos → el 6.º es 429; cabecera `Retry-After`.

### WS4 — Contraseñas, email y timing (H4, H5, M6, M7)

- `features/users/PasswordEncoder.kt`: `BCryptPasswordEncoder(12)`.
- `dto/CreateUserRequest.kt`: añadir `@field:NotBlank` y
  `@field:Size(min = 8, max = 72)` al password; lo mismo en
  `features/auth/dto/LoginRequest.kt` (`@Size(max = 72)` para frenar DoS).
- `valueobjects/Password.kt`: regex `.{8,}` → `.{8,72}`.
- `features/users/CreateUserService.kt` + `AuthService.kt`: normalizar
  `email.lowercase()` antes de persistir/buscar. Migración de datos opcional
  para minúsculas existentes (o `update users set email = lower(email)` en V9).
- `AuthService.kt`: hash dummy BCrypt constante cuando el usuario no existe,
  para igualar tiempos (M7). Mantener el mensaje 401 genérico.
- Tests: coste del hash usado; rechazo de password de 73+ caracteres;
  registro `User@x.com` + login `user@x.com` funciona; igualdad de tiempos
  (test laxo o solo revisión de código).

### WS5 — CORS y security headers (M1, M2)

- `SecurityConfig.kt`: añadir `.cors {}` con bean `CorsConfigurationSource`
  (allowlist `Authorization`, `Content-Type`; sin `*`) y
  `.headers { frameOptions(deny); contentTypeOptions; hsts; referrerPolicy;
  contentSecurityPolicy("default-src 'self'") }`. Ajustar CSP si Swagger UI
  en dev la necesita (o perfil distinto por entorno).
- `WebConfig.kt`/`CorsConstants`: alinear orígenes con el bean de seguridad
  o eliminar uno de los dos para no duplicar configuración.
- Tests: IT que verifica presencia de headers en una respuesta; preflight
  `OPTIONS` con origen permitido/no permitido.

### WS6 — Logging de eventos de seguridad (M3)

- `AuthService.kt`: `INFO` en login exitoso (`userId`, sin email completo);
  `WARN` en fallo (email enmascarado `a***@dominio`, IP, sin password/token).
- `JwtAuthenticationEntryPoint` / `JwtAccessDeniedHandler`: `WARN` con path,
  resultado 401/403 y `userId` si hay autenticación parcial.
- `LogoutService`: `INFO` con `userId` y `jti`.
- Regla: nunca passwords, tokens, ni emails completos en prod. Tests: appender
  de memoria o verificación con `OutputCapture`.

### WS7 — Enumeración en registro (M5)

- `DuplicateEmailException`: quitar el email del mensaje; mensaje fijo
  `"Email already registered"` y respuesta 409 genérica sin el email.
- Opcional (decisión abierta): responder 200/201 simulado en duplicados.
  Sugerido: mantener 409 (mejor UX) y documentar el trade-off.
- Tests: registro duplicado no filtra el email en cuerpo ni mensaje.

## Rejected alternatives

- Denylist en Redis: estándar a escala y con TTL nativo, pero introduce un
  servicio nuevo (contenedor, dependencia `spring-boot-starter-data-redis`,
  configuración por entorno) para una tabla que vive ~15 min. Migrar si el
  volumen de logouts o las réplicas lo exigen; el puerto
  `TokenRevocationPort` deja el cambio encapsulado.
- Refresh tokens con rotación stateful: cubre robo de refresh y sesiones
  largas, pero duplica el alcance (emisión, almacenamiento, rotación,
  detección de reúso). Fase posterior opcional, no mínima para revocar.
- Solo TTL corto sin revocación: no cubre logout ni robo dentro de la ventana.
- Revalidación total contra BD por request sin caché: latencia y carga
  innecesarias; la caché de 60 s acota la ventana sin costo por request.
- Rate limiting distribuido (Redis) o en gateway/WAF: correcto en producción
  multi-réplica, sobredimensionado aquí; Bucket4j en memoria + `X-Forwarded-For`
  bien configurado es suficiente.
- Cambio de `sub` email→userId evitado con comparaciones por email: mantiene
  compatibilidad pero deja un identificador mutable como principal y complica
  WS2. Se prefiere el cambio coordinado.

## Open questions

- Tokens legacy sin `jti`/`v`: ¿rechazo inmediato tras el despliegue o periodo
  de gracia? La ventana máxima es 15 min (TTL actual); sugerido rechazo
  inmediato con aviso a clientes.
- ¿El cambio `sub` email→userId rompe algún consumidor externo del JWT?
  Si existe, coordinar la entrega o mantener `email` como claim principal
  de compatibilidad.
- Registro duplicado: ¿mantener 409 genérico (sugerido) o simular 201 para
  eliminar la enumeración por completo?
- Rate limiting en memoria: ¿aceptable perder contadores al reiniciar, o se
  exige persistencia desde el inicio?
- Refresh tokens con rotación: ¿dentro de esta implementación o fase posterior?
  Este plan los deja fuera del mínimo.
- CSP estricta en dev: ¿perfil de headers relajado para Swagger UI local, o
  un solo perfil para todos los entornos?

## If you implement later

Ejecutar `/cc-feature` con el memo
`.codeconductor/plans/implementacion-hallazgos-seguridad-revocacion-tokens.md`
como especificación (WS0+WS1 como primer incremento: base JWT y revocación;
luego WS2–WS7). No iniciar otro comando en paralelo sobre los mismos archivos.

