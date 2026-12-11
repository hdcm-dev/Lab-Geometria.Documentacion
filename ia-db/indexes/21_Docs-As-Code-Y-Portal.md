# 21 · Docs-as-code: portal, ayuda, controles y guarda documental

> **Propósito:** Ubicar el sistema de documentación como código de Lab-Geometria (Fábrica de Geometría): las piezas escritas a mano de `docs-as-code/`, la copia con huella de `docs-guard`, la compuerta de docs y su carril programado, el portal MkDocs con su capa para agentes y su imagen nginx, y el expediente 0003 que lo decidió.
> **Fuente primaria:** `docs-as-code/**`, `.docs-guard/**`, `docker/docs/**`, `scripts/docs-local.sh`, `scripts/docs-portal.sh`, `.github/workflows/docs.yml`, `.github/workflows/docs-programado.yml` y `SDD/Expedientes/0003-DocsAsCode/**`. Rutas relativas a la raíz del repositorio `Lab-Geometria`.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** la instantánea `docs-as-code/api/openapi-v1.json`, su extracción y la superficie HTTP (→ 06); el glosario como norma de nombres del producto (→ 14); el asistente de conceptos con modelo, el expediente 0004 y el código que lee las fichas (→ 20); el panorama de CI y `deploy-front-ftp.yml` (→ 12); las pantallas `.razor` y el componente `AyudaDeCampo` (→ 09); el registro general de expedientes y `_legacy/` (→ 17).

---

## §1 Mapa del dominio

### §1.1 Árbol

```
docs-as-code/                      ← parte escrita a mano; fuera de toda imagen del producto
├── README.md                      ← índice FIC-GEO-005
├── ficha-diseno-documental.md     ← A-01, FIC-GEO-001: inventario, D-01..D-18, catálogo de clases, H-01..H-16
├── AUD-geometria.md               ← A-12, AUD-GEO-001: audiencias alumno · docente · consumidor-api
├── esquema-frontmatter.md         ← nota A-03, FIC-GEO-002
├── como-intervenir.md             ← A-06, FIC-GEO-003
├── glosario.md                    ← FIC-GEO-004 (glosario de la ayuda)
├── regla-de-entrega.md            ← RD-GEO-002
├── reglas/RD-01-…, RD-03-…        ← RD-GEO-001, RD-GEO-003
├── punto-de-uso/catalogo.md       ← PU-GEO-001 (catálogo de ayuda por campo)
├── ayuda/conceptos/*.md           ← 9 fichas de concepto (corpus del asistente → 20)
├── api/                           ← CHANGELOG-API (FIC-GEO-007), extraer-openapi.sh, openapi-v1.json (→ 06)
├── controles/                     ← 14 .py (13 controles y el lector catalogo_pu.py), openapi.sh, autoprueba.sh, datos y README (FIC-GEO-006)
└── portal/                        ← mkdocs.yml, publicar.yml, preparar.py, referencia_api.py, agentes.py,
                                     requirements-docs.txt, pruebas/*.golden, vendor/redoc/ (terceros)
.docs-guard/                       ← copia con huella de docs-guard: dg.py, esquemas/, prefijos, excepciones, source.lock
docker/docs/                       ← Dockerfile (+ .dockerignore), nginx.conf, probar.sh
scripts/docs-local.sh              ← la compuerta (misma en local y en el runner)
scripts/docs-portal.sh             ← build del portal en contenedor fijo
.github/workflows/docs.yml         ← jobs docs · portal · portal-imagen · openapi · instantanea-openapi
.github/workflows/docs-programado.yml ← enlaces externos, semanal
SDD/Expedientes/0003-DocsAsCode/   ← 24 actuaciones y 2 evidencias
```

### §1.2 Tamaño e historia

| Dato | Valor | Fuente |
| --- | --- | --- |
| Archivos de texto del dominio | 97 archivos, 10 454 líneas (`docs-as-code/` 55 archivos, `.docs-guard/` 7, `docker/` 4) | inventario del indexado (script) |
| Estado frente a la 4.0 (5f07b12) | Dominio entero nuevo: todo es alta entre 5f07b12 y 9cc8e3a | cambios del indexado (script) |
| Apertura del expediente | 2026-11-02, base c5afa0e | `SDD/Expedientes/0003-DocsAsCode/README.md#L3-L10` |
| Último folio | 024, 2026-11-03 (PR-P7, imagen del portal) | `SDD/Expedientes/0003-DocsAsCode/actuaciones/024-constancia-pr-p7-imagen-del-portal.md#L1-L6` |
| Puntero desde el README raíz | «Documentación como código y regla de entrega» | `README.md#L8-L8` |

La historia git del dominio va de T-0 (apertura, 2026-11-02) a PR-P7 (2026-11-03); después sólo lo tocan EXP-0004 (fichas de concepto y nav `api/conceptos.md`, 2026-11-11) y los cambios de CI e2e (2026-11-22 y 2026-12-10), según la historia del inventario del indexado.

---

## §2 Piezas escritas a mano (`docs-as-code/`)

### §2.1 Registro de piezas y sus ID

| Pieza | `doc_id` | `doc_type` | Qué fija | Cita |
| --- | --- | --- | --- | --- |
| Ficha de diseño documental | FIC-GEO-001 | ficha | Inventario medido en aaef547, decisiones D, clases, H, artefactos A-02..A-13 | `docs-as-code/ficha-diseno-documental.md#L16-L26` |
| Nota del esquema | FIC-GEO-002 | anexo | Campos y vocabulario del frontmatter | `docs-as-code/esquema-frontmatter.md#L16-L24` |
| Cómo intervenir | FIC-GEO-003 | proceso | Dónde vive cada pieza, quién decide | `docs-as-code/como-intervenir.md#L16-L18` |
| Glosario de la ayuda | FIC-GEO-004 | anexo | Un término por concepto | `docs-as-code/glosario.md#L16-L19` |
| Índice de la carpeta | FIC-GEO-005 | indice | Tabla de piezas | `docs-as-code/README.md#L1-L14` |
| README de controles | FIC-GEO-006 | proceso | Controles y modos | `docs-as-code/controles/README.md#L1-L14` |
| Registro de cambios de la API | FIC-GEO-007 | anexo | Keep a Changelog 1.1.0 (contenido → 06) | `docs-as-code/api/CHANGELOG-API.md#L1-L20` |
| Registro de audiencias | AUD-GEO-001 | registro-audiencias | Audiencias y nivel | `docs-as-code/AUD-geometria.md#L16-L20` |
| Regla RD-01 | RD-GEO-001 | rrd | La ayuda no resuelve el trabajo | `docs-as-code/reglas/RD-01-ayuda-no-resuelve.md#L1-L14` |
| Regla de entrega | RD-GEO-002 | rrd | Todo `delivery: publico` | `docs-as-code/regla-de-entrega.md#L1-L14` |
| Regla RD-03 | RD-GEO-003 | rrd | Forma del texto del trabajo | `docs-as-code/reglas/RD-03-forma-del-texto-del-trabajo.md#L1-L14` |
| Catálogo del punto de uso | PU-GEO-001 | anexo | Ayuda por campo y capa | `docs-as-code/punto-de-uso/catalogo.md#L1-L14` |

Todas son `status: borrador`, `origin: ia-generated`, `delivery: [publico]`, dueño «mantenimiento de docs-as-code (agente, expediente 0003)» (p. ej. `docs-as-code/README.md#L6-L12`). Los ID `FIC-GEO-901..903`, `PU-GEO-901`, `AUD-GEO-901` y `GUI-GEO-901` sólo existen dentro de la autoprueba y de sus dorados (`docs-as-code/controles/autoprueba.sh#L51-L51`, `docs-as-code/portal/pruebas/d.md.golden#L1-L13`).

### §2.2 Frontmatter exigido

