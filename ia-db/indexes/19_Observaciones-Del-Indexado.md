# 19 · Observaciones del indexado — qué se verificó y qué no cuadró

> **Propósito.** Vista transversal de lo que el indexado 5.0 recontó sobre el instrumento y de lo que no
> cuadró entre corpus, `changelog.md`, historial git y código: estado en 9cc8e3a de las observaciones que
> dejó la 4.0, observaciones nuevas **deduplicadas entre índices** y agrupadas por tema, y el recuento por
> índice. **Ninguna se resuelve acá**: se registran con sus fuentes y quedan para quien corresponda.
> **Fuente primaria.** Historial git de Lab-Geometria (`git ls-tree`, `git rev-list`, `git diff`), las
> secciones «Divergencias y no verificable» de los índices 01–18, 20 y 21 de esta base, y el código y los
> documentos citados en cada fila, releídos en 9cc8e3a para todo lo que sube a §2 y a los grupos de §3.
> **Revisión indexada.** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0 · 2026-12-10.
> La 4.0 se verificó sobre `5f07b12` (PR #234, 2026-10-27): entre ambas hay 107 commits (38 fusiones) y
> 430 archivos cambiados.
> **No cubre.** El detalle de cada observación de un solo índice (va a la sección de divergencias de ese
> índice, ver §3.9), el contenido de dominio (→ 01 a → 18, → 20, → 21) ni la corrección de nada: la base
> registra, no corrige (§6).

---

## §1 Magnitudes recontadas, con su instrumento

Todo lo que sigue se recontó por script sobre 9cc8e3a para este índice, salvo las dos filas marcadas «manifiesto», que vienen del inventario de la etapa 0
(`inventario.py`) y se usan tal cual.

| Magnitud | Valor en 9cc8e3a | En 4.0 (`5f07b12`) | Instrumento |
| --- | --- | --- | --- |
| Archivos versionados | 2.269 | 1.889 | `git ls-tree -r --name-only 9cc8e3a \| wc -l` |
| … tras las exclusiones del Profile · de texto · líneas | 2.263 · 2.254 · 421.497 | — | manifiesto (etapa 0) |
| … bajo `_legacy/` (contados, no indexados por contenido) | 680 | 679 | ídem `\| grep -c _legacy/` |
| `SDD/Docs/` vivos / bajo `_legacy` | 587 / 626 | 578 / 626 | `git ls-tree` de `SDD/Docs` con y sin `_legacy` |
| Archivos vivos bajo alguna `Audit/` | 120 | 120 | ídem, `grep -v _legacy \| grep -c Audit/` |
| Commits alcanzables · fusiones | 810 · 292 | — | `git rev-list --count` y `--merges` |
| Etiquetas alcanzables | 10, la última `v1.2.0` (commit del 2026-09-15) | 10 | `git tag --merged 9cc8e3a` |
| Raíces nuevas desde la 4.0 | `ai-layer/` 131 · `docs-as-code/` 59 (55 sin `portal/vendor/redoc/`) · `.docs-guard/` 7 · `docker/` 4 | — | `git ls-tree` por raíz |
| ADR vivas | **69** = Producto 22 · Api 31 · Web 16 | 60 = 13 · 31 · 16 | archivos `ADR-[0-9]*` por unidad, excluido `_legacy/` |
| Casos de uso (archivos `CU-*` vivos) | 48 = Api 23 (9 funcionales + 13 operaciones internas + 1 de 10-Examples) · Web 17 (10 + 7 del contrato del visor) · Producto 8 | 48 | `git ls-tree` de `SDD/Docs`, agrupado por carpeta |
| Puntos de acceso HTTP | **19** llamadas `Map{Get,Post,Delete}` | 17 | `git grep` sobre `src/GeometriaFactory.Api/` |
| Constantes de `ErrorCode` / de `ConditionCode` | 16 / 37 | 16 / 37 | `public const string` en cada archivo |
| Puertos en `CompositionRoot.DeclaredPorts` | **8** | — | lectura de `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L45-L57` |
| Puntos con `AllowAnonymous` | 6 | — | `git grep AllowAnonymous` sobre `src/GeometriaFactory.Api/Endpoints/` |
| Métodos de prueba | Domain 68 · Application 89 · Integration 353 · E2E 29 = **539** | 390 atributos | atributos de prueba por proyecto; E2E tiene 30 atributos sobre 29 métodos (uno con `TestCaseSource`), criterio de → 11 |
| Proyectos en la solución | 31 entradas `.csproj` | 31 | `grep -c .csproj GeometriaFactory.sln` |
| Samples | 20 carpetas; 17 con código | 20; 17 | `git ls-tree` de `samples/*/*` con archivos de código |
| Workflows / archivos de `deploy/` | 5 / 5 | 3 / 4 | `git ls-tree .github/workflows deploy` |
| `.vscode/` | 2 archivos, excluidos por Profile | 2 | `git ls-tree .vscode` |
| Fusiones de primer padre desde `v1.2.0` · las que cambian `src/` o `visor/` | 39 · 12 (72 archivos de `src/**` y `visor/**`) | — | `git rev-list --first-parent` y `git diff --name-only` por fusión |
| Documentos SDD vivos cuya fecha de cabecera no es la de su versión vigente | **147 de 442** | — | script ad hoc: cabecera `Versión`/`Fecha` en las 20 primeras líneas contra la fila de esa versión en el control de cambios; excluidos `Audit/`, `Expedientes/` y `_legacy/`; muestra de 7 releída a mano |
| `versiones-fijas` (control de docs-as-code, corrido en lectura) | 16 hallazgos en 4 de los 8 archivos que revisa | — | `python3 -I docs-as-code/controles/versiones_fijas.py --raiz <repo>` |
| Observaciones depuradas por los 20 verificadores | 330 | — | `observaciones.json` de la etapa 2b (tabla de §3.9) |

**Lo no verificado, y se declara.** No se corrió ninguna batería, puerta `verify-*`, sample, banco del visor, construcción de imagen ni build del portal. Las cifras de
resultado que el corpus declara (pruebas que pasan, corridas CONFORME, tiempos del modelo) **se citan, no se remidieron**. El recuento de métodos **no es comparable** con
casos ejecutados: un `[Theory]` o un `TestCaseSource` produce varios. Quedan fuera del árbol, y por eso sin comprobar: `Container.Lab-Geometria` (despliegue real y su
`.env`), el repositorio privado donde se mudó el trabajo de extremo a extremo contra el laboratorio desplegado, el estado de producción (flags de la capa de IA, dominios
admitidos del autorregistro) y el framework IA.SDD.

## §2 Estado en 9cc8e3a de las observaciones de la 4.0

La 4.0 dejaba vigentes O-1, O-2, O-7 y O-9 (de la 3.0, con O-3 reconvertida en N-2) y doce nuevas (N-1..N-12). Cada una se releyó en su fuente en 9cc8e3a. Las resueltas
en la 4.0 (O-4, O-5, O-6, O-8) se comprobaron también y **siguen resueltas** (§4).

### §2.1 Resumen

| Id | Observación de la 4.0 | Estado en 9cc8e3a | Evidencia |
| --- | --- | --- | --- |
| O-1 | `Vista-Producto` declara 15 puntos de acceso | **Vigente y agravada**: el código tiene 19 | `SDD/Docs/Producto/Vista-Producto.md#L71-L71` |
| O-2 | `Vista-Producto` declara 50 ADR | **Vigente y agravada**: hay 69 (22/31/16) | `SDD/Docs/Producto/Vista-Producto.md#L69-L69` |
| O-3 → N-2 | Recuento de códigos y dos códigos del desenlace | **Vigente sin cambios** en código y contrato; se suma una omisión en `Contratos-REST` | §2.2 |
| N-3 | `Vista-Producto` §1.1 «contada sobre el instrumento» con filas que no cuadran | **Vigente**: las mismas tres filas, más desviadas | `SDD/Docs/Producto/Vista-Producto.md#L60-L72` |
| N-1 | `changelog.md` no registra lo fusionado el 2026-10-27 | **Vigente y extendida**: tampoco registra nada desde el 2026-11-11 | §2.2 y O5-1 |
| N-4 / O-9 | `deploy/compose.yaml` es de verificación y tres documentos lo llaman despliegue | **Vigente**; se suman la guía de entornos y el comentario de topología | `deploy/compose.yaml#L27-L31` |
| N-5 | `evidencia/` retirada; documentos que la citaban sin barrer | **Cambió**: barrido hecho en la 5.0; quedan dos referencias activas | §2.2 |
| O-7 | READMEs de `samples/` enlazan a `SDD/Docs/Proyectos/` | **Vigente** (9 enlaces en 6 README) y **ampliada**: 11 pantallas `.razor` citan esa ruta | §2.2 |
| N-6 | `R-3` nombra dos cosas en la norma | **Vigente** | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2387-L2390` |
| N-7 | §6.10: `Infrastructure.Validation` contra `Infrastructure.Figures` | **Vigente** | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L734-L734` |
| N-8 | Clase 6: 101 contra 102 | **Vigente** | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L356-L356` |
| N-9 | Cabecera de la norma sin versión | **Vigente**, y el control de cambios ya va por la 1.36 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1-L8` |
| N-10 | §6.4 `Box`/`UnfoldedRectangle` contra §6.21.2 | **Vigente** | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L437-L441` |
| N-11 | Rango del glosario de §6.1 | **Vigente y ampliada**: ahora faltan §6.21 a §6.28 | `SDD/Docs/Producto/Norma-De-Nomenclatura.md#L330-L332` |
| N-12 | Literales `CONTRATO_*` en comentarios; glosarios de unidad en Propuesto | **Vigente**: 4 archivos de código; los 4 glosarios sin cambios desde la 4.0 | §2.2 |

### §2.2 Detalle de lo que cambió o se agravó

**O-1, O-2 y N-3 · La tabla de magnitudes de `Vista-Producto` (1.11, 2026-09-13).** Se declara «contada sobre el instrumento»
(`SDD/Docs/Producto/Vista-Producto.md#L60-L60`) y no se tocó desde la 4.0. Puntos de acceso: 15 (`SDD/Docs/Producto/Vista-Producto.md#L71-L71`) contra 19 `Map*` en el
código. ADR: 50 (`SDD/Docs/Producto/Vista-Producto.md#L69-L69`) contra 69; el mismo documento dice además «No hay `Producto/Adrs/`» y «45 ADR»
(`SDD/Docs/Producto/Vista-Producto.md#L198-L198`), cuando esa carpeta tiene 22 vivas. Códigos: «17 vivos sobre 20 emitidos»
(`SDD/Docs/Producto/Vista-Producto.md#L72-L72`). La fila de casos de uso **sí cuadra** (ver §4). Detalle: ver 01 §12.

**N-2 (antes O-3) · Códigos vivos y desenlace.** Sin cambios en las tres puntas. El comentario de `ErrorCode` sigue diciendo «quince… de los diecisiete vivos» y, más
abajo, «Son dieciocho vivos», y atribuye los dos del desenlace a una etapa `h` futura (`src/GeometriaFactory.Contracts/Errors/ErrorCode.cs#L16-L26`); el archivo tiene 16
constantes. `Contratos-Abstractions` 1.4 titula §5.1 «Los dieciocho códigos vivos» y lista `STATE_FORBIDS_OUTCOME` y `OUTCOME_ADMIN_ONLY`
(`SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L103-L121`), mientras su índice, su tabla de capacidades y §5.2 siguen en diecisiete
(`SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L23-L23`, `SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L83-L83`,
`SDD/Docs/Producto/Contratos-Inter-Unidad/Contratos-Abstractions.md#L143-L143`). La Api sigue respondiendo el desenlace con `OperationAdminOnly` y `StateForbidsUpdate`
(`src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L154-L155`, `src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L246-L250`). **Nuevo en la 5.0:**
`EMAIL_DOMAIN_NOT_ADMITTED` se traduce a 400 en el código, pero `Contratos-REST` 1.13 sigue con «diecisiete filas para diecisiete códigos»
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L206-L234`). Detalle: ver 06 §14.

**N-1 · El registro de avance.** Las dos fusiones del 2026-10-27 siguen sin entrada propia: `ADR-10010` aparece una sola vez en `changelog.md`, citado dentro de la
entrada del asistente de conceptos (`changelog.md#L2165-L2167`), no como registro del PR #234; la delegación del merge (PR #235) tampoco tiene entrada. Desde entonces el
hueco creció: ver O5-1.

**N-4 y O-9 · `deploy/compose.yaml`.** El archivo sigue declarándose «composición de verificación» y remitiendo el despliegue a `Container.Lab-Geometria`
(`deploy/compose.yaml#L1-L9`), y sigue avisando que el intake §16, `Pipeline-Producto.md` §4 y `Entornos-Deploy.md` §3 lo describen como despliegue, con la corrección
«elevada al Product Owner» (`deploy/compose.yaml#L27-L31`). Las tres fuentes siguen igual (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L662-L662`,
`SDD/Docs/Producto/Pipeline-Producto.md#L104-L104`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L92-L92`). Se suman: la sección de la
capa de IA de esa guía ubica las variables `AI__*` «en `deploy/compose.yaml` del entorno»
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L551-L551`), que no tiene ninguna; y el propio comentario del archivo atribuye a la
composición real una red macvlan con dirección en la LAN, cuando la guía de publicación, verificada contra el servidor el 2026-09-14, pone los dos servicios en la red de
un túnel sin puertos publicados (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L104-L105`). Cuál vía manda: ver 12 §14.

**N-5 · `evidencia/`.** La 5.0 hizo el barrido que la 4.0 dejó pendiente. Las citas de documentos vivos ya apuntan al historial (`git show 3662bf9^:evidencia/…`):
`samples/README.md#L30-L38` y
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10008-El-Bundle-Del-Visor-Lo-Genera-El-Proyecto-Del-Front.md#L38-L38`. **Quedan dos
referencias activas** que siguen mandando a guardar la evidencia elegida de E2E en `evidencia/<fecha>/`, carpeta que no existe en la raíz: `.gitignore#L476-L481` y
`pruebas-e2e.runsettings#L46-L52`. Las demás menciones están en registros fechados (mesas, `changelog.md`, expediente 0001), que no se reescriben. Detalle: ver 12 §14.

**O-7 · `SDD/Docs/Proyectos/`.** Siguen los mismos 9 enlaces colgados en 6 README: `samples/api/01-basico/README.md#L9-L9` (y sus pares de `api/02` y `api/03`) y
`samples/contracts/01-basico/README.md#L7-L9` (y sus pares de `contracts/02` y `contracts/03`). La 5.0 encontró la misma ruta vieja **en el código**: las cabeceras de 11
pantallas del front citan wireframes en `SDD/Docs/Proyectos/GeometriaFactory-Web/…`, por ejemplo
`src/GeometriaFactory.Web/Components/Pages/AccountRegistration.razor#L7-L7` y `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L13-L13`. Detalle: ver 13 §9 y ver
09 §13.

**N-6 a N-11 · Norma de nomenclatura.** Ninguna se corrigió entre la 1.31 y la 1.36: el recuadro de la reactivación sigue llamando `R-3` a los códigos de condición
(`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2387-L2390`) mientras §8.1 da `R-3` a la fachada y `R-5` a la clase 6
(`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L2474-L2476`); §6.10 conserva `Infrastructure.Validation` y el código usa `Infrastructure.Figures`
(`src/GeometriaFactory.Infrastructure/Figures/LocalFigureValidator.cs#L6-L6`); la clase 6 sigue en 101 (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L536-L536`) con 22
`CONTRATO_*` en §6.8.6 (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L657-L657`); §6.4 conserva `Box` y `UnfoldedRectangle`
(`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L437-L441`) frente a `Orthohedron` y `DevelopedRectangle` de §6.21.2 y del código
(`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L1907-L1911`, `src/GeometriaFactory.Domain/Values/FigureType.cs#L31-L46`). La regla de §6.1 enumera hasta §6.20 y «diecisiete
tablas» (`SDD/Docs/Producto/Norma-De-Nomenclatura.md#L330-L332`): hoy existen §6.21 a §6.28. Detalle: ver 14 §18.

**N-12.** Los literales `CONTRATO_*` siguen en comentarios de cuatro archivos (`ContractTranslation.cs`, `ApplicationResult.cs`, `ReviewCommissionWorksUseCase.cs` y
`ErrorCode.cs`), compatibles con §4.1 de la norma y no revisados caso por caso. Los cuatro `Glosario-*.md` de unidad siguen «Propuesto» con fecha 2026-08-16 y **ningún
commit los tocó** entre `5f07b12` y 9cc8e3a; el de Api sigue hablando de «diecisiete» códigos del contrato
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Glosario-Funcional.md#L68-L68`).

## §3 Observaciones nuevas de la 5.0

Las 330 observaciones depuradas por los verificadores se cruzaron entre índices: la misma cuestión vista desde dos índices cuenta **una** vez y lleva un solo
identificador `O5-n`. Abajo van las que afectan a más de un índice o tienen consecuencia práctica, **cada una releída en su fuente en 9cc8e3a**; el resto queda en la
tabla de §3.9 con la remisión a su sección. Tipos: divergencia (dos fuentes dicen cosas distintas), contradicción (una fuente se contradice), obsoleto (texto que el árbol
superó), hueco (falta algo que una regla pide), otro. «Plausible» marca una inferencia leída en el código y no ejercida.

### §3.1 Registro de avance y changelog

**O5-1 · hueco · `changelog.md` no registra nada desde el 2026-11-11.** El último commit que lo toca es `740ca70` (EXP-0004, act. 002). Después entraron siete fusiones de
primer padre (#267, #268, #269, #270,
#272, #274 y #273); cuatro cambian `src/` (#267, #268, #270 y #274). El expediente 0005 (diálogo de
destinos con acción, #268) no tiene entrada. La cabecera exige escribirlo en la rama y declara que, si difieren, «gana el historial» (`changelog.md#L1-L10`); las dos
últimas entradas, además, no llevan fecha en el título (`changelog.md#L2142-L2158`). Continúa N-1. Detalle: ver 03 §9; → 17, → 20.

**O5-2 · divergencia · Fusiones con código de producción sin etiqueta.** `Estrategia-Versionado.md` §3.c manda etiquetar toda fusión a `main` que cambie código de
producción, con `src/**` y `visor/**` como mínimo (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L205-L215`). La última etiqueta es
`v1.2.0` (2026-09-15); de las 39 fusiones de primer padre posteriores, 12 cambian `src/` o `visor/` (72 archivos). Es medición git, sin archivo que citar. Detalle: ver 12
§14 (ver §3.10).

**O5-3 · obsoleto · Plan de sprint y backlog congelados en agosto.** Los README de `07-Plan-Sprint` de Api y de Web siguen con «Etapas cerradas: 0»
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/README.md#L39-L51`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/README.md#L38-L49`);
las métricas de los Product-Backlog siguen en 0 historias y 0 tareas cerradas
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L429-L438`), y en los Mini-Plan todos los ítems de etapas cerradas siguen
«Pendiente» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L198-L448`). Quien lea el backlog para saber qué falta no lo obtiene de ahí: el
avance real está en `changelog.md` y el historial. Detalle: ver 03 §9.

**O5-4 · obsoleto · Carátulas de expedientes atrasadas respecto de su propio índice.** EXP-0002 dice «en trámite (actuación 010)» y su índice llega a la 013
(`SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L7-L7`); EXP-0004 declara «actuaciones 001 a 004» y tiene hasta la 006
(`SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L7-L7`); EXP-0005 sigue «construido en `feat/0005-dialogo-destinos-con-accion`» aunque se fusionó con el PR #268
(`SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/README.md#L7-L9`). Detalle: ver 17 §9 y ver 20 §11.

### §3.2 Documentos con cabecera o métricas desactualizadas

**O5-5 · obsoleto · La fecha de cabecera no acompaña a la versión.** Es un patrón, no un caso: en 147 de los 442 documentos vivos de `SDD/` con cabecera de versión y fila
de esa versión en su control de cambios, la fecha de cabecera no es la de esa fila (§1). Ejemplos releídos: `Backlog-Tecnico` Api 3.3 con cabecera 2026-09-12 y fila del
2026-11-02 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L8-L8`,
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L603-L603`); `Arquitectura-Unidad-Entrega` Web 3.10, cabecera 2026-09-13, fila
2026-11-02 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L646-L646`); la matriz de cobertura Api 2.4, cabecera
2026-08-16, fila 2026-11-02 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L696-L696`). El contrato del visor fijó en
AB2-10 que la fecha de cabecera es la del último cambio (→ 10). La norma de nomenclatura ni siquiera tiene campo de versión (N-9). Índices: 03, 04, 06, 09, 10, 11, 14 y
18.

