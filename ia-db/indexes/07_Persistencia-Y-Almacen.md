# 07 · Persistencia: almacén SQLite, esquema, migraciones y respaldo
> **Propósito:** ubicar dónde y cómo el servicio guarda cuentas, trabajos y la huella del asistente de conceptos: el `DbContext` y su mapeo EF Core, los tres adaptadores de persistencia, el modelo lógico de datos, el linaje de seis migraciones, la preparación y la salud del almacén, y los guiones que lo ubican, generan transformaciones, vacían, respaldan y restituyen.
> **Fuente primaria:** `src/GeometriaFactory.Infrastructure/Persistence/` (código), `scripts/` (guiones del almacén) y `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md` (diseño); norma de respaldo y restitución en `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md` §11.1.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** composición y arranque en dos fases como arquitectura (→ 04); reglas RN/INV/RC del dominio (→ 05); ruta `/salud` y traducción de motivos a HTTP (→ 06); derivación de contraseñas y revocación de accesos (→ 08); baterías de prueba y puertas (→ 11); imagen, volúmenes y variables por entorno (→ 12); nomenclatura (→ 14); ADR como decisiones (→ 15); mesas que originaron hallazgos (→ 16); el asistente de conceptos que produce la huella (→ 20).

---

## §1 Mapa del dominio

### §1.1 Árbol de archivos

```text
src/GeometriaFactory.Infrastructure/Persistence/
├── GeometriaFactoryDbContext.cs        contexto EF Core; 3 DbSet; mapeo por ensamblado
├── Configurations/                     6 IEntityTypeConfiguration
│   ├── AccountConfiguration.cs         tabla Account
│   ├── WorkConfiguration.cs            tabla Work (+ colecciones Pieces/Observations)
│   ├── PieceConfiguration.cs           tabla Pieza
│   ├── ComponentConfiguration.cs       tabla Componente
│   ├── ObservationConfiguration.cs     tabla Observacion
│   └── ConceptTraceConfiguration.cs    tabla HuellaDeConsulta   (nuevo en 5.0)
├── ConceptTraceRow.cs                  fila de la huella         (nuevo en 5.0)
├── EfCoreAccountRepository.cs          adaptador de IAccountRepository
├── EfCoreWorkRepository.cs             adaptador de IWorkRepository
├── EfCoreConceptTraceStore.cs          adaptador de IConceptTraceStore (nuevo en 5.0)
├── StorePreparation.cs                 preparación al arrancar (CU-06010)
├── StoreHealth.cs                      salud viva del almacén
└── Migrations/                         6 migraciones + 6 .Designer.cs + snapshot + README.md
scripts/
├── store-path.sh                       resuelve la ruta (se sourcea)
├── migrate.sh                          GENERA una migración (no la aplica)
├── reset-db.sh                         borra el almacén con confirmación
├── respaldo-almacen.sh                 copia en caliente verificada
└── restaurar-almacen.sh                restitución con servicio detenido
```

### §1.2 Qué cambió desde la 4.0 (5f07b12 → 9cc8e3a)

| Cambio | Archivo | Fuente |
| --- | --- | --- |
| Tercer `DbSet`: `ConceptTraces` (REQ-IA-30) | `GeometriaFactoryDbContext` | `src/GeometriaFactory.Infrastructure/Persistence/GeometriaFactoryDbContext.cs#L36-L37` |
| Fila `ConceptTraceRow` (7 propiedades, sin texto libre ni persona) | nuevo | `src/GeometriaFactory.Infrastructure/Persistence/ConceptTraceRow.cs#L1-L22` |
| Mapeo a `HuellaDeConsulta` con columnas en castellano | nuevo | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ConceptTraceConfiguration.cs#L6-L23` |
| Adaptador `EfCoreConceptTraceStore` | nuevo | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreConceptTraceStore.cs#L5-L31` |
| Sexta migración `20261111113527_ConceptTrace` | nuevo | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20261111113527_ConceptTrace.cs#L9-L44` |
| Instantánea con la entidad de la huella | modificado | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/GeometriaFactoryDbContextModelSnapshot.cs#L245-L287` |

Ningún guion de `scripts/` del dominio cambió en el intervalo, y ninguna migración anterior se editó (sólo cambió la instantánea).

### §1.3 Piezas fuera del dominio que lo tocan

| Pieza | Relación con el almacén | Fuente |
| --- | --- | --- |
| `CompositionRoot` | Lee la cadena `Store`; detiene el arranque si falta; fuerza `Pooling=False`; registra `StorePreparation`, `StoreHealth` y los adaptadores como scoped (→ 04) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L96-L153` |
| Registro de la huella | `IConceptTraceStore` → `EfCoreConceptTraceStore`, scoped | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L331-L332` |
| `TwoPhaseStartup` | Invoca `PrepareAsync` antes de la escucha y guarda `StoreIsPrepared` | `src/GeometriaFactory.Api/Composition/TwoPhaseStartup.cs#L25-L34` |
| `HealthEndpoint` | `Ready = StoreIsPrepared && IsUsableAsync`; registra advertencia si no (→ 06) | `src/GeometriaFactory.Api/Endpoints/HealthEndpoint.cs#L60-L79` |
| `Program.cs` | Saltea la fase 1 en tiempo de diseño (`EF.IsDesignTime`) | `src/GeometriaFactory.Api/Program.cs#L28-L28` |
| Puerto de la huella | `ConceptTrace` (record) e `IConceptTraceStore.RecordAsync` | `src/GeometriaFactory.Application/Ports/IConceptTraceStore.cs#L5-L23` |
| Herramienta `dotnet-ef` | Local, versión fija `10.0.11`, `rollForward: false` (→ 12) | `.config/dotnet-tools.json#L1-L11` |
| Paquetes EF Core | `Microsoft.EntityFrameworkCore.Sqlite` y `.Design` `10.0.11` | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L20-L33` |

---

## §2 DbContext

| Aspecto | Valor | Fuente |
| --- | --- | --- |
| Ciclo de vida | Uno por operación (intake §17.3.P.4) | `src/GeometriaFactory.Infrastructure/Persistence/GeometriaFactoryDbContext.cs#L6-L9` |
| `DbSet` expuestos | `Accounts`, `Works`, `ConceptTraces`; Pieza/Componente/Observación sólo por navegación | `src/GeometriaFactory.Infrastructure/Persistence/GeometriaFactoryDbContext.cs#L30-L37` |
| Mapeo | `ApplyConfigurationsFromAssembly`: una configuración nueva entra sin registrarse a mano | `src/GeometriaFactory.Infrastructure/Persistence/GeometriaFactoryDbContext.cs#L19-L21` |
| `OnModelCreating` | Aplica el ensamblado y llama a la base | `src/GeometriaFactory.Infrastructure/Persistence/GeometriaFactoryDbContext.cs#L39-L46` |
| Proveedor | `UseSqlite(cadena;Pooling=False)` en la composición | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L135-L139` |
| Versión EF del modelo | `ProductVersion 10.0.11` en la instantánea y en los seis `.Designer.cs` | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/GeometriaFactoryDbContextModelSnapshot.cs#L18-L18` |