| Campo | Regla | Cita |
| --- | --- | --- |
| Obligatorios | `doc_id`, `doc_type`, `title`, `status`, `origin`, `owner`, `last_review`, `audience`, `traces`, `description` | `.docs-guard/esquemas/cuerpo.schema.json#L7-L7` |
| `confidence` | Obligatorio si `origin` no es `human` | `.docs-guard/esquemas/cuerpo.schema.json#L22-L23` |
| `doc_id` | Prefijo + `GEO` + número; se declara una sola vez (un `# ID —` en el H1 da `id-duplicado`) | `docs-as-code/esquema-frontmatter.md#L26-L42` |
| `description` | 10 a 160 caracteres | `.docs-guard/esquemas/cuerpo.schema.json#L12-L12` |
| `audience` vs `delivery` | `audience` orienta la escritura; `delivery` es a quién se entrega; techo `publico` | `docs-as-code/esquema-frontmatter.md#L46-L53` |
| Prefijos | `FIC`, `AUD`, `RD`, `PU` (más el heredado `DOC` del SDD) | `docs-as-code/esquema-frontmatter.md#L57-L65`, `.docs-guard/prefijos.txt#L8-L13` |
| Lo heredado | `SDD/Docs/**` y `README.md` pueden usar YAML o tabla Campo/Valor; ahí sólo avisa | `docs-as-code/esquema-frontmatter.md#L69-L72` |

### §2.3 Ficha de diseño documental (A-01)

- **Base y conocimiento:** leída en aaef547 sobre la resolución en c5afa0e; aplica DocsAsCode-Designing-Specification 1.4, «borrador ensayado, no probado» (`docs-as-code/ficha-diseno-documental.md#L20-L25`).
- **Inventario:** 13 filas de patrones medidos (IDs duplicados aproximados, estados en tabla, visibilidad de los repos medida como pública) (`docs-as-code/ficha-diseno-documental.md#L35-L49`).
- **Decisiones D-01..D-18** (`docs-as-code/ficha-diseno-documental.md#L53-L72`), las que gobiernan este dominio:

| Id | Decisión | Clase |
| --- | --- | --- |
| D-03 | Sin sitio publicado; el explorador de la API es el portal | H-01 (default) |
| D-05 | `docs-as-code/` en la raíz, fuera de toda imagen; ia-db en el repo hermano | P |
| D-07 | Prefijos `FIC`, `AUD`, `RD`, `PU` con segmento `GEO` | P |
| D-09 | `docs.yml` propio sin `paths`; motor: copia con huella de `docs-guard` + extensiones | H-02 |
| D-10 | Todo arranca en avisa; sólo `docs-as-code/**` pasa a bloquea; `_legacy/**` fuera | P |
| D-16 | es-AR; no se traducen claves, IDs ni términos del contrato | P |
| D-18 | Perfil mínimo; un solo control `delivery-publico` | P |

- **Catálogo de clases CL-01..CL-14** con ola de entrada; CL-14 «Sitio»: no (`docs-as-code/ficha-diseno-documental.md#L76-L91`). D-18 dice «sin extensiones», pero la misma ficha declara como apartamiento las extensiones de `docs-as-code/controles/` (`docs-as-code/ficha-diseno-documental.md#L72-L72`, `docs-as-code/ficha-diseno-documental.md#L145-L145`).
- **Decisiones H-01..H-16** del PO aplicadas con su default (`docs-as-code/ficha-diseno-documental.md#L97-L117`).
- **Artefactos A-02..A-13** con ruta y PR (`docs-as-code/ficha-diseno-documental.md#L126-L139`); apartamientos declarados (controles propios como extensiones; AGENTS.md es de sólo lectura) (`docs-as-code/ficha-diseno-documental.md#L143-L149`).

### §2.4 Audiencias y regla de entrega

| Audiencia | Acceso propio | Nivel | Cita |
| --- | --- | --- | --- |
| `alumno` | Rol `Student` | `publico` | `docs-as-code/AUD-geometria.md#L24-L26` |
| `docente` | Rol `Administrator`; **no** incluye a `alumno` (jerarquía plana, H-03) | `publico` | `docs-as-code/AUD-geometria.md#L27-L32` |
| `consumidor-api` | Sin acceso propio: la API autentica personas, no aplicaciones | `publico` | `docs-as-code/AUD-geometria.md#L28-L28` |

- Descartados como audiencias de entrega: `mantenedor`, `desarrollo`, `auditor`, `operador`, el agente (hereda la de su usuario) y la API restringida (H-16) (`docs-as-code/AUD-geometria.md#L44-L49`).
- La API se documenta sin acceso cuando la llave `Documentacion:Publicada` está encendida (detalle → 06) (`docs-as-code/AUD-geometria.md#L37-L40`).
- **Texto de la regla de entrega** (idéntico en el repo, la ia-db y la elevación): todo documento `delivery: publico`; no se crean `producto`, `restringido` ni `interno`; la ayuda explica campo y formato y no duplica las pistas; control `delivery-publico` (`docs-as-code/regla-de-entrega.md#L26-L33`).
- Requerimiento RD-02 con su instrumento (`docs-as-code/regla-de-entrega.md#L37-L39`).

### §2.5 Cómo intervenir y quién decide

| Pieza | Dónde | ¿A mano? |
| --- | --- | --- |
| Especificación | `SDD/Docs/**` | No: se regenera; lo desalineado se eleva |
| `AGENTS.md` | raíz | No: derivado del Contrato-Agentes (→ 18) |
| Expedientes | `SDD/Expedientes/NNNN-…/` | Sí, por folios nuevos |
| Ficha, audiencias, esquema, glosario, reglas, catálogo | `docs-as-code/` | Sí, por PR |
| Capa de IA | `ai-layer/**` | No desde este sistema (→ 20) |
| Índice para agentes | ia-db de Lab-Geometria.Documentacion | Sí, por PR en ese repo |

Fuente: `docs-as-code/como-intervenir.md#L27-L35`. Quién decide: PO/docente las H y la letra de la ayuda; el agente los PR de `docs-as-code/` con fusión automática bajo G1–G4; el orquestador SDD `SDD/Docs/**` y `AGENTS.md` (`docs-as-code/como-intervenir.md#L53-L61`). Fusionar no despliega (`docs-as-code/como-intervenir.md#L65-L69`; `docs-as-code/README.md#L35-L39`).

### §2.6 Glosario de la ayuda

Siete términos con «qué es», «qué no es» y dónde aparece: valor declarado, valor derivado, observación, advertencia, error de validación, pista, ayuda de uso (`docs-as-code/glosario.md#L21-L29`). Es el glosario del portal (entra al manifiesto, ver 21 §5.2); la norma de nombres del producto está en → 14. Nombres dobles: «ninguno confirmado» (`docs-as-code/glosario.md#L31-L32`).

---

## §3 Ayuda al usuario

### §3.1 Reglas RD-01 y RD-03

| Regla | Contenido | Cita |
| --- | --- | --- |
| RD-01 · fuente | Cita el límite didáctico de ADR-10010 (→ 15); si difieren, manda el ADR | `docs-as-code/reglas/RD-01-ayuda-no-resuelve.md#L20-L27` |
| RD-01 · prohibiciones | 1 sin JSON resuelto · 2 sin clases resueltas · 3 ejemplos no isomorfos al TP vigente · 4 no explica por qué un valor está mal · 5 sí puede describir el formato | `docs-as-code/reglas/RD-01-ayuda-no-resuelve.md#L37-L45` |
| RD-01 · revisión | La letra la revisa el PO (H-10) | `docs-as-code/reglas/RD-01-ayuda-no-resuelve.md#L55-L56` |
| RD-03 · regla | Texto sin transformar; raíz lista o figura; tipos `Cilindro`, `Cubo`, `Ortoedro`, `Rectangulo`, `Cuadrado`, `Circulo`; claves escalares; conjuntos por tipo | `docs-as-code/reglas/RD-03-forma-del-texto-del-trabajo.md#L32-L42` |
| RD-03 · diferencia elevada | La pista de pantalla nombra cuatro conjuntos; el validador lee además `Lado` en el cilindro | `docs-as-code/reglas/RD-03-forma-del-texto-del-trabajo.md#L46-L53` |

