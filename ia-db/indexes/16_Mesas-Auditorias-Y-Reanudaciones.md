# 16 · Mesas de expertos, auditorías de producto y reanudaciones

> **Propósito:** ubicar cada instrumento de evaluación que el producto corrió sobre sí mismo —mesas de expertos, informes de estado de las reanudaciones, auditorías por ronda, evidencias de corrida, inventarios, mediciones y observaciones del proceso— con su fecha, su alcance, lo que encontró y cómo terminó.
> **Fuente primaria:** `SDD/Docs/Audit/` (84 archivos vivos de este dominio; `SDD/Docs/Audit/_legacy/` no se indexa).
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** planes, informes y registros JSON de las migraciones normativas, el expediente 0001 y el archivo `_legacy/` (→ 17); la lista viva de pendientes y la fase `k` como backlog (→ 03); el contenido de las ADR que estas instancias propusieron (→ 15); puertas `PT-xx`/`QG-xx` como pruebas (→ 11); cabeceras de seguridad y sesión (→ 08); front y mesas de UX/UI (→ 09); samples (→ 13); `AGENTS.md` (→ 18). Aquí sólo se dice **qué instancia** lo decidió y **dónde** consta.

Entre 5f07b12 (ia-db 4.0) y 9cc8e3a no cambió ningún archivo de este dominio; el último commit sobre la carpeta es `f68ae34` (2026-09-15, mesa delegada). Esta versión re-verifica la 4.0 contra el árbol y corrige lo que no se sostenía (ver 16 §11).

---

## §1 Mapa rápido

| Familia | Patrón (en `SDD/Docs/Audit/`) | Vivos | Qué es | ¿Emite veredicto? |
|---|---|---:|---|---|
| Mesa de evaluación / de expertos | `Mesa-AAAA-MM-DD[-B\|-C\|-ciclo-2].md` | 12 | Panel + refutador + jurado de cinco; mira lo existente y emite **plan** | No (por hallazgo: PROCEDE / NO_PROCEDE / ESCALAR) |
| Informe de estado de reanudación | `Estado-Del-Destino-AAAA-MM-DD.md` | 7 | Fase R3 del orquestador de reanudación: seis dimensiones, divergencias, salida elegida | No |
| Auditoría por ronda | `<Fase>-…-rN.md` (A, B, B2, C, D, E, F, F26, G, H, I, Coherencia) | 35 | Auditor sobre una tanda: APROBADO / RECHAZADO | Sí |
| Evidencia de corrida de fase `k` | `Apertura-Fase-k-…`, `DoR-Tramo-k-…`, `BT-00027-Cierre-…` | 3 | Verificación con comando y salida | Estado `Aprobado` |
| Pendientes y decisiones del PO | `Plan-Cierre-…`, `Clasificacion-Pendientes-A1`, `A3-…`, `D1-…`, `Fase-i-…`, `Decisiones-Y-Frases-Retiradas` | 6 | Reparto de pendientes, lotes de decisión, registro operativo | No |
| Inventarios y mediciones | `Inventario-*`, `Medicion-*`, `Evaluacion-Del-Codigo-…` | 7 | Recuento antes de editar; medidas con instrumento | No |
| Planes, cierres, reportes, análisis | `Plan-Mejora-…`, `Plan-Conversion-…`, `Cierre-De-Hallazgos-…`, `Cierre-N05-…json`, `Analisis-…`, `Reporte-*` | 8 | Insumo de decisión o registro de experiencia | No |
| Observación del proceso | `Observacion-*.md` | 6 | Defecto de **cómo** se trabajó, no de lo producido | No |

Total: 12 + 7 + 35 + 3 + 6 + 7 + 8 + 6 = 84, igual al inventario del dominio. `Reporte-Primera-Aplicacion-Del-Instrumento.md` se cuenta en reportes y se lee junto a las observaciones (ver 16 §9).

### §1.1 Vocabulario del método

| Término | Significado | Fuente |
|---|---|---|
| Mesa vs audit | «La mesa mira lo que ya existía y emite un plan; el audit mira lo que se acaba de producir y emite un veredicto» | `SDD/Docs/Audit/Mesa-2026-08-27.md#L15-L26` |
| Clase del ancla `E1`–`E4`, `C` | Fuerza de la evidencia de un hallazgo; niveles `P0`–`P3` reusados de `Master-Prompt.md` §10 | `SDD/Docs/Audit/Mesa-2026-08-27.md#L20-L22` |
| Severidad `S1`–`S4` + confianza | Escala del marco del PO adoptada por la mesa del 08-29 | `SDD/Docs/Audit/Mesa-2026-08-29.md#L15-L36` |
| Salvaguarda de homogeneidad | 5-0 en más del 80 % de los ítems vuelve sospechoso al ciclo | `SDD/Docs/Audit/Mesa-2026-08-27.md#L205-L207`, `SDD/Docs/Audit/Mesa-2026-08-31-B.md#L313-L315` |
| Compuerta de capa de origen | Ningún parche corrige aguas abajo un defecto nacido aguas arriba | `SDD/Docs/Audit/Mesa-2026-08-27.md#L213-L214`, `SDD/Docs/Audit/Mesa-2026-08-27.md#L229-L236` |
| Prefijo de familia del ciclo | Cada mesa acuña un prefijo libre verificado sin colisión en `Audit/` (`MI`, `RS`, `RT`, `MN`, `RN8`, `RN9`, `RN10`) | `SDD/Docs/Audit/Mesa-2026-08-31-B.md#L8-L8`, `SDD/Docs/Audit/Mesa-2026-09-13-ciclo-2.md#L9-L9` |
| Salidas A–E de reanudación | A reparar · B migrar · C seguir en la versión declarada · D continuar la construcción · E retomar migración a medias | `SDD/Docs/Audit/Estado-Del-Destino-2026-09-12.md#L253-L265` |
| Convocatoria fuera de orquestador | `Mesa-Rules.md` §0.0: hay corpus, el estado está leído y hay decisión de alcance | `SDD/Docs/Audit/Mesa-2026-09-01-C.md#L3-L8` |

---

## §2 Las mesas, una por una

### §2.1 Tabla resumen

