# 06 · Superficie HTTP, contrato REST y tipos de transferencia
> **Propósito:** mapa de lo que la Api expone hacia afuera: tubería y prefijo `/v1`, los 19 puntos (18 bajo `/v1/` y `/salud`) por grupo, incluidos los dos de la capa de IA (pistas y asistente de conceptos), tipos del proyecto `GeometriaFactory.Contracts` (con `Concepts/`), respuesta de error única con `ErrorCode`, traducción motivo→protocolo, borde de errores, límite de tasa del grupo, documentación OpenAPI/Scalar, instantánea `docs-as-code/api/`, contratos inter-unidad CU-08001..08008 y la categoría 03-UX-UI-DX de la Api.
> **Fuente primaria:** el código (`src/GeometriaFactory.Api/Endpoints/`, `src/GeometriaFactory.Api/Composition/{ApiDocumentation,ContractErrorHandler,ContractRateLimiting}.cs`, `src/GeometriaFactory.Contracts/`) y la instantánea generada `docs-as-code/api/openapi-v1.json`; como documento, `Contratos-REST.md` 1.13 (2026-11-11), que vive en el dominio de 04.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** el flujo de IA por dentro (casos de uso, modelos, banderas) (→ 20); el portal que publica la referencia y el job que regenera la instantánea (→ 21, → 12); autenticación, revocación, acelerador de fallos por cuenta y cabeceras de seguridad (→ 08); interpretación y reglas de dominio (→ 05); arranque en dos fases y `Program.cs` como composición (→ 04); pruebas de la superficie (→ 11); vocabulario y norma de nomenclatura (→ 14); ADR como decisiones (→ 15); legados `_legacy/` (→ 17).

Rutas relativas a la raíz del repo Lab-Geometria. En el texto, «Contratos-REST» abrevia `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md`; las citas van siempre con la ruta completa.

---

## §1 Mapa del dominio

| Pieza | Qué fija | Cita |
| --- | --- | --- |
| `ContractRoutePrefix` | `Major = 1`, `Value = "/v1"`; único lugar donde se escribe la versión; tres rutas exentas | `src/GeometriaFactory.Api/Endpoints/ContractRoutePrefix.cs#L36-L54` |
| Seis archivos de puntos | Rutas relativas, verbo, `WithName`, `WithSummary`, respuestas declaradas, acceso | `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L62-L94` (constantes de ruta, ejemplo) |
| `ContractTranslation` | Motivo interno → `ErrorCode` + HTTP + texto neutro; proyecciones al contrato | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L58-L209` |
| `PendingPasswordChangeGuard` | Intermediario sobre todo punto con acceso firmado salvo `ChangeOwnPassword` | `src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L38-L44` |
| `ResponseDocumentation` (nuevo) | Extensiones `ProducesContractErrors` y `ProducesRateLimitRejection` | `src/GeometriaFactory.Api/Endpoints/ResponseDocumentation.cs#L21-L46` |
| `ApiDocumentation` | OpenAPI + Scalar, esquema `Bearer`, publicación condicional | `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L34-L126` |
| `ContractErrorHandler` | Último borde: `400` sin cuerpo o `500` con `UNCLASSIFIED_ERROR` | `src/GeometriaFactory.Api/Composition/ContractErrorHandler.cs#L38-L89` |
| `ContractRateLimiting` | Políticas `contrato` y `canje`, ventana deslizante, `429` con `Retry-After` | `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L67-L166` |
| `GeometriaFactory.Contracts` | Tipos de transferencia: `Accounts/`, `Works/`, `Concepts/`, `Service/`, `Errors/` | `src/GeometriaFactory.Contracts/GeometriaFactory.Contracts.csproj#L3-L8` |
| `docs-as-code/api/` (nuevo) | Instantánea OpenAPI, su registro de cambios y su extractor | `docs-as-code/api/CHANGELOG-API.md#L16-L36` |
| Contratos inter-unidad | CU-08001..08008 + `Contratos-Abstractions.md` | `SDD/Docs/Producto/Contratos-Inter-Unidad/README.md#L32-L46` |
| 03-UX-UI-DX de la Api | Variante DX: marco, onboarding, catálogo de errores, glosario | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/README.md#L48-L66` |

### §1.1 Qué cambió desde la 4.0 (5f07b12 → 9cc8e3a)

| Cambio | Dónde |
| --- | --- |
| Punto nuevo `POST /v1/interpretaciones/pistas` (`ExplainObservations`), capa de IA V1 | `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L207-L252` |
| Punto nuevo `POST /v1/conceptos/consultas` (`AskConcept`), asistente de conceptos | `src/GeometriaFactory.Api/Endpoints/ConceptEndpoints.cs#L25-L58` |
| Tipos nuevos `WorkHintsRequest`, `WorkHintsResponse`/`WorkObservationHints`, `Concepts/*` | `src/GeometriaFactory.Contracts/Works/WorkHintsResponse.cs#L7-L20` |
| `ServiceHealth` suma `AssistantAi` (opcional) y `/salud` lo informa | `src/GeometriaFactory.Contracts/Service/ServiceHealth.cs#L27-L32` |
| Todos los puntos declaran `WithSummary` y sus respuestas (expediente 0003, T-12) | `src/GeometriaFactory.Api/Endpoints/ResponseDocumentation.cs#L5-L20` |
| Instantánea `openapi-v1.json`, `CHANGELOG-API.md` y `extraer-openapi.sh` | `docs-as-code/api/extraer-openapi.sh#L1-L9` |

---

## §2 Tubería y prefijo de contrato

### §2.1 Orden en `Program.cs`

| Paso | Qué | Cita |
| --- | --- | --- |
| 1 | `AddApiDocumentation()` (servicios OpenAPI) | `src/GeometriaFactory.Api/Program.cs#L17-L17` |
| 2 | `AddExceptionHandler<ContractErrorHandler>()` y luego `UseExceptionHandler` | `src/GeometriaFactory.Api/Program.cs#L19-L21`, `src/GeometriaFactory.Api/Program.cs#L72-L72` |
| 3 | `UseAuthentication` → `UseRateLimiter` → `UseAuthorization` | `src/GeometriaFactory.Api/Program.cs#L84-L94` |
| 4 | `UseMiddleware<PendingPasswordChangeGuard>()` | `src/GeometriaFactory.Api/Program.cs#L100-L100` |
| 5 | `MapApiDocumentation()` (fuera del prefijo, condicional) | `src/GeometriaFactory.Api/Program.cs#L102-L102` |
| 6 | `MapHealthEndpoint()` (fuera del prefijo) | `src/GeometriaFactory.Api/Program.cs#L106-L106` |
| 7 | `MapGroup("/v1").RequireRateLimiting("contrato")` y los cinco `Map*Endpoints` | `src/GeometriaFactory.Api/Program.cs#L116-L123` |

La composición entera del host (arranque en dos fases, configuración) → 04.

### §2.2 Prefijo `/v1`

| Regla | Detalle | Cita |
| --- | --- | --- |
| Forma | `/v{MAJOR}/`, sólo el `MAJOR` del producto; hoy `/v1` | `src/GeometriaFactory.Api/Endpoints/ContractRoutePrefix.cs#L36-L42` |
| Rutas relativas | Los puntos declaran `/cuentas`, `/trabajos`…; el grupo antepone el prefijo | `src/GeometriaFactory.Api/Endpoints/ContractRoutePrefix.cs#L7-L13` |
| Exentas (3) | `/salud`, `/openapi/v1.json`, `/documentacion` | `src/GeometriaFactory.Api/Endpoints/ContractRoutePrefix.cs#L44-L54` |
| Motivo de las exentas | `/salud` es del arranque y lo sondean los `healthcheck`; las otras dos describen la superficie y deben poder describir dos `MAJOR` | `src/GeometriaFactory.Api/Endpoints/ContractRoutePrefix.cs#L15-L25` |
| Sin prefijo | `404` sin redirección ni cuerpo (la forma sin versión valió hasta el 2026-09-12) | `src/GeometriaFactory.Api/Endpoints/ContractRoutePrefix.cs#L27-L31` |
| Verificación | `ContractRoutePrefixTests` contrasta la tabla de rutas a mano con lo enrutado (→ 11) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L137-L137` |

---

## §3 Puntos por grupo (19 operaciones: 18 bajo `/v1/` + `/salud`)

Columnas: `Anon` = `AllowAnonymous`, `Auth` = `RequireAuthorization`. «Errores declarados» = códigos que `ProducesContractErrors` declara con cuerpo `ErrorResponse`; todo punto de `/v1` declara además `429` sin cuerpo (`ProducesRateLimitRejection`). El papel efectivo y la facultad sobre el dato los resuelve Application (→ 08). `A-04` está retirado y no se recicla (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L107-L107`).

