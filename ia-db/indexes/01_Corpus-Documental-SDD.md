# 01 · Corpus documental SDD: mapa, autoridad y lectura

> **Propósito:** ubicar cada carpeta y categoría del árbol `SDD/` (y las áreas documentales nuevas que viven fuera de él), decir qué documento manda sobre cuál y en qué orden leer según el rol. Destila los README del corpus, la vista y el pipeline de producto y el check-out superado; el contenido de cada categoría se remite a su índice.
> **Fuente primaria:** `SDD/Docs/README.md` (README raíz del producto, 2.9, 2026-09-13), `SDD/README.md` (puntero) y `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md` (7.1, 2026-09-13) como composición.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** intake y necesidades (→ 02), roadmap, avance y backlog (→ 03), arquitectura y proyectos (→ 04), dominio (→ 05), superficie HTTP y contratos inter-unidad (→ 06), front y maquetas (→ 09), ADR (→ 15), mesas y auditorías (→ 16), migraciones, expedientes 0001/0005 y `_legacy/` (→ 17), forma de trabajo y categoría 11 (→ 18), divergencias consolidadas (→ 19), capa de IA (→ 20), docs-as-code y portal (→ 21).

---

## §1 Qué cambió respecto de la 4.0

| Aspecto | 4.0 (`5f07b12`) | 5.0 (`9cc8e3a`) |
| --- | --- | --- |
| Archivos de este dominio | 9 | 9, **sin cambios** de contenido entre las dos revisiones (diferencia vacía del dominio) |
| `SDD/` versionados | 1330 (651 vivos + 679 `_legacy`) | **1429** (749 vivos + 680 `_legacy`) |
| Expedientes | sólo `0001` | `0001` a `0005` |
| `Producto/Adrs/` vivos | 13 | **22** (entran nueve: `ADR-14006` a `ADR-14010` y `ADR-14012` a `ADR-14015`, de la capa de IA; no hay `ADR-14011` → 15, 20) |
| `Intake/_legacy/` | 53 | 54 (entra la copia del intake 5.1 del 2026-11-03) |
| Áreas fuera de `SDD/` | — | `ai-layer/` (→ 20), `docs-as-code/` y `.docs-guard/` (→ 21) |

Consecuencia: los README de este dominio describen el corpus al 2026-09-13 y **no registran** lo que entró después (capa de IA, expedientes 0002–0005, portal). Lo que eso deja desalineado está en ver 01 §12.

## §2 El repositorio en una tabla: dónde vive la documentación

Recuento del primer nivel tomado del inventario de la revisión (archivos versionados y líneas de texto).

| Ruta | Archivos | Líneas | Qué es | Índice |
| --- | ---: | ---: | --- | --- |
| `SDD/` | 1429 | 334 324 | corpus del framework SDD: intake, manifiesto, documentación por categoría, auditoría, expedientes, maquetas | este (mapa) y 02–18 |
| `ai-layer/` | 131 | 5 165 | especificación y ensayos de la capa de IA (pistas, conceptos) | → 20 |
| `docs-as-code/` | 55 | 7 451 | documentación como código y portal (55 tras las exclusiones del Profile; 59 versionados) | → 21 |
| `.docs-guard/` | 7 | 1 172 | controles de la documentación como código | → 21 |
| `AGENTS.md` | 1 | 98 | contexto para agentes, derivado de `Contrato-Agentes.md` | → 18 |
| `changelog.md` | 1 | 2 186 | registro de cambios del código: única fuente del avance | → 03 |
| `README.md` | 1 | 10 | README del repositorio | → 03 |

El total del repositorio es 2269 archivos versionados, 2254 de texto. `SDD/` concentra el 63 % de los archivos y el 79 % de las líneas de texto.

`AGENTS.md` declara que manda el contrato si los dos divergen (`AGENTS.md#L4-L4`) y que `SDD/Docs/` es el corpus que gobierna el repositorio (`AGENTS.md#L13-L13`).

## §3 Árbol de `SDD/`

```text
SDD/
├── README.md                     # puntero: no replica estado
├── Intake/                       # PRODUCT-INTAKE (5.2) y PRODUCT-MANIFEST (7.1) vigentes + _legacy/ fechado
├── Docs/
│   ├── README.md                 # README raíz del producto 2.9: identidad, dos ejes, mapa, lectura por rol, estado
│   ├── Handoff-Checkout.md       # check-out 1.10 (2026-08-12), SUPERADO, conservado como registro
│   ├── 00-Contexto/              # nivel producto: visión, alcance, roadmap, compatibilidad
│   ├── 01-Necesidades-Negocio/   # nivel producto: NB-00001..NB-00009
│   ├── Producto/                 # Vista, Pipeline, Plan-Etapa-A, Norma de nombres, Medición PT-02/03,
│   │   ├── Adrs/                 #   ADR de nivel producto (08xxx de Contracts, 14xxx del destino)
│   │   ├── Contratos-Inter-Unidad/  # CU-08001..CU-08008 + Contratos-Abstractions
│   │   └── 11-Documentacion/     #   plan documental, Contrato-Agentes, Bitácora de eventualidades
│   ├── Audit/                    # informes de auditoría, mesa, migración, reanudación (+ registros .json)
│   ├── Unidades-Entrega/
│   │   ├── GeometriaFactory-Api/ # 02, 03, 05..11 de la unidad principal (rest-api)
│   │   └── GeometriaFactory-Web/ # 02, 03, 05..11 del front (web-monolith)
│   └── _legacy/                  # archivado central por fecha (migraciones y consolidaciones)
├── Expedientes/
│   ├── 0001-Migracion-Normativa-A-13.16/   # resuelto → 17
│   ├── 0002-Capa-De-IA-Pistas-Y-Borrador/  # en trámite → 20
│   ├── 0003-DocsAsCode/                    # → 21
│   ├── 0004-Asistente-De-Conceptos/        # en trámite → 20
│   └── 0005-Dialogo-Destinos-Con-Accion/   # en trámite → 17
└── Maquetas/
    └── GeometriaFactory-Web/     # maquetas HTML aprobadas → 09
```

El puntero `SDD/README.md` remite a `Docs/README.md` (índice, estado y procedencia), a `Intake/`, a `Docs/Audit/` y a `Expedientes/`, y declara que no replica estado (`SDD/README.md#L3-L10`). No nombra `Maquetas/`.