| Fecha | Registro | Versión | Convocatoria | Instrumento | Prefijo | Resultado | Cita |
|---|---|---|---|---|---|---|---|
| 2026-08-27 | `Mesa-2026-08-27.md` | 1.1 | Reanudación 1.10, R1.5 (5.ª) | `Mesa-Rules.md` 1.0 | `H-` | 9 hallazgos, 7 proceden, 6 parches, 4 escaladas | `SDD/Docs/Audit/Mesa-2026-08-27.md#L5-L11`, `SDD/Docs/Audit/Mesa-2026-08-27.md#L183-L196`, `SDD/Docs/Audit/Mesa-2026-08-27.md#L254-L258` |
| 2026-08-29 | `Mesa-2026-08-29.md` | 1.2 | Marco del PO `Mesa-Evaluadora.md` | §1–§9 del marco, 2 de 3 ciclos | `H-`, `ESC-` | Instrumento de cobertura roto; `ESC-001` sin objeto | `SDD/Docs/Audit/Mesa-2026-08-29.md#L5-L11`, `SDD/Docs/Audit/Mesa-2026-08-29.md#L222-L240` |
| 2026-08-31 | `Mesa-2026-08-31.md` | 3.0 | PO, sobre lo abierto, «agresividad» | `Mesa-Rules.md` 1.0 (SDD 13.8) | `M-` | 6 hallazgos, 0 P0; plan de 4 unidades ejecutado | `SDD/Docs/Audit/Mesa-2026-08-31.md#L5-L12` |
| 2026-08-31 | `Mesa-2026-08-31-B.md` | 1.1 | Segunda del día | `Mesa-Rules.md` 1.1 | `MI-` | 12 PROCEDE, 2 P0; plan de 15 unidades | `SDD/Docs/Audit/Mesa-2026-08-31-B.md#L5-L9`, `SDD/Docs/Audit/Mesa-2026-08-31-B.md#L13-L36` |
| 2026-09-01 | `Mesa-2026-09-01-C.md` | 1.0 | PO, «el botón que no hacía nada» | §0.0, fuera de orquestador | `H-`, `A-`, `AB-` | Claves de protección efímeras (cierto); `X-10` descartado | `SDD/Docs/Audit/Mesa-2026-09-01-C.md#L1-L8`, `SDD/Docs/Audit/Mesa-2026-09-01-C.md#L141-L153`, `SDD/Docs/Audit/Mesa-2026-09-01-C.md#L224-L232` |
| 2026-09-02 | `Mesa-2026-09-02.md` | 1.0 | PO, «el socket» | §0.0 | `V-`, `A-` | El anfitrión no ofrece WebSocket; ventana muerta no eliminable | `SDD/Docs/Audit/Mesa-2026-09-02.md#L1-L8`, `SDD/Docs/Audit/Mesa-2026-09-02.md#L74-L99`, `SDD/Docs/Audit/Mesa-2026-09-02.md#L131-L133` |
| 2026-09-12 | `Mesa-2026-09-12.md` | 1.2 | Reanudación 7, R1.5 | `Mesa-Rules.md` | `RS-` | 6 parches aplicados; escaladas `E-02`, `E-04`, `E-05` | `SDD/Docs/Audit/Mesa-2026-09-12.md#L5-L9`, `SDD/Docs/Audit/Mesa-2026-09-12.md#L162-L171`, `SDD/Docs/Audit/Mesa-2026-09-12.md#L191-L198` |
| 2026-09-12 | `Mesa-2026-09-12-ciclo-2.md` | 1.1 | Directa, respuestas a `E-02`/`E-04` | §0.0 | `RT-` (sin hallazgos) | Plan de 10 ítems → fila `k` | `SDD/Docs/Audit/Mesa-2026-09-12-ciclo-2.md#L5-L14` |
| 2026-09-13 | `Mesa-2026-09-13.md` | 1.3 | `Master-Prompt-Migracion.md` 2.10 M1 | `Mesa-Rules.md` | `MN-` | 30 filas de jurado (16 en 5-0, 53 %), 7 propuestas, deuda `DD-1..DD-9` | `SDD/Docs/Audit/Mesa-2026-09-13.md#L5-L11`, `SDD/Docs/Audit/Mesa-2026-09-13.md#L136-L138`, `SDD/Docs/Audit/Mesa-2026-09-13.md#L198-L210` |
| 2026-09-13 | `Mesa-2026-09-13-ciclo-2.md` | 1.1 | Reanudación 8, R1.5 | `Mesa-Rules.md` 1.4 | `RN8-` | `C-01..C-14` + `RN8-REF-01/02`; escalada `E-1` | `SDD/Docs/Audit/Mesa-2026-09-13-ciclo-2.md#L5-L13`, `SDD/Docs/Audit/Mesa-2026-09-13-ciclo-2.md#L103-L124`, `SDD/Docs/Audit/Mesa-2026-09-13-ciclo-2.md#L169-L198` |
| 2026-09-14 | `Mesa-2026-09-14.md` | 1.4 | Expertos **a pedido** del PO | `Knowledge-Mesa-De-Expertos-A-Pedido.md` 1.1 + `Mesa-Rules.md` 1.4 | `RN9-` | 26 ítems consolidados (`R-01..R-24`, `RN9-REF-01`, `X-3`), 25 procedentes, 19/26 unánimes (73 %); plan en 4 lotes | `SDD/Docs/Audit/Mesa-2026-09-14.md#L5-L13`, `SDD/Docs/Audit/Mesa-2026-09-14.md#L128-L162`, `SDD/Docs/Audit/Mesa-2026-09-14.md#L298-L300` |
| 2026-09-15 | `Mesa-2026-09-15.md` | 1.0 | Mesa **delegada** por el PO | ídem | `RN10-` | 6 decisiones `D-1..D-6`, todas 5-0, aplicadas | `SDD/Docs/Audit/Mesa-2026-09-15.md#L5-L13`, `SDD/Docs/Audit/Mesa-2026-09-15.md#L93-L100` |

Fuera de `Audit/`: la segunda mesa de UX/UI (2026-09-03) deja rastro en `changelog.md#L1003-L1007`, que remite el informe a `Lab-Geometria.Documentacion`; sus informes no están en este repo (→ 09).

### §2.2 Mesa 2026-08-27 — primera mesa del destino y del método

Fuente: `SDD/Docs/Audit/Mesa-2026-08-27.md#L183-L207` (veredictos) y `SDD/Docs/Audit/Mesa-2026-08-27.md#L211-L223` (parches).

| Hallazgo | Ancla / nivel | Veredicto | Parche |
|---|---|---|---|
| `H-01` tres filas «Cerrado» con el generador del inventario adentro | E2 / P1 | PROCEDE 5-0 | `P-01`: «Cerrado en parte» en las dos `Pipeline-CI-CD.md` |
| `H-02` `-Web` `06` `PA-05` VENCIDO sobre punto cerrado | E2 / P1 | PROCEDE 5-0 | `P-02` |
| `H-03` evidencia con identificador equivocado (`ADR-10002` → `ADR-00002`) | E2 / P2 | PROCEDE 5-0 | `P-03` |
| `H-04` manifiesto e intake declaran plantillas distintas | E2 / P2 | PROCEDE 4-1 | `P-04` |
| `H-05` tres filas vencidas por un evento que no podía cerrarlas | E4 / P1 | PROCEDE 5-0 | `P-06`: evento reasignado a la fase `i` |
| `H-06` cita de versión del roadmap vieja | E2 / P3 | PROCEDE 5-0 | `P-05` (en `Medicion-PT-05.md`) |
| `H-07` recuento de diferidos: seis documentos, eran ocho | E1 / P2 | PROCEDE 5-0 | se corrige en el informe de estado |
| `H-08` 456 citas de versión en cabeceras de trazabilidad | E1 / — | NO PROCEDE 4-1 | deuda declarada (§8) |
| `H-09` seis candidatos a enlace roto | — | NO PROCEDE 5-0 | ninguno era enlace |

- Jurado 5-0 en 7 de 9 (78 %), bajo el umbral de homogeneidad: `SDD/Docs/Audit/Mesa-2026-08-27.md#L205-L207`.
- El primer diseño de `P-06` (retirar filas con `ADR-14004`) lo rechazó la compuerta de capa de origen: `SDD/Docs/Audit/Mesa-2026-08-27.md#L229-L236`.
- Deuda `H-08` con evento «fase M4 de la próxima migración»: `SDD/Docs/Audit/Mesa-2026-08-27.md#L240-L252`.
- Escaladas: `E-01` regla de etiquetas (default), `E-02` herramienta de versión `D7` (opción c, 2026-08-30), `E-03` umbrales de `-Web` (b), `E-04` once ítems sin evento (a): `SDD/Docs/Audit/Mesa-2026-08-27.md#L254-L352`.

### §2.3 Mesa 2026-08-29 — el instrumento de cobertura

Fuente: `SDD/Docs/Audit/Mesa-2026-08-29.md`. Supera a la 08-27 «en el instrumento y no en su contenido» (`SDD/Docs/Audit/Mesa-2026-08-29.md#L11-L11`).

| Id | Hallazgo | Resultado | Cita |
|---|---|---|---|
| `H-01` | `tools/informe-cobertura.cs` sumaba informes en vez de unirlos | PROCEDE 5-0, parche `P-01` | `SDD/Docs/Audit/Mesa-2026-08-29.md#L121-L121`, `SDD/Docs/Audit/Mesa-2026-08-29.md#L139-L139` |
| `H-02` | 40 historias `US-08xxx` citadas por los 8 `CU-08xxx` como «a generar en 06» y nunca acuñadas (p. ej. `US-08001` vive como `US-10003`) | PROCEDE 5-0 | `SDD/Docs/Audit/Mesa-2026-08-29.md#L122-L122` |
| `H-03` | `QG`, `CV`, `PT` acuñadas sin prefijo, forma ni ámbito | PROCEDE 4-1 (ADR `Propuesto`) | `SDD/Docs/Audit/Mesa-2026-08-29.md#L123-L123`, `SDD/Docs/Audit/Mesa-2026-08-29.md#L141-L141` |
| `H-04` | Cobertura de `Domain` 77,7 % | ESCALAR → `ESC-001` | `SDD/Docs/Audit/Mesa-2026-08-29.md#L124-L124`, `SDD/Docs/Audit/Mesa-2026-08-29.md#L142-L142` |

- Desenlace de `ESC-001` (opción A): la unión por ruta cruda daba 77,7 %/69,1 %; por **ruta resuelta**, 96,0 % líneas / 86,9 % ramas → la escalada no tenía objeto: `SDD/Docs/Audit/Mesa-2026-08-29.md#L222-L240`.
- Ciclo 2 (§10): `H-05` `ADR-14005` asigna a `PT` un ámbito que no le corresponde (aplicar); `H-06` 289 citas ambiguas de `QG`/`CV` (NO_APLICAR, deuda a la fase J; salen de 2141 citas, 1005 sin `PT`, menos 546 y 170 desambiguadas: `SDD/Docs/Audit/Mesa-2026-08-29.md#L360-L367`); elevado como reporte `19` al framework: `SDD/Docs/Audit/Mesa-2026-08-29.md#L400-L425`.
- Constancia: cuatro de los seis hallazgos de los dos ciclos son contra artefactos de la propia mesa: `SDD/Docs/Audit/Mesa-2026-08-29.md#L420-L423`.

