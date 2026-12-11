# ia-db — Fábrica de Geometría (`Lab-Geometria`)

> **Instrucción para IA.** Este archivo es el **punto de entrada único** a la base de conocimiento
> del repositorio `Lab-Geometria`. Leelo primero y completo; después cargá **sólo** los uno o dos
> índices que la tabla de navegación indique para tu tarea. No recorras el repositorio entero ni
> cargues el corpus `SDD/` completo: son **2.269 archivos versionados**, 1.429 de ellos bajo `SDD/`
> y 680 en carpetas `_legacy/`. Cada afirmación de los índices cita su fuente como
> `ruta/archivo.ext#Lx-Ly`, con la ruta desde la raíz de `Lab-Geometria` y el rango de líneas en la
> revisión `9cc8e3a`: cuando necesites el detalle, abrí ese rango, no el árbol. Si la fuente
> contradice al índice, **manda la fuente**. Las remisiones entre índices se escriben «→ NN».

---

## §1 Tabla de navegación

| Necesitás saber… | Leé este índice |
| --- | --- |
| Visión, stack, decisiones clave, estado y el mapa completo «pregunta → índice» | [`indexes/00_MASTER-INDEX.md`](indexes/00_MASTER-INDEX.md) |
| Dónde vive cada documento de `SDD/` (y de las áreas documentales fuera de él) y qué autoridad tiene sobre otro | [`indexes/01_Corpus-Documental-SDD.md`](indexes/01_Corpus-Documental-SDD.md) |
| Qué se pidió: necesidades `NB-n`, capacidades `F-01..F-27`, exclusiones, `RA-01..03` | [`indexes/02_Requerimientos-Necesidades-Y-Alcance.md`](indexes/02_Requerimientos-Necesidades-Y-Alcance.md) |
| En qué fase está, etiquetas, backlog y lo que queda abierto | [`indexes/03_Roadmap-Avance-Backlog-Y-Pendientes.md`](indexes/03_Roadmap-Avance-Backlog-Y-Pendientes.md) |
| Unidades de entrega, los 7 proyectos, el grafo, la composición y el arranque | [`indexes/04_Arquitectura-Y-Proyectos.md`](indexes/04_Arquitectura-Y-Proyectos.md) |
| Entidades, invariantes, reglas de negocio e interpretación declarado/derivado | [`indexes/05_Dominio-Interpretacion-Y-Reglas-De-Negocio.md`](indexes/05_Dominio-Interpretacion-Y-Reglas-De-Negocio.md) |
| Rutas `/v1/`, tipos de `Contracts`, códigos de error, OpenAPI y la superficie de la capa de IA | [`indexes/06_Superficie-HTTP-Y-Contratos.md`](indexes/06_Superficie-HTTP-Y-Contratos.md) |
| Almacén SQLite, esquema, migraciones, respaldo y restauración | [`indexes/07_Persistencia-Y-Almacen.md`](indexes/07_Persistencia-Y-Almacen.md) |
| Identidad, credenciales, acceso firmado, límite de tasa, cabeceras y sesión | [`indexes/08_Seguridad-Identidad-Y-Sesion.md`](indexes/08_Seguridad-Identidad-Y-Sesion.md) |
| Pantallas Blazor, paneles de IA en la pantalla, cliente hacia el servicio y maquetas | [`indexes/09_Front-Web-Y-Experiencia-De-Uso.md`](indexes/09_Front-Web-Y-Experiencia-De-Uso.md) |
| El visor 3D: fachada, bundle TypeScript/three.js y su verificación | [`indexes/10_Visor-3D.md`](indexes/10_Visor-3D.md) |
| Baterías de prueba, puertas `QG`/`verify-*`/`PT` e instrumentos de `tools/` | [`indexes/11_Pruebas-Puertas-Y-Calidad.md`](indexes/11_Pruebas-Puertas-Y-Calidad.md) |
| Construir, configurar, versionar, imágenes, workflows y desplegar | [`indexes/12_DevOps-Construccion-Versionado-Y-Despliegue.md`](indexes/12_DevOps-Construccion-Versionado-Y-Despliegue.md) |
| Los samples ejecutables por capa y nivel | [`indexes/13_Samples-Ejecutables.md`](indexes/13_Samples-Ejecutables.md) |
| Cómo se nombra algo y qué significa cada término | [`indexes/14_Glosario-Y-Nomenclatura.md`](indexes/14_Glosario-Y-Nomenclatura.md) |
| Las ADR (producto, unidades y capa de IA) y las decisiones del Product Owner | [`indexes/15_Decisiones-ADR.md`](indexes/15_Decisiones-ADR.md) |
| Mesas de expertos, auditorías y reanudaciones | [`indexes/16_Mesas-Auditorias-Y-Reanudaciones.md`](indexes/16_Mesas-Auditorias-Y-Reanudaciones.md) |
| Migraciones normativas del marco SDD, `_legacy/`, catálogo de expedientes, EXP-0001 y EXP-0005 | [`indexes/17_Migraciones-Normativas-Y-Expedientes.md`](indexes/17_Migraciones-Normativas-Y-Expedientes.md) |
| Cómo trabaja un agente: construir, probar, límites, merge delegado, eventualidades | [`indexes/18_Forma-De-Trabajo-Y-Agentes.md`](indexes/18_Forma-De-Trabajo-Y-Agentes.md) |
| Qué se recontó al indexar y qué divergencias entre fuentes quedaron abiertas | [`indexes/19_Observaciones-Del-Indexado.md`](indexes/19_Observaciones-Del-Indexado.md) |
| Capa de IA: pistas (V1), borrador de comentario (V2), asistente de conceptos, ensayos, EXP-0002 y EXP-0004 | [`indexes/20_Capa-De-IA-Y-Ensayos.md`](indexes/20_Capa-De-IA-Y-Ensayos.md) |
| Docs-as-code: piezas, ayuda al usuario, regla de entrega, guarda documental, compuerta, portal y EXP-0003 | [`indexes/21_Docs-As-Code-Y-Portal.md`](indexes/21_Docs-As-Code-Y-Portal.md) |