El comentario `remarks` del contexto sigue narrando las etapas `c` y `e` («las tres que faltan… siguen sin mapeo») y no menciona la huella (ver §9).

---

## §3 Esquema físico (código vigente)

### §3.1 Tablas, claves y columnas

| Entidad | Tabla | Clave | Columnas notables | Fuente |
| --- | --- | --- | --- | --- |
| `Account` | `Account` | `Id` (Guid) | `Email`, `NormalizedEmail`, `FirstName`, `LastName` requeridos; `Role` y `Status` como texto por nombre; `PasswordHash` nulable; `MustChangePassword` default `false`; `CreatedAt`; `CredentialChangedAt` nulable | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/AccountConfiguration.cs#L34-L62` |
| `Work` | `Work` | `Id` (Guid) | `OwnerId`, `Name`, `DeclaredDate` (texto, la escribe el alumno), `Description` nulable, `OriginalJson`, `Status` (texto), `AdministratorComment`, `RootFigureCount` nulable, `CreatedAt`/`UpdatedAt` con conversor `SortableMoment` | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L71-L111` |
| `Piece` | `Pieza` | `Id` sombra (Guid, generado) | `WorkId` sombra; `Position`; `Type` (texto); `DeclaredLength/Width/Radius`; `DeclaredArea`/`DerivedArea`; `DeclaredVolume`/`DerivedVolume` | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/PieceConfiguration.cs#L39-L62` |
| `Component` | `Componente` | `Id` sombra | `PieceId` sombra; `Position`; `Role` y `Type` (texto); `DeclaredLength/Width/Radius/Area` nulables | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ComponentConfiguration.cs#L34-L54` |
| `Observation` | `Observacion` | `Id` sombra | `WorkId` sombra; `Kind` (texto); `PiecePosition` nulable; `Field` requerido; `DeclaredValue`/`DerivedValue` nulables | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ObservationConfiguration.cs#L38-L54` |
| `ConceptTraceRow` | `HuellaDeConsulta` | `Id` (long, autoincremental) | `Anillo` (int), `Intencion` (≤48), `Forma` (int), `Resultado` (≤16), `VersionDelCorpus` (≤24), `Dia` (`DateOnly` como texto); todas requeridas | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ConceptTraceConfiguration.cs#L13-L21` |

Tipos físicos SQLite tal como los emiten las migraciones: identidades Guid y momentos como `TEXT`, enteros como `INTEGER`; `Work.CreatedAt`/`UpdatedAt` ya nacen como `TEXT` por el conversor (`src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260815222049_Work.cs#L14-L28`); `CredentialChangedAt` es `TEXT` nulable (`src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260914112430_CredentialChangedAt.cs#L12-L20`).

### §3.2 Índices

| Diseño | Nombre en el esquema | Tabla(columnas) | Tipo | Fuente |
| --- | --- | --- | --- | --- |
| IX-01 | `UX_Account_NormalizedEmail` | Account(NormalizedEmail) | único | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/AccountConfiguration.cs#L64-L66` |
| IX-02 | `UX_Account_SingleAdministrator` | Account(Role) | único parcial, filtro `"Role" = 'Administrator'` | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/AccountConfiguration.cs#L68-L71` |
| IX-03 | `IX_Work_Owner_Status` | Work(OwnerId, Status) | compuesto | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L113-L114` |
| IX-04 | `IX_Pieza_WorkId_Position` | Pieza(WorkId, Position) | único compuesto | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260816153319_Interpretation.cs#L96-L100` |
| IX-05 | `IX_Componente_PieceId` | Componente(PieceId) | simple (por convención de FK) | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260816153319_Interpretation.cs#L86-L89` |
| IX-06 | `IX_Observacion_WorkId` | Observacion(WorkId) | simple (por convención de FK) | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260816153319_Interpretation.cs#L91-L94` |
| — (sin diseño) | `IX_HuellaDeConsulta_Dia` | HuellaDeConsulta(Dia) | simple | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20261111113527_ConceptTrace.cs#L32-L35` |

### §3.3 Relaciones y arrastre del retiro

```text
Account 1 ──< Work            FK_Work_Account_OwnerId        Cascade   (RE-06; sin navegación en Work)
Work    1 ──< Pieza           FK_Pieza_Work_WorkId           Cascade   (RE-09; navegación por campo)
Pieza   1 ──< Componente      FK_Componente_Pieza_PieceId    Cascade   (RE-11; navegación por campo)
Work    1 ──< Observacion     FK_Observacion_Work_WorkId     Cascade   (RE-12; sin FK a Pieza)
HuellaDeConsulta               aislada: sin FK a cuenta ni a trabajo
```

| Relación | Fuente |
| --- | --- |
| Work → Account, sin propiedad de navegación (INV-02, `Domain ADR-06`) | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L116-L120` |
| Colecciones `Pieces` y `Observations` con `UsePropertyAccessMode(Field)` | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L121-L136` |
| `Components` de la pieza | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/PieceConfiguration.cs#L66-L71` |
| Nombres de FK y `ReferentialAction.Cascade` | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260816153319_Interpretation.cs#L29-L83` |
| Instantánea de relaciones | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/GeometriaFactoryDbContextModelSnapshot.cs#L289-L336` |