## §4 Volumen por carpeta

### §4.1 Vivos y `_legacy` por carpeta

Recuento sobre los listados por dominio de la revisión 9cc8e3a (archivos versionados; el árbol `SDD/` suma 1429 y 9 de ellos son binarios `.png`). Los `_legacy/` se cuentan y ubican; su contenido no se indexa (→ 17).

| Carpeta | Vivos | `_legacy` | Nota | Contenido → |
| --- | ---: | ---: | --- | --- |
| `SDD/README.md` | 1 | — | puntero | este |
| `SDD/Intake/` | 2 | 54 | `_legacy/` en 9 fechas (ver 01 §4.2) | 02 |
| `SDD/Docs/` (raíz) | 2 | 261 | `README.md` y `Handoff-Checkout.md`; `Docs/_legacy/` en ver 01 §4.2 | este |
| `Docs/00-Contexto/` | 5 | 19 | README + 4 documentos | 02, 03 |
| `Docs/01-Necesidades-Negocio/` | 11 | 12 | README, `Necesidades-Negocio.md`, 9 NB | 02 |
| `Docs/Producto/` (raíz) | 5 | 9 | Vista, Pipeline, Plan-Etapa-A, Norma-De-Nomenclatura, Medición PT-02/PT-03 | 04, 12, 03, 14, 11 |
| `Docs/Producto/Adrs/` | 22 | 6 | `ADR-08001..08008`, `ADR-14001..14010`, `14012..14015` | 15 |
| `Docs/Producto/Contratos-Inter-Unidad/` | 10 | 10 | README, 8 `CU-0800N`, `Contratos-Abstractions.md` | 06 |
| `Docs/Producto/11-Documentacion/` | 3 | 2 | README (plan documental), Contrato-Agentes, Bitácora | 18 |
| `Docs/Audit/` | 120 | 4 | 103 `.md` y 17 `.json` | 16, 17 |
| `Docs/Unidades-Entrega/GeometriaFactory-Api/` | 282 | 231 | detalle en ver 01 §6.2 | 04–13 |
| `Docs/Unidades-Entrega/GeometriaFactory-Web/` | 127 | 72 | detalle en ver 01 §6.2 | 04–13 |
| `SDD/Expedientes/` | 142 | — | cinco expedientes (ver 01 §4.3) | 17, 20, 21 |
| `SDD/Maquetas/GeometriaFactory-Web/` | 17 | — | 12 `.html` (índice y pantallas), `assets/` 4, README | 09 |
| **Total `SDD/`** | **749** | **680** | 1429 | |

### §4.2 Archivado por fecha

| `_legacy` | Subcarpeta | Archivos |
| --- | --- | ---: |
| `SDD/Docs/_legacy/` | `2026-08-15-migracion-8.2` | 87 |
| | `2026-08-16-consolidacion-8.5` | 33 |
| | `2026-08-16-consolidacion-m10` | 138 |
| | `2026-08-24` | 1 |
| | `2026-09-13` | 2 |
| `SDD/Intake/_legacy/` | `2026-08-08` | 32 |
| | `2026-08-16` · `2026-08-17` · `2026-08-19` · `2026-08-25` | 2 · 5 · 1 · 1 |
| | `2026-09-12` · `2026-09-13` · `2026-09-15` · `2026-11-03` | 6 · 5 · 1 · 1 |

Además, cada carpeta de categoría lleva su propio `_legacy/` con las copias `-v<X.Y>.md` (los 19 de `00-Contexto`, los 12 de `01-Necesidades-Negocio`, etc.). La convención la declaran los README: ningún archivo vivo lleva sufijo de versión, el sufijo aparece sólo en las copias archivadas (`SDD/Docs/01-Necesidades-Negocio/README.md#L105-L105`, `SDD/Docs/00-Contexto/README.md#L87-L87`).

### §4.3 Expedientes

| Expediente | README | `actuaciones/` | `evidencia/` | Otros | Estado declarado | → |
| --- | ---: | ---: | ---: | --- | --- | --- |
| `0001-Migracion-Normativa-A-13.16` | 1 | 13 | 30 | `propuestas/` 9 | resuelto, procedencia SDD 13.16 (`SDD/Expedientes/0001-Migracion-Normativa-A-13.16/README.md#L1-L7`) | 17 |
| `0002-Capa-De-IA-Pistas-Y-Borrador` | 1 | 13 | 10 | — | en trámite; V1 fusionada y apagada por omisión (`SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L1-L7`) | 20 |
| `0003-DocsAsCode` | 1 | 24 | 2 | — | el README remite al pase del último folio (`SDD/Expedientes/0003-DocsAsCode/README.md#L1-L12`); el folio 024 (PR-P7) dice que sigue PR-P8, el servicio del portal en el repositorio de despliegue (`SDD/Expedientes/0003-DocsAsCode/actuaciones/024-constancia-pr-p7-imagen-del-portal.md#L56-L56`) | 21 |
| `0004-Asistente-De-Conceptos` | 1 | 6 | 20 | — | en trámite; apagado por omisión, fichas en borrador (`SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L1-L7`) | 20 |
| `0005-Dialogo-Destinos-Con-Accion` | 1 | 2 | 8 | — | en trámite (`SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/README.md#L1-L7`) | 17 |

## §5 Los dos ejes y la composición

| Eje | Qué dice | Dónde se fija | Consecuencia documental |
| --- | --- | --- | --- |
| Entrega | 2 unidades: `GeometriaFactory-Api` (principal, `rest-api`) y `GeometriaFactory-Web` (`web-monolith`); ninguna redistribuible | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L137-L145`; `SDD/Docs/README.md#L50-L57` | El árbol documental cuelga de la **unidad de entrega** desde la migración 6.0 → 8.6 (`SDD/Docs/README.md#L123-L123`) |
| Construcción | 7 proyectos de código en `GeometriaFactory.sln` | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L147-L165`; detalle → 04 | Los proyectos no tienen árbol propio: `Domain`, `Application`, `Infrastructure`, `Contracts` se consolidan en `Api`; `Visor` en `Web` |
| Composición | qué proyecto compone qué unidad | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L167-L177` | `Contracts` es el único compartido: alcanza a las dos entregas |

La arista `Web → Api` vive en el grafo de integración, no en el de compilación (`SDD/Docs/README.md#L73-L73`). Las tres reglas de arquitectura de nivel producto (`RA-01`, `RA-02`, `RA-03`) salen de la restricción de red del intake §14 (`SDD/Docs/README.md#L75-L75`; contenido → 04).