---

## §2 Resumen ejecutivo

| Campo | Valor |
| --- | --- |
| Proyecto | **Fábrica de Geometría** — laboratorio de geometría de la cátedra de Programación 2, repositorio público de consulta (`README.md#L1-L3`) |
| Tipo | **2 unidades de entrega** — `GeometriaFactory-Api` (`rest-api`, servicio de datos) y `GeometriaFactory-Web` (`web-monolith`, front público con el visor) — sobre **7 proyectos de código** (`AGENTS.md#L11-L11`; `SDD/Docs/README.md#L50-L56`) |
| Stack | C# sobre **.NET 10** (`Directory.Build.props#L11-L12`) · ASP.NET Core con JWT Bearer y OpenAPI/Scalar (`src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L26-L26`, `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L38-L38`) · **Blazor Interactive Server** en el front (`SDD/Docs/README.md#L79-L89`) · **EF Core 10.0.11 sobre SQLite** (`src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L20-L20`) · visor en **TypeScript 5.6.3 + webpack 5.95.0 + three.js 0.169.0** (`visor/package.json#L15-L20`) · capa de IA con **OllamaSharp 5.5.0** (`src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L42-L42`) · pruebas xUnit y NUnit/Playwright (`tests/GeometriaFactory.Domain.Tests/GeometriaFactory.Domain.Tests.csproj#L14-L14`, `tests/GeometriaFactory.E2ETests/GeometriaFactory.E2ETests.csproj#L25-L26`) · versión por **MinVer** desde las etiquetas (`Directory.Build.props#L55-L59`) |
| Repositorio indexado | `PROG2/Geometria/Lab-Geometria`, rama `main`, revisión **`9cc8e3a`** (fusión del PR #273, 2026-12-10); última etiqueta `v1.2.0` (2026-09-15) |
| Repositorio de esta base | `PROG2/Geometria/Lab-Geometria.Documentacion` (`ia-db/`) |
| Versión de esta base | **5.0** · generada el 2026-12-10 |
| Estado | Fases `a`–`h` y `k` (API pública `/v1/`) **cerradas**; `i` (despliegue real) realizada el 2026-09-06 y **no cerrada** (`SDD/Docs/README.md#L178-L191`; detalle → 03). Capa de IA: V1 · Pistas fusionada (PR #237) y **apagada por omisión**; V2 diferida; asistente de conceptos construido y apagado, fichas en `borrador` (`SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L7-L9`; `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L7-L9`; → 20) |
| Marco documental | **SDD**: el corpus `SDD/Docs/` gobierna el repositorio (`AGENTS.md#L13-L13`); además, docs-as-code con regla de entrega pública (`README.md#L8-L8`; → 21) |

**Función principal.** El alumno pega el texto JSON que emite su propio programa; el producto lo
interpreta, reconstruye las figuras, **señala las discrepancias entre el valor declarado y el que se
deriva de las dimensiones** y las dibuja en 3D; el docente habilita cuentas, revisa lo que la comisión
entregó y deja su desenlace (`AGENTS.md#L9-L9`; `SDD/Docs/README.md#L36-L38`).

**Arquitectura en una línea.** El navegador sólo habla con el front Blazor, que llama **servidor a
servidor** con credencial firmada al servicio de datos bajo `/v1/`, dueño del dato y de las reglas
sobre un único almacén SQLite; el visor 3D es un bundle **sin red, configuración ni conocimiento del
sistema** (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L580-L582`; → 04).

---

## §3 Estructura

### §3.1 Esta base

```text
ia-db/
├── README.md                                          ← Punto de entrada único (este archivo) y manifiesto
└── indexes/
    ├── 00_MASTER-INDEX.md                             Visión, stack, decisiones clave, pregunta → índice
    ├── 01_Corpus-Documental-SDD.md                    Mapa y autoridad del árbol SDD/ y de las áreas documentales
    ├── 02_Requerimientos-Necesidades-Y-Alcance.md     NB, F-01..F-27, X-n, RA, asunciones
    ├── 03_Roadmap-Avance-Backlog-Y-Pendientes.md      Fases, etiquetas, changelog, backlog, abiertos
    ├── 04_Arquitectura-Y-Proyectos.md                 Unidades, proyectos, grafo, composición, arranque
    ├── 05_Dominio-Interpretacion-Y-Reglas-De-Negocio.md  Entidades, INV, RN, RC, máquinas de estado
    ├── 06_Superficie-HTTP-Y-Contratos.md              /v1/, Contracts, errores, OpenAPI, superficie de IA
    ├── 07_Persistencia-Y-Almacen.md                   DbContext, esquema, migraciones, respaldo
    ├── 08_Seguridad-Identidad-Y-Sesion.md             Credencial, token, tasa, cabeceras, sesión
    ├── 09_Front-Web-Y-Experiencia-De-Uso.md           Rutas, componentes, paneles de IA, cliente, maquetas
    ├── 10_Visor-3D.md                                 Fachada, bundle, verificación
    ├── 11_Pruebas-Puertas-Y-Calidad.md                Baterías, QG, verify-*, PT, tools/
    ├── 12_DevOps-Construccion-Versionado-Y-Despliegue.md  Build, config, imágenes, CI, despliegue
    ├── 13_Samples-Ejecutables.md                      Samples por capa y nivel
    ├── 14_Glosario-Y-Nomenclatura.md                  Norma de nombres y vocabulario
    ├── 15_Decisiones-ADR.md                           ADR y decisiones del PO
    ├── 16_Mesas-Auditorias-Y-Reanudaciones.md         Mesas, auditorías, reanudaciones
    ├── 17_Migraciones-Normativas-Y-Expedientes.md     Migraciones SDD, _legacy, catálogo de expedientes, EXP-0001 y 0005
    ├── 18_Forma-De-Trabajo-Y-Agentes.md               Contrato de agentes, límites, merge delegado
    ├── 19_Observaciones-Del-Indexado.md               Recuentos y divergencias abiertas
    ├── 20_Capa-De-IA-Y-Ensayos.md                     ai-layer/, pistas, borrador, conceptos, ensayos, EXP-0002 y 0004
    └── 21_Docs-As-Code-Y-Portal.md                    docs-as-code/, .docs-guard/, docker/docs, compuerta, portal, EXP-0003
```

Los índices `00`–`19` conservan el tema que tenían en la 4.0; `20` y `21` son nuevos en la 5.0.

### §3.2 El repositorio indexado (primer nivel, archivos versionados en `9cc8e3a`)

```text
Lab-Geometria/
├── README.md, AGENTS.md, changelog.md   Puntero · contrato de agentes derivado · registro de avance (→ 03, 18)
├── GeometriaFactory.sln, Directory.Build.props, *.runsettings, .editorconfig   Solución y propiedades comunes (→ 04, 11, 12, 18)
├── .config/ (1) · .devcontainer/ (1) · .github/ (5)   Herramientas dotnet, entorno de desarrollo, workflows (→ 12; docs*.yml → 21)
├── .publish-web-offline.htm, .gitignore Página de mantenimiento del canal FTP · ignorados (→ 12)
├── SDD/ (1429)                          Corpus que gobierna el producto: Docs/, Intake/, Expedientes/ (0001–0005), Maquetas/ (→ 01)
├── ai-layer/ (131)                      Especificación de la capa de IA y ensayos (→ 20)
├── docs-as-code/ (59) · .docs-guard/ (7) · docker/ (4)   Documentación como código, guarda documental, imagen del portal (→ 21)
├── src/ (228)                           Seis proyectos .NET: Domain, Contracts, Application, Infrastructure, Api, Web (→ 04)
├── visor/ (15)                          Séptimo proyecto: bundle TypeScript/three.js (→ 10)
├── tests/ (92)                          Cuatro baterías: Domain, Application, Integration, E2E (→ 11)
├── samples/ (238)                       Ejemplos ejecutables por capa y nivel (→ 13)
├── scripts/ (29) · tools/ (13)          Guiones de construir/correr/puertas/docs e instrumentos de medición (→ 07, 11, 12, 21)
├── deploy/ (5)                          Dockerfile del servicio, del front y de E2E, compose.yaml, manifiesto de claves de IA (→ 12, 20)
└── .vscode/ (2)                         Excluido por Profile
```

Recuentos: `git -C Lab-Geometria ls-tree -r --name-only 9cc8e3a <ruta> | wc -l`. De los 59 archivos de
`docs-as-code/`, 4 son del tercero `portal/vendor/redoc/` y quedan excluidos (se nombran en `21`).

---

## §4 Restricciones para un agente que use esta base

- **Esta base no se edita a mano por partes sueltas.** Se regenera o se actualiza con el prompt del
  manifiesto, que también ajusta versión, fecha y revisión, y revisa `19`. Un arreglo puntual que no
  pase por ese circuito deja el manifiesto mintiendo sobre lo que la base mide.
- **La base no es fuente por encima del repositorio.** Es un índice con citas: ante una diferencia
  entre un índice y el rango citado de `Lab-Geometria`, manda el repositorio; las divergencias entre
  fuentes que ya se conocían están en `19` y **no se resuelven desde esta base**.
- **Verificar la vigencia contra el manifiesto antes de confiar en un dato.** Todo vale sobre `9cc8e3a`.
  Si `git -C Lab-Geometria diff --name-only 9cc8e3a..main` no está vacío, mirar en la tabla de ruteo
  qué índices pueden haber quedado viejos y leer la fuente para esas rutas. El avance vivo es
  `changelog.md` más el historial git, y cuando difieren **gana el historial** (`changelog.md#L8-L9`).
- **Regla de entrega: `delivery: publico`.** `Lab-Geometria` y `Lab-Geometria.Documentacion` son
  públicos: todo documento lleva `delivery: publico` y no se crean piezas `producto`, `restringido`
  ni `interno` (`docs-as-code/regla-de-entrega.md#L26-L33`; ver 21 §2.4). Esta base es material
  `publico`: no se escriben secretos, valores de claves o contraseñas, IP (los hosts van por nombre)
  ni correos de personas reales.
- **El merge de este repositorio de documentación se rige por la delegación asentada en la sección «Entrega»
  de su `README.md` de raíz**, no por las reglas de `Lab-Geometria`. Si ese asiento no existe, el merge es manual: sin él rige el
  padre, `/IA/IA.Knowledge.Base/Knowledges/Knowledge-Conformacion-Pull-Request-Manual.md`
  (`Knowledge-Conformacion-Pull-Request-Automatico.md` §0 y §3.1).
- **`Lab-Geometria` se cambia por sus propias reglas.** Antes de tocarlo, leer `AGENTS.md`, derivado
  de `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md`, que manda si divergen
  (`AGENTS.md#L3-L5`; → 18). Sus límites sin confirmación humana (`AGENTS.md#L55-L65`):
  `PROMPTs/` de cualquier repositorio es del Product Owner; `_legacy/` es registro histórico y no se
  reescribe (esta base lo cuenta y ubica en `01` y `17`, sin indexar su contenido); el intake y los
  requerimientos técnicos se elevan, no se corrigen; el `PRODUCT-MANIFEST` y los apartamientos se declaran, no se ejercen por conveniencia; el almacén de trabajo no se toca con rutinas
  destructivas sin archivo propio; los contenedores `lab-geometria-web` y `lab-geometria-api` son el
  despliegue real del PO: ni `exec`, ni reinicio, ni lectura de sus volúmenes.
- **El merge en `Lab-Geometria` lo hace el agente por delegación del PO**, con las guardas **G1–G4**,
  techo de espera de 60 min y excepción manual ante un cuestionamiento particular o una decisión
  irreversible con efecto externo (`AGENTS.md#L67-L73`; ver 18 §5.3).
- **La capa de IA está apagada por omisión: fusionar no es encender.** Encender es un cambio de
  configuración del PO; un agente no lo da por hecho al leer el código (ver 20 §2).
- **Cuando dos mediciones del mismo hecho no coinciden, no se elige la que conviene**: se revisan las
  dos (`AGENTS.md#L75-L75`).

---

## Manifiesto de generación

- Generado por : `/IA/PROMPTs/IA.Prompts/Tool-Prompts/Indexado-Documentado/Iniciar-Indexado.md`,
  invocado desde `/PROG2/Geometria/Lab-Geometria.Documentacion/PROMPTs/Indexado/Crear-Indexado.md`
  («ultracode Leer y ejecutar `/PROG2/Geometria/Lab-Geometria.Documentacion/PROMPTs/Indexado/Crear-Indexado.md`»;
  el prompt dice: «Leer y ejecutar `Iniciar-Indexado.md` de `/PROG2/Geometria/Lab-Geometria` y deja la
  indexación en `/PROG2/Geometria/Lab-Geometria.Documentacion/ia-db`» y, desde el 2026-12-10 23:03, «Al
  finalizar actualizar, changelog, stage, commits y push siguiendo este conocimiento
  `/IA/IA.Knowledge.Base/Knowledges/Knowledge-Conformacion-Pull-Request-Automatico.md`»)
- Profile : `/IA/PROMPTs/IA.Prompts/PromptFramework/Profiles/Knowledge-Indexing.md` (etapas, modelo y
  esfuerzo; Rule-Agents «Modelo y esfuerzo por rol»)
- Modo : proyecto único, con destino explícito fuera del proyecto indexado (otro repositorio)
- Alcance : `PROG2/Geometria/Lab-Geometria`, rama `main`, revisión `9cc8e3a`
  (`9cc8e3a1aabe12794b986588ea1e4a582d70ccd6`, «Merge pull request #273», 2026-12-10 15:23:40 -0300)
- Fuentes : inventario por script (etapa 0) con `git ls-tree` de `9cc8e3a`: 2.269 archivos versionados;
  2.263 tras las exclusiones del Profile; 2.254 de texto; 421.497 líneas de texto. Commits alcanzables
  810 (292 fusiones); 10 etiquetas (`v0.1.0` … `v1.2.0`). Raíces: `.config/`, `.devcontainer/`,
  `.docs-guard/`, `.github/`, `SDD/` (1.429 archivos), `ai-layer/` (131), `deploy/`, `docker/`,
  `docs-as-code/` (55), `samples/` (238), `scripts/` (29), `src/` (228), `tests/` (92), `tools/` (13),
  `visor/` (15) y archivos de raíz (`README.md`, `AGENTS.md`, `changelog.md`, `GeometriaFactory.sln`,
  `Directory.Build.props`, `coverlet.runsettings`, `pruebas-e2e.runsettings`, `.editorconfig`,
  `.gitignore`, `.publish-web-offline.htm`). Mapa índice → globs: `mapa.json` de la etapa 0 (20
  dominios; no se versiona: la tabla de ruteo de abajo es su forma durable); nada de texto quedó sin dominio salvo el contenido de `_legacy/`
- Exclusiones : `.git`; `.vscode/` (2: `launch.json`, `tasks.json`, IDE por Profile);
  `docs-as-code/portal/vendor/redoc/` (4, carpeta `vendor`: tercero, se nombra en `21`); dependencias
  y artefactos de build (no versionados); binarios: 9 PNG de evidencia de los expedientes 0004 y 0005
  (sólo nombre); el **contenido** de las 680 entradas bajo `_legacy/` (se cuentan y ubican en `17`);
  lo ignorado por `.gitignore`; la propia ia-db (vive en otro repositorio)
- Generado : 2026-12-10 · Versión: **5.0**
- Procedencia : **regeneración completa** de la 4.0 (2026-11-01, sobre `5f07b12` =
  `5f07b129f55524a83d3eec605765d67178469599`, «Merge pull request #234», 2026-10-27). Entre ambas
  revisiones: 107 commits (38 fusiones), 430 archivos cambiados (`git diff --name-only 5f07b12 9cc8e3a`),
  concentrados en áreas nuevas: `ai-layer/` (131 archivos), `docs-as-code/` (55), `.docs-guard/` (7),
  `docker/docs` (4) y los expedientes `0002`–`0005`. El PO invocó `Crear-Indexado.md` (regenerar) y no
  `Actualizar-Indexado.md`. Además, la 4.0 no seguía la convención de citas `ruta#Lx-Ly` ni la sección
  «Fuentes» del verificador mecánico (cobertura medida de la 4.0: 0 %), así que una actualización
  parcial no la habría llevado a la forma vigente. Numeración: se conservan `00`–`19` con el mismo tema
  que en la 4.0 y se agregan `20` (capa de IA y ensayos) y `21` (docs-as-code, portal y guarda
  documental); `19` sigue siendo el de observaciones
- Ejecución : tier · esfuerzo por etapa; consumo en miles de tokens de salida deduplicada, medido con
  `medir-transcripto.py`
  - 0 Inventario: script (`inventario.py --mapa`), sin modelo.
  - 1 Escritura: 20 escritores Opus · medio — 990,0 (W1, `wf_4ed8312a-bce`).
  - 2a Verificación mecánica: script (`verificar_ia_db.py`) sobre los 20: 4.274 citas (4.273 completas,
    1 contextual), 0 rotas, 0 fuera de rango, 0 remisiones rotas, forma ok; cobertura de «Fuentes»
    100 % (0 archivos de texto sin cubrir).
  - 2b Verificación adversarial: 20 verificadores Opus · alto, en dos tandas — tanda 1: 420,0
    (`wf_ea03510d-a5c`); tanda 2: 388,9 (`wf_88daa8ae-dab`); total 808,9. 20 de 20 «aprobado con
    correcciones»; 1.126 afirmaciones contrastadas con su fuente; hallazgos: 7 altos, 84 medios y 129
    bajos, todos corregidos en el lugar. Verificación mecánica después de 2b: 4.586 citas (1 contextual),
    0 rotas, 0 fuera de rango, 0 remisiones rotas, forma ok, cobertura 100 %.
  - 3 Consolidación (`00` y `19`): Opus · alto. 4 Entrada (README): Opus · medio. 5 Crítica: script
    (`verificar_ia_db.py` sobre la base entera, 22 índices y este README: 4.884 citas, 1 contextual, 0 rotas,
    0 fuera de rango, 258 remisiones «ver NN §x» sin rotas, forma ok, 0 secretos, cobertura 100 %) + Opus ·
    máximo. 6 Corrección: Sonnet · bajo. Verificación mecánica después de 6, sobre la base entera: 4.883 citas
    (1 contextual), 0 rotas, 0 fuera de rango, 268 remisiones sin rotas, forma ok, 0 secretos, cobertura 100 %.
    Consumo de 3 a 6 (W3, `wf_c77f90e0-6b0`, con el revisor de la CI del repositorio): 393,3 (Opus 387,2 y
    Sonnet 6,2). Agente principal (inventario, mapa, integración y entrega): ~140. Total de la regeneración: ~2.330
- Regenerar : volver a ejecutar `Crear-Indexado.md` (→ `Iniciar-Indexado.md` + Profile) sobre la
  revisión de `main` que se quiera; reemplaza la base y sube la versión mayor
- Actualizar : `/IA/PROMPTs/IA.Prompts/Tool-Prompts/Indexado-Documentado/Actualizar-Indexado.md`,
  invocado desde `/PROG2/Geometria/Lab-Geometria.Documentacion/PROMPTs/Indexado/Actualizar-Indexado.md`,
  partiendo de `git -C Lab-Geometria diff --name-only 9cc8e3a..main` (y `git log 9cc8e3a..main`) y
  tocando sólo los índices cuya ruta cambió según la tabla de ruteo de abajo (derivada de `mapa.json`);
  al terminar, sumar 0.1 a la versión, fijar fecha y revisión nueva en este manifiesto y revisar `19`

| Ruta cambiada en `Lab-Geometria` | Índices a revisar |
| --- | --- |
| `SDD/README.md`, `SDD/Docs/README.md`, `SDD/Docs/Handoff-Checkout.md`, `SDD/Docs/Producto/Vista-Producto.md`, `SDD/Docs/Producto/Pipeline-Producto.md`, los README de categoría, alta o baja de una categoría | `01` |
| `SDD/Intake/*.md` | `02` (y `15` si toca apartamientos, `17` si es migración) |
| `SDD/Docs/01-Necesidades-Negocio/`, `SDD/Docs/00-Contexto/Vision-Producto.md`, `Alcance-Producto.md`, `Compatibilidad-Plataformas.md` | `02` |
| `SDD/Docs/00-Contexto/Roadmap-Producto.md`, `SDD/Docs/Producto/Plan-Etapa-A.md`, `changelog.md`, `README.md` | `03` |
| `SDD/Docs/Unidades-Entrega/*/06-Backlog-Tecnico/`, `07-Plan-Sprint/` | `03` |
| `SDD/Docs/Unidades-Entrega/*/05-Arquitectura-Tecnica/*.md`, `.../GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/` | `04` |
| `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/` | `10` |
| `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/` | `05` |
| `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/`, `SDD/Docs/Producto/Contratos-Inter-Unidad/` | `06` (y `01` para el README de contratos) |
| `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/`, `03-UX-UI-DX/`, `SDD/Maquetas/` | `09` |
| `SDD/Docs/Producto/Medicion-Puertas-Tecnicas-*.md`, `SDD/Docs/Unidades-Entrega/*/08-Calidad-Y-Pruebas/` | `11` |
| `SDD/Docs/Unidades-Entrega/*/09-Devops/` | `12` |
| `SDD/Docs/Unidades-Entrega/*/10-Examples/` | `13` |
| `SDD/Docs/Producto/Norma-De-Nomenclatura.md`, `SDD/Docs/**/Glosario-*.md` | `14` |
| `SDD/Docs/**/Adrs/`, `SDD/Docs/**/Decisiones-Arquitectura.md` | `15` y el índice del mecanismo |
| `SDD/Docs/Audit/` (mesas, auditorías, reanudaciones, informes de estado) | `16` |
| `SDD/Docs/Audit/Informe-Migracion-*`, `Plan-Migracion-*`, `Migracion-*` | `17` |
| `SDD/Expedientes/*/README.md`, alta de un expediente | `17` (catálogo) y el índice de su tema |
| `SDD/Expedientes/0001-*/`, `SDD/Expedientes/0005-*/` | `17` |
| `SDD/Expedientes/0002-*/`, `SDD/Expedientes/0004-*/` | `20` |
| `SDD/Expedientes/0003-*/` | `21` |
| `SDD/Docs/Producto/11-Documentacion/`, `SDD/Docs/Unidades-Entrega/*/11-Documentacion/`, `AGENTS.md`, `.editorconfig` | `18` (y `01` para el README de la categoría) |
| `src/*/*.csproj`, `src/*/Program.cs`, `src/*/appsettings*.json`, `GeometriaFactory.sln`, `Api/Composition/CompositionRoot.cs`, `Api/Composition/TwoPhaseStartup.cs`, `Infrastructure/Time/` | `04` |
| `src/GeometriaFactory.Domain/`, `Application/Works/`, `Application/Ports/`, `Application/ApplicationResult.cs`, `Infrastructure/Figures/` | `05` |
| `src/GeometriaFactory.Api/Endpoints/`, `src/GeometriaFactory.Contracts/`, `Api/Composition/ApiDocumentation.cs`, `ContractErrorHandler.cs`, `ContractRateLimiting.cs` | `06` |
| `src/GeometriaFactory.Infrastructure/Persistence/`, `scripts/migrate.sh`, `reset-db.sh`, `respaldo-almacen.sh`, `restaurar-almacen.sh`, `store-path.sh` | `07` |
| `Infrastructure/Security/`, `Application/Accounts/`, `Api/Composition/CredentialAttemptThrottle.cs`, `SecurityHeaders.cs`, `Web/Services/Session*`, `PanelSessionGateMiddleware.cs`, `PendingCredentialChangeStore.cs`, `UnrestorableSessionMiddleware.cs`, `DataProtectionState.cs`, `Web/Services/Provisioning*`, `Web/Integration/BrowserOriginForwardingHandler.cs`, `Web/Integration/SecurityHeaders.cs` | `08` (y `09` para los de `Web/`) |
| `src/GeometriaFactory.Web/` | `09` |
| `visor/` | `10` |
| `tests/`, `tools/`, `*.runsettings`, `scripts/verify-*`, `test.sh`, `coverage.sh`, `pruebas-e2e.sh`, `lib-puerta.sh`, `assert-build-fresh.sh` | `11` |
| `Directory.Build.props`, `deploy/`, `.github/`, `.devcontainer/`, `.config/`, `.gitignore`, `.publish-web-offline.htm`, `scripts/build.sh`, `build-visor.sh`, `run-api.sh`, `run-web.sh` | `12` |
| `deploy/manifiesto-claves-ia.json` | `12` y `20` |
| `samples/` | `13` |
| `ai-layer/`, `Infrastructure/AI/`, `Infrastructure/Concepts/`, `Application/Concepts/`, `Api/Composition/ModelWarmupHostedService.cs`, `OllamaRequestDefaults.cs` | `20` |
| `docs-as-code/`, `.docs-guard/`, `docker/`, `scripts/docs-*.sh` | `21` |
| `docs-as-code/api/` | `21` y `06` |
| `.github/workflows/docs*.yml` | `21` y `12` |
| Cualquier recuento que cambie | `00`, `19` y este README |