### §3.1 Autenticación — `AuthenticationEndpoints.cs`

| Punto | Verbo y ruta | `WithName` | Acceso | Éxito | Errores declarados | Cita |
| --- | --- | --- | --- | --- | --- | --- |
| A-01 | `POST /v1/auth/token` | `ExchangeCredentials` | Anon | 200 `SessionResponse` | 400, 401, 403, 500 | `src/GeometriaFactory.Api/Endpoints/AuthenticationEndpoints.cs#L116-L127` |

A-01 además lleva la política de tasa propia `canje` (`RequireRateLimiting(CredentialExchangePolicy)`), ver 06 §8.

### §3.2 Cuentas propias y aprovisionamiento — `AccountEndpoints.cs`

| Punto | Verbo y ruta | `WithName` | Acceso | Éxito | Errores declarados | Cita |
| --- | --- | --- | --- | --- | --- | --- |
| A-02 | `POST /v1/cuentas` | `RegisterAccount` | Anon | 201 `AccountRegistrationResponse` | 400, 409, 500 | `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L122-L127` |
| A-03 | `POST /v1/cuentas/administrador` | `ConfigureAdministrator` | Anon | 201 `AccountSetupResponse` | 400, 409, 500 | `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L176-L181` |
| A-17 | `GET /v1/aprovisionamiento` | `LaboratoryProvisioning` | Anon | 200 `LaboratoryProvisioning` | 500 | `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L213-L218` |
| A-05 | `POST /v1/cuenta/contrasena` | `ChangeOwnPassword` | Anon **a propósito** | 200 `SessionResponse` | 400, 401, 403, 500 | `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L352-L360` |

Constantes de ruta: `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L64-L73`. A-05 no lleva `RequireAuthorization` por decisión del intake 1.34: exigir acceso dejaba inalcanzable la pantalla del cambio forzado; la segunda forma (sin sesión) se autentica con la contraseña vigente dentro del caso de uso (`src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L357-L359`). La mecánica de la revocación al cambiarla → 08.

### §3.3 Administración de la comisión — `CommissionAccountEndpoints.cs`

| Punto | Verbo y ruta | `WithName` | Acceso | Éxito | Errores declarados | Cita |
| --- | --- | --- | --- | --- | --- | --- |
| A-06 | `GET /v1/cuentas` | `ListCommissionAccounts` | Auth | 200 `AccountListItem[]` | 401, 403, 500 | `src/GeometriaFactory.Api/Endpoints/CommissionAccountEndpoints.cs#L99-L104` |
| A-07 | `POST /v1/cuentas/{id:guid}/situacion` | `ChangeAccountStatus` | Auth | 200 `AccountStatusChangeResponse` | 400, 401, 403, 404, 409, 500, 503 | `src/GeometriaFactory.Api/Endpoints/CommissionAccountEndpoints.cs#L170-L175` |
| A-08 | `DELETE /v1/cuentas/{id:guid}` | `DeleteAccount` | Auth | 204 | 400, 401, 403, 404, 409, 500 | `src/GeometriaFactory.Api/Endpoints/CommissionAccountEndpoints.cs#L216-L221` |
| A-09 | `POST /v1/cuentas/{id:guid}/reseteo-de-contrasena` | `ResetAccountPassword` | Auth | 200 `PasswordResetResponse` | 401, 403, 404, 409, 500, 503 | `src/GeometriaFactory.Api/Endpoints/CommissionAccountEndpoints.cs#L278-L283` |

Rutas con restricción `:guid`: `src/GeometriaFactory.Api/Endpoints/CommissionAccountEndpoints.cs#L55-L64`. Habilitar y rehabilitar (A-07) devuelven la provisoria (`RN-00016`) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L86-L86`).

### §3.4 Trabajos e interpretación — `WorkEndpoints.cs`

| Punto | Verbo y ruta | `WithName` | Acceso | Éxito | Errores declarados | Cita |
| --- | --- | --- | --- | --- | --- | --- |
| A-10 | `POST /v1/trabajos` | `SubmitWork` | Auth | 201 `WorkSubmissionResponse` | 400, 401, 403, 500 | `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L151-L156` |
| A-18 | `POST /v1/interpretaciones` | `InterpretWork` | Auth | 200 `WorkInterpretationResponse` | 400, 401, 403, 500 | `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L200-L205` |
| A-11 | `POST /v1/trabajos/{id:guid}` | `ResubmitWork` | Auth | 200 `WorkSubmissionResponse` | 400, 401, 403, 404, 409, 500 | `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L309-L314` |
| A-12 | `DELETE /v1/trabajos/{id:guid}` | `DeleteWork` | Auth | 204 | 401, 403, 404, 409, 500 | `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L350-L355` |
| A-15 | `POST /v1/trabajos/{id:guid}/desenlace` | `ResolveWork` | Auth | 200 `WorkOutcomeResponse` | 400, 401, 403, 404, 409, 500 | `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L410-L415` |
| A-13 | `GET /v1/trabajos` (filtro `alumno`) | `ListWorks` | Auth | 200 `WorkListItem[]` | 401, 403, 404, 500 | `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L468-L473` |
| A-14 | `GET /v1/trabajos/{id:guid}` | `GetWork` | Auth | 200 `WorkDetailResponse` | 401, 403, 404, 500 | `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L533-L538` |

- A-18 no cuelga de `/trabajos` a propósito: no guarda, no devuelve estado y no registra nada del texto; exige papel `Alumno` (`src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L80-L88`, `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L160-L199`).
- El texto original se pasa tal cual, sin recorte ni normalización (`src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L187-L189`). Interpretación por dentro → 05.

### §3.5 Capa de IA en la superficie (nuevo)

| Punto | Verbo y ruta | `WithName` | Acceso | Éxito | Errores declarados | Cita |
| --- | --- | --- | --- | --- | --- | --- |
| IA-V1 | `POST /v1/interpretaciones/pistas` | `ExplainObservations` | Auth, papel `Alumno` | 200 `WorkHintsResponse` | 400, 401, 403, 500 | `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L247-L252` |
| IA-V3 | `POST /v1/conceptos/consultas` | `AskConcept` | Auth | 200 `ConceptAnswerResponse` | 401, 403, 500; `404` sin cuerpo | `src/GeometriaFactory.Api/Endpoints/ConceptEndpoints.cs#L52-L58` |

| Rasgo | Pistas (IA-V1) | Conceptos (IA-V3) |
| --- | --- | --- |
| Relación con A-18 | Punto propio, no ampliación de A-18 (`ADR-14009`); corre el mismo validador y pone pistas al lado (`src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L207-L210`) | — |
| Apagado | Existe aunque la capa esté apagada: responde 200 con plantillas; la Web no lo llama mientras `AI:HintsEnabled` sea `false` (`src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L212-L214`) | Si `ConceptsEnabled` es falso responde `404` sin cuerpo, como una ruta no declarada (`src/GeometriaFactory.Api/Endpoints/ConceptEndpoints.cs#L15-L16`, `src/GeometriaFactory.Api/Endpoints/ConceptEndpoints.cs#L38-L41`) |
| Papel | `Alumno`, como A-18; mismo límite de tasa y tope de cuerpo (`src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L215-L216`) | Papel y cuenta salen del acceso firmado; papel desconocido cae en `Student` (`src/GeometriaFactory.Api/Endpoints/ConceptEndpoints.cs#L75-L82`) |
| Registro | Nada del texto (`src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L216-L216`) | La pregunta no va a ningún registro (C-13) (`src/GeometriaFactory.Api/Endpoints/ConceptEndpoints.cs#L19-L20`) |
| En el documento | Fila IA-V1 de Contratos-REST 1.12 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L98-L98`) | Fila IA-V3 de Contratos-REST 1.13 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L99-L99`) |