**O5-6 · contradicción · Estado en registros y catálogos contra estado en la ficha.** Los dos `Decisiones-Arquitectura.md` dan 39 ADR como «Propuesto» (26 Api, 13 Web)
cuyas cabeceras dicen «Aprobado» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L39-L45`); el catálogo de necesidades
marca «Propuesto» a las nueve NB, que se declaran «Aprobado» (`SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L49-L57`); el catálogo de la especificación
funcional Web da los diez CU como «Propuesto» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L54-L63`); el
README de 00-Contexto lista sus cuatro documentos como «Propuesto» en versiones viejas (`SDD/Docs/00-Contexto/README.md#L31-L35`). Al revés, el índice del corpus declara
«Aprobado» las categorías 06 y 07, y cada backlog y mini-plan dice «Propuesto» (`SDD/Docs/README.md#L168-L169`). Rige la cabecera de cada archivo. Índices: 01, 02, 03, 09
y 15.

**O5-7 · divergencia · Cuántos puertos tiene la aplicación: 8, 5 o 4.** El código declara y conecta ocho
(`src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L45-L57`). La arquitectura de la Api dice que la composición conecta «los cuatro puertos»
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L67-L67`); `QG-10`, bloqueante, sigue en «4 de 4» en la
canalización y en la estrategia (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L58-L58`,
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L151-L151`); `ADR-14006` y la matriz 2.4 dicen cinco
(`SDD/Docs/Producto/Adrs/ADR-14006-La-Llamada-Al-Modelo-Vive-Detras-De-Un-Puerto-Propio.md#L33-L33`,
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L690-L690`), y los comentarios de la propia composición conviven con la
lista de ocho hablando de «4 de 4», «3 de 4» y «los cuatro» (`src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L22-L42`). Detalle: ver 04 §15, ver 11 §11 y ver 15
§9.

**O5-8 · divergencia · Cuántos puntos de acceso tiene la superficie: 19, 18, 17 o 15.** El código mapea 19 operaciones (18 bajo `/v1/` y `/salud`). `Contratos-REST` 1.13
los agregó en su control de cambios, pero sus títulos siguen en «los diecisiete puntos» y «dieciséis bajo `/v1/` y una exenta»
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L75-L75`,
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L109-L109`); la arquitectura de la Api y `QG-05` cuentan quince
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L275-L275`,
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L60-L60`); la matriz da de alta «dieciocho puntos». El control `recuento-cifra` de
docs-as-code lo detecta y lo tiene **elevado y exceptuado hasta el 2027-02-03** (`docs-as-code/controles/recuento-elevados.txt#L11-L11`). Incluye O-1. Detalle: ver 06
§14, ver 04 §15, ver 11 §11 y ver 21 §7.