### §3.2 Catálogo del punto de uso (PU-GEO-001)

- **Forma:** `contexto` = `web/<id-del-elemento>` (ancla por id, no por texto); `capa` cerrada `etiqueta | pista | info | ejemplo | validacion`; `fuente` = `ruta.razor:línea` (`docs-as-code/punto-de-uso/catalogo.md#L25-L39`).
- **Frontera con las pistas de IA:** la capa `pista` explica campo y formato; la discrepancia la comenta la capa de IA a pedido; el catálogo no la duplica (`docs-as-code/punto-de-uso/catalogo.md#L40-L44`).
- **Contenido:** 16 filas entre las marcas `<!-- catalogo:inicio -->` y `<!-- catalogo:fin -->`, sobre contraseña, registro por correo, fecha y texto del trabajo y buscadores (`docs-as-code/punto-de-uso/catalogo.md#L48-L67`). El texto visible sigue en los `.razor` (→ 09).
- **Observaciones por fila** no corregidas acá (id real de aprovisionamiento, pista de clave cuadruplicada, `aria-describedby` del correo, `Lado`, ejemplo JSON de cubo frente a RD-01) (`docs-as-code/punto-de-uso/catalogo.md#L74-L82`).
- **Alta de una fila:** id del control, texto y `ruta:línea`, contraste con RD-01, `scripts/docs-local.sh` (`docs-as-code/punto-de-uso/catalogo.md#L86-L90`).

### §3.3 Fichas de concepto (`ayuda/conceptos/`)

Nueve fichas con frontmatter propio (no llevan `doc_id`): `title`, `description`, `roles: [Student, Administrator]`, `topic: concepto`, `delivery: [publico]`, `sinonimos`, `status`, `preguntas`, `destino`, `fuente` (`docs-as-code/ayuda/conceptos/volumen.md#L1-L16`). Las nueve están en `status: borrador`; sólo `vigente` se sirve y pasa a vigente la que firma el PO (`docs-as-code/controles/cobertura_conceptos.py#L6-L10`). Su consumo por el asistente → 20.

| Ficha | `destino` | `fuente` declarada | Cita |
| --- | --- | --- | --- |
| advertencia | trabajo-actual | glosario de la ayuda | `docs-as-code/ayuda/conceptos/advertencia.md#L1-L12` |
| area-total-vs-cara | trabajo-actual | plantillas de pistas (Cubo·Area) | `docs-as-code/ayuda/conceptos/area-total-vs-cara.md#L1-L12` |
| arista | ejemplo-formato | RD-03 | `docs-as-code/ayuda/conceptos/arista.md#L1-L12` |
| declarado-vs-derivado | trabajo-actual | glosario de la ayuda | `docs-as-code/ayuda/conceptos/declarado-vs-derivado.md#L1-L12` |
| describir | trabajo-nuevo | ADR-10010 | `docs-as-code/ayuda/conceptos/describir.md#L1-L12` |
| estado-pendiente | mis-trabajos | `WorkStatus.cs` | `docs-as-code/ayuda/conceptos/estado-pendiente.md#L1-L12` |
| ortoedro | ejemplo-formato | RD-03 | `docs-as-code/ayuda/conceptos/ortoedro.md#L1-L12` |
| rectangulo-desarrollado | ejemplo-formato | contrato del validador | `docs-as-code/ayuda/conceptos/rectangulo-desarrollado.md#L1-L12` |
| volumen | trabajo-actual | plantillas de pistas (Cubo·Volumen) | `docs-as-code/ayuda/conceptos/volumen.md#L1-L12` |

El esquema `ayuda.schema.json` de la copia exige `title` y `description` y uno de `roles` o `translation_of` (`.docs-guard/esquemas/ayuda.schema.json#L6-L18`).

---

## §4 Guarda documental y compuerta

### §4.1 Copia con huella de docs-guard (`.docs-guard/`)

| Archivo | Qué es | Cita |
| --- | --- | --- |
| `source.lock` | Origen: repo público `hdcm-dev/Lab-Documentos`, ruta `tools/docs-guard`, commit `fcdb81a…`, fecha 2026-11-02; SHA-256 de `dg.py` y los tres esquemas | `.docs-guard/source.lock#L1-L13` |
| `dg.py` | 1085 líneas, sólo biblioteca estándar; salida 0/1/2; 12 subcomandos | `.docs-guard/dg.py#L1-L40` |
| `prefijos.txt` | Registro cerrado: `FIC`, `AUD`, `RD`, `PU`, `DOC`, todos `interno` | `.docs-guard/prefijos.txt#L1-L13` |
| `excepciones.txt` | Excepciones con huella (AK-3); vacío a propósito | `.docs-guard/excepciones.txt#L1-L5` |
| `esquemas/cuerpo.schema.json` | Frontmatter de documento | `.docs-guard/esquemas/cuerpo.schema.json#L1-L24` |
| `esquemas/ayuda.schema.json` | Frontmatter de página de ayuda | `.docs-guard/esquemas/ayuda.schema.json#L1-L19` |
| `esquemas/readme-cuerpo.schema.json` | README de un cuerpo de guía (`corpus_id`, `version`) | `.docs-guard/esquemas/readme-cuerpo.schema.json#L1-L13` |

Las huellas del `source.lock` coinciden con los cuatro archivos en 9cc8e3a (recalculadas con `sha256sum` al indexar). Subcomandos de `dg.py`: `fuera`, `esquema`, `ai`, `mermaid-arroba`, `trazas`, `contrato`, `contratos`, `fijadas`, `reflint`, `url-fecha`, `avisos`, `frescura` (`.docs-guard/dg.py#L11-L33`, `.docs-guard/dg.py#L1053-L1081`); la compuerta de este repo usa sólo `esquema`, `trazas` y `fuera` (`scripts/docs-local.sh#L90-L92`). Actualizar la copia: traer los archivos del commit nuevo, cambiar `sha`, `fecha` y huellas, correr la compuerta (`docs-as-code/controles/README.md#L132-L136`).

### §4.2 La compuerta: `scripts/docs-local.sh`

Mismo guion en local y en el runner; necesita `python3`, que la imagen del SDK no trae (`scripts/docs-local.sh#L1-L27`). Salida 0 verde, 1 rojo en un paso que bloquea, 2 error de uso; en avisa un hallazgo no cambia el código (`scripts/docs-local.sh#L46-L66`).

