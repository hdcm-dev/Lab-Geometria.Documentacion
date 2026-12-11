# 00 · Índice maestro — visión, stack, decisiones clave y mapa de navegación

> **Propósito:** dar en una sola lectura qué es la Fábrica de Geometría, con qué está hecha, qué decisiones
> la gobiernan y en qué estado está; y, sobre todo, **a qué índice ir según la pregunta**. No desarrolla
> ningún dominio: cada fila remite al índice `01`–`21` que lo cubre.
> **Fuente primaria:** `AGENTS.md`, `README.md`, `SDD/Docs/README.md` (2.9), `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md`
> (7.1), `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md` (5.2), `Directory.Build.props`, los `.csproj`,
> `visor/package.json`, `changelog.md`, `docs-as-code/regla-de-entrega.md` y el historial git.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** el desarrollo de ningún dominio (→ `01`–`18`, `20`, `21`) ni las divergencias consolidadas
> entre fuentes (→ `19`). Rutas relativas a la raíz del repositorio `Lab-Geometria`.

---

## §1 El producto en cinco renglones

El alumno de Programación 2 pega el texto JSON que emite su propio programa; el producto **lo interpreta,
reconstruye las figuras, señala las discrepancias entre lo declarado y lo derivado, y las dibuja en tres
dimensiones**; el docente revisa y resuelve (`AGENTS.md#L7-L11`). El par valor declarado / valor derivado
—el error de fórmula que hoy pasa desapercibido— es el motivo de existir del producto
(`SDD/Docs/README.md#L36-L38`). La audiencia son dos personas del aula, alumno y docente; desde el
2026-09-12 la API se expone además a aplicaciones propias bajo `/v{MAJOR}/` (`SDD/Docs/README.md#L40-L40`).
Desde la 4.0 se sumó una **capa de IA apagada por omisión**: pistas graduadas que no cambian el veredicto
(F-27, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183`) y un asistente de conceptos (→ `20`).

## §2 Ficha

| Campo | Valor | Fuente |
| --- | --- | --- |
| Producto | **Fábrica de Geometría**, laboratorio de la cátedra, «público de consulta» | `README.md#L1-L3` |
| Tipo | **2 unidades de entrega** (`rest-api` y `web-monolith`) sobre **7 proyectos de código** | `SDD/Docs/README.md#L52-L55`, `SDD/Docs/README.md#L61-L69` |
| Lenguaje y plataforma | C# sobre **.NET 10** (`net10.0`, `Nullable`, `InvariantGlobalization`, `TreatWarningsAsErrors`) | `Directory.Build.props#L10-L20` |
| Servicio de datos | ASP.NET Core, JWT Bearer 10.0.11, OpenAPI 10.0.11 y Scalar 2.16.20 | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L26-L38` |
| Persistencia | **EF Core 10.0.11 sobre SQLite**, archivo único y escritor único | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L20-L22`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06002-Un-Archivo-Escritor-Unico-Y-Una-Unidad-De-Trabajo-Por-Operacion.md#L21-L31` |
| Front | **Blazor** con render en el servidor y circuito interactivo; sin biblioteca de componentes | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10001-Render-En-El-Servidor-Con-Circuito-Interactivo.md#L23-L34`, `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L9-L18` |
| Visor 3D | **TypeScript 5.6.3 + webpack 5.95.0 + three.js 0.169.0**; nodo `NoTargets` 3.7.56 en la solución | `visor/package.json#L12-L21`, `visor/geometriafactory-visor.csproj#L1-L4` |
| Capa de IA | OllamaSharp 5.5.0 y Microsoft.Extensions.AI 10.11.0; modelo `qwen3.5:4b` sin razonamiento en el servidor de modelos de la cátedra (sólo CPU); todo apagado por omisión | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L42-L43`, `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L48-L51`, `src/GeometriaFactory.Api/appsettings.json#L17-L25` |
| Pruebas | xUnit 2.9.2 (Domain, Application, Integration) + NUnit 4.2.2 con `Microsoft.Playwright.NUnit` 1.49.0 (E2E) | `tests/GeometriaFactory.Domain.Tests/GeometriaFactory.Domain.Tests.csproj#L9-L18`, `tests/GeometriaFactory.E2ETests/GeometriaFactory.E2ETests.csproj#L24-L28` |
| Versionado | **MinVer 8.0.0** desde etiquetas `v*`; 10 etiquetas, la última `v1.2.0` (`git describe` = `v1.2.0-112-g9cc8e3a`) | `Directory.Build.props#L54-L60` |
| Despliegue | Contenedores en el servidor propio tras túnel con dominio propio (2026-09-06); el acto de desplegar es manual y del PO; FTP como canal alternativo manual | `SDD/Docs/README.md#L190-L190`, → `12` §9 |
| Automatización | Cinco flujos: `ci`, `e2e` (sólo banco local), `deploy-front-ftp`, `docs`, `docs-programado` | `.github/workflows/ci.yml#L37-L114`, `.github/workflows/e2e.yml#L1-L14`, → `12` §7 |
| Documentación como código | Compuerta `scripts/docs-local.sh` (local y job `docs`), guarda `.docs-guard/`, portal MkDocs Material | `scripts/docs-local.sh#L87-L139`, `.github/workflows/docs.yml#L44-L45`, → `21` |
| Marco documental | **SDD**, procedencia **13.16** tras ocho migraciones cerradas (el framework vive fuera del repo) | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L22-L22`, `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L30-L40` |

## §3 Composición en una mirada

```text
Navegador ──HTTP (circuito interactivo)──▶ GeometriaFactory-Web (Blazor + bundle del visor)
                                   │  HTTP servidor a servidor, credencial firmada, /v1/
                                   ▼
                            GeometriaFactory-Api ──EF Core──▶ SQLite (archivo único)
                                   │  (apagado por omisión: AI__HintsEnabled, AI__ConceptsEnabled)
                                   ▼
                            servidor de modelos de la cátedra (dirección por secreto del despliegue)
Grafo de compilación (8 aristas = 7 ProjectReference + 1 insumo de construcción):
  Domain → Application → Infrastructure → Api · Contracts → Api · Contracts → Web
  Domain → Infrastructure · Application → Api · Visor ─(bundle, target BuildVisor)─▶ Web
Niveles: 0 Domain, Contracts, Visor · 1 Application, Web · 2 Infrastructure · 3 Api
```

El diagrama resume `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L186-L218` y la dirección del
servidor de modelos, que no se escribe en el repositorio
(`SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L50-L51`).
La arista `Web → Api` es de tiempo de ejecución y no de compilación (`SDD/Docs/README.md#L73-L73`). La
composición de raíz declara **ocho** puertos: los cuatro originales y cuatro de la capa de IA
(`src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L45-L74`). Detalle del grafo, orden
topológico y arranque: → `04` §5, §8 y §9.

## §4 Magnitudes en 9cc8e3a

Recontadas al escribir este índice sobre el árbol de 9cc8e3a (`git ls-tree`/`git grep`), salvo donde se cita.

| Magnitud | Valor | Instrumento o fuente | Detalle en |
| --- | --- | --- | --- |
| Archivos versionados | **2.269**; 1.429 bajo `SDD/` y 680 en carpetas `_legacy/` | `git ls-tree -r` | `01` §4 |
| Carpetas de primer nivel con más peso | `SDD/` 1.429 · `samples/` 238 · `src/` 228 · `ai-layer/` 131 · `tests/` 92 · `docs-as-code/` 59 | `git ls-tree -r` | `01` §2 |
| ADR vigentes | **69** (22 de producto, 31 de la Api, 16 de la Web); ADR-14011 reservada sin archivo | `git ls-tree` sobre `*/Adrs/ADR-*` sin `_legacy/` | `15` §1 |
| Operaciones HTTP | 19: 18 bajo `/v1` y `/salud`; el prefijo se escribe en un solo lugar | `src/GeometriaFactory.Api/Endpoints/ContractRoutePrefix.cs#L36-L54` | `06` §3 |
| Pantallas del front | 15 directivas `@page` | `git grep '^@page'` | `09` §2 |
| Métodos de prueba | **539**: Domain 68, Application 89, Integration 353 (352 `[Fact]`/`[Theory]` + 1 `[ModelRealFact]`), E2E 29 | `git grep` de atributos | `11` §2 |
| Migraciones del almacén | 6; la última `20261111113527_ConceptTrace` | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20261111113527_ConceptTrace.cs#L12-L36` | `07` §6 |
| Samples | 20 carpetas: 17 corren y 3 son esqueleto | `samples/README.md#L24-L38`, `samples/README.md#L77-L77` | `13` §1 |
| Expedientes | 5 (`0001`–`0005`) | `git ls-tree SDD/Expedientes` | `17` §4 |
| Etiquetas de versión | 10, de `v0.1.0` a `v1.2.0` | `git tag --merged 9cc8e3a` | `12` §8 |

## §5 Qué cambió desde la 4.0 (5f07b12 → 9cc8e3a)

Entre las dos revisiones hay 107 commits, 38 fusiones y 430 archivos tocados (`git rev-list`,
`git diff --stat`). Lo que mueve la navegación:

| Cambio | Fuente | Índice |
| --- | --- | --- |
| Capa de IA V1 (pistas) construida y fusionada, apagada; V2 diferida | `ai-layer/README.md#L3-L8`, `changelog.md#L2142-L2157` | `20` (nuevo) |
| Asistente de conceptos «Preguntá un concepto» (rebanada), apagado | `changelog.md#L2158-L2186`, `src/GeometriaFactory.Web/appsettings.json#L4-L9` | `20`, `09` §4 |
| F-27 entra al intake 5.2 (Could Have) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183` | `02` §4 |
| Nueve ADR de producto de la capa de IA (14006–14010, 14012–14015) | `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L1-L12` | `15` §3 |
| Documentación como código: ficha, audiencias, regla de entrega, compuerta, portal | `docs-as-code/regla-de-entrega.md#L1-L14`, `scripts/docs-local.sh#L87-L139` | `21` (nuevo) |
| Nueva tabla `HuellaDeConsulta` y sexta migración | `src/GeometriaFactory.Infrastructure/Persistence/Migrations/20261111113527_ConceptTrace.cs#L12-L36` | `07` §3, §6 |
| De cuatro a ocho puertos en la composición de raíz | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L45-L74` | `04` §8 |
| Expediente 0005: los destinos del asistente abren la acción (`?ejemplo=1`, `?pistas=1`) | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/README.md#L3-L13` | `17` §6 |
| El recorrido E2E contra lo desplegado se mudó al repositorio privado `Lab-Geometria.Private` (PR #273) | `.github/workflows/e2e.yml#L3-L10` | `11` §2, `12` §7 |
| `Microsoft.Bcl.Cryptography` 10.0.16 fijada por aviso de seguridad (PR #274) | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L22-L28` | `04` §3 |

Sin cambios entre las dos revisiones: `visor/`, `samples/`, `SDD/Docs/Audit/` y la forma de trabajo
(→ `10`, `13`, `16`, `18`).

## §6 Decisiones clave (sólo el titular; el catálogo de 69 ADR está en `15`)

| Decisión | Fuente | Mecanismo en |
| --- | --- | --- |
| `RA-01` Ningún guion del navegador invoca la API | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L580-L580` | `02` §10, `09` |
| `RA-02` El bundle del visor es un **visualizador puro**: sin red, configuración ni identidad | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L581-L581`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-12003-Visualizador-Puro-Sin-Red-Ni-Identidad.md#L26-L40` | `10` §3 |
| `RA-03` Todo lo que el navegador obtiene del backend pasa por el front; ningún mensaje expone un servicio interno | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L582-L582` | `06`, `09` §5 |
| Host delgado; la composición de raíz es el único lugar de ensamblado | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00001-Host-Delgado-Con-Composicion-De-Raiz-Unica.md#L23-L35` | `04` §8 |
| Dos traducciones en orden, con tabla única y sin códigos inventados | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00004-Dos-Traducciones-Con-Tabla-Unica-Y-Sin-Codigos-Inventados.md#L23-L35` | `06` §6 |
| Modelo de dominio rico, invariantes explícitas, cero dependencias | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-02001-Modelo-De-Dominio-Rico-Con-Invariantes-Explicitas.md#L21-L26` | `05` §2 |
| Archivo único, escritor único, una unidad de trabajo por operación | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06002-Un-Archivo-Escritor-Unico-Y-Una-Unidad-De-Trabajo-Por-Operacion.md#L21-L31` | `07` |
| Derivación de clave anclada, parámetros versionados junto al valor | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06004-Derivacion-De-Clave-Anclada-Con-Parametros-Versionados.md#L23-L34` | `08` §3 |
| La API autentica **personas**, no aplicaciones | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00009-La-Api-Autentica-Personas-No-Aplicaciones.md#L31-L41` | `08` §2 |
| Versión en la ruta, sólo el MAJOR (`/v{MAJOR}/`); supera en parte a `ADR-00008` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00010-Version-En-La-Ruta-Solo-Major-Para-La-Superficie-Publica.md#L26-L56` | `06` §13 |
| Autorregistro por los dominios que declara el despliegue; canje protegido por cuenta | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00012-El-Autorregistro-Admite-Los-Dominios-Que-El-Despliegue-Declara.md#L27-L41`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00011-El-Canje-Se-Protege-Por-Cuenta-Y-El-Origen-Tolera-Una-Comision.md#L25-L33` | `08` §7, §8 |
| Render en el servidor con circuito interactivo; una sola salida al servicio de datos | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10001-Render-En-El-Servidor-Con-Circuito-Interactivo.md#L23-L34` | `09` §2, §5 |
| La ayuda de usuario acompaña sin resolver el trabajo | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10010-La-Ayuda-De-Usuario-Acompana-Sin-Resolver-El-Trabajo.md#L22-L27` | `09`, `21` §3 |
| El visor recibe piezas reconstruidas y no el texto del alumno | `SDD/Docs/Producto/Adrs/ADR-08006-El-Visor-Recibe-Piezas-Reconstruidas-Y-No-El-Texto.md#L35-L53` | `10` §9 |
| La llamada al modelo vive detrás de un puerto propio, en `Infrastructure/AI` | `SDD/Docs/Producto/Adrs/ADR-14006-La-Llamada-Al-Modelo-Vive-Detras-De-Un-Puerto-Propio.md#L27-L30` | `20` §5, §7 |
| Modelo chico sin razonamiento, con precarga; tope de 8 s por pedido para que el servicio corte antes que la Web | `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L46-L68` | `20` §3 |
| El asistente de conceptos responde con la ficha; el modelo es opcional (**Propuesta**, sin firma del PO) | `SDD/Docs/Producto/Adrs/ADR-14013-El-Asistente-De-Conceptos-Responde-Con-La-Ficha.md#L6-L21` | `20` §6 |
| La versión la calcula MinVer desde etiquetas; nada la escribe a mano | `Directory.Build.props#L29-L56` | `12` §2, §8 |
| Merge del PR por el agente, por delegación del PO, con guardas G1–G4 | `AGENTS.md#L65-L73` | `18` §5 |

## §7 Estado en una línea por fase

| Fase o línea | Estado en 9cc8e3a | Fuente |
| --- | --- | --- |
| `a`–`h` (andamiaje → circuito de revisión) | **Cerradas**; `h` cierra el alcance comprometido | `SDD/Docs/README.md#L182-L189` |
| `i` · Despliegue real | **Realizada (2026-09-06) y abierta**: falta la visita a la facultad, que mide `PT-05` (sin medir) y presencia el circuito completo sobre el despliegue (no presenciado), y después el OK del PO sobre los seis criterios | `SDD/Docs/README.md#L190-L190`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L497-L515` |
| `j…` · Agregados (F-15..F-17) | No planificada | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L65-L65` |
| `k` · API pública `/v1/` y versionado | **Cerrada** con OK del PO el 2026-09-13 | `SDD/Docs/README.md#L191-L191` |
| Capa de IA V1 · pistas (EXP-0002) | Construida y fusionada (PR #237), **apagada**; en trámite | `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L3-L13` |
| Capa de IA V2 · borrador del comentario | Especificada y **diferida** | `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L184-L187` |
| Asistente de conceptos (EXP-0004) | Rebanada construida, **apagada**; nueve fichas en `borrador` hasta la firma del PO | `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L3-L13` |
| Diálogo con destinos que abren la acción (EXP-0005) | En trámite; IA apagada por omisión | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/README.md#L3-L13` |
| Documentación como código (EXP-0003) | PR-P1..P7 hechos en este repo; PR-P8..P10 (servicio, contenedor y exposición pública del portal) van al repositorio privado de despliegue y no se pueden verificar desde acá; PR-P10 requiere el OK del PO (→ `21` §6, §7) | `SDD/Expedientes/0003-DocsAsCode/actuaciones/024-constancia-pr-p7-imagen-del-portal.md#L15-L56`, `SDD/Expedientes/0003-DocsAsCode/actuaciones/018-resolucion-portal-de-documentacion.md#L88-L101` |
| Versionado | Última etiqueta `v1.2.0`; 112 commits después sin etiquetar | `git describe --tags 9cc8e3a`; `12` §14 |

El avance de construcción se registra sólo en `changelog.md`, y cuando difiere del historial **gana el
historial** (`changelog.md#L8-L10`). Las dos entradas de la capa de IA no llevan fecha en el título y no
hay entradas posteriores al 2026-11-11 (`changelog.md#L2142-L2186`). Tabla completa, criterios y lista
única de pendientes del PO: → `03` §3 y §8.

---

## §8 Mapa de navegación: pregunta → índice

### §8.1 Producto, alcance y avance

| Si la pregunta es… | Índice |
| --- | --- |
| ¿Dónde está un documento de `SDD/`, qué autoridad tiene sobre otro y en qué orden se lee? | [`01_Corpus-Documental-SDD.md`](01_Corpus-Documental-SDD.md) §7, §10 |
| ¿Cuántos archivos tiene cada carpeta del corpus y cuántos son `_legacy/`? | `01` §4 |
| ¿Qué necesidad cubre, qué capacidades `F-01..F-27` tiene y cuáles quedaron fuera? | [`02_Requerimientos-Necesidades-Y-Alcance.md`](02_Requerimientos-Necesidades-Y-Alcance.md) §4, §7 |
| ¿Qué dicen `RA-01..03`, las restricciones del cliente (datos personales) o las asunciones del intake? | `02` §8, §10, §13 |
| ¿Qué navegadores y plataformas soporta? | `02` §11 |
| ¿En qué fase está, qué cerró cada una y qué falta para cerrar `i`? | [`03_Roadmap-Avance-Backlog-Y-Pendientes.md`](03_Roadmap-Avance-Backlog-Y-Pendientes.md) §3 |
| ¿Qué queda abierto hoy y quién lo cierra? (lista única) | `03` §8 |
| ¿Dónde están las historias `US`, las tareas `BT`, el DoR y los Mini-Plan? | `03` §6, §7 |

### §8.2 Código y arquitectura

| Si la pregunta es… | Índice |
| --- | --- |
| ¿Cuáles son los 7 proyectos, el grafo y el orden de construcción? | [`04_Arquitectura-Y-Proyectos.md`](04_Arquitectura-Y-Proyectos.md) §3, §5 |
| ¿Cómo arranca cada `Program.cs`, qué puertos conecta la composición de raíz y qué guardas tiene el arranque? | `04` §8, §9, §11, §12 |
| ¿Qué entidades, invariantes `INV`, reglas `RN`/`RC` y máquinas de estado hay? | [`05_Dominio-Interpretacion-Y-Reglas-De-Negocio.md`](05_Dominio-Interpretacion-Y-Reglas-De-Negocio.md) §2, §5–§8 |
| ¿Cómo se interpreta el texto del alumno y se compara declarado contra derivado? | `05` §11 |
| ¿Qué observaciones reciben pistas y qué datos viajan al modelo? | `05` §12 |
| ¿Qué rutas expone la API bajo `/v1/`, qué tipos viajan y qué `ErrorCode` devuelve? | [`06_Superficie-HTTP-Y-Contratos.md`](06_Superficie-HTTP-Y-Contratos.md) §3, §5, §6 |
| ¿Qué es la instantánea `docs-as-code/api/openapi-v1.json` y qué política de deprecación rige? | `06` §10, §13 |
| ¿Dónde y cómo se guarda, qué migraciones hay y cómo se respalda y restituye? | [`07_Persistencia-Y-Almacen.md`](07_Persistencia-Y-Almacen.md) §3, §6, §9 |
| ¿Cómo se autentica, se firma el acceso, se revoca, se limita la tasa, se sostiene la sesión y qué guardianes y protección de datos tiene el front? | [`08_Seguridad-Identidad-Y-Sesion.md`](08_Seguridad-Identidad-Y-Sesion.md) §3–§11 |
| ¿Qué configuración de seguridad lee el servicio (sólo nombres)? | `08` §12 |
| ¿Qué pantallas hay, qué componentes y cómo llama el front al servicio? | [`09_Front-Web-Y-Experiencia-De-Uso.md`](09_Front-Web-Y-Experiencia-De-Uso.md) §2, §3, §5 |
| ¿Cómo se ven las pistas y el asistente en la pantalla? | `09` §4 |
| ¿Qué dicen los wireframes, la línea base visual y las maquetas HTML? | `09` §10, §11 |
| ¿Cómo funciona el visor 3D, su fachada de seis funciones y cómo se genera el bundle? | [`10_Visor-3D.md`](10_Visor-3D.md) §4, §7 |

### §8.3 Capa de IA

| Si la pregunta es… | Índice |
| --- | --- |
| ¿Qué capacidades de IA hay, en qué estado y con qué llave se encienden? | [`20_Capa-De-IA-Y-Ensayos.md`](20_Capa-De-IA-Y-Ensayos.md) §2 |
| ¿Qué pide la especificación V1 de pistas y qué contrato de plantillas rige? | `20` §3 |
| ¿Qué es V2 y por qué está diferida? | `20` §4 |
| ¿Qué ADR de IA hay y cuál falta firmar? | `20` §5, `15` §3 |
| ¿Cómo responde «Preguntá un concepto» y de dónde salen las fichas? | `20` §6, `21` §3 |
| ¿Dónde está el código de `Infrastructure/AI`, `Application/Concepts` y la precarga? | `20` §7 |
| ¿Qué ensayos se corrieron, con qué banco y qué falta (lectura docente)? | `20` §8 |
| ¿Qué dicen los expedientes 0002 y 0004, folio por folio? | `20` §9, §10 |

### §8.4 Calidad, entrega, documentación y ejemplos

| Si la pregunta es… | Índice |
| --- | --- |
| ¿Qué baterías de prueba hay, qué puertas `QG`/`verify-*`/`PT` y cómo se corre cada una? | [`11_Pruebas-Puertas-Y-Calidad.md`](11_Pruebas-Puertas-Y-Calidad.md) §2, §4–§6 |
| ¿Qué umbrales de cobertura rigen y qué no se ejecutó al indexar? | `11` §3, §10 |
| ¿Cómo se construye, qué variables pide, qué imágenes hay y qué hace cada workflow? | [`12_DevOps-Construccion-Versionado-Y-Despliegue.md`](12_DevOps-Construccion-Versionado-Y-Despliegue.md) §3, §4, §6, §7 |
| ¿Cómo se despliega, cómo se vuelve atrás y qué es el canal FTP? | `12` §9 |
| ¿Cómo lo levanto en limpio en mi máquina? | `12` §12 |
| ¿Cómo se versiona y cuándo se etiqueta? | `12` §8 |
| ¿Hay un ejemplo que corra para una capa dada, y qué colección de peticiones existe? | [`13_Samples-Ejecutables.md`](13_Samples-Ejecutables.md) §3, §6 |
| ¿Qué piezas tiene `docs-as-code/`, a qué audiencia se entregan y qué regla rige la entrega? | [`21_Docs-As-Code-Y-Portal.md`](21_Docs-As-Code-Y-Portal.md) §2 y §11 de este índice |
| ¿Qué controles corre la compuerta de docs, cuáles bloquean y cuáles avisan? | `21` §4 |
| ¿Cómo se construye el portal, qué publica y qué capa ofrece a los agentes? | `21` §5 |
| ¿En qué quedó el expediente 0003? | `21` §6 |

### §8.5 Lenguaje, decisiones y proceso

| Si la pregunta es… | Índice |
| --- | --- |
| ¿Cómo se nombra un concepto en código? ¿Qué significa un término? | [`14_Glosario-Y-Nomenclatura.md`](14_Glosario-Y-Nomenclatura.md) §2, §17 |
| ¿Qué nombres de la capa de IA están en la norma? | `14` §9 |
| ¿Qué ADR rige un tema, cuál supera a cuál y qué decidió el PO? | [`15_Decisiones-ADR.md`](15_Decisiones-ADR.md) §2–§7 |
| ¿Qué mesa o auditoría encontró algo y cómo terminó? ¿Qué es una reanudación? | [`16_Mesas-Auditorias-Y-Reanudaciones.md`](16_Mesas-Auditorias-Y-Reanudaciones.md) §2, §3 |
| ¿Qué migración normativa produjo una carpeta `_legacy/`? ¿Qué dicen los expedientes 0001 y 0005? | [`17_Migraciones-Normativas-Y-Expedientes.md`](17_Migraciones-Normativas-Y-Expedientes.md) §1, §5–§7 |
| ¿Qué expedientes hay y en qué estado está cada uno? | `17` §4 |
| ¿Qué tiene que hacer un agente antes de terminar un cambio, qué no toca y cómo fusiona? | [`18_Forma-De-Trabajo-Y-Agentes.md`](18_Forma-De-Trabajo-Y-Agentes.md) §4, §5 |
| ¿Le pasó a alguien este problema de entorno (puerto, permisos, herramienta)? | `18` §7 (bitácora `EVE-xxxxx`) |
| ¿Qué cifras se recontaron y qué divergencias entre fuentes quedaron a la vista? | [`19_Observaciones-Del-Indexado.md`](19_Observaciones-Del-Indexado.md) |

## §9 Rutas de lectura por tarea (entrada + 1–2 índices)

| Tarea | Leer |
| --- | --- |
| Agregar o cambiar un endpoint | `06` → `05` (regla) → `11` (puertas) |
| Cambiar una regla de interpretación o de estado de un trabajo | `05` → `11` |
| Tocar una pantalla o la ayuda de usuario | `09` → `14` (nombres) o `21` (ayuda en el punto de uso) |
| Tocar el visor | `10` → `11` (bancos del visor, PT-02/PT-03) |
| Cambiar el esquema | `07` → `12` (respaldo antes de desplegar) |
| Tocar autenticación, sesión o límite de tasa | `08` → `06` |
| Tocar pistas, asistente o el cliente del modelo | `20` → `05` §12 o `09` §4 |
| Encender la capa de IA en un despliegue | `20` §2 → `12` §4 (claves y manifiesto) |
| Agregar o renombrar un nombre de IA | `14` §9 → `20` |
| Cambiar un documento de `docs-as-code/` o un control de la compuerta | `21` §4 → `11` |
| Tocar el portal de documentación | `21` §5 → `12` §7 |
| Desplegar o volver atrás | `12` §9 → `07` §9 |
| Levantar el producto en limpio | `12` §12 → `13` |
| Preparar un PR | `18` §4 → `11` |
| Saber qué falta para cerrar una fase o qué espera la firma del PO | `03` §3, §8 → `16` §6 |
| Proponer una decisión | `15` → `16` |
| Abrir o continuar un expediente | `17` §4 → `20` o `21` |
| Ubicar un documento histórico | `17` §7 → `01` |
| Contrastar una cifra antes de citarla | `19` → el índice del dominio |
| Entender el producto sin conocerlo | este índice → `02` §2 → `04` §2 |

## §10 Lo que más cuesta si no se sabe

| Hecho | Fuente | Detalle en |
| --- | --- | --- |
| En desarrollo el servicio escucha en **5080**, no en 8080: la configuración de Kestrel gana sobre `ASPNETCORE_URLS`; publicar `-p <libre>:5080` (las imágenes de `deploy/` exponen 8080) | `AGENTS.md#L79-L79`, `src/GeometriaFactory.Api/appsettings.Development.json#L2-L5`, `deploy/Dockerfile#L108-L108` | `12` §5 |
| Sin `ConnectionStrings:Store` el servicio no arranca, a propósito: no hay ruta por omisión | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L86-L108` | `07` §9, `04` §8 |
| `AccessToken__SigningKey` (secreto, ≥ 32 bytes) no está en el repo ni en la imagen; sin ella el servicio no arranca | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L160-L195`, `scripts/run-api.sh#L67-L92` | `08` §4, `12` §4 |
| `TreatWarningsAsErrors`: una advertencia detiene la construcción (`QG-01`) | `Directory.Build.props#L17-L19` | `11` §4, `12` §2 |
| **Fusionar no es encender**: la capa de IA queda apagada (`HintsEnabled`, `ConceptsEnabled` en `false`) hasta un cambio de configuración del PO | `src/GeometriaFactory.Api/appsettings.json#L16-L25`, `ai-layer/03-ADR.md#L132-L132` | `20` §2 |
| El tope de la IA es de 8 s por pedido para que el servicio corte antes que la Web (10 s); con el modelo en CPU la pista sale casi siempre de plantilla | `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L58-L66` | `20` §3 |
| La composición conecta ocho puertos, pero varios documentos y la puerta QG-10 siguen hablando de cuatro | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L45-L74`, `tests/GeometriaFactory.Integration.Tests/CompositionGateTests.cs#L27-L51` | `04` §15, `11` §11 |
| El recorrido E2E contra el laboratorio desplegado ya no vive acá: está en `Lab-Geometria.Private` y se dispara a mano | `.github/workflows/e2e.yml#L3-L10` | `11` §2, `12` §7 |
| `lab-geometria-web` y `lab-geometria-api` son el despliegue real del PO: ni `exec`, ni reinicio, ni lectura de volúmenes | `AGENTS.md#L64-L64` | `18` §5 |
| La delegación del merge vive sólo en `AGENTS.md`, que es derivado: regenerarlo desde el contrato la borraría | `AGENTS.md#L3-L5`, `AGENTS.md#L67-L73` | `18` §2, §5 |
| La imagen del SDK no trae `jq`, `python3` ni `sqlite3`; no se agregan | `AGENTS.md#L81-L81` | `18` §7 (`EVE-00005`) |
| `coverage.sh` sale 2 si no pudo medir: **2 no es aprobación** | `AGENTS.md#L32-L32` | `11` §3 |
| El manifiesto dice «con MudBlazor», pero el front no lo referencia: es un apartamiento declarado | `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L9-L18` | `04` §3, §15 |
| El README raíz del corpus todavía omite la categoría 04 «porque ninguna unidad usa modelos de lenguaje» | `SDD/Docs/README.md#L166-L166` | `01` §12 |

## §11 Regla de entrega de la documentación (expediente 0003)

| Pieza | Dónde | Qué fija |
| --- | --- | --- |
| Regla de entrega, `RD-GEO-002` | Lab-Geometria · `docs-as-code/regla-de-entrega.md` (texto en `docs-as-code/regla-de-entrega.md#L27-L32`) | Todo documento de estos dos repositorios públicos lleva `delivery: publico`; el agente hereda la audiencia de su usuario y por este canal sólo recibe `publico` |
| Registro de audiencias, `AUD-GEO-001` | Lab-Geometria · `docs-as-code/AUD-geometria.md` (tabla en `docs-as-code/AUD-geometria.md#L22-L28`) | A quién se entrega cada pieza (`alumno`, `docente`, `consumidor-api`), con qué nivel —todas `publico`— y dónde se cumple |
| Requerimiento `RD-02` | `docs-as-code/regla-de-entrega.md#L35-L39` | El instrumento es el control `delivery-publico` |

Texto de la regla, transcrito literal de `docs-as-code/regla-de-entrega.md#L27-L32` en 9cc8e3a:

```text
Regla de entrega (expediente 0003). En Lab-Geometria y Lab-Geometria.Documentacion, ambos públicos, todo
documento lleva `delivery: publico`; no se crean piezas `producto`, `restringido` ni `interno`. El agente
hereda la audiencia de su usuario y por este canal sólo recibe `publico`. La ayuda de uso explica el campo
y el formato; la discrepancia la comenta la capa de pistas (expediente 0002) y la ayuda no la duplica.
La forma de la API es pública cuando `Documentacion:Publicada` está encendida (/openapi/v1.json,
/documentacion); su instantánea la regenera la automatización. Control: `delivery-publico` en docs.yml.
```

**Esta base es material `publico`**: la ia-db es parte del canal de agente que la regla nombra
(`docs-as-code/regla-de-entrega.md#L18-L20`), y por eso no lleva secretos, valores de claves, IPs ni
correos de personas.

Dónde corre el control en 9cc8e3a: `delivery-publico` se ejecuta sobre `docs-as-code/**` con `--exigir`
y en modo `avisa` por omisión (`scripts/docs-local.sh#L34-L34`, `scripts/docs-local.sh#L94-L94`) y sobre
`SDD/Docs/**` en `avisa` (`scripts/docs-local.sh#L139-L139`); la compuerta la invoca el job `docs`
(`.github/workflows/docs.yml#L44-L45`). Las anclas de la propia regla (`:87` y `:101`) quedaron
desplazadas, y su nota de que la instantánea OpenAPI «hoy no existe» es obsoleta
(`docs-as-code/regla-de-entrega.md#L50-L54`; → `21` §7). El repositorio
`Lab-Geometria.Documentacion` no tiene compuerta propia.

## §12 Vigencia

Todo lo que esta base declara vale sobre Lab-Geometria `main` 9cc8e3a (2026-12-10). Para el avance vivo, la
fuente es `changelog.md` y el historial git; cuando difieren, **gana el historial** (`changelog.md#L8-L10`).
Si una fuente contradice a un índice, **manda la fuente**. Qué cambió después de esta revisión y cómo se
regeneró la base: el manifiesto de generación de [`../README.md`](../README.md). Las cifras recontadas y las
divergencias entre fuentes: → `19`.

## §13 Fuentes

- `AGENTS.md`, `README.md`, `Directory.Build.props`, `changelog.md`
- `SDD/Docs/README.md`, `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md`
- `SDD/Docs/00-Contexto/Roadmap-Producto.md`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md`
- `SDD/Docs/Producto/Adrs/ADR-*.md`, `SDD/Docs/Unidades-Entrega/*/05-Arquitectura-Tecnica/Adrs/ADR-*.md`
- `SDD/Expedientes/*/README.md`, `SDD/Expedientes/0003-DocsAsCode/actuaciones/*.md`
- `src/*/*.csproj`, `src/GeometriaFactory.Api/appsettings*.json`, `src/GeometriaFactory.Web/appsettings.json`
- `src/GeometriaFactory.Api/Composition/CompositionRoot.cs`, `src/GeometriaFactory.Api/Endpoints/ContractRoutePrefix.cs`
- `src/GeometriaFactory.Infrastructure/Persistence/Migrations/*.cs`
- `tests/*/*.csproj`, `tests/GeometriaFactory.Integration.Tests/CompositionGateTests.cs`
- `visor/package.json`, `visor/geometriafactory-visor.csproj`, `samples/README.md`
- `deploy/Dockerfile`, `scripts/run-api.sh`, `scripts/docs-local.sh`, `.github/workflows/*.yml`
- `ai-layer/README.md`, `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md`, `ai-layer/03-ADR.md`
- `docs-as-code/regla-de-entrega.md`, `docs-as-code/AUD-geometria.md`