**O5-9 · divergencia · Cuántos puntos no exigen acceso firmado: 6, 5 o 4.** El código marca `AllowAnonymous` en seis: canje, registro, administrador, salud, consulta de
aprovisionamiento (A-17) y la forma sin sesión del cambio de contraseña propia (A-05) (`src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L203-L218`,
`src/GeometriaFactory.Api/Endpoints/AccountEndpoints.cs#L357-L360`). `ADR-00003` dice «son exactamente cuatro… Ni uno más»
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00003-Credencial-Firmada-Papel-Por-Punto-Y-Guardia-Transversal.md#L28-L28`), igual que
la arquitectura y el comentario de la guardia (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L253-L253`,
`src/GeometriaFactory.Api/Endpoints/PendingPasswordChangeGuard.cs#L59-L61`); `Contratos-REST` dice cinco en §3 y «cuatro puntos anónimos» más A-05 en §4.1
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L101-L101`,
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L186-L186`). **Consecuencia:** `QG-05` exige «exactamente 4 puntos fuera de la
guardia… ni uno más», bloqueante; quien audite la superficie anónima por el documento no ve A-05 ni A-17. Detalle: ver 08 §14 y ver 06 §14.

### §3.3 Documento contra código

**O5-10 · divergencia (plausible) · El desenlace comprueba el estado antes que el papel.** La especificación funcional pide cortar la falta de facultad con
`ADMINISTRATOR_ROLE_REQUIRED` antes del dominio (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/Especificacion-Funcional.md#L979-L979`).
`ResolveWorkUseCase` busca el trabajo por id sin mirar el dueño y delega en `Work.ApplyOutcome` (`src/GeometriaFactory.Application/Works/ResolveWorkUseCase.cs#L54-L73`),
que evalúa terminal y `Pendiente` **antes** que el papel (`src/GeometriaFactory.Domain/Entities/Work.cs#L414-L433`); el punto sólo lleva `RequireAuthorization()`
(`src/GeometriaFactory.Api/Endpoints/WorkEndpoints.cs#L367-L415`). Inferencia del código, sin prueba que la ejerza: un alumno que pida el desenlace de un trabajo ajeno en
Borrador o terminal recibiría 409 con el estado en el mensaje (`src/GeometriaFactory.Api/Endpoints/ContractTranslation.cs#L246-L250`), y 403 sólo si está Pendiente. El
comentario del caso de uso afirma lo contrario («cae… en la guarda de papel del dominio», `src/GeometriaFactory.Application/Works/ResolveWorkUseCase.cs#L19-L22`).
Detalle: ver 05 §15.

**O5-11 · obsoleto · La credencial de sesión ya no vive «en el estado del circuito».** Lo siguen diciendo el título de `ADR-10003`, la arquitectura Web y la regla RT-02
de la especificación funcional Web
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10003-Credencial-De-Sesion-En-El-Estado-Del-Circuito.md#L1-L1`,
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L50-L50`,
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L216-L216`). El código la guarda en un almacén con alcance de
aplicación (`src/GeometriaFactory.Web/Program.cs#L147-L151`), y la propia ADR lo reconoce sólo en su §7
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10003-Credencial-De-Sesion-En-El-Estado-Del-Circuito.md#L85-L89`). Ninguno de los dos
almacenes vence sus entradas (→ 08). Detalle: ver 08 §14, ver 04 §15 y ver 09 §13.