### §3.4 Decisiones de mapeo declaradas en el código

| Decisión | Motivo declarado | Fuente |
| --- | --- | --- |
| Conjuntos cerrados (papel, estados, tipos, especie) como texto **por nombre** | Guardar por posición ata el dato al orden de declaración | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/AccountConfiguration.cs#L12-L14` |
| Índices únicos como **segunda defensa** de INV-01/RN-02 e INV-05/RN-01 | La comprobación previa de aplicación no es garantía ante peticiones simultáneas | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/AccountConfiguration.cs#L16-L22` |
| `DeclaredDate` como texto, no momento | La escribe el alumno; no es un sello (`RC-06`) | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L17-L21` |
| `SortableMoment`: UTC, formato `O`, invariante | SQLite no ordena por `DateTimeOffset`; sin conversor el listado no se traduce | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L53-L65` |
| `Account.CreatedAt` **sin** conversor | Su migración ya estaba fusionada y ninguna consulta ordena cuentas por momento (decisión de la etapa `e`) | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L105-L109` |
| `OriginalJson` sin índice | No se consulta por contenido (`RC-01`, RN-08) | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L84-L86` |
| Pieza con clave propia + posición única | El motor necesita clave estable; el producto, que la posición no se compacte (`RC-06002`) | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/PieceConfiguration.cs#L11-L14` |
| Pieza con dimensiones propias | Las planas del conjunto raíz perdían su medida al guardar; nulas en volumétricas | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/PieceConfiguration.cs#L16-L25` |
| Familia no se guarda | Se deriva del tipo (`RC-06004`) | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/PieceConfiguration.cs#L27-L27` |
| Componentes persistidos pese a la redundancia | Son parte del ejercicio; se compensa no cargándolos en listados (intake §17.1.P.12) | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ComponentConfiguration.cs#L11-L13` |
| Dimensiones del componente en 3 columnas | **Apartamiento declarado** de §2.4 del modelo de datos | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ComponentConfiguration.cs#L15-L23` |
| Observación cuelga del trabajo, posición nulable | Observar figuras no reconstruidas; **apartamiento declarado** de §2.5 | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ObservationConfiguration.cs#L11-L24` |
| Par declarado/derivado nulable | Lo exige el dominio en la adopción (`RC-06003`) | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ObservationConfiguration.cs#L29-L30` |
| Huella sin texto libre ni persona; largos acotados a valores cerrados | REQ-IA-30 | `src/GeometriaFactory.Infrastructure/Persistence/ConceptTraceRow.cs#L3-L6` |

---

## §4 Adaptadores de persistencia

### §4.1 `EfCoreAccountRepository` (CU-05, `Infrastructure BT-09`)

| Miembro | Qué hace | Fuente |
| --- | --- | --- |
| `FindByNormalizedEmailAsync`, `FindByIdAsync` | `FirstOrDefaultAsync` por correo normalizado o id | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreAccountRepository.cs#L28-L36` |
| `AdministratorExistsAsync`, `EmailIsRegisteredAsync` | `AnyAsync` | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreAccountRepository.cs#L38-L44` |
| `AddAsync`, `UpdateAsync` | Una confirmación por operación | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreAccountRepository.cs#L46-L60` |
| `ListAsync` | Orden por correo normalizado (decisión de la etapa `d`, ninguna fuente fija orden) | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreAccountRepository.cs#L62-L75` |
| `RemoveAsync` | Retira **explícitamente** los trabajos de la cuenta (los cuatro estados) y la cuenta, en **una** confirmación (RN-07) | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreAccountRepository.cs#L77-L112` |

Principios declarados: una unidad de trabajo por operación (`Infrastructure ADR-02`); sin repositorio genérico (`ADR-01`) (`src/GeometriaFactory.Infrastructure/Persistence/EfCoreAccountRepository.cs#L11-L17`). El retiro explícito existe para que la unidad de trabajo no dependa de que la conexión tenga encendida la comprobación de claves foráneas (`src/GeometriaFactory.Infrastructure/Persistence/EfCoreAccountRepository.cs#L89-L94`).

### §4.2 `EfCoreWorkRepository` (CU-03/CU-04, `Infrastructure BT-10`)

| Miembro | Qué hace | Fuente |
| --- | --- | --- |
| `FindByIdAsync` | Carga piezas → componentes y observaciones (`Include`/`ThenInclude`); sin ellas el segundo envío chocaría con el índice único (trabajo, posición) | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreWorkRepository.cs#L50-L70` |
| `AddAsync`, `UpdateAsync` | Una confirmación cada una | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreWorkRepository.cs#L72-L86` |
| `RemoveAsync` | Borrado físico, sin papelera ni borrado lógico (`RE-15`) | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreWorkRepository.cs#L88-L98` |
| `ListOwnedByAsync` | Proyección del alumno, orden `CreatedAt` descendente (decisión de la etapa `e`) | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreWorkRepository.cs#L100-L114` |
| `ListInAdministratorScopeAsync` | Recorte `Status != Work.StatusOutsideAdministratorScope` **antes** del filtro opcional por dueño; orden por correo normalizado y fecha | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreWorkRepository.cs#L116-L143` |
| `Project` / `ProjectGroupedByOwner` | `join` con `Accounts` en la misma consulta; 8 campos de `WorkListEntry`; nunca lee `OriginalJson` ni componentes | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreWorkRepository.cs#L145-L173` |

Principios declarados (`src/GeometriaFactory.Infrastructure/Persistence/EfCoreWorkRepository.cs#L11-L38`): el adaptador **no autoriza** (recibe pedidos ya acotados; `FindByIdAsync` devuelve el trabajo de cualquiera); el recorte del administrador sale del dominio y no se reescribe; el dueño se resuelve en la misma consulta (`Contracts CU-04` CA-03, decisión elevada al PO); la proyección se arma en el motor (intake §17.4.P.10).

