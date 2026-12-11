# 14 · Glosario y norma de nomenclatura

> **Propósito:** ubicar la norma que separa el idioma de los identificadores (inglés) del idioma del texto (castellano), su glosario de correspondencia castellano→inglés con sus 25 tablas (§6.3–§6.8 y §6.10–§6.28; la norma numera §6.25 como «vigesimosegunda tabla»), incluidas las de la capa de IA que entraron por `ADR-14010`, sus controles `V-1`…`V-7` y su plan de renombre, y el vocabulario canónico de los cuatro glosarios de las dos unidades de entrega.
> **Fuente primaria:** `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1-L13` (Aprobado; cabecera «Fecha: 2026-08-31» sin campo de versión; el control de cambios llega a la 1.36 del 2026-11-11; 2560 líneas). Secundarias: los cuatro `Glosario-*.md` vigentes de `SDD/Docs/Unidades-Entrega/*/0[23]-*/` (2.0/2.1, Propuesto, 2026-08-16).
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** el contenido de `_legacy/` (se cuenta y no se indexa; la consolidación M10 que lo produjo → 17); familias de identificadores documentales y migraciones normativas (→ 17); el razonamiento de cada ADR (→ 15); la capa de IA como sistema (→ 20); el glosario del portal docs-as-code (→ 21); el comportamiento de cada concepto (→ 05, → 06, → 07, → 08, → 09, → 10); el glosario rápido y el raíz como documentos (→ 01, → 02).

---

## §1 Mapa de fuentes

| Fuente | Qué aporta | Versión · fecha · estado | Cita |
| --- | --- | --- | --- |
| Norma de nomenclatura | Zonas de idioma, tres fronteras `F-01..F-03`, glosario §6 (6.3–6.28), controles §7, plan de renombre §8, control de cambios §9 | 1.36 (2026-11-11) · Aprobado | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1-L13`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2520-L2524` |
| Glosario funcional · `GeometriaFactory-Api` | Vocabulario funcional de Api, Domain, Application, Infrastructure | 2.0 · 2026-08-16 · Propuesto | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L1-L13` |
| Glosario de experiencia · `GeometriaFactory-Api` | Vocabulario DX de esos cuatro proyectos de código | 2.1 · 2026-08-16 · Propuesto | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L1-L12` |
| Glosario funcional · `GeometriaFactory-Web` | Vocabulario funcional de Web y Visor | 2.0 · 2026-08-16 · Propuesto | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Glosario-Funcional.md#L1-L12` |
| Glosario de experiencia · `GeometriaFactory-Web` | Vocabulario de superficie de Web, DX del visor, palabras prohibidas | 2.1 · 2026-08-16 · Propuesto | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Glosario-UX.md#L1-L12` |
| `_legacy/` de los glosarios | 25 archivos de versiones anteriores y de la consolidación M10 | no se indexan | → 17 |