**O5-12 · obsoleto · El canal de publicación vigente es el túnel; varios documentos siguen en el hosting y el FTP.** El flujo `deploy-front-ftp.yml` se declara «canal
alternativo, no productivo, desde el 2026-09-06» y sólo se dispara a mano (`.github/workflows/deploy-front-ftp.yml#L26-L39`). Siguen describiendo el hosting público como
ambiente productivo, o la publicación automática al fusionar, las guías Web de entornos y de documentación
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Entornos-Deploy.md#L33-L33`,
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L96-L96`), el intake y el alcance (→ 02); `Supply-Chain-Seguridad` exige un puerto publicado
hacia el enrutador (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L272-L272`) cuando el despliegue real no publica ninguno; y
`ADR-14003` mantiene «vigente» la dirección dinámica cargada a mano (`SDD/Docs/Producto/Adrs/ADR-14003-Direccion-Del-Backend-Por-IP-Dinamica.md#L101-L103`). Detalle: ver
02 §16, ver 12 §14, ver 15 §9 y ver 18 §9.

**O5-13 · hueco · La canalización no construye las imágenes que declara construir.** La canalización de la Api declara un stage `imagen` (construir `deploy/Dockerfile`,
arrancarlo, `QG-00013` y `PT-04`) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L69-L70`), y la cadena de suministro emite ahí el
inventario de componentes (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L103-L103`). Ningún flujo de `.github/workflows/` construye
`deploy/Dockerfile` ni `deploy/Dockerfile.web`; el único paso con docker es la imagen del portal (`.github/workflows/docs.yml#L78-L94`). Detalle: ver 12 §14.

