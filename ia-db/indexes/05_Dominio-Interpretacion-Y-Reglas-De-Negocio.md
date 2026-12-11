# 05 · Dominio, interpretación del texto y reglas de negocio

> **Propósito:** ubicar las entidades, los conjuntos cerrados, los invariantes INV, las reglas de negocio RN y conceptuales RC, las máquinas de estado, los casos de uso funcionales de la unidad Api y su realización en Domain y Application, la interpretación del texto del alumno con su verificación declarado/derivado y el caso de uso de pistas sobre observaciones.
> **Fuente primaria:** código `src/GeometriaFactory.Domain/`, `src/GeometriaFactory.Application/Works/`, `src/GeometriaFactory.Application/Ports/`, `src/GeometriaFactory.Application/ApplicationResult.cs` y `src/GeometriaFactory.Infrastructure/Figures/`; documentos `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/`. Rutas relativas a la raíz del repo.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** guardia de admisión, credenciales, casos de uso de cuentas y códigos de Application (→ 08); persistencia y esquema (→ 07); traducción a HTTP y contratos (→ 06); proyectos, composición y reloj (→ 04); pantallas (→ 09); visor (→ 10); adaptadores de IA, asistente de conceptos y ensayos (→ 20); intake y capacidades F-n (→ 02); glosario y norma de nombres (→ 14); ADR (→ 15); `_legacy/` y migraciones (→ 17).

## §1 Mapa del dominio

### §1.1 Documentos de la especificación funcional

| Documento | Qué contiene | Cita |
| --- | --- | --- |
| Especificación funcional (1051 líneas) | Alcance por proyecto (§1), catálogo de CU por capa (§5), reglas por capa (§6), matrices NB→CU→RN→US (§7), catálogo de las 16 RN (§12.1), puertos (§13.1), pertenencia y facultad (§14.1), puertos de Infrastructure (§15.1) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L183-L272` |
| Modelo de dominio (426) | 5 entidades (§2), cardinalidades (§3), 9 invariantes y correspondencia con las RN (§4), tres máquinas de estado (§5), semántica derivada (§6), fronteras (§7) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L15-L40` |
| Contrato del validador (167) | Trampas T1–T4 (§2), qué devuelve (§3), garantías G-1..G-7 (§4), tipos (§5), escenarios (§6), batería (§7), frontera con el visor (§8), puntos abiertos (§9) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Contrato-Del-Validador-De-Figuras.md#L15-L29` |
| Modelo conceptual (188) | Decisiones de almacenamiento, 5 entidades, conjuntos cerrados, 7 RC, puntos abiertos | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/Modelo-Conceptual.md#L15-L33` |
| Superficie HTTP (267) | 16 puntos de acceso, 11 códigos de respuesta, traducción de 17 códigos (→ 06) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Superficie-HTTP.md#L66-L76` |
| Glosario funcional (504) | Términos acuñados, con más de un referente y referenciados (→ 14) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L59-L60` |
| README de la carpeta (123) | Los nueve CU, orden de lectura, artefactos omitidos | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/README.md#L60-L81` |
| RN-02001..02016 | Un archivo por regla, enunciado en §1 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02001-Administrador-Unico-Y-Papeles-Fijos.md#L27-L30` |
| RC-06001..06007 | Un archivo por regla conceptual | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/reglas-conceptuales-de-modelo/RC-06001-Texto-Original-Escrito-Una-Sola-Vez.md#L15-L18` |
| CU-00021..00029 | Un archivo por capacidad, «de la persona al almacén» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L199-L207` |
| Operaciones internas CU-06001, CU-06002 | Interpretar y verificar (viven en 05-Arquitectura-Tecnica, → 04) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06001-Interpretar-El-Texto-Original-Y-Reconstruir-Las-Piezas.md#L71-L75` |

### §1.2 Código del dominio

```
src/GeometriaFactory.Domain/            cero dependencias salientes (puerta BT-04)
├── Entities/   Account · Work · Piece · Component · Observation
├── Guards/     DomainResult · Admission
└── Values/     FigureType · WorkStatus · WorkOutcome · WorkOperation · Role
                AccountStatus · ComponentRole · ObservationKind · EmailIdentity · ConditionCode
src/GeometriaFactory.Application/
├── ApplicationResult.cs
├── Ports/      IWorkRepository · IAccountRepository · IFigureValidator · ISystemClock
│               FigureInterpretation · TextNode · IObservationHintWriter + tipos de pistas
│               IConceptAnswerWriter · IConceptCorpus · IConceptTraceStore (→ 20)
└── Works/      LoadAndEdit · Consult · Review · Delete · Resolve · ExplainObservations + DTO
src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs   (631 líneas)
```

Domain sin referencias de proyecto ni paquetes: `src/GeometriaFactory.Domain/GeometriaFactory.Domain.csproj#L3-L7`.

## §2 Entidades (`src/GeometriaFactory.Domain/Entities/`)

| Entidad | Término | Atributos principales | Operaciones | Cita |
| --- | --- | --- | --- | --- |
| `Account` | Cuenta (alumno o administrador) | `Id`, `Email`, `NormalizedEmail`, `FirstName`, `LastName`, `Role`, `Status`, `PasswordHash?`, `MustChangePassword`, `CreatedAt`, `CredentialChangedAt?` | `ConfigureAdministrator`, `Register`, `Enable`, `Block`, `AdmitDeletion`, `ResetPassword`, `ReplaceCredential`, `EvaluateAdmission` | `src/GeometriaFactory.Domain/Entities/Account.cs#L51-L98` |
| `Work` | Trabajo | `Id`, `OwnerId`, `Name`, `DeclaredDate` (texto del alumno), `Description?`, `OriginalJson`, `Status`, `AdministratorComment?`, `RootFigureCount?`, `Pieces`, `Observations`, `CreatedAt`, `UpdatedAt` | `Create`, `Edit`, `AdoptInterpretation`, `Submit`, `ApplyOutcome`, `ResolveStudentAccess`, `ResolveAdministratorScope` | `src/GeometriaFactory.Domain/Entities/Work.cs#L65-L122` |
| `Piece` | Pieza (identidad = posición) | `Position`, `Type`, `DeclaredArea/DerivedArea`, `DeclaredVolume/DerivedVolume`, `Components`, `DeclaredLength/Width/Radius` (sólo planas raíz) | `Reconstruct` | `src/GeometriaFactory.Domain/Entities/Piece.cs#L37-L73` |
| `Component` | Componente | `Position`, `Role`, `Type`, `DeclaredLength/Width/Radius/Area` | `Declare` | `src/GeometriaFactory.Domain/Entities/Component.cs#L29-L47` |
| `Observation` | Observación | `Kind`, `PiecePosition?`, `Field`, `DeclaredValue?`, `DerivedValue?` | `ValidationErrorAt`, `ValueDiscrepancyAt` | `src/GeometriaFactory.Domain/Entities/Observation.cs#L39-L57` |

Precisiones de código:

| Tema | Comportamiento | Cita |
| --- | --- | --- |
| Pieza: posición estable y con huecos | No se recalcula; el conjunto de piezas admite huecos; declarado y derivado conviven sin juzgarse; `null` = «no lo trae o no aplica», no cero | `src/GeometriaFactory.Domain/Entities/Piece.cs#L12-L26` |
| Pieza: medidas propias | Sólo las planas del conjunto raíz las llevan (E-7); nulas en volumétricas | `src/GeometriaFactory.Domain/Entities/Piece.cs#L56-L66` |
| Observación de error | Sin valores; posición nula sólo para conjunto vacío o texto ilegible | `src/GeometriaFactory.Domain/Entities/Observation.cs#L58-L73` |
| Observación de advertencia | Siempre con los dos valores | `src/GeometriaFactory.Domain/Entities/Observation.cs#L76-L90` |
| Correo | `NormalizedEmail = Trim().ToUpperInvariant()` | `src/GeometriaFactory.Domain/Values/EmailIdentity.cs#L19-L20` |
| Administrador nace | `Enabled`, con hash y marca levantada | `src/GeometriaFactory.Domain/Entities/Account.cs#L117-L172` |
| Alumno nace | `Pending`, sin hash y sin marca; rechaza credencial y papel administrador | `src/GeometriaFactory.Domain/Entities/Account.cs#L199-L254` |
| Trabajo nace | `Draft`, texto adoptado sin `Trim`, `RootFigureCount` nulo, sin piezas | `src/GeometriaFactory.Domain/Entities/Work.cs#L141-L194` |
| Reedición | Sólo en `Draft`; descarta entera la interpretación anterior | `src/GeometriaFactory.Domain/Entities/Work.cs#L209-L251` |

