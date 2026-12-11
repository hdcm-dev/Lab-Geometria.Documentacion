# 08 · Seguridad: identidad, credenciales, acceso firmado y sesión

> **Propósito:** ubicar cada mecanismo de seguridad del producto —quién se autentica, cómo se deriva y verifica la credencial, cómo nace la contraseña provisoria, cómo se emite y se valida el acceso firmado, qué casos de uso de cuentas lo consumen, qué limita los intentos, qué cabeceras salen y cómo sostiene la sesión el front— con su clase, su configuración y su decisión fuente.
> **Fuente primaria:** `src/GeometriaFactory.Infrastructure/Security/`, `src/GeometriaFactory.Application/Accounts/`, `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs`, `src/GeometriaFactory.Api/Composition/SecurityHeaders.cs` y los servicios de sesión de `src/GeometriaFactory.Web/Services/`; como contexto, las ADR, CU y BT citadas. Rutas relativas a la raíz del repo `Lab-Geometria`.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** rutas `/v1/`, traducción de motivos a HTTP, guardia transversal y políticas de `UseRateLimiter` (→ 06); entidad `Account`, `ConditionCode`, invariantes y reglas de negocio (→ 05); columnas y migraciones de la credencial (→ 07); pantallas de ingreso, registro, aprovisionamiento y cambio forzado (→ 09; las cabeceras del front, el reenvío de origen y el guardián 1, que el 09 remite acá, se resumen en 08 §8.2, §9.1 y §10.4); baterías de prueba (→ 11); variables por entorno, imágenes y `.env` del despliegue (→ 12); las ADR como registro (→ 15); las mesas de auditoría (→ 16).

Sin cambios en el dominio entre 5f07b12 (ia-db 4.0) y 9cc8e3a: los 27 archivos indexados son los mismos y con el mismo contenido. Los valores secretos (clave de firma, contraseñas) **no se transcriben**: se nombra la variable y dónde se declara.

---

## §1 Mapa rápido

| Mecanismo | Pieza | Clase / archivo | Decisión / caso de uso |
|---|---|---|---|
| Identidad única: personas, no aplicaciones | Api | sin código propio | `ADR-00009`; `BT-00028` Descartada (ver 08 §2) |
| Derivar y verificar contraseña | Infrastructure | `PasswordDerivation` `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L33-L150` | `CU-06006`, `ADR-06004` |
| Resultado de la verificación | Application | `CredentialCheck` `src/GeometriaFactory.Application/Accounts/CredentialCheck.cs#L18-L32` | `ADR-06004` §2.1 |
| Contraseña provisoria | Infrastructure | `ProvisionalPasswordFactory` `src/GeometriaFactory.Infrastructure/Security/ProvisionalPasswordFactory.cs#L44-L86` | `CU-06007`, `ADR-06005` |
| Emitir y validar el acceso firmado | Infrastructure | `AccessTokenIssuer`, `SigningOptions` `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L22-L104` | `CU-06008`, `ADR-00003`, `BT-00010` |
| Casos de uso de cuentas (seis) | Application | `src/GeometriaFactory.Application/Accounts/*UseCase.cs` | CU-01, 02, 03, 10, 11 de Application (ver 08 §5) |
| Autorregistro por dominios | Application | `RegistrationPolicy` `src/GeometriaFactory.Application/Accounts/RegistrationPolicy.cs#L20-L56` | `ADR-00012`; Mesa-2026-09-14 R-07 |
| Cuota de fallos por cuenta | Api | `CredentialAttemptThrottle` `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs#L52-L179` | `ADR-00011` 1.1 |
| Cabeceras de seguridad de la Api | Api | `SecurityHeaders` `src/GeometriaFactory.Api/Composition/SecurityHeaders.cs#L20-L41` | Mesa-2026-09-15 D-3 sobre R-06 |
| Marca de sesión del navegador | Web | `SessionCookieDefaults`, `SessionClaims` | `ADR-10003` §2 y §7 |
| Testigo del lado del servidor | Web | `SessionTokenStore` `src/GeometriaFactory.Web/Services/SessionTokenStore.cs#L28-L67` | `ADR-10003` §6.1 |
| Fachada de sesión | Web | `SessionState` `src/GeometriaFactory.Web/Services/SessionState.cs#L36-L210` | `ADR-10003` |
| Guardián 1 (aprovisionamiento) | Web | `ProvisioningGateMiddleware`, `ProvisioningStateProbe` | `ADR-10003` §2 (ver 08 §10.4) |
| Guardián 2 (panel) y sesión no restablecible | Web | `PanelSessionGateMiddleware`, `UnrestorableSessionMiddleware` | `ADR-10003` §2, §6.1; `EST-34` |
| Cambio forzado sin repetir el correo | Web | `PendingCredentialChangeStore` `src/GeometriaFactory.Web/Services/PendingCredentialChangeStore.cs#L32-L65` | `ADR-10003` (misma forma) |
| Origen del navegador hacia la Api | Web | `BrowserOriginForwardingHandler` | `ADR-10009` (ver 08 §8.2) |
| Claves de protección de datos | Web | `DataProtectionState` + `src/GeometriaFactory.Web/Program.cs#L62-L105` | apartamiento declarado (ver 08 §11) |

---

## §2 Identidad: la API autentica personas

| Punto | Contenido | Fuente |
|---|---|---|
| Decisión | Toda aplicación obtiene el acceso canjeando credenciales de una persona; no hay claves de API ni `client_credentials`; dos identidades (administrador y usuario) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00009-La-Api-Autentica-Personas-No-Aplicaciones.md#L31-L36` |
| Lo que no cambia | El riesgo `R-02` (tramo front→API en claro si es HTTP plano) sigue aceptado; los puntos fuera de la guardia «siguen siendo cuatro» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00009-La-Api-Autentica-Personas-No-Aplicaciones.md#L40-L40` |
| Estado | Aceptado desde 2026-09-12, por decisión del PO | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00009-La-Api-Autentica-Personas-No-Aplicaciones.md#L42-L44` |
| Consecuencia | `BT-00028` (API key / `client_credentials`), **Descartada**, etapa `k` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/tareas-tecnicas/BT-00028-Autenticacion-Por-Cliente-Para-Terceros-Api-Key-O-Client-Credentials.md#L6-L11` |
| Ruta del canje | `TokenRoute = "/auth/token"`, publicada bajo el prefijo `/v1` (→ 06) | `src/GeometriaFactory.Api/Endpoints/AuthenticationEndpoints.cs#L33-L33`; `src/GeometriaFactory.Api/Endpoints/ContractRoutePrefix.cs#L42-L42` |

---

## §3 Credenciales

### §3.1 Derivación y verificación (`PasswordDerivation`, Infrastructure CU-06 = `CU-06006`)