Estructura común de los cuatro glosarios de unidad: §0 cómo leer · §1 alcance por proyecto de código · §2 términos que la categoría acuña · §3 términos con más de un referente; después los dos de Api siguen con §4 referenciados y §5 control de cambios (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L349-L504`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L311-L474`); el funcional de Web agrega §5 tabla del Visor y §6 control de cambios (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Glosario-Funcional.md#L192-L227`); el UX de Web pone §4 palabras que no usa, §5 referenciados y §6 control de cambios (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Glosario-UX.md#L193-L294`). Cada proyecto de código tiene su bloque numerado dentro del archivo de su unidad, por eso los números de subsección se repiten (por ejemplo `### 3.1` aparece varias veces en `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L147-L348`).

---

## §2 La norma en tablas

### §2.1 Qué fija y qué no

| Fija | No hace |
| --- | --- |
| Idioma de identificadores (inglés) separado del idioma del texto (castellano) | No renombra nada por sí misma: el renombre se ejecuta contra §6 y en el orden de §8 |
| Registra las tres decisiones de frontera del PO (2026-08-12) | No reabre el nombre del producto ni el de los siete proyectos de código |
| Produce el glosario: 155 identificadores de seis clases + 5 superficies derivadas | — |

Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L68-L78`. Origen de la desviación que la motivó: `SDD/Docs/Audit/Observacion-Desviacion-De-Nomenclatura.md` (→ 16).

### §2.2 Zona 1 · identificadores de código (inglés)

| Qué | Forma | Ejemplo de la norma |
| --- | --- | --- |
| Espacios de nombres | `PascalCase`, segmentos con `.` | `GeometriaFactory.Domain.Entities` |
| Clases, `record`, `struct` | `PascalCase` | `Account`, `Work` |
| Interfaces | `PascalCase` con prefijo `I` | `IWorkRepository` |
| Enumeraciones y miembros | `PascalCase` | `AccountStatus.Enabled` |
| Propiedades y métodos públicos | `PascalCase` | `PasswordHash`, `OriginalJson` |
| Parámetros y locales | `camelCase` | `accountId` |
| Campos privados | `_camelCase` | `_clock` |
| TypeScript | `camelCase`; `PascalCase` para clases | `loadPieces` |
| Archivo de código | igual al tipo | `Account.cs` |

Reglas de forma: (1) la raíz `GeometriaFactory` no cambia; (2) el proyecto ya es la capa: nada de `GeometriaFactory.Domain.Domain`; (3) un solo nivel de subsegmento, y el espacio de nombres coincide con la carpeta. Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L182-L204`.

### §2.3 Zona 2 · texto (castellano)

| Qué | Idioma / forma |
| --- | --- |
| Documentación `SDD/` | Castellano (invariante `D1` de las auditorías) |
| Nombre de archivo de documentación | Castellano ASCII `Título-Con-Guiones`, sin tildes en el nombre |
| Comentarios de código | Castellano (producto didáctico para Programación 2) |
| Mensajes al usuario, rótulos, etiquetas | Castellano con tildes; el catálogo de condiciones **no transporta texto**: lo compone quien expone |
| Commits y registros técnicos | Castellano |
| Identificadores documentales (`CU-`, `RN-`, `BT-`, `ADR-`) | Se mantienen: no los lee un compilador (→ 17) |

Regla de una línea: *si lo lee una persona, castellano; si lo lee una herramienta, inglés*. Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L206-L220`.

### §2.4 Cinco formas de un identificador escrito en un documento (§4.1)

| Forma | ¿Se renombra? | Cómo se reconoce |
| --- | --- | --- |
| Cita textual | Nunca | Entre `«»` y con remisión a documento y parágrafo |
| Reporte de fuente ajena | Sólo si la fuente se renombra, en el mismo tramo | Sujeto ajeno + verbo de decir (*nombra*, *declara*) |
| Registro histórico | Nunca | Control de cambios, hallazgo, ronda |
| Otro concepto con el mismo nombre (homónimo) | Nunca | El concepto no tiene fila en la población del tramo |
| Uso propio | Sí | Todo lo demás |

Medido: 117 citas con identificador del glosario (134 ocurrencias, 58 documentos) y 441 filas de control de cambios que nombran uno. Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L222-L244`.

---

## §3 Las tres decisiones de frontera (§5)

Un identificador «de frontera» es el que **también es dato**: se persiste, viaja o lo invoca otro extremo. Decididas por el PO el 2026-08-12. El razonamiento de los ADR que las aplican → 15.

| Frontera | Decisión | Alcance contado | ¿Cambia contrato? | Tabla | Cita |
| --- | --- | --- | --- | --- | --- |
| `F-01` Fachada del visor | `F-01a`: las seis funciones a inglés | 53 documentos · 621 ocurrencias | No: los nombres nunca estuvieron fijados | §6.6 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L258-L273` |
| `F-02` Conjuntos cerrados | `F-02a`: identificador inglés, **etiqueta castellana**, traducción en un solo lugar (`GeometriaFactory.Web.Services`) | 399 documentos · 4461 ocurrencias | Sí en lo persistido, con costo cero entonces (sin base poblada) | §6.7 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L275-L291` |
| `F-03` Códigos de condición y de contrato | Los 101 a inglés (80 internos + 21 `CONTRATO_*`); **se elimina el prefijo `CONTRATO_`** | 330 documentos · 2847 ocurrencias | **Sí, declarado como cambio de contrato** | §6.8 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L293-L316` |

- Forma de los códigos: `SCREAMING_SNAKE_CASE`, palabras inglesas, sin artículos ni preposiciones sueltas ni prefijo de proyecto (`DATO_OBLIGATORIO_AUSENTE` → `REQUIRED_FIELD_MISSING`). Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L310-L310`.
- Alternativas descartadas registradas: `F-01b`, `F-02b`, `F-02c`, `F-03b`, `F-03c` (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L246-L316`).
- **Dato del alumno (§5.4), no es frontera:** las claves (`Tipo`, `Tapas`, `Bases`, `Radio`, `Largo`, `Ancho`, `Area`, `Volumen`) y los siete valores de tipo (`Cilindro` … `RectanguloDesarrollado`) no se tocan; el tipo de C# los **mapea** explícitamente. Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L318-L324`.

---

## §4 El glosario de correspondencia: regla y cobertura

### §4.1 La regla y sus corolarios (§6.1)

> Si un concepto no está en el glosario, **no se traduce por criterio propio: se agrega primero** a su tabla y recién después se escribe el identificador.

| Corolario | Contenido |
| --- | --- |
| 1 · Un concepto, un nombre | Dos identificadores castellanos de la misma cosa se unifican (§6.9) |
| 2 · Un nombre, un concepto | `Pendiente` → `Pending` (cuenta) / `Submitted` (trabajo); excepción: el mismo concepto en dos catálogos (§6.9) |
| 3 · Códigos | Conservan forma, cambian de idioma, sin `CONTRATO_` |
| 4 · Agregar es un acto declarado | Cada fila nueva lleva entrada en §9 |

Forma de cada fila: castellano · inglés · clase · **dónde está declarado el concepto** (la cuarta columna es la que `V-1` verifica). La tabla es la **fuente única**: ningún otro documento la redeclara. Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L328-L343`. Desde la suspensión del 2026-08-13 el corolario 4 es **el mecanismo principal** (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2438-L2455`).

### §4.2 Cobertura contada (§6.2)

| Bloque | Filas | Sección | Versión que lo agrega |
| --- | --- | --- | --- |
| Seis clases (núcleo) | 155 | §6.3–§6.8 | 1.0/1.1 |
| Superficies derivadas | 5 | §6.11 | 1.2 |
| Etapa `a` | 5 | §6.4, §6.5 | 1.5 |
| Etapa `b` de Web | 214 | §6.12 | 1.6 |
| Etapa `c` (+3 de la 1.8) | 109 | §6.13 | 1.7 |
| Sesión por marca de navegador y afines | 39 | §6.14 | 1.8–1.11 |
| Etapa `d` (servicio / interfaz) | 36 / 41 | §6.15 / §6.16 | 1.12 / 1.13 |
| Interacción de superficie autorizada | 19 | §6.17 | 1.14 |
| Guardián de aprovisionamiento | 8 | §6.18 | 1.15 |
| Etapa `e` (servicio / interfaz) | 47 / 27 | §6.19 / §6.20 | 1.16 / 1.17 |
| Validador de figuras, etapa `f` | 44 | §6.21 | 1.18 |
| `ADR-08006` | 5 | §6.22 | 1.19 |
| Capa 3 del visor y anfitrión, etapa `g` | 44 | §6.23 | 1.21 |
| Documentación de la superficie HTTP | 10 | §6.24 | 1.22 |
| Árbol del texto | 14 | §6.25 | 1.23 |
| Trece `data-gf-*` de la mesa del 2026-09-14 | 13 | §6.26 | 1.31 |
| Capa de IA, expediente 0002 | 68 (declarado) | §6.27 | 1.32–1.34 |
| Asistente de conceptos, expediente 0004 | 17 | §6.28 | 1.36 |

Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L345-L376`. Todo lo agregado después de las seis clases queda **fuera de los 155**. Desglose de la clase 6: 42 + 36 + 17 + 7 − 26 de solapamiento = 76 internos vivos; + 4 retirados = 80; + 21 `CONTRATO_*` = 101 (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L379-L395`). Lo que la norma declara fuera: los dos `CONTRATO_*` huérfanos (con fila, sin nombre inglés) y los siete tipos de figura del dato del alumno (cuentan en los 31 de la clase 2, con marca `no se renombra`); las ocho claves del JSON van con ellos y no entran en los 155 (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L397-L397`). Lo que no cuadra en esta tabla → ver 14 §18.

---

## §5 Correspondencias núcleo (clases 1 a 5)

### §5.1 Clase 1 · puertos (§6.3)

| Castellano | Inglés | Estado |
| --- | --- | --- |
| `IRepositorioTrabajos` | `IWorkRepository` | Declarado |
| `IValidadorFiguras` | `IFigureValidator` | Declarado |
| `IRelojDelSistema` | `ISystemClock` | Declarado |
| `IRepositorioCuentas` | `IAccountRepository` | Propuesto (`P-4a`) |
| `IRepositorioAlumnos` | `IStudentRepository` | Alternativa (`P-4b`) |

Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L399-L407`.

### §5.2 Clase 2 · entidades, tablas, tipos y adaptadores (§6.4)

| Grupo | Correspondencias | Cita |
| --- | --- | --- |
| Entidades | `Cuenta`→`Account`, `Trabajo`→`Work`, `Pieza`→`Piece`, `Componente`→`Component`, `Observacion`→`Observation` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L409-L418` |
| Tablas de `RT §7.1` (unificadas con la entidad) | `ALUMNO`→`Account`, `TRABAJO`→`Work`, `PIEZA`→`Piece`, `COMPONENTE`→`Component`, `OBSERVACION`→`Observation` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L420-L428` |
| Conjuntos cerrados (tipo) | `Papel`→`Role`, `EstadoDeCuenta`→`AccountStatus`, `EstadoDeTrabajo`→`WorkStatus`, `EspecieDeObservacion`→`ObservationKind` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L445-L452` |
| Adaptadores | `RepositorioCuentasEfCore`→`EfCoreAccountRepository`, `RepositorioTrabajosEfCore`→`EfCoreWorkRepository`, `ValidadorFigurasLocal`→`LocalFigureValidator`, `RelojDelSistemaUtc`→`UtcSystemClock` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L453-L456` |
| Composición y arranque | `ContextoDeGeometriaFactory`→`GeometriaFactoryDbContext`, `PreparacionDelAlmacen`→`StorePreparation`, `ComposicionDeRaiz`→`CompositionRoot`, `ArranqueEnDosFases`→`TwoPhaseStartup`, `PuntoDeSalud`→`HealthEndpoint`, `ClienteDelServicioDeDatos`→`DataServiceClient` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L457-L462` |
| Derivados | `Configuracion{Cuenta,Trabajo,Pieza,Componente,Observacion}`→`{Account,…}Configuration`; `Estado` (componente de salud)→`Status` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L464-L464` |
| Etapa `a` (fuera de los 155) | `EstadoDelServicio`→`ServiceHealth`, `VisorDeGeometriaFactory`→`GeometriaFactoryViewer` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L466-L471` |

### §5.3 Tipos de figura y papeles del componente

| Literal del dato del alumno | Miembro de `FigureType` en §6.21.2 y en el código | En §6.4 |
| --- | --- | --- |
| `Cilindro` | `Cylinder` | igual |
| `Cubo` | `Cube` | igual |
| `Ortoedro` | `Orthohedron` | **`Box`** |
| `Rectangulo` | `Rectangle` | igual |
| `Cuadrado` | `Square` | igual |
| `Circulo` | `Circle` | igual |
| `RectanguloDesarrollado` (no dibujable; sólo `Lado` del cilindro) | `DevelopedRectangle` | **`UnfoldedRectangle`** |

Papeles (`ComponentRole`): `Tapa`→`Cap`, `Cara`→`Face`, `Base`→`Base` y `Lateral`→`Lateral` (homónimos declarados), `Lado`→`Side` (distinto de `Lateral`). Citas: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1897-L1916`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L431-L441`; código `src/GeometriaFactory.Domain/Values/FigureType.cs#L25-L46`, `src/GeometriaFactory.Domain/Values/ComponentRole.cs#L21-L33`. Claves del JSON leídas con mapeo (`Type`, `Caps`, `Bases`, `Radius`, `Length`, `Width`, `Area`, `Volume`), sin renombrar el literal: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L443-L443`. Divergencia `Box`/`UnfoldedRectangle` → ver 14 §18.

### §5.4 Clase 3 · miembros (§6.5)

| Castellano | Inglés | Estado |
| --- | --- | --- |
| `HashContrasena` | `PasswordHash` | Declarado (cuenta en los 155) |
| `JsonOriginal` | `OriginalJson` | Declarado (cuenta en los 155) |
| Marca de cambio de contraseña pendiente | `MustChangePassword` | Derivable |
| Correo escrito / normalizado | `Email` / `NormalizedEmail` | Derivable |
| Fecha declarada · creación · modificación | `DeclaredDate` · `CreatedAt` · `UpdatedAt` | Derivable |
| Comentario del administrador | `AdministratorComment` | Derivable |
| Cantidad de figuras del conjunto raíz | `RootFigureCount` | Derivable |
| Posición · área y volumen declarados/derivados | `Position` · `DeclaredArea`/`DerivedArea` · `DeclaredVolume`/`DerivedVolume` | Derivable |
| Miembros de `ServiceHealth` (etapa `a`) | `Ready`, `Version`, `ServerTimeUtc` | Fuera de los 155 |

Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L473-L501`.

### §5.5 Clase 4 · fachada del visor (§6.6)

| Castellano | Inglés |
| --- | --- |
| `inicializar(elemento, opciones)` | `initialize(element, options)` |
| `cargarPiezas(id, piezas)` (antes `cargarJson`, renombrada 2026-08-16 por `ADR-08006`) | `loadPieces(id, pieces)` |
| `seleccionarPieza(id, indice)` | `selectPiece(id, index)` |
| `redimensionar(id)` | `resize(id)` |
| `destruir(id)` | `destroy(id)` |
| `establecerMovimiento(id, opciones)` | `setMotion(id, options)` |

Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L503-L514`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2540-L2540`. Presentes en `visor/src/main.ts#L45-L124`. Contrato → 10.

### §5.6 Clase 5 · valores de conjuntos cerrados (§6.7)

| Conjunto | Identificador · etiqueta |
| --- | --- |
| `Role` | `Student` «Alumno» · `Administrator` «Administrador» |
| `AccountStatus` | `Pending` «Pendiente» · `Enabled` «Habilitado» · `Blocked` «Bloqueado» |
| `WorkStatus` | `Draft` «Borrador» · `Submitted` «Pendiente» · `Approved` «Finalizado» · `Rejected` «Rechazado» |
| `ObservationKind` | `Warning` «Advertencia» · `ValidationError` «Error de validación» |

Diez identificadores en once filas: `Pendiente` ocupa dos y **`Pending` ≠ `Submitted` a propósito**. En prosa, «pendiente» a secas sigue prohibido (forma calificada obligatoria). Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L516-L534`.

---

## §6 Clase 6 · códigos de condición y de contrato (§6.8, §6.9)

| Subsección | Población | Cita |
| --- | --- | --- |
| §6.8.1 | 42 del catálogo de `GeometriaFactory-Domain` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L542-L588` |
| §6.8.2 | 12 propios de `GeometriaFactory-Application` (los otros 24 son compartidos con Domain) | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L589-L607` |
| §6.8.3 | 15 propios de `GeometriaFactory-Infrastructure` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L608-L629` |
| §6.8.4 | 7 de `GeometriaFactory-Visor` (condiciones de la fachada, `E-VIS-*`) | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L630-L642` |
| §6.8.5 | 4 internos retirados (no se reciclan) | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L644-L655` |
| §6.8.6 | 22 `CONTRATO_*` de `GeometriaFactory-Contracts` (18 vivos desde la 1.30) | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L657-L686` |
| §6.8.7 | 2 huérfanos **sin traducir** (`CONTRATO_CAMBIO_DE_CONTRASENA_PENDIENTE`, `CONTRATO_RESETEO_NO_ADMITIDO`) | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L688-L695` |

Ejemplos de la frontera HTTP (§6.8.6): `CONTRATO_CREDENCIAL_INVALIDA`→`INVALID_CREDENTIALS`, `CONTRATO_ESTADO_NO_PERMITE_MODIFICAR`→`STATE_FORBIDS_UPDATE`, `CONTRATO_LISTADO_VACIO`→`EMPTY_LIST` (señal, no error), último agregado `CONTRATO_DOMINIO_DE_CORREO_NO_ADMITIDO`→`EMAIL_DOMAIN_NOT_ADMITTED` (1.30, `Api ADR-00012`). En el código la constante C# va en `PascalCase` y su valor es el código: `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L31-L51`. Catálogos completos → 05 (internos) y → 06 (`ErrorCode`).

**Unificaciones y homónimos (§6.9):**

| Caso | Resultado |
| --- | --- |
| `CUENTA_DE_ADMINISTRADOR_NO_ADMITE_BAJA` + `OPERACION_NO_APLICABLE_A_LA_CUENTA_DE_ADMINISTRADOR` | `OPERATION_NOT_APPLICABLE_TO_ADMINISTRATOR_ACCOUNT` |
| Tablas `ALUMNO`… + entidades `Cuenta`… | `Account`, `Work`, `Piece`, `Component`, `Observation` |
| Cuatro nombres compartidos contrato/interno, sin colisión (el tipo los separa) | `REQUIRED_FIELD_MISSING`, `EMAIL_ALREADY_REGISTERED`, `ADMINISTRATOR_ALREADY_CONFIGURED`, `WORK_NOT_FOUND` |

La prueba de inspección compara contra **su** catálogo, no contra nombres (`V-5`). Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L697-L715`.

---

## §7 Espacios de nombres y superficies derivadas

### §7.1 Espacios de nombres (§6.10)

| Proyecto | Subsegmentos según la norma |
| --- | --- |
| Domain | `Entities`, `Values`, `Guards` |
| Contracts | `Accounts`, `Works`, `Service` (+ `Errors`, agregado en §6.13.3) |
| Application | `Ports`, `Accounts`, `Works` |
| Infrastructure | `Persistence`, `Security`, `Validation`, `Time` |
| Api | `Endpoints`, `Composition` |
| Web | `Components`, `Services`, `Integration` |

18 espacios de nombres, 16 subsegmentos distintos (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L717-L742`); `Contracts.Errors` en `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1203-L1203`; el subsegmento `AI` entra por §6.27.1 (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2174-L2174`). En prosa se dice «punto de acceso», no «endpoint», aunque el espacio sea `Api.Endpoints` (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L744-L744`). En el código, `Infrastructure` usa `AI`, `Concepts`, `Figures`, `Persistence`, `Security` y `Time`, más dos espacios de segundo nivel (`Persistence.Configurations`, `Persistence.Migrations`), y hay `Concepts` también en `Application` y `Contracts` (`src/GeometriaFactory.Infrastructure/Persistence/Configurations/PieceConfiguration.cs#L5-L5`, `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260815010950_Account.cs#L6-L6`). Lo que el código tiene y la norma no → ver 14 §18 (D-6, D-7, D-16).