Cardinalidades (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L162-L187`):

```
Alumno   1 ── 0..N Trabajo
Trabajo  1 ── 0..N Pieza  1 ── 0..N Componente
Trabajo  1 ── 0..N Observación ··· 0..1 Pieza (por posición; sin posición = trabajo entero)
Trabajo  1 ── 0..1 comentario del administrador (atributo, no entidad)
```

## §3 Valores y conjuntos cerrados (`src/GeometriaFactory.Domain/Values/`)

| Enum / clase | Miembros (código = valor) | Etiqueta de dominio | Cita |
| --- | --- | --- | --- |
| `FigureType` | `Cylinder`=1, `Cube`=2, `Orthohedron`=3, `Rectangle`=4, `Square`=5, `Circle`=6, `DevelopedRectangle`=7 | Cilindro … RectanguloDesarrollado (sólo componente) | `src/GeometriaFactory.Domain/Values/FigureType.cs#L22-L46` |
| `WorkStatus` | `Draft`=1, `Submitted`=2, `Approved`=3, `Rejected`=4 | Borrador, **Pendiente**, **Finalizado**, Rechazado | `src/GeometriaFactory.Domain/Values/WorkStatus.cs#L10-L22` |
| `WorkOutcome` | `Approve`=1, `Reject`=2 | Aprobar, Rechazar | `src/GeometriaFactory.Domain/Values/WorkOutcome.cs#L16-L22` |
| `WorkOperation` | `View`=1, `Edit`=2, `Delete`=3 | Ver, editar, eliminar | `src/GeometriaFactory.Domain/Values/WorkOperation.cs#L16-L25` |
| `Role` | `Student`=1, `Administrator`=2 | Alumno, Administrador | `src/GeometriaFactory.Domain/Values/Role.cs#L12-L18` |
| `AccountStatus` | `Pending`=1, `Enabled`=2, `Blocked`=3 | Pendiente, Habilitado, Bloqueado | `src/GeometriaFactory.Domain/Values/AccountStatus.cs#L11-L20` |
| `ComponentRole` | `Cap`=1, `Face`=2, `Base`=3, `Lateral`=4, `Side`=5 | Tapa, Cara, Base, Lateral, Lado | `src/GeometriaFactory.Domain/Values/ComponentRole.cs#L18-L33` |
| `ObservationKind` | `Warning`=1, `ValidationError`=2 | Advertencia, Error de validación | `src/GeometriaFactory.Domain/Values/ObservationKind.cs#L9-L15` |

El código dice `Submitted`/`Approved` y el corpus `Pendiente`/`Finalizado`; la etiqueta va en el XML-doc (`src/GeometriaFactory.Domain/Values/WorkStatus.cs#L12-L21`). «Pendiente» nombra dos cosas (cuenta y trabajo) y se califica siempre (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/Modelo-Conceptual.md#L134-L143`). Norma de nombres → 14.

### §3.1 Códigos de condición del dominio (37)

Transcriptos, no acuñados, del catálogo de `GeometriaFactory-Domain/03` (42 códigos; aquí se escriben sólo los que alguna operación produce); el nombre inglés sale de la norma de nomenclatura §6.8.1 (`src/GeometriaFactory.Domain/Values/ConditionCode.cs#L3-L25`). Los cuatro de la etapa `f` traen el nombre fijado por F-03 (`src/GeometriaFactory.Domain/Values/ConditionCode.cs#L95-L98`).

| Etapa | Códigos | Cita |
| --- | --- | --- |
| `c` (12) | `REQUIRED_FIELD_MISSING`, `ADMINISTRATOR_ALREADY_CONFIGURED`, `EMAIL_UNIQUENESS_NOT_VERIFIED`, `SETUP_WITHOUT_CREDENTIAL`, `INITIAL_STATUS_NOT_NEGOTIABLE`, `ACCOUNT_NOT_ENABLED_FOR_CREDENTIAL`, `CREDENTIAL_ALREADY_SET`, `CURRENT_CREDENTIAL_NOT_VERIFIED`, `EMPTY_DERIVED_VALUE`, `ACCOUNT_PENDING`, `ACCOUNT_BLOCKED`, `PASSWORD_CHANGE_PENDING` | `src/GeometriaFactory.Domain/Values/ConditionCode.cs#L28-L62` |
| `d` (7) | `CREDENTIAL_NOT_ALLOWED_ON_REGISTRATION`, `ADMINISTRATOR_ROLE_OUTSIDE_THIS_PATH`, `ACCOUNT_TRANSITION_NOT_ALLOWED`, `ENABLE_WITHOUT_TEMPORARY_CREDENTIAL`, `DELETION_WITHOUT_WORK_CASCADE`, `OPERATION_NOT_APPLICABLE_TO_ADMINISTRATOR_ACCOUNT` (uno solo para las cinco operaciones), `RESET_WITH_WORK_CASCADE` | `src/GeometriaFactory.Domain/Values/ConditionCode.cs#L64-L93` |
| `f` (4) | `OBSERVATION_ON_MISSING_PIECE`, `ERROR_WITHOUT_LOCATION`, `WARNING_MISSING_BOTH_VALUES`, `UNKNOWN_OBSERVATION_KIND` | `src/GeometriaFactory.Domain/Values/ConditionCode.cs#L95-L123` |
| `e` (14) | `WORK_WITHOUT_OWNER`, `ORIGINAL_JSON_ALTERED`, `EDIT_OUTSIDE_DRAFT`, `WORK_NOT_FOUND_FOR_REQUESTER`, `OPERATION_OUTSIDE_DRAFT`, `UNKNOWN_OPERATION`, `WORK_OUTSIDE_ADMINISTRATOR_SCOPE`, `SCOPE_REQUIRES_ADMINISTRATOR_ROLE`, `SUBMISSION_OUTSIDE_DRAFT`, `SUBMISSION_WITHOUT_PARSE_RESULT`, `TRANSITION_FROM_TERMINAL_STATUS`, `OUTCOME_OUTSIDE_SUBMITTED`, `OUTCOME_REQUIRES_ADMINISTRATOR_ROLE`, `UNKNOWN_OUTCOME` | `src/GeometriaFactory.Domain/Values/ConditionCode.cs#L125-L189` |

Los códigos de Application (`WORK_NOT_FOUND`, `REQUESTER_NOT_DECLARED`, `ADMINISTRATOR_ROLE_REQUIRED`, `ACCOUNT_NOT_FOUND`, `UNRECOGNIZED_ROLE`, …) viven en `Accounts/` (→ 08); aquí sólo se ve dónde los usan los casos de uso de trabajos (ver 05 §9.3). Su traducción a HTTP → 06.

## §4 Resultados sin excepciones de negocio

| Tipo | Forma | Cita |
| --- | --- | --- |
| `DomainResult` / `DomainResult<T>` | `Succeeded`, `Value?`, `ConditionCode?`; `Applied()` / `Rejected(code)` | `src/GeometriaFactory.Domain/Guards/DomainResult.cs#L14-L64` |
| `Admission` | `IsAdmissible`, `Reason?` (un solo motivo) | `src/GeometriaFactory.Domain/Guards/Admission.cs#L11-L32` |
| `ApplicationResult` / `ApplicationResult<T>` | Igual que `DomainResult` | `src/GeometriaFactory.Application/ApplicationResult.cs#L12-L58` |
| `ApplicationResult<T>.Rejected(code, context)` | Rechazo que transporta el estado actual del trabajo; el valor es contexto, no éxito | `src/GeometriaFactory.Application/ApplicationResult.cs#L60-L80` |

`Account.EvaluateAdmission`: `Pending` → `ACCOUNT_PENDING`, `Blocked` → `ACCOUNT_BLOCKED`, marca puesta → `PASSWORD_CHANGE_PENDING` (`src/GeometriaFactory.Domain/Entities/Account.cs#L470-L476`). Uso en la guardia → 08.

## §5 Invariantes INV-01..09

Viven en el modelo de dominio §4.1 (sin archivo propio) y se transcriben del intake §17.1.P.2 · GeometriaFactory-Domain (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L193-L207`; tabla del intake `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L791-L799`).

| INV | Enunciado (resumido) | RN | Dónde lo sostiene el código |
| --- | --- | --- | --- |
| INV-01 | Correo del alumno único en el sistema | RN-02002 | El dominio exige `emailUniquenessVerified` (`src/GeometriaFactory.Domain/Entities/Account.cs#L217-L220`); la verificación es de Application (→ 08) |
| INV-02 | Un alumno sólo accede a sus trabajos | RN-02003 | `ResolveStudentAccess` (`src/GeometriaFactory.Domain/Entities/Work.cs#L462-L481`) |
| INV-03 | Lo que elimina un alumno estaba en `Borrador` y era suyo | RN-02004 | idem, `Edit`/`Delete` fuera de `Draft` → `OPERATION_OUTSIDE_DRAFT` |
| INV-04 | `Finalizado` implica texto sin errores (puede tener advertencias) | RN-02005 | `Submit` (`src/GeometriaFactory.Domain/Entities/Work.cs#L367-L394`) |
| INV-05 | Exactamente un administrador; alta sólo si no hay ninguno | RN-02001 | `ConfigureAdministrator` exige la ausencia declarada (`src/GeometriaFactory.Domain/Entities/Account.cs#L135-L138`) |
| INV-06 | Cuenta `Pendiente` o `Bloqueado` no obtiene acceso | RN-02006 | `EvaluateAdmission` |
| INV-07 | `Finalizado` y `Rechazado` no cambian de estado ni contenido | RN-02010 | `IsTerminal` (`src/GeometriaFactory.Domain/Entities/Work.cs#L516-L516`) |
| INV-08 | Cuenta administrador siempre `Habilitado`, sin baja; alumno nace `Pendiente` | RN-02001, RN-02006 | `OPERATION_NOT_APPLICABLE_TO_ADMINISTRATOR_ACCOUNT` en `Enable`, `Block`, `AdmitDeletion`, `ResetPassword` (`src/GeometriaFactory.Domain/Entities/Account.cs#L276-L415`) |
| INV-09 | Con la marca puesta sólo se cambia la propia contraseña | RN-02012, RN-02013, RN-02016 | `EvaluateAdmission`; la marca sólo baja en `ReplaceCredential` (`src/GeometriaFactory.Domain/Entities/Account.cs#L429-L459`) |

INV-08 lo propuso la categoría y lo adoptó el PO (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L219-L227`). INV-03 está acotado al alumno porque el administrador elimina en cualquier estado (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L217-L217`).

## §6 Reglas de negocio RN-02001..02016

Catálogo con invariante y CU de dominio: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L919-L947`. Enunciado en §1 de cada archivo (líneas 27-30).

| RN | Enunciado (resumido) | INV | Cita |
| --- | --- | --- | --- |
| RN-02001 | Un solo administrador; papeles cerrados `Alumno`/`Administrador` | INV-05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02001-Administrador-Unico-Y-Papeles-Fijos.md#L27-L30` |
| RN-02002 | Correo del alumno único | INV-01 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02002-Correo-Del-Alumno-Unico.md#L27-L30` |
| RN-02003 | Trabajo ajeno indistinguible de inexistente | INV-02 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02003-Trabajo-Ajeno-Indistinguible-De-Inexistente.md#L27-L30` |
| RN-02004 | Alumno elimina sólo en `Borrador`; administrador cualquier trabajo que ve, borrado físico | INV-03 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02004-Eliminacion-Acotada-Al-Borrador.md#L27-L30` |
| RN-02005 | Sin errores de interpretación para pasar a `Pendiente`; advertencias no bloquean | INV-04 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02005-Finalizacion-Sin-Errores-De-Validacion.md#L27-L30` |
| RN-02006 | Cuenta `Pendiente` o `Bloqueado` sin acceso, con motivo informado | INV-06 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02006-Cuenta-Pendiente-O-Bloqueada-Sin-Acceso.md#L27-L30` |
| RN-02007 | Baja arrastra todos los trabajos, irreversible, con correo escrito como confirmación | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02007-Baja-Con-Arrastre-Y-Confirmacion-Escrita.md#L27-L30` |
| RN-02008 | Texto original íntegro, carácter por carácter | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02008-Texto-Original-Conservado-Integro.md#L27-L30` |
| RN-02009 | Todo error atribuible indica posición y campo; nada genérico | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02009-Observacion-De-Error-Con-Posicion-Y-Campo.md#L27-L30` |
| RN-02010 | Desenlace sólo del administrador, sólo desde `Pendiente`, terminal | INV-07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02010-Desenlace-Exclusivo-Del-Administrador-Y-Terminalidad.md#L27-L30` |
| RN-02011 | El administrador no ve borradores | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02011-El-Administrador-No-Ve-Los-Borradores.md#L27-L30` |
| RN-02012 | Reseteo conserva cuenta y trabajos; pone la marca | INV-09 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02012-Reseteo-Conserva-La-Cuenta-Y-Sus-Trabajos.md#L27-L30` |
| RN-02013 | Con la provisoria sin cambiar, sólo se puede cambiarla | INV-09 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02013-Cambio-Forzado-Antes-De-Toda-Otra-Capacidad.md#L27-L30` |
| RN-02014 | La provisoria la produce el sistema, no adivinable ni repetida | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02014-Provisoria-Producida-Por-El-Sistema.md#L27-L30` |
| RN-02015 | Resetear no exige cuenta habilitada; no es transición | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02015-Reseteo-Independiente-Del-Estado-De-Cuenta.md#L27-L30` |
| RN-02016 | Habilitar produce la provisoria y pone la marca | INV-09 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/RN-02016-Habilitar-Produce-La-Provisoria.md#L27-L30` |

Seis RN sin invariante (07, 08, 09, 11, 14, 15), con motivo declarado (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L229-L249`). Dónde se ejerce cada RN por capa: Api `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L275-L299`, Application `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L300-L326`, Infrastructure `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L327-L351`.

### §6.1 Reglas en el código de trabajos

| RN | Punto de código | Cita |
| --- | --- | --- |
| RN-02003 | Ajeno o inexistente → mismo `WORK_NOT_FOUND_FOR_REQUESTER`; el rechazo de pertenencia no transporta contexto | `src/GeometriaFactory.Application/Works/LoadAndEditOwnWorkUseCase.cs#L163-L183` |
| RN-02004 | Alumno por `ResolveStudentAccess(Delete)`, administrador por `ResolveAdministratorScope(Delete)`; motivo de inexistencia según el papel | `src/GeometriaFactory.Application/Works/DeleteWorkUseCase.cs#L50-L87` |
| RN-02005 | `Status = validationErrorsDeclared ? Draft : Submitted` | `src/GeometriaFactory.Domain/Entities/Work.cs#L389-L391` |
| RN-02008 | `originalJsonPreservedDeclared: true` declarado en el sitio; sin `Trim` | `src/GeometriaFactory.Application/Works/LoadAndEditOwnWorkUseCase.cs#L105-L114` |
| RN-02009 | Posición fuera de rango → `OBSERVATION_ON_MISSING_PIECE`; error sin campo o sin posición habiendo figuras → `ERROR_WITHOUT_LOCATION` | `src/GeometriaFactory.Domain/Entities/Work.cs#L299-L322` |
| RN-02010 | Terminal → `TRANSITION_FROM_TERMINAL_STATUS`; fuera de `Submitted` → `OUTCOME_OUTSIDE_SUBMITTED`; papel → `OUTCOME_REQUIRES_ADMINISTRATOR_ROLE` (en ese orden) | `src/GeometriaFactory.Domain/Entities/Work.cs#L414-L446` |
| RN-02011 | `StatusOutsideAdministratorScope = Draft` → `WORK_OUTSIDE_ADMINISTRATOR_SCOPE` | `src/GeometriaFactory.Domain/Entities/Work.cs#L494-L513` |

## §7 Reglas conceptuales de modelo RC-06001..06007

Tabla con el CU de Infrastructure que las cumple: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/Modelo-Conceptual.md#L145-L157`. Materialización en el esquema → 07.

| RC | Regla | Cita |
| --- | --- | --- |
| RC-06001 | El texto original se escribe una vez y no se reescribe | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/reglas-conceptuales-de-modelo/RC-06001-Texto-Original-Escrito-Una-Sola-Vez.md#L15-L18` |
| RC-06002 | Identidad posicional de la pieza; las posiciones no se compactan | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/reglas-conceptuales-de-modelo/RC-06002-Identidad-Posicional-De-La-Pieza.md#L15-L20` |
| RC-06003 | Declarado y derivado por separado | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/reglas-conceptuales-de-modelo/RC-06003-Valor-Declarado-Y-Derivado-Por-Separado.md#L15-L18` |
| RC-06004 | La familia plana/volumétrica no se persiste: se deriva del tipo | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/reglas-conceptuales-de-modelo/RC-06004-La-Familia-No-Se-Persiste.md#L15-L18` |
| RC-06005 | Retiro físico; la baja arrastra todo en una unidad de trabajo | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/reglas-conceptuales-de-modelo/RC-06005-Retiro-Fisico-Con-Arrastre.md#L15-L18` |
| RC-06006 | Tres tiempos: `Fecha` del alumno, creación y modificación del reloj; ninguna fecha dentro del texto | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/reglas-conceptuales-de-modelo/RC-06006-Tres-Sellos-De-Tiempo-Distintos.md#L15-L25` |
| RC-06007 | La marca no es estado de cuenta; el comentario no es observación | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/reglas-conceptuales-de-modelo/RC-06007-La-Marca-No-Es-Un-Estado-De-Cuenta.md#L15-L21` |

## §8 Máquinas de estado

Fuente: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L253-L358`.

### §8.1 Trabajo

```
(alta) ─► Borrador ──envío sin errores de validación──► Pendiente (Submitted)
            │  ▲ reedición / envío con errores               │
            └──┘                                  administrador: Approve ─► Finalizado (terminal)
Borrador ─► (eliminado por el alumno)                           Reject  ─► Rechazado  (terminal)
Pendiente/Finalizado/Rechazado ─► (eliminado por el administrador, borrado físico)
```

| Estado | Edita alumno | Elimina alumno | Ve el administrador | Comentario |
| --- | --- | --- | --- | --- |
| Borrador | Sí | Sí | No (RN-02011) | — |
| Pendiente | No | No | Sí | — |
| Finalizado / Rechazado | No | No | Sí | opcional |

Tabla literal del intake §4.2: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L324-L331`. El validador no decide el estado: entrega observaciones y el dominio resuelve (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Contrato-Del-Validador-De-Figuras.md#L51-L61`). Enviar es la única acción de guardado: crear y reeditar interpretan y envían en el mismo acto (`src/GeometriaFactory.Application/Works/LoadAndEditOwnWorkUseCase.cs#L64-L84`).

### §8.2 Cuenta

| Desde → Hacia | Sobre | Efecto en código | Regla |
| --- | --- | --- | --- |
| — → Pendiente | Alumno | `Register`: sin hash, sin marca | CU-02001 |
| — → Habilitado | Administrador | `ConfigureAdministrator`, una sola vez | CU-02012, INV-05 |
| Pendiente/Bloqueado → Habilitado | Alumno | `Enable`: fija la provisoria y pone la marca; si ya está `Enabled`, no hace nada (FA-02) | RN-02016 |
| Habilitado → Bloqueado | Alumno | `Block`; desde otro estado → `ACCOUNT_TRANSITION_NOT_ALLOWED` | F-03 |
| Cualquiera → (baja) | Alumno | `AdmitDeletion` exige arrastre declarado | RN-02007 |
| Reseteo (no es transición) | Alumno | `ResetPassword`: hash nuevo + marca; rechaza arrastre | RN-02012, RN-02015 |

Cita del código: `src/GeometriaFactory.Domain/Entities/Account.cs#L276-L415`. Tabla documental: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L277-L282`. Mecánica de provisoria y hash → 08.

### §8.3 Marca de cambio de contraseña pendiente

Levantada al nacer (los dos caminos) → Puesta por habilitación, rehabilitación o reseteo → Levantada sólo por `ReplaceCredential` de la propia cuenta, que además exige cuenta `Enabled`, hash previo y credencial vigente verificada (`src/GeometriaFactory.Domain/Entities/Account.cs#L429-L459`; doc `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L335-L357`).

## §9 Casos de uso

### §9.1 Funcionales de la Api (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/`)

| CU | Capacidad | Realización en Application | Propósito |
| --- | --- | --- | --- |
| CU-00021 | Dar de alta una cuenta de alumno | `RegisterAccountUseCase` (→ 08) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00021-Dar-De-Alta-Una-Cuenta-De-Alumno.md#L33-L54` |
| CU-00022 | Ingresar y sostener la sesión | `ResolveSignInUseCase`, `ChangeOwnPasswordUseCase` (→ 08) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00022-Ingresar-Al-Laboratorio-Y-Sostener-La-Sesion.md#L33-L60` |
| CU-00023 | Gobernar las cuentas de la comisión | `GovernCommissionAccountsUseCase` (→ 08) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00023-Gobernar-Las-Cuentas-De-La-Comision.md#L33-L67` |
| CU-00024 | Resetear la contraseña de un alumno | `ResetStudentPasswordUseCase` (→ 08) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00024-Resetear-La-Contrasena-De-Un-Alumno.md#L33-L60` |
| CU-00025 | Configurar el administrador en el primer arranque | `ConfigureAdministratorUseCase` (→ 08) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00025-Configurar-La-Cuenta-De-Administrador-En-El-Primer-Arranque.md#L33-L69` |
| CU-00026 | Enviar un trabajo y ver sus observaciones | `LoadAndEditOwnWorkUseCase` (`LoadAsync`, `EditAsync`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00026-Enviar-Un-Trabajo-Y-Ver-Sus-Observaciones.md#L33-L61` |
| CU-00027 | Eliminar un trabajo | `DeleteWorkUseCase` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00027-Eliminar-Un-Trabajo.md#L33-L58` |
| CU-00028 | Consultar listado y detalle | `ConsultOwnWorksUseCase`, `ReviewCommissionWorksUseCase` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00028-Consultar-El-Listado-Y-El-Detalle-De-Los-Trabajos.md#L33-L67` |
| CU-00029 | Dar desenlace a la revisión | `ResolveWorkUseCase` (→ `WorkResolution`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00029-Dar-Desenlace-A-La-Revision.md#L33-L54` |

Nueve CU, uno por capacidad; eran doce antes de la consolidación 8.5 (cuatro se reubicaron fuera de la categoría) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L199-L207`; migración → 17).

### §9.2 Contratos por capa

| Proyecto | Rango | Cantidad | Remiten a | Cita |
| --- | --- | --- | --- | --- |
| Domain | CU-02001..02013 | 13 | CU-00021..00029 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L214-L232` |
| Application | CU-04001..04011 | 11 | CU-00021..00029 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L238-L254` |
| Infrastructure | CU-06001..06010 | 10 | `05-Arquitectura-Tecnica/Operaciones-Internas/` (aquí 06001–06002; resto → 07, 08, 04) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L256-L272` |

### §9.3 Casos de uso de trabajos (`src/GeometriaFactory.Application/Works/`)

| Clase · método | Orden de comprobaciones y motivos | Cita |
| --- | --- | --- |
| `LoadAndEditOwnWorkUseCase.LoadAsync` | Sello del reloj → `Work.Create` → interpretar y enviar → `AddAsync`; ningún rechazo escribe | `src/GeometriaFactory.Application/Works/LoadAndEditOwnWorkUseCase.cs#L94-L138` |
| `LoadAndEditOwnWorkUseCase.EditAsync` | Solicitante vacío → `WORK_WITHOUT_OWNER`; inexistente → `WORK_NOT_FOUND_FOR_REQUESTER`; `ResolveStudentAccess(Edit)` (fuera de borrador con contexto); `Edit` → reinterpretar → `UpdateAsync` | `src/GeometriaFactory.Application/Works/LoadAndEditOwnWorkUseCase.cs#L149-L213` |
| `ConsultOwnWorksUseCase.ListAsync` / `DetailAsync` | Sin solicitante → `REQUESTER_NOT_DECLARED` sin tocar el repositorio; detalle con `ResolveStudentAccess(View)`; dueño ausente → mismo «no encontrado» | `src/GeometriaFactory.Application/Works/ConsultOwnWorksUseCase.cs#L38-L95` |
| `ReviewCommissionWorksUseCase.ListAsync` / `DetailAsync` | No administrador → `ADMINISTRATOR_ROLE_REQUIRED` sin consultar; filtro por alumno inexistente → `ACCOUNT_NOT_FOUND`; detalle con `ResolveAdministratorScope(View)` | `src/GeometriaFactory.Application/Works/ReviewCommissionWorksUseCase.cs#L47-L116` |
| `DeleteWorkUseCase.ExecuteAsync` | Papel indefinido → `UNRECOGNIZED_ROLE`; inexistente → `WORK_NOT_FOUND` (adm.) o `WORK_NOT_FOUND_FOR_REQUESTER` (alumno); devuelve el estado retirado | `src/GeometriaFactory.Application/Works/DeleteWorkUseCase.cs#L44-L87` |
| `ResolveWorkUseCase.ExecuteAsync` | Papel indefinido → `UNRECOGNIZED_ROLE`; nombre distinto de `Approve`/`Reject` → `UNKNOWN_OUTCOME` (traducción de borde); inexistente → `WORK_NOT_FOUND`; `ApplyOutcome` con contexto si el rechazo es por estado | `src/GeometriaFactory.Application/Works/ResolveWorkUseCase.cs#L47-L109` |
| `ExplainObservationsUseCase.ExplainAsync` | Pistas sobre advertencias (ver 05 §12) | `src/GeometriaFactory.Application/Works/ExplainObservationsUseCase.cs#L45-L76` |

### §9.4 Tipos de transferencia

| Tipo | Contenido | Cita |
| --- | --- | --- |
| `WorkListEntry` | Id, nombre, fecha declarada, estado, dueño (id, correo, nombre, apellido); sin piezas | `src/GeometriaFactory.Application/Works/WorkListEntry.cs#L37-L45` |
| `WorkDetail` | Todo el trabajo + dueño + `RootFigureCount`, piezas y observaciones **guardadas** (no se reinterpreta) | `src/GeometriaFactory.Application/Works/WorkDetail.cs#L39-L83` |
| `WorkOutcomeSnapshot` | Id, estado, sello, observaciones opcionales | `src/GeometriaFactory.Application/Works/WorkOutcomeSnapshot.cs#L24-L28` |
| `WorkResolution` | Id, estado, `ResolvedAt` | `src/GeometriaFactory.Application/Works/ResolveWorkUseCase.cs#L116-L116` |
| `ExplainedObservations` / `ObservationHints` | Interpretación intacta + pistas por índice de observación | `src/GeometriaFactory.Application/Works/ExplainedObservations.cs#L9-L14` |

## §10 Puertos de Application (`src/GeometriaFactory.Application/Ports/`)

| Puerto / tipo | Rol | Adaptador | Cita |
| --- | --- | --- | --- |
| `IWorkRepository` | `FindByIdAsync`, `AddAsync`, `UpdateAsync`, `RemoveAsync`, `ListOwnedByAsync`, `ListInAdministratorScopeAsync` | → 07 | `src/GeometriaFactory.Application/Ports/IWorkRepository.cs#L35-L91` |
| `IAccountRepository` | Por correo normalizado, por id, existe administrador, correo registrado, listar, altas y bajas | → 07 | `src/GeometriaFactory.Application/Ports/IAccountRepository.cs#L28-L68` |
| `IFigureValidator` | `Interpret(originalJson)` sincrónico, sin red; texto mal escrito = resultado (G-6, G-7) | `LocalFigureValidator` | `src/GeometriaFactory.Application/Ports/IFigureValidator.cs#L14-L31` |
| `FigureInterpretation` | Cantidad de figuras raíz + piezas + observaciones + árbol | — | `src/GeometriaFactory.Application/Ports/FigureInterpretation.cs#L27-L68` |
| `TextNode` / `TextNodeKind` | Árbol del texto tal como se escribió, con el mismo índice que la escena (F-13) | — | `src/GeometriaFactory.Application/Ports/TextNode.cs#L3-L25` |
| `ISystemClock` | `UtcNow` en UTC; el dominio no lee el reloj | → 04 | `src/GeometriaFactory.Application/Ports/ISystemClock.cs#L12-L16` |
| `IObservationHintWriter` | `WriteAsync` (modelo) y `TemplateFor` (plantilla); nunca recibe el texto del alumno | → 20 | `src/GeometriaFactory.Application/Ports/IObservationHintWriter.cs#L3-L27` |
| `ObservationHintRequest` | Tipo, campo, declarado, sentido; el derivado viaja sólo para el filtro | — | `src/GeometriaFactory.Application/Ports/ObservationHintRequest.cs#L5-L25` |
| `HintResult`, `HintResultKind`, `Hints`, `HintOrigin`, `DiscrepancyDirection` | `Ok`/`Degraded`/`Rejected`, siempre con pistas; tres niveles; origen `Model`/`Template`; `Above`/`Below` | — | `src/GeometriaFactory.Application/Ports/HintResult.cs#L3-L43` |
| `IConceptAnswerWriter`, `IConceptCorpus`, `IConceptTraceStore` | Asistente de conceptos (huella sin texto ni persona) | → 20 | `src/GeometriaFactory.Application/Ports/IConceptTraceStore.cs#L5-L23` |

Tipos de pistas: `src/GeometriaFactory.Application/Ports/Hints.cs#L7-L7`, `src/GeometriaFactory.Application/Ports/HintResultKind.cs#L4-L13`, `src/GeometriaFactory.Application/Ports/HintOrigin.cs#L4-L10`, `src/GeometriaFactory.Application/Ports/DiscrepancyDirection.cs#L4-L10`, `src/GeometriaFactory.Application/Ports/IConceptAnswerWriter.cs#L9-L22`, `src/GeometriaFactory.Application/Ports/IConceptCorpus.cs#L5-L16`.

## §11 Interpretación del texto y verificación (validador local)

Código `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L37-L631`; contrato `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Contrato-Del-Validador-De-Figuras.md#L38-L160`; operaciones internas CU-06001 y CU-06002 (→ 04).

### §11.1 Las trampas del formato

| Id | Trampa | Tratamiento en el código | Cita |
| --- | --- | --- | --- |
| T1 | Ortoedro emite `Tapas` donde se espera `Bases` | `Bases` y `Tapas` → `ComponentRole.Base` | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L487-L495` |
| T2 | Comas finales y comentarios | `AllowTrailingCommas = true`, `CommentHandling = Skip` | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L72-L77` |
| T3 | Caras del cubo `Cuadrado` o `Rectangulo` | `TryReadComponentType` acepta ambos y conserva el tipo | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L589-L610` |
| T4 | Valores declarados erróneos (cubo 4·l², ortoedro sin largo) | Sólo advertencia con los dos valores | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L311-L324` |
| (5.ª) | `0.00` presente es legible (existencia, no veracidad) | `TryReadNumber` lo acepta | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L550-L555` |

Contrato de las trampas: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Contrato-Del-Validador-De-Figuras.md#L44-L49`.

### §11.2 Lectura (CU-06001)

| Caso | Comportamiento | Cita |
| --- | --- | --- |
| No es JSON ni con tolerancia (FA-04) | 0 figuras, 1 error campo `Texto` sin posición, árbol nulo | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L84-L98` |
| Raíz objeto (E-3, E-4) | Una figura suelta; derivación declarada de la etapa `f` | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L104-L113` |
| Raíz ni array ni objeto, o array vacío (FA-03) | 0 figuras, 1 error campo `Texto` | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L115-L130` |
| Recorrido | Un defecto no corta (G-2); posición reservada (G-3) | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L135-L149` |
| Árbol | Se arma desde la raíz, no desde las piezas: incluye las fallidas | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L151-L158` |
| Figura no objeto, `Tipo` ausente o desconocido (FA-01/02) | Error con posición y campo `Tipo` | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L242-L253` |
| Componente ilegible (E-8) | Error con posición y el campo que falló | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L268-L276` |
| Dimensión propia ilegible | Error con posición y campo (`Largo`, `Ancho`, `Radio`, `Altura`, `Area`, `Volumen`) | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L282-L292` |
| Dimensión ausente o `null` | No es error: valor nulo («ausente no es ilegible») | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L528-L564` |
| Campo `Texto` para lo no atribuible | Derivación declarada de la etapa `f` | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L60-L70` |

Tipos de pieza: `Cilindro`, `Cubo`, `Ortoedro`, `Rectangulo`, `Cuadrado`, `Circulo` (`src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L566-L587`). `RectanguloDesarrollado` sólo como componente (`src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L593-L610`). Claves de componente: Cilindro `Tapas`+`Lado`; Cubo `Caras`; Ortoedro `Bases`/`Tapas`+`Laterales`; planas sin componentes (`src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L487-L495`).

### §11.3 Verificación (CU-06002)

| Aspecto | Valor | Cita |
| --- | --- | --- |
| Tolerancia | Absoluta `0.01` (`ComparisonTolerance`); sale del redondeo a dos decimales | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L38-L50` |
| Operador | Estricto: advierte si `|d − D| > 0.01`; con «≥» el cilindro de E-1 (diferencia exacta 0.01) daría una tercera advertencia | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L334-L337` |
| Sin los dos valores | No se compara | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L325-L333` |
| Área derivada | Planas: `l·a` o `π·r²`; volumétricas: **suma de áreas declaradas de los componentes**, sólo con conjunto completo | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L338-L369` |
| Volumen derivado | De las dimensiones: cubo `l³`, cilindro `π·r²·h` (h = `Largo` del lado), ortoedro `l·a·h` | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L388-L419` |
| Altura del ortoedro | `Altura` si viene; si no, la dimensión del lateral que no es lado de la base (E-1 vs E-7) | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L370-L387` |
| Conjunto completo | Cubo: alguna cara; cilindro: tapa y lado; ortoedro: base y lateral | `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L468-L477` |

Doc del modelo: tolerancia 0.01 absoluta y nunca igualdad (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Modelo-De-Dominio.md#L359-L369`).

### §11.4 Garantías y frontera con el visor

G-1 texto intacto, G-2 un defecto no corta, G-3 posición reservada, G-4 nada genérico, G-5 valor erróneo = advertencia, G-6 sin red ni configuración, G-7 texto mal escrito = resultado (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Contrato-Del-Validador-De-Figuras.md#L63-L77`). El validador decide si el trabajo verifica; el visor sólo qué puede dibujar (`UNREADABLE_DIMENSION` es del visor, → 10) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Contrato-Del-Validador-De-Figuras.md#L135-L149`). Puntos abiertos: alcance del conjunto de tipos, área de volumétricas, tamaño máximo del texto (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Contrato-Del-Validador-De-Figuras.md#L151-L159`).

### §11.5 Adopción en el dominio (`Work.AdoptInterpretation`)

Orden: terminal → `TRANSITION_FROM_TERMINAL_STATUS`; cantidad negativa → `REQUIRED_FIELD_MISSING`; posición de pieza u observación fuera de `[0, rootFigureCount)` → `OBSERVATION_ON_MISSING_PIECE`; especie fuera del conjunto → `UNKNOWN_OBSERVATION_KIND` (antes de contar errores); error sin ubicación → `ERROR_WITHOUT_LOCATION`; advertencia sin los dos valores → `WARNING_MISSING_BOTH_VALUES` (`src/GeometriaFactory.Domain/Entities/Work.cs#L277-L341`).

## §12 Pistas sobre observaciones (`ExplainObservationsUseCase`, nuevo en 5.0)

Agregado por EXP-0002 T2 (commit d151de5, 2026-11-02); adaptador y especificación V1 → 20.

| Regla | Comportamiento | Cita |
| --- | --- | --- |
| El validador decide | Corre `Interpret` y devuelve sus observaciones tal cual; la IA sólo agrega texto | `src/GeometriaFactory.Application/Works/ExplainObservationsUseCase.cs#L7-L24` |
| Lista permitida | Sólo advertencias con campo `Area` o `Volumen`, valores finitos y distintos, pieza existente y tipo definido | `src/GeometriaFactory.Application/Works/ExplainObservationsUseCase.cs#L81-L104` |
| Campo que viaja | Se toma de la constante, no de la observación | `src/GeometriaFactory.Application/Works/ExplainObservationsUseCase.cs#L105-L110` |
| Tope por pedido (REQ-IA-10) | Las primeras `maxObservations` al redactor; el resto, plantilla sin modelo; llamadas de a una | `src/GeometriaFactory.Application/Works/ExplainObservationsUseCase.cs#L53-L72` |
| Tope en la composición | La raíz de composición lo construye con `AI:MaxObservations` (5 por defecto); configuración → 04, 20 | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L305-L308`, `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L60-L60` |
| Sentido | `Above` si declarado > derivado, si no `Below` | `src/GeometriaFactory.Application/Works/ExplainObservationsUseCase.cs#L108-L110` |
| Qué viaja al modelo | Tipo, campo, declarado y sentido; nunca el texto del alumno ni el derivado | `src/GeometriaFactory.Application/Ports/ObservationHintRequest.cs#L5-L19` |
| Falla del modelo | No lanza: `Degraded` o `Rejected` con plantilla; el motivo es categoría, nunca el texto rechazado | `src/GeometriaFactory.Application/Ports/IObservationHintWriter.cs#L14-L20`, `src/GeometriaFactory.Application/Ports/HintResult.cs#L3-L10` |

## §13 Escenarios de datos E-1..E-8

Transcriptos en el intake §20 (→ 02) y desglosados en el contrato §6 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Contrato-Del-Validador-De-Figuras.md#L97-L104`). Colección de peticiones → 13; batería de pruebas → 11.

| Esc. | Contenido | Ejercita | Resultado esperado |
| --- | --- | --- | --- |
| E-1 | Semilla: `Cilindro(3,3)`, `Cubo(3)`, `Ortoedro(7,7,21)` | Camino completo, operador estricto | 3 piezas, 2 advertencias: área del cubo 36 vs 54; volumen del ortoedro 343 vs 1029 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1506-L1508`) |
| E-2 | `Ortoedro(7,7,21)` como lo emite el programa | T1 + T2 + T4 | 1 pieza, 2 bases desde `Tapas`, 4 laterales; 1 advertencia de volumen |
| E-3 | `Cubo(3)` de Ejemplo1, caras `Cuadrado` | T3, T4 | 1 advertencia de área (36.00 vs 54.00) |
| E-4 | `Cubo(3)` de Ejemplo2, caras `Rectangulo` | T3, criterio negativo | 0 observaciones |
| E-5 | Cubo válido en 0, tipo desconocido en 1 | RN-02009, RN-02005 | 1 error posición 1 campo `Tipo`; la 0 se reconstruye; queda `Borrador` |
| E-6 | `Rectangulo` con `Largo: 0.00` | Existencia vs veracidad | Se interpreta; nunca error |
| E-7 | Seis tipos, `Bases` en el ortoedro | Cobertura de tipos | 6 piezas, 0 errores |
| E-8 | Ortoedro válido + cubo con `"Largo": "3,50"` | Dimensión no legible (decisión del PO, intake 1.12) | 1 error posición 1 campo `Largo` |

Batería obligatoria: 9 casos de RT §11 más la fila 10 «dimensión no legible» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Contrato-Del-Validador-De-Figuras.md#L110-L133`).

## §14 Consulta rápida

| Pregunta | Ir a |
| --- | --- |
| ¿Cuándo pasa un trabajo a Pendiente? | `Work.Submit`, RN-02005, ver 05 §8.1 |
| ¿Por qué un ajeno da «no encontrado»? | `Work.ResolveStudentAccess`, RN-02003, ver 05 §6.1 |
| ¿Qué ve el administrador? | `Work.ResolveAdministratorScope`, RN-02011 |
| ¿Cómo se deriva el área de un cilindro? | Suma de áreas declaradas de tapas y lado, ver 05 §11.3 |
| ¿Qué pasa con un `0.00`? | Se lee y se compara; nunca error, ver 05 §11.1 |
| ¿Qué datos van al modelo de IA? | Tipo, campo, declarado, sentido, ver 05 §12 |
| ¿Qué es la marca? | `Account.MustChangePassword`, RC-06007, ver 05 §8.3 |

## §15 Divergencias y no verificable

| # | Tipo | Hallazgo | Citas |
| --- | --- | --- | --- |
| D1 | Divergencia | CU-06001 FA-05 exige error por dimensión **ausente**; el código devuelve nulo sin observación («ausente no es ilegible») | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06001-Interpretar-El-Texto-Original-Y-Reconstruir-Las-Piezas.md#L75-L75`, `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L528-L548` |
| D2 | Divergencia | `ORIGINAL_JSON_MISSING` y `PARSE_RESULT_UNAVAILABLE` (CU-06001 §6) y `PIECE_SET_NOT_REBUILT` (CU-06002 §6) no existen en `src/` (búsqueda sin resultados). Texto vacío: el contrato lo da como `ORIGINAL_JSON_MISSING`; el código lo trata como ilegible (1 observación `Texto`); nulo lanza `ArgumentNullException` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06001-Interpretar-El-Texto-Original-Y-Reconstruir-Las-Piezas.md#L83-L84`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06002-Verificar-Los-Valores-Declarados-Contra-Los-Derivados.md#L76-L76`, `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L80-L98` |
| D3 | Divergencia | CU-00026 §6 y CA-12 piden `SUBMISSION_OUTSIDE_DRAFT` (Pendiente) y `TRANSITION_FROM_TERMINAL_STATUS` (Finalizado/Rechazado) en el reenvío; `EditAsync` corta antes con `ResolveStudentAccess(Edit)` y devuelve `OPERATION_OUTSIDE_DRAFT` en los tres casos. En la superficie los tres salen como `STATE_FORBIDS_UPDATE` 409 con el estado actual en el mensaje (el contrato da el mismo código a los dos motivos): la diferencia es del motivo interno, no del código de respuesta (→ 06) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00026-Enviar-Un-Trabajo-Y-Ver-Sus-Observaciones.md#L135-L136`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00026-Enviar-Un-Trabajo-Y-Ver-Sus-Observaciones.md#L179-L179`, `src/GeometriaFactory.Application/Works/LoadAndEditOwnWorkUseCase.cs#L172-L183`, `src/GeometriaFactory.Domain/Entities/Work.cs#L475-L478`, `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L298-L300`, `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L272-L279` |
| D4 | Divergencia | CU-00026 §6 nombra `MALFORMED_PIECE_SET` y `MALFORMED_OBSERVATION` (incluye posición repetida, tipo desconocido, familia contradictoria); el dominio usa los cuatro códigos de la etapa `f` y **no** rechaza posiciones repetidas ni comprueba el tipo de pieza | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00026-Enviar-Un-Trabajo-Y-Ver-Sus-Observaciones.md#L139-L140`, `src/GeometriaFactory.Domain/Entities/Work.cs#L299-L330` |
| D5 | Divergencia | Especificación §14.1: Application corta la falta de facultad con `ADMINISTRATOR_ROLE_REQUIRED` antes del dominio, y la Superficie HTTP §3 exige papel `Administrador` en A-15. `ResolveWorkUseCase` no comprueba el papel, y el punto A-15 sólo lleva `RequireAuthorization()`: un alumno llega a `ApplyOutcome`, que evalúa el estado antes que el papel. Inferencia del código, sin prueba que la ejerza: un alumno que pide el desenlace de un trabajo ajeno recibiría 409 con el estado (`Borrador` o terminal) o 403 (`Pendiente`), y 404 sólo si no existe, lo que distinguiría ajeno de inexistente (RN-02003). La única prueba con papel alumno usa su propio trabajo en `Pendiente` (403) (→ 06, → 08) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L983-L983`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Superficie-HTTP.md#L89-L89`, `src/GeometriaFactory.Application/Works/ResolveWorkUseCase.cs#L54-L84`, `src/GeometriaFactory.Domain/Entities/Work.cs#L420-L434`, `src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L367-L415`, `tests/GeometriaFactory.Integration.Tests/WorkSurfaceTests.cs#L943-L960` |
| D6 | Divergencia | RC-06007: el comentario lleva fecha e identificador de quien lo dejó; `Work` sólo tiene `AdministratorComment` (texto) y `UpdatedAt` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/reglas-conceptuales-de-modelo/RC-06007-La-Marca-No-Es-Un-Estado-De-Cuenta.md#L20-L20`, `src/GeometriaFactory.Domain/Entities/Work.cs#L92-L98` |
| D7 | Divergencia | Modelo conceptual §7 da por abierto el criterio de comparación de correos; el código ya normaliza con `Trim().ToUpperInvariant()` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/Modelo-Conceptual.md#L176-L176`, `src/GeometriaFactory.Domain/Values/EmailIdentity.cs#L19-L20` |
| D8 | Obsoleto | La cabecera de `ConditionCode.cs` dice que «la etapa `c` ejerce» los códigos y que hay «treinta y tres» de las etapas `c`, `d` y `e` (no los 42 del catálogo), y da como pendientes ocho de la etapa `f` y uno inalcanzable. El archivo tiene 37: entraron cuatro de esos ocho. Los otros cuatro (`DECLARED_FAMILY_CONTRADICTS_TYPE`, `INVALID_PIECE_POSITION`, `REBUILD_ON_TERMINAL_WORK`, `UNKNOWN_PIECE_TYPE`) siguen sin existir en `src/` (ver D4) | `src/GeometriaFactory.Domain/Values/ConditionCode.cs#L3-L24`, `src/GeometriaFactory.Domain/Values/ConditionCode.cs#L95-L123` |
| D9 | Obsoleto | `FigureType.cs` remite a `IsPieceType` y a un predicado de familia que no existen en `src/` | `src/GeometriaFactory.Domain/Values/FigureType.cs#L8-L16` |
| D10 | Obsoleto | La Especificación conserva la numeración previa a 8.5: CU-00001..00012 en §1, §6.1 y §7.1, y RN-00003/RN-00013 en §6.1; §6.2 usa RN-04012..04016; §6.3 y §5.4 usan RN-06008/06009/06014. Son alias por capa que no existen como archivo (los vínculos apuntan a RN-020xx). Lo mismo pasa en la Superficie HTTP (columna CU de §3) y en el contrato del validador (E-5 cita RN-06009 y RN-06005) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L141-L147`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L279-L284`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L360-L362`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L304-L304`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L331-L331`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L266-L266`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Superficie-HTTP.md#L84-L89`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Definicion-Contrato-Del-Validador-De-Figuras.md#L101-L101` |
| D11 | Obsoleto | Los comentarios de Works citan la numeración vieja (`Application CU-05`, `Api CU-06`, `Api CU-07`, `RN-03`) | `src/GeometriaFactory.Application/Works/LoadAndEditOwnWorkUseCase.cs#L25-L25`, `src/GeometriaFactory.Application/Works/LoadAndEditOwnWorkUseCase.cs#L87-L87`, `src/GeometriaFactory.Application/Works/LoadAndEditOwnWorkUseCase.cs#L175-L178`, `src/GeometriaFactory.Application/Works/ReviewCommissionWorksUseCase.cs#L62-L64` |
| D12 | Forma | Especificación: subtítulos repetidos o con numeración de otra sección («7.1 Matriz» bajo §7.1, «5.1 Matriz» bajo §7.2); los CU saltan de §11 a «§17 Compatibilidad» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L354-L356`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L469-L471`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/CU-00026-Enviar-Un-Trabajo-Y-Ver-Sus-Observaciones.md#L222-L229` |
| H1 | Hueco | El caso de uso de pistas y los cuatro puertos nuevos (`IObservationHintWriter` y los tres de conceptos) no figuran en la especificación funcional: §13.1 declara sólo cuatro puertos, y ningún documento vigente de la carpeta menciona pistas | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L950-L959`, `src/GeometriaFactory.Application/Works/ExplainObservationsUseCase.cs#L25-L28` |

## §16 Fuentes

- `src/GeometriaFactory.Domain/**`
- `src/GeometriaFactory.Application/ApplicationResult.cs`
- `src/GeometriaFactory.Application/Ports/**`
- `src/GeometriaFactory.Application/Works/**`
- `src/GeometriaFactory.Infrastructure/Figures/**`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Casos-De-Uso/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Reglas-De-Negocio/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Modelo-Datos/**`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/**/_legacy/**` (72 archivos; contados, no indexados, → 17)