| Parámetro | Valor | Fuente |
|---|---|---|
| Función anclada | `PBKDF2-SHA256` (`AnchoredFunction`); elegida por el criterio de `ADR-04` §2: la que provee la plataforma sin dependencia nueva (`Rfc2898DeriveBytes`) frente a Argon2 | `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L17-L36` |
| Iteraciones | `AnchoredIterations = 210_000`, inyectable por constructor (mínimo 1) | `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L38-L54` |
| Configuración | `PasswordDerivation:Iterations`, con `AnchoredIterations` por omisión; singleton | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L196-L197` |
| Sal / derivado | 16 bytes / 32 bytes | `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L45-L46` |
| Forma guardada | `PBKDF2-SHA256$<iteraciones>$<sal base64>$<derivado base64>`: los parámetros viajan con el valor y la verificación los lee de ahí, no de la configuración | `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L26-L31` |
| `Derive(string?)` | Nulo o vacío → `null` (`CONTRASENA_EN_CLARO_AUSENTE`: la cadena vacía no se deriva) | `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L56-L79` |
| `Verify(plaintext, stored)` | Tres desenlaces; valor que no parsea (otra etiqueta, 4 partes, base64) → `Unreadable`; comparación de **tiempo fijo** (`FixedTimeEquals`) | `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L81-L149` |
| Sin registrador | La clase no recibe logger: no se registra contraseña, derivado ni sal | `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L13-L15` |
| `CredentialCheck` | `Matches = 1`, `DoesNotMatch = 2`, `Unreadable = 3` (defecto del almacén; **no** se colapsa con «no coincide») | `src/GeometriaFactory.Application/Accounts/CredentialCheck.cs#L18-L32` |
| Frontera | La capa de aplicación no compara: recibe la comprobación como función y la invoca sobre el derivado que ella recuperó | `src/GeometriaFactory.Application/Accounts/CredentialCheck.cs#L6-L17` |
| Decisión | Parámetros versionados junto al valor; sin valor por defecto silencioso; la cadena vacía no se deriva | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06004-Derivacion-De-Clave-Anclada-Con-Parametros-Versionados.md#L23-L33` |
| CU | `CU-06006` v1.2, Aprobado | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06006-Derivar-La-Contrasena-Y-Verificar-Una-Credencial.md#L6-L7` |

### §3.2 Contraseña provisoria (`ProvisionalPasswordFactory`, Infrastructure CU-07 = `CU-06007`)

| Parámetro | Valor | Fuente |
|---|---|---|
| Longitud | `Length = 12` (derivación de arquitectura; el código dice «elevada al PO en `PA-06`», pero ese punto figura **Cerrado**: ver 08 §14) | `src/GeometriaFactory.Infrastructure/Security/ProvisionalPasswordFactory.cs#L46-L50` |
| Alfabeto | 56 símbolos: letras y dígitos sin `0`/`O`, `1`/`l`/`I` ni signos (el canal declarado es la voz) | `src/GeometriaFactory.Infrastructure/Security/ProvisionalPasswordFactory.cs#L52-L57` |
| `Produce()` | Sin parámetros; `RandomNumberGenerator.GetString` (selección uniforme, sin sesgo de módulo); si la fuente falla → `null` (`FUENTE_DE_ALEATORIEDAD_NO_DISPONIBLE`), sin segundo intento por otro medio | `src/GeometriaFactory.Infrastructure/Security/ProvisionalPasswordFactory.cs#L59-L85` |
| Cinco reglas | Ningún carácter de otra fuente; 12 caracteres; sin fuente no hay valor; se devuelve una vez y no se registra; no recibe el estado de la cuenta | `src/GeometriaFactory.Infrastructure/Security/ProvisionalPasswordFactory.cs#L16-L28` |
| «No se repite» | Lo sostiene la impredecibilidad, no un registro de anteriores (guardarlas exigiría guardarlas en claro) | `src/GeometriaFactory.Infrastructure/Security/ProvisionalPasswordFactory.cs#L35-L39` |
| Dos consumidores, un mecanismo | Habilitación (RN-16) y reseteo: la operación no distingue cuál la invoca | `src/GeometriaFactory.Infrastructure/Security/ProvisionalPasswordFactory.cs#L30-L33` |
| No es puerto | Cruza la frontera como función; los puertos siguen siendo cuatro | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L200-L203` |
| Decisión | `ADR-06005` §2: cinco reglas, longitud y alfabeto como derivación rotulada | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06005-Contrasena-Provisoria-No-Adivinable-Y-Sin-Repetirse.md#L23-L35` |
| CU | `CU-06007` v1.5, Aprobado | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06007-Producir-La-Contrasena-Provisoria-Del-Reseteo.md#L6-L7` |

### §3.3 Códigos de condición de credencial

| Constante | Valor de cable | Origen | Fuente |
|---|---|---|---|
| `InfrastructureConditionCode.UnreadablePasswordHash` | `UNREADABLE_PASSWORD_HASH` | Infrastructure CU-06; se propaga sin colapsar | `src/GeometriaFactory.Application/Accounts/InfrastructureConditionCode.cs#L16-L20` |
| `InfrastructureConditionCode.RandomnessSourceUnavailable` | `RANDOMNESS_SOURCE_UNAVAILABLE` | Infrastructure CU-07 | `src/GeometriaFactory.Application/Accounts/InfrastructureConditionCode.cs#L22-L29` |
| `ApplicationConditionCode.EmailAlreadyRegistered` | `EMAIL_ALREADY_REGISTERED` | CU-01, CU-10, RN-02 | `src/GeometriaFactory.Application/Accounts/ApplicationConditionCode.cs#L14-L15` |
| `ApplicationConditionCode.EmailDomainNotAdmitted` | `EMAIL_DOMAIN_NOT_ADMITTED` | CU-01, `ADR-00012` | `src/GeometriaFactory.Application/Accounts/ApplicationConditionCode.cs#L17-L18` |
| `ApplicationConditionCode.AccountNotFound` | `ACCOUNT_NOT_FOUND` | CU-02, CU-03, CU-11 | `src/GeometriaFactory.Application/Accounts/ApplicationConditionCode.cs#L20-L21` |
| `AdministratorRoleRequired` | `ADMINISTRATOR_ROLE_REQUIRED` | negativa por facultad, no por pertenencia | `src/GeometriaFactory.Application/Accounts/ApplicationConditionCode.cs#L25-L31` |
| `DeletionConfirmationMismatch` | `DELETION_CONFIRMATION_MISMATCH` | CU-02, RN-07 | `src/GeometriaFactory.Application/Accounts/ApplicationConditionCode.cs#L33-L34` |
| `ResetLimitedToStudentAccounts` | `RESET_LIMITED_TO_STUDENT_ACCOUNTS` | CU-11 FA-02, acotamiento de papel | `src/GeometriaFactory.Application/Accounts/ApplicationConditionCode.cs#L36-L41` |
| `RequesterNotDeclared`, `WorkNotFound`, `UnrecognizedRole` | — | códigos de trabajos de la etapa `e` declarados en el mismo catálogo (→ 05) | `src/GeometriaFactory.Application/Accounts/ApplicationConditionCode.cs#L43-L73` |

Los demás motivos (`AccountPending`, `CurrentCredentialNotVerified`, …) son del dominio y no se redeclaran (`src/GeometriaFactory.Application/Accounts/ApplicationConditionCode.cs#L6-L11`) → 05.

---

## §4 Acceso firmado (`AccessTokenIssuer`, Infrastructure CU-08 = `CU-06008`)