| Orden | Paso | Ámbito | Modo | Cita |
| --- | --- | --- | --- | --- |
| 1 | `huella` (copia contra `source.lock`) | `.docs-guard/` | bloquea | `scripts/docs-local.sh#L68-L87` |
| 2 | `autoprueba` (pares rojo/verde) | corpus temporal | bloquea | `scripts/docs-local.sh#L88-L88` |
| 3 | `esquema`, `id-unico`, `fuera`, `enlaces-internos`, `delivery-publico --exigir` | `docs-as-code/**` | `DOCS_MODO_DOCS_AS_CODE` (avisa por defecto) | `scripts/docs-local.sh#L90-L94` |
| 4 | `anclas`, `limite-didactico`, `pista-sin-enlaces` | `docs-as-code/**` | avisa fijo | `scripts/docs-local.sh#L96-L100` |
| 5 | `cobertura-conceptos`, `recall-conceptos` y su autoprueba | fichas de concepto | bloquea | `scripts/docs-local.sh#L102-L109` |
| 6 | `recuento-openapi` | instantánea vs Contratos-REST | bloquea (desde PR-P6) | `scripts/docs-local.sh#L111-L114` |
| 7 | `portal · build y negativo` (`docs-portal.sh`) | sitio | bloquea; omitido con `DOCS_PORTAL=no` o sin docker | `scripts/docs-local.sh#L116-L123` |
| 8 | `versiones-fijas` | workflows y Dockerfiles | avisa | `scripts/docs-local.sh#L125-L127` |
| 9 | `portal · manifiesto` | `publicar.yml` | bloquea (desde PR-P7) | `scripts/docs-local.sh#L129-L131` |
| 10 | `esquema`, `enlaces-internos` | `README.md` | avisa | `scripts/docs-local.sh#L133-L134` |
| 11 | `esquema`, `id-unico`, `enlaces-internos`, `delivery-publico` | `SDD/Docs/**` sin `_legacy/` | avisa | `scripts/docs-local.sh#L84-L85`, `scripts/docs-local.sh#L136-L139` |

**Corrida de comprobación al indexar** (9cc8e3a, `DOCS_PORTAL=no`, sin modificar el árbol): resultado «docs: verde». Con hallazgos en avisa: `anclas` (5 `linea-desplazada` en filas de `WorkSubmission.razor` del catálogo), `versiones-fijas` (16 hallazgos en 4 de los 8 archivos revisados: 5 en `ci.yml`, 6 en `e2e.yml`, 2 en `deploy/Dockerfile`, 3 en `deploy/Dockerfile.web`; el contador del control da «8 archivos», que son los revisados, `docs-as-code/controles/versiones_fijas.py#L116-L116`) y los tres controles sobre `SDD/Docs/**`. `recuento-openapi` verde con 2 avisos: la cifra «diecisiete» elevada (19 = 19 operaciones) y `recuento-codigos` de A-09 (declara 400 y la instantánea no lo documenta; ver V-19). El paso del portal quedó omitido. Resumen del guion: `scripts/docs-local.sh#L141-L145`.

### §4.3 Workflow `docs.yml`

Disparo `pull_request`, `push` a `main` y `workflow_dispatch`, sin `paths`; `permissions: contents: read`; concurrencia por ref que cancela sólo en PR (`.github/workflows/docs.yml#L17-L30`). Endurecimiento declarado: no compila la Api, no publica, nunca `pull_request_target`, acciones con versión exacta (`.github/workflows/docs.yml#L1-L15`).

| Job | Qué hace | Permisos / límites | Cita |
| --- | --- | --- | --- |
| `docs` | `bash scripts/docs-local.sh` con `DOCS_MODO_DOCS_AS_CODE: avisa` y `DOCS_PORTAL: 'no'` | lectura, 5 min, `ubuntu-latest` | `.github/workflows/docs.yml#L33-L45` |
| `portal` | `docs-portal.sh` una vez con `PORTAL_REPRODUCIBLE: si` (el guion construye dos veces y exige `diff -r` vacío), controles del portal, artefacto `portal-sitio` (7 días) | lectura, 10 min; no despliega | `.github/workflows/docs.yml#L47-L76` |
| `portal-imagen` | `bash docker/docs/probar.sh`; sin push ni login a registros | lectura, 10 min | `.github/workflows/docs.yml#L78-L94` |
| `openapi` | oasdiff y Spectral con `openapi.sh` contra la base del PR o el commit anterior | lectura, avisa; `fetch-depth: 0` | `.github/workflows/docs.yml#L96-L122` |
| `instantanea-openapi` | Sólo en push; extrae la instantánea y abre o actualiza un PR desde la rama `automatico/instantanea-openapi`; si no puede, issue de etiqueta `instantanea-openapi` y el job falla | único con `contents`, `pull-requests`, `issues: write`; token sólo en el último paso | `.github/workflows/docs.yml#L124-L196` |

El contenido de la instantánea y su extracción aislada → 06; el panorama de los demás workflows → 12.

### §4.4 Carril programado `docs-programado.yml`

| Aspecto | Valor | Cita |
| --- | --- | --- |
| Disparo | `cron: '17 9 * * 1'` (lunes 09:17 UTC) y `workflow_dispatch`; nunca en PR ni push | `.github/workflows/docs-programado.yml#L19-L22` |
| Permisos | `contents: read`; el job suma `issues: write` | `.github/workflows/docs-programado.yml#L24-L37` |
| Control | `enlaces_externos.py` con `enlaces-excepciones.txt` e informe Markdown | `.github/workflows/docs-programado.yml#L46-L51` |
| Aviso | Issue por etiqueta fija `docs-enlaces`: con caídos se abre o comenta; sin caídos se comenta y cierra | `.github/workflows/docs-programado.yml#L53-L74` |
| Ámbito | `.md` de `docs-as-code/**`, `README.md` y `SDD/Docs/**`; ignora nombres sin dominio, locales y ejemplos | `.github/workflows/docs-programado.yml#L13-L15` |

### §4.5 Controles (`docs-as-code/controles/`)

Todos son extensiones con biblioteca estándar que reutilizan el lector de la copia sin modificarla; `enlaces-internos` reemplaza a lychee (`docs-as-code/controles/README.md#L49-L52`). Salida común 0/1/2.

| Control | Qué detecta | Modo actual | Cita |
| --- | --- | --- | --- |
| `delivery-publico` | `delivery` distinto de `[publico]`; con `--exigir`, falta de `delivery` | avisa en `docs-as-code/**` | `docs-as-code/controles/delivery_publico.py#L2-L15` |
| `enlaces-internos` | `enlace-roto`, `ancla-rota` (slug estilo GitHub), sin red | avisa | `docs-as-code/controles/enlaces_internos.py#L2-L16` |
| `anclas` | Fila del catálogo vs `.razor`: id, texto, línea (`linea-desplazada` si no empieza en la línea citada o las 3 siguientes); acepta `AyudaDeCampo Contexto=` | avisa fijo | `docs-as-code/controles/anclas.py#L2-L18` |
| `limite-didactico` | `json-resuelto`, `codigo-resuelto`, `explica-discrepancia`, `duplica-pista-ia`, `ficha-dicta` (fichas de concepto); la prohibición 3 no es verificable | avisa | `docs-as-code/controles/limite_didactico.py#L2-L25` |
| `pista-sin-enlaces` | Enlace en la capa `pista` | avisa fijo | `docs-as-code/controles/pista_sin_enlaces.py#L2-L13` |
| (lector) `catalogo_pu.py` | Lee la tabla del catálogo; no es control | — | `docs-as-code/controles/catalogo_pu.py#L1-L14` |
| `cobertura-conceptos` | Los 9 términos ★ con ficha, `status`, 2 a 5 `preguntas`; cuerpo sin dígitos, «fórmula» ni operaciones | bloquea | `docs-as-code/controles/cobertura_conceptos.py#L2-L36` |
| `recall-conceptos` | recall@3 ≥ 0,9 por rol y 100 % «ninguna» en no respondibles, con el léxico del enrutador y sin modelo | bloquea | `docs-as-code/controles/recall_conceptos.py#L2-L20` |
| `recuento-openapi` | `recuento-cifra`, `recuento-falta`, `recuento-sobra` (error), `recuento-codigos` (aviso); elevados vigentes cuentan como aviso | bloquea | `docs-as-code/controles/recuento_openapi.py#L2-L24` |
| oasdiff / Spectral (`openapi.sh`) | `breaking --fail-on ERR` (imagen `tufin/oasdiff:v1.11.4`) y tres reglas propias (`stoplight/spectral:6.15.0`) | avisa; su autoprueba bloquea | `docs-as-code/controles/openapi.sh#L20-L21`, `docs-as-code/controles/README.md#L104-L110` |
| `enlaces-externos` | http/https con red; 401/403/429 no son caídos; excepciones con vencimiento | sólo carril programado, avisa | `docs-as-code/controles/enlaces_externos.py#L2-L20` |
| `versiones-fijas` | `accion-sin-parche`, `version-flotante`, `imagen-sin-digest` en workflows, `deploy/Dockerfile*` y `docker/**/Dockerfile*` | avisa | `docs-as-code/controles/versiones_fijas.py#L2-L15` |
| `portal-manifiesto` | `formato`, `ruta-no-permitida`, `ruta-inexistente`, `docente-sin-ok` | bloquea | `docs-as-code/controles/portal_manifiesto.py#L2-L18` |
| `portal-negativo` | `fuera-del-manifiesto`, `patron-prohibido` (redes privadas, rutas de host, correos, claves con valor; enlaces a expedientes, auditorías o `_legacy`), `urls-distintas`; patrones privados por archivo externo | bloquea | `docs-as-code/controles/portal_negativo.py#L2-L30` |
| `portal-salida` | `sin-md-hermano`, `enlace-no-publicado`, `llms-full-tope`, `linkset-invalido`, `openapi-distinto`, `api-recuento`, `redoc-local`, `anuncio-falso` | bloquea | `docs-as-code/controles/portal_salida.py#L2-L28` |