**O5-14 · obsoleto · El flujo de extremo a extremo cambió de lugar y de runner.** `e2e.yml` corre en `ubuntu-latest` y el recorrido contra el laboratorio desplegado se
mudó el 2026-12-10 a un repositorio privado (`.github/workflows/e2e.yml#L4-L8`, `.github/workflows/e2e.yml#L38-L46`). La documentación sigue en «runner propio» y dos
trabajos (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Pruebas-Extremo-A-Extremo.md#L116-L117`,
`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Pipeline-CI-CD.md#L203-L203`); la canalización Web agregó el aviso de la mudanza
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Pipeline-CI-CD.md#L211-L211`) sin subir su versión 3.9. Si el trabajo privado corre, y con qué resultado, no es
verificable desde acá. Detalle: ver 11 §11 y ver 12 §14.

**O5-15 · divergencia · El tope de la IA es 8 s y dos textos siguen razonando con 20 s.** El valor vigente es 8 s
(`src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L35-L37`, `deploy/manifiesto-claves-ia.json#L8-L8`). El comentario de la precarga dice que el frío de 13,3 s «entra
en el tope de 20 s» (`src/GeometriaFactory.Infrastructure/AI/ModelWarmup.cs#L29-L31`) y la guía de entornos sostiene que 20 s «es el valor por omisión del código»
(`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L530-L534`). `ADR-14012` ya registra la consecuencia: con p95 de 12,6 s la pista sale casi
siempre de plantilla y la precarga «pasa a ser necesaria»
(`SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L60-L66`). Detalle: ver 20 §11 y ver 12 §14.

### §3.4 Capa de IA

**O5-16 · divergencia · Los flags del producto no conocen la capa de IA ni la ley de datos.** El manifiesto 7.1 deriva de la versión 5.0 del intake
(`SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L18-L18`), mientras la vigente es la 5.2 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L17-L17`). Mantiene
`usa_llm` en false y omite la categoría 04 por gating (`SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L282-L282`, `SDD/Docs/README.md#L166-L166`), pero la 5.2
incorpora F-27, cuyas pistas redacta un modelo de lenguaje (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183`). Mantiene `requiere_compliance` en false porque
«Intake §10 declara que no aplica ninguna normativa» (`SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L266-L266`), y desde la 5.1 ese §10 dice que aplica la Ley
25.326 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L339-L339`). El manifiesto declara los flags inmutables: cambiarlos obliga a retroceder de fase, y esa decisión
no es de la base. Detalle: ver 01 §12, ver 02 §16 y ver 03 §9.

**O5-17 · hueco · La capa de IA no llegó al corpus de las unidades.** Está en `ai-layer/`, en los expedientes 0002, 0004 y 0005, en la norma (§6.27 y §6.28), en
`Contratos-REST` 1.12–1.13 y en el código, pero no en: la arquitectura de la Api 3.16, que no nombra ninguno de los cuatro puertos nuevos; la especificación funcional de
la Api (sin `ExplainObservationsUseCase`); `Definicion-Superficie-HTTP.md` ni los contratos inter-unidad (sin IA-V1 ni IA-V3); las matrices de cobertura (el asistente,
con sus métodos de prueba, no tiene fila); los registros `Decisiones-Arquitectura.md`, que no listan ninguna de `ADR-14006` a `ADR-14015`; y la guía de entornos, que no
menciona `AI__ConceptsEnabled` ni `AI__ConceptsModelWriter`, ambos en el manifiesto de claves (`deploy/manifiesto-claves-ia.json#L12-L17`). Detalle: ver 04 §15, ver 05
§15, ver 06 §14, ver 11 §11, ver 12 §14 y ver 15 §9.

**O5-18 · otro · Capacidad construida sobre decisiones sin firma y sin lectura docente.** `ADR-14013` a `ADR-14015` siguen «Propuesta, pendiente de firma del Product
Owner» (`SDD/Docs/Producto/Adrs/ADR-14015-El-Motivo-De-Habilitacion-De-La-IA-Se-Ve-En-Estado.md#L6-L6`) y su código está en `main`, apagado por omisión
(`deploy/manifiesto-claves-ia.json#L12-L12`). Las nueve fichas de concepto están en `borrador` (`docs-as-code/ayuda/conceptos/arista.md#L1-L8` y las otras ocho), y no hay
ninguna lectura docente: de eso depende todo encendido. No es contradicción —las ADR declaran que fusionar no enciende—, pero es la única capacidad del producto en esa
situación. Detalle: ver 15 §9, ver 20 §11 y ver 21 §7.