## §6 Categorías: ámbito, versión y destino

### §6.1 Cadena de especificación

Orden canónico: 00 visión y alcance → 01 necesidades → 02 casos de uso y reglas → 03 experiencia de uso → 05 arquitectura y decisiones → 06 historias y tareas → 07 plan → 08 calidad → 09 canalización y publicación → 10 ejemplos → 11 cuerpo documental (`SDD/Docs/README.md#L125-L125`).

La categoría **04 (`04-Prompts-AI`) no existe**: el README la declara omitida por gating porque «ninguno usa modelos de lenguaje» (`SDD/Docs/README.md#L125-L125`, `SDD/Docs/README.md#L166-L166`), y el manifiesto mantiene `usa_llm` en false para las dos unidades (`SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L270-L273`, `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L282-L282`). Esa premisa quedó vieja con la capa de IA (ver 01 §12).

### §6.2 Nivel producto

| Categoría | Autor declarado | Versión · estado · fecha del README | Upstream | Downstream | Contenido → |
| --- | --- | --- | --- | --- | --- |
| 00-Contexto | AG-00 actuando también como AG-01 | 1.4 · Aprobado · 2026-08-10 (`SDD/Docs/00-Contexto/README.md#L5-L10`) | intake §2, §4.2, §13; manifiesto §5 (`equipo_n`) | 01, 02, 03, 05, 07, 09, 10 | 02, 03 |
| 01-Necesidades-Negocio | AG-01 | 1.2 · Aprobado · 2026-08-09 (`SDD/Docs/01-Necesidades-Negocio/README.md#L7-L12`) | `Necesidades-Negocio.md`; Visión §2; `00-Contexto/README.md` §4 | 02, 06, 07, 08 | 02 |
| Producto · Vista | AG-05 | 1.11 · Aprobado · 2026-09-13 (`SDD/Docs/Producto/Vista-Producto.md#L5-L11`) | manifiesto §1.2–§5; intake §13–§14 | 06, 08, 09, 11; Pipeline; `Docs/README.md` | 04 |
| Producto · Pipeline | AG-09 | 1.9 · Aprobado · 2026-09-13 (`SDD/Docs/Producto/Pipeline-Producto.md#L5-L11`) | manifiesto §2–§4; intake §13, §15, §17 P.7–P.8; las `09-Devops` | 11 de producto; `Docs/README.md` | 12 |
| Producto · Contratos-Inter-Unidad | — | 1.0 · Vigente · 2026-08-15 (`SDD/Docs/Producto/Contratos-Inter-Unidad/README.md#L3-L10`) | `Rules-Arquitectura-Tecnica.md` §2.1 | las dos unidades | 06 |
| Producto · 11-Documentacion | AG-11 | 1.4 · **Propuesto** · 2026-08-11; frontmatter `status: Vigente`, `version: "1.3"` (`SDD/Docs/Producto/11-Documentacion/README.md#L1-L26`) | manifiesto 1.3, intake 1.26, Vista 1.2, Pipeline 1.0 | 11 de cada unidad | 18 |
| Audit | auditor independiente | carpeta, sin README de categoría (`SDD/Docs/README.md#L100-L100`) | no declarado | no declarado | 16, 17 |

El mapa del README raíz da como responsables, en la forma de cinco dígitos, `AG-00000`, `AG-00010`, `AG-00050/AG-00090/AG-00110` y el rango `AG-00020 a AG-00110` para las unidades (`SDD/Docs/README.md#L97-L102`); las cabeceras de categoría conservan la forma de dos dígitos (ver 01 §12).

### §6.3 Por unidad de entrega

Vivos / `_legacy` por recuento de la revisión; versión, estado y fecha de la cabecera de cada README.

| Categoría | `Api` vivos/legacy | README `Api` | `Web` vivos/legacy | README `Web` | Contenido → |
| --- | --- | --- | --- | --- | --- |
| 02-Especificacion-Funcional | 39 / 72 | 3.0 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/02-Especificacion-Funcional/README.md#L6-L8`) | 14 / 11 | 2.0 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/README.md#L5-L7`) | 05 (Api), 09 (Web) |
| 03-UX-UI-DX | 5 / 18 | 2.0 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/README.md#L6-L8`) | 23 / 16 | 2.0 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/README.md#L5-L7`) | 06 (DX), 09 (UX) |
| 05-Arquitectura-Tecnica | 52 / 6 | 2.4 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/README.md#L6-L8`) | 30 / 3 | 2.1 · Aprobado · 2026-09-12 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/README.md#L6-L8`) | 04, 10, 15 |
| 06-Backlog-Tecnico | 153 / 119 | 2.2 · Aprobado · 2026-09-12 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/06-Backlog-Tecnico/README.md#L6-L8`) | 34 / 33 | 2.0 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/06-Backlog-Tecnico/README.md#L6-L8`) | 03 |
| 07-Plan-Sprint | 2 / 6 | 2.2 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/07-Plan-Sprint/README.md#L6-L8`) | 2 / 1 | 2.0 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/07-Plan-Sprint/README.md#L6-L8`) | 03 |
| 08-Calidad-Y-Pruebas | 9 / 1 | 2.1 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/README.md#L6-L8`) | 11 / 1 | 2.1 · Aprobado · 2026-09-02 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/README.md#L6-L8`) | 11 |
| 09-Devops | 6 / 9 | 2.4 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/README.md#L6-L8`) | 7 / 7 | 2.4 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/README.md#L6-L8`) | 12 |
| 10-Examples | 15 / 0 | 2.1 · Aprobado · 2026-09-13 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L6-L8`) | 5 / 0 | 2.1 · Aprobado · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L6-L8`) | 13 |
| 11-Documentacion | 1 / 0 | 2.0 · **Propuesto** · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L22-L24`) | 1 / 0 | 2.0 · **Propuesto** · 2026-08-16 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L22-L24`) | 18 |

El estado del corpus por categoría lo publica `Docs/README.md` §7.1: todas «Aprobado» salvo 04 (omitida) y 11 (remite a la cabecera de cada README) (`SDD/Docs/README.md#L160-L174`).

## §7 Autoridad: quién manda sobre quién

### §7.1 Jerarquía