### §4.3 `EfCoreConceptTraceStore` (REQ-IA-30, nuevo)

| Aspecto | Valor | Fuente |
| --- | --- | --- |
| Puerto | `IConceptTraceStore.RecordAsync(ConceptTrace)`; «una falla al guardar no rompe la respuesta» | `src/GeometriaFactory.Application/Ports/IConceptTraceStore.cs#L18-L23` |
| Conversión | `Ring` y `Form` a `int`; `Intent` truncado a 48 caracteres; `Outcome`, `CorpusVersion` y `Day` tal cual | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreConceptTraceStore.cs#L20-L28` |
| Confirmación | Un `SaveChangesAsync` por huella | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreConceptTraceStore.cs#L30-L30` |
| Quién la llama | `AskConceptUseCase.TraceAsync`, que traga toda excepción salvo cancelación (→ 20) | `src/GeometriaFactory.Application/Concepts/AskConceptUseCase.cs#L348-L360` |
| Granularidad temporal | El día (`DateOnly` desde el reloj UTC), no el instante | `src/GeometriaFactory.Application/Ports/IConceptTraceStore.cs#L5-L16` |
| Prueba de forma | Columnas exactas `Anillo, Dia, Forma, Id, Intencion, Resultado, VersionDelCorpus` y ninguna propiedad con nombre de persona o texto (→ 11) | `tests/GeometriaFactory.Integration.Tests/Concepts/ConceptAssistantTests.cs#L495-L517` |

---

## §5 Modelo lógico de datos (diseño)

Fuente: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L1-L9` (v1.1, Aprobado; control de cambios 1.1 del 2026-08-29 en `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L216-L221`).

| Sección | Contenido | Fuente |
| --- | --- | --- |
| §1 Alcance | Esquema físico; apartamiento declarado de la guía `library`; nombres «de lenguaje de dominio», definitivos en el punto de control de la etapa `a` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L32-L38` |
| §2 Cinco tablas | Cuenta, Trabajo, Pieza, Componente, Observación; tipo físico, nulabilidad y default por columna | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L40-L133` |
| §3 Seis índices | IX-01..IX-06 (correspondencia con el código: ver 07 §3.2) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L134-L146` |
| §4 Quince restricciones | RE-01..RE-15: claves, conjuntos cerrados (2 papeles, 3 estados de cuenta, 4 de trabajo, 2 especies), cuatro arrastres (RE-06/09/11/12), texto original no reemplazable (RE-08), sin borrado lógico ni inquilino (RE-15) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L147-L168` |
| §5 TR-01 | Transformación inicial: cinco tablas, seis índices, quince restricciones; al arrancar; inmutable; falla → arranque detenido (`ADR-06007`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L169-L180` |
| §6 Partición | No aplica: una instancia, un curso, un administrador | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L181-L186` |
| §7 Trazabilidad | Tabla → entidad conceptual → CU → RC; ADR 06002/06003/06004/06007 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L187-L206` |
| §8 Puntos abiertos | Nombres definitivos; momento de modificación de cuenta; frecuencia del respaldo («a definir por el docente»); forma de la credencial derivada | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L207-L214` |

El diseño no conoce la sexta tabla (`HuellaDeConsulta`) ni `CredentialChangedAt` (ver 07 §10). La regla de nombres de la huella la fija la norma de nomenclatura §6.28 (→ 14): `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2276-L2280`.

---

## §6 Migraciones (linaje)

Directorio `src/GeometriaFactory.Infrastructure/Persistence/Migrations/`. Cada migración tiene su `.Designer.cs`; todas declaran EF `10.0.11`.

| # | Migración | Fecha | Qué hace (Up) | Fuente |
| --- | --- | --- | --- | --- |
| 1 | `20260815010950_Account` | 2026-08-15 | Crea `Account` con `MustChangePassword` default `false` y los dos índices únicos | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260815010950_Account.cs#L12-L46` |
| 2 | `20260815222049_Work` | 2026-08-15 | Crea `Work`, `FK_Work_Account_OwnerId` en cascada, `IX_Work_Owner_Status` | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260815222049_Work.cs#L12-L46` |
| 3 | `20260816153319_Interpretation` | 2026-08-16 | Crea `Observacion`, `Pieza`, `Componente` con FKs en cascada y tres índices | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260816153319_Interpretation.cs#L12-L101` |
| 4 | `20260816230145_PieceOwnDimensions` | 2026-08-16 | Agrega `DeclaredLength/Radius/Width` (real nulable) a `Pieza` | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260816230145_PieceOwnDimensions.cs#L11-L31` |
| 5 | `20260914112430_CredentialChangedAt` | 2026-09-14 | Agrega `CredentialChangedAt` nulable a `Account` (uso → 08) | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260914112430_CredentialChangedAt.cs#L12-L20` |
| 6 | `20261111113527_ConceptTrace` | 2026-11-11 | Crea `HuellaDeConsulta` (PK autoincremental) e `IX_HuellaDeConsulta_Dia` (EXP-0004) | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20261111113527_ConceptTrace.cs#L12-L36` |
| — | `GeometriaFactoryDbContextModelSnapshot` | — | Instantánea del modelo vigente (6 entidades) | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/GeometriaFactoryDbContextModelSnapshot.cs#L14-L339` |

Todas tienen `Down` (borra tablas o columnas), pero el producto no revierte: no hay paso de aplicación manual (se aplican al arrancar) y ningún guion del dominio invoca una reversión (ver 07 §7.1 y `scripts/migrate.sh#L4-L9`).

**Reglas del linaje**