### §2.4 Mesas 2026-08-31 (A y B) — «verifica condiciones, no efectos»

| Mesa | Hallazgos | Desenlace | Cita |
|---|---|---|---|
| A | `M-01..M-06` (2 P1, 3 P2, 1 P3), ninguna escalada | Plan de 4 unidades (§8 del README, barrido de ramas defensivas, apartamientos como ADR, índice vivo de hallazgos) ejecutado el mismo día | `SDD/Docs/Audit/Mesa-2026-08-31.md#L119-L155` |
| A, §8ter | Lo que se creía vs lo que era: seis abiertos → tres ya cerrados; dos códigos sin traducción → **quince**; apartamiento → ya estaba en ADR; 14 hallazgos → 13 filas | Las cuatro creencias de partida estaban mal | `SDD/Docs/Audit/Mesa-2026-08-31.md#L211-L224` |
| B | `MI-01..MI-12`, los 12 PROCEDE; `MI-01` y `MI-02` P0 5-0 | Plan de 15 unidades en `Plan-Mejora-Integral-2026-08-31.md` (ver 16 §8.2) | `SDD/Docs/Audit/Mesa-2026-08-31-B.md#L13-L36` |

Hallazgos de la mesa B (`SDD/Docs/Audit/Mesa-2026-08-31-B.md#L292-L315`):

| Id | Tema | Nivel | Reparto |
|---|---|---|---|
| `MI-01` | El respaldo, único mecanismo de vuelta atrás declarado, no existe en ningún árbol | P0 | 5-0 |
| `MI-02` | Bajo 768 px las tres listas no dibujan filas | P0 | 5-0 |
| `MI-03` | «El filtro no escala con el total» es falso: dos llamadas, la primera sin criterio | P1 | 4-1 |
| `MI-04` | `D4` (tamaño del cuerpo) anclado a una etapa cerrada | P1 | 4-1 |
| `MI-05` | El aparato de compuertas no es contrastable | P1 | 4-1 |
| `MI-06` | `ADR-10001`: 9 de 15 superficies no cruzan el circuito | P1 | 4-1 |
| `MI-07` | Cartel de reconexión imposible en 9 de 11 superficies | P1 | 4-1 |
| `MI-08` | Propagación de `D3`/`D8`: «la vigencia del acceso no tiene número» | P1 | 4-1 |
| `MI-09` | `/salud` es sello de arranque, no verificación | P1 | 5-0 |
| `MI-10` | Panel de Cuentas sin medir, con la misma mitigación inaplicable | P1 | 5-0 |
| `MI-11` | Tres de cuatro promesas de accesibilidad del listado sin implementar | P1 | 5-0 |
| `MI-12` | Esqueleto > 400 ms inconstruible bajo el modo de render | P1 | 4-1 |

Unanimidad 5 de 12 (42 %). Escaladas `E-05` (aprobar el plan), `E-06` (`I-8` en la puerta de `i`), `E-07` (frecuencia del respaldo, `PD-04`): `SDD/Docs/Audit/Mesa-2026-08-31-B.md#L606-L614`.

### §2.5 Mesas 2026-09-01-C y 2026-09-02 — el anfitrión real

| | `Mesa-2026-09-01-C.md` | `Mesa-2026-09-02.md` |
|---|---|---|
| Disparador | Defecto reportado tres veces y declarado cerrado dos (`SDD/Docs/Audit/Mesa-2026-09-01-C.md#L5-L8`) | Aviso de WebSocket en la consola (`SDD/Docs/Audit/Mesa-2026-09-02.md#L5-L8`) |
| Hallazgos | `H-1` claves de protección de datos efímeras: **cierto y grave**; `H-2` H-1 explica el botón: **plausible, no probado**; tras el despliegue #44 el botón funciona y H-2 queda «verosímil y sin refutar» (`SDD/Docs/Audit/Mesa-2026-09-01-C.md#L141-L185`) | `V-1` no se arregla desde el producto; `V-2` no causa el desenlace no aplicado; `V-3` sí causa la ventana muerta (0,9 s carga → 6,4 s respuesta) (`SDD/Docs/Audit/Mesa-2026-09-02.md#L74-L99`) |
| Acciones | `A-1` claves fuera de `wwwroot`, fallar al arrancar si no se puede; `A-2` estado en `/estado`; `A-3..A-5` banco como el anfitrión y sonda de circuito (`SDD/Docs/Audit/Mesa-2026-09-01-C.md#L187-L213`) | `A-1` precargar el circuito: **ejecutada sin resultado** (mediana 3,1 s antes y después); `A-2` declarar el límite del anfitrión (`SDD/Docs/Audit/Mesa-2026-09-02.md#L103-L134`) |
| Abierto / decisión | `AB-1..AB-4`; el PO descarta `X-10` (nombre público sobre 443) (`SDD/Docs/Audit/Mesa-2026-09-01-C.md#L215-L232`) | No forzar sondeo largo desde el cliente (`SDD/Docs/Audit/Mesa-2026-09-02.md#L138-L142`) |

### §2.6 Mesas 2026-09-12 (ciclo 1 y 2) — séptima reanudación

Base `5c95dab`; el antecedente de la sexta reanudación vive en la rama `archivo/reanudacion-6-2026-09-12`, no en `main` (`SDD/Docs/Audit/Mesa-2026-09-12.md#L7-L16`).