### §7.2 Superficies derivadas (§6.11)

Regla: carpeta y archivo **son parte del identificador** y se renombran con él; todo lo que vive bajo `src/`, `tests/` o `visor/` va en inglés; la regla de §4 (`Título-Con-Guiones`) rige sólo `SDD/`. La maqueta de `SDD/Maquetas/GeometriaFactory-Web/` queda en castellano como línea de base. Filas: `Configuraciones/`→`Configurations/`, `Paginas/`→`Pages/`, `visor/` de la capa 3→`viewer/` (no la raíz `visor/`), `Internos`→`Internal` (contraejemplo), `VisorFiguras.razor`→`FigureViewer.razor`. Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L746-L770`.

---

## §8 Tablas agregadas fuera de los 155 (§6.12 a §6.26)

| Sección | Qué agrega | Filas | Cita |
| --- | --- | --- | --- |
| §6.12 | Etapa `b` de Web: tipos de componente (24), miembros (13), iconos (9), clases CSS y de animación (168) | 214 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L772-L1046` |
| §6.13 | Etapa `c`: tipos (30), miembros (78), subsegmento `Errors` (1) | 109 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1048-L1203` |
| §6.14 | Sesión por marca de navegador, guardián 2, cambio forzado, guardia de la clave de firma | 39 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1205-L1300` |
| §6.15 / §6.16 | Etapa `d`: servicio (16 tipos + 20 miembros) / interfaz (2 tipos, 35 miembros, 4 iconos) | 36 / 41 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1302-L1504` |
| §6.17 | Interacción de superficie autorizada: 2 superficies, 8 funciones del guion, 9 atributos que el guion lee | 19 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1506-L1585` |
| §6.18 | Guardián de aprovisionamiento | 8 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1587-L1634` |
| §6.19 / §6.20 | Etapa `e`: servicio / interfaz | 47 / 27 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1636-L1871` |
| §6.21 | Validador de figuras, etapa `f`: 5 tipos, 12 valores, 27 miembros | 44 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1873-L1967` |
| §6.22 | `ADR-08006`: el visor recibe piezas reconstruidas | 5 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1969-L1993` |
| §6.23 | Capa 3 del visor y su anfitrión, etapa `g` | 44 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1995-L2053` |
| §6.24 | Documentación de la superficie HTTP (`ADR-08008`) | 10 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2055-L2082` |
| §6.25 | Árbol del texto, etapa `g` | 14 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2084-L2118` |
| §6.26 | Trece `data-gf-*` autorizados por la mesa del 2026-09-14 (`R-11`, escalada `E-6`) | 13 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2120-L2140` |

