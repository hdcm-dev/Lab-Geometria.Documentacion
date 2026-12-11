# 17 · Migraciones normativas, archivado _legacy y expedientes

> **Propósito:** ubicar cada migración normativa del marco SDD que atravesó el corpus de `Lab-Geometria` (plan, informe, documentos de trabajo y registros JSON), catalogar los cinco expedientes de `SDD/Expedientes/` con el detalle de EXP-0001 y EXP-0005, y contar y ubicar el archivado `_legacy/` con su regla.
> **Fuente primaria:** `SDD/Docs/Audit/` (`Plan-Migracion-*`, `Informe-Migracion-*`, `Migracion-*`), `SDD/Expedientes/*/README.md`, `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/`, `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/`; para la cadena, `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md` §1.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** el contenido vigente de los documentos migrados (→ 02, → 05, → 03), las ADR como decisión (→ 15), las mesas, cierres, inventarios y planes de conversión de `Audit/` (→ 16), el mapa del corpus (→ 01), el detalle de EXP-0002 y EXP-0004 (→ 20) y de EXP-0003 (→ 21), el contenido de `_legacy/` (sólo se cuenta), la lista consolidada de observaciones (→ 19).

---

## §1 Cadena de migraciones

Estado declarado en el manifiesto: ocho migraciones cerradas; el paso 13.3 → 13.7 **no fue migración** («la procedencia pasó de 13.3 a 13.7 sin migrar el 2026-08-27, por la salida `C` de la quinta reanudación») `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L22-L22`; el cambio sin migrar está asentado como cierre de la divergencia `D-06` en la reanudación del 2026-08-27 (→ 16) `SDD/Docs/Audit/Estado-Del-Destino-2026-08-27.md#L104-L104`. La procedencia vigente es **SDD 13.16**, escrita por la M5 de la octava migración (manifiesto 7.1, 2026-09-13) `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L28-L38` `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L298-L298`. En 9cc8e3a no hay plan ni informe de una migración posterior a 13.16 (dominio: `SDD/Docs/Audit/Plan-Migracion-*` e `Informe-Migracion-*`, siete y ocho archivos).

| # | Salto | Fecha | Plan (versión) | Informe M6 (versión) | Veredicto declarado |
|---|---|---|---|---|---|
| 1 | 6.0 → 8.6 | 2026-08-15/16 | sin `Plan-`: inventario en `Migracion-8.1-Arbol-De-Migracion.md` 1.0 | 6.0 (ronda 6) | APROBADO, 0 P0 · 0 P1 · 8 P2 |
| 2 | 8.6 → 8.11 | 2026-08-16 | 1.0 | 2.0 (ronda 2) | APROBADO, 0 P0 · 0 P1 · 2 P2 · 1 P3 |
| 3 | 8.11 → 9.9 | 2026-08-17 | 1.0 | 1.0 | APROBADO, 0 P0 · 0 P1 · 3 P2 · 3 P3 |
| 4 | 9.9 → 9.10 | 2026-08-17 | 1.0 | 1.0 | APROBADO, sin hallazgos |
| 5 | 9.10 → 9.12 | 2026-08-17 | 1.0 | 1.0 | APROBADO, 1 P3 cerrado |
| 6 | 9.12 → 10.0 | 2026-08-19/20 | 1.0 | 1.0 | APROBADO CON UN HALLAZGO (1 P2 cerrado); auditor no independiente |
| 7 | 10.0 → 13.3 | 2026-08-23/25 | 1.8 | 1.0 | APROBADO CON HALLAZGOS en 2.ª ronda (la 1.ª rechazó con 3 P0); auditor no independiente |
| — | 13.3 → 13.7 | 2026-08-27 | — | — | sin migración: cambio de procedencia |
| 8 | 13.7 → 13.16 | 2026-09-13 | 1.4 | 1.1 | tres rondas y audit de cierre, todos APROBADO CON OBSERVACIONES; migración completa |

Citas por fila (todos los archivos bajo `SDD/Docs/Audit/`):

| # | Plan | Informe |
|---|---|---|
| 1 | `SDD/Docs/Audit/Migracion-8.1-Arbol-De-Migracion.md#L1-L8` | `SDD/Docs/Audit/Informe-Migracion-6.0-a-8.6.md#L1-L10` `SDD/Docs/Audit/Informe-Migracion-6.0-a-8.6.md#L413-L421` |
| 2 | `SDD/Docs/Audit/Plan-Migracion-8.6-a-8.11.md#L1-L12` | `SDD/Docs/Audit/Informe-Migracion-8.6-a-8.11.md#L1-L11` |
| 3 | `SDD/Docs/Audit/Plan-Migracion-8.11-a-9.9.md#L1-L14` | `SDD/Docs/Audit/Informe-Migracion-8.11-a-9.9.md#L1-L12` |
| 4 | `SDD/Docs/Audit/Plan-Migracion-9.9-a-9.10.md#L1-L14` | `SDD/Docs/Audit/Informe-Migracion-9.9-a-9.10.md#L1-L12` |
| 5 | `SDD/Docs/Audit/Plan-Migracion-9.10-a-9.12.md#L1-L14` | `SDD/Docs/Audit/Informe-Migracion-9.10-a-9.12.md#L1-L12` |
| 6 | `SDD/Docs/Audit/Plan-Migracion-9.12-a-10.0.md#L1-L10` | `SDD/Docs/Audit/Informe-Migracion-9.12-a-10.0.md#L1-L9` `SDD/Docs/Audit/Informe-Migracion-9.12-a-10.0.md#L20-L22` |
| 7 | `SDD/Docs/Audit/Plan-Migracion-10.0-a-13.3.md#L1-L10` | `SDD/Docs/Audit/Informe-Migracion-10.0-a-13.3.md#L1-L11` |
| 8 | `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L1-L14` | `SDD/Docs/Audit/Informe-Migracion-13.7-a-13.16.md#L1-L18` |

### §1.1 Instrumento normativo y rasgo de cada salto