**Datos de los controles:**

| Archivo | Contenido | Cita |
| --- | --- | --- |
| `recuento-elevados.txt` | Una línea: `recuento-cifra` «diecisiete» frente a 19 operaciones, elevada en EXP-0003 folios 009/016/023 y EXP-0004; vence 2027-02-03 | `docs-as-code/controles/recuento-elevados.txt#L1-L11` |
| `enlaces-excepciones.txt` | Una excepción: la raíz de la Api desplegada responde 404 por diseño (su punto de vida es `/salud`); vence 2027-05-03 | `docs-as-code/controles/enlaces-excepciones.txt#L1-L5` |
| `medicion-conceptos.jsonl` | 18 casos `rol`/`pregunta`/`esperada`/`origen` para `recall-conceptos` | `docs-as-code/controles/medicion-conceptos.jsonl#L1-L18` |
| `spectral.yaml` | Reglas `operacion-con-id`, `operacion-con-resumen`, `operacion-con-error-documentado`, sin `extends` | `docs-as-code/controles/spectral.yaml#L1-L38` |

### §4.6 Autoprueba (`autoprueba.sh`)

Arma un corpus mínimo en un directorio temporal, exige verde sin defectos y rojo con cada defecto plantado; si un control no reacciona, la compuerta «está rota» y sale con 1 (`docs-as-code/controles/autoprueba.sh#L1-L36`).

| Bloque | Defectos plantados | Cita |
| --- | --- | --- |
| Verde y rojo base | doc_id duplicado, enlace roto, `delivery` restringido, anclas, límite didáctico, pista con enlace, recuento | `docs-as-code/controles/autoprueba.sh#L5-L17`, `docs-as-code/controles/autoprueba.sh#L174-L178` |
| Fichas de concepto (EXP-0004) | `limite-didactico` sobre una ficha que dicta la operación, una que dice el número en letras y una con «primero tomá» | `docs-as-code/controles/autoprueba.sh#L14-L15` |
| Enlaces externos | Servidor local que devuelve 404 y excepción vencida o mal formada | `docs-as-code/controles/autoprueba.sh#L277-L277` |
| Versiones fijas | `deploy-front-ftp.yml` previo a fijarlo e imagen sin digest | `docs-as-code/controles/autoprueba.sh#L326-L328` |
| Manifiesto | Pieza de `SDD/Docs/Audit` y pieza docente sin ok | `docs-as-code/controles/autoprueba.sh#L374-L376` |
| Portal negativo | Sitio sembrado con expediente, red privada, patrón privado y sitemap distinto | `docs-as-code/controles/autoprueba.sh#L408-L411` |
| Agentes y portal-salida | Dorados de `portal/pruebas/` y `llms-full.txt` sobre el tope | `docs-as-code/controles/autoprueba.sh#L465-L465`, `docs-as-code/controles/autoprueba.sh#L519-L520` |
| Referencia de API | Dorado `api/cosas.md` | `docs-as-code/controles/autoprueba.sh#L595-L597` |

---

## §5 Portal de documentación

### §5.1 Cadena de build (`scripts/docs-portal.sh`)

```
python:3.12.16-slim@sha256 (fijada)            ← scripts/docs-portal.sh#L23
 └─ pip --require-hashes requirements-docs.txt
     └─ preparar.py      → copia sólo las piezas del manifiesto a /tmp/contenido
         └─ referencia_api.py → api/index.md, api/<grupo>.md, api/openapi-v1.json, api/redoc.html, assets/vendor/redoc/
             └─ mkdocs build --strict --clean
                 └─ agentes.py → .md crudos, llms.txt, llms-full.txt, .well-known/api-catalog
                     └─ portal_negativo.py + portal_salida.py (peor código de salida)
```

Fuente: `scripts/docs-portal.sh#L35-L55` y `scripts/docs-portal.sh#L71-L75`. Contenedor `--rm` con el usuario del host, repo en sólo lectura; `PORTAL_SALIDA` no puede caer dentro del repo; fecha del build = último commit (`SOURCE_DATE_EPOCH`); con `PORTAL_REPRODUCIBLE=si` construye dos veces y exige `diff -r` vacío (`scripts/docs-portal.sh#L1-L33`, `scripts/docs-portal.sh#L60-L69`).

### §5.2 Manifiesto `publicar.yml`

Lista permitida, una entrada por archivo, sin globs; cada pieza con `llms` obligatorio y `portal_docente_ok` si su `audience` incluye `docente`. Excluidos siempre: `SDD/**`, `_legacy/**`, `ai-layer/**`, `.docs-guard/**`, `docs-as-code/controles/**` y toda solución del alumno (`docs-as-code/portal/publicar.yml#L1-L18`).

| Pieza publicada | `llms` | `portal_docente_ok` |
| --- | --- | --- |
| `README.md` | true | — |
| `docs-as-code/glosario.md` | true | true |
| `docs-as-code/como-intervenir.md` | true | true |
| `docs-as-code/api/CHANGELOG-API.md` | true | — |
| `docs-as-code/punto-de-uso/catalogo.md` | true | true |

Fuente: `docs-as-code/portal/publicar.yml#L19-L32`. No se publican la ficha, las audiencias, las reglas RD, la regla de entrega ni las fichas de concepto. `preparar.py` copia byte a byte y no copia nada si el manifiesto tiene hallazgos (`docs-as-code/portal/preparar.py#L2-L10`).

### §5.3 `mkdocs.yml`

| Ajuste | Valor | Cita |
| --- | --- | --- |
| Sitio | `site_name` «Lab-Geometria · documentación»; `site_url` de `PORTAL_SITE_URL` (por defecto local; el dominio lo decide el PO) | `docs-as-code/portal/mkdocs.yml#L11-L17` |
| Tema | `material`, `language: es`, `font: false` (sin Google Fonts), `navigation.indexes`, `content.code.copy` | `docs-as-code/portal/mkdocs.yml#L19-L25` |
| Plugins y extensiones | `search` (es); `tables`, `toc` con permalink, `admonition`, `pymdownx.superfences` | `docs-as-code/portal/mkdocs.yml#L27-L36` |
| Validación | Enlaces no encontrados y anclas en `info` (no cortan el build) | `docs-as-code/portal/mkdocs.yml#L38-L47` |
| Navegación | Inicio, Glosario, Cómo intervenir, Punto de uso, API · cambios y Referencia de API con 8 grupos (`salud`, `auth`, `cuentas`, `aprovisionamiento`, `cuenta`, `trabajos`, `interpretaciones`, `conceptos`) | `docs-as-code/portal/mkdocs.yml#L49-L67` |