§6.26: lista cerrada que lee la puerta `C-4` (`scripts/verify-stage-c.sh#L277-L279`). **Deuda declarada:** cuatro familias quedan en castellano (`escena-*`, `preparando`, `servicio`, `fecha-no-representable`), autorizadas tal como están; evento de pago: la próxima unidad que toque esos componentes (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2140-L2140`). Las pruebas → 11; la Web → 09.

---

## §9 Nombres de la capa de IA en la norma (§6.27, §6.28)

### §9.1 La regla: primero la norma, después el código

`ADR-14010` (aceptada por la mesa, expediente 0002): la tabla §6.27 entra en el commit del tramo T1, **antes** de todo cambio en `src/` (`SDD/Docs/Producto/Adrs/ADR-14010-Los-Nombres-De-La-Capa-De-IA-Entran-Primero-A-La-Norma.md#L1-L42`). La norma lo recoge en el preámbulo de §6.27: las 19 filas de §6.27.1 son las de la propuesta de nomenclatura de la capa de IA, sin cambios; las de V2 entran **reservadas** y **no hay código de condición nuevo** (el pedido sin texto reusa `RequiredFieldMissing`). Cita: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2142-L2150`. La capa como sistema → 20.

### §9.2 Términos de §6.27 (expediente 0002, pistas)

| Término (castellano) | Identificador | Clase | Subsección |
| --- | --- | --- | --- |
| redactor de pistas | `IObservationHintWriter` | Puerto | §6.27.1 |
| pedido / resultado / pistas | `ObservationHintRequest` / `HintResult` / `Hints` (`Level1`…`Level3`) | Tipos y miembros | §6.27.1 |
| origen de la pista | `HintOrigin` (`Model` / `Template`) | Conjunto cerrado | §6.27.1 |
| sentido de la diferencia | `DiscrepancyDirection` (`Above` / `Below`) | Conjunto cerrado | §6.27.1 |
| explicar observaciones | `ExplainObservationsUseCase` | Caso de uso | §6.27.1 |
| redactor con modelo · filtro · plantillas | `ModelObservationHintWriter` · `HintFilter` · `TemplateHints` | Adaptador y tipos | §6.27.1 |
| borrador de comentario (V2) | `ICommentDraftWriter`, `CommentDraftRequest`, `DraftResult`, `DraftWorkCommentUseCase`, `ModelCommentDraftWriter` | **Reservados** | §6.27.1 |
| capa de IA | `AI` | Subsegmento de espacio de nombres (`ADR-14008`) | §6.27.1 |
| especie del resultado | `HintResultKind` (`Ok` / `Degraded` / `Rejected`) | Conjunto cerrado | §6.27.2 |
| cupo de pistas | `HintConcurrencyGate` (`TryEnter` / `Release`) | Tipo | §6.27.2 |
| opciones de la capa | `AiOptions` (`Endpoint`, `Model`, `TimeoutSeconds`, `MaxObservations`, `HintsEnabled`) | Tipo | §6.27.2 |
| contrato de pistas | `WorkHintsRequest` / `WorkHintsResponse` / `WorkObservationHints`; ruta `HintsRoute` | Tipos de contrato | §6.27.2 |
| miembros internos y dobles de prueba | `MaxLevelLength`, `Fold`, `AddAiLayer`, `FakeChatClient`, `AiDataServiceHarness`… | Internos y de prueba (declarados con atraso) | §6.27.3 |
| permanencia y precarga | `KeepAlive`, `OllamaRequestDefaults`, `ModelWarmup`, `WarmupOutcome` (`NoServer`/`Loaded`/`TimedOut`/`Failed`), `ModelWarmupHostedService` | Tipos y miembros (`ADR-14012`) | §6.27.4 |
| versión del contrato «código = ficha» | `ContractVersion` / `HintContractMatchesSpecTests` | Constante y prueba | §6.27.4 |
| bloque de pistas en la pantalla | `HintsPanel` (`ModelOriginLabel`, `TemplateOriginLabel`, `PendingLabel`, `NextStepText`) | Componente compartido de la Web (mesa UX G1–G6) | §6.27.5 |
| tope del pedido | `DefaultTimeoutSeconds` (8 s) · `RequestTimeout` de `DataServiceClient` (10 s) | Constantes | §6.27.5 |

Citas: §6.27.1 `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2152-L2174`; §6.27.2 `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2176-L2204`; §6.27.3 `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2206-L2227`; §6.27.4 `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2229-L2245`; §6.27.5 `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2247-L2274`. Homónimos declarados: `Model` (miembro de `AiOptions`) frente a `HintOrigin.Model`; `Hints` y `Level` como parámetros de `HintsPanel` (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2193-L2193`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2261-L2261`). `markPending` no cambia y no se agrega ningún `data-gf-*` (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2272-L2274`). Comprobado en el código: `IObservationHintWriter` en `src/GeometriaFactory.Application/Ports/IObservationHintWriter.cs`, `AiOptions` con `HintsEnabled` y `ConceptsEnabled` en `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L1-L83`; `ICommentDraftWriter` no aparece en `src/` (coherente con «reservado»).

### §9.3 Términos de §6.28 (expediente 0004, asistente de conceptos)

| Término | Identificador | Clase |
| --- | --- | --- |
| asistente de conceptos | `AskConceptUseCase` | Caso de uso (`ADR-14013`) |
| enrutador y su decisión | `ConceptRouter` / `ConceptRoute` | Función pura (`ADR-14014`) |
| ficha de concepto · respuesta | `ConceptCard` · `ConceptAnswer` / `ConceptAnswerResponse` | Tipo / contrato |
| forma de respuesta · anillo | `ConceptForm` (F1–F8 y `NotFound`) · `ConceptRing` | Conjuntos cerrados |
| textos fijos del asistente | `ConceptTexts` | Tipo |
| catálogo de destinos | `DestinationCatalog` / `Destination` / `ResolvedDestination` | Tipos |
| corpus de fichas | `IConceptCorpus` / `DocsAsCodeConceptCorpus` | Puerto / adaptador |
| redacción y filtro | `IConceptAnswerWriter` / `ModelConceptAnswerWriter` / `ConceptAnswerResult` · `ConceptAnswerFilter` | Puerto / adaptador / tipos |
| huella del turno | `ConceptTrace` / `IConceptTraceStore` / `EfCoreConceptTraceStore` / `ConceptTraceRow`; tabla `HuellaDeConsulta` | Tipo / puerto / adaptador / fila |
| motivo de habilitación | `AiEnablement` / `AiEnablementReason` (valores en castellano) | Tipos (`ADR-14015`) |
| interruptores | `ConceptsEnabled` / `ConceptsModelWriter` (claves `AI__…`) | Miembros de `AiOptions` |
| salud de la IA del asistente · panel | `AssistantAi` (en `ServiceHealth`) · `ConceptPanel` | Miembro · componente |

17 filas, agregadas por la 1.36 antes del código. Citas: `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2276-L2300`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2524-L2524`. La tabla `HuellaDeConsulta` y sus columnas (`Anillo`, `Intencion`, `Forma`, `Resultado`, `VersionDelCorpus`, `Dia`) van en castellano por la «regla de columnas en castellano» de las tablas `Pieza`, `Componente` y `Observacion` (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2278-L2280`); en el código: `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ConceptTraceConfiguration.cs#L13-L21`. Ese precedente sólo vale para el nombre de tabla: las columnas de `Pieza` son inglesas (`Position`, `Type`, `DeclaredLength`…, `src/GeometriaFactory.Infrastructure/Persistence/Configurations/PieceConfiguration.cs#L39-L62`). Valores de `AiEnablementReason` en el código: `Habilitada`, `FaltaEndpoint`, `FaltaModelo`, `ApagadaPorParametro`, `ClaveDesconocida` (`src/GeometriaFactory.Infrastructure/AI/AiEnablement.cs#L4-L19`). Lo que no cuadra → ver 14 §18.

---

## §10 Cómo se verifica la norma (§7)

| Control | Qué verifica | Veredicto de mecanicidad (1.4) |
| --- | --- | --- |
| `V-1` | Todo identificador declarado resuelve contra una fila del glosario | Verificable con precisión |
| `V-2` | Ningún identificador nuevo en castellano | **No verificable como está** (falta el criterio de decisión) |
| `V-3` | Todo valor de conjunto cerrado tiene identificador **y** etiqueta castellana (10 contra 10) | Verificable |
| `V-4` | Cuadre del renombre contra la lista previa de lo que **no** se renombra (no «cero ocurrencias») | Verificable |
| `V-5` | Catálogo contra tipo, no contra nombre (homónimos de §6.9) | Verificable, no ejecutable hasta que exista el código |
| `V-6` | Carpetas y archivos bajo `src/`, `tests/`, `visor/` en inglés, con los cinco motivos de §4.1 | Verificable con precisión |
| `V-7` | Argumento del nombre anterior conservado y **marcado como superado** (estado, fecha, sección) | Verificable con precisión |

Citas: tabla `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2306-L2314`; formas completas de `V-4`, `V-6`, `V-7` `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2316-L2337`; veredictos `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2339-L2353`. Hasta el 2026-08-12 ninguna de las 33 auditorías verificaba el idioma de un identificador (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2356-L2356`).

---

## §11 Plan de renombre (§8)

| Tramo | Población | Estado | Cita |
| --- | --- | --- | --- |
| `R-1` | Propuestos de `Plan-Etapa-A.md` (38 identificadores, 16 de los 155) | Ejecutado 2026-08-12 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2470-L2470` |
| `R-1b` | 4 superficies derivadas + acto 2 de `R-1` | Ejecutado 2026-08-12 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2471-L2471` |
| `R-2` | Clases 1 y 3 (5 identificadores) | Ejecutado 2026-08-13 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2472-L2472` |
| `R-2b` | Clase 2: entidades y tablas (10 → 5 nombres) | Suspendido 2026-08-13 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2473-L2473` |
| `R-3` (tabla §8.1) | Clase 4: fachada (`F-01`) | Suspendido 2026-08-13 según la tabla | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2474-L2474` |
| `R-4` (tabla §8.1) | Clase 5: conjuntos cerrados (`F-02`) | Suspendido 2026-08-13 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2475-L2475` |
| `R-5` | Clase 6: los 101 códigos (`F-03`) | Suspendido 2026-08-13 según la tabla | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2476-L2476` |

Recuadros que modifican la tabla:

- **Suspensión (2026-08-13):** los tramos pendientes se suspenden porque renombraban documentos de código que no existía; los reemplaza la **actualización por contacto** (un documento tocado por otro motivo se actualiza contra el glosario) y el corolario 4 pasa a mecanismo principal (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2438-L2455`).
- **Reactivación (2026-08-29):** el recuadro llama «`R-3`» a **los códigos de condición (`F-03`)**, lo reactiva y lo cierra en `R-3a` (436), `R-3b` (335), `R-3c` (320), `R-3d` (268) y `R-3e` (73 sin comillas); quedan 577 ocurrencias protegidas por §4.1; `R-2b`, `R-4` y `R-5` siguen suspendidos (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2387-L2436`).
- **«Tramo `R-4`» del 2026-08-29:** es otra cosa: el renumerado de `QG`/`CV` al mapa de bloques, tras retirar `ADR-14005` (507 renumeradas, 278 dejadas) (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2360-L2385`) → 17.
- **Cierre del 2026-08-31 (sólo en el control de cambios, 1.29):** se clasificaron 723 ocurrencias candidatas de `F-03` contra §4.1 y 722 no se tocan; la única de uso propio (`TIPO_DE_PIEZA_DESCONOCIDO` → `UNKNOWN_PIECE_TYPE`) se renombra y el hallazgo `I-03` se cierra; inventario en `SDD/Docs/Audit/Inventario-Renombre-F03-2026-08-31.md` (→ 16) (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2531-L2531`). Que §8 no lo registre → ver 14 §18 (D-17).

Cobertura declarada: 148 de los 155 en tramos (16 + 5 + 10 + 6 + 10 + 101) + 7 tipos de figura intocables = 155 (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2478-L2478`). Los dos actos de cada tramo (renombrar; corregir el texto que argumentaba por el nombre viejo) están en `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2484-L2518`. La contradicción de numeración → ver 14 §18.

---

## §12 Glosarios de unidad: alcance y vigencia

| Glosario | Proyectos de código | Bloques §2 | Polisemias declaradas (§3) | Cita |
| --- | --- | --- | --- | --- |
| Funcional Api | Api, Domain, Application, Infrastructure | §2.1–§2.4 | Acceso, Código, Punto (Api); Trabajo, Pieza, `Pendiente`, Rol (Domain); Repositorio, Pieza, `Pendiente`, Rol, Trabajo (Application); Validador, Repositorio, Derivado, `Pendiente` (Infrastructure) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L59-L348` |
| UX Api | los mismos cuatro | §2.1–§2.4 | Error, Consumidor (Api); Error, Mensaje (Domain); Error, Negativa (Application); Error, Atajo (Infrastructure) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L73-L310` |
| Funcional Web | Web, Visor | §2.1 (Web) y §5.1 (Visor) | Vista, Pieza, `Pendiente` (Web); «Pieza» (Visor) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Glosario-Funcional.md#L38-L142` |
| UX Web | Web, Visor | §2.1 (Web) y §2.2 (Visor) | Panel, Sección (Web); «Recorrido», «Reference» (Visor) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Glosario-UX.md#L42-L192` |

Todos remiten al glosario raíz para los términos del dominio del cliente y los referencian **sin redefinirlos** (§4/§5 de cada uno). Los cuatro son de 2026-08-16 y están en estado Propuesto; consolidan los glosarios por capa por la migración M10 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L12-L12`) → 17.

---

## §13 Vocabulario funcional de `GeometriaFactory-Api`

| Proyecto | Términos que acuña (definición en la fuente) | Cita |
| --- | --- | --- |
| Api | Punto de acceso (15, `A-XX`) · Superficie HTTP · Código de respuesta (10) · Código del contrato (17 en la 2.0) · Las dos traducciones (motivo → código del contrato → código HTTP) · Guardia de admisión · Papel exigido · Composición de raíz · Arranque detenido · Ruta propuesta · Colección de peticiones · Señal que no es un fallo · Hueco del conjunto cerrado | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L61-L77` |
| Domain | Alumno · Papel · Estado de cuenta · Credencial derivada · Admisibilidad de la cuenta · Camino de alta · Baja de la cuenta · Contraseña provisoria · Marca de cambio de contraseña pendiente · Reseteo de contraseña · Texto original · Posición de pieza · Familia plana o volumétrica · Especie de observación · Desenlace · Alcance del administrador · Consumidor de la biblioteca · Sujeto de la regla | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L79-L100` |
| Application | Puerto (de repositorio de trabajos, de cuentas, de validación de figuras, de reloj) · Consumidor de los casos de uso · Verificación de pertenencia · Verificación de facultad · Cambio forzado · Alcance de consulta · Unidad de trabajo · Motivo · Doble · Metadato de orquestación · Camino de alta | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L102-L123` |
| Infrastructure | Adaptador · Almacén (no «base de datos») · Trampa del formato (`T1`…`T4`) · Lectura tolerante · Existencia contra veracidad · Operador estricto · Posición reservada · Cantidad de figuras del conjunto raíz · Valor derivado de la credencial · Acceso firmado · Clave de firma · Terminación degradada · Arranque detenido · Transformación de esquema · Regla conceptual de modelo (`RC-XX`) · Segunda línea | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L125-L145` |

Definiciones que fijan límites:

| Término | Definición destilada |
| --- | --- |
| Punto de acceso | Cada una de las 15 entradas de la superficie, con verbo, ruta, papel exigido y códigos; en prosa no se dice «endpoint» |
| Señal que no es un fallo | Resultado que viaja en respuesta exitosa: el texto que no verifica y el listado vacío |
| Posición de pieza | La identidad de la pieza: el dato del alumno no trae identificador propio |
| Motivo | Valor de enumeración cerrada del caso de uso; **no es código de protocolo** |
| Almacén | El archivo único que sobrevive al apagado; no se dice «base de datos» cuando el sujeto es el lugar |
| Operador estricto | Se advierte cuando la diferencia es **mayor** que la tolerancia, no mayor o igual |
| Valor derivado de la credencial | Lo que se guarda en lugar de la contraseña; no es el «valor derivado» de la geometría |

Citas: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L65-L65`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L76-L76`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L94-L94`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L120-L120`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L130-L130`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L134-L134`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L138-L138`. `Pendiente` con forma calificada obligatoria (cuenta / trabajo): `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L211-L221`.

---

## §14 Vocabulario de experiencia de `GeometriaFactory-Api` (DX)

| Proyecto | Términos que acuña | Cita |
| --- | --- | --- |
| Api | Superficie pública de la pieza de datos · Consumidor / Implementador de la superficie · Mantenedor de la capa · Operador del despliegue · Rol de intervención · Entrada del catálogo (18) · Familia empobrecida (3) · Qué hace el consumidor · Lo que no falla · Detección por recuento / por comparación · Tramo de onboarding · Quick-start · Primer resultado exitoso · TTFS · TTFV · Modo de documentación | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L75-L96` |
| Domain | Superficie pública del dominio · Guarda · Condición de error del dominio · Rechazo · Motivo de resultado · Diagnóstico accionable · Categoría de error · Mantenedor del dominio · Integrador de capa · (y los de onboarding) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L98-L117` |
| Application | Superficie pública de la capa · Inversión de dependencias · Condición de error del caso de uso · Negativa por pertenencia / por facultad / por alcance · Traducción prohibida · Frontera de autorización · Forma de terminación · Terminación degradada · Condición agregada · Rechazo inalcanzable por construcción · Adaptador de puerto · Integrador por casos de uso · Implementador de puertos | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L119-L147` |
| Infrastructure | Superficie pública de la capa · Condición de error del adaptador · Resultado que no es una condición · Atajo prohibido · Falla hacia el lado seguro · Defecto que no falla · Implementador de adaptadores · Categoría vacía | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L149-L171` |

| Término | Definición destilada |
| --- | --- |
| Rol de intervención | Quién interviene sobre el proyecto de código, como tipo; no es la persona objetivo del producto |
| Entrada del catálogo | Cada una de las 18 situaciones de fallo: 16 códigos del contrato con destino + 2 respuestas sin código; no se dice «error» |
| Familia empobrecida | Respuestas que dicen menos de lo que el servicio sabe, a propósito: credenciales inválidas, recurso que no se ve, correo ya registrado |
| TTFS / TTFV | Tiempo al primer resultado exitoso / a correr la colección y entender los ocho escenarios |
| Diagnóstico accionable | Tercera parte obligatoria de toda entrada: qué hacer del lado del consumidor |
| Negativa por pertenencia | Oculta la existencia del recurso: trabajo ajeno e inexistente comparten motivo |
| Traducción prohibida | Cuatro correspondencias motivo→respuesta que ninguna capa puede establecer; objetivo cero |
| Atajo prohibido | Tres salidas que «no fallan» y dejan el sistema funcionando y equivocado; objetivo cero |

Citas: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L84-L86`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L94-L95`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L107-L107`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L126-L129`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/Glosario-UX.md#L156-L158`.

---

## §15 Vocabulario funcional de `GeometriaFactory-Web` y del Visor

| Proyecto | Términos que acuña | Cita |
| --- | --- | --- |
| Web (§2.1) | Pieza pública · Pieza de datos · Circuito · Estado del circuito · Marca de sesión · Estado degradado · Cartel de reconexión · Panel · Ruta protegida · Vista de trabajo · Árbol de la estructura · Componente anfitrión del visualizador · Previsualización · Contraseña provisoria · Cambio de contraseña pendiente · Cambio forzado · Reseteo de contraseña · Confirmación escrita · Acción única de guardado · Retiro de un trabajo · Papel · Situación de cuenta · Desenlace · Elemento de dibujo | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Glosario-Funcional.md#L40-L67` |
| Visor (§5.1) | Fachada (seis funciones) · Componente anfitrión · Elemento de dibujo · Instancia del visor · Identificador de instancia · Escena · Malla · Tipo dibujable (seis) · Resultado de dibujo · Estructura del texto · Árbol · Selección · Índice de pieza · Disposición · Texto del trabajo · Código de condición · Cero red · Cero persistencia · Página integradora · Capacidad gráfica tridimensional · Movimiento automático · Órbita de la cámara · Giro de las figuras · Estado efectivo del movimiento | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Glosario-Funcional.md#L192-L221` |

Límites que fija: la «pieza» desnuda queda para la figura; los servicios se dicen **pieza pública** / **pieza de datos** (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Glosario-Funcional.md#L91-L101`); «Resultado de la interpretación» y «Órbita» son precisiones que la fuente declara **no** polisemia (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Glosario-Funcional.md#L131-L138`); la marca de sesión no transporta credencial ni datos de la cuenta (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Glosario-Funcional.md#L48-L48`). Comportamiento → 09 y → 10.

---

## §16 Vocabulario de experiencia de `GeometriaFactory-Web` y palabras prohibidas

| Proyecto | Términos que acuña | Cita |
| --- | --- | --- |
| Web (§2.1) | Superficie · Nombre canónico de superficie · Superficie alojada · Movimiento automático de la escena · Contraseña provisoria · Cambio forzado · Shell · Bloque · Insignia de estado · Fila de trabajo · Banda de resultado · Aviso de indisponibilidad · Estado vacío explicado · Estado de superficie · Requisito declarado · Confirmación escrita · Sello de versión · Detalle de diagnóstico · Orientación posterior · Punto de quiebre angosto · Versión angosta | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Glosario-UX.md#L44-L68` |
| Visor (§2.2) | Rol de intervención · Developer integrador / mantenedor del bundle · Superficie pública · Recorrido de integración · Tramo de onboarding · Objetivo verificable · Quick-start · Ciclo corto de construcción · Modo de documentación · Lectura por sección · Entrada de catálogo · Diagnóstico accionable · Acción del lado del anfitrión · Alcance de la condición · Gate de cero red · Fuga de la fachada · TTFS · TTFV | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Glosario-UX.md#L70-L109` |

**Palabras que la superficie no usa (§4.1)** — no son entradas, son prohibiciones registradas; la excepción única son los rótulos de sección que impone la regla constructiva:

| No se escribe | Se escribe |
| --- | --- |
| Pantalla | superficie |
| Vista, sin calificar | vista de trabajo / superficie / ruta / componente |
| Rol | papel |
| Estado, para una cuenta | situación de cuenta |
| Modal, toast, tooltip, wizard, breakpoint, layout | equivalente castellano del catálogo |
| `Pendiente` sin calificar | cuenta `Pendiente` / trabajo en estado `Pendiente` |
| Pieza, para un servicio | pieza pública / pieza de datos |
| Proyecto, a secas | proyecto de código |
| Calificación, nota, puntaje | comentario; desenlace |
| Error, para una advertencia | advertencia / observación |

Cita: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Glosario-UX.md#L193-L213`.

---

## §17 Glosario rápido y glosario raíz (fuera del dominio, como referencia)

No son archivos de este índice; los glosarios de unidad los referencian.

| Glosario | Contenido | Cita |
| --- | --- | --- |
| Glosario rápido del corpus | 21 términos de lectura (Trabajo, Estado del trabajo, Enviar, Pieza, Componente, Observación, Advertencia, Error de validación, Valor declarado y derivado, Aprobar y rechazar, Comentario, Actividad 1, Laboratorio, Etapa, Punto de control, Puerta técnica, Proyecto de código, Unidad desplegable, Puerto, Fachada del visor, Escenario); no reemplaza a los de categoría | `SDD/Docs/README.md#L230-L256` → 01 |
| Glosario raíz del dominio | §9.1 términos del cliente (incluye `Describir()`, Tapa, Rectángulo desarrollado, Coma final, Fallo silencioso, Hito interno / demostrable); §9.2 precisiones (Etapa, Fase del roadmap, Capacidad `F-XX`, `Pendiente` calificado, Pieza en su segundo referente) | `SDD/Docs/00-Contexto/Vision-Producto.md#L180-L222` → 02 |
| Choque de vocabulario | «Proyecto de código» sólo para unidades de compilación; «proyecto» a secas no se usa; los emisores de la Actividad 1 son `Ejemplo1` y `Ejemplo2` (vinculante por el intake §12.1) | `SDD/Docs/00-Contexto/Vision-Producto.md#L223-L234` |

---

## §18 Divergencias y no verificable

| # | Tipo | Hallazgo | Citas |
| --- | --- | --- | --- |
| D-1 | Contradicción interna | §6.4 mapea `Ortoedro`→`Box` y `RectanguloDesarrollado`→`UnfoldedRectangle`; §6.21.2 y el código usan `Orthohedron` y `DevelopedRectangle` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L437-L441`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1907-L1911`, `src/GeometriaFactory.Domain/Values/FigureType.cs#L25-L46` |
| D-2 | Hueco | El rango de la regla §6.1 enumera tablas sólo hasta §6.20 («diecisiete tablas») y `V-1` repite «diecisiete»; §6.21 a §6.28 existen y no están en el rango escrito | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L330-L332`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2308-L2308`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2343-L2343` |
| D-3 | Obsoleto | La fila de §6.2 de la capa de IA dice 68 filas (1.32–1.34); la 1.35 agregó §6.27.5 con 16 filas y el total no se actualizó (19+25+14+10+16 = 84) | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L375-L375`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2247-L2274`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2525-L2525` |
| D-4 | Obsoleto | La clase 6 sigue declarada como 101 en el título de §6.8 y en §6.2, pero §6.8.6 tiene 22 `CONTRATO_*` desde la 1.30 (42 + 12 + 15 + 7 + 4 + 22 = 102); §6.8.6 declara 22 identificadores y 18 vivos, y dice que el cuadre anterior de 21 «sigue valiendo para el intake», sin corregir el total de la clase | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L395-L395`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L536-L536`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L686-L686` |
| D-5 | Contradicción interna | La tabla §8.1 llama `R-3` a la clase 4 (fachada) y `R-5` a la clase 6; el recuadro de la reactivación llama `R-3` a los códigos de condición (`F-03`) y lo cierra | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2474-L2476`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2387-L2390` |
| D-6 | Divergencia doc–código | §6.10 declara `Infrastructure.Validation`; el código usa `GeometriaFactory.Infrastructure.Figures`, sin fila en la norma | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L734-L734`, `src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L6-L6` |
| D-7 | Hueco | El subsegmento `Concepts` (Application, Contracts, Infrastructure) y los tipos `ConceptQuestionRequest` y `SpokenNumber` existen en el código y no tienen fila en ninguna tabla de la norma (§6.28 sí declara el resto del asistente) | `src/GeometriaFactory.Application/Concepts/ConceptRouter.cs#L4-L4`, `src/GeometriaFactory.Contracts/Concepts/ConceptQuestionRequest.cs#L1-L7`, `src/GeometriaFactory.Application/Concepts/SpokenNumber.cs#L1-L19`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2276-L2300` |
| D-8 | Contradicción interna | §6.28 declara `AiEnablementReason` con valores en castellano «por ser lo que la persona lee» invocando §6.7, pero §6.7/`F-02a` manda identificador inglés con etiqueta castellana aparte; el código tiene `Habilitada`, `FaltaEndpoint`, etc. `ADR-14015` está en estado Propuesta | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2297-L2297`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L516-L518`, `src/GeometriaFactory.Infrastructure/AI/AiEnablement.cs#L4-L19`, `SDD/Docs/Producto/Adrs/ADR-14015-El-Motivo-De-Habilitacion-De-La-IA-Se-Ve-En-Estado.md#L6-L6` |
| D-9 | Divergencia doc–código | §6.4 unifica las tablas `PIEZA`, `COMPONENTE`, `OBSERVACION` con nombres ingleses; el código nombra `Account` y `Work` en inglés pero `Pieza`, `Componente`, `Observacion` (y `HuellaDeConsulta`) en castellano. La «regla de columnas en castellano» que §6.28 invoca no tiene sección propia en la norma, y su precedente no la sostiene: las columnas de `Pieza` son inglesas (`Position`, `Type`, `DeclaredLength`…); sólo `HuellaDeConsulta` tiene columnas castellanas | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L420-L428`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2278-L2280`, `src/GeometriaFactory.Infrastructure/Persistence/Configurations/PieceConfiguration.cs#L39-L62`, `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ComponentConfiguration.cs#L34-L34`, `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ObservationConfiguration.cs#L38-L38`, `src/GeometriaFactory.Infrastructure/Persistence/Configurations/AccountConfiguration.cs#L34-L34`, `src/GeometriaFactory.Infrastructure/Persistence/Configurations/ConceptTraceConfiguration.cs#L13-L21` |
| D-10 | Obsoleto | El glosario funcional de Web (Visor §5.1) define «Resultado de dibujo» y «Texto del trabajo» sobre `cargarJson`, renombrada a `cargarPiezas`/`loadPieces` por la 1.20 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Glosario-Funcional.md#L206-L212`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2540-L2540` |
| D-11 | Obsoleto | El glosario funcional de Api dice «diecisiete» códigos del contrato; la norma cuenta 22 identificadores y 18 vivos desde la 1.30 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L68-L68`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L686-L686` |
| D-12 | Divergencia de forma | La cabecera de la norma dice «Fecha: 2026-08-31» y no tiene campo de versión; el control de cambios llega a la 1.36 del 2026-11-11 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L5-L6`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2524-L2524` |
| D-13 | Deuda declarada | Cuatro familias `data-gf-*` en castellano (§6.26) y dos nombres de prueba de extremo a extremo en castellano (`PistasDeLaCapaDeIaTests`, `ModeloQueNoContesta`), contra la regla de inglés para identificadores nuevos (la norma la cita como «la regla de §5»; la de forma está en §3) | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2140-L2140`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2249-L2251` |
| D-14 | Apartamiento declarado | Los miembros privados de los tramos T3 y T4 de la capa de IA se escribieron antes de tener fila (§6.27.3 los declara con atraso) | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2206-L2210` |
| D-15 | Vigencia | Los cuatro glosarios de unidad están en estado Propuesto desde el 2026-08-16 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L5-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Glosario-UX.md#L5-L8` |
| D-16 | Divergencia doc–código | La regla de forma 3 de §3 pide un solo nivel de subsegmento, y §6.11 trata `Configurations/` y `Persistence/Migrations/` como carpetas «por debajo del nivel» de espacio de nombres; el código las usa como espacios de segundo nivel (`GeometriaFactory.Infrastructure.Persistence.Configurations`, `….Persistence.Migrations`) | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L202-L202`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L764-L764`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L166-L166`, `src/GeometriaFactory.Infrastructure/Persistence/Configurations/PieceConfiguration.cs#L5-L5`, `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20260815010950_Account.cs#L6-L6` |
| D-17 | Hueco | La fila 1.29 (2026-08-31) dice «§8 registra el cierre del tramo `R-3`» con 723 candidatas, 722 sin tocar y `I-03` cerrado; el cuerpo de §8 no trae ese registro (su último hito es `R-3e`, del 2026-08-29) y sus cifras (580 de registro histórico, 138 de la propia norma, 3 citas, 1 uso propio) no se concilian en el texto con las 577 protegidas que §8 declara al cerrar `R-3e` | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2531-L2531`, `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2387-L2436` |

**No verificado:**

- Las cifras de ocurrencias de la norma (621, 4461, 2847, 754, 1983, 577…) son mediciones de la propia norma sobre el corpus de su fecha; **no verificado** en 9cc8e3a porque exigen el instrumento de §2.1, que este indexado no reejecuta.
- Que los 101/102 códigos de §6.8 coincidan uno a uno con los catálogos en código: **no verificado** fila por fila (sólo se comprobaron `REQUIRED_FIELD_MISSING` y `EMAIL_DOMAIN_NOT_ADMITTED` en `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L31-L51`); el cuadre completo → 05 y → 06.
- Los literales `CONTRATO_*` que siguen en comentarios del código (por ejemplo, `src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L30-L42`, `src/GeometriaFactory.Application/ApplicationResult.cs#L67-L68`, `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L218-L219`, `src/GeometriaFactory.Application/Works/ReviewCommissionWorksUseCase.cs#L64-L64`) se leen como reporte del nombre anterior, que §4.1 protege; **no verificado** caso por caso.
- Que cada fila de §6.12–§6.27 exista en el código: **no verificado** fila por fila; se comprobaron muestras (§9.2, §9.3).

---

## §19 Fuentes

- `SDD/Docs/Producto/Norma-De-Nomenclatura.md`
- `SDD/Docs/Unidades-Entrega/*/02-Especificacion-Funcional/Glosario-*.md`
- `SDD/Docs/Unidades-Entrega/*/03-UX-UI-DX/Glosario-*.md`
- `SDD/Docs/Unidades-Entrega/*/0[23]-*/_legacy/**/Glosario-*.md` (contados, no indexados → 17)
- `SDD/Docs/_legacy/**/Glosario-*.md` (contados, no indexados → 17)