```text
PRODUCT-INTAKE (5.2)                         origen de toda prioridad, exclusión, target y criterio
  └─ PRODUCT-MANIFEST (7.1)                  derivado por el orquestador; composición, grafos, flags
       ├─ Docs/README.md (2.9)               refleja intake y manifiesto; publica estado, no lo replica
       ├─ Producto/Vista-Producto.md (1.11)  mapa, grafo, contratos, riesgos; referencia, no reescribe
       ├─ Producto/Pipeline-Producto.md (1.9) orquesta por encima de cada Pipeline-CI-CD; no lo duplica
       └─ 00 → 01 → Unidades-Entrega/<unidad>/02..11
Fuentes únicas transversales: changelog.md (avance), 00-Contexto/Roadmap-Producto.md (roadmap),
Vista-Producto.md (magnitudes). Handoff-Checkout.md: registro, nunca fuente de estado.
```

| Regla | Enunciado | Fuente |
| --- | --- | --- |
| Reflejo sin réplica | El README raíz refleja el manifiesto y el intake vigentes y no replica sus versiones | `SDD/Docs/README.md#L14-L14` |
| Nada se origina en 00 ni en 01 | Ninguna prioridad, exclusión, fecha, target ni criterio nace en 00 o 01: todo deriva del intake | `SDD/Docs/00-Contexto/README.md#L82-L82`; `SDD/Docs/01-Necesidades-Negocio/README.md#L100-L100` |
| Glosario raíz | `Vision-Producto.md` §9 es el glosario raíz; 02 y 03 referencian, no redefinen | `SDD/Docs/00-Contexto/README.md#L39-L39` |
| Generación | La generan subagentes del framework por fases; cada fase cierra con auditoría independiente; detención obligatoria entre fases | `SDD/Docs/README.md#L140-L140` |
| Obligaciones del que interviene | abrir la fuente original antes de citarla; contar sobre el instrumento; declarar lo no decidido | `SDD/Docs/README.md#L142-L142` |
| Satélites no emitidos | `CHANGELOG.md` (apartamiento declarado; el registro es `changelog.md` de la raíz), `CONTRIBUTING.md`, `LICENSE.md` | `SDD/Docs/README.md#L144-L152` |
| Avance de construcción | única fuente: `changelog.md` raíz; el README publica, no replica | `SDD/Docs/README.md#L193-L193` → 03 |
| Magnitudes | viven contadas en `Vista-Producto.md`; el README dejó de replicarlas | `SDD/Docs/README.md#L197-L199` |
| Roadmap | única fuente: `00-Contexto/Roadmap-Producto.md` | `SDD/Docs/README.md#L199-L199` → 03 |
| Flags inmutables | un cambio de flag obliga a retroceder a la fase más temprana afectada | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L288-L290` |
| Contrato de agentes | si `AGENTS.md` y `Contrato-Agentes.md` divergen, manda el contrato | `AGENTS.md#L4-L4` → 18 |

### §7.2 El manifiesto como composición documental

| Sección | Qué gobierna en el corpus | Fuente |
| --- | --- | --- |
| §1 Bloque de producto | `Nombre-Producto`, `Slug-Producto` (`Fabrica-De-Geometria`, único derivado), `Raiz-Codigo` (`GeometriaFactory`), `Artefacto-Agrupacion` (`GeometriaFactory.sln`), unidad principal; versión 7.1, origen intake 5.0 | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L9-L24` |
| §1.1 Procedencia | SDD 13.16 tras la octava migración (13.7 → 13.16) | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L28-L32` → 17 |
| §1.2 Perfil de nombres | convención por ecosistema | → 14 |
| §2.A–§2.C, §2.1 | unidades, proyectos, matriz de composición, regla de nombres | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L132-L182` |
| §3 Los dos grafos | compilación e integración | → 04 |
| §4 Validaciones bloqueantes | resultado de las validaciones sobre las unidades de entrega | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L237-L240` → 04 |
| §5 Flags | por unidad de entrega; condicionan qué categorías se emiten (04 omitida por `usa_llm`) | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L255-L286` |
| §6 Control de cambios | historial, de la más reciente a la más vieja: la primera fila es la 7.1 del 2026-09-13 | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L294-L298` |

## §8 Los documentos de nivel producto de este dominio

### §8.1 `00-Contexto/README.md`

| Punto | Contenido | Fuente |
| --- | --- | --- |
| Ámbito | nivel producto, inicio de la cadena: sin upstream más allá del intake | `SDD/Docs/00-Contexto/README.md#L27-L27` |
| Documentos | Visión, Alcance, Roadmap (fases `a`–`h` más tramo `i…`, sin fechas), Compatibilidad, README | `SDD/Docs/00-Contexto/README.md#L29-L35` |
| Orden de lectura | Visión → Alcance → Roadmap → Compatibilidad (esta, suelta: insumo de 09) | `SDD/Docs/00-Contexto/README.md#L37-L42` |
| Omisión | `Acuerdo-Equipo.md` no se genera por `equipo_n = 1`; tabla de dónde vive cada contenido que habría cubierto | `SDD/Docs/00-Contexto/README.md#L44-L63` |
| Stakeholders | cinco papeles; PO, responsable técnico, único desarrollador y administrador son la misma persona | `SDD/Docs/00-Contexto/README.md#L65-L77` |
| Vocabulario | «proyecto» a secas no se usa; `Pendiente` siempre calificado | `SDD/Docs/00-Contexto/README.md#L81-L86` → 14 |

### §8.2 `01-Necesidades-Negocio/README.md`

| Punto | Contenido | Fuente |
| --- | --- | --- |
| Punto de entrada | `Necesidades-Negocio.md` (índice maestro), no el README | `SDD/Docs/01-Necesidades-Negocio/README.md#L30-L36` |
| Catálogo | `NB-00001` a `NB-00009`, ocho Must Have y `NB-00008` Should Have | `SDD/Docs/01-Necesidades-Negocio/README.md#L38-L50` → 02 |
| Dependencias | grafo acíclico, máximo tres dependencias; `NB-00001` y `NB-00008` sin dependencias | `SDD/Docs/01-Necesidades-Negocio/README.md#L52-L66` |
| Orden de lectura | índice → 1–2 → 3 → 4, 5, 6 → 7 → 9; `NB-00008` suelta | `SDD/Docs/01-Necesidades-Negocio/README.md#L68-L78` |
| RACI | por papel, no por nombre; revisor = PO en el punto de control de cada etapa | `SDD/Docs/01-Necesidades-Negocio/README.md#L80-L96` |