Casos de uso `ExplainObservationsUseCase` / `AskConceptUseCase`, banderas `AI:*` y modelos → 20.

### §3.6 Salud (exenta) — `HealthEndpoint.cs`

| Punto | Verbo y ruta | `WithName` | Acceso | Respuesta | Cita |
| --- | --- | --- | --- | --- | --- |
| A-16 | `GET /salud` | `Health` | Anon | `ServiceHealth`: 200 si listo, 503 si no | `src/GeometriaFactory.Api/Endpoints/HealthEndpoint.cs#L83-L91` |

- `Ready` = preparación del arranque **y** almacén usable, evaluado en cada consulta (antes del 2026-08-31 era un booleano fijado una vez; `MI-09`) (`src/GeometriaFactory.Api/Endpoints/HealthEndpoint.cs#L47-L63`).
- Informa `Version` (versión informativa del ensamblado) y `AssistantAi` (motivo de habilitación del asistente) (`src/GeometriaFactory.Api/Endpoints/HealthEndpoint.cs#L65-L69`, `src/GeometriaFactory.Api/Endpoints/HealthEndpoint.cs#L96-L103`).
- El motivo del rojo va al registro y no a la respuesta (RA-03) (`src/GeometriaFactory.Api/Endpoints/HealthEndpoint.cs#L71-L79`). Única operación sin `429` declarado: el límite se aplica al grupo `/v1` (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L202-L202`).

### §3.7 Lado de la guardia

| Recuento | Puntos | Cita |
| --- | --- | --- |
| Sin acceso firmado en el código (`AllowAnonymous`) | A-01, A-02, A-03, A-05, A-16, A-17 (6) | §3.1–§3.3, §3.6 de este índice |
| Con `RequireAuthorization` | A-06..A-15, A-18, IA-V1, IA-V3 (13); el documento OpenAPI marca 13 operaciones con `Bearer` | `docs-as-code/api/openapi-v1.json#L2639-L2646` |
| Según Contratos-REST | «cinco sin credencial firmada» (A-01, A-02, A-03, A-16, A-17) + doce bajo la guardia; desde 1.12 trece, y la 1.13 no actualiza el recuento al sumar IA-V3. Su propio §4.1 cuenta «los cuatro puntos anónimos (A-01, A-02, A-03, A-17)» más «la forma sin sesión de A-05» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L101-L103`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L186-L186` |
| Según la guarda | «cuatro puntos que no exigen acceso»: canje, registro, configuración del administrador y salud | `src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L59-L61` |

Los recuentos no coinciden porque A-05 se publica anónimo y A-17 no figura en el comentario de la guarda; ver 06 §14.

---

## §4 Formato de intercambio (Contratos-REST §2.2)

| Regla | Decisión documental | Cita |
| --- | --- | --- |
| Notación | JSON sobre los tipos de `GeometriaFactory.Contracts` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L62-L62` |
| Nombres de campo | «Tal como los declara el tipo, sin transformación de estilo» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L63-L63` |
| Conjuntos cerrados (4) | Por nombre, nunca por posición: papel, situación de cuenta, estado del trabajo, especie de observación | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L64-L64` |
| Nulos / decimales | Se emiten / sin cultura, punto decimal | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L65-L66` |
| Lectura | Estricta: campo desconocido → `400` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L67-L67` |
| Tamaño del cuerpo | Un límite por configuración; excedido → `400`, nunca truncar (`RN-00008`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L68-L68` |
| Texto original | No se normaliza en el borde | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L69-L69` |
| Transporte | Sin estado; credencial en la cabecera de autorización; sin certificado en desarrollo | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L73-L73` |

Lo que el documento generado muestra: propiedades en camelCase (`accessToken` para `AccessToken`) (`docs-as-code/api/openapi-v1.json#L1993-L2003`). Divergencia con la fila «Nombres de campo» en ver 06 §14.

---

## §5 Tipos de `GeometriaFactory.Contracts`

El `.csproj` no declara ninguna referencia de proyecto (puerta BT-02/QG-02: cero referencias a Domain) (`src/GeometriaFactory.Contracts/GeometriaFactory.Contracts.csproj#L3-L8`). Los tipos de transferencia son `public sealed record`; `ErrorCode`, `WorkObservationKind` y `WorkOutcomeName` son clases estáticas de constantes `string`.

### §5.1 `Accounts/`

| Tipo | Campos | Punto | Cita |
| --- | --- | --- | --- |
| `CredentialExchangeRequest` | `Email?`, `Password?` | A-01 | `src/GeometriaFactory.Contracts/Accounts/CredentialExchangeRequest.cs#L12-L12` |
| `SessionResponse` | `AccessToken`, `AccountId`, `Email`, `Role` | A-01, A-05 | `src/GeometriaFactory.Contracts/Accounts/SessionResponse.cs#L18-L18` |
| `AccountRegistrationRequest` | `Email?`, `FirstName?`, `LastName?` (sin contraseña) | A-02 | `src/GeometriaFactory.Contracts/Accounts/AccountRegistrationRequest.cs#L19-L22` |
| `AccountRegistrationResponse` | `AccountId`, `Email`, `Status` | A-02 | `src/GeometriaFactory.Contracts/Accounts/AccountRegistrationResponse.cs#L17-L17` |
| `AdministratorSetupRequest` | `Email?`, `FirstName?`, `LastName?`, `Password?` | A-03 | `src/GeometriaFactory.Contracts/Accounts/AdministratorSetupRequest.cs#L25-L29` |
| `AccountSetupResponse` | `AccountId`, `Email`, `Role` | A-03 | `src/GeometriaFactory.Contracts/Accounts/AccountSetupResponse.cs#L12-L12` |
| `OwnPasswordChangeRequest` | `CurrentPassword?`, `NewPassword?`, `Email?` (= null) | A-05 | `src/GeometriaFactory.Contracts/Accounts/OwnPasswordChangeRequest.cs#L31-L34` |
| `AccountListItem` | `AccountId`, `Email`, `FirstName`, `LastName`, `Status`, `RegisteredAt`, `MustChangePassword` | A-06 | `src/GeometriaFactory.Contracts/Accounts/AccountListItem.cs#L27-L34` |
| `AccountStatusChangeRequest` | `AccountId`, `IntendedStatus?` | A-07 | `src/GeometriaFactory.Contracts/Accounts/AccountStatusChangeRequest.cs#L17-L17` |
| `AccountStatusChangeResponse` | `ResultingStatus`, `ProvisionalPassword?`, `MustChangePassword` | A-07 | `src/GeometriaFactory.Contracts/Accounts/AccountStatusChangeResponse.cs#L25-L28` |
| `AccountDeletionRequest` | `AccountId`, `ConfirmationEmail?` | A-08 | `src/GeometriaFactory.Contracts/Accounts/AccountDeletionRequest.cs#L23-L23` |
| `PasswordResetRequest` | `AccountId` | A-09 | `src/GeometriaFactory.Contracts/Accounts/PasswordResetRequest.cs#L22-L22` |
| `PasswordResetResponse` | `Status`, `ProvisionalPassword`, `MustChangePassword` | A-09 | `src/GeometriaFactory.Contracts/Accounts/PasswordResetResponse.cs#L22-L25` |

### §5.2 `Works/`

| Tipo | Campos | Punto | Cita |
| --- | --- | --- | --- |
| `WorkSubmissionRequest` | `WorkId?`, `Name`, `DeclaredDate`, `Description?`, `OriginalJson` | A-10, A-11 | `src/GeometriaFactory.Contracts/Works/WorkSubmissionRequest.cs#L35-L40` |
| `WorkSubmissionResponse` | `WorkId`, `Status`, `RegisteredAt`, `Observations` | A-10, A-11 | `src/GeometriaFactory.Contracts/Works/WorkSubmissionResponse.cs#L29-L33` |
| `WorkInterpretationRequest` | `OriginalJson?` | A-18 | `src/GeometriaFactory.Contracts/Works/WorkInterpretationRequest.cs#L16-L16` |
| `WorkInterpretationResponse` | `RootFigureCount`, `Pieces`, `Observations`, `Tree?` | A-18 | `src/GeometriaFactory.Contracts/Works/WorkInterpretationResponse.cs#L28-L32` |
| `WorkHintsRequest` (nuevo) | `OriginalJson?` | IA-V1 | `src/GeometriaFactory.Contracts/Works/WorkHintsRequest.cs#L7-L7` |
| `WorkHintsResponse` (nuevo) | `Observations` (idénticas a A-18 para el mismo texto, REQ-IA-16), `Hints` | IA-V1 | `src/GeometriaFactory.Contracts/Works/WorkHintsResponse.cs#L3-L9` |
| `WorkObservationHints` (nuevo) | `ObservationIndex`, `Level1..3`, `Origin` (`Model` o `Template`) | IA-V1 | `src/GeometriaFactory.Contracts/Works/WorkHintsResponse.cs#L11-L20` |
| `WorkListItem` | `WorkId`, `Name`, `DeclaredDate`, `Status`, `OwnerId`, `OwnerEmail`, `OwnerFirstName`, `OwnerLastName` | A-13 | `src/GeometriaFactory.Contracts/Works/WorkListItem.cs#L36-L44` |
| `WorkDetailResponse` | datos + `OriginalJson`, `Status`, `AdministratorComment?`, dueño, `CreatedAt`, `UpdatedAt`, `RootFigureCount?`, `Pieces`, `Observations`, `Tree?` (el árbol se deriva al leer) | A-14 | `src/GeometriaFactory.Contracts/Works/WorkDetailResponse.cs#L58-L90` |
| `WorkOutcomeRequest` / `WorkOutcomeResponse` | `WorkId?`, `Outcome`, `Comment?` / `WorkId`, `Status`, `ResolvedAt` | A-15 | `src/GeometriaFactory.Contracts/Works/WorkOutcomeRequest.cs#L31-L34`, `src/GeometriaFactory.Contracts/Works/WorkOutcomeResponse.cs#L20-L23` |
| `WorkPiece` / `WorkPieceComponent` | posición, tipo, áreas y volúmenes declarados y derivados, medidas declaradas / posición, papel, tipo, medidas | A-14, A-18 | `src/GeometriaFactory.Contracts/Works/WorkPiece.cs#L33-L71` |
| `WorkObservation` | `Kind`, `PiecePosition?`, `Field`, `DeclaredValue?`, `DerivedValue?` | A-10, A-11, A-14, A-18, IA-V1 | `src/GeometriaFactory.Contracts/Works/WorkObservation.cs#L27-L32` |
| `WorkTextNode` | `Name?`, `Kind`, `Value?`, `Position?`, `Children` | A-14, A-18 | `src/GeometriaFactory.Contracts/Works/WorkTextNode.cs#L28-L33` |
| `WorkObservationKind` | `Warning`, `ValidationError` | — | `src/GeometriaFactory.Contracts/Works/WorkObservationKind.cs#L19-L22` |
| `WorkOutcomeName` | `Approve`, `Reject` | A-15 | `src/GeometriaFactory.Contracts/Works/WorkOutcomeName.cs#L20-L26` |

### §5.3 `Concepts/` (nuevo)

| Tipo | Campos | Cita |
| --- | --- | --- |
| `ConceptQuestionRequest` | `Question`, `WorkId?` (el trabajo de la pantalla; lo revalida el caso de uso) | `src/GeometriaFactory.Contracts/Concepts/ConceptQuestionRequest.cs#L7-L7` |
| `ConceptAnswerResponse` | `Form` (F1…F8, `NotFound` o `Compound`), `Ring`, `Intent`, `Text`, `Card?`, `Destination?`, `Origin` (`ficha`, `modelo`, `fijo`, `caso-de-uso`), `Note?`, `Breakdown`, `Parts?` (una respuesta por parte si la pregunta es compuesta) | `src/GeometriaFactory.Contracts/Concepts/ConceptAnswerResponse.cs#L3-L18` |
| `ConceptCardReference` | `Id`, `Title`, `Text`, `Source` | `src/GeometriaFactory.Contracts/Concepts/ConceptAnswerResponse.cs#L21-L21` |
| `ConceptDestinationChip` | `Id`, `Label`, `Path` (ruta ya revalidada) | `src/GeometriaFactory.Contracts/Concepts/ConceptAnswerResponse.cs#L24-L24` |
| `ConceptBreakdownEntry` | `Label`, `Count` (desglose F2) | `src/GeometriaFactory.Contracts/Concepts/ConceptAnswerResponse.cs#L27-L27` |

La proyección del resultado del caso de uso al contrato está en `ConceptEndpoints.ToResponse` (`src/GeometriaFactory.Api/Endpoints/ConceptEndpoints.cs#L63-L73`). Qué significan las formas y los anillos → 20.

### §5.4 `Service/` y `Errors/`

| Tipo | Campos | Uso | Cita |
| --- | --- | --- | --- |
| `ServiceHealth` | `Ready`, `Version`, `ServerTimeUtc`, `AssistantAi?` (`Habilitada`, `FaltaEndpoint`, `FaltaModelo`, `ApagadaPorParametro` o `ClaveDesconocida`; nunca dirección ni modelo) | A-16 | `src/GeometriaFactory.Contracts/Service/ServiceHealth.cs#L22-L32` |
| `LaboratoryProvisioning` | `AdministratorConfigured` | A-17 | `src/GeometriaFactory.Contracts/Service/LaboratoryProvisioning.cs#L45-L45` |
| `ErrorResponse` | `Code`, `Message`, `Details`, `OccurredAt` | todo error con código | `src/GeometriaFactory.Contracts/Errors/ErrorResponse.cs#L16-L20` |
| `ErrorDetail` | `Field`, `FigureIndex?` (= null) | ubicación del fallo | `src/GeometriaFactory.Contracts/Errors/ErrorDetail.cs#L12-L12` |

---

## §6 Respuesta de error única y `ErrorCode`

### §6.1 Constantes de `ErrorCode.cs` (16 en el código)

Identificadores en inglés y sin prefijo `CONTRATO_`, por la decisión F-03 de la norma de nomenclatura (`src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L12-L14`; norma → 14).

| Constante | Valor | Alias | Etapa | Cita |
| --- | --- | --- | --- | --- |
| `RequiredFieldMissing` | `REQUIRED_FIELD_MISSING` | DXT-01 | c | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L30-L31` |
| `InvalidCredentials` | `INVALID_CREDENTIALS` | DXT-02 | c | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L34-L37` |
| `AccountNotEnabled` | `ACCOUNT_NOT_ENABLED` | DXT-03 | c | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L39-L40` |
| `EmailAlreadyRegistered` | `EMAIL_ALREADY_REGISTERED` | DXT-04 | c | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L42-L43` |
| `EmailDomainNotAdmitted` | `EMAIL_DOMAIN_NOT_ADMITTED` | Api ADR-00012 | 2026-09-14 | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L45-L51` |
| `AdministratorAlreadyConfigured` | `ADMINISTRATOR_ALREADY_CONFIGURED` | DXT-06 | c | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L53-L54` |
| `PasswordChangeRequired` | `PASSWORD_CHANGE_REQUIRED` | DXT-16 | c | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L57-L60` |
| `ServiceUnavailable` | `SERVICE_UNAVAILABLE` | DXT-11 | c | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L62-L63` |
| `ConfirmationMismatch` | `CONFIRMATION_MISMATCH` | DXT-05 | d | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L68-L71` |
| `StudentNotFound` | `STUDENT_NOT_FOUND` | DXT-10 | d | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L74-L78` |
| `OperationAdminOnly` | `OPERATION_ADMIN_ONLY` | DXT-19 | d | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L81-L86` |
| `ResetNotApplicableToAdministratorAccount` | `RESET_NOT_APPLICABLE_TO_ADMINISTRATOR_ACCOUNT` | DXT-17 | d | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L89-L94` |
| `WorkNotFound` | `WORK_NOT_FOUND` | DXT-07 | e | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L99-L104` |
| `StateForbidsDelete` | `STATE_FORBIDS_DELETE` | DXT-08 | e | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L107-L111` |
| `StateForbidsUpdate` | `STATE_FORBIDS_UPDATE` | DXT-20 | e | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L114-L119` |
| `UnclassifiedError` | `UNCLASSIFIED_ERROR` | DXT-12 | c | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L122-L126` |

Los documentos cuentan 17 o 18 códigos e incluyen `STATE_FORBIDS_OUTCOME` y `OUTCOME_ADMIN_ONLY`, que el código no declara: ver 06 §14.

### §6.2 Traducción motivo → código del contrato → HTTP (`ContractTranslation.Translate`)

| Código | HTTP en el código | Motivos de ejemplo | Cita |
| --- | --- | --- | --- |
| `REQUIRED_FIELD_MISSING` | 400 | campo ausente; desenlace desconocido | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L60-L62`, `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L161-L163` |
| `ADMINISTRATOR_ALREADY_CONFIGURED` / `EMAIL_ALREADY_REGISTERED` | 409 | alta repetida | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L64-L70` |
| `EMAIL_DOMAIN_NOT_ADMITTED` | 400 | dominio fuera de los admitidos | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L75-L77` |
| `INVALID_CREDENTIALS` | 401 | credencial que no corresponde | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L81-L83` |
| `ACCOUNT_NOT_ENABLED` | 403 | `Pending` y `Blocked`, con texto distinto | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L85-L91` |
| `PASSWORD_CHANGE_REQUIRED` | 403 | marca de cambio pendiente | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L93-L95` |
| `OPERATION_ADMIN_ONLY` | 403 | gobierno de cuentas, alcance de listado **y desenlace** | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L102-L104`, `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L154-L156`, `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L197-L199` |
| `CONFIRMATION_MISMATCH` | 400 | correo de confirmación distinto | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L109-L111` |
| `RESET_NOT_APPLICABLE_TO_ADMINISTRATOR_ACCOUNT` | 409 | reseteo sobre el administrador | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L115-L117` |
| `UNCLASSIFIED_ERROR` | 503 | sin fuente de aleatoriedad para la provisoria | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L118-L124` |
| `UNCLASSIFIED_ERROR` | 409 (apartamiento etapa `d`) | transición de cuenta no admitida; operación sobre la cuenta del administrador | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L126-L133` |
| `WORK_NOT_FOUND` | 404 | inexistente, ajeno o fuera de alcance, indistinguibles (RN-00003) | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L141-L146` |
| `STATE_FORBIDS_UPDATE` | 409 | edición o envío fuera de `Borrador` | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L201-L203` |
| `UNCLASSIFIED_ERROR` | 500 | defectos inalcanzables y motivo desconocido | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L169-L174`, `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L208-L209` |

`UNCLASSIFIED_ERROR` sale así con cuatro números (`500`, `503`, `409` y, por `WorkWritingLimitedToStudents`, `403`). La tabla de §5 de Contratos-REST le da sólo «`500` o `503`», pero el mismo documento, en §5.2, reconoce los cuatro como apartamiento declarado (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L231-L231`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L259-L261`).

### §6.3 Respuestas específicas y proyecciones

| Pieza | Qué hace | Cita |
| --- | --- | --- |
| `WorkStateForbidsOutcome` | 409 con `STATE_FORBIDS_UPDATE`, declara el estado actual y no sugiere volver a `Pendiente` | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L236-L253` |
| `WorkStateForbidsDelete` / `WorkStateForbidsUpdate` | 409 con su código y el estado actual | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L255-L279` |
| `WorkWritingLimitedToStudents` | 403 con `UNCLASSIFIED_ERROR` (apartamiento etapa `e`, elevado al PO) | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L285-L302` |
| `LabelOf` | Etiquetas en castellano: `Borrador`, `Pendiente`, `Finalizado`, `Rechazado` | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L313-L319` |
| `AccountNotFound` | 404 con `STUDENT_NOT_FOUND` | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L337-L344` |
| `Problem` | Arma `ErrorResponse` con un `ErrorDetail` por campo | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L346-L355` |
| Proyecciones | observaciones (transposición sin redactar, orden de emisión), piezas, árbol | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L356-L453` |

Principios de la cabecera: la capa no inventa códigos (`Api ADR-04`); los huecos del conjunto cerrado son de dos clases; el texto cambia con el motivo aunque el código no; ningún texto lleva dirección interna, ruta del almacén ni traza (RA-03) (`src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L11-L47`).

### §6.4 Respuestas sin código del contrato y último borde

| Respuesta | Cuándo | Cita |
| --- | --- | --- |
| `401` de la guardia | sin credencial, vencida o mal firmada; cuerpo vacío | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L238-L244` |
| `400` ilegible | `BadHttpRequestException`: sin cuerpo en todo entorno | `src/GeometriaFactory.Api/Composition/ContractErrorHandler.cs#L66-L73` |
| `500` imprevisto | `UNCLASSIFIED_ERROR` con el texto genérico; se registra método y ruta, nunca el cuerpo | `src/GeometriaFactory.Api/Composition/ContractErrorHandler.cs#L56-L64`, `src/GeometriaFactory.Api/Composition/ContractErrorHandler.cs#L75-L88` |
| `429` | cuota excedida, `Retry-After`, sin cuerpo | `src/GeometriaFactory.Api/Endpoints/ResponseDocumentation.cs#L37-L46` |
| `404` del asistente apagado | sin cuerpo, como ruta no declarada | `src/GeometriaFactory.Api/Endpoints/ConceptEndpoints.cs#L38-L41` |
| `404`, `405`, `415` del protocolo | el borde no los toca: son del protocolo y no del producto | `src/GeometriaFactory.Api/Composition/ContractErrorHandler.cs#L31-L32` |

Señales que no son fallos (envío que no verifica → éxito con `Borrador`; listado vacío → colección vacía): `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L265-L272`. Lo que ninguna respuesta puede decir (RA-03): `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L274-L287`.

Los once códigos HTTP en uso (`200`, `201`, `204`, `400`, `401`, `403`, `404`, `409`, `429`, `500`, `503`; sin `422`): `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L139-L155`.

---

## §7 Guarda de cambio de contraseña pendiente (vista de la superficie)

| Aspecto | Detalle | Cita |
| --- | --- | --- |
| Forma | Intermediario, no filtro por punto, para que un punto nuevo no quede afuera | `src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L12-L18` |
| Excepción única | `ExemptEndpointName = "ChangeOwnPassword"` (A-05) | `src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L20-L23`, `src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L44-L44` |
| Alcance | Sólo peticiones autenticadas; las anónimas pasan | `src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L63-L69` |
| Respuesta | `ErrorResponse` vía `ContractTranslation.Translate` (p. ej. `PASSWORD_CHANGE_REQUIRED`/403; cuenta inexistente o acceso previo al último cambio → 401 genérico) | `src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L87-L116` |

La admisión leída del almacén en cada petición, la revocación por `iat` y el origen de la marca son mecanismo de seguridad → 08.

---

## §8 Límite de tasa del contrato (`ContractRateLimiting`)

| Aspecto | Detalle | Cita |
| --- | --- | --- |
| Políticas | `contrato` (todo el grupo `/v1`) y `canje` (A-01) | `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L73-L83` |
| Partición `contrato` | `persona:{accountId}` si hay acceso firmado; si no, `origen:{dirección}` | `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L138-L145` |
| Partición `canje` | `canje:{dirección}` | `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L147-L148` |
| Ventana | Deslizante, 6 segmentos | `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L161-L166` |
| Rechazo | `429` con `Retry-After` en segundos | `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L131-L134` |
| Opciones (sección `RateLimiting`) | `WindowSeconds` 60, `PermitsPerPerson` 60, `PermitsPerAddress` 1200, `CredentialExchangePermitsPerAddress` 600, `CredentialFailuresPerAccount` 10, `CredentialFailureWindowSeconds` 900 | `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L217-L273` |
| Origen detrás de proxy | Sólo se cree a redes conocidas (`ForwardedHeaders:KnownNetworks`) | `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs#L86-L86` |
| Documento | Tabla de particiones y umbrales en Contratos-REST §4.1 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L177-L204` |

El límite de fallos por cuenta (`CredentialAttemptThrottle`) y la defensa contra la fuerza bruta → 08.

---

## §9 Documentación OpenAPI y explorador Scalar

| Aspecto | Detalle | Cita |
| --- | --- | --- |
| Rutas | `DocumentRoute = "/openapi/v1.json"`, `ExplorerRoute = "/documentacion"` | `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L37-L40` |
| Origen | Revierte la renuncia del intake a OpenAPI (etapa `g`); el documento se **genera** desde los puntos | `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L10-L16` |
| Publicación | Siempre en Development; fuera, sólo con `Documentacion:Publicada` (`Documentacion__Publicada=true`) | `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L43-L43`, `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L105-L115` |
| Esquema `Bearer` | HTTP `bearer`, formato JWT, en componentes | `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L60-L73` |
| Requisito por operación | Derivado de `IAuthorizeData` sin `IAllowAnonymous` (mesa 2026-09-14, R-08) | `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L53-L57`, `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L75-L91` |
| Explorador | Scalar, título «Fábrica de Geometría · superficie HTTP», documento `v1` | `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L117-L123` |
| Acceso | Después de la autorización, sin exigir acceso | `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L100-L104` |
| Respuestas declaradas | `ProducesContractErrors` declara `ErrorResponse` como `application/json`; no usa `ProducesProblem` porque la superficie no emite `ProblemDetails` | `src/GeometriaFactory.Api/Endpoints/ResponseDocumentation.cs#L9-L35` |

---

## §10 Instantánea `docs-as-code/api/`

### §10.1 `openapi-v1.json` (OpenAPI 3.1.1, `GeometriaFactory.Api | v1`, 15 rutas, 19 operaciones)

| Ruta | Operaciones | Rango |
| --- | --- | --- |
| `/salud` | GET | `docs-as-code/api/openapi-v1.json#L8-L38` |
| `/v1/auth/token` | POST | `docs-as-code/api/openapi-v1.json#L39-L112` |
| `/v1/cuentas` | POST, GET | `docs-as-code/api/openapi-v1.json#L113-L236` |
| `/v1/cuentas/administrador` | POST | `docs-as-code/api/openapi-v1.json#L237-L300` |
| `/v1/aprovisionamiento` | GET | `docs-as-code/api/openapi-v1.json#L301-L334` |
| `/v1/cuenta/contrasena` | POST | `docs-as-code/api/openapi-v1.json#L335-L408` |
| `/v1/cuentas/{id}/situacion` | POST | `docs-as-code/api/openapi-v1.json#L409-L528` |
| `/v1/cuentas/{id}` | DELETE | `docs-as-code/api/openapi-v1.json#L529-L631` |
| `/v1/cuentas/{id}/reseteo-de-contrasena` | POST | `docs-as-code/api/openapi-v1.json#L632-L731` |
| `/v1/trabajos` | POST, GET | `docs-as-code/api/openapi-v1.json#L732-L880` |
| `/v1/interpretaciones` | POST | `docs-as-code/api/openapi-v1.json#L881-L959` |
| `/v1/interpretaciones/pistas` | POST | `docs-as-code/api/openapi-v1.json#L960-L1038` |
| `/v1/trabajos/{id}` | POST, DELETE, GET | `docs-as-code/api/openapi-v1.json#L1039-L1307` |
| `/v1/trabajos/{id}/desenlace` | POST | `docs-as-code/api/openapi-v1.json#L1308-L1417` |
| `/v1/conceptos/consultas` | POST | `docs-as-code/api/openapi-v1.json#L1418-L1489` |
| `components.schemas` (36 esquemas) | — | `docs-as-code/api/openapi-v1.json#L1491-L2638` |
| `securitySchemes.Bearer` y `tags` | — | `docs-as-code/api/openapi-v1.json#L2639-L2653` |

Cabecera: `docs-as-code/api/openapi-v1.json#L1-L7`. Sin `servers` (se quitan al extraer). Qué commit la regeneró por última vez queda **no verificado**: la historia del inventario es por carpetas, no por archivo. El candidato es `ef51f05` (2026-11-11, asistente de conceptos), porque la instantánea ya trae `/v1/conceptos/consultas`.

### §10.2 `extraer-openapi.sh`

| Paso | Detalle | Cita |
| --- | --- | --- |
| Aislamiento (K-12) | Compila la Api en Release y la levanta como proceso local con almacén efímero, clave de firma descartable generada en el momento y puerto propio en la interfaz de bucle local (dirección no se transcribe); sin Docker | `docs-as-code/api/extraer-openapi.sh#L4-L6`, `docs-as-code/api/extraer-openapi.sh#L24-L38` |
| Entorno | `Production` con `Documentacion__Publicada=true`: describe la superficie que se despliega | `docs-as-code/api/extraer-openapi.sh#L26-L36` |
| Puerto | `GF_OPENAPI_PUERTO`, por omisión 5199 | `docs-as-code/api/extraer-openapi.sh#L8-L14` |
| Espera | Hasta 60 intentos de un segundo sobre `/openapi/v1.json` | `docs-as-code/api/extraer-openapi.sh#L40-L45` |
| Guarda | Falla si el registro nombra un contenedor `lab-geometria-*` | `docs-as-code/api/extraer-openapi.sh#L47-L48` |
| Formato | Quita `servers`, sangría 2, orden de claves de la Api | `docs-as-code/api/extraer-openapi.sh#L50-L56` |

### §10.3 `CHANGELOG-API.md` (FIC-GEO-007, Keep a Changelog 1.1.0)

| Aspecto | Detalle | Cita |
| --- | --- | --- |
| Metadatos | `status: borrador`, `origin: ia-generated`, `last_review: 2026-11-03`, `delivery: [publico]` | `docs-as-code/api/CHANGELOG-API.md#L1-L14` |
| Mantenimiento | Regenerada por el job `instantanea-openapi` de `.github/workflows/docs.yml` en cada push a `main`; PR automático desde `automatico/instantanea-openapi` (K-07); quien revisa agrega la entrada bajo «Sin publicar» | `docs-as-code/api/CHANGELOG-API.md#L22-L36` |
| Sin publicar | `summary` en «las 18 operaciones»; `servers` quitado | `docs-as-code/api/CHANGELOG-API.md#L38-L49` |
| Línea de base 2026-11-02 | «14 rutas y 18 operaciones», con las pistas incluidas | `docs-as-code/api/CHANGELOG-API.md#L51-L56` |

El job y su workflow → 12; el portal que publica la referencia → 21.

---

## §11 Contratos inter-unidad (nivel producto)

| CU | Versión · fecha | Declara | Tipos (correspondencia de este índice) | §6 errores |
| --- | --- | --- | --- | --- |
| CU-08001 | 1.9 · 2026-09-13 | Canje de credenciales y sesión | `CredentialExchangeRequest`, `SessionResponse` | `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08001-Contrato-De-Canje-De-Credenciales-Y-Sesion.md#L69-L78` |
| CU-08002 | 1.11 · 2026-09-14 | Administración de cuentas de alumno | `Account*`, `OwnPasswordChangeRequest` | `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08002-Contrato-De-Administracion-De-Cuentas.md#L74-L88` |
| CU-08003 | 1.6 · 2026-09-13 | Carga y edición del trabajo | `WorkSubmission*` | `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08003-Contrato-De-Carga-Y-Edicion-Del-Trabajo.md#L70-L91` |
| CU-08004 | 1.7 · 2026-09-13 | Listado de trabajos (proyección pobre) | `WorkListItem` | `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08004-Contrato-De-Listado-De-Trabajos.md#L67-L82` |
| CU-08005 | 1.6 · 2026-09-13 | Detalle del trabajo interpretado | `WorkDetailResponse`, `WorkPiece*`, `WorkObservation` | `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08005-Contrato-De-Detalle-Del-Trabajo-Interpretado.md#L70-L84` |
| CU-08006 | 1.10 · 2026-09-13 | Respuesta de error (transversal) | `ErrorResponse`, `ErrorDetail`, `ErrorCode` | `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08006-Contrato-De-Respuesta-De-Error.md#L66-L80` |
| CU-08007 | 1.4 · 2026-09-13 | Desenlace de la revisión | `WorkOutcome*`, `WorkOutcomeName` | `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08007-Contrato-De-Desenlace-De-La-Revision.md#L67-L76` |
| CU-08008 | 1.10 · 2026-09-13 | Reseteo y cambio obligatorio de contraseña | `PasswordReset*`, `AccountStatusChangeResponse` | `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08008-Contrato-De-Reseteo-Y-Cambio-Obligatorio-De-Contrasena.md#L76-L90` |

- La versión sale de la cabecera de cada CU (p. ej. `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08002-Contrato-De-Administracion-De-Cuentas.md#L5-L7`). La fecha de la tabla es la de esa versión en el control de cambios (p. ej. `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08002-Contrato-De-Administracion-De-Cuentas.md#L141-L141`), porque el campo «Fecha» de la cabecera quedó en agosto (ver 06 §14, D-18). Todos llevan una «§17 Compatibilidad de versión pública», numerada así por la regla aunque deje un hueco tras §11 (`SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08001-Contrato-De-Canje-De-Credenciales-Y-Sesion.md#L139-L145`).
- `README.md` 1.0 (2026-08-15): por qué viven en el nivel producto, conserva el prefijo `CU-`, cinco decisiones en `../Adrs/` (`SDD/Docs/Producto/Contratos-Inter-Unidad/README.md#L1-L12`, `SDD/Docs/Producto/Contratos-Inter-Unidad/README.md#L46-L60`).
- `Contratos-Abstractions.md` 1.4 (2026-09-14 según su control de cambios; la cabecera dice 2026-08-12) (`SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L202-L202`): familias de tipos, seis conjuntos cerrados, lo que ningún tipo lleva, códigos vivos y retirados (`TEXT_NOT_PARSEABLE`, `PASSWORD_NOT_SET`, `RESET_NOT_APPLICABLE_TO_PASSWORDLESS_ACCOUNT`), versionado (`SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L65-L98`, `SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L141-L153`, `SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L167-L181`).
- Los tipos de IA (`WorkHints*`, `Concepts/*`) no figuran en ningún contrato inter-unidad ni en `Contratos-Abstractions.md` (búsqueda de «concept», «hint» y «pista» sin resultados en la carpeta).
- La correspondencia CU → tipo es de este índice, deducida de nombres y propósitos; **no verificado** campo a campo.

---

## §12 Categoría 03-UX-UI-DX de la Api

| Documento | Versión · fecha | Qué aporta | Cita |
| --- | --- | --- | --- |
| `README.md` | 2.0 · 2026-08-16 | Variante DX (`tiene_ui_final` = false), cero wireframes, orden de lectura, omisiones | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/README.md#L48-L94` |
| `DX-Developer-Experience.md` | 2.2 · 2026-09-12 | Cuatro roles; superficie sólo HTTP; sin CORS, WebSockets ni puntos para navegador (RA-01); «esta capa decide cómo se dice, y no qué se dice»; RN-00003 y RN-00013 se rompen produciendo algo válido | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/DX-Developer-Experience.md#L29-L92` |
| íd., quick-start Api | — | `reset-db.sh`, `run-api.sh`, colección: 8 envíos, 6 `Pendiente` y 2 `Borrador` (colección → 13) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/DX-Developer-Experience.md#L359-L394` |
| `DX-Error-Messages.md` | 2.1 · 2026-08-29 | Qué pasó/por qué/qué hacer; tres familias empobrecidas; catálogo por categoría (entrada inválida, credencial, situación, facultad, recurso no visible, conflicto, no clasificado) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/DX-Error-Messages.md#L76-L86`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/DX-Error-Messages.md#L334-L402` |
| íd., cuadre | — | «16 + 1 = 17» códigos y «16 + 2 = 18» entradas | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/DX-Error-Messages.md#L933-L933` |
| `Guia-Onboarding-Developer.md` | 2.1 · 2026-08-29 | Primera hora: prerrequisitos, primer ejemplo, diagnóstico, «las tres cosas que no fallan» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Guia-Onboarding-Developer.md#L33-L35`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Guia-Onboarding-Developer.md#L201-L206`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Guia-Onboarding-Developer.md#L503-L505`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Guia-Onboarding-Developer.md#L645-L650` |
| `Glosario-UX.md` | 2.1 · 2026-08-29 | Términos acuñados («superficie pública de la pieza de datos», «consumidor de la superficie»), polisemias | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L73-L82` |

Los cuatro documentos cubren también Domain, Application e Infrastructure en subsecciones propias; este índice toma sólo la parte de la Api. Versión y fecha según el control de cambios de cada uno: el README quedó en la 2.0 del 2026-08-16; `DX-Error-Messages`, la guía y el glosario, en la 2.1 del 2026-08-29 (renombre R-3a); y `DX-Developer-Experience` llegó a la 2.2 del 2026-09-12, que sólo retira la premisa «no hay clientes de terceros» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/DX-Developer-Experience.md#L873-L873`). Ninguno nombra `/v1`, OpenAPI ni los puntos de IA (ver 06 §14).