| Aspecto | Valor | Fuente |
|---|---|---|
| Algoritmo | HMAC-SHA256 (`SecurityAlgorithms.HmacSha256`) con `JsonWebTokenHandler` | `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L82-L98` |
| Reclamos | `sub` (identificador), `email`, papel (`ClaimTypes.Role`, constante `RoleClaim`) y expiración; ninguno por defecto | `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L11-L25` |
| `Issue(...)` | Devuelve `null` si falta la clave, si el id es vacío, si falta correo o papel, o si la vigencia es < 1 min; `IssuedAt = NotBefore` = instante recibido | `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L66-L99` |
| Clave mínima | `MinimumSigningKeySizeInBytes = 32` (UTF-8); más corta cuenta como **ausente**; «PROPUESTA de la etapa `c`» | `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L35-L49` |
| Validación | `ValidationParameters`: emisor, audiencia, firma y vida; `ClockSkew` 30 s; `NameClaimType = email` | `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L51-L64` |
| Clave de relleno | Sin clave válida, `SecurityKey()` usa un relleno de ceros sólo para construir el objeto; `Issue` ya devolvió `null` antes | `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L101-L103` |
| Sin estado | El emisor no sostiene sesión; la conserva el servidor del front (ver 08 §9) | `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L19-L20` |
| Admisión previa | Una cuenta `Pending`, `Blocked` o con la marca no llega al emisor | `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L16-L17` |

### §4.1 `SigningOptions` y la guardia de arranque

| Llave (sección `AccessToken`) | Omisión | Nota | Fuente |
|---|---|---|---|
| `SigningKey` | vacía = ausente | **Secreto**: se recibe por variable de entorno (`AccessToken__SigningKey`) o archivo montado, fuera del repo y de la imagen; nunca se genera al vuelo | `src/GeometriaFactory.Infrastructure/Security/SigningOptions.cs#L6-L22` |
| `LifetimeInMinutes` | 480 | «ocho horas es la propuesta de la etapa `c`»; sin acceso de refresco | `src/GeometriaFactory.Infrastructure/Security/SigningOptions.cs#L11-L25` |
| `Issuer` / `Audience` | `GeometriaFactory` | — | `src/GeometriaFactory.Infrastructure/Security/SigningOptions.cs#L27-L31` |

| Comportamiento de la composición | Fuente |
|---|---|
| Sin `AccessToken:SigningKey` → `InvalidOperationException` al arrancar; el mensaje nombra la llave y nunca el valor (incidente del despliegue del 2026-08-15) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L165-L185` |
| Clave más corta que 32 bytes → excepción de arranque | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L187-L192` |
| `AddJwtBearer` con `issuer.ValidationParameters` y `MapInboundClaims = false`; el `401` de la guardia no lleva código de contrato | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L232-L243` |
| Dónde se declara la clave: `.env` del proyecto de despliegue, no versionado; `deploy/compose.yaml` no la declara a propósito (→ 12) | `deploy/compose.yaml#L24-L26` |
| Arranque local: `scripts/run-api.sh` se niega si falta la variable (→ 12) | `scripts/run-api.sh#L81-L91` |