| Regla | Fuente |
| --- | --- |
| Una transformación ya fusionada no se edita; si hay que corregir, entra una nueva (intake §17.3.P.7; `Infrastructure ADR-07`) | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/README.md#L1-L5` |
| La etapa `a` no generó ninguna; la primera entra cuando las entidades tienen atributos (riesgo `R-02` de `Plan-Etapa-A.md`) | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/README.md#L7-L10` |
| Se aplican solas al arrancar; `migrate.sh` sólo genera | `scripts/migrate.sh#L1-L9` |
| El recuento del linaje lo vigila una prueba: 6 filas en `__EFMigrationsHistory` y la tabla `HuellaDeConsulta` presente (→ 11) | `tests/GeometriaFactory.Integration.Tests/AdministratorLifecycleTests.cs#L60-L69` |
| La 5.ª es la primera aplicada sobre datos existentes; la prueba `CredentialChangedAtMigrationTests` lo comprueba (→ 11) | `tests/GeometriaFactory.Integration.Tests/CredentialChangedAtMigrationTests.cs#L40-L84` |

---

## §7 Preparación y salud del almacén

### §7.1 CU-06010 — Preparar el almacén al arrancar

| Paso | Código (`StorePreparation.PrepareAsync`) | Contrato |
| --- | --- | --- |
| Ruta | No la resuelve: `CompositionRoot` lee `GetConnectionString("Store")` y detiene el arranque si falta (`src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L96-L110`) | Precondición: llega de configuración; en producción a volumen, nunca dentro de la imagen (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-Preparar-El-Almacen-Al-Arrancar.md#L47-L50`) |
| Migrar | `Database.MigrateAsync` (`src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L33-L37`) | §4 pasos 2–3: crear si no existe, aplicar todas en orden (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-Preparar-El-Almacen-Al-Arrancar.md#L52-L58`) |
| Diario | `PRAGMA journal_mode=WAL;` una vez (persistente), **se lee la respuesta**; si no es `wal`, lanza (`src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L39-L76`) | §4 paso 4 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-Preparar-El-Almacen-Al-Arrancar.md#L57-L57`); CA-03 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-Preparar-El-Almacen-Al-Arrancar.md#L89-L89`) |
| Falla | Un único `catch` (toda excepción salvo cancelación) la envuelve con «su linaje no corresponde…»; traza sólo como `InnerException` (`RA-03`); no repara nada (`src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L78-L101`); el comentario declara deliberado envolver también la falla del WAL (`src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L57-L58`) | §6 distingue `MIGRATION_NOT_APPLICABLE` y `STORE_PATH_UNAVAILABLE` (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-Preparar-El-Almacen-Al-Arrancar.md#L68-L76`) |
| Pendientes tras migrar | `GetPendingMigrationsAsync` ≠ ∅ → lanza (`src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L103-L112`) | `QG-11`: cero peticiones con preparación incompleta |
| Resultado | `IsPrepared = true`, sin ruta (`src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L114-L114`) | CA-06: primer arranque sin cuentas sembradas (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-Preparar-El-Almacen-Al-Arrancar.md#L92-L92`) |

Quien la invoca antes de abrir la escucha es `TwoPhaseStartup` (`src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L9-L13`). Pruebas: `tests/GeometriaFactory.Integration.Tests/StoreJournalModeTests.cs#L47-L91` (→ 11).

### §7.2 Salud viva (`StoreHealth.IsUsableAsync`)

| Comprobación | Por qué | Fuente |
| --- | --- | --- |
| `SELECT COUNT(*) FROM "__EFMigrationsHistory"` > 0 | Abrir no alcanza: SQLite crea el archivo al abrirlo | `src/GeometriaFactory.Infrastructure/Persistence/StoreHealth.cs#L24-L27` · `src/GeometriaFactory.Infrastructure/Persistence/StoreHealth.cs#L74-L85` |
| `BEGIN IMMEDIATE; CREATE TABLE "__gf_salud_temporal"(x); ROLLBACK;` | `BEGIN IMMEDIATE; ROLLBACK;` a secas pasa sobre sólo lectura (medido); el `ROLLBACK` no deja rastro en `sqlite_master` | `src/GeometriaFactory.Infrastructure/Persistence/StoreHealth.cs#L32-L40` · `src/GeometriaFactory.Infrastructure/Persistence/StoreHealth.cs#L87-L93` |
| Alternativa descartada: reescribir `PRAGMA user_version` | Escribe el encabezado en cada sondeo (2880 veces por día) | `src/GeometriaFactory.Infrastructure/Persistence/StoreHealth.cs#L39-L43` |
| `SqliteException` 5/6 (`BUSY`/`LOCKED`) = sano | Escritor único (`ADR-06002`): otro escribiendo prueba que se puede escribir | `src/GeometriaFactory.Infrastructure/Persistence/StoreHealth.cs#L94-L109` |
| Cualquier otra falla → `false`, sin propagar; siempre cierra la conexión | Un sondeo no puede tumbar el proceso | `src/GeometriaFactory.Infrastructure/Persistence/StoreHealth.cs#L113-L123` |
| No detecta disco lleno | Declarado, no supuesto | `src/GeometriaFactory.Infrastructure/Persistence/StoreHealth.cs#L46-L49` |
| `Pooling=False` forzado en la cadena | Con agrupamiento, `/salud` contestaba 200 con el almacén borrado (medido; hallazgo `R-2` de la mesa del 2026-09-01) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L112-L137` |

Origen de `StoreHealth`: hallazgo `MI-09` de la mesa del 2026-08-31, votado 5-0 (`src/GeometriaFactory.Infrastructure/Persistence/StoreHealth.cs#L10-L19`; mesas → 16). Pruebas: `tests/GeometriaFactory.Integration.Tests/StoreHealthTests.cs#L46-L117` y `tests/GeometriaFactory.Integration.Tests/HealthEndpointStoreTests.cs#L1-L48` (→ 11).

---

## §8 Operaciones internas de persistencia (contratos)

Directorio: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/`. Traducción de los motivos a HTTP → 06.

| CU | Qué garantiza | Condiciones de §6 | Fuente |
| --- | --- | --- | --- |
| CU-06003 Guardar y recuperar los trabajos | Una unidad de trabajo; listado con recorte declarado, sin componentes ni texto original; texto original escrito una vez | `QUERY_WITHOUT_DECLARED_SCOPE`, `WRITE_REWRITES_ORIGINAL_JSON`, `CONCURRENT_WRITE_REJECTED`, `STORE_UNAVAILABLE` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06003-Guardar-Y-Recuperar-Los-Trabajos.md#L69-L77` |
| CU-06004 Borrado físico y arrastre de la baja | Retiro físico con piezas, componentes y observaciones; baja de cuenta arrastra sus trabajos en los cuatro estados; todo o nada | `PARTIAL_DELETION_NOT_ALLOWED`, `STORE_UNAVAILABLE` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06004-Ejecutar-El-Borrado-Fisico-Y-El-Arrastre-De-La-Baja.md#L70-L76` |
| CU-06005 Guardar y recuperar las cuentas | Recuperación por correo o id, preguntas de existencia, materialización; la credencial llega derivada | `EMAIL_ALREADY_REGISTERED`, `ADMINISTRATOR_UNIQUENESS_VIOLATED`, `STORE_UNAVAILABLE` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06005-Guardar-Y-Recuperar-Las-Cuentas-De-La-Comision.md#L69-L76` |
| CU-06010 Preparar el almacén al arrancar | ver 07 §7.1 | `MIGRATION_NOT_APPLICABLE`, `STORE_PATH_UNAVAILABLE` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-Preparar-El-Almacen-Al-Arrancar.md#L68-L76` |

La huella del asistente no tiene contrato interno propio en esta carpeta; su norma es REQ-IA-30 y el expediente 0004 (→ 20, → 17): `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/001-constancia-construccion-de-la-rebanada.md#L19-L19`.

---

## §9 Ruta del almacén y guiones

### §9.1 Resolución de la ruta (`scripts/store-path.sh`)

| Aspecto | Valor | Fuente |
| --- | --- | --- |
| Uso | Se **sourcea**; `gf_resolve_store` deja `GF_STORE_FILE` y exporta `ConnectionStrings__Store` | `scripts/store-path.sh#L116-L130` |
| Precedencia | 1. `GEOMETRIAFACTORY_STORE_FILE` (ruta desnuda) → 2. `ConnectionStrings__Store` (se extrae lo que sigue a `Data Source=` hasta el primer `;`) → 3. `${XDG_DATA_HOME:-$HOME/.local/share}/geometria-factory/geometriafactory.db` | `scripts/store-path.sh#L107-L125` |
| Directorio | `gf_ensure_store_directory`: SQLite crea el archivo, no el directorio | `scripts/store-path.sh#L131-L137` |
| Por qué XDG_DATA_HOME | Datos del usuario, no estado descartable ni configuración | `scripts/store-path.sh#L33-L52` |
| Historia | Antes el almacén vivía en `src/GeometriaFactory.Api/geometriafactory.db`; el 2026-08-15 una corrida de guiones borró la cuenta de administrador del PO | `scripts/store-path.sh#L14-L21` |
| En contenedor | La imagen declara `ConnectionStrings__Store` en su `ENV` (→ 12) | `scripts/store-path.sh#L76-L95` |

### §9.2 Los cuatro guiones operativos

| Guion | Función | Puntos clave | Fuente |
| --- | --- | --- | --- |
| `migrate.sh <Nombre>` | **Genera** una migración (`dotnet ef migrations add`, salida `Persistence/Migrations`) | `dotnet tool restore`; `--configuration ${GF_CONFIGURATION:-Debug}` declarado; sourcea `store-path.sh` porque `CompositionRoot` exige la cadena; marcado `[PROPUESTA SIN BASE DECLARADA]` | `scripts/migrate.sh#L1-L52` |
| `reset-db.sh [--assume-yes]` | Borra `.db`, `-shm` y `-wal` tras escribir `borrar` | Muestra archivo y recuento por tabla de `STORE_INVENTORY` (`Account`, `Work`); `--assume-yes` es bandera declarada, no variable; sin almacén sale 0; el esquema lo aplica el próximo arranque | `scripts/reset-db.sh#L60-L166` |
| `respaldo-almacen.sh [--desde-contenedor <servicio>] <dir>` | Copia en caliente | `VACUUM INTO`, no `cp`; no detiene el servicio (WAL); en modo local rechaza destino = directorio resuelto del almacén; nombre `geometriafactory-<AAAAMMDDTHHMMSSZ>.db` en UTC; no fija frecuencia, destino ni retención (`PD-04`) | `scripts/respaldo-almacen.sh#L1-L114` |
| `restaurar-almacen.sh [--desde-contenedor <servicio>] <copia>` | Restitución | Local: exige servicio detenido (`-wal` con contenido → sale 2); contenedor: lo detiene y lo relanza él. Verifica la copia **antes**; **aparta** el almacén anterior y sus `-wal`/`-shm` con sufijo `.apartado-<sello>`; si falla la copia, sólo el modo local devuelve el anterior (ver 07 §10.3) | `scripts/restaurar-almacen.sh#L1-L163` |

### §9.3 Verificación de la copia en el respaldo

| Desenlace | Qué hace | Salida | Fuente |
| --- | --- | --- | --- |
| `ok` | Informa archivo, tamaño e integridad | 0 | `scripts/respaldo-almacen.sh#L152-L175` |
| No se pudo verificar (sin verificador, `not found`, vacío) | **Conserva** la copia y pide verificarla a mano | 1 | `scripts/respaldo-almacen.sh#L155-L161` |
| Verificó con error | Borra la copia | 1 | `scripts/respaldo-almacen.sh#L162-L165` |

En modo contenedor y sin `sqlite3` en el anfitrión (el modo local sale 2 antes, `scripts/respaldo-almacen.sh#L99-L100`), el verificador usa la imagen del servicio con `--entrypoint sh` (obligatorio desde la corrección del 2026-09-01) (`scripts/respaldo-almacen.sh#L122-L149`).

### §9.4 Restitución: modos y códigos de salida

| Modo | Comprobaciones antes de instalar | Fuente |
| --- | --- | --- |
| Local | `sqlite3` presente; `-wal` vacío; `PRAGMA integrity_check` = `ok`; la copia tiene **las dos** tablas `Account` y `Work` | `scripts/restaurar-almacen.sh#L106-L134` |
| `--desde-contenedor` | `integrity_check` con la imagen del servicio **antes** de detenerlo; `docker compose stop`, instala con `run --rm`, `start`; si falla, relanza el servicio | `scripts/restaurar-almacen.sh#L66-L103` |

Códigos: 0 restituido (anterior apartado); 1 copia inservible o no instalable, almacén intacto; 2 servicio arriba, sin `sqlite3` o sin argumentos (`scripts/restaurar-almacen.sh#L40-L45`).

### §9.5 Norma de respaldo (`Entornos-Deploy.md` §11.1)

| Condición | Cómo se cumple | Fuente |
| --- | --- | --- |
| Ubicación configurable, volumen persistente en producción | Cadena `Store` desde la configuración | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L444-L455` |
| WAL fijado y comprobado | `StorePreparation` desde el 2026-08-31 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L448-L449` |
| Copia consistente, fuera del volumen, verificada; restitución sin segunda pérdida; sin frecuencia ni retención declaradas | Los dos guiones de ver 07 §9.2 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L457-L468` |
| Corrección del 2026-09-01 y ciclo completo corrido (3 cuentas, 5 trabajos) | Verificador con tres desenlaces; restitución con modo contenedor | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L470-L493` |
| `PD-04` abierto: falta la política (cada cuánto, dónde, cuánto se conserva), del PO | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L497-L497` |

---

## §10 Divergencias y no verificable

### §10.1 Diseño contra código

| Observación | Fuente A | Fuente B |
| --- | --- | --- |
| El diseño declara **cinco** tablas y su TR-01 las crea todas; el código tiene **seis** tablas en **seis** migraciones escalonadas por etapa. `HuellaDeConsulta` no figura en el modelo lógico | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L169-L174` | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20261111113527_ConceptTrace.cs#L14-L30` |
| Modelo lógico v1.1 (2026-08-29) sin `CredentialChangedAt` en Cuenta | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L44-L62` | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260914112430_CredentialChangedAt.cs#L12-L20` |
| «Dimensiones» como texto no normalizado en Pieza y Componente; el código usa columnas `DeclaredLength/Width/Radius` (apartamiento declarado en Componente) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L85-L117` | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ComponentConfiguration.cs#L15-L23` |
| Observación: «Posición de la figura» no nulable en el diseño; `PiecePosition` nulable en el código (apartamiento declarado) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L118-L133` | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ObservationConfiguration.cs#L16-L24` |
| Trabajo: «Momento del comentario» y «Autor del comentario» declarados; ninguna migración los crea. El código dice que «entran con» la etapa `h`, y en 9cc8e3a siguen sin entrar | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L63-L84` | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L44-L49` |
| Contrato distingue `STORE_PATH_UNAVAILABLE` (CA-05) de `MIGRATION_NOT_APPLICABLE`; el código envuelve toda falla no cancelada (ruta no escribible, WAL incluido) en el mismo mensaje de linaje, y su comentario lo declara deliberado también para el WAL aunque el mensaje nombre otra causa | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-Preparar-El-Almacen-Al-Arrancar.md#L68-L76` | `src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L78-L101` |
| RE-10 (posición < cantidad de figuras) y RE-14 (par declarado/derivado) no son restricciones del esquema (sin `CHECK` en `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260816153319_Interpretation.cs#L37-L59`); las sostiene sólo el dominio al adoptar la interpretación (`src/GeometriaFactory.Domain/Entities/Work.cs#L299-L306`, `src/GeometriaFactory.Domain/Entities/Work.cs#L326-L330`; → 05): una escritura que no pase por `Work` no las respeta | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L160-L164` | `src/GeometriaFactory.Domain/Entities/Work.cs#L299-L330` |
| Tablas `Account`/`Work` en inglés y `Pieza`/`Componente`/`Observacion`/`HuellaDeConsulta` en castellano; §8 del diseño deja los nombres abiertos | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/AccountConfiguration.cs#L34-L34` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L207-L211` |
| La norma de nomenclatura dice que las columnas de la huella siguen «la regla de columnas en castellano» de `Pieza`, `Componente` y `Observacion`; las columnas de esas tres tablas están en inglés (`Position`, `Type`, `DeclaredLength`…) | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2278-L2280` | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/GeometriaFactoryDbContextModelSnapshot.cs#L78-L192` |

### §10.2 Comentarios obsoletos en el código

| Observación | Fuente A | Fuente B |
| --- | --- | --- |
| `remarks` del contexto: Piece/Component/Observation «siguen sin atributos y sin mapeo»; hoy están mapeadas y hay un tercer `DbSet` que el comentario no menciona | `src/GeometriaFactory.Infrastructure/Persistence/GeometriaFactoryDbContext.cs#L10-L17` | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/PieceConfiguration.cs#L39-L39` · `src/GeometriaFactory.Infrastructure/Persistence/GeometriaFactoryDbContext.cs#L36-L37` |
| `StorePreparation.IsPrepared` «es el único dato de estado que el punto de salud publica»; hoy `Ready` también evalúa `IsUsableAsync` | `src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L23-L27` | `src/GeometriaFactory.Api/Endpoints/HealthEndpoint.cs#L60-L63` |
| `EfCoreWorkRepository.RemoveAsync`: «cuando existan las piezas, los componentes y las observaciones…»; existen desde la migración 3 | `src/GeometriaFactory.Infrastructure/Persistence/EfCoreWorkRepository.cs#L92-L95` | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260816153319_Interpretation.cs#L12-L101` |
| `RootFigureCount` «nula mientras el texto no se interpretó, que en esta etapa es siempre»; la interpretación ya existe (etapa `f`) y la adopción la fija | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L94-L95` | `src/GeometriaFactory.Domain/Entities/Work.cs#L337-L337` |
| `WorkConfiguration` dice que «no están tres columnas de §2.2 del modelo de datos» y enumera dos (momento y autor del comentario); contra el diseño faltan exactamente esas dos | `src/GeometriaFactory.Infrastructure/Persistence/Configurations/WorkConfiguration.cs#L44-L49` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L78-L79` |
| `StoreHealth` dice que «el motivo queda para el registro», pero la clase no registra nada; `HealthEndpoint` registra sólo que falló, no por qué | `src/GeometriaFactory.Infrastructure/Persistence/StoreHealth.cs#L113-L118` | `src/GeometriaFactory.Api/Endpoints/HealthEndpoint.cs#L71-L79` |
| La prueba del linaje comenta «cinco transformaciones asentadas» y afirma 6 (agrega la sexta en una línea aparte) | `tests/GeometriaFactory.Integration.Tests/AdministratorLifecycleTests.cs#L52-L58` | `tests/GeometriaFactory.Integration.Tests/AdministratorLifecycleTests.cs#L64-L66` |

### §10.3 Guiones

| Observación | Fuente A | Fuente B |
| --- | --- | --- |
| `reset-db.sh` declara que «no inventa un cero» cuando no puede contar, pero la rama `sqlite3` responde `0` ante cualquier error de lectura (`\|\| echo 0`); la rama `python3` sí devuelve `?` | `scripts/reset-db.sh#L74-L76` | `scripts/reset-db.sh#L81-L84` |
| El inventario de `reset-db.sh` sólo cuenta `Account` y `Work`: la confirmación no muestra piezas ni huellas que también se borran | `scripts/reset-db.sh#L69-L72` | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/GeometriaFactoryDbContextModelSnapshot.cs#L245-L287` |
| `restaurar-almacen.sh` comprueba que la copia tenga `Account` y `Work` sólo en modo local; el modo contenedor instala con sólo `integrity_check` | `scripts/restaurar-almacen.sh#L128-L130` | `scripts/restaurar-almacen.sh#L77-L81` |
| La cabecera de `respaldo-almacen.sh` conserva la versión de dos desenlaces («si no da `ok` LA BORRA y sale 1»; salida 1 «en cuyo caso se borró»); el cuerpo tiene tres y el de «no se pudo verificar» conserva la copia | `scripts/respaldo-almacen.sh#L28-L29` · `scripts/respaldo-almacen.sh#L44-L47` | `scripts/respaldo-almacen.sh#L135-L161` |
| `restaurar-almacen.sh --desde-contenedor`: si la copia (`cp`) falla después de apartar el almacén, sólo relanza el servicio y sale 1, sin devolver el almacén apartado; la cabecera promete para la salida 1 «EL ALMACÉN NO SE TOCÓ». El modo local sí lo devuelve. Qué hace el servicio al relanzarse sin almacén lo fija CU-06010 FA-01 (lo crea vacío, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-Preparar-El-Almacen-Al-Arrancar.md#L64-L64`); **no verificado** corriéndolo | `scripts/restaurar-almacen.sh#L87-L94` · `scripts/restaurar-almacen.sh#L41-L44` | `scripts/restaurar-almacen.sh#L147-L150` |
| `Entornos-Deploy.md` §11.1 resume «si no da `ok` la borra y sale 1»; el guion tiene un tercer desenlace que **conserva** la copia sin verificar (la nota de corrección del mismo documento lo reconoce) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L464-L464` | `scripts/respaldo-almacen.sh#L135-L161` |

### §10.4 No verificado

| Punto | Motivo |
| --- | --- |
| Si al dar de baja una cuenta se retiran las piezas, componentes y observaciones de sus trabajos sin depender de `PRAGMA foreign_keys`: `RemoveAsync` carga los trabajos sin `Include` (`src/GeometriaFactory.Infrastructure/Persistence/EfCoreAccountRepository.cs#L102-L111`), de modo que su retiro quedaría a cargo del arrastre del esquema, que el propio comentario dice no querer depender (`src/GeometriaFactory.Infrastructure/Persistence/EfCoreAccountRepository.cs#L89-L94`) | **No verificado**: no se corrió el comportamiento ni se abrió la fuente del proveedor sobre el valor por omisión de las claves foráneas; ninguna prueba de `tests/` cuenta `Pieza`, `Componente` u `Observacion` tras una baja (búsqueda de texto) |
| Si `Pooling` presente en la cadena configurada (por ejemplo `Pooling=True`) desactiva la protección: la composición respeta cualquier cadena que ya diga `Pooling` (`src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L135-L137`) | En lo versionado no aplica: la imagen fija `Data Source=/datos/geometriafactory.db` sin `Pooling` (`deploy/Dockerfile#L69-L69`) y `store-path.sh` reescribe la cadena a sólo `Data Source=` (`scripts/store-path.sh#L127-L128`). **No verificado** para cadenas fijadas fuera del repo (→ 12) |
| Que los largos máximos de `HuellaDeConsulta` (16 y 24) se hagan cumplir: el adaptador sólo trunca `Intent` (`src/GeometriaFactory.Infrastructure/Persistence/EfCoreConceptTraceStore.cs#L20-L28`) | **No verificado** si el motor rechaza o acepta valores más largos en `Resultado` y `VersionDelCorpus` |
| No hay retención ni purga de `HuellaDeConsulta`, y tampoco lector: ningún guion ni adaptador la borra ni la consulta, aunque el puerto declara «su lector es el docente» (`src/GeometriaFactory.Application/Ports/IConceptTraceStore.cs#L18-L18`) (búsqueda de `HuellaDeConsulta` y `ConceptTraces` en `src/` y `scripts/`) | Ausencia comprobada sólo por búsqueda de texto; si hay una política fuera del repo, **no verificado** |

---

## §11 Fuentes

- `src/GeometriaFactory.Infrastructure/Persistence/*.cs`
- `src/GeometriaFactory.Infrastructure/Persistence/Configurations/*.cs`
- `src/GeometriaFactory.Infrastructure/Persistence/Migrations/*.cs`
- `src/GeometriaFactory.Infrastructure/Persistence/Migrations/README.md`
- `scripts/store-path.sh`
- `scripts/migrate.sh`
- `scripts/reset-db.sh`
- `scripts/respaldo-almacen.sh`
- `scripts/restaurar-almacen.sh`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-0600[345]-*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md`
