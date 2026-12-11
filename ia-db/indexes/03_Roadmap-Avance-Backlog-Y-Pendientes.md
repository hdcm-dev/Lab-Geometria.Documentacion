# 03 · Roadmap, avance de la construcción, backlog y pendientes

> **Propósito:** ubicar en qué fase está el producto, qué cerró cada una y con qué criterio, dónde se registra el avance, cómo se organiza el backlog de las dos unidades de entrega (épicas, historias, tareas técnicas, puntos abiertos), qué dice el plan de sprint y qué queda abierto hoy, incluidas las decisiones pendientes del PO.
> **Fuente primaria:** `SDD/Docs/00-Contexto/Roadmap-Producto.md#L1-L12` (1.16, única fuente del roadmap) y `changelog.md#L1-L34` (única fuente del avance de construcción); backlogs y mini-planes bajo `SDD/Docs/Unidades-Entrega/*/06-Backlog-Tecnico/` y `*/07-Plan-Sprint/`.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** el contenido técnico de cada tarea (→ 04 a → 13), los requerimientos y capacidades `F-` (→ 02), las mesas como instrumento y sus registros (→ 16), las puertas y su medición (→ 11), las ADR (→ 15), la capa de IA y sus expedientes (→ 20), el contenido de `_legacy/` (→ 17).

---

## §1 Mapa de fuentes