Dependencias: 29 paquetes con versión exacta y hashes, entre ellos `mkdocs==1.6.1`, `mkdocs-material==9.8.0`, `pymdown-extensions==12.3` (`docs-as-code/portal/requirements-docs.txt#L1-L7`, `docs-as-code/portal/requirements-docs.txt#L54-L62`, `docs-as-code/portal/requirements-docs.txt#L81-L81`).

### §5.4 Referencia de API (`referencia_api.py`)

Corre antes de `mkdocs`; agrupa por el primer segmento tras el prefijo de versión; cada operación es un `## \`VERBO /ruta\`` con resumen, `operationId`, seguridad, parámetros, cuerpo y respuestas tal como los trae la instantánea; copia el JSON byte a byte y arma `api/redoc.html` con el bundle vendorizado, cuya huella verifica antes de copiar (`docs-as-code/portal/referencia_api.py#L2-L23`). Constantes: instantánea `docs-as-code/api/openapi-v1.json`, verbos `get/post/put/patch/delete` (los mismos que el recuento) (`docs-as-code/portal/referencia_api.py#L34-L40`). Redoc es código de terceros vendorizado en `docs-as-code/portal/vendor/redoc/` (no se indexa).

### §5.5 Capa para agentes (`agentes.py`)

| Salida | Regla | Cita |
| --- | --- | --- |
| Markdown crudo por pieza | Frontmatter reducido a `doc_id`, `title`, `audience`; enlaces relativos a URLs absolutas (pieza publicada → su `.md` del portal; resto → vista en el repo público) | `docs-as-code/portal/agentes.py#L7-L11` |
| `llms.txt` | Formato llmstxt.org: H1, resumen, enlaces a piezas con `llms: true` | `docs-as-code/portal/agentes.py#L12-L13` |
| `llms-full.txt` | Concatenación en orden del manifiesto; tope 400 KB (`TOPE_FULL`), si lo supera sale con 1 | `docs-as-code/portal/agentes.py#L14-L15`, `docs-as-code/portal/agentes.py#L44-L44` |
| Referencia de API cruda | `api/index.md` y `api/<grupo>.md` con enlaces absolutos | `docs-as-code/portal/agentes.py#L16-L18` |
| `.well-known/api-catalog` | Linkset RFC 9727 con `service-desc` y `service-doc` del portal, nunca de una instancia viva; no se escriben `mcp/server-card.json` ni `agent-card.json` | `docs-as-code/portal/agentes.py#L19-L22` |

Dorados de la autoprueba en `docs-as-code/portal/pruebas/`: `index.md`, `d.md`, `llms.txt`, `llms-full.txt`, `api-catalog` y `api-cosas.md` (p. ej. `docs-as-code/portal/pruebas/llms.txt.golden#L1-L8`, `docs-as-code/portal/pruebas/api-catalog.golden#L1-L19`).

### §5.6 Imagen del portal (`docker/docs/`)

| Pieza | Contenido | Cita |
| --- | --- | --- |
| Etapa `sitio` | Misma imagen Python fijada que `docs-portal.sh`; mismos pasos; `portal_negativo` y `portal_salida` al final: con hallazgos no hay imagen | `docker/docs/Dockerfile#L20-L38` |
| Etapa final | `nginxinc/nginx-unprivileged:1.28.0-alpine3.21` por digest; docroot vaciado; usuario 101, puerto 8080; `HEALTHCHECK` sobre `/llms.txt`; revisión en etiqueta OCI y cabecera `X-Portal-Revision` | `docker/docs/Dockerfile#L40-L57` |
| Contexto | `.dockerignore` deja pasar `README.md`, `docs-as-code/`, `.docs-guard/` y `docker/docs/nginx.conf` | `docker/docs/Dockerfile.dockerignore#L1-L6` |
| `nginx.conf` | `server_tokens off`, `autoindex off`, `charset utf-8`; CSP `default-src 'self'`, `nosniff`, `Referrer-Policy`, `X-Frame-Options DENY`, `Permissions-Policy`, COOP a nivel de server | `docker/docs/nginx.conf#L7-L27` |
| Rutas | Ocultos en 404 salvo `/.well-known/`; `api-catalog` como `application/linkset+json`; `.md` como `text/markdown`; directorio sin `index.html` da 404; `/<ruta>` sin barra redirige 301 a `/<ruta>/` | `docker/docs/nginx.conf#L29-L66` |
| `probar.sh` | Construye o toma la imagen, la corre `--read-only`, tmpfs, `--cap-drop ALL`, `no-new-privileges`, en loopback con puerto efímero, y comprueba con curl content-types, JSON idéntico, 404 internos, redirección y cabeceras | `docker/docs/probar.sh#L1-L31`, `docker/docs/probar.sh#L48-L97` |

La imagen no se publica en ningún registro ni dominio: la exposición la decide el PO (`docker/docs/Dockerfile#L16-L18`).

---

## §6 Expediente 0003-DocsAsCode

### §6.1 Carátula

Objeto: diseñar y poner en marcha la documentación como código (ficha, audiencias, ayuda en el punto de uso, documentación de la API y compuerta en un workflow aparte de CI); apertura 2026-11-02, base c5afa0e, origen la presidencia de la mesa DocsAsCode (`SDD/Expedientes/0003-DocsAsCode/README.md#L1-L12`). El registro general de expedientes → 17.

### §6.2 Folios