**O5-19 · contradicción · Los identificadores de requisito del asistente pisan los de V1 y V2.** La especificación del asistente pide prefijar `CON-` fuera de su
documento porque sus números colisionan (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L3-L9`); el código cita `REQ-IA-13/22/27`, `15` y `21` con el significado
de 06 (`src/GeometriaFactory.Infrastructure/AI/ConceptAnswerFilter.cs#L5-L7`). Detalle: ver 20 §11.

### §3.5 Docs-as-code

**O5-20 · obsoleto · Dos documentos dicen que no hay descripción formal de la superficie.** `Contratos-REST` §2.1 sostiene que emitirla «crearía una segunda fuente de
verdad» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L46-L54`) y la regla de entrega, que la instantánea «hoy no existe en
el repositorio» (`docs-as-code/regla-de-entrega.md#L53-L54`). El OpenAPI se genera desde la etapa `g` (`src/GeometriaFactory.Api/Composition/ApiDocumentation.cs#L10-L16`)
y la instantánea `docs-as-code/api/openapi-v1.json` está versionada y la regenera un job. Detalle: ver 06 §14 y ver 21 §7.

**O5-21 · divergencia · `versiones-fijas` mide 16 hallazgos y sigue en avisa.** Corrido en lectura sobre 9cc8e3a: `ci.yml` 5, `e2e.yml` 6, `deploy/Dockerfile` 2 y
`deploy/Dockerfile.web` 3 (acciones `@vN`, versiones `10.0.x` y `22`, bases sin `@sha256`), en 4 de 8 archivos; su búsqueda no recorre subcarpetas de `deploy/`, así que
`deploy/e2e/Dockerfile` no se mide (`docs-as-code/controles/versiones_fijas.py#L1-L15`). La misma medición estaba en dos índices y se cuenta una vez. Detalle: ver 12 §14
y ver 21 §7.

**O5-22 · divergencia · Modos de los controles y copia de docs-guard.** El README de controles, la cabecera de `docs.yml` y la guía de intervención dicen que todo arranca
en avisa y sólo `docs-as-code/**` bloquea, cuando hoy bloquean varios controles y `docs-as-code/**` avisa; dos controles en bloquea no tienen fila en la tabla de modos
(`docs-as-code/controles/README.md#L56-L83`). Además `dg.py ai` necesita `dominios.txt` (`.docs-guard/dg.py#L378-L379`), que la copia con huella no trae
(`.docs-guard/source.lock#L10-L13`): falla si alguien lo invoca, aunque la compuerta no lo hace. Detalle: ver 21 §7.

### §3.6 Samples

**O5-23 · contradicción · `H-12` figura cerrado y abierto en el mismo reporte.** El índice del reporte de hallazgos de los samples lo da «Cerrado 08-31» y el título de
§5bis.3 lo sigue rotulando «ABIERTO» (`SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L33-L33`,
`SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L175-L175`). Lo vieron 13 y 16; cuenta una vez. Detalle: ver 16 §11 y ver 13 §9.

El resto de lo de samples es de un solo índice (evidencia de §9 de los `ejemplo-*.md` que sigue en «No verificado — sin código» frente a corridas CONFORME,
identificadores de sonda abreviados, escenarios que difieren del intake en espacios finales de renglón): ver 13 §9. Los enlaces a `SDD/Docs/Proyectos/` son O-7 (§2.2).

### §3.7 Pruebas y puertas

**O5-24 · divergencia · Una puerta de etapa fallaría y nadie la corre.** El marcado `.razor` declara seis atributos `data-gf-*` (`concept`, `card`, `form`, `intent`,
`destination` y `assistant-ai`) que no están en la lista de 30 autorizados del control 3.d de `verify-stage-c.sh` (`scripts/verify-stage-c.sh#L272-L279`), que exige que
todo atributo del marcado figure en ella (`scripts/verify-stage-c.sh#L331-L337`). Reproducida la comparación sin ejecutar la puerta, sobran exactamente esos seis
(`src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L15-L15`). La CI corre las puertas de `d`, `e` y `h`, no la de `c` (`.github/workflows/ci.yml#L110-L114`),
así que la falla no se ve. La norma declara como deuda que algunas familias `data-gf-*` sigan en castellano (→ 14). Detalle: ver 09 §13.

**O5-25 · divergencia · El estilo de código no frena la compilación.** `.editorconfig` se presenta como la puerta de estilo, y `TreatWarningsAsErrors` está en true
(`Directory.Build.props#L18-L18`), pero `EnforceCodeStyleInBuild` no aparece en ningún archivo del árbol. Según la documentación de .NET que cita el índice 18, sin esa
propiedad el análisis `IDExxxx` no corre al compilar por línea de comandos [la cita externa no se reabrió en esta etapa]. Detalle: ver 18 §9.

Lo demás de pruebas es de un solo índice (`QG-03`, `QG-04`, `QG-13` y `QG-14` rotulados «Condicionado» después de D1; rutas `tests/GeometriaFactory.AI/…` que no existen;
«ocho clases» de E2E cuando hay nueve): ver 11 §11. Los bancos del visor que no ejercitan los dos movimientos prendidos: ver 10 §10.

### §3.8 Otras

**O5-26 · divergencia · La delegación del merge vive sólo en el archivo derivado.** `AGENTS.md` se declara «derivado y no fuente», regenerado desde `Contrato-Agentes.md`
(`AGENTS.md#L3-L5`), pero la delegación del merge (guardas G1–G4, techo de 60 minutos, testimonio del 2026-10-27) sólo está en él (`AGENTS.md#L67-L74`); el contrato no la
tiene (`SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L111-L111`). Una regeneración desde la fuente la borraría. Detalle: ver 18 §9.

**O5-27 · otro · Rutas absolutas del anfitrión, con nombre de usuario, en un repo público.** `scripts/run-api.sh` conserva en un comentario una ruta absoluta del
anfitrión del PO (`scripts/run-api.sh#L37-L40`); la misma forma de ruta aparece en otros 12 archivos vivos, todos registros fechados de `SDD/Docs/Audit/` y del expediente
0001 (búsqueda de `/home/<usuario>/` fuera de `_legacy/`). No es un secreto, pero es un dato personal en un repositorio público; esta base no la transcribe. Detalle: ver
12 §14.

**O5-28 · divergencia · Restaurar desde el contenedor puede dejar el servicio sin almacén.** En `restaurar-almacen.sh --desde-contenedor`, si la copia falla después de
apartar el almacén, el guion relanza el servicio y sale 1 sin devolverlo (`scripts/restaurar-almacen.sh#L84-L94`), mientras su cabecera promete para la salida 1 «EL
ALMACÉN NO SE TOCÓ» (`scripts/restaurar-almacen.sh#L42-L43`); el modo local sí lo devuelve (`scripts/restaurar-almacen.sh#L148-L148`). El archivo apartado no se pierde.
Que el servicio lo cree vacío al relanzarse no se verificó corriéndolo. Detalle: ver 07 §10.

**O5-29 · contradicción · La «regla de columnas en castellano» no existe como regla.** §6.28 de la norma la invoca para `HuellaDeConsulta`, citando como precedente a
Pieza, Componente y Observación, cuyas columnas están en inglés; sólo los nombres de esas tablas están en castellano, y `HuellaDeConsulta` es la única con columnas en
castellano (`src/GeometriaFactory.Infrastructure/Persistence/Configurations/ConceptTraceConfiguration.cs#L13-L21`). Lo vieron 07 y 14; cuenta una vez. Detalle: ver 14 §18
y ver 07 §10.

### §3.9 Resto, por índice

Cantidad de observaciones depuradas por tipo, tal como las dejó cada verificador, y dónde está el detalle. La columna «En §2/§3» dice qué se consolidó acá; lo demás se
lee en la sección de cada índice.

| Índice | Diverg. | Contrad. | Obsoleto | Hueco | Otro | No verif. | Total | En §2/§3 | Detalle |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- | --- |
| 01 | 4 | 7 | 8 | 1 | 0 | 1 | 21 | O-1, O-2, N-3, O5-6, O5-16, O5-17 | ver 01 §12 |
| 02 | 1 | 6 | 7 | 1 | 1 | 1 | 17 | O5-6, O5-12, O5-16 | ver 02 §16 |
| 03 | 3 | 4 | 7 | 1 | 1 | 1 | 17 | N-1, O5-1, O5-3, O5-6, O5-16 | ver 03 §9 |
| 04 | 2 | 4 | 6 | 1 | 1 | 1 | 15 | O5-5, O5-7, O5-8, O5-11, O5-17 | ver 04 §15 |
| 05 | 6 | 1 | 4 | 1 | 1 | 0 | 13 | O5-10, O5-17 | ver 05 §15 |
| 06 | 4 | 3 | 7 | 1 | 1 | 2 | 18 | N-2, O5-8, O5-9, O5-17, O5-20 | ver 06 §14 |
| 07 | 6 | 4 | 6 | 3 | 0 | 2 | 21 | O5-28, O5-29 | ver 07 §10 |
| 08 | 3 | 1 | 2 | 2 | 1 | 3 | 12 | O5-9, O5-11 | ver 08 §14 |
| 09 | 4 | 3 | 5 | 1 | 3 | 1 | 17 | O-7, O5-6, O5-11, O5-24 | ver 09 §13 |
| 10 | 3 | 3 | 4 | 3 | 1 | 1 | 15 | O5-5 | ver 10 §10 |
| 11 | 4 | 3 | 2 | 2 | 2 | 2 | 15 | O5-7, O5-8, O5-14, O5-17 | ver 11 §11 |
| 12 | 6 | 4 | 7 | 2 | 1 | 1 | 21 | N-4, N-5, O5-2, O5-12 a O5-15, O5-21, O5-27 | ver 12 §14 |
| 13 | 5 | 2 | 6 | 0 | 2 | 1 | 16 | O-7, O5-23 | ver 13 §9 |
| 14 | 3 | 3 | 4 | 3 | 3 | 2 | 18 | N-6 a N-12, O5-29 | ver 14 §18 |
| 15 | 2 | 1 | 4 | 4 | 1 | 1 | 13 | O5-6, O5-7, O5-12, O5-17, O5-18 | ver 15 §9 |
| 16 | 2 | 3 | 1 | 3 | 1 | 2 | 12 | O5-23 | ver 16 §11 |
| 17 | 0 | 4 | 2 | 4 | 2 | 3 | 15 | O5-1, O5-4 | ver 17 §9 |
| 18 | 4 | 4 | 5 | 2 | 1 | 2 | 18 | O5-5, O5-12, O5-25, O5-26 | ver 18 §9 |
| 20 | 2 | 1 | 5 | 1 | 4 | 3 | 16 | O5-4, O5-15, O5-18, O5-19 | ver 20 §11 |
| 21 | 7 | 1 | 4 | 2 | 2 | 4 | 20 | O5-8, O5-18, O5-20 a O5-22 | ver 21 §7 |
| **Total** | **71** | **62** | **96** | **38** | **29** | **34** | **330** | | |

Lo que **no** se subió y conviene saber que existe, sin repetirlo: el dominio no emite cuatro códigos que los CU de interpretación declaran y no rechaza posiciones
repetidas (→ 05); el contrato del visor promete reponer la orientación al apagar el giro, valores de retorno y detención por visibilidad que el código no tiene (→ 10);
los almacenes de sesión no vencen y la marca se desliza 8 h sobre un acceso de 480 min (→ 08); `HuellaDeConsulta` no tiene retención, purga ni lector (→ 07); el catálogo
del punto de uso tiene cinco anclas desplazadas (→ 21); los registros de migración M8 y M-10 no concilian sus totales (→ 17).

### §3.10 Correcciones a otros índices y pendientes entre índices

- **Se resuelve un «no verificado» de 01.** El 01 no pudo establecer qué cuenta `Vista-Producto` como casos de uso. Recontado: los 48 (Api 23, Web 17, Producto 8,
  `SDD/Docs/Producto/Vista-Producto.md#L66-L66`) son **todos** los archivos `CU-*` vivos de cada unidad: en Api, 9 funcionales más 13 de `Operaciones-Internas` más 1 de
  `10-Examples`; en Web, 10 más los 7 del contrato del visor; en Producto, los 8 de `Contratos-Inter-Unidad`. La cifra cuadra; lo que no cuadra es la carpeta que la Vista
  nombra como fuente (sólo `02-Especificacion-Funcional/Casos-De-Uso/`).
- **Precisión sobre el 12.** Su D-17 atribuía los 72 archivos a las 39 fusiones de primer padre desde `v1.2.0`. Remedido: los 72 son todos de
  `src/**` y `visor/**` y sólo **12 de las 39** fusiones los cambian; el criterio ampliado del 12 (`Directory.Build.props`, `GeometriaFactory.sln`, `deploy/Dockerfile*`) da lo mismo (O5-2).
- **Pendiente entre 08 y 09.** El verificador del 08 dejó anotado que el 09 remite al 08 piezas que el mapa asigna al 09 (`Provisioning*`, `BrowserOriginForwardingHandler`
  y los `SecurityHeaders` de la Web); el 08 ahora las cubre. Reparto resuelto en la consolidación: las desarrolla el 08 (ver 08 §8.2, ver 08 §9.1 y ver 08 §10.4), el 09 las remite allí y la tabla de ruteo del README las lleva a `08` y a `09`.
- **Lo que el 16 repuso.** El escritor del 16 repuso cuatro datos que la 4.0 había retirado como no verificados y pidió confirmarlos antes de llevarlos acá; no se llevaron:
  quedan en el cuerpo del 16 (→ 16), con sus citas.

## §4 Lo que sí cuadró y la verificación

Releído en 9cc8e3a para este índice:

- **Siguen resueltas** las de la 3.0 que la 4.0 dio por cerradas: `SDD/README.md` ya no afirma que `Docs/` esté vacía (`SDD/README.md#L8-L10`); `AGENTS.md` declara «no está
  emitido» en lugar de remitir a documentos inexistentes (`AGENTS.md#L90-L90`); `samples/README.md` sigue diciendo «diecisiete implementadas y corriendo; tres en
  esqueleto», que cuadra con el árbol (`samples/README.md#L5-L5`); la batería E2E sigue en la solución, como nodo sin construcción (`GeometriaFactory.sln#L54-L54`).
- 48 casos de uso = `Vista-Producto` §1.1, por archivos (§3.10).
- 31 proyectos en la solución, 20 carpetas de samples con 17 con código, 16 constantes de `ErrorCode` y 37 de `ConditionCode`: iguales a la 4.0.
- Las 69 ADR del recuento de §1 = el catálogo del índice 15 (→ 15).
- Los 32 hashes SHA-256 declarados en el índice de evidencia del expediente 0001 se recalcularon en 9cc8e3a y coinciden todos (→ 17).
- La instantánea OpenAPI coincide por lectura con los puntos del código en rutas, operaciones, códigos de respuesta y requisitos de acceso; no se regeneró (→ 06).

**Cómo se verificó la base.** Etapa 2a, verificación mecánica por script (`verificar_ia_db.py`) sobre los 20 índices temáticos: 4.274 citas, 0 rotas, 0 fuera de rango, 0
remisiones rotas, forma correcta, cobertura de las secciones «Fuentes» del 100 % (ningún archivo de texto sin cubrir). Etapa 2b, verificación adversarial: 20
verificadores, 20 de 20 «aprobado con correcciones», 1.126 afirmaciones contrastadas con su fuente; hallazgos 7 altos, 84 medios y 129 bajos, todos corregidos en el
lugar. Después de 2b, la verificación mecánica volvió a dar 4.586 citas (1 contextual), 0 rotas, 0 fuera de rango, 0 remisiones rotas, forma correcta y cobertura del 100
%. Las 330 observaciones de §3.9 son lo que esos verificadores dejaron después de depurar.

## §5 Exclusiones aplicadas

| Excluido | Motivo | Dónde se nombra |
| --- | --- | --- |
| `.git`, `.vscode/` (2: `launch.json`, `tasks.json`) | IDE y control de versiones, por Profile | — |
| `docs-as-code/portal/vendor/redoc/` (4) | Tercero, carpeta `vendor` | → 21 |
| Dependencias y artefactos de build (`bin/`, `obj/`, `node_modules/`, `dist/`, `publish/`) | No versionados | `.gitignore` |
| Binarios: 9 PNG de evidencia de los expedientes 0004 y 0005 | Sin contenido indexable; sólo nombre | → 17, → 20 |
| Contenido de las 680 entradas bajo `_legacy/` | Archivo histórico: se cuentan y ubican | → 17 |
| Lo ignorado por `.gitignore` | Sólo cuenta `git ls-tree` de la revisión | — |
| La propia ia-db | Vive en otro repositorio (Lab-Geometria.Documentacion) | — |
| Repositorios fuera del árbol (`Container.Lab-Geometria`, el privado del E2E, IA.SDD, Lab-Documentos) | No forman parte de lo indexado | §1 |

## §6 Cómo tratar estas observaciones

**La fuente manda sobre el índice.** Ninguna observación se corrigió en Lab-Geometria: escribir sobre `SDD/`, `changelog.md`, `samples/`, `scripts/` o el código no es
alcance de un indexado, y el repositorio se leyó en 9cc8e3a con el árbol limpio.

**Quién las corrige.** Las de documento contra documento y las de cabecera son escritura controlada sobre documentos del corpus: van por PR al repositorio indexado. Las
que tocan decisiones reservadas —los flags inmutables del manifiesto (O5-16), la firma de `ADR-14013` a `ADR-14015` y la lectura docente (O5-18), la topología de
`ADR-14003` (O5-12), el despliegue en `Container.Lab-Geometria` (N-4)— son del Product Owner. Las que tocan comportamiento (O5-10, O5-28) piden primero una prueba que las
ejerza: hoy son inferencias del código.

**Cómo se actualiza esta base.** Corregido algo en la fuente, se corre `Actualizar-Indexado.md` partiendo de `git diff --name-only 9cc8e3a..main`: toca sólo los índices
cuyas rutas cambiaron y, al terminar, revisa este 19 (estado de cada `O5-n` y de lo heredado de la 4.0 en §2). Una regeneración completa vuelve a contar todo y renumera;
los identificadores `O5-n` son estables dentro de la 5.x.

**Qué no hacer con ellas.** No «corregir» una cifra del índice para que coincida con la del documento: el índice cita lo que dice cada fuente y declara la diferencia. Y
no tomar las de tipo «no verificado» como fallas: son límites de lo que se pudo comprobar desde el árbol.

## §7 Fuentes

- Recuentos de §1 y releídas de §2 y §3 sobre la revisión indexada: `SDD/Docs/Producto/*.md`, `SDD/Docs/Producto/Adrs/*.md`,
  `SDD/Docs/Producto/Contratos-Inter-Unidad/*.md`, `SDD/Docs/Producto/11-Documentacion/*.md`, `SDD/Docs/README.md`, `SDD/README.md`, `SDD/Docs/00-Contexto/*.md`,
  `SDD/Docs/01-Necesidades-Negocio/*.md`.
- Unidades de entrega: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/**`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/**`.
- Intake y manifiesto: `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md`, `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md`.
- Expedientes y auditorías: `SDD/Expedientes/*/README.md`, `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md`.
- Código: `src/GeometriaFactory.Api/**`, `src/GeometriaFactory.Application/Works/*.cs`, `src/GeometriaFactory.Domain/**`, `src/GeometriaFactory.Contracts/Errors/*.cs`,
  `src/GeometriaFactory.Infrastructure/**`, `src/GeometriaFactory.Web/Program.cs`, `src/GeometriaFactory.Web/Components/**`.
- Registro, raíz y operación: `changelog.md`, `AGENTS.md`, `GeometriaFactory.sln`, `Directory.Build.props`, `.gitignore`, `pruebas-e2e.runsettings`, `deploy/*`,
  `.github/workflows/*.yml`, `scripts/*.sh`, `samples/README.md`, `samples/*/*/README.md`.
- Capa de IA y docs-as-code: `ai-layer/06-Especificacion-Asistente-De-Conceptos.md`, `docs-as-code/regla-de-entrega.md`, `docs-as-code/controles/*`,
  `docs-as-code/ayuda/conceptos/*.md`, `.docs-guard/*`.
- Insumos de la etapa (fuera del repo indexado): las secciones «Divergencias y no verificable» de los índices 01–18, 20 y 21 de esta base, el registro depurado de
  observaciones de la etapa 2b y el manifiesto de datos de la generación.