Vigencia como criterio: caduca dentro de la sesión de una clase, renovación = reingreso; el número va a configuración porque «ninguna fuente da el número» — `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/tareas-tecnicas/BT-00010-Fijar-La-Vigencia-Del-Acceso-Firmado.md#L24-L26` (Done, etapa `a`: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/tareas-tecnicas/BT-00010-Fijar-La-Vigencia-Del-Acceso-Firmado.md#L6-L11`). `CU-06008` v1.2 Aprobado: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06008-Emitir-El-Acceso-Firmado.md#L6-L7`.

### §4.2 Renovación tras cambiar la contraseña (REF-02)

`ADR-00003` 1.1 §2.5: cambiar la contraseña propia con sesión deja sin efecto todo acceso anterior y emite uno nuevo en la misma respuesta (no es refresco: hubo verificación de la vigente) — `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00003-Credencial-Firmada-Papel-Por-Punto-Y-Guardia-Transversal.md#L31-L31`. El punto emite con el mismo instante con que se selló el cambio, porque la guardia compara por segundos (`src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L325-L338`); la guardia rechaza el acceso con `iat` anterior a `CredentialChangedAt` (`src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L96-L98`) → 06. El front lo adopta con `SessionState.ReplaceAccessToken` (ver 08 §9.3).

---

## §5 Casos de uso de cuentas (`Application/Accounts`)

Los que tocan la credencial reciben los mecanismos sensibles **como funciones** (comprobar, derivar, producir), nunca como puertos; `ConfigureAdministratorUseCase` recibe el valor ya derivado y `RegisterAccountUseCase` no recibe ninguno (crea la cuenta sin credencial). Registrados en `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L205-L217`.

| Caso de uso | CU | Orden de comprobaciones | Rechazos propios | Fuente |
|---|---|---|---|---|
| `ResolveSignInUseCase.ExecuteAsync(email, verify)` | CU-03 (canje) | normaliza → busca → **admisión** (`EvaluateAdmission`) → **credencial** | cuenta inexistente = `ACCOUNT_NOT_FOUND` (afuera igual que contraseña equivocada); `Unreadable` → `UNREADABLE_PASSWORD_HASH`; otro → `CurrentCredentialNotVerified` | `src/GeometriaFactory.Application/Accounts/ResolveSignInUseCase.cs#L40-L78` |
| `RegisterAccountUseCase.ExecuteAsync(email, nombre, apellido)` | CU-01 | **dominio** (R-07) → unicidad → reloj → `Account.Register` sin credencial, `Student`, `Pending` | `EMAIL_DOMAIN_NOT_ADMITTED`, `EMAIL_ALREADY_REGISTERED` | `src/GeometriaFactory.Application/Accounts/RegisterAccountUseCase.cs#L47-L99` |
| `ConfigureAdministratorUseCase.ExecuteAsync(..., passwordHash)` | CU-10 | ¿ya hay administrador? → unicidad → `Account.ConfigureAdministrator` `Enabled`; recibe el valor **ya derivado** | `AdministratorAlreadyConfigured`, `EMAIL_ALREADY_REGISTERED` | `src/GeometriaFactory.Application/Accounts/ConfigureAdministratorUseCase.cs#L58-L108` |
| `ConfigureAdministratorUseCase.IsConfiguredAsync` | CU-10 paso 2 | sólo lectura; la usa el guardián 1 vía `A-17`; no afloja `FA-01` | — | `src/GeometriaFactory.Application/Accounts/ConfigureAdministratorUseCase.cs#L32-L56` |
| `ChangeOwnPasswordUseCase.ExecuteAsync(accountId, …)` | CU-03 FA-03 | con sesión: la cuenta la nombra el acceso | `ACCOUNT_NOT_FOUND` | `src/GeometriaFactory.Application/Accounts/ChangeOwnPasswordUseCase.cs#L36-L61` |
| `ChangeOwnPasswordUseCase.ExecuteWithCurrentCredentialAsync(email, …)` | CU-03 FA-05 | sin sesión (cambio forzado): **credencial primero, marca después** (el tiempo no delata la marca) | sin marca, inexistente o equivocada → mismo motivo hacia afuera | `src/GeometriaFactory.Application/Accounts/ChangeOwnPasswordUseCase.cs#L63-L107` |
| `ChangeOwnPasswordUseCase.ApplyAsync` | regla común | sin derivado → rechazo; verifica; la nueva se **deriva tarde** (no gasta coste en fallos); `ReplaceCredential(..., changedAt)` | `CurrentCredentialNotVerified`, `UNREADABLE_PASSWORD_HASH` | `src/GeometriaFactory.Application/Accounts/ChangeOwnPasswordUseCase.cs#L109-L148` |
| `GovernCommissionAccountsUseCase.ListAsync` | CU-02 (`A-06`) | facultad → listado de `AccountSnapshot` (vacío no es fallo) | `ADMINISTRATOR_ROLE_REQUIRED` | `src/GeometriaFactory.Application/Accounts/GovernCommissionAccountsUseCase.cs#L50-L72` |
| `GovernCommissionAccountsUseCase.ChangeStatusAsync` | CU-02 (`A-07`) | facultad → cuenta → no administrador (INV-08) → provisoria **sólo** si pasa a `Enabled` y no lo estaba → transición | `OperationNotApplicableToAdministratorAccount`, `AccountTransitionNotAllowed` (destino `Pending`) | `src/GeometriaFactory.Application/Accounts/GovernCommissionAccountsUseCase.cs#L74-L181` |
| `GovernCommissionAccountsUseCase.DeleteAsync` | CU-02 FA-02 (`A-08`) | facultad → cuenta → `AdmitDeletion` **antes** de comparar → confirmación sobre correo normalizado | `DELETION_CONFIRMATION_MISMATCH` (no abre unidad de trabajo) | `src/GeometriaFactory.Application/Accounts/GovernCommissionAccountsUseCase.cs#L183-L235` |
| `ResetStudentPasswordUseCase.ExecuteAsync` | CU-11 | facultad → cuenta → papel `Student` → provisoria → `ResetPassword` (marca puesta, situación intacta, RN-15) | `ADMINISTRATOR_ROLE_REQUIRED`, `RESET_LIMITED_TO_STUDENT_ACCOUNTS`, `RANDOMNESS_SOURCE_UNAVAILABLE` | `src/GeometriaFactory.Application/Accounts/ResetStudentPasswordUseCase.cs#L43-L111` |

### §5.1 Tipos de salida (lo que **no** declaran es la regla)

| Tipo | Campos | Regla | Fuente |
|---|---|---|---|
| `AccountIdentity` | `Id`, `Email`, `Role` | sin derivado, marca ni estado | `src/GeometriaFactory.Application/Accounts/AccountIdentity.cs#L5-L17` |
| `AccountSnapshot` | + `FirstName`, `LastName`, `Status`, `MustChangePassword`, `CreatedAt` | 0 campos con la credencial; la marca sí viaja (no es contraseña) | `src/GeometriaFactory.Application/Accounts/AccountSnapshot.cs#L9-L55` |
| `ProvisionalCredentialOutcome` | `Status`, `ProvisionalPassword?`, `MustChangePassword` | un tipo para habilitación y reseteo; el valor en claro viaja **una vez** y es nulo en bloqueo o en habilitar lo ya habilitado | `src/GeometriaFactory.Application/Accounts/ProvisionalCredentialOutcome.cs#L9-L33` |

### §5.2 Decisiones derivadas elevadas al PO (según el propio código)

| Tema | Fuente |
|---|---|
| Producción y derivación como funciones y no como puertos: `Application CU-02` §2 y §9 los enumeran como puertos; se resuelve del lado de las otras dos fuentes | `src/GeometriaFactory.Application/Accounts/GovernCommissionAccountsUseCase.cs#L19-L25` |
| El listado vive en este caso de uso sin contrato propio en Application | `src/GeometriaFactory.Application/Accounts/GovernCommissionAccountsUseCase.cs#L27-L31` |
| Sin sello de modificación de cuenta: el modelo lógico declara que no hay columna | `src/GeometriaFactory.Application/Accounts/GovernCommissionAccountsUseCase.cs#L33-L38` |
| `REQUESTER_NOT_DECLARED` frente a `WORK_WITHOUT_OWNER` | `src/GeometriaFactory.Application/Accounts/ApplicationConditionCode.cs#L52-L58` |
| `403` con motivo ante `Pending`/`Blocked` confirma que el correo existe: precio aceptado por el intake §17.5.P.5 | `src/GeometriaFactory.Application/Accounts/ResolveSignInUseCase.cs#L14-L20` |

---

## §6 Admisión y revocación en cada petición (resumen; detalle → 06)

| Regla | Fuente |
|---|---|
| Orden de `Account.EvaluateAdmission`: `Pending` → `Blocked` → `MustChangePassword` → admisible (→ 05) | `src/GeometriaFactory.Domain/Entities/Account.cs#L470-L476` |
| `ADR-00003` §2: firma/expiración (`401`) → papel → cambio pendiente (`403` con motivo); una sola excepción, el cambio de la propia contraseña | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00003-Credencial-Firmada-Papel-Por-Punto-Y-Guardia-Transversal.md#L25-L29` |
| La guardia lee la admisión del almacén en cada petición y revoca por cambio de credencial | `src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L84-L98` |
| Tubería de la Api: `UseForwardedHeaders` → `UseSecurityHeaders` → `UseRouting` → `UseAuthentication` → `UseRateLimiter` → `UseAuthorization` → `PendingPasswordChangeGuard` | `src/GeometriaFactory.Api/Program.cs#L78-L100` |
| El limitador va entre autenticar y autorizar para que tantear la guardia gaste cuota | `src/GeometriaFactory.Api/Program.cs#L86-L92` |

---

## §7 Autorregistro por dominios admitidos (`RegistrationPolicy`)

| Regla | Fuente |
|---|---|
| Llave `Registration:AdmittedEmailDomains` (`Registration__AdmittedEmailDomains__N`); singleton en la composición | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L211-L214` |
| Con o sin `@` adelante; vacíos ignorados; `HashSet` sin mayúsculas (`OrdinalIgnoreCase`) | `src/GeometriaFactory.Application/Accounts/RegistrationPolicy.cs#L24-L34` |
| Lista vacía = `Unrestricted`; `appsettings.json` la trae vacía y documentada | `src/GeometriaFactory.Application/Accounts/RegistrationPolicy.cs#L36-L45`; `src/GeometriaFactory.Api/appsettings.json#L12-L14` |
| Comparación exacta sobre el dominio tras el último `@`: ni subdominio ni sufijo entran | `src/GeometriaFactory.Application/Accounts/RegistrationPolicy.cs#L47-L55` |
| Se verifica **antes** que la unicidad (no abre enumeración) | `src/GeometriaFactory.Application/Accounts/RegisterAccountUseCase.cs#L55-L61` |
| Decisión: `A-02` se conserva; rechazo `EMAIL_DOMAIN_NOT_ADMITTED` con `400`, el texto no nombra los dominios | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00012-El-Autorregistro-Admite-Los-Dominios-Que-El-Despliegue-Declara.md#L27-L39` |
| Mesa: el mecanismo «no rige hasta que se declare el dominio» (pendiente del PO) | `SDD/Docs/Audit/Mesa-2026-09-14.md#L140-L140` |

---

## §8 Intentos fallidos y límite de tasa

### §8.1 Cuota de fallos por cuenta (`CredentialAttemptThrottle`, `ADR-00011` 1.1)

| Regla | Valor / detalle | Fuente |
|---|---|---|
| Por qué por cuenta | La cuota por origen castigaba a la comisión entera detrás del front o del NAT (`RN-B1`); OWASP *login throttling* | `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs#L13-L20` |
| Partición | Correo escrito normalizado con `EmailIdentity.Normalize`, exista o no la cuenta | `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs#L22-L25` |
| Umbral / ventana | `CredentialFailuresPerAccount = 10` / `CredentialFailureWindowSeconds = 900`, deslizante | `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L265-L273` |
| Ubicación | En el punto (cuerpo ya enlazado, antes de derivar), no en `UseRateLimiter`; cuenta fallos, no peticiones | `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs#L27-L37` |
| `Refusal(email, ctx)` | Consulta sin gastar; agotada → `429`, `Retry-After` = espera hasta que venza el fallo más viejo (acotada a [1, ventana]), sin cuerpo | `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs#L87-L122` |
| `RecordFailure(email)` | Anota hasta el tope; barre lo vencido si hay más de `SweepThreshold = 4096` correos | `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs#L124-L146` |
| `Release(email)` | Libera la cuota: la usa el reseteo del docente (Mesa-2026-09-14 R-03) | `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs#L148-L152`; `src/GeometriaFactory.Api/Endpoints/CommissionAccountEndpoints.cs#L258-L266` |
| Ventana propia | `PartitionedRateLimiter` no permite quitar una partición | `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs#L70-L77` |
| Carrera aceptada | Entre consultar y anotar pasa la concurrencia en vuelo, acotada por el tope por origen | `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs#L39-L45` |
| Canje | Consulta antes de buscar la cuenta y de derivar; todo desenlace no satisfactorio anota un fallo | `src/GeometriaFactory.Api/Endpoints/AuthenticationEndpoints.cs#L66-L93` |
| Forma sin sesión de `A-05` | Misma cuota; sólo cuenta la vigente que no verificó | `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L276-L279`; `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L306-L308` |
| Decisión | 10 fallos / 900 s; topes por origen holgados (600 canjes, 1200 anónimas por minuto, comisión de 300) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00011-El-Canje-Se-Protege-Por-Cuenta-Y-El-Origen-Tolera-Una-Comision.md#L25-L32` |

### §8.2 Políticas de `UseRateLimiter` (sólo referencia; → 06)

Las cuatro opciones `RateLimiting:*` del limitador del contrato (`WindowSeconds`, `PermitsPerPerson`, `PermitsPerAddress`, `CredentialExchangePermitsPerAddress`), sus particiones y sus valores por omisión están en ver 06 §8; `appsettings.json` repite los valores compilados (`src/GeometriaFactory.Api/appsettings.json#L4-L11`).

El origen se resuelve tras `UseForwardedHeaders` con `ForwardedHeaders:KnownNetworks`; la red del ejemplo del código es una dirección del host y no se transcribe (`src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L86-L86`). El front reenvía el origen del navegador (`ADR-10009`, Aprobado 2026-09-14, por R-02 de la mesa del 2026-09-14):

| Regla | Fuente |
|---|---|
| Sólo dentro de una petición HTTP del navegador (ingreso, registro, cambio obligado) agrega `X-Forwarded-For` con la dirección que el front resolvió; en el circuito interactivo no agrega nada (esas llamadas se particionan por persona) | `src/GeometriaFactory.Web/Integration/BrowserOriginForwardingHandler.cs#L14-L22` |
| **Reemplaza** cualquier `X-Forwarded-For` previo: el cliente no elige su partición escribiendo la cabecera | `src/GeometriaFactory.Web/Integration/BrowserOriginForwardingHandler.cs#L45-L51` |
| Sólo cuenta si la Api declara la red del front en `ForwardedHeaders__KnownNetworks`; si no, la ignora | `src/GeometriaFactory.Web/Integration/BrowserOriginForwardingHandler.cs#L24-L26` |
| El front lee sus propias redes conocidas; un CIDR inválido detiene el arranque | `src/GeometriaFactory.Web/Program.cs#L186-L195` |
| Registro en los clientes HTTP hacia la Api | `src/GeometriaFactory.Web/Program.cs#L199-L224` |
| Decisión | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10009-El-Front-Le-Dice-Al-Servicio-De-Datos-De-Donde-Llego-El-Navegador.md#L1-L8` |

---

## §9 Cabeceras, CORS y sesión del front

### §9.1 Cabeceras de seguridad

| Cabecera | Api (`src/GeometriaFactory.Api/Composition/SecurityHeaders.cs#L22-L38`) | Web (`src/GeometriaFactory.Web/Integration/SecurityHeaders.cs#L24-L38`; el 09 la remite acá) |
|---|---|---|
| `X-Content-Type-Options` | `nosniff` | `nosniff` |
| `X-Frame-Options` | `DENY` | `DENY` |
| `Referrer-Policy` | `no-referrer` | `strict-origin-when-cross-origin` |
| `Permissions-Policy` | `camera=(), microphone=(), geolocation=()` | ídem |
| `Content-Security-Policy` | `frame-ancestors 'none'` (el explorador `/documentacion` carga de un CDN) | `frame-ancestors 'none'; base-uri 'self'; form-action 'self'; object-src 'none'` |
| `Strict-Transport-Security` | `max-age=86400`, sólo si `IsHttps`; sin `preload` ni `includeSubDomains` | ídem |

Puestas **en el origen** y no en el borde (el túnel es del PO): `src/GeometriaFactory.Api/Composition/SecurityHeaders.cs#L5-L19`; decisión D-3, elegida 5-0, con CSP `script-src` refutada como deuda: `SDD/Docs/Audit/Mesa-2026-09-15.md#L46-L54`.

### §9.2 CORS

No se configura: no hay `AddCors` ni `UseCors` en `src/` (búsqueda en 9cc8e3a). `BT-00030` v2.0 Done: se declara sólo si aparece un cliente propio JavaScript de navegador desde otro origen — `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/tareas-tecnicas/BT-00030-Declarar-Cors-Condicional-Al-Cliente-Que-Aparezca-D-01.md#L18-L27`.

### §9.3 Sesión del front (`ADR-10003`)

Decisión: la credencial vive del lado del servidor y nunca llega al navegador; el navegador conserva una marca `HttpOnly` que no la transporta — `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10003-Credencial-De-Sesion-En-El-Estado-Del-Circuito.md#L25-L27`; implementación con almacén de alcance de aplicación — `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10003-Credencial-De-Sesion-En-El-Estado-Del-Circuito.md#L80-L88`.

| Pieza | Contenido | Fuente |
|---|---|---|
| Esquema / marca | `gf-session` / `gf.session` (el nombre no delata la tecnología) | `src/GeometriaFactory.Web/Services/SessionCookieDefaults.cs#L19-L29` |
| Atributos | `HttpOnly`; `Secure` siempre fuera de Development (`SameAsRequest` en Development); `SameSite=Strict`; `MaxAge = null`; 8 h deslizante; login, logout y acceso denegado → `/ingreso` | `src/GeometriaFactory.Web/Program.cs#L113-L141` |
| Reclamos de la marca | `gf:session` (opaco), `gf:account`, `gf:email`, `gf:role`; **no hay** declaración para el testigo | `src/GeometriaFactory.Web/Services/SessionClaims.cs#L3-L24` |
| `SessionTokenStore` | `ConcurrentDictionary` en memoria del proceso, singleton: `Keep`, `Find` (null = reciclado), `Contains`, `Discard`, `Clear` (para ejercitar §6.1 en prueba) | `src/GeometriaFactory.Web/Services/SessionTokenStore.cs#L28-L67`; `src/GeometriaFactory.Web/Program.cs#L145-L147` |
| `SessionState` (scoped) | `LoadAsync` (identidad dentro del circuito); `IsOpen` = marca **y** testigo; `IsAdministrator` compara con `"Administrator"` | `src/GeometriaFactory.Web/Services/SessionState.cs#L67-L110`; `src/GeometriaFactory.Web/Program.cs#L200-L200` |
| `OpenAsync(ctx, session)` | id GUID nuevo; **primero** guarda el testigo, **después** escribe la marca | `src/GeometriaFactory.Web/Services/SessionState.cs#L112-L147` |
| `CloseAsync(ctx)` | descarta el testigo y borra la marca, en ese orden | `src/GeometriaFactory.Web/Services/SessionState.cs#L150-L171` |
| `UseAccessToken()` | método (no propiedad) para que no se interpole en el marcado; única salida del testigo | `src/GeometriaFactory.Web/Services/SessionState.cs#L174-L183` |
| `ReplaceAccessToken(token)` | REF-02: sólo sobre una sesión ya abierta | `src/GeometriaFactory.Web/Services/SessionState.cs#L185-L202` |
| Reciclado aceptado | «se acepta que la sesión se pierda cuando el proceso del hosting recicla» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10003-Credencial-De-Sesion-En-El-Estado-Del-Circuito.md#L64-L66` |

---

## §10 Guardianes del encaminamiento y cambio pendiente en el front

`ADR-10003` §2 declara cuatro guardianes (aprovisionamiento, sesión, papel, cambio pendiente) que **acotan lo que se ofrece sin hacer cumplir nada**; la verificación real es de la Api — `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10003-Credencial-De-Sesion-En-El-Estado-Del-Circuito.md#L29-L36`. Este índice cubre el 1 (08 §10.4), el 2 y el estado «sesión no restablecible». El 3 (papel) no es un intermediario: las superficies dibujan según `SessionState.IsAdministrator` (p. ej. `src/GeometriaFactory.Web/Components/Layout/WorkShell.razor#L99-L99`); el 4 (cambio pendiente) es el desvío del ingreso a `/credencial-propia/cambio-obligado` (`src/GeometriaFactory.Web/Components/Pages/SignIn.razor#L321-L323`); las pantallas → 09.

| Orden en la tubería del front | Pieza | Fuente |
|---|---|---|
| 1 | `UseForwardedHeaders`, `UseSecurityHeaders` | `src/GeometriaFactory.Web/Program.cs#L238-L242` |
| 2 | `ProvisioningGateMiddleware` (antes de autenticar; ver 08 §10.4) | `src/GeometriaFactory.Web/Program.cs#L259-L264` |
| 3 | `UseAuthentication`, `UseAuthorization` | `src/GeometriaFactory.Web/Program.cs#L266-L267` |
| 4 | `UnrestorableSessionMiddleware` | `src/GeometriaFactory.Web/Program.cs#L272-L272` |
| 5 | `PanelSessionGateMiddleware` | `src/GeometriaFactory.Web/Program.cs#L280-L280` |
| 6 | `StaleFormMiddleware`, `UseAntiforgery` (→ 09) | `src/GeometriaFactory.Web/Program.cs#L284-L286` |

### §10.1 `UnrestorableSessionMiddleware`

| Regla | Fuente |
|---|---|
| Marca con `gf:session` y testigo ausente (reciclado del proceso) → `SignOutAsync` + desvío a `/ingreso?estado=sesion-no-restablecible` (`EST-34`) | `src/GeometriaFactory.Web/Services/UnrestorableSessionMiddleware.cs#L44-L61` |
| No toca `/_blazor`, `/_framework`, `/css`, `/js` ni `/ingreso` | `src/GeometriaFactory.Web/Services/UnrestorableSessionMiddleware.cs#L34-L38` |
| No es guardián ni hace cumplir: repara «una llave sin cerradura» | `src/GeometriaFactory.Web/Services/UnrestorableSessionMiddleware.cs#L22-L24` |

### §10.2 `PanelSessionGateMiddleware` (guardián 2)

| Regla | Fuente |
|---|---|
| Lista de **inclusión** por prefijo de segmento: `/mis-trabajos`, `/trabajo-nuevo`, `/trabajos`, `/cuentas`, `/entrega-comision`, `/mi-contrasena` (seis prefijos que cubren las siete rutas del panel) | `src/GeometriaFactory.Web/Services/PanelSessionGateMiddleware.cs#L62-L69` |
| Sin `gf:session` en la marca → `/ingreso` sin motivo | `src/GeometriaFactory.Web/Services/PanelSessionGateMiddleware.cs#L91-L112` |
| `/credencial-propia/cambio-obligado` no se gatea (INV-09, RN-13) | `src/GeometriaFactory.Web/Services/PanelSessionGateMiddleware.cs#L25-L29` |
| Corre después de `UnrestorableSessionMiddleware`, que corta primero | `src/GeometriaFactory.Web/Services/PanelSessionGateMiddleware.cs#L31-L39` |
| `PanelWalkthroughWithoutSession` sólo abre en Development (entorno a la izquierda de la conjunción) | `src/GeometriaFactory.Web/Services/PanelSessionGateMiddleware.cs#L43-L57`; `src/GeometriaFactory.Web/Services/PanelSessionGateMiddleware.cs#L84-L88` |
| Lista de rutas en la ADR | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10003-Credencial-De-Sesion-En-El-Estado-Del-Circuito.md#L170-L176` |

### §10.3 `PendingCredentialChangeStore` (cambio forzado sin repetir el correo)

| Regla | Fuente |
|---|---|
| Diccionario en memoria (singleton): marca opaca `gf-cambio-pendiente` (16 bytes aleatorios en hex) → correo | `src/GeometriaFactory.Web/Services/PendingCredentialChangeStore.cs#L32-L48`; `src/GeometriaFactory.Web/Program.cs#L149-L151` |
| `Find(mark)`; `Discard(mark)` al terminar el cambio (la marca sirve una vez) | `src/GeometriaFactory.Web/Services/PendingCredentialChangeStore.cs#L50-L64` |
| Sin callejón: sin marca, la pantalla vuelve a pedir el correo; el reciclado la vacía | `src/GeometriaFactory.Web/Services/PendingCredentialChangeStore.cs#L24-L30` |
| El ingreso escribe la marca `HttpOnly`, `SameSite=Strict`, `Secure` fuera de Development (→ 09) | `src/GeometriaFactory.Web/Components/Pages/SignIn.razor#L161-L180` |

### §10.4 `ProvisioningGateMiddleware` (guardián 1) y `ProvisioningStateProbe`

| Regla | Fuente |
|---|---|
| Dos mitades: sin administrador, toda ruta desvía a `/aprovisionamiento-inicial` (menos la propia); con administrador, esa ruta y la raíz desvían neutro a `/ingreso`, sin texto que explique por qué (`NAV-01`, `NAV-03`) | `src/GeometriaFactory.Web/Services/ProvisioningGateMiddleware.cs#L159-L189` |
| Acota y no hace cumplir: el segundo administrador lo impide la Api (`409` en `A-03`) | `src/GeometriaFactory.Web/Services/ProvisioningGateMiddleware.cs#L25-L30` |
| Va primero, antes que la sesión no restablecible y el guardián 2 | `src/GeometriaFactory.Web/Services/ProvisioningGateMiddleware.cs#L31-L38` |
| Lista de **exclusión** (`/_framework`, `/_blazor`, `/css`, `/interaction`, `/js`), al revés que el guardián 2 | `src/GeometriaFactory.Web/Services/ProvisioningGateMiddleware.cs#L82-L92` |
| Si la sonda no sabe (servicio caído) deja pasar: «no se sabe» no es «no» | `src/GeometriaFactory.Web/Services/ProvisioningGateMiddleware.cs#L147-L157` |
| Paseo sin sesión: misma conjunción entorno-Development **y** `PanelWalkthroughWithoutSession` | `src/GeometriaFactory.Web/Services/ProvisioningGateMiddleware.cs#L127-L128` |
| Sonda con caché asimétrico: el «sí» se recuerda para siempre (no hay transición de vuelta), el «no» no se recuerda; singleton | `src/GeometriaFactory.Web/Services/ProvisioningStateProbe.cs#L18-L30`; `src/GeometriaFactory.Web/Program.cs#L158-L158` |
| Lo consulta en la Api la lectura `A-17` (`ConfigureAdministratorUseCase.IsConfiguredAsync`, ver 08 §5) | `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L203-L218` |

---

## §11 Protección de datos del front

| Aspecto | Detalle | Fuente |
|---|---|---|
| Por qué | Hasta 2026-09-01 regían claves efímeras: fallaban antifalsificación, marca de sesión y descriptores de componentes Blazor | `src/GeometriaFactory.Web/Program.cs#L22-L47` |
| Directorio | `DataProtection:KeysDirectory` (relativo a ContentRoot si no es absoluto) o `App_Data/claves` | `src/GeometriaFactory.Web/Program.cs#L62-L64` |
| Sonda de escritura | Si no se puede escribir, el arranque falla con mensaje que nombra la llave | `src/GeometriaFactory.Web/Program.cs#L66-L80` |
| Persistencia | `PersistKeysToFileSystem`, `SetApplicationName("GeometriaFactory.Web")` | `src/GeometriaFactory.Web/Program.cs#L82-L84` |
| Claves sin cifrar | **Apartamiento declarado**: DPAPI se intentó y se retiró (sin perfil de usuario falla; ámbito máquina no mejora); no hay certificado | `src/GeometriaFactory.Web/Program.cs#L86-L101` |
| Observación | `DataProtectionState`: `Directory` y `CountKeys()` (cuenta `key-*.xml` al leer; `null` si no se puede leer, distinto de 0); la publica la página de estado (→ 09) | `src/GeometriaFactory.Web/Services/DataProtectionState.cs#L21-L46`; `src/GeometriaFactory.Web/Program.cs#L105-L105` |
| Regla de fondo | «verificar los efectos, no las condiciones» (mesa del 2026-09-01) | `src/GeometriaFactory.Web/Services/DataProtectionState.cs#L14-L19` |

---

## §12 Configuración de seguridad (nombres, nunca valores)

| Llave | Pieza | Omisión | Fuente |
|---|---|---|---|
| `AccessToken__SigningKey` | Api | ninguna; sin ella no arranca | `src/GeometriaFactory.Infrastructure/Security/SigningOptions.cs#L19-L22` |
| `AccessToken__LifetimeInMinutes`, `__Issuer`, `__Audience` | Api | 480, `GeometriaFactory` | `src/GeometriaFactory.Infrastructure/Security/SigningOptions.cs#L24-L31` |
| `PasswordDerivation__Iterations` | Api | 210 000 | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L196-L197` |
| `Registration__AdmittedEmailDomains__N` | Api | vacía (sin restricción) | `src/GeometriaFactory.Api/appsettings.json#L12-L14` |
| `RateLimiting__*` (seis cifras) | Api | ver 08 §8 | `src/GeometriaFactory.Api/appsettings.json#L3-L11` |
| `ForwardedHeaders__KnownNetworks__N` | Api y Web | sin redes = no se cree `X-Forwarded-For` | `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L86-L86` |
| `DataProtection:KeysDirectory` | Web | `App_Data/claves` | `src/GeometriaFactory.Web/Program.cs#L62-L64` |
| `PanelWalkthroughWithoutSession` | Web | sólo efectiva en Development | `src/GeometriaFactory.Web/Services/PanelSessionGateMiddleware.cs#L57-L57` |

---

## §13 Pruebas que ejercen el dominio (→ 11)

| Mecanismo | Pruebas (en `tests/`) |
|---|---|
| Clave de firma al arrancar | `tests/GeometriaFactory.Integration.Tests/SigningKeyStartupTests.cs` |
| Dominios del autorregistro | `tests/GeometriaFactory.Integration.Tests/RegistrationDomainTests.cs` |
| Cuota y límite de tasa | `tests/GeometriaFactory.Integration.Tests/RateLimitingTests.cs` |
| Cabeceras | `tests/GeometriaFactory.Integration.Tests/SecurityHeadersTests.cs` |
| Marca y testigo | `tests/GeometriaFactory.Integration.Tests/SessionCookieTests.cs`, `tests/GeometriaFactory.Integration.Tests/SessionCredentialTests.cs` |
| Guardianes | `tests/GeometriaFactory.Integration.Tests/PanelSessionGateTests.cs`, `tests/GeometriaFactory.Integration.Tests/ProvisioningGateTests.cs`, `tests/GeometriaFactory.Integration.Tests/SecurityGuardsTests.cs` |
| Provisoria y cambio forzado | `tests/GeometriaFactory.Integration.Tests/ProvisionalPasswordTests.cs`, `tests/GeometriaFactory.Integration.Tests/ForcedPasswordChangeTests.cs`, `tests/GeometriaFactory.Integration.Tests/ForcedPasswordChangeSurfaceTests.cs` |
| Reenvío del origen del navegador | `tests/GeometriaFactory.Integration.Tests/BrowserOriginForwardingTests.cs` |
| Casos de uso de cuentas | `tests/GeometriaFactory.Application.Tests/AccountUseCaseTests.cs`, `tests/GeometriaFactory.Application.Tests/AccountLifecycleUseCaseTests.cs` |

No hay archivo de prueba dedicado a `PasswordDerivation`, `AccessTokenIssuer` ni `DataProtectionState` por nombre (búsqueda por nombre de clase en `tests/`, 9cc8e3a); se ejercen a través del arnés de integración.

---

## §14 Divergencias y no verificable

| Tipo | Hallazgo | Fuente |
|---|---|---|
| Divergencia doc↔código | `ADR-00003` §2.2, `ADR-00009` y la arquitectura de la Api (§3.4: «cuatro más once son quince») sostienen «exactamente cuatro» puntos sin acceso firmado (canje, registro, administrador, salud); el código mapea con `AllowAnonymous` además la consulta de aprovisionamiento (`A-17`) y el cambio de la propia contraseña (`A-05`, por su forma sin sesión) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00003-Credencial-Firmada-Papel-Por-Punto-Y-Guardia-Transversal.md#L28-L28`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00009-La-Api-Autentica-Personas-No-Aplicaciones.md#L40-L40`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L297-L297`; `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L203-L218`; `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L356-L360` |
| Obsoleto (título y §2 de ADR) | `ADR-10003` 1.3: título y §2 siguen diciendo que la credencial vive en el «estado del circuito»; §7 explica que la implementación del 2026-08-15 la pasó a un almacén con alcance de aplicación («el cambio es de alcance, no de lado»), que es lo que hace `SessionTokenStore`. El comentario de `AccessTokenIssuer` también dice que la conserva «el circuito» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10003-Credencial-De-Sesion-En-El-Estado-Del-Circuito.md#L27-L27`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10003-Credencial-De-Sesion-En-El-Estado-Del-Circuito.md#L85-L88`; `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L19-L20` |
| Obsoleto (nomenclatura) | Los comentarios del código citan identificadores cortos previos a la migración: `ADR-04`, `ADR-05`, `Web ADR-03`, Infrastructure `CU-06/07/08`; los documentos se llaman `ADR-06004`, `ADR-06005`, `ADR-10003`, `CU-06006/7/8`. Además, los comentarios nombran las condiciones en castellano (`CONTRASENA_EN_CLARO_AUSENTE`, `FUENTE_DE_ALEATORIEDAD_NO_DISPONIBLE`) y las ADR en inglés (`PLAINTEXT_PASSWORD_MISSING`, `RANDOMNESS_SOURCE_UNAVAILABLE`) | `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L8-L18`; `src/GeometriaFactory.Infrastructure/Security/ProvisionalPasswordFactory.cs#L64-L67`; `src/GeometriaFactory.Web/Services/SessionClaims.cs#L4-L4`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06004-Derivacion-De-Clave-Anclada-Con-Parametros-Versionados.md#L28-L28`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06005-Contrasena-Provisoria-No-Adivinable-Y-Sin-Repetirse.md#L29-L29` |
| Contradicción en comentario | `Verify` sin contraseña: el comentario dice «No es "no coincide"» y el código devuelve `CredentialCheck.DoesNotMatch` | `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L94-L99` |
| Divergencia comentario↔código | `PendingCredentialChangeStore` (y el ingreso) declaran que «el correo no viaja por la dirección» (lo que el wireframe §5 no quiere); a la ida se cumple, pero al terminar el cambio forzado la pantalla redirige a `/ingreso?...&correo=<correo>` (H-07, para poblar el campo) | `src/GeometriaFactory.Web/Services/PendingCredentialChangeStore.cs#L21-L22`; `src/GeometriaFactory.Web/Components/Pages/OwnCredentialForcedChange.razor#L253-L258` |
| Hueco | `SessionTokenStore` y `PendingCredentialChangeStore` no tienen vencimiento: una entrada sólo sale por `Discard`, `Clear` o reciclado del proceso (testigos vencidos y marcas abandonadas quedan en memoria) | `src/GeometriaFactory.Web/Services/SessionTokenStore.cs#L32-L66`; `src/GeometriaFactory.Web/Services/PendingCredentialChangeStore.cs#L39-L64` |
| Hueco | La marca de sesión es deslizante de 8 h y el acceso firmado vence a los 480 min de emitido sin renovarse: una marca viva puede custodiar un testigo vencido (`IsOpen` sigue verdadero). El `401` de la Api lo traduce el cliente a «credenciales inválidas» y no cierra la sesión del front. **No verificado** en ejecución: no se corrió el front | `src/GeometriaFactory.Web/Program.cs#L132-L133`; `src/GeometriaFactory.Infrastructure/Security/SigningOptions.cs#L24-L25`; `src/GeometriaFactory.Web/Services/SessionState.cs#L95-L95`; `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L602-L610` |
| Hueco | Sólo el reseteo libera la cuota de fallos; habilitar o rehabilitar (que también entregan provisoria) no llaman a `Release` | `src/GeometriaFactory.Api/Endpoints/CommissionAccountEndpoints.cs#L258-L266`; `src/GeometriaFactory.Application/Accounts/GovernCommissionAccountsUseCase.cs#L138-L157` |
| Pendiente del PO | El autorregistro sin dominios declarados admite cualquier correo; la mesa lo deja «no rige hasta que se declare el dominio». La guía de publicación dice «Hoy no se declara» y la mesa del 2026-09-15 lo deja como deuda `DD-R10-1` del PO. Qué declara hoy producción: **no verificado** (la composición vive en el `.env` no versionado) | `SDD/Docs/Audit/Mesa-2026-09-14.md#L140-L140`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L115-L115`; `SDD/Docs/Audit/Mesa-2026-09-15.md#L89-L89`; `deploy/compose.yaml#L24-L26` |
| Propuestas sin fuente | Mínimo de 32 bytes, 8 h de vigencia y forma de `CredentialCheck` son «PROPUESTA de la etapa `c`»; si 480 min cumplen el criterio de `ADR-00003` sigue **vigente** como `PA-04` de la Api, pregunta del PO | `src/GeometriaFactory.Infrastructure/Security/AccessTokenIssuer.cs#L42-L42`; `src/GeometriaFactory.Infrastructure/Security/SigningOptions.cs#L13-L14`; `src/GeometriaFactory.Application/Accounts/CredentialCheck.cs#L13-L16`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L1192-L1192` |
| Divergencia doc↔doc/código | `ADR-06005` 1.1 y el código dicen que longitud y alfabeto de la provisoria «siguen elevados al PO en `PA-06`»; en la arquitectura, `PA-06` de Infrastructure figura **Cerrado** el 2026-08-20 por lectura (`A2`), sin decisión del PO sobre los 12 caracteres | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06005-Contrasena-Provisoria-No-Adivinable-Y-Sin-Repetirse.md#L35-L35`; `src/GeometriaFactory.Infrastructure/Security/ProvisionalPasswordFactory.cs#L38-L39`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L1237-L1237` |
| No verificado | Que 210 000 iteraciones sean «la medición» en el equipo objetivo: el comentario remite a un informe de etapa que no se abrió | `src/GeometriaFactory.Infrastructure/Security/PasswordDerivation.cs#L38-L43` |
| Deuda con evento | La CSP del front sigue sin `script-src` en 9cc8e3a; D-3 la dejó como deuda `DD-R10-2` (`nonce`), con evento «la primera unidad que toque el marcado de `App` o los guiones en línea». Si ese evento ya ocurrió: **no verificado** | `SDD/Docs/Audit/Mesa-2026-09-15.md#L52-L52`; `SDD/Docs/Audit/Mesa-2026-09-15.md#L90-L90`; `src/GeometriaFactory.Web/Integration/SecurityHeaders.cs#L24-L24` |

---

## §15 Fuentes

- `src/GeometriaFactory.Infrastructure/Security/**`
- `src/GeometriaFactory.Application/Accounts/**`
- `src/GeometriaFactory.Api/Composition/CredentialAttemptThrottle.cs`
- `src/GeometriaFactory.Api/Composition/SecurityHeaders.cs`
- `src/GeometriaFactory.Web/Services/Session*`
- `src/GeometriaFactory.Web/Services/PanelSessionGateMiddleware.cs`
- `src/GeometriaFactory.Web/Services/PendingCredentialChangeStore.cs`
- `src/GeometriaFactory.Web/Services/UnrestorableSessionMiddleware.cs`
- `src/GeometriaFactory.Web/Services/DataProtectionState.cs`
- Además, piezas del 09 que el 09 remite acá: `src/GeometriaFactory.Web/Services/Provisioning*`, `src/GeometriaFactory.Web/Integration/BrowserOriginForwardingHandler.cs`, `src/GeometriaFactory.Web/Integration/SecurityHeaders.cs`