- **Ciclo 1:** seis parches `RS-P-01..06` **ya aplicados en la corrida** (intake §14/§9, roadmap fila `i`, changelog PR #186, `SDD/Docs/README.md` §7, `Medicion-PT-05.md`, workflow FTP a `workflow_dispatch`): `SDD/Docs/Audit/Mesa-2026-09-12.md#L162-L171`. `RS-OPE-04` (ADR de topología) a deuda: `SDD/Docs/Audit/Mesa-2026-09-12.md#L129-L129`. `D-01` (quién es el cliente externo) fue ítem diferido, cerrado el 2026-09-12 por `ADR-00009`: `SDD/Docs/Audit/Mesa-2026-09-12.md#L186-L186`.

| Escalada | Tema | Respuesta del PO | Cita |
|---|---|---|---|
| `E-02` | La API quedó públicamente alcanzable | B: «la API debe ser expuesta públicamente»; intake 4.3, roadmap 1.11 fila `k` | `SDD/Docs/Audit/Mesa-2026-09-12.md#L226-L235` |
| `E-04` | Qué evento dispara una etiqueta | Cada fusión a `main` con código; MinVer (`D-03`); convivencia un cuatrimestre (`D-02`) | `SDD/Docs/Audit/Mesa-2026-09-12.md#L237-L267` |
| `E-05` | Estado durable de front y backend | Front: riesgo aceptado (`RN-B7`); backend: respaldo del SQLite (`RN-B8`) | `SDD/Docs/Audit/Mesa-2026-09-12.md#L269-L299` |

- **Ciclo 2:** convierte las respuestas en un plan de **diez ítems** (§4) y un lote `D-01..D-03`: `SDD/Docs/Audit/Mesa-2026-09-12-ciclo-2.md#L110-L133`, desenlace en `SDD/Docs/Audit/Mesa-2026-09-12-ciclo-2.md#L140-L265`. El contrato `/v1/` → 06; la fase `k` → 03.

### §2.7 Mesa 2026-09-13 (M1 de la migración) y 2026-09-13-ciclo-2 (octava reanudación)

| | `Mesa-2026-09-13.md` | `Mesa-2026-09-13-ciclo-2.md` |
|---|---|---|
| Base | `b9675d8` (`SDD/Docs/Audit/Mesa-2026-09-13.md#L8-L8`) | `4fc2763`, merge del PR #207 (`SDD/Docs/Audit/Mesa-2026-09-13-ciclo-2.md#L8-L8`) |
| Objeto | Plan de migración 13.7 → 13.16 | `SDD/Docs/`, intake, manifiesto, changelog |
| Resultado | 30 filas de jurado, 16 en 5-0 (53 %, bajo el umbral del 80 %: `SDD/Docs/Audit/Mesa-2026-09-13.md#L138-L138`); dictámenes `D-1..D-6`; 7 propuestas (`P-01`–`P-04`, `P-06`, `P-06b`, `P-08`); deuda `DD-1..DD-9`; 0 escaladas (`SDD/Docs/Audit/Mesa-2026-09-13.md#L173-L252`) | `C-01..C-14` + `RN8-REF-01/02` (`SDD/Docs/Audit/Mesa-2026-09-13-ciclo-2.md#L103-L124`); parches `PR-01..PR-09` (`SDD/Docs/Audit/Mesa-2026-09-13-ciclo-2.md#L130-L146`); deuda `DD-R8-1..6` (`SDD/Docs/Audit/Mesa-2026-09-13-ciclo-2.md#L150-L163`) |
| Escalada | Ninguna (`SDD/Docs/Audit/Mesa-2026-09-13.md#L218-L220`) | `E-1` secuencialidad del roadmap tras cerrar `k` con `i` abierta → «(2) Reescribir §4» (`SDD/Docs/Audit/Mesa-2026-09-13-ciclo-2.md#L169-L198`) |
| Detalle | → 17 (expediente 0001, actuación 004) | Rama `reanudacion/8-2026-09-13-reparacion` (`SDD/Docs/Audit/Estado-Del-Destino-2026-09-13.md#L104-L104`) |

Temas de `C-01..C-14`: secuencialidad roadmap/`k`, README §7.2, siete referencias a `evidencia/` retirada, changelog sin #207, puerta `i` con siete criterios, qué corre en producción, recuentos de diferidos no reproducibles, README raíz y `SDD/README.md` desactualizados, `Vision-Producto.md` §9.2.

### §2.8 Mesa 2026-09-14 — expertos a pedido, «evaluar y entender»

Fuente: `SDD/Docs/Audit/Mesa-2026-09-14.md` 1.4. Base `5defb47`. Repo público: el detalle de tres ítems explotables (`R-03`, `R-05` con `REF-02`, `R-07`) se reservó hasta su corrección; desde la 1.3 están publicados `R-03` y `R-05` con `REF-02`, y `R-07` conserva la reserva en lo operativo (`SDD/Docs/Audit/Mesa-2026-09-14.md#L13-L13`). Ítems y votos: `SDD/Docs/Audit/Mesa-2026-09-14.md#L128-L162`; estado al cierre: `SDD/Docs/Audit/Mesa-2026-09-14.md#L211-L235`.

| Ítems | Tema | Estado al cierre (§6.1) |
|---|---|---|
| `R-01`, `R-15` | Runner propio expuesto a PR de forks; E2E atado al FTP retirado | Hecho, #209 |
| `R-02` | Partición de origen compartida detrás del front | Hecho, #216 (`Web ADR-10009`) |
| `R-03` | Cuota de intentos por cuenta no se liberaba con el reseteo | Hecho, #214 (`ADR-00011` 1.1) |
| `R-05` + `REF-02` | Acceso firmado seguía valiendo tras bloqueo o cambio de credencial | Hecho, #211, #212 (`ADR-00003` 1.1) |
| `R-06` | Sin cabeceras de seguridad | Del PO / decidido en la mesa 09-15 (`D-3`) |
| `R-07` (`E-1`) | Alta de cuentas | Mecanismo por dominio admitido, #220 (`Api ADR-00012`); no rige hasta que el PO declare el dominio |
| `R-08`, `R-18` | OpenAPI sin `securitySchemes`; `AGENTS.md` vencido | Hecho, #217, #218 |
| `R-09` | Restauración del SQLite nunca probada | Respaldos con `integrity_check` antes de cada despliegue |
| `R-10`, `R-16` | Criterio 5 de `i`; PT-05 sin umbral | #227; umbral del PO → mesa 09-15 |
| `R-11`, `R-24` | Puerta `c` roja; `g`/`h` verdes sin pruebas | Hecho, #221, #223, #226 |
| `R-12` | CI sin puertas ni cobertura | Hecho, #228 (`QG-06` 99,1 %) |
| `R-13`, `R-14` | Publicación dispersa; front sin versión | Hecho, #225, #222 |
| `R-17` | Fase `i` sin plan | Hecho, #231 (`Mini-Plan.md` 3.7 §3.6) |
| `R-19` | Informes de cierre `a`–`h` | `E-7` por default |
| `R-20..R-23` | `j…`, cercos, ADR desactualizadas, modelo lógico | Lote 3, por evento |
| `R-04` | Margen de topes por origen | Después de PT-05 |
| `RN9-REF-01` | Datos personales (Ley 25.326) | Aviso #229; intake → mesa 09-15 (`D-4`) |

- Dictamen §5: compila sin advertencias, 553/553 pruebas, `v1.1.2` en producción idéntico a `main`: `SDD/Docs/Audit/Mesa-2026-09-14.md#L167-L175`.
- Deuda `DD-R9-1..7`: `SDD/Docs/Audit/Mesa-2026-09-14.md#L241-L253`. Escaladas `E-1..E-7` en lote; `E-2`, `E-4`, `E-5`, `E-7` por default: `SDD/Docs/Audit/Mesa-2026-09-14.md#L257-L281`.

### §2.9 Mesa 2026-09-15 — delegada

Base `2c34070`; el PO pide «que elijan la mejor y más razonable y la apliquen» (`SDD/Docs/Audit/Mesa-2026-09-15.md#L8-L13`). Decisiones: `SDD/Docs/Audit/Mesa-2026-09-15.md#L25-L78`.

| Decisión | Alternativa elegida (5-0) | Aplicado en |
|---|---|---|
| `D-1` umbral PT-05 (`E-5`) | ≤ 5 s funciona · 5–10 s con reservas · > 10 s no funciona | `Medicion-PT-05.md` 1.5 §2, rótulo «DECISIÓN de mesa delegada» |
| `D-2` dominio del autorregistro | No declarar ninguno hasta confirmación del PO | Nada; deuda `DD-R10-1` |
| `D-3` cabeceras de seguridad | Middleware en el origen de cada pieza, HSTS corto, CSP con `nonce` diferida | `SecurityHeaders.cs` en Web y Api + `SecurityHeadersTests` (→ 08) |
| `D-4` datos personales | Finalidad, acceso, retención y supresión en el intake | intake 5.1 §10 |
| `D-5` etiqueta o `main` | Etiquetar el commit de `main` antes de desplegar | `Guia-Publicacion-Image-Docker.md` 1.5 §2.2; etiqueta `v1.2.0` |
| `D-6` constancia de dos corridas | Tres publicaciones del 2026-09-14 (`cc024c5`, `8d8c857`, `2c34070`) | `Mini-Plan.md` |

Fuera del alcance: visita a la facultad (criterios 3 y 4 de `i`) y ajustes de forks/runner (`SDD/Docs/Audit/Mesa-2026-09-15.md#L80-L84`). Deuda `DD-R10-1..3`: `SDD/Docs/Audit/Mesa-2026-09-15.md#L85-L91`. Estado actual de estos pendientes → 03.

---

## §3 Reanudaciones: los informes de estado del destino

Cada informe es la fase R3 del orquestador; no se actualiza, lo supera el siguiente (`SDD/Docs/Audit/Estado-Del-Destino-2026-08-17.md#L8-L11`).

| N.º | Fecha | Orquestador | Salto leído | Salida elegida | Cita |
|---|---|---|---|---|---|
| 1 | 2026-08-16 | `Master-Prompt-Reanudacion.md` 1.1 | 8.6 → 8.11 | **B** migrar (PO); `D-01` changelog tres etapas atrás | `SDD/Docs/Audit/Estado-Del-Destino-2026-08-16.md#L170-L178` |
| 2 | 2026-08-17 | 1.2 | 8.11 → 9.1 | **A** reparar `D-04..D-06` (PO), segunda pasada de R0 en §8 | `SDD/Docs/Audit/Estado-Del-Destino-2026-08-17.md#L203-L211` |
| 3 | 2026-08-18 | 1.7 | 9.12 → 9.19 | **A**, sólo `D-01`; `D-03` (cero etiquetas) y `D-04` (nueve vs diez casos) abiertas, del PO | `SDD/Docs/Audit/Estado-Del-Destino-2026-08-18.md#L46-L126` |
| 4 | 2026-08-23 | 1.9 | 10.0 → 13.3 | Compuerta detenida por entrega viva; **A** (`D-04`), luego **B** migrar tras PR #79 | `SDD/Docs/Audit/Estado-Del-Destino-2026-08-23.md#L29-L40`, `SDD/Docs/Audit/Estado-Del-Destino-2026-08-23.md#L227-L256` |
| 5 | 2026-08-27 | 1.10 (primera con R1.5 = mesa) | 13.3 → 13.7 | **A** con los seis parches de la mesa; tras PR #94, **C** (procedencia a 13.7) y **D** | `SDD/Docs/Audit/Estado-Del-Destino-2026-08-27.md#L197-L230` |
| 6 | 2026-09-12 | — (corrió bajo SDD 13.10) | — | Archivada en `archivo/reanudacion-6-2026-09-12`, fuera de `main` | `SDD/Docs/Audit/Estado-Del-Destino-2026-09-12.md#L16-L22` |
| 7 | 2026-09-12 | 1.13, `IA.SDD` 13.14, base `5c95dab` | 13.7 → 13.14 | **A** ya ejecutada, seguida de **C** y **D**; la eligió la corrida | `SDD/Docs/Audit/Estado-Del-Destino-2026-09-12.md#L4-L10`, `SDD/Docs/Audit/Estado-Del-Destino-2026-09-12.md#L263-L265` |
| 8 | 2026-09-13 | 1.14, SDD 13.18, base `4fc2763` | 13.16 → 13.18 | **A, después D** + `E-1` opción (2); T0 se detuvo por 57 borrados en `evidencia/` | `SDD/Docs/Audit/Estado-Del-Destino-2026-09-13.md#L4-L16`, `SDD/Docs/Audit/Estado-Del-Destino-2026-09-13.md#L93-L104` |

- Al cerrar la quinta: 118 filas de diferidos (9 vencidas, 86 cerradas, 12 vigentes, 11 sin evento) y 5399 enlaces con 0 rotos: `SDD/Docs/Audit/Estado-Del-Destino-2026-08-27.md#L219-L222`.
- Lo que la séptima no pudo verificar: `SDD/Docs/Audit/Estado-Del-Destino-2026-09-12.md#L317-L335`; la octava: `SDD/Docs/Audit/Estado-Del-Destino-2026-09-13.md#L118-L122`.

---

## §4 Auditorías por ronda

### §4.1 Tramo de especificación, fase por fase

| Fase / objeto | Ronda | Fecha | Dictamen | Cita |
|---|---|---|---|---|
| A, categorías 00–01 | r1 | 2026-08-08 | APROBADO CON OBSERVACIONES | `SDD/Docs/Audit/A-00-01-r1.md#L45-L45` |
| | r2 | 2026-08-08 | APROBADO CON OBSERVACIONES | `SDD/Docs/Audit/A-00-01-r2.md#L37-L37` |
| | r3 | 2026-08-09 | APROBADO CON OBSERVACIONES, ningún P0 | `SDD/Docs/Audit/A-00-01-r3.md#L258-L258` |
| B, `-Api` 02–03 | r1 | 2026-08-11 (tardía) | RECHAZADO | `SDD/Docs/Audit/B-02-03-GeometriaFactory-Api-r1.md#L424-L424` |
| | r2 | 2026-08-11 | APROBADO | `SDD/Docs/Audit/B-02-03-GeometriaFactory-Api-r2.md#L226-L226` |
| B, `-Application` | r1 / r2 | 2026-08-09 | RECHAZADO (un P0) → APROBADO CON OBSERVACIONES | `SDD/Docs/Audit/B-02-03-GeometriaFactory-Application-r1.md#L34-L34`, `SDD/Docs/Audit/B-02-03-GeometriaFactory-Application-r2.md#L36-L36` |
| B, `-Contracts` | r1 / r2 / r3 | 08-08 / 08-08 / 08-09 | APROBADO CON OBSERVACIONES las tres | `SDD/Docs/Audit/B-02-03-GeometriaFactory-Contracts-r1.md#L49-L49`, `SDD/Docs/Audit/B-02-03-GeometriaFactory-Contracts-r2.md#L41-L41`, `SDD/Docs/Audit/B-02-03-GeometriaFactory-Contracts-r3.md#L46-L46` |
| B, `-Domain` | r1 / r2 / r3 | 2026-08-09 | APROBADO CON OBSERVACIONES las tres | `SDD/Docs/Audit/B-02-03-GeometriaFactory-Domain-r1.md#L39-L39`, `SDD/Docs/Audit/B-02-03-GeometriaFactory-Domain-r2.md#L37-L37`, `SDD/Docs/Audit/B-02-03-GeometriaFactory-Domain-r3.md#L38-L38` |
| B, `-Infrastructure` | r1 / r2 | 2026-08-10 | RECHAZADO → APROBADO (tres P3) | `SDD/Docs/Audit/B-02-03-GeometriaFactory-Infrastructure-r1.md#L39-L39`, `SDD/Docs/Audit/B-02-03-GeometriaFactory-Infrastructure-r2.md#L40-L40` |
| B, `-Visor` | r1 / r2 | 2026-08-08 | APROBADO CON OBSERVACIONES → APROBADO (doce cerrados) | `SDD/Docs/Audit/B-02-03-GeometriaFactory-Visor-r1.md#L325-L325`, `SDD/Docs/Audit/B-02-03-GeometriaFactory-Visor-r2.md#L130-L130` |
| B, `-Web` | r1 | 2026-08-09 | APROBADO CON OBSERVACIONES; «la Fase B2 puede arrancar» | `SDD/Docs/Audit/B-02-03-GeometriaFactory-Web-r1.md#L35-L35` |
| B2, maqueta de Web | r1 | 2026-08-09 | RECHAZADO: 18 (1 P0, 8 P1, 4 P2, 5 P3); la matriz de sensado dice cubrir 211 identificadores | `SDD/Docs/Audit/B2-Maqueta-GeometriaFactory-Web-r1.md#L29-L31` |
| | r2 | 2026-08-11 (tardía) | APROBADO, levanta el rechazo | `SDD/Docs/Audit/B2-Maqueta-GeometriaFactory-Web-r2.md#L55-L55` |
| C, 05 Arquitectura | r1 / r2 | 2026-08-10 | RECHAZADO → APROBADO, con dos P3 nuevos | `SDD/Docs/Audit/C-05-Arquitectura-Siete-Proyectos-r1.md#L319-L319`, `SDD/Docs/Audit/C-05-Arquitectura-Siete-Proyectos-r2.md#L43-L45` |
| Coherencia del corpus | r1 / r2 | 2026-08-10 | Rechaza: 12 (2 P0, 4 P1, 4 P2, 2 P3) → APROBADO | `SDD/Docs/Audit/Coherencia-Corpus-r1.md#L38-L38`, `SDD/Docs/Audit/Coherencia-Corpus-r2.md#L219-L219` |
| D, 06–07 Backlog | r1 | 2026-08-11 | APROBADO (208 documentos) | `SDD/Docs/Audit/D-06-07-Backlog-Siete-Proyectos-r1.md#L48-L48` |
| E, 08 Calidad | r1 / r2 | 2026-08-11 | RECHAZADO → APROBADO (→ 11) | `SDD/Docs/Audit/E-08-Calidad-Siete-Proyectos-r1.md#L398-L398`, `SDD/Docs/Audit/E-08-Calidad-Siete-Proyectos-r2.md#L263-L263` |
| F, 09 DevOps | r1 | 2026-08-11 | APROBADO: cinco hallazgos, ninguno P0/P1 (→ 12) | `SDD/Docs/Audit/F-09-Devops-Siete-Proyectos-r1.md#L51-L51` |
| Propagación de F-26 | r1 | 2026-08-09 | RECHAZADO: 30 hallazgos (4 P0, 13 P1, 9 P2, 4 P3) | `SDD/Docs/Audit/F26-Propagacion-r1.md#L44-L44`, `SDD/Docs/Audit/F26-Propagacion-r2.md#L8-L8` |
| | r2 | 2026-08-10 | APROBADO, levanta el rechazo | `SDD/Docs/Audit/F26-Propagacion-r2.md#L168-L168` |
| G, 10 Examples | r1 / r2 | 2026-08-11 | RECHAZADO (P0: las carpetas de `/samples` no existían) → APROBADO con un P3 nuevo; las diecinueve carpetas existen y están versionadas | `SDD/Docs/Audit/G-10-Examples-Siete-Proyectos-r1.md#L355-L355`, `SDD/Docs/Audit/G-10-Examples-Siete-Proyectos-r2.md#L11-L11`, `SDD/Docs/Audit/G-10-Examples-Siete-Proyectos-r2.md#L17-L17` |
| H, final consolidada | r1 | 2026-08-11 | **APTO PARA HANDOFF**; cero P0 y cero P1 (dos P2, cuatro P3) | `SDD/Docs/Audit/H-Final-Consolidado-r1.md#L15-L15`, `SDD/Docs/Audit/H-Final-Consolidado-r1.md#L58-L58` |
| I, incrementos 1 y 2 de `Domain` | r1 | 2026-08-29 | APROBADO CON HALLAZGOS; auditor **no independiente** | `SDD/Docs/Audit/I-1-10-Examples-GeometriaFactory-Domain-r1.md#L11-L15`, `SDD/Docs/Audit/I-2-10-Examples-GeometriaFactory-Domain-r1.md#L11-L11` |

- `I-02` (P1): `Contrato-Agentes.md` no existe y bloquea `AGENTS.md`, sin cerrar desde el incremento 1: `SDD/Docs/Audit/I-2-10-Examples-GeometriaFactory-Domain-r1.md#L92-L92` (→ 18).
- La B de `-Api` se emitió tarde, después de las fases C, D, E, F, F26, G y H: `SDD/Docs/Audit/B-02-03-GeometriaFactory-Api-r1.md#L19-L21`; ver 16 §9.

---

## §5 Corridas de la fase `k` — 2026-09-12

| Documento | Base | Qué deja | Cita |
|---|---|---|---|
| `Apertura-Fase-k-2026-09-12.md` 1.1 | `9167e68` | `706db57` agrega la fila `k` (hecho estructural, `Rules-Backlog-Tecnico.md` §3.6); nueve `BT-00027..BT-00035` en `-Api`; ni Product-Backlog ni Web se reabren; autocorrección §11: las 35 `BT` a archivo individual | `SDD/Docs/Audit/Apertura-Fase-k-2026-09-12.md#L23-L101`, `SDD/Docs/Audit/Apertura-Fase-k-2026-09-12.md#L158-L170` |
| `DoR-Tramo-k-2026-09-12.md` 1.2 | `f2283a3` | Seis criterios de DoR por ficha: 8 `Ready`, `BT-00028` **Descartada** (la resolvió `ADR-00009`) | `SDD/Docs/Audit/DoR-Tramo-k-2026-09-12.md#L13-L35`, `SDD/Docs/Audit/DoR-Tramo-k-2026-09-12.md#L309-L320` |
| `BT-00027-Cierre-2026-09-12.md` 1.0 | `cfb11f7` | `ADR-00010` (`/v{MAJOR}/`) aceptada; `ADR-00008` superada en parte; dieciséis documentos reescritos; cinco verificaciones con comando | `SDD/Docs/Audit/BT-00027-Cierre-2026-09-12.md#L13-L20` |

El contenido de cada `BT` → 03; las ADR → 15.

---

## §6 Pendientes y decisiones del Product Owner (2026-08-20 → 2026-08-31)

| Documento | Fecha / estado | Qué dice | Cita |
|---|---|---|---|
| `Plan-Cierre-De-Pendientes.md` 1.0 | 08-20, plan | De 90 pendientes, como máximo 25 son del PO; el resto se cierra leyendo | `SDD/Docs/Audit/Plan-Cierre-De-Pendientes.md#L12-L21` |
| `Clasificacion-Pendientes-A1.md` 1.0 | 08-20, paso A1 | Reparte las 34 filas sin clasificar; corrige hacia abajo el «25 de 90» | `SDD/Docs/Audit/Clasificacion-Pendientes-A1.md#L12-L19` |
| `A3-Decisiones-Del-Product-Owner.md` 1.11 | 08-20, detención | 57 filas → ~20 cerrables leyendo, ~34 del PO agrupadas en **ocho decisiones** `D1..D8` | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L12-L23` |
| `D1-Confirmacion-De-Asunciones.md` 1.1 | 08-26, decidida | El PO confirma `A-2..A-5` salvo el caudal; 12 filas vencidas cerradas y gates `QG` pasan a bloqueantes | `SDD/Docs/Audit/D1-Confirmacion-De-Asunciones.md#L12-L24` |
| `Fase-i-Que-Contesta-Y-Que-No-2026-08-31.md` 1.0 | 08-31 | Diez asuntos atados a `i`: seis la necesitan, cuatro son decisiones del PO aparcadas | `SDD/Docs/Audit/Fase-i-Que-Contesta-Y-Que-No-2026-08-31.md#L12-L25` |
| `Decisiones-Y-Frases-Retiradas.md` 1.0 | 08-31, **vigente** | Registro operativo que lee `scripts/verify-propagacion.sh`, que falla si una frase **vigilada** revive | `SDD/Docs/Audit/Decisiones-Y-Frases-Retiradas.md#L5-L24` |

### §6.1 Las ocho decisiones de A3

| Id | Tema | Desenlace | Cita |
|---|---|---|---|
| `D1` | Confirmar los valores `[ASUNCIÓN]` | Confirmada 08-26 | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L79-L79` |
| `D2` | Unidad de estimación | Retirada 08-25 | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L93-L93` |
| `D3` | Vigencia del acceso firmado | Reformulada 08-26 | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L99-L99` |
| `D4` | Límite de tamaño del cuerpo | Decidida 08-20 | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L118-L118` |
| `D5` | Volumen de la comisión | Cerrada por incognoscible 08-20 | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L129-L129` |
| `D6` | Versión de plataforma del hosting | Retirada 08-31 | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L150-L150` |
| `D7` | Herramienta que calcula la versión | Diferida a la fase `i` (08-30); después, la respuesta a `E-04` de la mesa 09-12 fijó MinVer (`D-03` del ciclo 2) | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L170-L170`, `SDD/Docs/Audit/Mesa-2026-09-12.md#L258-L264` |
| `D8` | *Mutation score* en el pipeline | NO, 08-20 | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L195-L195` |

Los cuatro aparcados en `i` (frecuencia del respaldo, fecha de última modificación de la cuenta, sello de desenlace, alcance de tipos reconstruibles): `SDD/Docs/Audit/Fase-i-Que-Contesta-Y-Que-No-2026-08-31.md#L62-L133`.

Lo que `Decisiones-Y-Frases-Retiradas.md` midió (decisión tomada que siguió contradicha): `D1` → 35 filas «Condicionado»; `D3` → 7 apariciones; `D4` → 15; `D8` → 17; `PT-01.a` → 10 en 9 documentos (`SDD/Docs/Audit/Decisiones-Y-Frases-Retiradas.md#L18-L24`).

---

## §7 Inventarios y mediciones

| Documento | Fecha | Resultado | Cita |
|---|---|---|---|
| `Inventario-Renumerado-R-4-2026-08-29.md` 1.0 | 08-29 | `R-4` renumeró 507 ocurrencias; **278** `QG`/`CV` quedan con la forma vieja a propósito (no declaran bloque) | `SDD/Docs/Audit/Inventario-Renumerado-R-4-2026-08-29.md#L13-L25` |
| `Inventario-Renombre-F03-2026-08-31.md` 1.0 | 08-31 | 723 candidatas en 133 documentos; **722 no se tocan**, la población real era una | `SDD/Docs/Audit/Inventario-Renombre-F03-2026-08-31.md#L19-L30` |
| `Inventario-Marcas-A-Verificar-2026-08-31.md` 1.2 | 08-31 | 71 apariciones `[A VERIFICAR]`, **cinco incógnitas** `I-1..I-5` (el README decía ocho marcas y tres temas) | `SDD/Docs/Audit/Inventario-Marcas-A-Verificar-2026-08-31.md#L12-L30` |
| `Medicion-Volumen-De-Comision-2026-08-31.md` 1.1 | 08-31 | 1002 trabajos / 334 alumnos: p99 12,3 ms contra 500 ms; el servicio no es el límite | `SDD/Docs/Audit/Medicion-Volumen-De-Comision-2026-08-31.md#L12-L24` |
| `Medicion-Pintado-Del-Listado-2026-08-31.md` 1.1 | 08-31 | 1002 trabajos: primera pintura 1579 ms, documento 1,2 MB; a 300 ya cruza los 400 ms del wireframe | `SDD/Docs/Audit/Medicion-Pintado-Del-Listado-2026-08-31.md#L12-L25` |
| `Medicion-PT-05.md` 1.5 | sin fecha | **SIN MEDIR**: formulario de acceso desde la red de la facultad; umbral de 5 s por la mesa delegada; receta en §2.1 | `SDD/Docs/Audit/Medicion-PT-05.md#L1-L13`, `SDD/Docs/Audit/Medicion-PT-05.md#L44-L46` |
| `Evaluacion-Del-Codigo-2026-08-27.md` 1.0 | 08-27 | `src/` 166 archivos / 12 484 líneas; `tests/` 47 / 11 102; `visor/` 10 / 1 093; 311/311 pruebas (94 + 56 + 161) | `SDD/Docs/Audit/Evaluacion-Del-Codigo-2026-08-27.md#L24-L33` |

Las cifras de `Evaluacion-Del-Codigo` son de esa fecha y no del árbol actual (los totales vigentes → 04, 11). Frentes pendientes y tres hallazgos nuevos: `SDD/Docs/Audit/Evaluacion-Del-Codigo-2026-08-27.md#L41-L200`. `PT-05` como puerta → 11.

---

## §8 Planes, cierres, reportes y análisis

### §8.1 Cierres de hallazgos

| Documento | Qué deja | Cita |
|---|---|---|
| `Cierre-De-Hallazgos-Abiertos-2026-08-17.md` 1.0 | Diez hallazgos que quedaban de las migraciones: 3 cerrados con trabajo (`A-01`, `A-02`, `N-05`), 3 por verificación (`N-03`, `M-06`, `M-07`), 3 por declaración (`N-02`, `M-04`, `M-05`), 1 elevado (`A-06`) | `SDD/Docs/Audit/Cierre-De-Hallazgos-Abiertos-2026-08-17.md#L25-L36` |
| `Cierre-N05-Registro-Reconexion.json` | Registro máquina del cierre de `N-05`: corrige el motivo de un registro de migración y reconecta cuatro citas a documentos renumerados | `SDD/Docs/Audit/Cierre-N05-Registro-Reconexion.json#L1-L10` |
| `Plan-Conversion-Nomenclatura-Item-Diferido.md` 1.0 | 08-20: dos reparaciones posteriores a M6 sin reabrir la migración: `N-01` (la columna «Dónde se cierra» no es el campo «En qué evento se cierra») y `M-01` (exclusión del barrido sin enumerar) | `SDD/Docs/Audit/Plan-Conversion-Nomenclatura-Item-Diferido.md#L12-L29` |

### §8.2 Plan de mejora integral

`Plan-Mejora-Integral-2026-08-31.md` 1.0, entrega P4 de la mesa 08-31-B. Diagnóstico: «verifica sus condiciones y no verifica sus efectos»; las verificaciones corren en una sola dirección (`SDD/Docs/Audit/Plan-Mejora-Integral-2026-08-31.md#L29-L37`). Plan en tres frentes (A datos, B pieza pública, C aparato declarativo de la API) y orden definitivo (`SDD/Docs/Audit/Plan-Mejora-Integral-2026-08-31.md#L39-L180`); implicancias, exclusiones y cosas nuevas `N-1..N-4` (`SDD/Docs/Audit/Plan-Mejora-Integral-2026-08-31.md#L181-L256`); primera unidad `U-01` (`SDD/Docs/Audit/Plan-Mejora-Integral-2026-08-31.md#L258-L262`). Los hallazgos se renumeraron de `F-NN` a `MI-NN` para no chocar con la Fase F (`SDD/Docs/Audit/Plan-Mejora-Integral-2026-08-31.md#L16-L19`).

### §8.3 Análisis y reportes

| Documento | Fecha | Contenido | Cita |
|---|---|---|---|
| `Analisis-Refresco-Al-Restaurar-La-Ventana.md` 1.0 | 08-19 | Ningún cambio aplicado; premisa reconstruida y **no confirmada**; alternativas A–E; recomienda A + C, D acotada | `SDD/Docs/Audit/Analisis-Refresco-Al-Restaurar-La-Ventana.md#L13-L33`, `SDD/Docs/Audit/Analisis-Refresco-Al-Restaurar-La-Ventana.md#L144-L152` |
| `Reporte-Despliegue-Somee.md` 1.1 | 08-14 | Primer despliegue real del front a un hosting compartido gratuito; hallazgo principal: **no hay WebSockets en producción** y la medición de desarrollo no lo anticipaba; regla de secretos: nada de credenciales ni rutas de FTP | `SDD/Docs/Audit/Reporte-Despliegue-Somee.md#L1-L15`, `SDD/Docs/Audit/Reporte-Despliegue-Somee.md#L73-L84` |
| `Reporte-Hallazgos-De-Los-Samples-2026-08-30.md` 11.0 | 08-30 | Los dieciséis samples contra el producto real: 14 hallazgos, 12 cerrados, 2 retirados (`H-04`, `H-07`), cero vivos | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L16-L36` |
| `Reporte-Primera-Aplicacion-Del-Instrumento.md` 1.0 | 08-12 | Única aplicación del instrumento de corte (ver 16 §9); §5 declara lo que no prueba | `SDD/Docs/Audit/Reporte-Primera-Aplicacion-Del-Instrumento.md#L1-L13`, `SDD/Docs/Audit/Reporte-Primera-Aplicacion-Del-Instrumento.md#L82-L90` |

Los samples como código → 13.

---

## §9 Observaciones del proceso

Defectos de **cómo** trabajó el orquestador, casi siempre señalados por el PO.

| Observación | Versión / fecha | Estado | Qué registra | Cita |
|---|---|---|---|---|
| `Observacion-Ejecucion-De-La-Orquestacion.md` | 1.2 / 08-11 | Aprobado | No verificaba las entregas de los subagentes ni llevaba registro fase × proyecto × ronda; corrección en §6 | `SDD/Docs/Audit/Observacion-Ejecucion-De-La-Orquestacion.md#L14-L20`, `SDD/Docs/Audit/Observacion-Ejecucion-De-La-Orquestacion.md#L55-L57` |
| `Observacion-Ciclo-De-Correccion-Sin-Corte.md` | 1.2 / 08-11 | Aprobado | Intake 1.0 → 1.28 en cuatro días; ocho de 28 versiones sólo arreglaban la anterior; instrumento en §4 | `SDD/Docs/Audit/Observacion-Ciclo-De-Correccion-Sin-Corte.md#L20-L32`, `SDD/Docs/Audit/Observacion-Ciclo-De-Correccion-Sin-Corte.md#L88-L92` |
| `Reporte-Primera-Aplicacion-Del-Instrumento.md` | 1.0 / 08-12 | Aprobado | Efectos `O-1..O-5` de la única aplicación del instrumento anterior, en la pasada final sobre `Handoff-Checkout.md` | `SDD/Docs/Audit/Reporte-Primera-Aplicacion-Del-Instrumento.md#L43-L45`, `SDD/Docs/Audit/Reporte-Primera-Aplicacion-Del-Instrumento.md#L72-L81` |
| `Observacion-Desviacion-De-Nomenclatura.md` | 1.0 / 08-12 | Aprobado | Identificadores en castellano sin decisión; instrumento emitido: `Norma-De-Nomenclatura.md` 1.0 (→ 14) | `SDD/Docs/Audit/Observacion-Desviacion-De-Nomenclatura.md#L1-L13` |
| `Observacion-Sincronizacion-Escena-Arbol.md` | 2.0 / 08-16 | **Cerrada** por `ADR-08007` | La fachada del visor no tenía canal visor → anfitrión (`F-13`) (→ 10) | `SDD/Docs/Audit/Observacion-Sincronizacion-Escena-Arbol.md#L1-L12` |
| `Observacion-Alcance-Aguas-Arriba-De-ADR-08006.md` | 5.0 / 08-30 | Reabierta y vuelta a cerrar | `ADR-08006` alcanzaba cuatro afirmaciones, no tres; la cuarta apareció al correr los samples | `SDD/Docs/Audit/Observacion-Alcance-Aguas-Arriba-De-ADR-08006.md#L1-L12`, `SDD/Docs/Audit/Observacion-Alcance-Aguas-Arriba-De-ADR-08006.md#L29-L42` |
| `Observacion-Contradiccion-Plantilla-Intake-3.4.md` | 1.0 / 08-17 | **Elevada** al framework | La plantilla 3.4 se contradice (Parte C por unidad vs por proyecto); origen `A-06` | `SDD/Docs/Audit/Observacion-Contradiccion-Plantilla-Intake-3.4.md#L1-L30` |

---

## §10 Patrones que las instancias registran

| Patrón | Dónde se nombra |
|---|---|
| Confiar en la fuente declarativa sin abrirla | `SDD/Docs/Audit/Mesa-2026-08-31.md#L211-L224`; `SDD/Docs/Audit/Mesa-2026-09-01-C.md#L103-L125` |
| Verificar la condición y no el efecto | `SDD/Docs/Audit/Mesa-2026-08-31-B.md#L30-L32`; `SDD/Docs/Audit/Plan-Mejora-Integral-2026-08-31.md#L29-L33`; `SDD/Docs/Audit/Decisiones-Y-Frases-Retiradas.md#L12-L16` |
| Cifras con número de versión en prosa que envejecen | `SDD/Docs/Audit/Mesa-2026-08-27.md#L240-L252`; `SDD/Docs/Audit/Mesa-2026-09-13-ciclo-2.md#L117-L118` |
| Escalar un número producido por un instrumento roto | `SDD/Docs/Audit/Mesa-2026-08-29.md#L148-L152`; `SDD/Docs/Audit/Mesa-2026-08-29.md#L222-L262` |
| Atribuir mejora a una acción sin medir (mediana vs promedio) | `SDD/Docs/Audit/Mesa-2026-09-02.md#L110-L127` |
| Ciclo de corrección sin criterio de corte | `SDD/Docs/Audit/Observacion-Ciclo-De-Correccion-Sin-Corte.md#L20-L41` |
| Recuento antes de editar (la población real era una de 723) | `SDD/Docs/Audit/Inventario-Renombre-F03-2026-08-31.md#L13-L30` |
| El último punto de control como destino por defecto | `SDD/Docs/Audit/Fase-i-Que-Contesta-Y-Que-No-2026-08-31.md#L14-L18` |
| Medición de desarrollo que no anticipa la capacidad del proveedor | `SDD/Docs/Audit/Reporte-Despliegue-Somee.md#L73-L84` |

---

## §11 Divergencias y no verificable

### §11.1 Contradicciones internas del corpus

| Tipo | Qué | Citas |
|---|---|---|
| Obsoleto | `Plan-Mejora-Integral-2026-08-31.md` sigue con estado «Propuesto. Ninguna unidad se ejecutó», pero su propio aviso dice verificado «al ejecutar `U-08`» y `Decisiones-Y-Frases-Retiradas.md` se declara `U-04` del plan; la cabecera de la mesa B dice «el plan queda propuesto y sin ejecutar» | `SDD/Docs/Audit/Plan-Mejora-Integral-2026-08-31.md#L8-L14`, `SDD/Docs/Audit/Decisiones-Y-Frases-Retiradas.md#L117-L117`, `SDD/Docs/Audit/Mesa-2026-08-31-B.md#L9-L9` |
| Contradicción | `Reporte-Hallazgos-De-Los-Samples` marca `H-12` **Cerrado** 08-31 en el índice de §0 y el título de §5bis.3 lo sigue rotulando **ABIERTO** | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L33-L33`, `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L175-L175` |
| Contradicción | `Observacion-Ciclo-De-Correccion-Sin-Corte.md`: la tabla cuenta **13** versiones por decisión del PO; la prosa de §4 dice **doce** (28 − 16) | `SDD/Docs/Audit/Observacion-Ciclo-De-Correccion-Sin-Corte.md#L24-L28`, `SDD/Docs/Audit/Observacion-Ciclo-De-Correccion-Sin-Corte.md#L122-L122` |
| Contradicción | `Mesa-2026-09-13.md`: el bloque de cierre dice «Deuda declarada: 7 (DD-1 a DD-7)»; §8 lista `DD-1..DD-9` (8 y 9 sumados en 1.3) | `SDD/Docs/Audit/Mesa-2026-09-13.md#L202-L210`, `SDD/Docs/Audit/Mesa-2026-09-13.md#L245-L245`, `SDD/Docs/Audit/Mesa-2026-09-13.md#L258-L258` |
| Hueco | `Medicion-PT-05.md` 1.5 sigue «SIN MEDIR», sin fecha ni autor; si la visita a la facultad ocurrió, no consta en este dominio | `SDD/Docs/Audit/Medicion-PT-05.md#L4-L8` |
| Hueco | `Observacion-Contradiccion-Plantilla-Intake-3.4.md` sigue «ELEVADA»; el estado posterior en el framework no consta en el repo | `SDD/Docs/Audit/Observacion-Contradiccion-Plantilla-Intake-3.4.md#L4-L4` |
| Divergencia | La misma población (citas `QG`/`CV` cuyo bloque no sale de su línea ni de su sección) se cuenta dos veces el 2026-08-29 con cifras distintas: **289** en 56 documentos (mesa 08-29, §10) y **278** en 27 documentos (`Inventario-Renumerado-R-4`); ninguno de los dos documentos las concilia | `SDD/Docs/Audit/Mesa-2026-08-29.md#L365-L365`, `SDD/Docs/Audit/Inventario-Renumerado-R-4-2026-08-29.md#L77-L77` |

### §11.2 Correcciones a la ia-db 4.0

| Lo que decía la 4.0 | Lo que dice el árbol | Cita |
|---|---|---|
| Reanudación 7 con orquestador «SDD 13.14» | `Master-Prompt-Reanudacion.md` **1.13**; 13.14 es la versión de `IA.SDD` leída | `SDD/Docs/Audit/Estado-Del-Destino-2026-09-12.md#L7-L9` |
| Observación de ciclo: «13 decisiones» como único dato | El documento da 13 y 12 (ver 16 §11.1) | `SDD/Docs/Audit/Observacion-Ciclo-De-Correccion-Sin-Corte.md#L122-L122` |
| Mesa 08-31-B: no mencionaba sus escaladas | Tiene `E-05..E-07` | `SDD/Docs/Audit/Mesa-2026-08-31-B.md#L606-L614` |
| Familias sin indexar | La 4.0 omitía A3, A1, D1, `Plan-Cierre`, `Plan-Conversion`, `Fase-i`, `Decisiones-Y-Frases`, `Inventario-*`, las dos `Medicion-*` del 08-31 (de `Medicion-PT-05` sólo había menciones), `Cierre-N05-…json` y los reportes de Somee y de samples; ahora en ver 16 §6, ver 16 §7 y ver 16 §8 | — |

### §11.3 No verificado

- **no verificado**: la mesa y los informes de la sexta reanudación (rama `archivo/reanudacion-6-2026-09-12`): fuera de `main`, no se abrió la rama por regla de este encargo.
- **no verificado**: los informes de las mesas de UX/UI del 2026-09-02 y 09-03 viven en el repo de documentación, fuera de la revisión indexada; aquí sólo `changelog.md#L1003-L1007`.
- **no verificado**: las afirmaciones de despliegue en producción (`v1.1.2`, `v1.2.0`, redespliegues) se toman de los registros; no se contrastó el anfitrión.

---

## §12 Fuentes

- `SDD/Docs/Audit/Mesa-*.md`
- `SDD/Docs/Audit/Estado-Del-Destino-*.md`
- `SDD/Docs/Audit/A-00-01-r*.md`
- `SDD/Docs/Audit/B-02-03-*.md`
- `SDD/Docs/Audit/B2-*.md`
- `SDD/Docs/Audit/C-05-*.md`
- `SDD/Docs/Audit/Coherencia-*.md`
- `SDD/Docs/Audit/D-06-07-*.md`
- `SDD/Docs/Audit/E-08-*.md`
- `SDD/Docs/Audit/F-09-*.md`
- `SDD/Docs/Audit/F26-*.md`
- `SDD/Docs/Audit/G-10-*.md`
- `SDD/Docs/Audit/H-Final-*.md`
- `SDD/Docs/Audit/I-*-10-Examples-*.md`
- `SDD/Docs/Audit/Apertura-*.md`
- `SDD/Docs/Audit/DoR-*.md`
- `SDD/Docs/Audit/BT-*.md`
- `SDD/Docs/Audit/A3-*.md`
- `SDD/Docs/Audit/Clasificacion-*.md`
- `SDD/Docs/Audit/D1-*.md`
- `SDD/Docs/Audit/Fase-i-*.md`
- `SDD/Docs/Audit/Decisiones-Y-*.md`
- `SDD/Docs/Audit/Plan-Cierre-De-Pendientes.md`
- `SDD/Docs/Audit/Plan-Conversion-Nomenclatura-Item-Diferido.md`
- `SDD/Docs/Audit/Plan-Mejora-Integral-2026-08-31.md`
- `SDD/Docs/Audit/Inventario-*.md`
- `SDD/Docs/Audit/Medicion-*.md`
- `SDD/Docs/Audit/Evaluacion-*.md`
- `SDD/Docs/Audit/Cierre-*`
- `SDD/Docs/Audit/Analisis-*.md`
- `SDD/Docs/Audit/Reporte-*.md`
- `SDD/Docs/Audit/Observacion-*.md`