### §8.3 `Producto/Vista-Producto.md`

Se sitúa por encima de la arquitectura de cada proyecto y no la duplica; ninguna decisión se toma ni se reabre en ella (`SDD/Docs/Producto/Vista-Producto.md#L31-L37`).

| Sección | Qué da | Fuente | Detalle → |
| --- | --- | --- | --- |
| §1.1 Estado real de cierre | fases A a G de especificación, cada una con su informe de auditoría | `SDD/Docs/Producto/Vista-Producto.md#L41-L54` | 16 |
| §1.1 Magnitudes | tabla de magnitudes «contadas sobre el instrumento» (proyectos, aristas, CU, RN, ADR, contratos, puntos de acceso, códigos, sondas) | `SDD/Docs/Producto/Vista-Producto.md#L60-L77` | 04, 06 |
| §2 Mapa de proyectos | siete proyectos, identidad, stack, rol, unidad que componen | `SDD/Docs/Producto/Vista-Producto.md#L81-L97` | 04 |
| §3 Grafo | 8 aristas de dos clases (7 referencias de proyecto + insumo `Visor → Web`); orden topológico en 4 niveles | `SDD/Docs/Producto/Vista-Producto.md#L99-L137` | 04 |
| §4 Contratos inter-proyecto | seis contratos de superficie; no se emite `Contratos-Inter-Proyecto.md` | `SDD/Docs/Producto/Vista-Producto.md#L179-L192` | 06 |
| §5 Decisiones de nivel producto | `RA-01` a `RA-03` como normativa recibida del intake | `SDD/Docs/Producto/Vista-Producto.md#L196-L212` | 04, 15 |
| §6 Cross-cutting | formato de errores, frontera, intercambio, correos, unidad de trabajo, versiones, correlación | `SDD/Docs/Producto/Vista-Producto.md#L214-L226` | 04, 06 |
| §7 Riesgos de integración | `RI-01` a `RI-06` | `SDD/Docs/Producto/Vista-Producto.md#L228-L239` | 04 |
| §8 Trazabilidad | contrato ↔ arista del manifiesto | `SDD/Docs/Producto/Vista-Producto.md#L241-L256` | 06 |

### §8.4 `Producto/Pipeline-Producto.md`

Orquesta la construcción y la publicación por encima del `Pipeline-CI-CD.md` de cada unidad: lo referencia, no lo duplica; el producto no publica ningún paquete (`SDD/Docs/Producto/Pipeline-Producto.md#L31-L37`).

| Sección | Qué da | Fuente |
| --- | --- | --- |
| §2 Orden de construcción | 4 niveles topológicos; nivel 0 Domain, Contracts, Visor | `SDD/Docs/Producto/Pipeline-Producto.md#L41-L54` |
| §3 Matriz de build | dos unidades desplegables, tres artefactos que salen (imagen, publicación del front, bundle del visor) | `SDD/Docs/Producto/Pipeline-Producto.md#L56-L74` |
| §4 Coordinación | ninguna arista se resuelve por paquete; `Visor → Web` por el target `BuildVisor` | `SDD/Docs/Producto/Pipeline-Producto.md#L115-L133` |
| §5 Versionado | lockstep de hecho, etiqueta por etapa cerrada | `SDD/Docs/Producto/Pipeline-Producto.md#L135-L151` |
| §6 Gate de integración | batería de integración y puertas `PT-01` a `PT-05` | `SDD/Docs/Producto/Pipeline-Producto.md#L153-L167` |
| §7 Rollback | inverso al de construcción; el código vuelve atrás y el almacén no | `SDD/Docs/Producto/Pipeline-Producto.md#L169-L185` |
| §9 Puntos abiertos | seis filas, tres abiertas y tres cerradas | `SDD/Docs/Producto/Pipeline-Producto.md#L204-L217` |

Contenido operativo → 12; puertas técnicas → 11.

### §8.5 `Producto/Contratos-Inter-Unidad/README.md`

Contratos que las dos unidades se prometen **en runtime** (`Api` expone, `Web` consume por HTTP); viven a nivel producto porque `Contracts` es compartido y no tiene unidad dueña (`SDD/Docs/Producto/Contratos-Inter-Unidad/README.md#L14-L30`). Ocho contratos `CU-08001` a `CU-08008` más `Contratos-Abstractions.md`; conservan el prefijo `CU-` aunque no son casos de uso (`SDD/Docs/Producto/Contratos-Inter-Unidad/README.md#L32-L53`). Sus cinco decisiones viven en `Producto/Adrs/` (`SDD/Docs/Producto/Contratos-Inter-Unidad/README.md#L55-L60`). Contenido → 06.

### §8.6 `Producto/11-Documentacion/README.md` (plan documental)

| Punto | Contenido | Fuente |
| --- | --- | --- |
| Qué es | Momento 1: índice del cuerpo documental de entrega; no redacta ni decide | `SDD/Docs/Producto/11-Documentacion/README.md#L65-L71` |
| Matriz de ruteo | rol de intervención × intención → documento | `SDD/Docs/Producto/11-Documentacion/README.md#L73-L93` |
| Artefactos de producto | 7: el propio README (vigente); Visión General, Inicio Rápido y Despliegue (planificados); Bitácora, Contrato-Agentes y `AGENTS.md` (vigentes, «tres de los siete ya están emitidos») | `SDD/Docs/Producto/11-Documentacion/README.md#L101-L115` |
| Recuento | 72 artefactos planificados, por proyecto de código | `SDD/Docs/Producto/11-Documentacion/README.md#L139-L151` |
| Gating | omisiones con su regla y flag | `SDD/Docs/Producto/11-Documentacion/README.md#L155-L165` |
| Lectura por rol | integrador, mantenedor, operador, agente de IA | `SDD/Docs/Producto/11-Documentacion/README.md#L169-L176` |
| Puntos heredados | registrados sin resolver | `SDD/Docs/Producto/11-Documentacion/README.md#L190-L201` |

Contenido de la categoría 11 → 18.

## §9 Documento superado: `Handoff-Checkout.md`