---

## §13 Versionado y deprecación del contrato

### §13.1 Clases de cambio (Contratos-REST §6)

| Cambio | Clase | Cita |
| --- | --- | --- |
| Quitar/renombrar un punto, cambiar su verbo o su papel o sacarlo de la guardia | Mayor | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L295-L296` |
| Cambiar el HTTP de un código, quitar un código o reciclar un retirado | Mayor | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L297-L298` |
| Cambiar una de las ocho filas de formato | Mayor | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L299-L299` |
| Agregar un punto / agregar un código | Menor | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L300-L301` |
| Corregir para cumplir lo declarado | Parche | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L302-L302` |

Dentro de un `MAJOR` no conviven dos formas de un punto (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L304-L304`).

### §13.2 Política de deprecación (`Estrategia-Versionado.md` §6.b, 2026-09-13)

| Aspecto | Regla |
| --- | --- |
| Cuándo se abre `/v{N+1}/` | Sólo por cambio Mayor del contrato REST |
| Convivencia mínima | Un cuatrimestre desde que `/v{N+1}/` entra a producción (`D-02`) |
| Aviso | Toda respuesta de `/v{N}/` (incluidos 401 y 429) lleva `Deprecation` y `Sunset` |
| Retiro | Fusión propia; `410 Gone`, sin redirección ni cuerpo |
| Cuántas conviven | Dos como máximo |
| Qué no se depreca | `/salud`, `/openapi/v1.json`, `/documentacion` |
| Materialización | No la fija la política |
| Caso vigente | Sólo `/v1/`, nada deprecado (medido el 2026-09-13) |

