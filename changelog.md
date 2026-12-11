# Registro de cambios — Lab-Geometria.Documentacion

**Qué registra este documento.** Los cambios del repositorio de documentación de **Fábrica de
Geometría**: la base de conocimiento `ia-db/`, los análisis y las guías. **No registra el avance de
construcción del producto**, que vive en `Lab-Geometria/changelog.md` y es su única fuente.

**Cuando este documento y el historial del repositorio no coinciden, gana el historial** y la
diferencia se repara acá, nunca al revés.

---

## 2026-12-10 — `ia-db/` 5.0: regeneración completa sobre `9cc8e3a`, mudanza de `PROMPTs/` y entrega en `main`

### Cambiado

- **`ia-db/` 5.0**, regenerada el 2026-12-10 con `PROMPTs/Indexado/Crear-Indexado.md` sobre Lab-Geometria `main`
  `9cc8e3a` (PR #273): veintidós archivos de índice, del `00` al `21`. Se conservan los temas del `00` al `19`
  y se agregan `20` (capa de IA y ensayos) y `21` (docs-as-code, portal y guarda documental), las dos áreas nuevas
  desde la 4.0. Entre `5f07b12` y `9cc8e3a` hubo 107 commits y 430 archivos cambiados.
- **Forma vigente del Profile `Knowledge-Indexing`**: cada afirmación cita `ruta/completa#Lx-Ly` del repositorio
  indexado y cada índice cierra con «Fuentes». La 4.0 no seguía esa forma (cobertura mecánica: 0 %). La 5.0 da
  4.883 citas sin ninguna rota ni fuera de rango, 268 remisiones sin ninguna rota y cobertura del 100 % de los
  2.254 archivos de texto, medidas con `verificar_ia_db.py`.
- **Cómo se hizo** (manifiesto de `ia-db/README.md`): inventario y mapa por script; un escritor y un verificador
  adversarial por índice (este último contrastó 1.126 afirmaciones con su fuente y corrigió en el lugar 7
  hallazgos altos, 84 medios y 129 bajos); consolidación del `00` y del `19`; entrada; crítico de la base entera
  (22 hallazgos, ninguno alto) y corrector.
- **`PROMPTs/`**: los cambios del dueño en su clon entran a pedido suyo. `PROMPTs/Features/` y `PROMPTs/Fixs/`
  pasan a `PROMPTs/DEVs/Features/` y `PROMPTs/DEVs/Fixs/` (62 archivos, sólo renombres), y
  `PROMPTs/Indexado/Crear-Indexado.md` agrega el cierre con changelog, commit y pull request.
- **`.github/workflows/verificar.yml`**: las acciones quedan fijadas por SHA, sin credenciales persistidas, y se
  agrega el trabajo `controles` (secretos y tokens, forma de la ia-db, SHA del manifiesto y citas contra
  `Lab-Geometria` con `verificar_ia_db.py` de `IA.Prompts` fijado a un commit). Lo revisó un agente distinto
  del autor.
- **`README.md`**: «Estado del árbol» registra la mudanza ya versionada, y «Control `Verificar`» describe los dos
  trabajos.

### Decisiones

- **Se integra el PR #6** (que ya integraba al #2): README de entrada, delegación del merge y control
  `Verificar`. Estaba abierto desde el 2026-11-08, con estado `clean` y el merge reservado al PO porque la
  delegación todavía no estaba en `main`. Esta unidad lo trae con un merge, sin reescribir su historia, y asienta
  la delegación en `main` al fusionarse. Los PR #2 y #6 quedan contenidos en este.

---

## 2026-11-08 — README de entrada y entrega integrada

### Cambiado

- **`README.md`** reescrito como superficie de entrada para agentes: qué es cada repositorio, el circuito entre
  los dos, la anatomía, la `ia-db/`, la matriz de ruteo, las convenciones y el estado del árbol. La sección
  **Entrega** de la unidad del 2026-10-26 (PR #2) queda al final, literal.
- **`.github/scripts/verificar.py`** acepta la cabecera real de la 4.0 fusionada (PR #5): `**Propósito:**` con
  dos puntos y la vigencia declarada como «Revisión indexada» o «Alcance de esta revisión». El control se había
  escrito contra la otra 4.0 (PR #3), que se cerró sin fusionar.
- Los enlaces del README a `PROMPTs/DEVs/` van como texto mientras la mudanza del PO no esté en `main`.

---

## 2026-11-07 — `ia-db/` 4.0: regeneración completa sobre `5f07b12`

### Cambiado

- **`ia-db/` 4.0**, regenerada el 2026-11-01 con `PROMPTs/Indexado/Crear-Indexado.md` sobre Lab-Geometria
  `main` `5f07b12` (PR #234): veinte índices, del `00` al `19`, en lugar de los trece de la 3.0. El manifiesto de
  `ia-db/README.md` declara la revisión, las fuentes y la tabla «ruta cambiada → índices a revisar».
- **La regla de entrega del expediente `0003`** (PR #4) pasa literal al nuevo `00_MASTER-INDEX.md` como §10;
  en la 3.0 era el §8.

### Decisiones

- La 4.0 del 2026-10-26 (rama `ia-db/4.0`, PR #3, sobre `4b114d7`) queda superada por esta y se cierra sin fusionar.

---

## 2026-10-26 — Delegación del merge y control `Verificar`

Unidad previa a la ia-db 4.0: deja asentado cómo se entregan las unidades de este repositorio y
le da a la guarda de merge una corrida de controles que leer.

### Agregado

- `README.md` — sección **Entrega**: la delegación del merge al agente según
  `Knowledge-Conformacion-Pull-Request-Automatico` 2.0 §3.1, con el literal del PO, su SHA-256,
  la fecha, el techo de espera (20 min), el intervalo de relectura (20 s) y la excepción.
- `.github/workflows/verificar.yml` y `.github/scripts/verificar.py` — el control `Verificar`:
  enlaces internos fuera de `PROMPTs/` y forma de la `ia-db` (entrada única con manifiesto y
  versión, índices `NN_` con título numerado y cabecera; **Fuente primaria** y **Vigencia** se
  exigen desde la versión 4.0).

### Decisiones

- **El primer merge vuelve al PO.** La delegación todavía no está en `main` y el techo y el
  intervalo los propuso el agente: es una reserva de §3.4 y se pide el merge.
- **`PROMPTs/` no se comprueba.** Dos de sus archivos enlazan a un `Analisis/` que no existe con
  ese nombre; son del PO y se dejan como él los escribió.

---

## 2026-09-13 — Se versionan `Analisis/` y `PROMPTs/`

Hasta hoy el repositorio sólo llevaba `ia-db/` y este registro; el corpus de análisis y los prompts
con que se condujo el proyecto vivían en el árbol de trabajo, sin commit. Este cambio los versiona
tal como estaban: no se editó ninguno de los archivos.

### Agregado

- `Analisis/` — los dos documentos fundacionales del 2026-08-08:
  `01-Analisis-Contexto-Existente/Analisis-Contexto-Existente.md`, el análisis integrado de
  `tup_prog_2_2026_actividad1` y `tools_json_figure_viewer`, y
  `02-Definicion-Ideas/Definicion-Idea.md`, el plan del servicio académico que el Product Owner
  escribió a partir de él.
- `PROMPTs/SDD/` — la secuencia con la que se ejecutó el SDD, numerada del `01` al `06`: crear el
  análisis, integrar el documento de intake (con sus `INPUTs/` de requerimientos funcionales y
  técnicos), ejecutar y reanudar el orquestador, hallazgos y cierre, y el catalogado, cuyo
  `README.md` queda creado vacío.
- `PROMPTs/Fixs/` — los dos ajustes de UX: `01-Ajuste-UX`, con los informes de comisión por eje
  (A–F) y por usuario (US-1 a US-3) en `OUTPUTs/`, y `02-Ajuste-UX-2.0`, con el prompt de revisión,
  la revisión agéntica y la evidencia en capturas del 2026-09-02.
- `PROMPTs/Features/01-Crear-Diseñar-Pruebas-E2E/` — el prompt de la batería de extremo a extremo.
- `PROMPTs/Indexado/` — `Crear-Indexado.md` y `Actualizar-Indexado.md`, los que este registro ya
  citaba como origen de `ia-db/` sin que estuvieran en el repositorio.
- `PROMPTs/Analisis/`, `PROMPTs/Guides/` — vacías, sostenidas por `.gitkeep`.

### Decisiones

- **`PROMPTs/` es del Product Owner.** Se versiona para que quede la procedencia de cada entrega,
  no para que un agente lo edite: las carpetas `PROMPTs/` se leen, no se escriben.
- **Los prompts entran con sus `OUTPUTs/` y evidencia** (3,4 MB, casi todo capturas PNG) porque sin
  ellos el informe de cada mesa afirmaría cosas que no se pueden abrir.

---

## 2026-09-11 — Regeneración completa de `ia-db/`: versión 3.0

**Generada por** `/IA/PROMPTs/IA.Prompts/Tool-Prompts/Indexado-Documentado/Iniciar-Indexado.md`,
invocada desde `PROMPTs/Indexado/Crear-Indexado.md`, bajo el Profile `Knowledge-Indexing`.
**Alcance:** `PROG2/Geometria/Lab-Geometria`, rama `main`, revisión `89f3ab3` (PR #186, 2026-09-06).

### Cambiado

- **Los quince archivos de `ia-db/`**, reescritos de punta a punta: `README.md` y los trece índices.
  Cada magnitud se volvió a contar sobre su instrumento y cada afirmación se volvió a abrir en su
  fuente; el manifiesto pasa de la versión 1.0 a la **3.0** y fecha lo que declara al 2026-09-11.
- `README.md` — el estado ya no es «etapas `a` a `h` cerradas» a secas: después de la `h` entraron
  la batería de extremo a extremo, dos mesas de UX/UI y la imagen de contenedor del front. El
  corpus se cuenta con sus vivos aparte de `_legacy/` (1.147 archivos, 542 vivos).
- `08_DevOps-Construccion-Y-Despliegue.md` §4 — **las dos imágenes**: `deploy/Dockerfile` del
  servicio de datos y `deploy/Dockerfile.web` del front, que el PR #186 agregó.
- `11_Decisiones-Auditorias-Y-Pendientes.md` §5.3 — el PR #186 queda registrado como **sin
  entrada** en el `changelog.md` del producto ni documento en `Web/09-Devops/`.
- `12_Observaciones-Del-Indexado.md` — las observaciones pasan de `OBS-nn` a `O-n`, se agrega la
  sección «Lo que sí cuadró», y la lista queda en **nueve**: las ocho de la base 2.0 siguen vigentes
  y se suma `O-9`, `Dockerfile.web` existe y ninguna fuente documental lo registra.

### Decisiones

- **Regenerar y no actualizar.** El Product Owner invocó `Crear-Indexado.md` y no
  `Actualizar-Indexado.md`, aunque entre `f527e5a` y `89f3ab3` haya un solo archivo nuevo. La
  regeneración vuelve a medir todo; la actualización parcial sigue siendo la vía prevista para lo
  que venga.
- **La base 2.0 del 2026-09-06 no quedó versionada acá.** Este repositorio pasa de la 1.0 —con la
  cuarta batería sumada el 2026-09-02— a la 3.0; la 2.0 existió en el árbol de trabajo y es la
  procedencia que el manifiesto declara, pero no tiene commit propio.
- **Ninguna observación se corrigió.** Escribir sobre `SDD/`, `changelog.md` o `samples/` no es
  alcance de un indexado.

### Cómo mantenerla

Sin cambios: `Actualizar-Indexado.md` lee el manifiesto y actualiza sólo los índices afectados.

---

## 2026-08-31 — Base de conocimiento `ia-db/` del proyecto `Lab-Geometria`

**Generada por** `/IA/PROMPTs/IA.Prompts/Tool-Prompts/Indexado-Documentado/Iniciar-Indexado.md`,
invocada desde `PROMPTs/Indexado/Crear-Indexado.md`, bajo el Profile `Knowledge-Indexing`.
**Alcance:** `PROG2/Geometria/Lab-Geometria`, rama `main`, revisión `da9b07c`.

### Agregado

- `ia-db/README.md` — punto de entrada único: instrucción para IA, tabla de navegación
  «Necesitás saber… → Leé este índice», resumen ejecutivo de una pantalla, árbol comentado del
  repositorio indexado, restricciones para el agente que consuma la base y **manifiesto de
  generación** con el que se la puede regenerar o actualizar sin información externa.
- `ia-db/indexes/00_MASTER-INDEX.md` — visión general: identidad del producto, los dos ejes
  —entrega y construcción—, stack por proyecto, estado de las nueve etapas y de las categorías
  documentales, las cuatro puertas de calidad y las convenciones que gobiernan todo cambio.
- Doce índices temáticos, uno por dominio y sin contenido duplicado entre ellos: corpus documental
  `SDD/`, arquitectura y proyectos de código, dominio y reglas de negocio, superficie HTTP y
  contratos, front Blazor y visor 3D, persistencia y seguridad, pruebas y puertas de calidad,
  construcción y despliegue, samples ejecutables, glosario y nomenclatura, decisiones y auditorías,
  y observaciones del indexado.

### Decisiones

- **Modo proyecto y no federado.** El prompt nombra un solo proyecto y un destino explícito, de modo
  que la base lleva `00_MASTER-INDEX.md` y no `00_WORKSPACE-INDEX.md`. Que el destino viva en otro
  repositorio no la vuelve federada: el alcance sigue siendo un proyecto.
- **Sin subagentes.** El Profile los pide para indexar varios proyectos en paralelo. Con uno solo la
  tarea es secuencial y el traspaso de contexto habria costado mas de lo que ahorraba.
- **Trece índices en lugar de menos y mas extensos**, con un dominio por índice y el presupuesto de
  300 a 500 lineas del Profile. El mas largo quedo en 174 lineas.
- **Un índice de observaciones que el Profile no exige.** `12_Observaciones-Del-Indexado.md` deja
  por escrito con que comando se verifico cada afirmacion y que divergencias documento contra arbol
  quedaron a la vista. Sin el, la base afirmaria cosas medidas y cosas heredadas sin distinguirlas,
  que es lo que `Rule-Evidences` prohibe.
- **No se corrieron las puertas.** No se ejecutaron `build.sh`, `test.sh` ni `coverage.sh`: el
  indexado no modifica ni ejecuta el proyecto indexado. Los estados de puerta que la base cita son
  los que el corpus declara, con su fecha, y ningun índice afirma que hoy pasen.

### Observaciones registradas, y ninguna corregida

El indexado no modifica el proyecto indexado, y tres de las cinco tocan documentos derivados o del
Product Owner. Quedan declaradas en `ia-db/indexes/12_Observaciones-Del-Indexado.md`:

| Id | Divergencia |
| --- | --- |
| `OBS-01` | `samples/README.md` declara las diecinueve carpetas en esqueleto; dieciseis dicen «Implementado» |
| `OBS-02` | La tabla por intencion de `AGENTS.md` dirige a tres documentos que no existen: estan en `Planificado` |
| `OBS-03` | Los README de `samples/` enlazan a `SDD/Docs/Proyectos/`, carpeta que ya no existe |
| `OBS-04` | El comentario de `ErrorCode.cs` explica una ausencia con una etapa que ya cerro |
| `OBS-05` | El puerto no es el mismo en desarrollo —5080— que en la imagen construida —8080— |

### Cómo mantenerla

Con `/IA/PROMPTs/IA.Prompts/Tool-Prompts/Indexado-Documentado/Actualizar-Indexado.md`, que lee el
manifiesto, detecta lo cambiado desde su fecha y **actualiza sólo los índices afectados**. No se
reconstruye la base cuando alcanza una actualización parcial.