| Qué | Fuente | Versión · fecha | Estado declarado |
|---|---|---|---|
| Roadmap de producto | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L1-L8` | 1.16 · cabecera 2026-09-13 (la 1.16 es del 2026-09-14) | Aprobado |
| Registro de avance | `changelog.md#L1-L34` | 2.186 líneas; últimas entradas sin fecha en el título (expedientes 0002 y 0004) | Vivo |
| Puntero de raíz | `README.md#L1-L10` | agrega en esta revisión el puntero a `docs-as-code/` | «es un puntero: no replica estado» |
| Plan de la etapa `a` | `SDD/Docs/Producto/Plan-Etapa-A.md#L1-L12` | 1.13 · cabecera 2026-08-13 (la 1.13 es del 2026-09-13: `SDD/Docs/Producto/Plan-Etapa-A.md#L612-L612`) | Propuesto |
| Product-Backlog Api | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L1-L8` | 4.7 · 2026-09-13 | Propuesto |
| Backlog-Tecnico Api | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L1-L8` | **3.3** · cabecera 2026-09-12 (la 3.3 es del 2026-11-02) | Propuesto |
| Definition-Of-Ready Api | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Definition-Of-Ready.md#L1-L8` | 2.0 · 2026-08-16 | Propuesto |
| README 06 Api | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/README.md#L1-L8` | 2.2 · 2026-09-12 | Aprobado |
| Product-Backlog Web | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Product-Backlog.md#L1-L8` | 4.6 · 2026-09-13 | Propuesto |
| Backlog-Tecnico Web | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Backlog-Tecnico.md#L1-L8` | 2.3 · cabecera 2026-08-25 (la 2.3 es del 2026-08-31: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Backlog-Tecnico.md#L282-L282`) | Propuesto |
| Definition-Of-Ready Web | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Definition-Of-Ready.md#L1-L8` | 2.0 · 2026-08-16 | Propuesto |
| README 06 Web | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/README.md#L1-L8` | 2.0 · 2026-08-16 | Aprobado |
| Mini-Plan Api | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L1-L10` | 3.8 · cabecera 2026-09-13 (la 3.8 es del 2026-09-15) | Propuesto |
| Mini-Plan Web | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/Mini-Plan.md#L1-L8` | 2.2 · cabecera 2026-08-25 (la 2.2 es del 2026-08-29: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/Mini-Plan.md#L414-L414`) | Propuesto |
| README 07 Api / Web | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/README.md#L1-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/README.md#L1-L8` | 2.2 / 2.0 · cabecera 2026-08-16 (la 2.2 de Api es del 2026-09-12: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/README.md#L76-L76`) | Aprobado |

Cambios de esta revisión en el dominio, contra la 4.0 (5f07b12): `README.md` (+1 línea), `Backlog-Tecnico.md` de Api (3.2 → 3.3, §2.x capa de IA) y `changelog.md` (+46 líneas, dos entradas). Ningún otro archivo del dominio cambió.

---

## §2 Principios de planificación

| Principio | Fuente |
|---|---|
| Sin fechas: el hito es «etapa cerrada y demostrada»; poner fechas sería originar una decisión que el PO declaró que no toma | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L36-L40` |
| La unidad de planificación es la etapa del intake (misma letra); corte vertical con esqueleto ambulante; no se planifica por capa | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L42-L46` |
| `a` y `b` son hitos internos; de `c` en adelante todo hito es demostrable | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L48-L50` |
| Puerta técnica que no pasa detiene la planificación de lo que depende; no se arrastra como deuda | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L70-L72` |
| La columna «sprint» no aplica en todo el roadmap: el intake no planifica en sprints y 07 emite sólo `Mini-Plan.md` | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L81-L84`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L40-L44` |
| Alcance comprometido `a`–`i` secuencial: no se empieza una fase antes de cerrar la anterior y sin OK explícito no se avanza; `j…` y `k` declaran si dependen de un cierre o de un hecho. Reescrito el 2026-09-13 por decisión del PO (escalada `E-1` de la mesa del ciclo 2), porque la regla anterior, «estrictamente secuenciales», no admitía que `k` cerrara con `i` abierta | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L118-L118` |
| No regresión: al cerrar cada fase siguen pasando, sin correcciones, los guiones de las anteriores | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L134-L134` |
| No se estima: `PA-01` cerrado por lectura el 2026-08-25; no se declara capacidad numérica | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L41-L41`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L46-L52` |
| F-26 se ubica en `d` y F-25 en `g` por decisión de planificación del roadmap (el intake no les asigna etapa) | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L99-L114` |

---

## §3 Fases del producto

### §3.1 Tabla de fases y estado

| Fase | Objetivo (resumen) | Capacidades | Release | Estado al 9cc8e3a | Fuente |
|---|---|---|---|---|---|
| `a` · Andamiaje | Compila; las dos piezas desplegables arrancan desde sus guiones; PT-01 y PT-04 medidas | — | Hito interno | **Cerrada** · `v0.1.0` | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L56-L56`, `changelog.md#L884-L884` |
| `b` · Cáscara de la pieza pública | Rutas navegables con marcador de posición sobre el sistema visual | — | Hito interno | **Cerrada** · `v0.2.0` | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L57-L57`, `changelog.md#L885-L885` |
| `c` · Administrador: alta inicial y sesión | Primer arranque, ingreso, cambio de contraseña, salida, persistido | F-01, F-05 | Demostración | **Cerrada**; entrada repuesta el 2026-08-16; sin etiqueta | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L58-L58`, `changelog.md#L132-L136` |
| `d` · Alumno: ciclo de vida | Registro, habilitación con provisoria, primer ingreso, reseteo | F-02, F-03, F-04, F-26 | Demostración | **Cerrada**; repuesta el 2026-08-16; sin etiqueta | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L59-L59`, `changelog.md#L183-L187` |
| `e` · Alta y vista de trabajos | Cargar, listar, reeditar, eliminar; listado de comisión sin `Borrador` | F-06, F-07, F-08, F-12 | Demostración | **Cerrada** · `v0.5.0`; repuesta el 2026-08-16 | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L60-L60`, `changelog.md#L252-L256` |
| `f` · Importación y validación | Interpretar al enviar; `Pendiente` o `Borrador` con errores localizados | F-09, F-10, F-22 | Demostración | **Cerrada**; sin etiqueta | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L61-L61`, `changelog.md#L302-L308` |
| `g` · Visualización y árbol | Vista 3D y árbol para los dos papeles | F-11, F-13, F-25 | Demostración | **Cerrada** · `v0.7.0`; siete criterios con `verify-stage-g.sh` | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L62-L62`, `changelog.md#L433-L437` |
| `h` · Circuito de revisión | Aprobar/rechazar `Pendiente`; desenlace visible al alumno | F-21, F-23, F-24 | Demostración; **cierra el alcance comprometido** | **Cerrada** · `v0.8.0`; OK del PO de las ocho fases el 2026-08-18 | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L63-L63`, `changelog.md#L554-L558` |
| `i` · Despliegue real | Front y servicio de datos en contenedores del servidor propio de i7infra, túnel bajo dominio propio, PT-05 desde la facultad | F-14 | Primer despliegue real verificado | **Realizada (2026-09-06), no cerrada**: falta la visita | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L64-L64`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L497-L515` |
| `j…` · Agregados | `Could Have` diferidas, de a una, cuando `i` cierre | F-15, F-16, F-17; candidatos X-6, X-7 | Sin release | **No planificada**: «ninguna está especificada todavía» | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L65-L65` |
| `k` · Exposición pública de la API y versionado | Diez ítems de `Mesa-2026-09-12-ciclo-2.md` §4 | sin `F-` | `v1.0.0` (contrato `/v1/`) y `v1.1.x` | **Cerrada** con OK del PO el 2026-09-13 («tenés el ok de la fase K») | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L97-L97`, `changelog.md#L1689-L1700` |

El estado publicado por etapa vive en `SDD/Docs/README.md#L178-L193` (fuera de este dominio, → 01); declara `a`–`h` y `k` cerradas e `i` abierta, coherente con la tabla.

### §3.2 Dependencias

| Fase | Depende de | Fuente |
|---|---|---|
| `b`…`h` | la anterior, en orden estricto | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L123-L129` |
| `g` | además PT-02 y PT-03 antes de comprometerla | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L128-L128` |
| `i` | cierre de `h` (publica el alcance comprometido entero) | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L130-L130` |
| `j…` | cierre de `i` | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L131-L131` |
| `k` | el **hecho** del despliegue real (2026-09-06), no el cierre de `i`; por eso cerró con `i` abierta | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L132-L132` |

### §3.3 Criterios de transición

- **Comunes (siete):** guiones anteriores sin corrección; pruebas de las reglas introducidas; informe de cierre autocontenido e indizado; PR de la fase abierto (es el punto de control); OK explícito del PO; rama incorporada antes de abrir la siguiente; datos de guion verificados del intake. `SDD/Docs/00-Contexto/Roadmap-Producto.md#L138-L148`
- **Propios:** tabla `— → a` … `i → j…` en `SDD/Docs/00-Contexto/Roadmap-Producto.md#L150-L163`. Detalle de `a → b` y su instrumento en `SDD/Docs/Producto/Plan-Etapa-A.md#L457-L570`.

**Transición `i → j…`: estado al 2026-09-14/15** (último asiento; nada posterior en el dominio):

| # | Criterio | Estado | Falta | Quién |
|---|---|---|---|---|
| 1 | Contenedores, imágenes selladas, túnel y dominio, publicación reproducible | Hecho; constancia de tres corridas (`cc024c5`, `8d8c857`, `2c34070`) | — | — |
| 2 | Servidor a servidor; el navegador no llega al servicio de datos | Hecho (`I-2`) | — | — |
| 3 | `PT-05` medida desde la red de la facultad | **SIN MEDIR**; umbral fijado por `Mesa-2026-09-15.md` D-1 | la visita con un alumno real | PO |
| 4 | Circuito completo sobre el despliegue real | **No presenciado** | la misma visita | PO + alumno |
| 5 | Esquema aplicado solo (reformulado por `E-6`) | Hecho (`I-5`; `CredentialChangedAtMigrationTests`, PR #212) | — | — |
| 6 | Puertas `c`–`h` en `main` sin corregir el producto (reformulado por `E-6`) | Hecho: `c`, `f`, `g` CONFORME sobre `b240143`; `d`, `e`, `h` en CI (PR #228) | — | — |

Fuente: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L501-L512`; bitácora `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L838-L845`. Punto de control: OK explícito del PO sobre los seis, como en `k` (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L512-L512`). El formulario de PT-05 sigue en `SIN MEDIR` (`SDD/Docs/Audit/Medicion-PT-05.md#L5-L6`, → 11).

### §3.4 Puertas técnicas por fase (sólo ubicación)

| Puerta | Dónde se mide | Fuente |
|---|---|---|
| PT-01 (cuatro partes), PT-04 | `a` | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L76-L77` |
| PT-02, PT-03 | antes de comprometer `g` | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L78-L78` |
| PT-05 | `i`, única puerta técnica de la fase; la letra corrió de `h` a `i` el 2026-08-08 | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L79-L79` |

Resultados y mediciones: → 11.

### §3.5 Etiquetas de versión

| Etiqueta | Fase o hecho | Fuente |
|---|---|---|
| `v0.1.0`, `v0.2.0`, `v0.5.0`, `v0.7.0`, `v0.8.0` | `a`, `b`, `e`, `g`, `h`, repuestas el 2026-08-18 | `changelog.md#L880-L888` |
| (sin `v0.3.0`, `v0.4.0`, `v0.6.0`) | `c`, `d`, `f` no se etiquetan «sin inventar el punto» | `changelog.md#L899-L903` |
| `v1.0.0` | fusión #195 (`8e5e2f9`), primera con `/v1/`, 2026-09-13 | `changelog.md#L1471-L1482` |
| `v1.1.0`, `v1.1.1`, `v1.1.2` | `1748503`, `b58dec3` y `b9675d8`; el roadmap resume `v1.1.x` como «límite de tasa y sus correcciones» (la entrada del OK de `k` decía `v1.1.1` sobre `b9675d8` y se corrigió a `v1.1.2`) | `changelog.md#L1511-L1511`, `changelog.md#L1758-L1758`, `SDD/Docs/00-Contexto/Roadmap-Producto.md#L97-L97` |
| `v1.2.0` | fusión de la mesa delegada del 2026-09-15 | `changelog.md#L2134-L2134` |

Según el inventario del indexado hay 10 etiquetas alcanzables en 9cc8e3a: las diez de la tabla. Ninguna posterior a `v1.2.0`. Mecanismo (MinVer, quién etiqueta): → 12.

---

## §4 Registro de avance: `changelog.md`

### §4.1 Reglas

| Regla | Fuente |
|---|---|
| Lo actualiza el equipo de desarrollo **en la rama de la etapa, no después de la fusión** | `changelog.md#L3-L6` |
| Lo verifica el PO en la revisión del PR de la etapa (punto de control bloqueante) | `changelog.md#L4-L5` |
| Si el changelog y el historial no coinciden, **gana el historial** y se repara el changelog | `changelog.md#L8-L10` |
| Antecedente `D-01`: `c`, `d`, `e` se fusionaron sin entrada y se repusieron el 2026-08-16 desde commits y código | `changelog.md#L12-L34` |
| Las bitácoras §9 de los mini-planes no se completan retroactivamente: desde 2026-08-16 el avance va al changelog | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L834-L836` |
| El README raíz remite al changelog como registro de cambios del código | `README.md#L5-L6` |

### §4.2 Mapa de secciones (`grep '^## '`)

| Líneas | Bloque | Fecha |
|---|---|---|
| `changelog.md#L36-L626` | Etapas `a` a `h` (Agregado / Decidido y elevado / No hecho, y declarado) | 2026-08-12 a 2026-08-18 |
| `changelog.md#L627-L687` | Las puertas que faltaban (`d`, `e`, `f`) | — |
| `changelog.md#L688-L843` | Prerrequisitos de `i` (PR #61, repuesto) y puerta de `i` escrita antes del despliegue | 2026-08-18 |
| `changelog.md#L844-L915` | Etiquetas repuestas (cierra `D-03`) | 2026-08-18 |
| `changelog.md#L916-L1077` | Recorrido E2E local; segunda mesa de UX/UI | 2026-09-02/03 |
| `changelog.md#L1078-L1108` | Dockerizar el front (PR #186, repuesta el 2026-09-12) | 2026-09-06 |
| `changelog.md#L1109-L1361` | Bundle por `.csproj`, decisiones del PO del ciclo 1, ADR-00009, ADR-00010 sobre ADR-00008, MinVer, `/v1/` (BREAKING), CORS | 2026-09-12 |
| `changelog.md#L1362-L1768` | Producción desde `main`, límite de tasa, `v1.0.0`, sample de onboarding, deprecación, veinte samples, canje por cuenta, **OK de `k`**, migración 13.7 → 13.16, retiro de `evidencia/` | 2026-09-13 |
| `changelog.md#L1769-L2121` | Runner propio, mesa a pedido, revocación de accesos, E2E, origen real, OpenAPI con autenticación, imágenes sin root, dominios admitidos, sello de versión, puertas en CI, publicación real, puerta de `i`, aviso de datos personales | 2026-09-14 |
| `changelog.md#L2122-L2141` | Mesa delegada: seis decisiones que eran del PO (`v1.2.0`) | 2026-09-15 |
| `changelog.md#L2142-L2157` | Capa de IA · V1 pistas (expediente 0002) | sin fecha en el título |
| `changelog.md#L2158-L2186` | Asistente de conceptos (expediente 0004) | sin fecha en el título |

### §4.3 Lo agregado desde la 4.0 (las dos últimas entradas)

| Entrada | Qué registra | Estado que declara | Fuente |
|---|---|---|---|
| Capa de IA · V1 pistas | Rama `ai-layer/implementacion-v1` desde `c5afa0e`; ruta `POST /v1/interpretaciones/pistas`; puerto `IObservationHintWriter`; doce plantillas **provisionales**; paquetes fijos sólo en la composición | **Apagada por omisión**; la Web muestra «Ver pistas» sólo con `AI__HintsEnabled=true`; **V2 diferida**; el ingreso de V1 al intake como F-n **pendiente del PO** | `changelog.md#L2142-L2157` |
| Asistente de conceptos | Rama `feat/asistente-rebanada` desde `53a2810`; `POST /v1/conceptos/consultas` (404 apagada); nueve fichas embebidas; huella `HuellaDeConsulta` (migración `ConceptTrace`); tres puertos nuevos (ocho en `QG-10`) | **Apagado por omisión** (`AI__ConceptsEnabled=false`); el modelo sólo redacta con `AI__ConceptsModelWriter=true` «para medir»; cierre de criterios abiertos (act. 002) con compuerta `recall-conceptos` ≥ 0,9 | `changelog.md#L2158-L2186` |

Las dos entradas declaran estar «escritas en la rama, como manda el intake §16» (`changelog.md#L2144-L2144`, `changelog.md#L2160-L2160`). Según la historia git de las carpetas del dominio (insumo del indexado), el último commit que tocó el dominio es `740ca70` del 2026-11-11 (EXP-0004 act. 002); las fusiones posteriores hasta #273 (2026-12-10) no agregaron entrada. No se verificó si alguna de ellas era de etapa o tenía que asentarse (la regla de la cabecera habla de «la rama de la etapa»). Contenido técnico de las dos rebanadas: → 20.

### §4.4 Historial de fusiones del dominio desde la 4.0

| Commit | Fecha | Tema | Índice de dominio |
|---|---|---|---|
| `fbc6b46`, `4259a07`, `272518d` | 2026-11-02 | EXP-0002: norma §6.27, ADR-14006 a 14010, documentación por incremento | 20, 14, 15 |
| `7d7ac8f` | 2026-11-02 | EXP-0003 T-4A: regla de entrega y puntero en el README | 21 |
| `57f1c07`, `5bae612`, `604d881` | 2026-11-03 | EXP-0002 act. 010, contrato de pistas 1.1, pistas en pantalla (G1–G6) | 20, 09 |
| `ef51f05`, `740ca70` | 2026-11-11 | EXP-0004: asistente de conceptos y cierre de criterios abiertos | 20 |

Fuente: historia git de las carpetas del dominio (insumo del indexado; no es un archivo del repo).

---

## §5 Plan de la etapa `a`

`SDD/Docs/Producto/Plan-Etapa-A.md#L1-L12` (1.13, Propuesto): plan previo al código, «propone y no decide» (`SDD/Docs/Producto/Plan-Etapa-A.md#L41-L52`).

| § | Contenido | Fuente |
|---|---|---|
| 1 | La decisión del PO sobre nombres: `D-01` idioma, `D-02` espacios de nombres, `D-03` entidad de cuenta, `D-04` cuarto puerto, `D-05` adaptadores, `D-06` tipos centrales | `SDD/Docs/Producto/Plan-Etapa-A.md#L53-L270` |
| 2 | Árbol de archivos exacto de la etapa y apartamientos del intake §16 | `SDD/Docs/Producto/Plan-Etapa-A.md#L271-L394` |
| 3–4 | Orden de construcción y guiones | `SDD/Docs/Producto/Plan-Etapa-A.md#L395-L456` |
| 5 | Verificación del cierre: los ocho criterios propios **cerrados** al 2026-08-13 (el último, `PT-01.c`) | `SDD/Docs/Producto/Plan-Etapa-A.md#L457-L570` |
| 6 | Lo que la etapa `a` no hace | `SDD/Docs/Producto/Plan-Etapa-A.md#L571-L593` |
| 7 | Riesgos `R-01`..`R-07` elevados sin resolver (`R-01` cerrado el 2026-08-31: ocho aristas) | `SDD/Docs/Producto/Plan-Etapa-A.md#L594-L607` |

Carga comprometida declarada: 48 ítems de etapa `a` (42 tareas técnicas y 6 historias) según `Handoff-Checkout.md` §4 (`SDD/Docs/Producto/Plan-Etapa-A.md#L49-L51`).

---

## §6 Backlogs

### §6.1 Estructura y conteos (sin `_legacy/`)

| Proyecto de código | Historias | Tareas técnicas | Forma |
|---|---|---|---|
| Api | 30 · US-00001–US-00030 | 35 · BT-00001–BT-00035 | archivos en `historias-usuario/` y `tareas-tecnicas/` |
| Domain | 27 · US-02001–US-02027 | 16 · BT-02001–BT-02016 | US con archivo; BT inline |
| Application | 32 · US-04001–US-04032 | 21 · BT-04001–BT-04021 | US con archivo; BT inline |
| Infrastructure | 25 · US-06001–US-06025 | 26 · BT-06001–BT-06026 | US con archivo; BT inline |
| Web | 30 · US-10001–US-10030 | 23 · BT-10001–BT-10023 | US con archivo; BT inline |
| Visor | 14 · US-12001–US-12014 | 18 · BT-12001–BT-12018 | US y BT inline |
| **Total** | **158** (144 con archivo + 14 inline) | **139** (35 con archivo + 104 inline) | — |

Fuentes: conteo de archivos del inventario del dominio; BT inline contadas en `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L361-L444` y `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Backlog-Tecnico.md#L151-L207`; umbral de treinta BT por proyecto para pasar a archivo (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L29-L29`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L45-L45`); visor inline por la banda de diez a veinte (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Product-Backlog.md#L185-L189`). Las 144 US con archivo declaran `Estado: Aprobada` (p. ej. `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/historias-usuario/US-00001-Canjear-Correo-Y-Contrasena-Por-Un-Acceso-Firmado.md#L7-L7`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/historias-usuario/US-10001-Registrar-La-Cuenta-Sin-Campo-De-Contrasena.md#L7-L7`); las 14 inline del visor figuran en `Propuesta` en su índice (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Product-Backlog.md#L193-L208`).

Forma de una ficha US: cabecera (estado, épica, etapa, punto de acceso), §1 historia, §2 contexto, §3 criterios, §4 trazabilidad, §5 prioridad, §5.b estimación «no aplica», §6 DoR check, §7 notas, §8 control de cambios (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/historias-usuario/US-00001-Canjear-Correo-Y-Contrasena-Por-Un-Acceso-Firmado.md#L1-L99`). Ficha BT: §1 descripción … §8 control de cambios (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/tareas-tecnicas/BT-00027-Reescribir-Adr-00008-Adoptando-V-Major-Para-La-Superficie-Publica.md#L1-L70`).

### §6.2 Historias por etapa (campo «Etapa del producto» de cada ficha)

| Rango | `a` | `c` | `d` | `e` | `f` | `g` | `h` |
|---|---:|---:|---:|---:|---:|---:|---:|
| US-00001–00030 (Api) | 4 | 9 | 9 | 4 | 2 | — | 2 |
| US-02001–02027 (Domain) | — | 4 | 8 | 5 | 7 | — | 3 |
| US-04001–04032 (Application) | — | 4 | 10 | 9 | 4 | — | 5 |
| US-06001–06025 (Infrastructure) | 2 | 7 | 4 | 5 | 7 | — | — |
| US-10001–10030 (Web) | — | 7 | 8 | 5 | 3 | 4 | 3 |
| US-12001–12014 (Visor) | EP-12002 «antes de `g`»: 4 · EP-12003 `g`: 10 | | | | | | |

Ninguna historia pertenece a `b`, `i`, `j…` ni `k`. Visor: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Product-Backlog.md#L191-L208`.

### §6.3 Épicas de producto

| Proyecto | Épicas (etapa) | Etapas sin épica (declarado) | Fuente |
|---|---|---|---|
| Api | EP-00001 (`a`), 00002 (`c`), 00003 (`d`), 00004 (`e`), 00005 (`f`), 00006 (`h`) | `b`, `g` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L119-L131` |
| Domain | EP-02001 (`a`) … EP-02006 (`h`) | `b`, `g` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L132-L144` |
| Application | EP-04001 (`a`) … EP-04006 (`h`) | `b`, `g` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L145-L157` |
| Infrastructure | EP-06001 (`a`) … EP-06005 (`f`) | `b`, `g`, `h` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L158-L169` |
| Web | EP-10001 (`a`) … EP-10008 (`h`): **las ocho etapas** | ninguna | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Product-Backlog.md#L76-L89` |
| Visor | EP-12001 (`a`), EP-12002 (PT-02/PT-03 antes de `g`, no es etapa nueva), EP-12003 (`g`) | `b`–`f`, `h` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Product-Backlog.md#L91-L108` |

### §6.4 Épicas técnicas y tareas inline

| Proyecto | Épicas técnicas | Reparto de BT por etapa | Fuente |
|---|---|---|---|
| Api | EP-T01 fundaciones · T02 superficie y formato · T03 guardia y traducción · T04 cuatro superficies · T05 verificación, muestras y despliegue · **T06 exposición pública (`k`)** | ver §6.5 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L80-L141` |
| Domain | EP-T01–T05 | `a` 5 · `c` 4 · `d` 4 · `e` 1 · `f` 2 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L142-L193`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L361-L383` |
| Application | EP-T01–T05 | `a` 6 · `c` 4 · `d` 5 · `e` 3 · `f` 2 · `h` 1 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L194-L245`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L384-L411` |
| Infrastructure | EP-T01–T06 | `a` 8 · `c` 4 · `d` 6 · `e` 2 · `f` 6 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L246-L307`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L412-L444` |
| Web | EP-T01–T05 | `a` 7 · `b` 5 · `c` 5 · `e` 1 · `f` 1 · `g` 4 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Backlog-Tecnico.md#L55-L106`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Backlog-Tecnico.md#L151-L182` |
| Visor | EP-T01–T04 | `a` 3 · antes de `g` 11 · `g` 4 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Backlog-Tecnico.md#L107-L148`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Backlog-Tecnico.md#L183-L207` |

Las tablas inline no tienen columna de estado (once columnas: BT, título, tipo, épica, etapa, prioridad, estimación, fuente, dependencias, criterios, US). Trazabilidad BT ↔ US ↔ CU: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L445-L592`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Backlog-Tecnico.md#L208-L274`.

### §6.5 Tareas técnicas BT-00001 a BT-00035 (con archivo)

| Rango | Etapa | Estado | Tema |
|---|---|---|---|
| BT-00001–00010 | `a` | Done | proyecto y pruebas de integración; composición de raíz; arranque en dos fases y salud; imagen multietapa y PT-04; anclaje de nombres/versiones; cero advertencias; rutas y verbos de los quince puntos; formato de intercambio; límite de cuerpo; vigencia del acceso firmado |
| BT-00011–00016, BT-00022 | `c` | Done | guardia de admisión; inspección de los quince puntos; traductor con tabla única; tres familias empobrecidas; dos códigos; superficie de acceso; batería de integración |
| BT-00017, BT-00025 | `d` | Done | superficie de gobierno de la comisión; cinco valores rotulados como asunción |
| BT-00018, BT-00023–00024 | `e` | Done | superficie de trabajos; eliminación forzada; texto original byte a byte |
| BT-00019–00021, BT-00026 | `h` | Done | desenlace; colección de peticiones; ocho escenarios; imagen en destino |
| BT-00027, BT-00029–00035 | `k` | Done | ADR-00008 con `/v{MAJOR}/`; límite de tasa; CORS condicional; OpenAPI/Scalar; `/v1/`; MinVer; sample de onboarding; deprecación |
| **BT-00028** | `k` | **Descartada** por ADR-00009 (la API autentica personas) | autenticación por cliente |

Fuente: líneas 7 (`Estado`) y 11 (`Etapa del producto`) de cada ficha, p. ej. `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/tareas-tecnicas/BT-00028-Autenticacion-Por-Cliente-Para-Terceros-Api-Key-O-Client-Credentials.md#L7-L11`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/tareas-tecnicas/BT-00001-Crear-El-Proyecto-De-Codigo-Y-Su-Proyecto-De-Pruebas-De-Integracion.md#L7-L11`; índice `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L319-L360`. El `Done` de las 26 de `a`–`h` se **derivó** del paso de los puntos de control, no se leyó de un asiento (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L601-L601`); el de las de `k`, de los PR de la fase (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L885-L890`).

### §6.6 Capa de IA en el backlog técnico (nuevo en 3.3)

| Trabajo | Estado | Fuente |
|---|---|---|
| V1 · pistas sobre las advertencias de valor (`ai-layer/01`) | **Hecha**, apagada por omisión (tramos T2–T6 del expediente 0002) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L308-L313` |
| Plantillas de V1 | **Provisionales**, pendientes del docente (punto F) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L313-L313` |
| Ingreso de V1 al intake como F-n | El backlog lo sigue dando **pendiente del PO** (punto A) y dice que `SDD/Intake/` no se editó, pero está **resuelto**: entró como F-27 en el intake 5.2 el 2026-11-03 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183`; → 02) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L314-L314` |
| V2 · borrador de comentario (`ai-layer/02`) | **Diferida**: se reabre con el piloto V1 cerrado, el banco V2 construido y el umbral de REQ-IA-26 fijado | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L315-L315` |

Control de cambios: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L603-L603`. El asistente de conceptos (EXP-0004) no tiene fila en el backlog técnico (sólo en el changelog). → 20.

### §6.7 Definition-Of-Ready

| Documento | Contenido | Fuente |
|---|---|---|
| DoR Api 2.0 | §1 historias por proyecto (Api: ocho criterios sí/no: traza a CU, necesidad y etapa con dos excepciones CU-00010/CU-00012, Given/When/Then ≥ 2 escenarios, punto de acceso de los quince, guardia, diecisiete códigos vivos, no decide qué se dice, familias empobrecidas); §2 tareas (seis criterios); §3 excepciones; §4 aprobador; §5 qué no es | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Definition-Of-Ready.md#L25-L238` |
| DoR Web 2.0 | misma estructura para Web y Visor | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Definition-Of-Ready.md#L24-L134` |

### §6.8 Puntos abiertos de los Product-Backlog (§6)

| Proyecto | Filas | Vigentes al 9cc8e3a | Evento de cierre | Fuente |
|---|---|---|---|---|
| Api | PA-01..PA-10 | **PA-05** vigencia del acceso firmado (hoy 480 min por omisión; si cumple el criterio de ADR-00003 §5 es del PO) · **PA-09** imagen en destino | fase `i` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L745-L745`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L749-L749` |
| Domain | PA-01..PA-06 | ninguna | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L754-L764` |
| Application | PA-01..PA-07 | **PA-06** sellos de alta, modificación y desenlace | punto de control de `i` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L774-L774` |
| Infrastructure | PA-01..PA-10 | **PA-04** conjunto de tipos reconstruibles · **PA-07** frecuencia del respaldo y fecha de última modificación de la cuenta | punto de control de `i` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L784-L784`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L787-L787` |
| Web | PA-01..PA-09 | ninguna (PA-04 cerrado el 2026-08-31; PA-06 NO APLICA) | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Product-Backlog.md#L651-L670` |
| Visor | PA-01..PA-07 | ninguna (PA-04, PA-05 NO APLICA) | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Product-Backlog.md#L671-L682` |

---

## §7 Plan de sprint: los Mini-Plan

| Unidad | Estructura | Tramos destacados | Bitácora §9 | Fuente |
|---|---|---|---|---|
| Api 3.8 | §1 información y capacidad, §2 objetivo por tramo, §3 ítems comprometidos, §4 orden de construcción, §5 DoD, §6 riesgos, §7 criterios de hecho, §8 trazabilidad, §9 bitácora, §10 control de cambios; cada una por Api/Domain/Application/Infrastructure | **§3.5 tramo `k`** (sólo Api: 8 Done + BT-00028 Descartada; «0 historias y 8 tareas técnicas»); **§3.6 plan ejecutable del cierre de `i`** | §9.1: dos entradas del 2026-09-14; §9.2–§9.4 «sin entradas al 2026-08-10» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L14-L22`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L449-L515`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L834-L878` |
| Web 2.2 | misma estructura por Web y Visor | Visor en tres tramos: `a`, **antes de comprometer `g`** (PT-02/PT-03, un momento, no una etapa), `g` | §9.1–§9.2 sin entradas al 2026-08-10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/Mini-Plan.md#L87-L97`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/Mini-Plan.md#L386-L407` |

- **Por qué no hay sprints:** `equipo_n = 1` y el ciclo es etapa, informe de cierre, punto de control bloqueante y fusión; no se emiten `Plan-Iteracion-Sprint-XX.md`, plantillas de review/retro ni `Velocidad-Equipo.md` (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L40-L44`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/README.md#L30-L37`).
- **Columna «Estado» de §3 (`a`–`h`):** las tablas de ítems comprometidos conservan `Pendiente` en todas las filas salvo BT-10002 (cerrada el 2026-08-31, sin objeto) (203 filas en §3.1–§3.4 de Api y 68 de Web y Visor, más BT-10002: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L198-L448`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/Mini-Plan.md#L126-L232`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/Mini-Plan.md#L133-L133`). El Mini-Plan Api declara que su bitácora no se completa retroactivamente y conserva el estado del 2026-08-10 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L836-L836`); el de Web no lo dice. Ver §9, fila 6.
- **Control de cambios Api:** 3.0 abre `k`; 3.4–3.5 cierran `k`; 3.7 crea §3.6 (R-17); 3.8 asienta constancia y umbral (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L879-L893`).

---

## §8 Pendientes abiertos y decisiones pendientes del PO

Estado a 9cc8e3a. Ningún archivo del dominio registra avance sobre `i` posterior al 2026-09-15.

### §8.1 Decisiones y actos pendientes del PO

| # | Pendiente | Evento de cierre | Fuente | Detalle |
|---|---|---|---|---|
| 1 | **Visita a la facultad**: medir PT-05 (criterio 3 de `i`) y presenciar el circuito completo (criterio 4), con un alumno real | la visita | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L507-L508`, `changelog.md#L2138-L2140` | → 11 |
| 2 | **OK del PO de la fase `i`** sobre los seis criterios | tras (1) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L512-L512` | — |
| 3 | Reemplazar, si quiere, el umbral de PT-05 fijado por la mesa delegada (≤ 5 s; «con reservas» 5–10 s; «no funciona» > 10 s) | la visita | `changelog.md#L2132-L2132`, `SDD/Docs/Audit/Mesa-2026-09-15.md#L35-L35` | → 11 |
| 4 | `DD-R10-1`: confirmar el dominio de la comisión para `Registration__AdmittedEmailDomains__0`, o el alta por el docente. El mecanismo de dominios admitidos (`ADR-00012`, PR #220) no rige hasta esa declaración, y la alternativa «alta sólo por el docente» (`E-1`/`R-07`) queda abierta en la ADR | confirmación del PO | `changelog.md#L2136-L2136`, `SDD/Docs/Audit/Mesa-2026-09-15.md#L89-L89`, `SDD/Docs/Audit/Mesa-2026-09-14.md#L224-L224` | → 08, → 15 |
| 5 | Lote 0 «sólo PO»: forks y runner en GitHub, rotación de `E2E_ADMIN_*`. Las cabeceras del lote 0 (`R-06`) ya no están pendientes: la mesa delegada descartó ponerlas en el borde y las puso en el origen (D-3, `SecurityHeaders`) | — | `changelog.md#L1794-L1794`, `SDD/Docs/Audit/Mesa-2026-09-14.md#L218-L218`, `SDD/Docs/Audit/Mesa-2026-09-15.md#L46-L50`, `changelog.md#L2128-L2128` | → 08, → 12 |
| 6 | Ingreso de V1 (pistas) al intake como F-n (punto A): **resuelto**, entró como F-27 en el intake 5.2 el 2026-11-03; el backlog técnico y el changelog lo siguen dando pendiente | — | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L314-L314`, `changelog.md#L2155-L2156` | → 02, → 20 |
| 7 | Plantillas provisionales de V1, pendientes del docente (punto F) | revisión docente | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L313-L313` | → 20 |
| 8 | Si ocho horas de vigencia del acceso cumplen ADR-00003 §5 (PA-05 Api) | fase `i` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L745-L745` | → 08 |
| 9 | Sellos de alta, modificación y desenlace (PA-06 Application); tipos reconstruibles (PA-04 Infrastructure); fecha de última modificación de la cuenta (PA-07 Infrastructure; la otra mitad de PA-07, la frecuencia del respaldo, ya la fija el intake 5.1: antes de cada despliegue y al cierre de cada cuatrimestre) | punto de control de `i` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L774-L774`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L784-L787`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L340-L340` | → 05, → 07 |
| 10 | Que el recorrido E2E sea puerta bloqueante de rama | decisión del PO | `changelog.md#L998-L999` | → 11 |
| 11 | Ubicar «Enviar el trabajo» en la primera pantalla (mover a la previsualización o achicar el campo) | decisión | `changelog.md#L1071-L1073` | → 09 |
| 12 | Fase `j…`: F-15, F-16, F-17 (y X-6, X-7) sin especificar; ADR de impacto antes (`DD-R9-3`) | cierre de `i` | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L65-L65`, `SDD/Docs/Audit/Mesa-2026-09-14.md#L247-L247` | → 02, → 15 |

### §8.2 Pendientes técnicos con titular agente o por evento

| # | Pendiente | Evento | Fuente | Detalle |
|---|---|---|---|---|
| 13 | `R-04` / `DD-R9-6`: ajustar topes de tasa por origen | después de PT-05, con su resultado | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L514-L514`, `SDD/Docs/Audit/Mesa-2026-09-14.md#L250-L250` | → 08 |
| 14 | `DD-R10-2`: `script-src`/`style-src` con `nonce` en la CSP del front | primera unidad que toque el marcado de `App` | `SDD/Docs/Audit/Mesa-2026-09-15.md#L90-L90` | → 08 |
| 15 | `DD-R10-3`: `Pipeline-CI-CD.md` con los pasos de `ci.yml` del PR #228 | próxima emisión de `09-Devops` | `SDD/Docs/Audit/Mesa-2026-09-15.md#L91-L91` | → 12 |
| 16 | `DD-R9-1`, `DD-R9-2`, `DD-R9-4`, `DD-R9-5`, `DD-R9-7` (restaurar almacén, guías, pruebas de ensamblado, modelo lógico, detalle reservado de seguridad) | por evento | `SDD/Docs/Audit/Mesa-2026-09-14.md#L245-L251` | → 07, → 18, → 04 |
| 17 | Lote 3: `R-20`..`R-23`, guías, guion de `R-09` | por evento | `SDD/Docs/Audit/Mesa-2026-09-14.md#L235-L235` | → 16 |
| 18 | `H-E2E-01`: `firefox` no termina la batería sobre el banco local | sin evento | `changelog.md#L991-L997` | → 11 |
| 19 | En «Entrega de la comisión», un alumno filtrado sin entregas muestra el vacío de colección | sin evento | `changelog.md#L1074-L1076` | → 09 |
| 20 | V2 · borrador de comentario, diferida | piloto V1 cerrado, banco V2, umbral de REQ-IA-26 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L315-L315` | → 20 |
| 21 | Caudal de 20 peticiones por minuto: **provisorio** y sin fundamento desde que `D5` (volumen de la comisión) se cerró por incognoscible; es el único punto abierto de nivel producto según el índice del corpus (al 2026-08-31) | se resuelve midiendo, con PT-05 | `SDD/Docs/README.md#L205-L205`, `SDD/Docs/README.md#L211-L211` | → 01, → 08 |

Escaladas sin respuesta de la mesa del 2026-09-14 (rigen por default): E-2, E-4, E-5 (luego decidida por D-1), E-7 (`SDD/Docs/Audit/Mesa-2026-09-14.md#L257-L284`). Las mesas como instrumento: → 16.

---

## §9 Divergencias y no verificable

| # | Tipo | Qué | Fuentes |
|---|---|---|---|
| 1 | obsoleto | Las fusiones posteriores al 2026-11-11 (hasta #273, 2026-12-10) no dejaron entrada en el changelog (no se verificó si alguna era de etapa, que es lo que la regla exige asentar en la rama). Las dos últimas entradas no llevan fecha en el título, a diferencia de todas las que van desde la de etiquetas (L844) hasta la mesa delegada (L2122); las de las etapas `a`–`h` tampoco la llevan | `changelog.md#L3-L6`, `changelog.md#L2142-L2158` |
| 2 | contradicción | `Backlog-Tecnico.md` Api sube a 3.3 (2026-11-02) y conserva `Fecha: 2026-09-12`; la sección nueva se numera «§2.x», sin número propio, y va a continuación de las épicas de Infrastructure con el mismo nivel de encabezado | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L6-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L308-L308`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L603-L603` |
| 3 | contradicción | La fecha de cabecera no es la de la versión vigente en seis documentos: roadmap (2026-09-13; la 1.16 es del 2026-09-14), Mini-Plan Api (2026-09-13; la 3.8 es del 2026-09-15, y su fila precede a la 3.7), Plan-Etapa-A (2026-08-13; la 1.13 es del 2026-09-13), Backlog-Tecnico Web (2026-08-25; la 2.3 es del 2026-08-31), Mini-Plan Web (2026-08-25; la 2.2 es del 2026-08-29) y README 07 Api (2026-08-16; la 2.2 es del 2026-09-12). Más el Backlog-Tecnico Api de la fila 2 | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L5-L7`, `SDD/Docs/00-Contexto/Roadmap-Producto.md#L181-L181`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L6-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L892-L893`, `SDD/Docs/Producto/Plan-Etapa-A.md#L5-L7`, `SDD/Docs/Producto/Plan-Etapa-A.md#L612-L612`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Backlog-Tecnico.md#L282-L282`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/Mini-Plan.md#L414-L414`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/README.md#L76-L76` |
| 4 | obsoleto | README de 07 Api («valor al 2026-09-12») y de 07 Web declaran «Etapas cerradas: 0 · Ninguna: fase de especificación» y el tramo `k` «no comprometido, pendiente», contra `a`–`h` y `k` cerradas | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/README.md#L39-L51`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/README.md#L38-L49`, `SDD/Docs/00-Contexto/Roadmap-Producto.md#L97-L97` |
| 5 | obsoleto | Las métricas de avance de los Product-Backlog siguen «al 2026-08-10/11»: 0 historias y 0 tareas cerradas, historias en `Propuesta`; las fichas dicen `Aprobada` y las BT con archivo `Done` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L429-L438`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Product-Backlog.md#L508-L517`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/Product-Backlog.md#L573-L580`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/historias-usuario/US-00001-Canjear-Correo-Y-Contrasena-Por-Un-Acceso-Firmado.md#L7-L7` |
| 6 | obsoleto | Columna «Estado» de §3 de los dos Mini-Plan en `Pendiente` para todos los ítems de etapas cerradas (salvo BT-10002). Bitácoras «sin entradas al 2026-08-10»: §9.2 y §9.3 de Api dicen que «la etapa `a` todavía no arrancó», §9.4 de Api y §9.1 de Web «fase de especificación», §9.2 Visor «ningún tramo está abierto». Para las de Api es un estado declarado (el Mini-Plan dice que no se completan retroactivamente); el Mini-Plan Web no lo declara | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L198-L448`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L836-L836`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L849-L878`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/Mini-Plan.md#L126-L232`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/Mini-Plan.md#L386-L407` |
| 7 | contradicción | Resúmenes de §6 del Product-Backlog Api: «siete abiertas y tres resueltas» (Api) y «nueve abiertas y una resuelta» (Infrastructure), contra dos vigentes en cada tabla | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L752-L752`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L792-L792`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L740-L750`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L781-L790` |
| 8 | contradicción | PA-09 Api (imagen en destino) sigue «Vigente» porque su evento, el punto de control de `i`, no ocurrió; BT-00026, que lo convierte en trabajo, está `Done`, un estado que la 3.1 del backlog técnico derivó de la etapa (`h`) sin leerlo de un asiento. Es una tensión entre el punto abierto y la tarea, no un error de una sola fila | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L749-L749`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/tareas-tecnicas/BT-00026-Probar-Una-Vez-La-Construccion-De-La-Imagen-En-Destino-Desde-El-Repositorio.md#L7-L11`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Backlog-Tecnico.md#L601-L601` |
| 9 | obsoleto | PA-07 Infrastructure (frecuencia del respaldo y fecha de última modificación de la cuenta) sigue vigente entero; la mesa delegada ya fijó en el intake 5.1 la frecuencia (antes de cada despliegue y al cierre de cada cuatrimestre) y la conservación (máximo un cuatrimestre). Sigue abierta sólo la fecha de última modificación | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L787-L787`, `changelog.md#L2133-L2133`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L340-L340` |
| 10 | obsoleto | README 06 Api remite a la DoR «1.0» (vigente 2.0) y su tabla de épicas no incluye EP-T06 ni el tramo `k` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/README.md#L46-L71`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Definition-Of-Ready.md#L6-L6` |
| 11 | divergencia | `SDD/Docs/README.md` §7.2 (2.9, 2026-09-13) dice que `verify-stage-i.sh` mide criterios viejos (deuda `DD-R8-1`); el Mini-Plan Api da `DD-R8-1` por resuelto en #226, y el changelog del 2026-09-14 dice que su cierre formal (una BT en `Done` citada desde `Medicion-PT-05.md` y el roadmap) sigue pendiente | `SDD/Docs/README.md#L190-L190`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L514-L514`, `changelog.md#L2070-L2070` |
| 12 | divergencia | `SDD/Docs/README.md` §7.1 declara 04-Prompts-AI «omitida: ninguna unidad usa modelos de lenguaje», y el changelog registra V1 pistas y el asistente de conceptos sobre un cliente de chat | `SDD/Docs/README.md#L166-L166`, `changelog.md#L2147-L2150` |
| 13 | divergencia | 06 y 07 «Aprobado» por categoría en el índice del corpus (y en los README de cada categoría) contra `Estado: Propuesto` en cada backlog y mini-plan | `SDD/Docs/README.md#L168-L169`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L7-L7`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L7-L7` |
| 14 | otro | El control de cambios del roadmap no está en orden: las filas 1.0, 1.0, 1.1…1.6 van al final, después de la 1.7 | `SDD/Docs/00-Contexto/Roadmap-Producto.md#L181-L198` |
| 15 | otro | El conteo de historias por épica en las tablas de §2 del Product-Backlog (columna «Historias») no se reproduce por recuento directo en Domain e Infrastructure porque la celda usa rangos; se tomó el conteo por ficha (§6.2) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L136-L141`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/Product-Backlog.md#L162-L166` |

**No verificado:** que la fase `i` siga sin la visita fuera del repo (el dominio no registra nada posterior al 2026-09-15; puede haberse hecho sin asiento). Tampoco que exista el informe de cierre del tramo `k`, que el Mini-Plan ubica fuera del repo (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/Mini-Plan.md#L472-L472`). Los PR de las fusiones posteriores al 2026-11-11 no se recorrieron, por regla del indexado.

---

## §10 Fuentes

- `README.md`
- `changelog.md`
- `SDD/Docs/00-Contexto/Roadmap-Producto.md`
- `SDD/Docs/Producto/Plan-Etapa-A.md`
- `SDD/Docs/Unidades-Entrega/*/06-Backlog-Tecnico/*.md`
- `SDD/Docs/Unidades-Entrega/*/06-Backlog-Tecnico/historias-usuario/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/tareas-tecnicas/*.md`
- `SDD/Docs/Unidades-Entrega/*/07-Plan-Sprint/*.md`
- `SDD/Docs/Unidades-Entrega/*/06-Backlog-Tecnico/**/_legacy/**` y `SDD/Docs/Unidades-Entrega/*/07-Plan-Sprint/_legacy/**` (159 archivos; se cuentan, no se indexan: → 17)