Fuente de la tabla: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L365-L379`; remisión desde el contrato en `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L135-L135`. MinVer, etiquetas y el resto de la estrategia → 12.

---

## §14 Divergencias y no verificable

| # | Tipo | Hallazgo | Citas |
| --- | --- | --- | --- |
| D-1 | contradicción | Recuento del conjunto cerrado: el código declara **16** constantes; su propia cabecera dice «quince… de los diecisiete vivos» y luego «Son dieciocho vivos»; Contratos-REST §5 cuenta 17; `Contratos-Abstractions.md` 18 en §5.1 y 17 en §4.2 | `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L16-L26`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L210-L210`, `SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L83-L83`, `SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L103-L128` |
| D-2 | divergencia | `STATE_FORBIDS_OUTCOME` (409) y `OUTCOME_ADMIN_ONLY` (403) están en Contratos-REST, `Contratos-Abstractions.md` y el catálogo DX, pero no en `ErrorCode.cs`; el código responde el desenlace no admitido con `STATE_FORBIDS_UPDATE` y la facultad del desenlace con `OPERATION_ADMIN_ONLY`. La cabecera de `ErrorCode.cs` todavía los atribuye a una etapa `h` futura, aunque A-15 ya existe | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L226-L227`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/DX-Error-Messages.md#L372-L372`, `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L246-L253`, `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L154-L156`, `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L20-L23` |
| D-3 | divergencia | `EMAIL_DOMAIN_NOT_ADMITTED` (desde 2026-09-14) no tiene fila en la tabla de §5 de Contratos-REST, que sigue en 17 filas | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L75-L77`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L234-L234` |
| D-4 | contradicción | Agregar un código al conjunto cerrado: «Menor» en Contratos-REST §6 y en el comentario de `ErrorCode.cs`; «Mayor» en `Contratos-Abstractions.md` §6 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L301-L301`, `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L47-L48`, `SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L175-L175` |
| D-5 | divergencia | Nombres de campo: el documento manda «sin transformación de estilo», pero el documento generado (desde el serializador real) usa camelCase; en la Api no hay `PropertyNamingPolicy` configurada (búsqueda en `src/GeometriaFactory.Api/`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L63-L63`, `docs-as-code/api/openapi-v1.json#L1993-L2003` |
| D-6 | no verificado | «Lectura estricta: campo desconocido → 400»: no se encontró `UnmappedMemberHandling` ni configuración equivalente en `src/GeometriaFactory.Api/`. Tampoco hay un límite de tamaño de cuerpo configurado en `src/` ni en `deploy/` (la fila de tamaño de §2.2 dice «tomado de configuración»). No se ejecutó ninguna prueba que lo confirme o lo niegue | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L67-L68` |
| D-7 | obsoleto | Contratos-REST §2.1 sigue diciendo que no hay descripción formal y que emitirla crearía una segunda fuente; desde la etapa `g` hay OpenAPI generado y desde noviembre una instantánea versionada | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L46-L54`, `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L10-L16`, `docs-as-code/api/CHANGELOG-API.md#L51-L56` |
| D-8 | obsoleto | `CHANGELOG-API.md` habla de «14 rutas y 18 operaciones»; la instantánea tiene 15 rutas y 19 operaciones (incluye `/v1/conceptos/consultas`) y el registro no tiene entrada para ese punto; qué commit la regeneró no se verificó | `docs-as-code/api/CHANGELOG-API.md#L42-L44`, `docs-as-code/api/openapi-v1.json#L1418-L1489` |
| D-9 | divergencia | Códigos por punto, documento contra código: A-05 en Contratos-REST `200, 400, 401` (el código declara también 403); A-09 incluye `400` en el documento y no en el código; A-07/A-08 suman `409` (y A-07 `503`) en el código por los apartamientos declarados; IA-V3 figura con `200, 401, 404` y el código declara además `403` y `500` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L84-L88`, `src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L355-L355`, `src/GeometriaFactory.Api/Endpoints/CommissionAccountEndpoints.cs#L173-L173`, `src/GeometriaFactory.Api/Endpoints/CommissionAccountEndpoints.cs#L281-L281`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L99-L99`, `src/GeometriaFactory.Api/Endpoints/ConceptEndpoints.cs#L55-L56` |
| D-10 | contradicción | Puntos sin acceso firmado: el código publica 6 anónimos (A-05 incluido); Contratos-REST dice cinco en §3 y, en §4.1, «cuatro anónimos» más la forma sin sesión de A-05; el comentario de la guarda dice cuatro (sin A-17) | `src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L59-L61`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L101-L101`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L186-L186` |
| D-11 | obsoleto | CU-08001 §17: «No hay versionado de rutas porque no hay consumidores de terceros»; la premisa la superó BT-00027 y la superficie va bajo `/v1/` | `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08001-Contrato-De-Canje-De-Credenciales-Y-Sesion.md#L145-L145`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L335-L335` |
| D-12 | obsoleto | 03-UX-UI-DX (2026-08-16): «catorce de sus quince rutas todavía no están decididas», «no hay integradores externos… por eso no hay versionado de rutas», «sus quince puntos de acceso»; `DX-Developer-Experience` 2.2 retiró la premisa de terceros pero sigue con «catorce de las quince rutas son propuesta derivada»; hoy son 19 operaciones, 18 bajo `/v1` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/README.md#L54-L54`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/README.md#L91-L91`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L79-L79`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/DX-Developer-Experience.md#L51-L51` |
| D-13 | hueco | Los puntos y tipos de IA (pistas, conceptos) no están en `Definicion-Superficie-HTTP.md` ni en los contratos inter-unidad; Contratos-REST los admite como `IA-V1`/`IA-V3` sin identificador `A-NN` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L99-L99`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L103-L103`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Superficie-HTTP.md#L66-L66` |
| D-14 | obsoleto | Comentarios del código: `Translation.StatusCode` dice «los diez de la superficie» (son once con `429`); `ContractRoutePrefix` habla de «los cinco contratos de punto» (hoy se mapean cinco grupos más `/salud`); `ContractErrorHandler` habla de «dos respuestas sin código» en §5.1, que desde el `429` son tres | `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L53-L53`, `src/GeometriaFactory.Api/Endpoints/ContractRoutePrefix.cs#L7-L8`, `src/GeometriaFactory.Api/Composition/ContractErrorHandler.cs#L25-L27`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L238-L238` |
| D-15 | otro | En el control de cambios de Contratos-REST la fila 1.13 está antes que la 1.12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L340-L341` |
| D-16 | no verificado | Que la instantánea esté al día con el código en 9cc8e3a: se comprobaron las 15 rutas, el esquema `assistantAi` y los 13 requisitos `Bearer`, pero no se regeneró el documento (hace falta compilar y levantar la Api) | `docs-as-code/api/openapi-v1.json#L1967-L1992` |
| D-17 | obsoleto | La trazabilidad de Contratos-REST (§7) sigue en «Diecisiete» puntos (A-01 a A-18) y «Diecisiete» códigos vivos: no suma IA-V1 ni IA-V3, ni `EMAIL_DOMAIN_NOT_ADMITTED` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L313-L315` |
| D-18 | obsoleto | Fechas de cabecera desactualizadas: en los nueve documentos de `Contratos-Inter-Unidad/` el campo «Fecha» quedó en agosto, aunque la versión vigente es del 2026-09-13 o del 2026-09-14 según su control de cambios. En 03-UX-UI-DX pasa lo mismo con cuatro de los cinco (dicen 2026-08-16; sus versiones son del 2026-08-29 o del 2026-09-12) | `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08001-Contrato-De-Canje-De-Credenciales-Y-Sesion.md#L7-L7`, `SDD/Docs/Producto/Contratos-Inter-Unidad/CU-08001-Contrato-De-Canje-De-Credenciales-Y-Sesion.md#L127-L127`, `SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L8-L8`, `SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L202-L202`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/DX-Developer-Experience.md#L8-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/DX-Developer-Experience.md#L873-L873` |