| Folio | Tipo | Fecha | Contenido | Cita |
| --- | --- | --- | --- | --- |
| 001 | presentación | 11-02 | Encargo a una mesa de expertos; aplica DocsAsCode-Designing-Specification 1.4 | `SDD/Expedientes/0003-DocsAsCode/actuaciones/001-presentacion-diseno-docs-as-code.md#L10-L13` |
| 002 | constancia | 11-02 | Piezas de la mesa identificadas por SHA-256 (fuera del repo); voto 3 de 3; visibilidad medida | `SDD/Expedientes/0003-DocsAsCode/actuaciones/002-constancia-registro-de-la-mesa-y-visibilidad.md#L10-L14` |
| 003 | resolución | 11-02 | Diseño aprobado 3 de 3 con condiciones; elevaciones al orquestador SDD; H con default; plan T-0..T-4B | `SDD/Expedientes/0003-DocsAsCode/actuaciones/003-resolucion-diseno-docs-as-code.md#L11-L65` |
| 004 | constancia | 11-02 | T-1: ficha, audiencias, esquema, cómo intervenir, glosario, RD-01 | `SDD/Expedientes/0003-DocsAsCode/actuaciones/004-constancia-tramo-t-1-ficha-y-audiencias.md#L10-L13` |
| 005 | constancia | 11-02 | T-2: copia con huella, prefijos, excepciones, `docs.yml`, `docs-local.sh`, controles | `SDD/Expedientes/0003-DocsAsCode/actuaciones/005-constancia-tramo-t-2-compuerta-de-docs.md#L10-L13` |
| 006 | constancia | 11-02 | T-3: catálogo del punto de uso, RD-03, controles del punto de uso | `SDD/Expedientes/0003-DocsAsCode/actuaciones/006-constancia-tramo-t-3-punto-de-uso.md#L10-L13` |
| 007 | constancia | 11-02 | T-4A: regla de entrega y puntero en el README raíz | `SDD/Expedientes/0003-DocsAsCode/actuaciones/007-constancia-tramo-t-4a-regla-de-entrega.md#L10-L12` |
| 008 | constancia | 11-02 | T-5: instantánea de línea de base (14 rutas, 18 operaciones) y extracción aislada (→ 06) | `SDD/Expedientes/0003-DocsAsCode/actuaciones/008-constancia-tramo-t-5-instantanea-openapi.md#L10-L13` |
| 009 | constancia | 11-02 | T-6: recuento, oasdiff y Spectral en avisa | `SDD/Expedientes/0003-DocsAsCode/actuaciones/009-constancia-tramo-t-6-controles-openapi.md#L10-L13` |
| 010 | constancia | 11-02 | T-7: carril programado semanal | `SDD/Expedientes/0003-DocsAsCode/actuaciones/010-constancia-tramo-t-7-docs-programado.md#L10-L13` |
| 011 | constancia | 11-02 | T-8: prueba negativa pareada de `Documentacion:Publicada` (prueba → 11) | `SDD/Expedientes/0003-DocsAsCode/actuaciones/011-constancia-tramo-t-8-prueba-negativa.md#L10-L12` |
| 012 | constancia | 11-02 | T-9: defecto WCAG del correo en el registro (cambio en la Web → 09) | `SDD/Expedientes/0003-DocsAsCode/actuaciones/012-constancia-tramo-t-9-wcag-registro.md#L10-L13` |
| 013 | constancia | 11-02 | T-10: pista de la contraseña en una sola fuente y buscadores | `SDD/Expedientes/0003-DocsAsCode/actuaciones/013-constancia-tramo-t-10-pista-de-clave-y-buscadores.md#L10-L13` |
| 014 | constancia | 11-02 | T-11: componente `AyudaDeCampo` (H-08 sin enlace) | `SDD/Expedientes/0003-DocsAsCode/actuaciones/014-constancia-tramo-t-11-ayuda-de-campo.md#L10-L13` |
| 015 | constancia | 11-02 | T-12: `WithSummary` y respuestas declaradas en los 18 puntos (→ 06) | `SDD/Expedientes/0003-DocsAsCode/actuaciones/015-constancia-tramo-t-12-respuestas-de-la-api.md#L10-L13` |
| 016 | constancia | 11-03 | Revisión externa R-G1: el job no podía abrir PR y quedaba verde (A1); `servers` local en la instantánea (M2); credenciales persistidas (B6) | `SDD/Expedientes/0003-DocsAsCode/actuaciones/016-constancia-revision-externa-r-g1-instantanea-openapi.md#L12-L40` |
| 017 | constancia | 11-03 | Revisión externa R-G2: issue por etiqueta, cierre solo, excepciones con vencimiento, par rojo/verde | `SDD/Expedientes/0003-DocsAsCode/actuaciones/017-constancia-revision-externa-r-g2-enlaces-externos.md#L10-L16` |
| 018 | resolución | 11-03 | Portal de documentación (ver 21 §6.3) | `SDD/Expedientes/0003-DocsAsCode/actuaciones/018-resolucion-portal-de-documentacion.md#L1-L106` |
| 019 | constancia | 11-03 | PR-P2: `versiones_fijas.py` y `deploy-front-ftp.yml` fijado | `SDD/Expedientes/0003-DocsAsCode/actuaciones/019-constancia-pr-p2-versiones-fijas.md#L10-L13` |
| 020 | constancia | 11-03 | PR-P3: manifiesto vacío y `portal_manifiesto.py` | `SDD/Expedientes/0003-DocsAsCode/actuaciones/020-constancia-pr-p3-manifiesto-del-portal.md#L10-L13` |
| 021 | constancia | 11-03 | PR-P4: build MkDocs, alta inicial, `portal_negativo.py` | `SDD/Expedientes/0003-DocsAsCode/actuaciones/021-constancia-pr-p4-build-del-portal.md#L10-L13` |
| 022 | constancia | 11-03 | PR-P5: capa para agentes y `portal_salida.py` | `SDD/Expedientes/0003-DocsAsCode/actuaciones/022-constancia-pr-p5-capa-para-agentes.md#L10-L13` |
| 023 | constancia | 11-03 | PR-P6: referencia de API y Redoc vendorizado; recuento a bloquea | `SDD/Expedientes/0003-DocsAsCode/actuaciones/023-constancia-pr-p6-referencia-de-api.md#L10-L13` |
| 024 | constancia | 11-03 | PR-P7: imagen nginx, `probar.sh`, controles del portal a bloquea; sigue PR-P8 en el repositorio de despliegue | `SDD/Expedientes/0003-DocsAsCode/actuaciones/024-constancia-pr-p7-imagen-del-portal.md#L15-L56` |

Evidencias: 001 registra por SHA-256 las piezas de la mesa (informes, propuesta, refutación, votos, resolución), que viven fuera del repo (`SDD/Expedientes/0003-DocsAsCode/evidencia/001-registro-de-la-mesa.txt#L1-L8`); 002 mide la visibilidad de Lab-Geometria, Lab-Geometria.Documentacion y Lab-Documentos: públicas por dos métodos (`SDD/Expedientes/0003-DocsAsCode/evidencia/002-visibilidad-de-repositorios.txt#L5-L16`).

### §6.3 Resolución del portal (folio 018)

- **Excepción de la mesa:** el dominio y la exposición pública los decide el PO; el portal se construye y verifica, no se expone sin su ok (`SDD/Expedientes/0003-DocsAsCode/actuaciones/018-resolucion-portal-de-documentacion.md#L10-L15`).
- **Hallazgo:** filtrar por `delivery` no filtra nada, porque siempre vale `[publico]`; de ahí el manifiesto (`SDD/Expedientes/0003-DocsAsCode/actuaciones/018-resolucion-portal-de-documentacion.md#L17-L29`).
- **Generador:** MkDocs Material (3 de 4), con los descartados y sus motivos (Docusaurus, Starlight, Mintlify/Vercel, GitHub Pages, servir desde el front o la API) (`SDD/Expedientes/0003-DocsAsCode/actuaciones/018-resolucion-portal-de-documentacion.md#L30-L36`).
- **URLs, `llms.txt`, `.well-known`, referencia de API y controles nuevos** (`SDD/Expedientes/0003-DocsAsCode/actuaciones/018-resolucion-portal-de-documentacion.md#L37-L65`).
- **CI y publicación:** la imagen y el servicio de contenedor viven en un repositorio privado de despliegue que no entra al build público; ingress y hostname pendientes del PO (`SDD/Expedientes/0003-DocsAsCode/actuaciones/018-resolucion-portal-de-documentacion.md#L66-L74`).
- **Plan PR-P1..PR-P10:** P1–P7 en Lab-Geometria (folios 018–024); P8–P10 en el repositorio privado, P10 con ok del PO (`SDD/Expedientes/0003-DocsAsCode/actuaciones/018-resolucion-portal-de-documentacion.md#L88-L101`).

---

## §7 Divergencias y no verificable