| Salto | Instrumento citado en la cabecera | Rasgo declarado | Cita |
|---|---|---|---|
| 6.0 → 8.6 | `Migracion-Rules.md` §4.3.1 (renumeración) y §4.3.2 (estructural); M6 con `Master-Prompt-Migracion.md` 2.0 §10 | Quince archivos normativos saltan major; 26.057 identificadores renumerados, 844 enlaces (M4), 2208 citas (M2), 377 de regla (M9), 442 de artefacto (M8), 927 en la consolidación | `SDD/Docs/Audit/Migracion-8.1-Arbol-De-Migracion.md#L11-L24` `SDD/Docs/Audit/Informe-Migracion-6.0-a-8.6.md#L417-L421` |
| 8.6 → 8.11 | `Master-Prompt-Migracion.md` 2.3 §5 con `Migracion-Rules.md` 3.4 | Diff tomado de `Estado-Del-Destino-2026-08-16.md` §4, «verificado y no reconstruido»; ronda 2 tras reparar `N-01` y `N-04` | `SDD/Docs/Audit/Plan-Migracion-8.6-a-8.11.md#L9-L10` `SDD/Docs/Audit/Informe-Migracion-8.6-a-8.11.md#L11-L11` |
| 8.11 → 9.9 | `Master-Prompt-Migracion.md` 2.7 §5 con `Migracion-Rules.md` 3.7 | Invocado desde `Master-Prompt-Reanudacion.md` con `Estado-Del-Destino-2026-08-17.md` | `SDD/Docs/Audit/Plan-Migracion-8.11-a-9.9.md#L10-L13` |
| 9.9 → 9.10 | `Master-Prompt-Migracion.md` 2.7 §5 con `Migracion-Rules.md` 3.8 | Primera de alcance documental cero | `SDD/Docs/Audit/Plan-Migracion-9.9-a-9.10.md#L10-L12` `SDD/Docs/Audit/Informe-Migracion-9.9-a-9.10.md#L140-L140` |
| 9.10 → 9.12 | `Master-Prompt-Migracion.md` 2.7 §5 con `Migracion-Rules.md` 3.9 | Segunda consecutiva de alcance documental cero | `SDD/Docs/Audit/Plan-Migracion-9.10-a-9.12.md#L10-L12` `SDD/Docs/Audit/Informe-Migracion-9.10-a-9.12.md#L160-L160` |
| 9.12 → 10.0 | `Master-Prompt-Migracion.md` 2.8, M1 | «Sexta migración normativa de este destino»; §0 del informe declara que el auditor no fue independiente | `SDD/Docs/Audit/Plan-Migracion-9.12-a-10.0.md#L8-L9` `SDD/Docs/Audit/Informe-Migracion-9.12-a-10.0.md#L20-L22` |
| 10.0 → 13.3 | `Master-Prompt-Migracion.md` 2.8, M1 | Origen en la salida `B` de `Estado-Del-Destino-2026-08-23.md`; primera que atraviesa tres saltos major | `SDD/Docs/Audit/Plan-Migracion-10.0-a-13.3.md#L7-L9` `SDD/Docs/Audit/Informe-Migracion-10.0-a-13.3.md#L216-L216` |
| 13.7 → 13.16 | `Master-Prompt-Migracion.md` 2.10, M1/M6 | Base `b9675d8`; rama `migracion/a-13.16` fusionada en `1d4afc4` (PR #205); aplicación en `c14bf3b`; folia en EXP-0001 | `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L7-L12` `SDD/Docs/Audit/Informe-Migracion-13.7-a-13.16.md#L7-L10` |

Las versiones de `Master-Prompt-Migracion.md`, `Migracion-Rules.md` y `Master-Prompt.md` viven en el repositorio del framework (IA.SDD), fuera de Lab-Geometria: ver 17 §9.

### §1.2 Criterios que la cadena fija

| Criterio | Qué dice | Cita |
|---|---|---|
| Conteo de saltos | Cuentan los saltos que **alcanzaron artefactos**; 13.3 → 13.7 no alcanzó ninguno y no cuenta (criterio de `Plan-Migracion-10.0-a-13.3.md` §5.1.1) | `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L74-L74` |
| `Audit/` fuera de alcance | Los informes son registros fechados: reescribirlos falsea el registro | `SDD/Docs/Audit/Plan-Migracion-8.6-a-8.11.md#L190-L190` `SDD/Docs/Audit/Plan-Migracion-10.0-a-13.3.md#L254-L254` |
| `_legacy/` fuera de alcance | Snapshots, por `Migracion-Rules.md` §2.2: no se migran | `SDD/Docs/Audit/Plan-Migracion-8.11-a-9.9.md#L173-L173` `SDD/Docs/Audit/Plan-Migracion-8.6-a-8.11.md#L188-L189` |
| Conjunto de origen | Cada plan verifica el conjunto de origen en `_legacy/<versión>/` **del framework** (no del destino) | `SDD/Docs/Audit/Plan-Migracion-8.11-a-9.9.md#L12-L12` `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L22-L22` |
| Procedencia sólo con cadena completa | PM-10: la procedencia pasa a 13.16 sólo con la cadena completa (M5) | `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L50-L50` |

### §1.3 Octava migración (13.7 → 13.16): filas del plan

| Fila | Objeto | Clasificación en el plan | Propuesta |
|---|---|---|---|
| PM-01 | Intake 4.6 → 5.0 | revisar, con escritura estructural (caso b, major) | `P-01` |
| PM-02 | Manifiesto 6.1 → 7.0 | re-derivar | `P-02` |
| PM-03 | `Vista-Producto.md` 1.10 → 1.11 | revisar | `P-03` |
| PM-04 | `Pipeline-Producto.md` 1.8 → 1.9 | revisar | `P-04` |
| PM-05 | `samples/` y 10-Examples (`Rules-Examples` §3.6) | no tocar: **nada que cambiar** (E-014) | — |
| PM-06 | 118 filas de ítems diferidos + 8 ítems de `CU-08001`..`CU-08008` (universo 126) | revisar: campo «ciclo de origen» | `P-06`, `P-06b` |
| PM-07 | `PD-VER-01`..`03` de `Estrategia-Versionado.md` | no tocar: registro, no hueco (E-013) | — |
| PM-08 | `ADR-14001`..`14004` | revisar: contadores y campo 7 | `P-08` |
| PM-09 | 17 ocurrencias de «activo de construcción» | revisar, por ocurrencia | dentro de P-01..P-04 |
| PM-10 | Procedencia del manifiesto §1.1 | — (M5, sólo con cadena completa) | — |
| PM-11 | Deuda de cabeceras con versión citada (`Mesa-2026-08-27.md` §8) | — (esta M4 no escribe, D-1) | — |
| PM-12 | Resto del corpus | no tocar | — |

Fuente: `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L41-L52`. Los huecos `P-05` y `P-07` en `propuestas/` corresponden a las filas PM-05 y PM-07, que no tienen nada que cambiar (ver 17 §5.3).

Hallazgos de M6 en el informe: ronda 1, 0 P0 · 4 P1 · 5 P2 · 4 P3; ronda 2, 0 P0 · 1 P1 nuevo (`M6-14`) · 3 P2 · 2 P3; ronda 3 acotada a `M6-14`..`M6-17`, cerrados; audit de cierre de M4 sobre `c14bf3b`, 0 P0 · 2 P1 · 3 P2 · 8 P3 (`M6-19`..`M6-31`) `SDD/Docs/Audit/Informe-Migracion-13.7-a-13.16.md#L14-L18`.

---

## §2 Documentos de trabajo de la migración 6.0 → 8.6 (`SDD/Docs/Audit/Migracion-*.md`)

| Documento | Versión · fecha | Qué es | Estado declarado | Cita |
|---|---|---|---|---|
| `Migracion-8.1-Arbol-De-Migracion.md` | 1.0 · 2026-08-15 | Diff normativo 6.0 → 8.1 (15 archivos, todos major), clasificación, matriz de composición, colisiones, esquema de renumeración, volumen | Pasada 1 de 2, inventario: no modifica el destino | `SDD/Docs/Audit/Migracion-8.1-Arbol-De-Migracion.md#L1-L8` |
| `Migracion-8.1-Deduplicacion-Propuesta.md` | s/v · 2026-08-15 | 26 pares candidatos en la Api (46 casos de uso) y 0 en la Web (17), por semejanza de título: «la misma capacidad del producto vista desde otra capa» (la 8.5 dice 25: ver 17 §9) | Propuesta no aplicada; la decide el PO | `SDD/Docs/Audit/Migracion-8.1-Deduplicacion-Propuesta.md#L1-L6` `SDD/Docs/Audit/Migracion-8.1-Deduplicacion-Propuesta.md#L26-L28` `SDD/Docs/Audit/Migracion-8.1-Deduplicacion-Propuesta.md#L61-L61` |
| `Migracion-8.5-Consolidacion-Decidida.md` | 1.2 · 2026-08-16 | Consolidación por capacidad; reemplaza a la propuesta de deduplicación | Decidida; aplicada sobre el árbol definitivo | `SDD/Docs/Audit/Migracion-8.5-Consolidacion-Decidida.md#L1-L9` |
| `Migracion-M10-Consolidacion-Fusion.md` | 2.0 · 2026-08-16 | Cierre del hallazgo M-10 del informe 6.0 → 8.6 (5.0): inventario, cuatro salidas S1–S4, clasificación por categoría | Ejecutado y cerrado: 67/67 grupos, 18/18 carpetas `_fusion/` retiradas | `SDD/Docs/Audit/Migracion-M10-Consolidacion-Fusion.md#L1-L9` |
| `Migracion-M2-Propuesta-Intake.md` | 1.0 · 2026-08-16 | M2: intake 1.34 (plantilla 2.1) → plantilla 3.0, diff de estructura y batería de preguntas | Propuesta; exige dos aprobaciones explícitas antes de escribir | `SDD/Docs/Audit/Migracion-M2-Propuesta-Intake.md#L1-L16` |

### §2.1 Magnitudes declaradas

| Medida | Valor | Cita |
|---|---|---|
| Documentos en `SDD/Docs/` antes de migrar | 589 | `SDD/Docs/Audit/Migracion-8.1-Arbol-De-Migracion.md#L86-L94` |
| Archivos a renombrar / con identificadores | 270 / 635 | ídem |
| Ocurrencias a reescribir (estimadas) | ~27.700 | ídem |
| Árboles de once categorías | 7 → 2 | ídem |
| Casos de uso tras la consolidación 8.5 | Api 46 → 9; Web 17 → 10; total 63 → 19 | `SDD/Docs/Audit/Migracion-8.5-Consolidacion-Decidida.md#L140-L146` |
| M-10: grupos / documentos absorbidos / líneas absorbidas | 67 / 143 / 9726; 0 sin correspondencia | `SDD/Docs/Audit/Migracion-M10-Consolidacion-Fusion.md#L197-L206` |
| M-10: documentos de `_fusion/` que no eran grupos | 6 (`_legacy/` propios que viajaron) | `SDD/Docs/Audit/Migracion-M10-Consolidacion-Fusion.md#L76-L77` |

---

## §3 Registros JSON (sólo catálogo; no se transcriben)

Recuento hecho sobre cada JSON en 9cc8e3a (longitud de la lista o de cada clave).

| Archivo | Migración / fase | Forma | Magnitud | Cita |
|---|---|---|---|---|
| `Migracion-8.1-Registro-Reconexion.json` | 6.0 → 8.x, reconexión de enlaces (M4) | lista | 703 | `SDD/Docs/Audit/Migracion-8.1-Registro-Reconexion.json#L1-L4220` |
| `Migracion-8.1-Registro-Reconexion-Contracts.json` | 6.0 → 8.x, árbol de Contracts | lista | 141 | `SDD/Docs/Audit/Migracion-8.1-Registro-Reconexion-Contracts.json#L1-L707` |
| `Migracion-M2-Registro-Citas-17.json` | M2, citas `§17.<n>.P.<m>` del intake | lista `archivo/anterior/nuevo/resolucion` | 2208 | `SDD/Docs/Audit/Migracion-M2-Registro-Citas-17.json#L1-L13250` |
| `Migracion-M8-Registro-Citas-Arbol.json` | M8, citas de árbol | `resueltas` / `pendientes` | 71 / 74 | `SDD/Docs/Audit/Migracion-M8-Registro-Citas-Arbol.json#L1-L874` |
| `Migracion-M8-Registro-Citas-Arbol-Lectura.json` | M8, resueltas por lectura | lista | 3 | `SDD/Docs/Audit/Migracion-M8-Registro-Citas-Arbol-Lectura.json#L1-L23` |
| `Migracion-M8-Registro-Citas-Norma.json` | M8, citas a la norma | `resueltas` / `resueltas_por_lectura` | 315 / 15 | `SDD/Docs/Audit/Migracion-M8-Registro-Citas-Norma.json#L1-L2301` |
| `Migracion-M8-Registro-Citas-PlanEtapaA.json` | M8, `Plan-Etapa-A` | `resueltas` / `pendientes` | 40 / 0 | `SDD/Docs/Audit/Migracion-M8-Registro-Citas-PlanEtapaA.json#L1-L285` |
| `Migracion-M9-Registro-Citas-RN.json` | M9, citas de regla RN | lista | 377 | `SDD/Docs/Audit/Migracion-M9-Registro-Citas-RN.json#L1-L2264` |
| `Migracion-M10-Registro-Reconexion.json` | M-10, pasada 1 | `reconectados` / `sin_resolver` | 92 / 2 | `SDD/Docs/Audit/Migracion-M10-Registro-Reconexion.json#L1-L482` |
| `Migracion-M10-Registro-Reconexion-2.json` | M-10, pasada 2 | ídem | 404 / 2 | `SDD/Docs/Audit/Migracion-M10-Registro-Reconexion-2.json#L1-L2036` |
| `Migracion-M10-Registro-Reconexion-3.json` | M-10, pasada 3 | ídem | 180 / 2 | `SDD/Docs/Audit/Migracion-M10-Registro-Reconexion-3.json#L1-L914` |
| `Migracion-M10-Registro-Reconexion-4.json` | M-10, pasada 4 | ídem | 136 / 20 | `SDD/Docs/Audit/Migracion-M10-Registro-Reconexion-4.json#L1-L766` |
| `Migracion-M10-Registro-Reconexion-5.json` | M-10, pasada 5 | ídem | 5 / 2 | `SDD/Docs/Audit/Migracion-M10-Registro-Reconexion-5.json#L1-L39` |
| `Migracion-M10-Registro-Reconexion-Web.json` | M-10, unidad Web | ídem | 122 / 2 | `SDD/Docs/Audit/Migracion-M10-Registro-Reconexion-Web.json#L1-L624` |
| `Migracion-M10-Registro-Renombre-Samples.json` | M-10, renombre de ejemplos | lista `archivo/anterior/nuevo` | 26 | `SDD/Docs/Audit/Migracion-M10-Registro-Renombre-Samples.json#L1-L132` |
| `Migracion-8.11-Registro-Reconexion-Etiquetas.json` | 8.6 → 8.11, M5 (reparación previa al cierre), 2026-08-16 | objeto con `entradas` | 41 reconectadas en 27 documentos; 4 sin reconectar; 1 fuera de alcance | `SDD/Docs/Audit/Migracion-8.11-Registro-Reconexion-Etiquetas.json#L1-L10` |

- Método común declarado: «resolución por destino, no sustitución de patrón» (`Migracion-Rules.md` 3.4 §4.3.1) `SDD/Docs/Audit/Migracion-8.11-Registro-Reconexion-Etiquetas.json#L6-L7`; el mismo criterio como lección de M-10 en `SDD/Docs/Audit/Migracion-M10-Consolidacion-Fusion.md#L172-L196`.
- 844 enlaces de M4 = 703 + 141 de los dos registros 8.1 (el informe dice «844 entradas entre los dos registros») `SDD/Docs/Audit/Informe-Migracion-6.0-a-8.6.md#L124-L124`.
- El registro de cierre de `N-05` (`Cierre-N05-Registro-Reconexion.json`) es del dominio de cierres de `Audit/` (→ 16); declara falso el motivo «absorbido por la consolidación» que el registro de etiquetas da a sus 4 sin reconectar (los cuatro existían renumerados) `SDD/Docs/Audit/Migracion-8.11-Registro-Reconexion-Etiquetas.json#L14-L29` `SDD/Docs/Audit/Cierre-N05-Registro-Reconexion.json#L5-L5`.

---

## §4 Catálogo de expedientes (`SDD/Expedientes/`)

Forma común: carátula, actuaciones foliadas que no se reescriben y evidencia con SHA-256; la forma nace en EXP-0001 como «adelanto declarado a una norma que todavía no existe» `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L15-L18` y la heredan 0002 → 0004 → 0005 `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L15-L17` `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L15-L16` `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/README.md#L15-L16`.

| Nº | Título | Apertura | Base | Estado en la carátula | Actuaciones · evidencia | Detalle | Cita |
|---|---|---|---|---|---|---|---|
| 0001 | Migración normativa a SDD 13.16 | 2026-09-13 (cierre el mismo día) | `b9675d8` | **resuelto**: migración completa, procedencia 13.16; lote F y G con default | 13 · 30 en `evidencia/` + 9 en `propuestas/` | ver 17 §5 | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L3-L13` |
| 0002 | Capa de IA: pistas y borrador del comentario | 2026-11-01 | `5f07b12` (especificación), `c5afa0e` (construcción) | **en trámite** (act. 010): V1 fusionada (PR #237), apagada por omisión, F-27 en el intake; V2 diferida | 13 · 10 | → 20 | `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L3-L13` |
| 0003 | DocsAsCode | 2026-11-02 | `c5afa0e` | la carátula no tiene campo de estado: remite al pase del último folio | 24 · 2 | → 21 | `SDD/Expedientes/0003-DocsAsCode/README.md#L1-L12` |
| 0004 | Asistente de conceptos «Preguntá un concepto» | 2026-11-11 | `53a2810` | **en trámite** (act. 001 a 004): apagado por omisión, nueve fichas en `borrador` hasta la firma del PO | 6 · 20 | → 20 | `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L3-L13` |
| 0005 | Diálogo: los destinos abren la acción | 2026-11-12 | `a672f85` | **en trámite** (act. 002): IA apagada por omisión | 2 · 8 (3 `.txt`, `SHA256SUMS` y 4 capturas PNG) | ver 17 §6 | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/README.md#L3-L13` |

Recuento de actuaciones y evidencia: inventario de archivos de 9cc8e3a (para 0002–0004, los dominios de 20 y 21). Encadenamiento: 0005 resuelve la deuda R-06 y las decisiones D-2 y D-3 del EXP-0004 `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/README.md#L6-L6`; 0003 declara no tocar la capa de IA del 0002 `SDD/Expedientes/0003-DocsAsCode/README.md#L7-L7`.

Índices de cada carátula: 0002 `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L28-L44`; 0003 sin índice (se lista con `ls actuaciones/`) `SDD/Expedientes/0003-DocsAsCode/README.md#L12-L12`; 0004 `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L18-L42`.

---

## §5 EXP-0001 — Migración normativa a 13.16

Carpeta `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/`.

| Campo | Valor | Cita |
|---|---|---|
| Partes | PO (presenta y decide); orquestador de migración (`Master-Prompt-Migracion.md` 2.10); comisiones de mesa; auditor independiente de M6 y de cierre | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L11-L11` |
| Objeto | Llevar `SDD/Intake/` y `SDD/Docs/` a la versión vigente del framework preservando contenido, y asentar el OK de la fase `k` | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L12-L12` |
| Ramas | `migracion/a-13.16` (base `b9675d8`, fusionada en `1d4afc4` por PR #205 con migración parcial declarada) y `migracion/a-13.16-aplicacion` | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L10-L10` |
| Relación con `Audit/` | Plan, registro de mesa e informe viven en `SDD/Docs/Audit/`; el expediente los folia por enlace | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L20-L22` |
| Resolución | Migración completa: cadena D6 migrada, plan 1.4 sin filas abiertas, audit de cierre sin P0, manifiesto 7.1 en 13.16 | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L106-L108` |

### §5.1 Actuaciones (todas 2026-09-13)

| Nº | Tipo | Autor | Resumen |
|---|---|---|---|
| 001 | presentación | PO | Migrar; ante un problema, mesa y no detención |
| 002 | testimonio | PO | OK de la fase `k` (roadmap, mini-plan, changelog) |
| 003 | informe | orquestador | M0: compuerta, base `b9675d8`, procedencia 13.7, diff sin major |
| 004 | mesa | AG-00970 y panel | 42 hallazgos, 10 del refutador, 30 veredictos, D-1..D-6, 6 deudas |
| 005 | providencia | orquestador | M2–M4 sólo como propuesta; migración parcial declarada |
| 006 | informe | orquestador | Seis propuestas con texto exacto y verificación |
| 007 | testimonio | orquestador de la serie | Despacho: sin push ni PR; apartamiento de `Master-Prompt.md` §12.1 |
| 008 | testimonio | coordinador de la serie | Tratar una delegación como aprobación: **no se asienta como aprobación** |
| 009 | auditoría | auditor de M6 | Rondas 1 y 2 aprobadas con observaciones |
| 010 | resolución | orquestador | Lote al PO con su «si no respondés» (la carátula dice «cuatro puntos»; el folio trae A a E: ver 17 §9) |
| 011 | testimonio | PO | «A - está aprobado / B - está aprobado» (plan 1.3 y diff del intake); C–E por default |
| 012 | auditoría | auditor de cierre | Asienta `c14bf3b`: 0 P0, 2 P1, 3 P2, 8 P3 (`M6-19`..`M6-31`) |
| 013 | resolución | orquestador | Migración completa; M5 (manifiesto 7.1); lote de cierre F y G |

Fuente: `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L26-L42`; cada folio en `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/actuaciones/`.

### §5.2 Lote de cierre y lo que queda fuera

| Punto | Pregunta | Default si no responde | Cita |
|---|---|---|---|
| C, D, E (de la 010) | `visor.bundle.js` en el intake; `PA-09` y `PD-04` como huecos del ciclo | C queda como `DD-5`; D y E se tratan como huecos del ciclo; ninguno condiciona la procedencia | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/actuaciones/013-resolucion-final.md#L51-L55` |
| F | Quitar el número de versión de 116 cabeceras «Trazabilidad upstream» (`DD-8`, `M6-19`) | (3): queda en `DD-8`, con evento en la fila PM-11 de la próxima migración | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/actuaciones/013-resolucion-final.md#L59-L74` |
| G | Confirmar la procedencia 13.16 escrita antes de la detención de §9 | (1): confirmada | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/actuaciones/013-resolucion-final.md#L76-L86` |

Fuera del expediente: migrar `RPI.VideoControl` a 13.16 (act. 001, P-2) con expediente propio; lectura de `M6-31` (fase `k` cerrada sobre la `i` abierta) por la próxima reanudación (→ 03) `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L113-L114`.

### §5.3 Propuestas (`propuestas/`) y guion de aplicación

| Archivo | Objeto | Fila |
|---|---|---|
| `P-01-intake-5.0.diff` | Intake 4.6 → 5.0 (M2) | PM-01, PM-09 |
| `P-02-manifiesto-7.0.diff` | Manifiesto 6.1 → 7.0 (M3) | PM-02, PM-09 |
| `P-03-vista-producto-1.11.diff` | `Vista-Producto.md` 1.10 → 1.11 | PM-03, PM-09, PM-11 |
| `P-04-pipeline-producto-1.9.diff` | `Pipeline-Producto.md` 1.8 → 1.9 | PM-04, PM-11 |
| `P-06-ciclo-de-origen-118-filas.diff` | Columna «Ciclo de origen» en 8 documentos: 95 derivadas, 23 no derivables | PM-06 |
| `P-06b-ciclo-de-origen-8-cu.diff` | Campo 5 en los ocho ítems de `CU-08001`..`CU-08008` | PM-06 (`M6-01`) |
| `P-08-apartamientos.diff` | `ADR-14001`..`14004`: contadores y campo 7 | PM-08 |
| `aplicar-propuestas.sh` | Aplica por fase (`intake`, `manifiesto`, `docs`); aborta sin actuación de aprobación, con negación o sin fecha | — |
| `E-016-verificacion-de-aplicacion.txt` | Ensayo del guion v3 sobre worktree descartable | — |

Fuentes: `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/actuaciones/006-informe-propuestas-m2-m4.md#L11-L22`, `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/propuestas/aplicar-propuestas.sh#L1-L24`, `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L69-L69`.

### §5.4 Evidencia (`evidencia/`)

| Grupo | Piezas | Qué prueba |
|---|---|---|
| Arranque | E-001, E-002, E-007, E-012 | Compuerta git; versiones 13.7 contra 13.16; volumen del corpus; build y pruebas base 553/553 (94 + 56 + 403) |
| Ciclo de origen | E-005, E-006/E-006b (retirada por la mesa: 113/5), E-006e/f (v4: 53/65), **E-006g/h (v5 vigente: 95/23)**, E-013, E-015, E-015b, E-020 | Inventario de 118 filas y derivación por `git log -S` |
| Mesa de M1 | E-017 (jurado), E-018 (refutador), E-019 (panel: 42 hallazgos), E-021 (presidente) | Registro íntegro de la mesa |
| Mediciones puntuales | E-003 (17 «activo de construcción»), E-004 (`verify-solution-tree.sh`), E-008 (apartamientos), E-009 (prefijo `MN-`), E-010 (6 enlaces rotos de `samples/contracts`), E-011 (118 cabeceras, 23 versiones), E-014/E-014b (`Rules-Examples` §3.6 probada fallando) | Hechos de M0–M1 |
| Cierre | E-022 (reproducción de `c14bf3b`: árbol igual; 24 documentos, 984 enlaces, 0 rotos), E-023 (build Web sin Node: `MSB3073`, código 127, `M6-27`), E-024 (audit de cierre íntegro) | Lo aplicado y su auditoría |

Fuentes: `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L44-L79`, `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/evidencia/E-012-build-y-tests-base.txt#L1-L6`, `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/evidencia/E-006g-ciclo-de-origen-derivacion-v5.json.txt#L1-L1`, `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/evidencia/E-022-verificacion-de-lo-aplicado.txt#L79-L80`, `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/evidencia/E-023-build-sin-modo-y-sin-node.txt#L1-L7`.

**SHA-256:** el índice §2 declara 32 hashes (30 piezas de `evidencia/` más `E-016` y `P-06b` de `propuestas/`); recalculados sobre 9cc8e3a, **los 32 coinciden**. `P-01`..`P-04`, `P-06`, `P-08` y `aplicar-propuestas.sh` no tienen hash en el índice `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L46-L79`.

Apartamientos (E-008): ADR-14001 y 14002 introducidos en `f0f30ca` (2026-08-16), 14003 en `4cc596b` (aprobado 2026-08-18), 14004 en `407240a` (aceptado 2026-08-26), 14005 **retirado** el 2026-08-29 sin haber sido aceptado `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/evidencia/E-008-apartamientos.txt#L1-L28`. Contenido de las ADR → 15.

### §5.5 Artefactos tocados, por commit

| Commit | Artefactos | Actuación |
|---|---|---|
| `7864428` | `Roadmap-Producto.md` 1.12 → 1.13; `Mini-Plan.md` (Api) 3.4 → 3.5; `changelog.md` | 002 |
| `5682307` | `Plan-Migracion-13.7-a-13.16.md` 1.1 y `Mesa-2026-09-13.md` 1.0, nuevos | 004 |
| (cierre de la 009) | Plan 1.1 → 1.3; mesa 1.0 → 1.2; informe 1.0 nuevo; roadmap 1.13 → 1.14 (`M6-11`) | 009 |
| `c14bf3b` | Intake 4.6 → 5.0; manifiesto 6.1 → 7.0; `Vista-Producto`, `Pipeline-Producto`, ocho documentos de 05/06/09, `CU-08001`..`08008`, `ADR-14001`..`14004`, con 24 snapshots en `_legacy/2026-09-13/` | 011, 012 |
| `c6d754e` | Mesa 1.2 → 1.3; plan 1.3 → 1.4; informe 1.0 → 1.1 | 012 |
| `add9f01` | Manifiesto 7.0 → 7.1 (procedencia 13.16); `SDD/Docs/README.md` 2.7 → 2.8; `changelog.md` | 013 |

Fuente: `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L81-L104`.

---

## §6 EXP-0005 — Diálogo: los destinos abren la acción

Carpeta `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/`. Rama `feat/0005-dialogo-destinos-con-accion` desde `main` `a672f85`; partes: PO (decide encender) y banco de traslado de Lab-Documentos (agente); objeto: que el chip del asistente lleve al lugar exacto (K2 §5.4) sin dar números ni usar el modelo `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/README.md#L7-L13`.

### §6.1 Actuaciones (ambas 2026-11-12, constancias)

| Nº | Qué asienta | Pruebas | Batería | Cita |
|---|---|---|---|---|
| 001 | `?pistas=1` abre las pistas de la primera advertencia en `WorkView`; `?ejemplo=1` despliega «Ver un ejemplo» en `WorkSubmission`; `Destination.OpensWith` validado contra los `QueryParameters` y la página; batería v3 con campo `ruta` | 3 rojas con el código previo y 3 con la mutación; Domain 95, Application 170 + 16 omitidas, Integration 715 + 1 omitida | v3 ×3 sin modelo 24/24; la v3 sobre registros previos da 15/24 (9 fallas `ruta`), RECHAZADA; veredicto PENDIENTE DE LECTURA DOCENTE (0/27) | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/actuaciones/001-constancia-destinos-con-accion.md#L9-L58` |
| 002 | Crítica de diseño (7,5): chip de pistas sólo con `AI:HintsEnabled`; rótulo «Ver pistas de la primera advertencia»; capturas «-oscuro» retiradas por ser copias byte a byte | `Negativa_ChipDePistas_SigueAlEstadoDeLasPistas` roja con `82eb21e`; Integration 716 + 1 omitida | v3 ×3 con pistas encendidas 24/24; control con pistas apagadas 20/24 (esperado) | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/actuaciones/002-constancia-critica-de-diseno.md#L9-L32` |

En ningún folio se tocó `appsettings` ni el manifiesto: `AI__ConceptsEnabled`, `AI__ConceptsModelWriter` y `AI__HintsEnabled` siguen en `false` `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/actuaciones/001-constancia-destinos-con-accion.md#L24-L25`.

### §6.2 Evidencia

| Id | Archivo | Contenido | Cita |
|---|---|---|---|
| E-001 | `evidencia/E-001-pruebas-rojo-verde.txt` | Rojas contra `a672f85`, mutación y batería completa | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/evidencia/E-001-pruebas-rojo-verde.txt#L1-L17` |
| E-002 | `evidencia/E-002-bateria-v3-x3.txt` | SHA-256 de tres corridas, semillas 7/14/21, p95 57 · 37 · 42 ms, y el rojo de la v3 | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/evidencia/E-002-bateria-v3-x3.txt#L1-L17` |
| E-003 | `evidencia/capturas/` | Cuatro PNG claros (1280 y 390, `pistas` y `ejemplo`) con `SHA256SUMS`; `sha256sum -c` coincide en los cuatro | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/evidencia/capturas/SHA256SUMS#L1-L4` |
| E-004 | `evidencia/E-004-critica-de-diseno.txt` | Rojo de la prueba nueva, suites, batería con pistas encendidas y control apagado | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/evidencia/E-004-critica-de-diseno.txt#L1-L27` |

Corridas de la batería: `ai-layer/ensayos/corrida-conceptos-2026-11-12-v3-*` (→ 20).

### §6.3 Contraste con el código de 9cc8e3a

| Lo declarado | Dónde está en `main` | Cita |
|---|---|---|
| Parámetros `pistas` y `ejemplo` del catálogo, rótulo «de la primera advertencia» | constantes `HintsParameter` y `ExampleParameter` | `src/GeometriaFactory.Application/Concepts/DestinationCatalog.cs#L47-L52` |
| `Validate` rechaza un `OpensWith` fuera de `QueryParameters` | bucle de validación | `src/GeometriaFactory.Application/Concepts/DestinationCatalog.cs#L140-L143` |
| `?ejemplo=1` en `WorkSubmission` | `[SupplyParameterFromQuery(Name = "ejemplo")]` | `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L630-L631` |
| La negativa sigue a `AI:HintsEnabled` | `ConceptWriterSettings.HintsEnabled` (por omisión `false`) | `src/GeometriaFactory.Application/Concepts/AskConceptUseCase.cs#L10-L14` |

Pendiente del PO: lectura docente de la batería y decisión de encender; propuestas no tomadas, en orden, en `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/README.md#L34-L38`. Front y asistente → 09, → 20.

---

## §7 Archivado `_legacy/` (conteo y regla; contenido no indexado)

### §7.1 Regla

| Aspecto | Qué rige | Cita |
|---|---|---|
| Regla del framework | `Migracion-Rules.md` §6: el estado previo de cada documento migrado se archiva en el `_legacy/` **de su propia carpeta** antes de sobrescribir | `SDD/Docs/Producto/Adrs/ADR-14001-Archivado-Central-De-La-Migracion.md#L19-L22` |
| Apartamiento | La migración 6.0 → 8.6 archivó en carpetas centrales (`SDD/Docs/_legacy/2026-08-15-migracion-8.2/`, `…/2026-08-16-consolidacion-8.5/`, `SDD/Intake/_legacy/2026-08-16/`); ADR-14001 conserva el archivado central como apartamiento | `SDD/Docs/Producto/Adrs/ADR-14001-Archivado-Central-De-La-Migracion.md#L24-L34` |
| Nombre del snapshot | `<carpeta>/_legacy/<fecha>/<nombre>-v<versión>.md`, sin pisar uno existente (función `snap` del guion de EXP-0001) | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/propuestas/aplicar-propuestas.sh#L26-L28` |
| Granularidad | Se archiva el estado previo a la unidad de trabajo, no cada estado superado dentro de ella; `HM-03` eleva que esa política no está escrita | `SDD/Docs/Audit/Plan-Migracion-10.0-a-13.3.md#L240-L240` `SDD/Docs/Audit/Plan-Migracion-10.0-a-13.3.md#L337-L337` |
| Alcance | `_legacy/` no se migra: preservar es su función | `SDD/Docs/Audit/Plan-Migracion-8.6-a-8.11.md#L188-L189` |

### §7.2 Conteo por fecha

**680 archivos** versionados bajo algún `_legacy/` en 9cc8e3a (`git ls-files | grep /_legacy/`), todos bajo `SDD/`; 455 llevan sufijo `-vX.Y` y 225 conservan el nombre original (59 en `2026-08-15-migracion-8.2`, 33 en `consolidacion-8.5`, 132 en `consolidacion-m10` y 1 en `Api/03-UX-UI-DX/_legacy/2026-08-09`). Desde la 4.0 (679) entra uno: `SDD/Intake/_legacy/2026-11-03/PRODUCT-INTAKE-Fabrica-De-Geometria-v5.1.md`.

| Carpeta fechada | Archivos | Carpeta fechada | Archivos |
|---|---:|---|---:|
| `2026-08-08` | 46 | `2026-08-17` | 13 |
| `2026-08-09` | 77 | `2026-08-18` | 1 |
| `2026-08-09-b` | 8 | `2026-08-19` | 1 |
| `2026-08-09-c` | 12 | `2026-08-23` | 1 |
| `2026-08-10` | 26 | `2026-08-24` | 9 |
| `2026-08-15-migracion-8.2` | 87 | `2026-08-25` | 151 |
| `2026-08-16` | 2 | `2026-09-12` | 10 |
| `2026-08-16-consolidacion-8.5` | 33 | `2026-09-13` | 40 |
| `2026-08-16-consolidacion-m10` | 138 | `2026-09-14` | 20 |
| | | `2026-09-15` | 4 |
| | | `2026-11-03` | 1 |

### §7.3 Conteo por ubicación

| Ubicación del `_legacy/` | Archivos | Fechas (archivos) |
|---|---:|---|
| `SDD/Docs/_legacy/` (central) | 261 | migracion-8.2 (87), consolidacion-8.5 (33), consolidacion-m10 (138), 08-24 (1), 09-13 (2) |
| `SDD/Intake/_legacy/` | 54 | 08-08 (32), 08-16 (2), 08-17 (5), 08-19 (1), 08-25 (1), 09-12 (6), 09-13 (5), 09-15 (1), 11-03 (1) |
| `SDD/Docs/00-Contexto/` | 19 | 08-08 (5), 08-09 (4), 08-18 (1), 08-23 (1), 09-12 (2), 09-13 (5), 09-14 (1) |
| `SDD/Docs/01-Necesidades-Negocio/` y subcarpetas | 12 | 08-08 (9), 08-09 (3) |
| `SDD/Docs/Audit/` | 4 | 09-14 (3), 09-15 (1) |
| `SDD/Docs/Producto/` y subcarpetas (`Adrs`, `11-Documentacion`, `Contratos-Inter-Unidad`) | 27 | 08-17 (8), 09-13 (14), 09-14 (5) |
| `…/GeometriaFactory-Api/02-Especificacion-Funcional/**` | 72 | 08-09 (31), 08-09-b (8), 08-09-c (9), 08-10 (22), 09-14 (2) |
| `…/GeometriaFactory-Api/03-UX-UI-DX/` | 18 | 08-09 (11), 08-09-c (3), 08-10 (4) |
| `…/GeometriaFactory-Api/05-Arquitectura-Tecnica/` | 6 | 09-13 (2), 09-14 (4) |
| `…/GeometriaFactory-Api/06-Backlog-Tecnico/**` | 119 | 08-25 (116), 09-12 (1), 09-13 (2) |
| `…/GeometriaFactory-Api/07-Plan-Sprint/` | 6 | 08-25, 09-12, 09-13 (2), 09-14, 09-15 |
| `…/GeometriaFactory-Api/08-Calidad-Y-Pruebas/` | 1 | 09-14 |
| `…/GeometriaFactory-Api/09-Devops/` | 9 | 08-24 (4), 09-13 (3), 09-14 (1), 09-15 (1) |
| `…/GeometriaFactory-Web/02-Especificacion-Funcional/**` | 11 | 08-09 (11) |
| `…/GeometriaFactory-Web/03-UX-UI-DX/` | 16 | 08-09 (16) |
| `…/GeometriaFactory-Web/05-Arquitectura-Tecnica/` | 3 | 09-13 (2), 09-14 (1) |
| `…/GeometriaFactory-Web/06-Backlog-Tecnico/**` | 33 | 08-25 (32), 09-13 (1) |
| `…/GeometriaFactory-Web/07-Plan-Sprint/` y `08-Calidad-Y-Pruebas/` | 2 | 08-25 (1), 08-09 (1) |
| `…/GeometriaFactory-Web/09-Devops/` | 7 | 08-24 (4), 09-13 (2), 09-14 (1) |

`…` = `SDD/Docs/Unidades-Entrega`. Total de la tabla: 680.

### §7.4 Qué produjo cada carpeta (sólo lo que una fuente del dominio declara)

| Carpeta | Evento | Cita |
|---|---|---|
| `SDD/Docs/_legacy/2026-08-15-migracion-8.2/` | 6.0 → 8.x: categorías de `GeometriaFactory-Contracts` (86 documentos + `README.md`) | `SDD/Docs/Producto/Adrs/ADR-14001-Archivado-Central-De-La-Migracion.md#L28-L28` `SDD/Docs/Audit/Informe-Migracion-6.0-a-8.6.md#L371-L371` |
| `SDD/Docs/_legacy/2026-08-16-consolidacion-8.5/` | Consolidación 8.5: 32 casos de uso absorbidos de la Api + `README.md` | `SDD/Docs/Producto/Adrs/ADR-14001-Archivado-Central-De-La-Migracion.md#L29-L29` `SDD/Docs/Audit/Informe-Migracion-6.0-a-8.6.md#L370-L370` |
| `SDD/Docs/_legacy/2026-08-16-consolidacion-m10/` | M-10: documentos absorbidos (Api y Web); 138 archivos (137 + `README.md`). Lo declaran su propio `README.md` (motivo: `Migracion-M10-Consolidacion-Fusion.md` 1.0) y la reanudación del 2026-08-16, que la nombra entre los «tres archivos de migración» (→ 16); ADR-14001 no la enumera (ver 17 §9) | `SDD/Docs/_legacy/2026-08-16-consolidacion-m10/README.md#L1-L6` `SDD/Docs/Audit/Estado-Del-Destino-2026-08-16.md#L88-L90` |
| `SDD/Intake/_legacy/2026-08-16/` | Intake 1.34 y manifiesto 1.4 | `SDD/Docs/Producto/Adrs/ADR-14001-Archivado-Central-De-La-Migracion.md#L30-L30` |
| `SDD/Intake/_legacy/2026-08-17/` (1 de 5) | Manifiesto 3.0, archivado en la 9.9 → 9.10; los otros cuatro (intake 2.2, manifiesto 2.2, 2.3 y 3.1) sin evento declarado | `SDD/Docs/Audit/Informe-Migracion-9.9-a-9.10.md#L71-L71` |
| `…/_legacy/2026-09-13/` (24 de los 40) | Aplicación `c14bf3b` de EXP-0001 | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L96-L96` |
| `…/_legacy/2026-09-13/` (3 más) | EXP-0001: `Roadmap-Producto-v1.12` y `Mini-Plan-v3.4` (OK de la fase `k`, act. 002) y el manifiesto `-v7.0` (M5, act. 013) | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/actuaciones/002-testimonio-ok-fase-k.md#L32-L33` `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/actuaciones/013-resolucion-final.md#L26-L26` |
| `SDD/Intake/_legacy/2026-11-03/` | Intake 5.1 antes de la 5.2 (entra F-27, EXP-0002); la fila del control de cambios fecha la 5.2 y el snapshot se asocia por nombre | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1964-L1964` |

Las demás fechas (08-08 a 08-10, 08-18, 08-19, 08-23, 08-24, 08-25, 09-12, 09-14, 09-15), 4 de los 5 de `Intake/_legacy/2026-08-17/` y 13 de los 40 de 09-13 no tienen evento declarado en las fuentes de este dominio: ver 17 §9.

---

## §8 Cómo ubicar algo rápido

| Busco… | Ir a |
|---|---|
| En qué versión SDD está el corpus | manifiesto §1.1 (13.16, 7.1): ver 17 §1 |
| Por qué un documento tiene un snapshot `-vX.Y` | ver 17 §7.2 por fecha; contenido de la versión vigente → 01 |
| Dónde fue a parar una referencia rota tras 6.0 → 8.x | JSON de ver 17 §3 (campos `anterior` / `nuevo`; en los registros 8.1, `enlace_viejo` / `destino_nuevo` y `viejo` / `nuevo`) |
| Qué aprobó el PO en la migración a 13.16 | EXP-0001 act. 011: ver 17 §5.1 |
| Qué queda abierto de la octava migración | lote F (`DD-8`) y `M6-31`: ver 17 §5.2; pendientes → 03 |
| Estado de un expediente | ver 17 §4; detalle 0002/0004 → 20, 0003 → 21 |
| Mesa `Mesa-2026-09-13.md`, cierres e inventarios de `Audit/` | → 16 |

---

## §9 Divergencias y no verificable

| Tipo | Hallazgo | Cita |
|---|---|---|
| obsoleto (por diseño) | Las cabeceras de cuatro planes siguen en «Propuesto», «esperando aprobación» o «Detención obligatoria» aunque sus migraciones cerraron; `Audit/` es registro fechado y no se reescribe | `SDD/Docs/Audit/Plan-Migracion-8.6-a-8.11.md#L6-L6` `SDD/Docs/Audit/Plan-Migracion-8.11-a-9.9.md#L6-L6` `SDD/Docs/Audit/Plan-Migracion-9.12-a-10.0.md#L7-L7` `SDD/Docs/Audit/Plan-Migracion-10.0-a-13.3.md#L8-L8` |
| contradicción interna | La carátula de EXP-0002 dice «en trámite (actuación 010)» y que falta la corrida de 30 casos con el prompt v2, pero el índice lista las actuaciones 011–013 y §4 da GEO-04 por hecha | `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L7-L7` `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L42-L44` `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L78-L80` |
| contradicción interna | La carátula de EXP-0004 dice «actuaciones 001 a 004» y el índice lista 001–006 | `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L7-L7` `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L22-L27` |
| obsoleto | EXP-0005 dice «construido en `feat/0005-dialogo-destinos-con-accion`», pero el expediente y el código que declara están en `main` 9cc8e3a | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/README.md#L7-L7` `src/GeometriaFactory.Application/Concepts/DestinationCatalog.cs#L47-L52` |
| hueco | La carátula de EXP-0003 no tiene campo Estado ni índice foliado: remite a `ls actuaciones/` y al pase del último folio | `SDD/Expedientes/0003-DocsAsCode/README.md#L3-L12` |
| hueco | ADR-14001 (apartamiento del archivado central) enumera tres carpetas centrales; la cuarta, `SDD/Docs/_legacy/2026-08-16-consolidacion-m10/` (138 archivos), no figura en él ni por nombre en `Migracion-M10-Consolidacion-Fusion.md`, aunque la reanudación del 2026-08-16 la cuenta entre los «tres archivos de migración» | `SDD/Docs/Producto/Adrs/ADR-14001-Archivado-Central-De-La-Migracion.md#L13-L30` `SDD/Docs/Audit/Migracion-M10-Consolidacion-Fusion.md#L197-L206` `SDD/Docs/Audit/Estado-Del-Destino-2026-08-16.md#L88-L90` |
| hueco | `HM-03`: la política de archivado por unidad de trabajo no está escrita en ninguna norma; el informe la asigna al framework, fuera de este repositorio | `SDD/Docs/Audit/Plan-Migracion-10.0-a-13.3.md#L240-L240` `SDD/Docs/Audit/Informe-Migracion-10.0-a-13.3.md#L188-L188` |
| hueco | `P-01`..`P-04`, `P-06`, `P-08` y `aplicar-propuestas.sh` de EXP-0001 no tienen SHA-256 en el índice de evidencia (sí `E-016` y `P-06b`) | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L46-L79` |
| no verificado | La cifra «442 de artefacto en M8» no se reproduce sumando los registros M8 (71 + 315 + 15 + 40 = 441; 444 con los 3 de lectura); no se buscó la conciliación | `SDD/Docs/Audit/Informe-Migracion-6.0-a-8.6.md#L417-L419` |
| no verificado | La cifra «927 en la consolidación» no se reproduce con los registros M-10 (reconectados 939; 965 con los 26 renombres); puede medir otra cosa | `SDD/Docs/Audit/Informe-Migracion-6.0-a-8.6.md#L418-L419` |
| no verificado | Las versiones de `Master-Prompt-Migracion.md`, `Migracion-Rules.md` y del conjunto `_legacy/<versión>/` del framework citadas en planes e informes viven en IA.SDD, fuera de este repositorio | `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L22-L22` |
| no verificado | Qué evento produjo las carpetas `_legacy/` de 08-08 a 08-10, 08-18, 08-19, 08-23, 08-24, 08-25, 09-12, 09-14 y 09-15, 4 de los 5 archivos de `Intake/_legacy/2026-08-17/` y 13 de los 40 de 09-13 (27 los declara EXP-0001): ninguna fuente del dominio lo declara (no se recorrió el historial git) | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L96-L96` |
| contradicción interna | La propuesta de deduplicación lista 26 pares (Api) y la consolidación 8.5 que la reemplaza dice que «listaba 25 pares» | `SDD/Docs/Audit/Migracion-8.1-Deduplicacion-Propuesta.md#L26-L28` `SDD/Docs/Audit/Migracion-8.5-Consolidacion-Decidida.md#L8-L8` |
| contradicción interna | La carátula de EXP-0001 resume la act. 010 como «lote de cuatro puntos», pero el folio presenta cinco (A a E) y la 011 responde A y B y deja C–E por default | `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L39-L39` `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/actuaciones/010-resolucion-lote-al-product-owner.md#L20-L20` `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/actuaciones/010-resolucion-lote-al-product-owner.md#L63-L63` |
| corregido en otro registro | El motivo «absorbido por la consolidación» de los 4 sin reconectar del registro de etiquetas 8.11 es falso según el cierre de `N-05` (los cuatro existían renumerados); el JSON no se reescribió | `SDD/Docs/Audit/Migracion-8.11-Registro-Reconexion-Etiquetas.json#L14-L29` `SDD/Docs/Audit/Cierre-N05-Registro-Reconexion.json#L5-L5` |

---

## §10 Fuentes

- `SDD/Docs/Audit/Plan-Migracion-*.md`
- `SDD/Docs/Audit/Informe-Migracion-*.md`
- `SDD/Docs/Audit/Migracion-*.md`
- `SDD/Docs/Audit/Migracion-*.json`
- `SDD/Expedientes/*/README.md`
- `SDD/Expedientes/0001-Migracion-Normativa-A-13.16/**`
- `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/**`
- `SDD/**/_legacy/**` (contado y ubicado, contenido no indexado)
- De apoyo, fuera del dominio: `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md`, `SDD/Docs/Producto/Adrs/ADR-14001-Archivado-Central-De-La-Migracion.md`, `src/GeometriaFactory.Application/Concepts/DestinationCatalog.cs`, `src/GeometriaFactory.Application/Concepts/AskConceptUseCase.cs`, `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor`; de → 16, sólo para fechar eventos: `SDD/Docs/Audit/Estado-Del-Destino-2026-08-16.md`, `SDD/Docs/Audit/Estado-Del-Destino-2026-08-27.md`, `SDD/Docs/Audit/Cierre-N05-Registro-Reconexion.json`