Puntos abiertos que la propia superficie declara (rutas derivadas salvo el canje, 500/503 bajo un código, tamaño del cuerpo sin fuente, vigencia del acceso): `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Superficie-HTTP.md#L235-L246`; lista consolidada → 03.

---

## §15 Fuentes

- `src/GeometriaFactory.Api/Endpoints/*.cs`
- `src/GeometriaFactory.Api/Composition/ApiDocumentation.cs`
- `src/GeometriaFactory.Api/Composition/ContractErrorHandler.cs`
- `src/GeometriaFactory.Api/Composition/ContractRateLimiting.cs`
- `src/GeometriaFactory.Contracts/GeometriaFactory.Contracts.csproj`
- `src/GeometriaFactory.Contracts/Accounts/*.cs`
- `src/GeometriaFactory.Contracts/Works/*.cs`
- `src/GeometriaFactory.Contracts/Concepts/*.cs`
- `src/GeometriaFactory.Contracts/Service/*.cs`
- `src/GeometriaFactory.Contracts/Errors/*.cs`
- `SDD/Docs/Producto/Contratos-Inter-Unidad/*.md`
- `SDD/Docs/Producto/Contratos-Inter-Unidad/_legacy/**` (10 archivos; no se indexan → 17)
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/_legacy/**` (18 archivos; no se indexan → 17)
- `docs-as-code/api/openapi-v1.json`
- `docs-as-code/api/CHANGELOG-API.md`
- `docs-as-code/api/extraer-openapi.sh`