| # | Tipo | Observación | Cita |
| --- | --- | --- | --- |
| V-1 | obsoleto | La regla de entrega dice que la instantánea OpenAPI «hoy no existe en el repositorio»; existe desde T-5 y la regenera `instantanea-openapi` | `docs-as-code/regla-de-entrega.md#L53-L54`, `.github/workflows/docs.yml#L136-L161` |
| V-2 | divergencia | La regla de entrega ancla `delivery-publico` en `scripts/docs-local.sh:87` y `:101`; en 9cc8e3a la 87 es el paso `huella` y la 101 una línea en blanco; el control está en las líneas 94 y 139 | `docs-as-code/regla-de-entrega.md#L50-L51`, `scripts/docs-local.sh#L94-L94`, `scripts/docs-local.sh#L139-L139` |
| V-3 | obsoleto | El índice de `docs-as-code/` lista sólo seis piezas de T-1 y promete sumar las siguientes en sus PR; faltan catálogo, regla de entrega, RD-03, controles, portal, API y fichas de concepto | `docs-as-code/README.md#L23-L33` |
| V-4 | contradicción | La ficha mantiene D-03 «sin sitio publicado», CL-14 «Sitio: no» y H-01 default «No»; el folio 018 resolvió construir el portal (aún sin exponer). La ficha no se actualizó | `docs-as-code/ficha-diseno-documental.md#L57-L57`, `docs-as-code/ficha-diseno-documental.md#L91-L91`, `docs-as-code/ficha-diseno-documental.md#L99-L99`, `SDD/Expedientes/0003-DocsAsCode/actuaciones/018-resolucion-portal-de-documentacion.md#L10-L15` |
| V-5 | obsoleto | «Todo arranca en avisa; sólo `docs-as-code/**` pasa a bloquea» (cómo intervenir, cabecera de `docs.yml` y el párrafo del README de controles, que contradice su propia tabla de modos); hoy bloquean además `cobertura-conceptos`, `recall-conceptos`, `recuento-openapi`, `portal · manifiesto` y el paso del portal, con `docs-as-code/**` todavía en avisa. Los docstrings de `portal_manifiesto.py`, `portal_negativo.py` y `portal_salida.py` siguen diciendo «Arranca en avisa» | `docs-as-code/como-intervenir.md#L47-L49`, `.github/workflows/docs.yml#L11-L15`, `docs-as-code/controles/README.md#L68-L72`, `docs-as-code/controles/README.md#L79-L83`, `scripts/docs-local.sh#L104-L131`, `docs-as-code/controles/portal_manifiesto.py#L17-L17`, `docs-as-code/controles/portal_negativo.py#L29-L29`, `docs-as-code/controles/portal_salida.py#L27-L27` |
| V-6 | hueco | La tabla de modos del README de controles no tiene filas para `cobertura-conceptos` ni `recall-conceptos`, que la compuerta corre en bloquea | `docs-as-code/controles/README.md#L56-L73`, `scripts/docs-local.sh#L102-L109` |
| V-7 | divergencia | El catálogo del punto de uso tiene 5 filas con `linea-desplazada` contra `WorkSubmission.razor` (corrida de `anclas` al indexar); el control está en avisa y no frena | `docs-as-code/punto-de-uso/catalogo.md#L59-L64`, `scripts/docs-local.sh#L98-L98` |
| V-8 | divergencia | `dg.py` lee `dominios.txt` para el subcomando `ai`, pero la copia no lo trae; `ai` saldría con error de uso. La compuerta no lo invoca | `.docs-guard/dg.py#L378-L379`, `.docs-guard/dg.py#L406-L408`, `.docs-guard/source.lock#L10-L13` |
| V-9 | hueco | La resolución 003 dice «Cierra con: constancia de T-4B» (entrada en la ia-db); no hay folio de T-4B en el expediente | `SDD/Expedientes/0003-DocsAsCode/actuaciones/003-resolucion-diseno-docs-as-code.md#L56-L65` |
| V-10 | divergencia | La cifra «diecisiete» de Contratos-REST no coincide con las 19 operaciones de la instantánea; está elevada y exceptuada hasta 2027-02-03 | `docs-as-code/controles/recuento-elevados.txt#L11-L11` |
| V-11 | divergencia | `versiones-fijas` sigue con hallazgos en `ci.yml`, `e2e.yml` y `deploy/Dockerfile*` (16 en 4 archivos en la corrida al indexar); queda en avisa desde PR-P2 | `scripts/docs-local.sh#L125-L127`, `SDD/Expedientes/0003-DocsAsCode/actuaciones/024-constancia-pr-p7-imagen-del-portal.md#L39-L42` |
| V-12 | otro | Las nueve fichas de concepto están en `borrador`; ninguna se sirve hasta que el PO firme (→ 20) | `docs-as-code/controles/cobertura_conceptos.py#L6-L10`, `docs-as-code/ayuda/conceptos/volumen.md#L8-L8` |
| V-13 | otro | El comentario del Dockerfile del portal dice que el contexto deja pasar `README.md`, `docs-as-code/` y `.docs-guard/`; el `.dockerignore` suma `docker/docs/nginx.conf` | `docker/docs/Dockerfile#L9-L10`, `docker/docs/Dockerfile.dockerignore#L6-L6` |
| V-14 | obsoleto | El comentario de `mkdocs.yml` dice que la reescritura de enlaces y `portal_salida.py` «llegan con PR-P5»; ya están | `docs-as-code/portal/mkdocs.yml#L7-L10`, `docs-as-code/portal/agentes.py#L7-L11` |
| V-15 | no verificado | **no verificado**: PR-P8..PR-P10 (servicio del portal, contenedor sin ingress, exposición pública) viven en un repositorio privado de despliegue; desde este repo no se puede saber si el portal está levantado ni con qué dominio | `SDD/Expedientes/0003-DocsAsCode/actuaciones/018-resolucion-portal-de-documentacion.md#L99-L101`, `SDD/Expedientes/0003-DocsAsCode/actuaciones/024-constancia-pr-p7-imagen-del-portal.md#L56-L56` |
| V-16 | no verificado | **no verificado**: el build del portal y `probar.sh` no se corrieron al indexar (necesitan docker y red); vale lo declarado en el folio 024 | `SDD/Expedientes/0003-DocsAsCode/actuaciones/024-constancia-pr-p7-imagen-del-portal.md#L45-L47` |
| V-17 | no verificado | **no verificado**: las piezas de la mesa (evidencia 001) están fuera del repo; sólo constan sus huellas | `SDD/Expedientes/0003-DocsAsCode/evidencia/001-registro-de-la-mesa.txt#L1-L3` |
| V-18 | no verificado | **no verificado**: si el ajuste del repositorio que deja a Actions crear PRs sigue apagado (decisión del PO); de eso depende que `instantanea-openapi` abra el PR o falle con issue | `SDD/Expedientes/0003-DocsAsCode/actuaciones/016-constancia-revision-externa-r-g1-instantanea-openapi.md#L31-L33` |
| V-19 | divergencia | El aviso `recuento-codigos` de A-09 (`POST /v1/cuentas/{id}/reseteo-de-contrasena` declara 400 en Contratos-REST y la instantánea no lo documenta), elevado en el folio 016, sigue en la corrida de `recuento-openapi` al indexar; no frena porque es aviso (detalle del contrato → 06) | `SDD/Expedientes/0003-DocsAsCode/actuaciones/016-constancia-revision-externa-r-g1-instantanea-openapi.md#L35-L40`, `docs-as-code/controles/recuento_openapi.py#L14-L15` |
| V-20 | divergencia | Cómo intervenir dice que la copia de `docs-guard` trae «su configuración de `markdownlint-cli2`»; `source.lock` sólo lista `dg.py` y los tres esquemas, no hay configuración de markdownlint versionada y la compuerta no lo corre | `docs-as-code/como-intervenir.md#L39-L40`, `.docs-guard/source.lock#L10-L13`, `scripts/docs-local.sh#L87-L139` |

---

## §8 Fuentes

- `docs-as-code/*.md`
- `docs-as-code/reglas/*.md`
- `docs-as-code/punto-de-uso/*.md`
- `docs-as-code/ayuda/conceptos/*.md`
- `docs-as-code/api/*`
- `docs-as-code/controles/*`
- `docs-as-code/portal/*.py`
- `docs-as-code/portal/*.yml`
- `docs-as-code/portal/requirements-docs.txt`
- `docs-as-code/portal/pruebas/*.golden`
- `.docs-guard/*`
- `.docs-guard/esquemas/*.json`
- `docker/docs/*`
- `scripts/docs-local.sh`
- `scripts/docs-portal.sh`
- `.github/workflows/docs.yml`
- `.github/workflows/docs-programado.yml`
- `SDD/Expedientes/0003-DocsAsCode/README.md`
- `SDD/Expedientes/0003-DocsAsCode/actuaciones/*.md`
- `SDD/Expedientes/0003-DocsAsCode/evidencia/*.txt`