| Campo | Valor | Fuente |
| --- | --- | --- |
| Versión / fecha / autor | 1.10 · 2026-08-12 · Orquestador SDD (`Master-Prompt.md` 5.2 §12) | `SDD/Docs/Handoff-Checkout.md#L5-L9` |
| Estado real | **Superado** por la migración 6.0 → 8.6: describe siete proyectos de código, doce CU en `Api` y `RN-01..16`; hoy son dos unidades, nueve CU en `Api` y `RN-02001..02016` | `SDD/Docs/Handoff-Checkout.md#L15-L20` |
| Por qué no se reconectó | reescribir identificadores con recuentos viejos afirmaría cosas nunca ciertas (hallazgo M-08) | `SDD/Docs/Handoff-Checkout.md#L22-L26` |
| Dónde está hoy lo que inventariaba | composición → manifiesto §2; inventario por categoría → Vista; CU de `Api` → su README de 02; archivado → README de `_legacy/`; migración → su informe | `SDD/Docs/Handoff-Checkout.md#L28-L36` |
| Por qué se conserva | es el registro del check-out exigido antes del traspaso a codificación | `SDD/Docs/Handoff-Checkout.md#L38-L40` |

Estructura (sólo ubicación): §1 proyectos, §2 documentos por proyecto, §3 trazabilidad, §4 ítems del Sprint 1, §5 audits, §6 decisiones pendientes, §7 flags, §8 línea de base, §9 plan de 11, §10 contratos de verificación, §11 divergencias, §12 control de cambios (`SDD/Docs/Handoff-Checkout.md#L44-L60`). **No usar como fuente de estado.**

## §10 Orden de lectura

### §10.1 Por rol (README raíz)

| Rol | Orden | Por qué |
| --- | --- | --- |
| Product Owner (el docente) | 00 → 01 → 06 → 07 | visión, necesidades y compromiso por etapa antes de aprobar un punto de control |
| Desarrollador que retoma | 00 → `Producto/Vista-Producto.md` → 02 → 05 → 10 → 11 | el mapa entero antes de entrar por un proyecto |
| Auditor o QA | 02 → 08 → `Audit/` | criterios y matriz, luego lo ya revisado |
| Operador, cuando haya sistema que operar | `Producto/Pipeline-Producto.md` → 09 del proyecto de código que despliega → 11 | el despliegue es conjunto |

Advertencia común: ningún rol empieza por la categoría de un proyecto suelto (`SDD/Docs/README.md#L129-L136`).

### §10.2 Por rol (plan documental de 11)

Integrador: Visión General → Conceptos → Onboarding → Referencia-Api → Troubleshooting; mantenedor: Visión General → Recorrido-Codigo → Guía de contribución; operador: Inicio Rápido → Contenedor → Despliegue → Runbook → Bitácora; agente: `AGENTS.md` → Recorrido-Codigo → Guía de contribución (`SDD/Docs/Producto/11-Documentacion/README.md#L169-L176`). Varios de esos destinos siguen planificados; `AGENTS.md` ofrece los reemplazos vigentes por intención (`AGENTS.md#L86-L96`).

### §10.3 Para una IA que entra al corpus

```text
SDD/README.md (puntero)
  → SDD/Docs/README.md (§2 ejes, §4 mapa, §7 estado)
  → SDD/Intake/PRODUCT-MANIFEST-…md (§2 composición, §5 flags)
  → SDD/Docs/Producto/Vista-Producto.md (mapa, grafo, magnitudes)
  → la categoría de la unidad que toque (Unidades-Entrega/<unidad>/NN-…)
Estado vigente: changelog.md y 00-Contexto/Roadmap-Producto.md (→ 03), nunca Handoff-Checkout.md.
Capa de IA: ai-layer/ y Expedientes 0002/0004 (→ 20). Portal y documentación como código: docs-as-code/ (→ 21).
```

## §11 Responsables y numeración de roles

| Rol | Responsable | Canal |
| --- | --- | --- |
| Product Owner | docente de Programación 2 | punto de control de cada etapa, OK explícito |
| Lead técnico | el mismo docente, asistido por agente de IA | el PR de la etapa, que es el punto de control |
| Auditoría | auditor independiente, desde cero en cada fase | `Docs/Audit/` |
| Dueño del problema | la cátedra | consultivo, vía PO |

Fuente: `SDD/Docs/README.md#L258-L265`. Roles `AG` en cinco dígitos desde la migración 10.0 → 13.3 (framework 12.0): `AG-00` → `AG-00000`, `AG-01` → `AG-00010`…; el rango `AG-00020 a AG-00110` incluye `AG-00031`, el subagente de fase (`SDD/Docs/README.md#L104-L115`). La fila 1.0 del control de cambios conserva `AG-ROOT` como registro histórico (`SDD/Docs/README.md#L117-L121`).

### §11.1 Ubicaciones remitidas

| Ubicación | Qué es (sólo ubicación) | Índice |
| --- | --- | --- |
| `SDD/Intake/` | intake 5.2 y manifiesto 7.1 vigentes | 02 |
| `SDD/Docs/Audit/` | 120 vivos: 103 informes `.md` y 17 registros `.json` | 16, 17 |
| `SDD/Docs/Producto/Adrs/` y `*/05-Arquitectura-Tecnica/Adrs/` | ADR | 15 |
| `SDD/Docs/Producto/Norma-De-Nomenclatura.md` y `Docs/README.md` §9 (21 términos) | vocabulario | 14 |
| `SDD/Docs/README.md` §7–§8 | estado y puntos abiertos | 03 |
| `SDD/Maquetas/GeometriaFactory-Web/` | maquetas aprobadas por el PO el 2026-08-11 (`SDD/Maquetas/GeometriaFactory-Web/README.md#L9-L9`) | 09 |
| `SDD/Expedientes/0001-…`, `0005-…` | migración a 13.16; diálogo de destinos | 17 |
| `SDD/Expedientes/0002-…`, `0004-…`, `ai-layer/` | capa de IA: pistas, borrador, asistente de conceptos | 20 |
| `SDD/Expedientes/0003-DocsAsCode/`, `docs-as-code/`, `.docs-guard/` | documentación como código, portal y sus controles | 21 |
| `AGENTS.md`, `Producto/11-Documentacion/` | forma de trabajo y agentes | 18 |

## §12 Divergencias y no verificable

### §12.1 Doc contra código o contra otra fuente

| # | Divergencia | Citas |
| --- | --- | --- |
| D-1 | **La 04 y `usa_llm` quedaron viejos.** El README raíz omite `04-Prompts-AI` porque «ninguno usa modelos de lenguaje» y el manifiesto 7.1 mantiene `usa_llm` false; pero el intake 5.2 (2026-11-03) incorpora F-27, cuyas pistas «las redacta un modelo de lenguaje» (construida con el flag apagado), hay ADR de producto sobre el acceso al modelo (`ADR-14007`) y el código tiene opciones de servidor y modelo, vacías por omisión. Matiz: el manifiesto deriva `usa_llm` de las subsecciones P.10/P.11, que la 5.2 no tocó (sólo §4) | `SDD/Docs/README.md#L125-L125`; `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L282-L282`; `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183`; `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1964-L1964`; `SDD/Docs/Producto/Adrs/ADR-14007-El-Acceso-Al-Modelo-Es-IChatClient-Con-OllamaSharp-En-La-Composicion.md#L1-L7`; `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L28-L32` |
| D-2 | **Manifiesto no re-derivado del intake vigente.** Declara origen en el intake 5.0 (§13.1–§13.3), y el vigente es 5.2. Las 5.1 y 5.2 cambiaron §10 y §4, no §13, pero el fundamento de `requiere_compliance` cita §10 (ver D-3). Inferencia: si una re-derivación cambia un flag, la regla de flags inmutables obliga a retroceder a la fase más temprana afectada | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L18-L18`; `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L17-L18`; `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L288-L290` |
| D-3 | `requiere_compliance` false con el fundamento «intake §10 declara que no aplica ninguna normativa», cuando el intake 5.1 declaró que aplica la Ley 25.326 | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L266-L266`; `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1965-L1965` |
| D-4 | **Visor y la solución.** El README raíz dice que `Visor` no tiene solución de código; el manifiesto §2.B, la Vista y `GeometriaFactory.sln` lo incluyen | `SDD/Docs/README.md#L71-L71`; `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L149-L149`; `SDD/Docs/Producto/Vista-Producto.md#L89-L89`; `GeometriaFactory.sln#L26-L26` |
| D-5 | **«No hay `Producto/Adrs/`».** La Vista 1.11 lo afirma y habla de 45 ADR, todas internas a un proyecto; la carpeta existe con 22 ADR vivas y el README de contratos inter-unidad remite a ella | `SDD/Docs/Producto/Vista-Producto.md#L198-L198`; `SDD/Docs/Producto/Contratos-Inter-Unidad/README.md#L57-L60` |
| D-6 | **Versionado de rutas.** Vista §6 y Pipeline §5 dicen que no se versionan las rutas; el README raíz registra en su fila 2.7 que la superficie pública se versiona por `/v{MAJOR}/` (`ADR-00010`) y cierra la etapa `k` con el contrato bajo `/v1/` | `SDD/Docs/Producto/Vista-Producto.md#L225-L225`; `SDD/Docs/Producto/Pipeline-Producto.md#L145-L145`; `SDD/Docs/README.md#L273-L273`; `SDD/Docs/README.md#L191-L191` |
| D-7 | **Herramienta de versión.** Pipeline §5 la da por no elegida (diferida a `i`); el README raíz y `Directory.Build.props` muestran MinVer | `SDD/Docs/Producto/Pipeline-Producto.md#L151-L151`; `SDD/Docs/README.md#L191-L191`; `Directory.Build.props#L40-L44` |
| D-8 | **«No hay código».** Pipeline §1 y el plan de 11 §6 dicen que la Fase I no arrancó y no hay código; el README raíz declara etapas `a`–`h` cerradas | `SDD/Docs/Producto/Pipeline-Producto.md#L39-L39`; `SDD/Docs/Producto/11-Documentacion/README.md#L188-L188`; `SDD/Docs/README.md#L182-L189` |
| D-9 | La 11 de producto y el portal: el plan documental sigue con Visión General, Inicio Rápido y Despliegue «Planificado» y no menciona `docs-as-code/` ni el portal (ninguna aparición de «portal» ni de `docs-as-code` en el archivo) (→ 21) | `SDD/Docs/Producto/11-Documentacion/README.md#L101-L113` |

### §12.2 Contradicciones internas del corpus

| # | Contradicción | Citas |
| --- | --- | --- |
| C-1 | El README raíz dice reflejar el manifiesto **2.2** §2.A–§2.C (el vigente es 7.1), contra su propia cabecera que dice no replicar versiones | `SDD/Docs/README.md#L46-L46`; `SDD/Docs/README.md#L14-L14` |
| C-2 | **Casos de uso.** README raíz: `Api` nueve y `Web` diez (lo que coincide con `CU-00021..00029` y `CU-10001..10010`); Vista: 48 = 23 + 17 + 8; Vista §8: «once de los doce» | `SDD/Docs/README.md#L197-L197`; `SDD/Docs/Producto/Vista-Producto.md#L66-L66`; `SDD/Docs/Producto/Vista-Producto.md#L254-L254` |
| C-3 | Vista: 45 ADR en §1 y §5, 50 en la tabla de magnitudes; 16 sondas en la tabla y «19 sondas» en el párrafo siguiente | `SDD/Docs/Producto/Vista-Producto.md#L35-L35`; `SDD/Docs/Producto/Vista-Producto.md#L69-L69`; `SDD/Docs/Producto/Vista-Producto.md#L77-L79` |
| C-4 | Quality gates: Vista 26 identificadores únicos por unidad; Pipeline 77 por proyecto de código. Son dos criterios de conteo, no necesariamente un error, pero ninguno de los dos documentos los concilia | `SDD/Docs/Producto/Vista-Producto.md#L76-L76`; `SDD/Docs/Producto/Pipeline-Producto.md#L202-L202` |
| C-5 | Umbrales `[ASUNCIÓN]`: el Pipeline los da por abiertos; el README raíz, cerrados por `D1` el 2026-08-26, salvo el caudal, que sigue provisorio | `SDD/Docs/Producto/Pipeline-Producto.md#L214-L214`; `SDD/Docs/README.md#L214-L214` |
| C-6 | Plan de 11 §7 lista como abiertos el cuarto puerto, el umbral de fluidez del visor y el alcance de la colección; el README raíz los da por cerrados (`IAccountRepository`; NO APLICA el 2026-08-30; ocho escenarios el 2026-08-12) | `SDD/Docs/Producto/11-Documentacion/README.md#L197-L199`; `SDD/Docs/README.md#L218-L220` |
| C-7 | Plan de 11: cabecera 1.4 con fecha 2026-08-11 pero frontmatter `version: "1.3"`, y la fila 1.4 es del 2026-08-31; el resumen dice que ningún artefacto tiene contenido mientras §3.1 da tres emitidos y vigentes | `SDD/Docs/Producto/11-Documentacion/README.md#L8-L8`; `SDD/Docs/Producto/11-Documentacion/README.md#L22-L24`; `SDD/Docs/Producto/11-Documentacion/README.md#L213-L213`; `SDD/Docs/Producto/11-Documentacion/README.md#L43-L43`; `SDD/Docs/Producto/11-Documentacion/README.md#L111-L115` |

### §12.3 Obsoletos

| # | Obsoleto | Citas |
| --- | --- | --- |
| O-1 | `00-Contexto/README.md` §1 lista Visión 1.3, Alcance 1.4, Roadmap 1.4 y Compatibilidad 1.1 en estado «Propuesto»; las cabeceras vivas dicen 1.7, 1.7, 1.16 y 1.6, todas «Aprobado». La misma tabla se da a sí misma «Propuesto, versión 1.4» contra su cabecera «Aprobado» | `SDD/Docs/00-Contexto/README.md#L31-L35`; `SDD/Docs/00-Contexto/README.md#L5-L6`; `SDD/Docs/00-Contexto/Vision-Producto.md#L5-L7`; `SDD/Docs/00-Contexto/Alcance-Producto.md#L5-L7`; `SDD/Docs/00-Contexto/Roadmap-Producto.md#L5-L7`; `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L5-L7` |
| O-2 | `01-Necesidades-Negocio/README.md` §2 da las nueve NB en «Propuesto»; las cabeceras de las nueve fichas dicen «Aprobado» (p. ej. `NB-00001`) y el README raíz da la categoría 01 «Aprobado» | `SDD/Docs/01-Necesidades-Negocio/README.md#L42-L50`; `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00001-Control-De-Admision-Al-Laboratorio.md#L8-L8`; `SDD/Docs/README.md#L163-L163` |
| O-3 | Las cabeceras de 00, 01, Vista y Pipeline conservan la forma de dos dígitos (`AG-00`, `AG-01`, `AG-05`, `AG-09`, `AG-11`) que el mapa del README raíz ya migró a cinco | `SDD/Docs/00-Contexto/README.md#L8-L8`; `SDD/Docs/01-Necesidades-Negocio/README.md#L10-L10`; `SDD/Docs/Producto/Vista-Producto.md#L8-L8`; `SDD/Docs/Producto/Pipeline-Producto.md#L8-L8`; `SDD/Docs/Producto/11-Documentacion/README.md#L25-L25`; `SDD/Docs/README.md#L104-L107` |
| O-4 | READMEs de unidad con recuentos previos a la consolidación: `Api/10` declara cobertura de «doce casos de uso: 12 de 12» y la cabecera de `Api/03` toma de upstream «doce casos de uso»; la unidad tiene nueve | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L78-L78`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/03-UX-UI-DX/README.md#L11-L11`; `SDD/Docs/README.md#L197-L197` |
| O-5 | El README raíz §8 fija el estado de puntos abiertos «al 2026-08-31»; su última emisión es 2.9 del 2026-09-13 y no registra nada posterior (capa de IA, portal) | `SDD/Docs/README.md#L205-L205`; `SDD/Docs/README.md#L5-L8` |
| O-6 | El cuadro de reemplazos de `Handoff-Checkout.md` cita el manifiesto **2.1** y el README de `Api/02` **2.0** (hoy 7.1 y 3.0); es un registro y no se corrige, pero sus versiones no sirven como vigentes | `SDD/Docs/Handoff-Checkout.md#L32-L34` |
| O-7 | El README de `Contratos-Inter-Unidad` (1.0, 2026-08-15) habla de «las cinco decisiones» de `Contracts` en `Producto/Adrs/`; hoy hay ocho `ADR-0800N`, y `ADR-08006` a `ADR-08008` son del 2026-08-16 (→ 15) | `SDD/Docs/Producto/Contratos-Inter-Unidad/README.md#L57-L60`; `SDD/Docs/Producto/Adrs/ADR-08006-El-Visor-Recibe-Piezas-Reconstruidas-Y-No-El-Texto.md#L6-L7` |

### §12.4 No verificable

- **Resuelto en la 5.0 (ver 19 §3.10):** qué cuenta la Vista como «casos de uso». Los 48 = 23 + 17 + 8 son todos los archivos `CU-*` vivos de cada unidad: en `Api`, 9 de `02-Especificacion-Funcional/Casos-De-Uso/`, 13 de `05-Arquitectura-Tecnica/Operaciones-Internas/` y 1 de `10-Examples/`; en `Web`, 10 de `02-Especificacion-Funcional/Casos-De-Uso/` y 7 de `05-Arquitectura-Tecnica/Contrato-Componente-Visor/`; en Producto, los 8 de `Contratos-Inter-Unidad/` (recuento por `git ls-tree` en 9cc8e3a). La cifra cuadra; lo que no cuadra es la carpeta que la Vista nombra como fuente, que sólo tiene 9 y 10 (`SDD/Docs/Producto/Vista-Producto.md#L66-L66`).
- El estado de `EXP-0003` no está en su README, que remite al pase del último folio (`SDD/Expedientes/0003-DocsAsCode/README.md#L12-L12`); el folio 024 lo da: sigue PR-P8 (`SDD/Expedientes/0003-DocsAsCode/actuaciones/024-constancia-pr-p7-imagen-del-portal.md#L56-L56`). Detalle → 21.
- **No verificado:** si la omisión de la 04 se va a revisar; ningún documento de este dominio lo declara. El trámite de la capa de IA está en `EXP-0002` y `EXP-0004` (→ 20).

## §13 Fuentes

- `SDD/README.md`
- `SDD/Docs/README.md`
- `SDD/Docs/Handoff-Checkout.md`
- `SDD/Docs/00-Contexto/README.md`
- `SDD/Docs/01-Necesidades-Negocio/README.md`
- `SDD/Docs/Producto/Vista-Producto.md`
- `SDD/Docs/Producto/Pipeline-Producto.md`
- `SDD/Docs/Producto/Contratos-Inter-Unidad/README.md`
- `SDD/Docs/Producto/11-Documentacion/README.md`
