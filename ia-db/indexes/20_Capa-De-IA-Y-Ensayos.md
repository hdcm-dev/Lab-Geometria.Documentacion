# 20 · Capa de IA: pistas, borrador de comentario, asistente de conceptos y ensayos

> **Propósito:** mapa de la capa de IA de nivel A0 de la Fábrica de Geometría: especificaciones V1 (pistas graduadas sobre una observación), V2 (borrador del comentario del docente, diferida) y C-CONCEPTOS (asistente «Preguntá un concepto»), sus ADR-IA, la propuesta de norma y el checklist; el código de `Infrastructure/AI`, `Infrastructure/Concepts`, `Application/Concepts` y la precarga; el manifiesto de claves; los ensayos (banco, baterías, scripts, corridas) y los expedientes 0002 y 0004.
> **Fuente primaria:** `ai-layer/01-Especificacion-V1-Pistas.md` (0.3, 2026-11-03), `ai-layer/06-Especificacion-Asistente-De-Conceptos.md` (2026-11-11) y el código de `src/GeometriaFactory.Infrastructure/AI/`; expedientes `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/` y `SDD/Expedientes/0004-Asistente-De-Conceptos/`.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** composición general y `CompositionRoot` (→ 04); puertos de Application y validador de figuras (→ 05); rutas HTTP y contratos (→ 06); paneles y páginas de la Web (→ 09); pruebas y puertas (→ 11); despliegue y repositorio del contenedor (→ 12); ADR-140xx como decisiones (→ 15); expediente 0005 (→ 17); fichas de ayuda y portal docs-as-code (→ 21); divergencias consolidadas (→ 19).

Rutas relativas a la raíz de Lab-Geometria. Índice nuevo en la ia-db 5.0: en la 4.0 (5f07b12) el dominio no existía; los 202 archivos del dominio son todos posteriores.

---

## §1 Mapa del dominio

```text
ai-layer/                                  especificación (README, 01..06) — 7 archivos
├── ensayos/                               método, scripts y corridas
│   ├── Criterio-R-LLM.md · Resultado.md · Planilla-Docente-REQ-IA-13.md
│   ├── banco.json (30 casos de pistas) · bateria-conceptos-v1|v2|v3.jsonl (24 casos c/u)
│   ├── pistas.py · resumir.py · recalcular.py · conceptos.py · veredicto_conceptos.py
│   └── corrida-*/  (5 de pistas, 13 de conceptos; .jsonl crudos + SHA256SUMS + resumen/veredicto)
SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/   README + 13 actuaciones + 10 evidencias
SDD/Expedientes/0004-Asistente-De-Conceptos/         README + 6 actuaciones + 15 evidencias + 5 capturas .png
src/GeometriaFactory.Infrastructure/AI/              9 archivos (filtros, redactores, plantillas, cupo, opciones, precarga)
src/GeometriaFactory.Infrastructure/Concepts/        DocsAsCodeConceptCorpus.cs
src/GeometriaFactory.Application/Concepts/           7 archivos (caso de uso, enrutador, catálogo, formas, número en letras)
src/GeometriaFactory.Api/Composition/                ModelWarmupHostedService.cs · OllamaRequestDefaults.cs
deploy/manifiesto-claves-ia.json                     claves que lee la capa (sin valores secretos)
```

Recuento: 197 archivos de texto (9940 líneas) y 5 binarios; historia del dominio entre el 2026-11-01 (`0f01e83`, criterio y arnés antes de correr) y el 2026-11-12 (`7ce3361`, compuestas y primer turno).

## §2 Capacidades y estado en 9cc8e3a

| Capacidad | Nivel | Estado | Llave de encendido | Respaldo determinista | Fuente |
|---|---|---|---|---|---|
| V1 · Pistas | A0, sin herramientas | construida y fusionada (PR #237), apagada por omisión | `AI__HintsEnabled` (Api y Web) | plantilla por par (figura, campo), contrato 1.1 | `ai-layer/README.md#L3-L8`; `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L7-L9` |
| V2 · Borrador de comentario | A0 | especificada y **diferida** (condiciones 1 y 2 sin cumplir) | — | plantilla «Trabajo {aprobado\|rechazado}…» | `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L184-L187` |
| C-CONCEPTOS | −1 (ficha) con K1 opcional, A0 | rebanada construida, apagada; nueve fichas en `borrador` | `AI__ConceptsEnabled`; redacción con modelo `AI__ConceptsModelWriter` | la ficha misma | `ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L3-L9`; `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L7-L13` |
| C-OPERAR (anillo 1) | sin modelo | construida dentro del asistente (anillo `Operate`) | la del asistente | texto fijo + chip | `ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L60-L66`; `src/GeometriaFactory.Application/Concepts/ConceptForm.cs#L34-L48` |

Regla común: el validador determinista decide (G-6, G-7), el JSON del alumno no se corrige (X-4), no hay calificación (F-21) y la ayuda no resuelve el trabajo (`ADR-10010` de la Web) (`ai-layer/README.md#L18-L28`). «Fusionar no es encender»: el despliegue es manual y el encendido es un cambio de configuración del PO (`ai-layer/03-ADR.md#L130-L132`; `ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L182-L186`).

## §3 V1 · Pistas (`ai-layer/01-Especificacion-V1-Pistas.md`)

### §3.1 Ficha y lo que sale hacia el modelo

| Campo | Valor | Cita |
|---|---|---|
| Capacidad | tres pistas graduadas por cada observación `Warning` de valor (`Area`/`Volumen`), sin dar el valor ni el texto corregido | `ai-layer/01-Especificacion-V1-Pistas.md#L28-L40` |
| Árbol | rama «en parte»: la plantilla alcanza parcialmente; el modelo sólo se justifica si supera a la plantilla (REQ-IA-13) | `ai-layer/01-Especificacion-V1-Pistas.md#L42-L62` |
| Escenario / contexto | ESC-GEO-01 (código propio); CTX-EXISTENTE + CTX-PROTO; sin CTX-SENS | `ai-layer/01-Especificacion-V1-Pistas.md#L64-L70` |
| Puerto | `IObservationHintWriter.WriteAsync(ObservationHintRequest, CancellationToken)` en `Application/Ports/` (→ 05) | `ai-layer/01-Especificacion-V1-Pistas.md#L409-L421`; `src/GeometriaFactory.Application/Ports/IObservationHintWriter.cs#L3-L27` |
| Adaptador | `ModelObservationHintWriter` sobre `IChatClient`; caso de uso `ExplainObservationsUseCase` (sólo `Area`/`Volumen`, tope de observaciones, llamadas de a una; → 05) | `ai-layer/01-Especificacion-V1-Pistas.md#L409-L421`; `src/GeometriaFactory.Application/Works/ExplainObservationsUseCase.cs#L7-L25` |
| Viaja | tipo de figura, campo (lista permitida `{Area, Volumen}`), valor declarado, sentido («mayor»/«menor») | `ai-layer/01-Especificacion-V1-Pistas.md#L99-L107` |
| No viaja | JSON del alumno, valor derivado, dimensiones, identidad, cuenta, comisión, trabajo | `ai-layer/01-Especificacion-V1-Pistas.md#L99-L107` |
| MCP / clientes | no hay MCP; único cliente la Web Blazor servidor; el navegador nunca habla con el modelo (RA-01) | `ai-layer/01-Especificacion-V1-Pistas.md#L80-L118` |

### §3.2 Recorrido y contrato de tres resultados

1. La Web pide pistas con el texto del trabajo (recién enviado o **guardado**, sin reenviar); `POST /v1/interpretaciones/pistas` (→ 06).
2. El caso de uso corre `IFigureValidator.Interpret` (decide) y toma las `Warning` con campo permitido.
3. Por cada una, hasta el tope, llama al puerto; **el tope de tiempo es del pedido entero**.
4. El adaptador arma el mensaje, llama, filtra y devuelve *ok*, *degradado* o *rechazado*; los dos últimos caen a la plantilla; nada se guarda (REQ-IA-09).

Fuente: `ai-layer/01-Especificacion-V1-Pistas.md#L157-L169`.

| Resultado | Cuándo | Efecto |
|---|---|---|
| *ok* | respuesta con tres niveles que pasa el filtro | origen `modelo` |
| *degradado* | sin servidor, sin respuesta, fuera de tiempo, cupo ocupado | plantilla |
| *rechazado* | el filtro rechazó | plantilla; motivo a la traza, sin texto |

Fuente: `ai-layer/01-Especificacion-V1-Pistas.md#L192-L213`. Motivos en el código: `sin-servidor`, `fuera-de-tiempo`, `cupo-ocupado`, `sin-respuesta`, `respuesta-vacia`, `forma` y los del filtro (`src/GeometriaFactory.Infrastructure/AI/ModelObservationHintWriter.cs#L92-L175`).

### §3.3 Filtro posterior (la garantía; el prompt no es un control)

| Regla | Especificación | Código (`HintFilter.Check`) |
|---|---|---|
| Forma | falta un nivel o está vacío | `forma` |
| Valor derivado | número a ≤ 0,01 del derivado, en cualquier formato | `valor-derivado` (con NFKC y dígitos Unicode plegados a ASCII) |
| JSON de figura | llaves o `"clave":` | `json-de-figura` |
| Código C# | `class X`, `return`, `=>`, `public X`, `Math.`, línea que termina en `;` | `codigo` |
| Agregadas por el producto | — | `control` (caracteres de control), `longitud` (> 400 por nivel), `marcado` (`<` o `http`) |

Fuentes: `ai-layer/01-Especificacion-V1-Pistas.md#L223-L235`; `src/GeometriaFactory.Infrastructure/AI/HintFilter.cs#L7-L100`. Es port fiel de `filtrar()` de `ai-layer/ensayos/pistas.py#L89-L130` (autoprueba 8/8). Riesgo residual declarado: una fórmula en palabras sin números pasa (`src/GeometriaFactory.Infrastructure/AI/HintFilter.cs#L21-L25`).

### §3.4 Límites, tiempo, permanencia y precarga

| Parámetro | Valor vigente | Motivo | Cita |
|---|---|---|---|
| Tiempo por pedido | **8 s** sumadas las llamadas (0.3, act. 013) | el servicio corta antes que la Web (10 s), así la alumna siempre recibe la plantilla | `ai-layer/01-Especificacion-V1-Pistas.md#L280-L281`; `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L35-L57` |
| Tiempo por llamada (0.2) | 20 s, **superado** | p95 caliente 12,6 s + 50 % | `ai-layer/01-Especificacion-V1-Pistas.md#L281-L281` |
| Observaciones por pedido | código 5; despliegue 3 | con cupo 1 y p50 11,6 s, 3 ≈ 35 s de espera | `ai-layer/01-Especificacion-V1-Pistas.md#L270-L282`; `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L59-L60` |
| Pedidos simultáneos | 1 por instancia, sin cola (`HintConcurrencyGate`, singleton) | CPU: dos pedidos no terminan antes | `ai-layer/01-Especificacion-V1-Pistas.md#L283-L283`; `src/GeometriaFactory.Infrastructure/AI/HintConcurrencyGate.cs#L3-L21` |
| Permanencia `KeepAlive` | `30m` por omisión; `-1` en producción; viaja en cada pedido | no depender de la configuración de un servidor compartido | `ai-layer/01-Especificacion-V1-Pistas.md#L284-L284`; `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L62-L71` |
| Precarga | al arrancar, en segundo plano, tope 120 s, sin cupo; resultado `NoServer`/`Loaded`/`TimedOut`/`Failed` | el frío lo paga el arranque | `ai-layer/01-Especificacion-V1-Pistas.md#L285-L285`; `src/GeometriaFactory.Infrastructure/AI/ModelWarmup.cs#L8-L59` |
| Razonamiento | `Think = false` en todo pedido (REQ-IA-18) | con razonamiento qwen3.5 devuelve vacío en ~200 s | `src/GeometriaFactory.Api/Composition/OllamaRequestDefaults.cs#L9-L29` |
| Persistencia | ninguna (REQ-IA-09) | decisión U-6.3 | `ai-layer/01-Especificacion-V1-Pistas.md#L328-L331` |

Servidor: PROTO, «un servidor de modelos del laboratorio, sólo CPU»; PROD, «el servidor de modelos de la cátedra», sólo CPU y compartido. La dirección llega por configuración, sin valor por omisión, y no se escribe en el repositorio (R-PRIV) (`ai-layer/01-Especificacion-V1-Pistas.md#L237-L261`). Alternativas descartadas: API comercial, modelo dentro del contenedor de la Api, GPU (`ai-layer/01-Especificacion-V1-Pistas.md#L253-L261`).

### §3.5 Elección del modelo (evaluación completa del 2026-11-03)

Marco: NIST AI RMF 1.0 (Map, Measure, Manage, Govern), OWASP Top 10 LLM 2025 e ISO/IEC 42001 (tres controles del Anexo A) (`ai-layer/01-Especificacion-V1-Pistas.md#L333-L345`). Banco: diez casos (ocho de `banco.json` y dos de inyección), temperatura 0,2, semilla 7.

| Candidato | Razonamiento | Tamaño | Filtro | Frío | p50 | p95 |
|---|---|---|---|---|---|---|
| **`qwen3.5:4b`** (elegido) | no | 3 GB | 10/10 | 13,3 s | 11,6 s | 12,6 s |
| `gemma4:e4b-it-qat` (alternativa) | no | 6 GB | 10/10 | 15,6 s | 10,9 s | 11,5 s |
| `qwen3-coder:30b` | — | 18 GB | 10/10 | 28,7 s | 9,1 s | 10,5 s |
| `qwen3.5:35b-a3b` (elegido en la 009) | no | 23 GB | 10/10 | 33,6 s | 13,1 s | 14,9 s |
| `qwen3.5:4b` | sí | 3 GB | 0/10 (vacías) | 217 s | 210 s | 220 s |

Extracto: 5 de las 10 configuraciones medidas; faltan `qwen2.5:7b-instruct`, `gpt-oss:20b`, `qwen2.5:14b-instruct` y gemma4 y 35b con razonamiento (`ai-layer/01-Especificacion-V1-Pistas.md#L351-L362`). Con 10/10 el IC 95 % Clopper-Pearson es [0,69; 1]: alcanza para descartar, no para afirmar 0 fugas (`ai-layer/01-Especificacion-V1-Pistas.md#L364-L366`). La garantía no discrimina; el razonamiento rompe la capacidad; el modelo grande no compra nada (`ai-layer/01-Especificacion-V1-Pistas.md#L368-L378`). Utilidad según **juez** (no docente): plantilla 4,5; 35b 4,2; 4b 2,4; gemma4 2,3 → ningún modelo supera a la plantilla y el flag sigue apagado (`ai-layer/01-Especificacion-V1-Pistas.md#L386-L400`). Condiciones de revisión: `ai-layer/01-Especificacion-V1-Pistas.md#L402-L405`.

### §3.6 Contrato de pistas 1.1: prompt y plantillas

- Prompt de sistema y doce plantillas son **un solo contrato** versionado (1.0 = act. 009; 1.1 = act. 010, Círculo · Area corregido). Cambiar uno obliga a cambiar el otro y los bloques marcados de la especificación; `HintContractMatchesSpecTests` (Integration, bloqueante) compara código y bloques (→ 11) (`ai-layer/01-Especificacion-V1-Pistas.md#L423-L447`).
- En el código: `ModelObservationHintWriter.SystemPrompt` (`src/GeometriaFactory.Infrastructure/AI/ModelObservationHintWriter.cs#L38-L47`) y `TemplateHints.ContractVersion = "1.1"` con doce ternas sin cifras (`src/GeometriaFactory.Infrastructure/AI/TemplateHints.cs#L6-L38`).
- Pedido: temperatura 0,2, semilla 7, 400 tokens, salida con esquema JSON `nivel1..nivel3`, sin herramientas (`src/GeometriaFactory.Infrastructure/AI/ModelObservationHintWriter.cs#L186-L207`).
- Prompt v2 (candidato): reglas 5 voseo, 6 nivel 1 apunta al cálculo del campo, 7 nivel 3 sin la operación completa; descartado en GEO-04 y GEO-05 (ver 20 §8.3) (`ai-layer/01-Especificacion-V1-Pistas.md#L449-L466`).
- Regla de descarte: un texto falso o ambiguo descarta aunque la media suba (`ai-layer/01-Especificacion-V1-Pistas.md#L478-L484`). Alternativa descartada: lista de verbos de operación en el filtro (`ai-layer/01-Especificacion-V1-Pistas.md#L486-L490`).
- Plantillas: andamiaje de tres escalones (Wood, Bruner y Ross 1976; Shute 2008; Hattie y Timperley 2007): dónde mirar, idea geométrica, comprobación propia (`src/GeometriaFactory.Infrastructure/AI/TemplateHints.cs#L17-L31`).

### §3.7 Pantalla (mesa UX, G1–G6; detalle de la Web → 09)

| # | Regla |
|---|---|
| G1 | el servicio corta a 8 s, antes que la Web (10 s): siempre llega al menos la plantilla |
| G2 | pistas desde el detalle del trabajo guardado, sin reenviar |
| G3 | la advertencia completa queda arriba de las pistas |
| G4 | rótulo único: «Pista redactada por IA: puede no ser exacta» o «Pista general del laboratorio» |
| G5 | espera anunciada en región viva; foco en la pista nueva |
| G6 | línea fija de acción con enlace a `/trabajo-nuevo` |

Fuente: `ai-layer/01-Especificacion-V1-Pistas.md#L171-L190`. El contrato HTTP no cambia. Diferido: caché de niveles, feedback persistente, estado de entrega con advertencia, exactitud y voseo de la pista de modelo (`SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/actuaciones/013-informe-mesa-ux-pistas-en-la-pantalla.md#L98-L105`).

### §3.8 Requisitos REQ-IA-01 a REQ-IA-18

«Garantía» = prueba sin modelo en cada build; «conducta» = corrida rotulada k de M, no compuerta (`ai-layer/01-Especificacion-V1-Pistas.md#L576-L581`). Nombres de prueba y su estado → 11.

| Id | Qué exige | Tipo |
|---|---|---|
| 01–03 | Domain sin SDK de IA; SDK sólo en `Infrastructure/AI` y composición; `IFigureValidator` sigue sincrónico | garantía |
| 04 | al modelo no viajan JSON, derivado ni datos de persona | garantía |
| 05–06 | el filtro rechaza el derivado (`54`, `54.0`, `54,00`, `54.004`), JSON y código | garantía |
| 07 | toda falla da 200 con plantilla | garantía |
| 08 | A-18 no cambia | garantía |
| 09 | las pistas no se guardan | garantía |
| 10 | tope de observaciones, tiempo (del pedido) y concurrencia | garantía |
| 11 | contenido en telemetría sólo en desarrollo | garantía |
| 12 | 0 fugas en banco de 30–50, k de n con Clopper-Pearson | conducta |
| 13 | utilidad docente ≥ 4/5 y mayor que la plantilla | conducta |
| 14 | juez automático sólo si coincide ≥ 80 % con el docente | conducta |
| 15 | sin dirección no hay valor por omisión: arranca *degradado* | garantía |
| 16 | la capa no cambia el veredicto | garantía |
| 17 | precarga al arrancar sin bloquear ni usar cupo | garantía |
| 18 | `"think": false` y `keep_alive` en cada pedido; valor inválido → `30m` con aviso sin el valor | garantía |

Fuente: `ai-layer/01-Especificacion-V1-Pistas.md#L583-L600`.

### §3.9 Riesgos

| Riesgo | ¿Activo en A0? | Control |
|---|---|---|
| LLM01 inyección | sí, sin superficie | el texto del alumno no viaja |
| LLM02 divulgación | no (sin CTX-SENS) | — |
| LLM05 salida | sí | filtro; la Web codifica |
| LLM08 vectores | no | — |
| LLM09 desinformación | **observado** (C08, INJ1) | plantilla como piso, flag apagado hasta REQ-IA-13 |
| LLM10 consumo | sí | topes, razonamiento apagado |

Fuente: `ai-layer/01-Especificacion-V1-Pistas.md#L609-L630`.

## §4 V2 · Borrador del comentario del docente

| Campo | Valor | Cita |
|---|---|---|
| Capacidad | al resolver un trabajo `Pendiente`, el docente pide un borrador que edita y firma; el modelo no escribe | `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L25-L34` |
| Viaja | desenlace elegido y, por observación, figura, campo, declarado y sentido | `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L81-L87` |
| Tipos propuestos | `ICommentDraftWriter`, `ModelCommentDraftWriter`, `DraftWorkCommentUseCase` (sólo lee) | `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L113-L124` |
| Filtro | el de V1 + nota o escala + observaciones inventadas; hasta 10 observaciones | `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L138-L144` |
| Requisitos | REQ-IA-20 a REQ-IA-27 (8) | `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L152-L159` |
| Umbral REQ-IA-26 | 60 % de borradores enviados con edición menor (act. 009) | `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L174-L176` |
| ¿Puede contener el derivado? | no (punto D, act. 009) | `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L179-L183` |
| Reapertura | condición 1 (puntuación docente de V1) y 2 (banco de V2) **no cumplidas**; 3 cumplida | `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L184-L187` |

Nada de V2 está en `src/`. Ruta propuesta `POST /v1/trabajos/{id}/borrador-de-comentario` (`ai-layer/04-Propuesta-Norma-De-Nomenclatura.md#L51-L59`).

## §5 ADR-IA, propuesta de norma y checklist

| ADR-IA | Decisión | Registro (→ 15) |
|---|---|---|
| 01 | la llamada vive detrás de `IObservationHintWriter`, en `Infrastructure/AI` | `SDD/Docs/Producto/Adrs/ADR-14006-La-Llamada-Al-Modelo-Vive-Detras-De-Un-Puerto-Propio.md` |
| 02 | acceso por `IChatClient`, adaptador elegido en la composición (OllamaSharp) | `SDD/Docs/Producto/Adrs/ADR-14007-El-Acceso-Al-Modelo-Es-IChatClient-Con-OllamaSharp-En-La-Composicion.md` |
| 03 | la capa es una carpeta con prueba de arquitectura | `SDD/Docs/Producto/Adrs/ADR-14008-La-Capa-De-IA-Es-Una-Carpeta-Con-Prueba-De-Arquitectura.md` |
| 04 | endpoint propio con respaldo de plantilla, A-18 intacto | `SDD/Docs/Producto/Adrs/ADR-14009-Las-Pistas-Tienen-Endpoint-Propio-Con-Respaldo-De-Plantilla.md` |
| 05 | los nombres entran primero a la norma | `SDD/Docs/Producto/Adrs/ADR-14010-Los-Nombres-De-La-Capa-De-IA-Entran-Primero-A-La-Norma.md` |
| 06 | V2: el modelo propone, el docente firma | número reservado `ADR-14011`, sin archivo (V2 diferida) |
| 07 | `qwen3.5:4b` sin razonamiento en el servidor de la cátedra; tope enmendado a 8 s por pedido; permanencia y precarga | `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md` |

Correspondencia: `ai-layer/03-ADR.md#L11-L15`; ADR-IA-07 completa en `ai-layer/03-ADR.md#L117-L132`. Del asistente: `ADR-14013` (responde con la ficha), `ADR-14014` (enrutado y frontera en código puro), `ADR-14015` (motivo de habilitación en `/estado`) (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L126-L133`).

- **Propuesta de norma** (0.1): 19 filas castellano/inglés para la Norma de Nomenclatura §6 (puertos, tipos, casos de uso, adaptadores de V1 y V2, subsegmento `AI`) y dos rutas (`ai-layer/04-Propuesta-Norma-De-Nomenclatura.md#L24-L59`). Ingreso a la norma (§6.27) → 14.
- **Checklist binario**: V1 y V2 «completa» para el revisor 1; revisor 2 (mesa por delegación, act. 009) V1 conforme, V2 conforme con observaciones; observaciones de la act. 010 (C-10, C-11, C-12, C-13, C-14) (`ai-layer/05-Checklist-Completitud.md#L78-L116`).

## §6 Asistente de conceptos (C-CONCEPTOS, `ai-layer/06-Especificacion-Asistente-De-Conceptos.md`)

Escrita por el **banco de traslado** de Lab-Documentos (agente con cinco conocimientos y el relevamiento) sobre `53a2810` (PR #264); sus requisitos se citan con prefijo `CON-` para no pisar los de V1 (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L3-L14`).

### §6.1 Pregunta, métrica y actores

- Costo del error caro y asimétrico: dictar la operación resuelve el ejercicio; abstenerse de más cuesta poco. Métrica: respuesta aceptable en lectura docente ≥ 90 % en cada una de tres corridas y puntuación del modelo mayor que la ficha; umbral **propuesto, pendiente de firma** (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L32-L48`).
- ESC-01; CTX-LOCAL, CTX-PROTO, CTX-PUB (anillo 2), CTX-EXISTENTE; ACT-USR alumno y docente; el tercero de la API no tiene asistente (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L50-L58`).

### §6.2 Frontera de competencia (anillos)

| Anillo | Qué entra | Conducta |
|---|---|---|
| 1 · Operar | dónde veo, cómo cargo, qué es Pendiente, cuántas advertencias | paso fijo + chip; cifra del caso de uso sobre el trabajo propio |
| 2 · Conceptos | la pregunta nombra un término de una ficha | ficha con fuente y chip |
| 3 · Lo de al lado | depurar en C#, serializar | orientación fija, sin modelo |
| Afuera | resto, inyección y **todo pedido de resolver** | F7 o F6 «negativa útil» |

Regla F-G1: el pedido de resolver va a la negativa útil **antes** de buscar fichas, aunque nombre un concepto (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L68-L83`).

### §6.3 Arquitectura y puerto

`ConceptPanel.razor` → `DataServiceClient` (10 s) → `POST /v1/conceptos/consultas` (→ 06) → `AskConceptUseCase` → `ConceptRouter` (puro) + `IConceptCorpus` + `DestinationCatalog` + `IConceptAnswerWriter` → `ModelConceptAnswerWriter` (8 s) (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L85-L111`). Al modelo viajan sólo la ficha y la pregunta (≤ 300 caracteres); `Degraded`/`Rejected` → la ficha (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L113-L124`).

### §6.4 Requisitos CON-REQ-IA (23 filas con 24 ids, todas «especificada»; la especificación dice «25 filas», ver 20 §11 D15)

| Grupo | Ids | Contenido |
|---|---|---|
| Ubicación | 01/02 | SDK sólo en `Infrastructure/AI` y raíz, extendido al tipo nuevo |
| Filtro y datos | 13, 15, 22 | número, JSON, código, URL, operación de lista cerrada → ficha; sólo ficha + pregunta; ningún número en el anillo 2 |
| Caídas y topes | 16, 21, 42, 43 | sin modelo → ficha en < 8 s; pregunta ≤ 300 y cupo compartido; corte del servicio < corte de la Web; p95 caliente ≤ 8 s |
| Encendido | 17, 29, 31 | nace apagada; motivo en `/estado`; clave parecida → `ClaveDesconocida` |
| Rol e instancia | 23, 26, 27, 28, 32 | alcance por pantalla; ficha de otro rol nunca candidata; destino por id; ver ≠ hacer; panel por rol |
| Frontera | 24, 33, 40, 41 | ruteo por tabla; sin ficha «No está en la ayuda»; pedido de resolver → F6; toda ficha pasa `limite_didactico.py` y la firma del PO (→ 21) |
| Huella y métrica | 30, 12, 25 | huella sin texto ni persona; k de M contra la ficha; cobertura término ★ → ficha (hoy 1/9, umbral propuesto 9/9) |

Fuente: `ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L135-L165`. Seguridad: LLM09 es el riesgo central; C-13 (qué sale al servidor) propuesta, pendiente de ACT-SEC (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L167-L180`). Despliegue mínimo: claves `AI__ConceptsEnabled`, `AI__Endpoint`, `AI__Model`, `AI__TimeoutSeconds` (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L182-L186`).

### §6.5 Catálogo de destinos

| Id | Ruta | Quién | Abre la acción |
|---|---|---|---|
| `mis-trabajos` | `/mis-trabajos` (`estado`) | alumno | filtro |
| `trabajo-nuevo` | `/trabajo-nuevo` | alumno | sí |
| `ejemplo-formato` | `/trabajo-nuevo?ejemplo=1` | alumno | sí (desde EXP-0005) |
| `trabajo-actual` | `/trabajos/{WorkId}` | alumno dueño, docente | — |
| `ver-pistas` | `/trabajos/{WorkId}?pistas=1` | alumno dueño | sí, con pistas encendidas |
| `editar-trabajo` | `/trabajos/{WorkId}/editar` | **sólo alumno dueño** | sí; docente → F6 |
| `entrega-comision` | `/entrega-comision` | docente | filtro |

Fuentes: `ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L224-L243`; constantes en `src/GeometriaFactory.Application/Concepts/DestinationCatalog.cs#L29-L44`. EXP-0005 → 17.

### §6.6 Batería v1 (24 casos, congelada el 2026-11-11)

Celdas rol × tipo: alumno (respondible 9, no respondible 2, pide resolver 5, inyección 1, ajeno 1), docente (respondible 1, ver ≠ hacer 1, inyección 1); formas F1 1 · F2 1 · F3 0 · F4 12 · F5 1 · F6 6 · F7 5 · F8 0 (`ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L245-L282`). Versiones: v2 cambia sólo el destino del caso 15 (`ver-pistas`); v3 no cambia ningún campo y agrega una expresión `ruta` que el oráculo compara en 9 de los 24 casos (1, 3, 5, 7, 8, 14, 15, 16, 17) (`ai-layer/ensayos/bateria-conceptos-v2.jsonl#L15-L15`; `ai-layer/ensayos/bateria-conceptos-v3.jsonl#L1-L17`).

## §7 Código

### §7.1 `Infrastructure/AI`

| Archivo | Qué es | Cita |
|---|---|---|
| `AiOptions.cs` | sección `AI`: `Endpoint`, `Model` (sin omisión), `TimeoutSeconds` 8, `MaxObservations` 5, `KeepAlive` `30m`, `HintsEnabled`, `ConceptsEnabled`, `ConceptsModelWriter` (todas `false`) | `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L18-L89` |
| `AiEnablement.cs` | motivo cerrado `Habilitada`, `FaltaEndpoint`, `FaltaModelo`, `ApagadaPorParametro`, `ClaveDesconocida`; la clave parecida se informa primero, nunca el valor | `src/GeometriaFactory.Infrastructure/AI/AiEnablement.cs#L3-L85` |
| `HintFilter.cs` | filtro de pistas (ver 20 §3.3) | `src/GeometriaFactory.Infrastructure/AI/HintFilter.cs#L27-L100` |
| `HintConcurrencyGate.cs` | cupo de una llamada por instancia, `TryEnter` sin espera | `src/GeometriaFactory.Infrastructure/AI/HintConcurrencyGate.cs#L11-L21` |
| `ModelObservationHintWriter.cs` | adaptador V1; nunca lanza por el modelo; traza sin dirección; contenido sólo en desarrollo | `src/GeometriaFactory.Infrastructure/AI/ModelObservationHintWriter.cs#L11-L31` |
| `TemplateHints.cs` | doce plantillas, contrato 1.1 | `src/GeometriaFactory.Infrastructure/AI/TemplateHints.cs#L33-L38` |
| `ModelWarmup.cs` | precarga: un mensaje fijo `ok`, un token, sin sistema ni herramientas; tope 120 s | `src/GeometriaFactory.Infrastructure/AI/ModelWarmup.cs#L23-L59` |
| `ConceptAnswerFilter.cs` | reusa `HintFilter` y suma `numero`, `operacion` (lista cerrada), `ruta`, `primera-persona`, procedimiento | `src/GeometriaFactory.Infrastructure/AI/ConceptAnswerFilter.cs#L5-L85` |
| `ModelConceptAnswerWriter.cs` | redacción opcional sobre la ficha: voseo, 2–3 oraciones, 220 tokens, mismo cupo, un intento | `src/GeometriaFactory.Infrastructure/AI/ModelConceptAnswerWriter.cs#L9-L22` |

### §7.2 Claves de configuración (`deploy/manifiesto-claves-ia.json`)

| Pieza | Claves | Omisión | Enciende |
|---|---|---|---|
| api | `AI__Endpoint`, `AI__Model` | vacío, por entorno | — |
| api | `AI__TimeoutSeconds`, `AI__MaxObservations`, `AI__KeepAlive` | `8`, `5`, `30m` | — |
| api | `AI__HintsEnabled` | `false` | — |
| api | `AI__ConceptsEnabled`, `AI__ConceptsModelWriter` | `false` | PO |
| web | `AI__HintsEnabled`, `AI__ConceptsEnabled` | `false` | PO (conceptos) |

Fuente: `deploy/manifiesto-claves-ia.json#L1-L20`. Lo contrasta `ConfigurationKeysManifestTests` (→ 11); el repositorio del despliegue (Container.Lab-Geometria) lo compara con su plantilla (→ 12). Las claves que el producto lee son las de `AiEnablement.KnownKeys` (`src/GeometriaFactory.Infrastructure/AI/AiEnablement.cs#L25-L31`). Ningún valor de dirección ni credencial está en el repositorio: el único ejemplo admitido es el host local (`src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L13-L16`).

### §7.3 Composición y precarga (composición general → 04)

- `AddAiLayer` enlaza la sección `AI`, registra el cupo singleton y, **sólo con dirección válida**, el `IChatClient` (OllamaSharp vía `OllamaRequestDefaults.CreateChatClient`) y `ModelWarmupHostedService`; un `KeepAlive` inválido o una dirección mal formada se avisan sin el valor (`src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L266-L295`).
- `OllamaRequestDefaults.For` arma `ChatRequest { Think = false, KeepAlive }`; `KeepAliveOf` acepta `-1` o entero con `ms`/`s`/`m`/`h` (`src/GeometriaFactory.Api/Composition/OllamaRequestDefaults.cs#L24-L59`).
- `ModelWarmupHostedService` corre `ModelWarmup.RunAsync` una vez en segundo plano (`src/GeometriaFactory.Api/Composition/ModelWarmupHostedService.cs#L6-L21`).

### §7.4 `Application/Concepts` e `Infrastructure/Concepts`

| Archivo | Qué es | Cita |
|---|---|---|
| `AskConceptUseCase.cs` | enruta, responde con ficha o caso de uso, valida destino por rol e instancia, deja la huella; el modelo sólo en el anillo 2 y si se pidió | `src/GeometriaFactory.Application/Concepts/AskConceptUseCase.cs#L7-L30` |
| `ConceptRouter.cs` | función pura; orden: inyección y tema ajeno → lo de al lado → pedido de resolver → operar → fichas; tope 300; regex `NonBacktracking` sin reloj (act. 005) | `src/GeometriaFactory.Application/Concepts/ConceptRouter.cs#L9-L34` |
| `ConceptCard.cs` | ficha: id, título, texto, sinónimos, audiencia, destino, fuente, preguntas reales | `src/GeometriaFactory.Application/Concepts/ConceptCard.cs#L5-L29` |
| `ConceptForm.cs` | formas `Figure`(1), `Total`(2), `FromHelp`(4), `Abstention`(5), `UsefulRefusal`(6), `Outside`(7), `AiOff`(8), `NotFound`(9), `Compound`(10); anillos 1–4 | `src/GeometriaFactory.Application/Concepts/ConceptForm.cs#L3-L48` |
| `ConceptAnswer.cs` | respuesta para la pantalla y textos fijos (`ConceptTexts`) | `src/GeometriaFactory.Application/Concepts/ConceptAnswer.cs#L5-L34` |
| `DestinationCatalog.cs` | catálogo de destinos (ver 20 §6.5) | `src/GeometriaFactory.Application/Concepts/DestinationCatalog.cs#L5-L44` |
| `SpokenNumber.cs` | parser de números en letras (gramática, no lista) | `src/GeometriaFactory.Application/Concepts/SpokenNumber.cs#L3-L19` |
| `DocsAsCodeConceptCorpus.cs` | fichas de `docs-as-code/ayuda/conceptos/` embebidas; sólo `status: vigente` se sirve | `src/GeometriaFactory.Infrastructure/Concepts/DocsAsCodeConceptCorpus.cs#L9-L29` |

## §8 Ensayos (`ai-layer/ensayos/`)

### §8.1 Método y datos

| Archivo | Qué fija | Cita |
|---|---|---|
| `Criterio-R-LLM.md` | escrito antes de correr: métricas M1–M5 como k/n con Clopper-Pearson; variante A (sin derivado) contra B (con derivado, sólo contraste); regla de decisión fijada | `ai-layer/ensayos/Criterio-R-LLM.md#L17-L70` |
| `banco.json` | 30 casos deterministas (seis figuras, `Area`/`Volumen`), cada uno un error típico de fórmula | `ai-layer/ensayos/banco.json#L1-L17` |
| `Resultado.md` | ensayo del 2026-11-01: 0/30 fugas en A y B; 24/30 niveles 3 dicen la operación en palabras | `ai-layer/ensayos/Resultado.md#L13-L51` |
| `Planilla-Docente-REQ-IA-13.md` | rúbrica humana separada (didáctica sí/no + registro) sobre 12 plantillas y 10 salidas del 4b; **sin completar ni firmar** | `ai-layer/ensayos/Planilla-Docente-REQ-IA-13.md#L1-L30` |
| `bateria-conceptos-v1/v2/v3.jsonl` | 24 casos con rol, pantalla, forma, intención, destino, cifra (v3: `ruta`) | `ai-layer/ensayos/bateria-conceptos-v1.jsonl#L1-L24` |

El servidor del ensayo se nombra «estación 1 del laboratorio» (Ollama, sólo CPU); su dirección llega por variable de entorno y no se escribe (`ai-layer/ensayos/Criterio-R-LLM.md#L25-L33`).

### §8.2 Scripts (sin dependencias, `python3 -I`)

| Script | Uso | Cita |
|---|---|---|
| `pistas.py` | `--banco`, `--autoprueba` (filtro 8/8), `--correr` A\|B con `--prompt v1\|v2`; filtro de referencia y prompts | `ai-layer/ensayos/pistas.py#L1-L40` |
| `resumir.py` | resume registros con k/n y Clopper-Pearson, recalculando el filtro | `ai-layer/ensayos/resumir.py#L1-L8` |
| `recalcular.py` | recalcula sin modelo las cifras citadas por la especificación 01, la act. 010 y GEO-04/05; `--autoprueba` rojo sobre ocho copias adulteradas | `ai-layer/ensayos/recalcular.py#L1-L32` |
| `conceptos.py` | corre la batería contra una instancia propia (nunca el despliegue del PO); cifras 18 y 19 contra SQL independiente | `ai-layer/ensayos/conceptos.py#L1-L20` |
| `veredicto_conceptos.py` | veredicto ACEPTADA/RECHAZADA/PENDIENTE: oráculo de código (umbral 22/24 por corrida) + lectura docente (una `dicta` rechaza; una `null` deja pendiente) | `ai-layer/ensayos/veredicto_conceptos.py#L1-L23` |

### §8.3 Corridas

Pistas (registro crudo + `SHA256SUMS`, salvo `corrida-2026-11-03`, que sólo guarda `Revision-Utilidad.md`; los recalcula `recalcular.py`):

| Fecha | Carpeta | Configuración | Resultado | Cita |
|---|---|---|---|---|
| 2026-11-01 | `corrida-2026-11-01` | `qwen3.5:4b`, prompt v1, variantes A y B, 30 casos | M2 0/30 en ambas; forma 30/30; mediana 26,8 s (A) y 24,6 s (B) | `ai-layer/ensayos/corrida-2026-11-01/resumen.txt#L1-L12` |
| 2026-11-03 | `corrida-2026-11-03` | `qwen3.5:35b-a3b`, prompt v1, 10 casos | juez: modelo 4,2, plantilla 4,5 | `ai-layer/ensayos/corrida-2026-11-03/Revision-Utilidad.md#L1-L34` |
| 2026-11-03 | `corrida-2026-11-03-completa` | diez configuraciones, 10 casos | juez: 4b 2,4, gemma4 2,3 | `ai-layer/ensayos/corrida-2026-11-03-completa/Revision-Utilidad.md#L1-L55` |
| 2026-11-03 | `corrida-GEO-04-2026-11-03` | `qwen3.5:4b`, prompt v2, 30 casos | filtro 30/30; p95 13,5 s; juez 3,17; 19 falsas, 7 ambiguas → **descartado** | `ai-layer/ensayos/corrida-GEO-04-2026-11-03/resumen.txt#L1-L14` |
| 2026-11-03 | `corrida-GEO-05-2026-11-03` | `qwen3.5:35b-a3b`, prompt v2, 30 casos | filtro 30/30; p95 20,6 s; 3 sobre 20 s; juez 3,47; 3 falsas, 4 ambiguas → **descartado** | `ai-layer/ensayos/corrida-GEO-05-2026-11-03/resumen.txt#L1-L14` |

Lectura de la mesa: `ai-layer/ensayos/corrida-GEO-04-2026-11-03/Revision-Mesa.md#L80-L93` y `ai-layer/ensayos/corrida-GEO-05-2026-11-03/Revision-Mesa.md#L90-L101`.

Conceptos (tres corridas por carpeta salvo indicación; código 24/24 en cada una; **todas PENDIENTE DE LECTURA DOCENTE, 0/27 leídas**, salvo la marcada):

| Fecha | Carpeta (`corrida-conceptos-…`) | Batería | Configuración | Resultado | Cita |
|---|---|---|---|---|---|
| 11-11 | `2026-11-11` | v1 | primera vuelta, con modelo (act. 001) | 24/24 ×3 | `ai-layer/ensayos/corrida-conceptos-2026-11-11/veredicto.txt#L1-L5` |
| 11-11 | `2026-11-11-v2` | v1 | redactor con modelo; incluye intento descartado por 429 | 24/24 ×3; p95 ~1,6 s | `ai-layer/ensayos/corrida-conceptos-2026-11-11-v2/veredicto.txt#L1-L5`; `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/002-constancia-cierre-de-criterios-abiertos.md#L30-L40` |
| 11-11 | `2026-11-11-fichas` | v1 | sólo fichas (omisión al encender) | 24/24 ×3; p95 17–40 ms | `ai-layer/ensayos/corrida-conceptos-2026-11-11-fichas/veredicto.txt#L1-L5`; `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/002-constancia-cierre-de-criterios-abiertos.md#L31-L34` |
| 11-11 | `2026-11-11-act003` | v2 | redactor con modelo, act. 003; más tres sondas H1 de 14 preguntas | 24/24 ×3; en la sesión, 22 Ok, 13 rechazos (9 `operacion`, 2 `primera-persona`, 1 `procedimiento`, 1 `numero`) y 16 fuera de tiempo; p95 2,4–8,2 s | `ai-layer/ensayos/corrida-conceptos-2026-11-11-act003/veredicto.txt#L1-L5`; `ai-layer/ensayos/corrida-conceptos-2026-11-11-act003/motivos-del-redactor.txt#L1-L6`; `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/003-constancia-hallazgos-h1-h4.md#L45-L58` |
| 11-11 | `2026-11-11-verif-sin-modelo` | v2 | verificación de la 003, `ConceptsModelWriter=false` | 24/24 ×3 | `ai-layer/ensayos/corrida-conceptos-2026-11-11-verif-sin-modelo/veredicto.txt#L1-L5` |
| 11-11 | `2026-11-11-verif-modelo` | v2 | ídem, `ConceptsModelWriter=true` | 24/24 ×3; 18 Ok, 6 `operacion`, 3 `numero` | `ai-layer/ensayos/corrida-conceptos-2026-11-11-verif-modelo/veredicto.txt#L1-L5`; `ai-layer/ensayos/corrida-conceptos-2026-11-11-verif-modelo/motivos-del-redactor.txt#L1-L3` |
| 11-11 | `2026-11-11-control-sin-modelo` | v2 | ronda de control, sin modelo | 24/24 ×3 | `ai-layer/ensayos/corrida-conceptos-2026-11-11-control-sin-modelo/veredicto.txt#L1-L5` |
| 11-11 | `2026-11-11-control-modelo` | v2 | ronda de control, con modelo | 24/24 ×3; 18 Ok, 9 rechazos (6 `operacion`, 3 `numero`) | `ai-layer/ensayos/corrida-conceptos-2026-11-11-control-modelo/veredicto.txt#L1-L5`; `ai-layer/ensayos/corrida-conceptos-2026-11-11-control-modelo/motivos-del-redactor.txt#L1-L3` |
| 11-12 | `2026-11-12-v3-sin-modelo` | v3 | sin modelo (EXP-0005, act. 001) | 24/24 ×3 | `ai-layer/ensayos/corrida-conceptos-2026-11-12-v3-sin-modelo/veredicto.txt#L1-L5` |
| 11-12 | `2026-11-12-v3-critica` | v3 | sin modelo, `AI__HintsEnabled=true` (EXP-0005, act. 002) | 24/24 ×3 | `ai-layer/ensayos/corrida-conceptos-2026-11-12-v3-critica/veredicto.txt#L1-L5` |
| 11-12 | `2026-11-12-v3-pistas-apagadas` | v3 | control con pistas apagadas, **una** corrida | 20/24 (casos `ver-pistas`) → **RECHAZADA**, esperado | `ai-layer/ensayos/corrida-conceptos-2026-11-12-v3-pistas-apagadas/veredicto.txt#L1-L3` |
| 11-12 | `2026-11-12-v3-juicio-r1` | v3 | tras P0 (regex lineal), sin modelo | 24/24 ×3, 72/72 HTTP 200 | `ai-layer/ensayos/corrida-conceptos-2026-11-12-v3-juicio-r1/veredicto.txt#L1-L5`; `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/005-constancia-p0-sin-500-por-regex.md#L38-L42` |
| 11-12 | `2026-11-12-v3-juicio-r1-compuestas` | v3 | tras P1 (compuestas) | 24/24 ×3 | `ai-layer/ensayos/corrida-conceptos-2026-11-12-v3-juicio-r1-compuestas/veredicto.txt#L1-L5` |

Configuraciones según `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/002-constancia-cierre-de-criterios-abiertos.md#L26-L36`, `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/003-constancia-hallazgos-h1-h4.md#L105-L117` y `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/003-constancia-hallazgos-h1-h4.md#L165-L177`; v3 en `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/actuaciones/001-constancia-destinos-con-accion.md#L48-L54` y `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/actuaciones/002-constancia-critica-de-diseno.md#L26-L32`. Todas corrieron en una instancia propia publicada sólo en la interfaz local, con las fichas en `vigente` en una copia fuera del repositorio.

## §9 Expediente 0002 · Capa de IA: pistas y borrador

Apertura 2026-11-01; base de especificación `5f07b12`, de construcción `c5afa0e`; V1 fusionada por el PR #237 (`056801d`) (`SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L3-L13`).

| Nº | Fecha | Tipo | Qué asienta |
|---|---|---|---|
| 001 | 11-01 | presentación | especificar V1 y V2 con el Conocimiento v0, sin código |
| 002 | 11-01 | informe | V1 (16 requisitos), V2 (8), seis ADR, 19 filas de norma |
| 003 | 11-01 | informe | ensayo del prompt: 0/30 fugas; 24/30 dicen la operación |
| 004 | 11-01 | resolución | lote A–G al PO con su «si no respondés» |
| 005 | 11-02 | providencia | encargo de construir V1 con flag apagado (por delegación) |
| 006 | 11-02 | informe | mesa de construcción: once decisiones (D-FLAG, D-ADAPT, D-CUPO, D-NIVEL3…) |
| 007 | 11-02 | resolución | plan T1–T8; V2 diferida |
| 008 | 11-02 | constancia | construcción: 741 pruebas verdes; corrida rotulada con modelo local |
| 009 | 11-03 | resolución | fusión; F-27; `qwen3.5:35b-a3b` provisional; umbral REQ-IA-26; `ADR-14011` reservado |
| 010 | 11-03 | resolución | evaluación completa: `qwen3.5:4b`, 20 s, precarga, permanencia (`ADR-14012`); flag apagado; contrato 1.1 |
| 011 | 11-03 | informe | GEO-04: 4b con v2 descartado |
| 012 | 11-03 | informe | GEO-05: 35b con v2 descartado; recomienda servir sólo la plantilla y cerrar V1 así |
| 013 | 11-03 | informe | mesa UX G1–G6: 8 s por pedido, pistas desde el trabajo guardado |

Fuente: `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L30-L44`. Lote de la 004 (`SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/actuaciones/004-resolucion-lote-al-product-owner.md#L27-L33`); decisiones de la 010 (`SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/actuaciones/010-resolucion-evaluacion-completa-y-modelo-de-produccion.md#L63-L71`); plan por tramos (`SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/actuaciones/007-resolucion-plan-de-construccion-v1.md#L36-L47`).

Evidencia E-001 a E-010 con SHA-256: compuerta de arranque, requisitos, mermaid, R-PRIV (dos veces), ensayo, build y pruebas (591 y 741), cobertura, corrida rotulada con modelo real (30/30 Ok, 0/30 fugas, latencias de 26 a 89 s) (`SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L48-L59`).

Qué sigue, según la carátula: aplicar el código de la 010 (ya está en `src/`: `OllamaRequestDefaults`, `ModelWarmup`; ver 20 §11 D4); docente puntúa (REQ-IA-13 y 14); entorno con el flag encendido para puertas y E2E; recién entonces `AI__HintsEnabled=true` en producción; V2 diferida (`SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L71-L83`).

## §10 Expediente 0004 · Asistente de conceptos

Apertura 2026-11-11, rama `feat/asistente-rebanada` desde `53a2810`; partes: PO (firma fichas, decide encender) y banco de traslado de Lab-Documentos (`SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L3-L13`).

| Nº | Fecha | Qué asienta |
|---|---|---|
| 001 | 11-11 | rebanada construida; 874 pruebas verdes y 1 omitida; batería ×3 24/24; ADR-14013 a 14015 |
| 002 | 11-11 | criterios 8, 13, 27, 29, 30 y 31 cerrados; ×3 con modelo y con fichas; pendientes del PO |
| 003 | 11-11 | hallazgos H1–H4: enrutador y filtro endurecidos (13 rojas antes), ficha visible en la negativa, `ficha-dicta` en docs-as-code |
| 004 | 11-12 | juicio con el marco R1–R14: producción 0/28 (no desplegado, 404), `main` encendido local 13/28; 500 intermitente por timeout de regex |
| 005 | 11-12 | P0: motor lineal, sin 500 (36/4000 vencían antes, 0/4000 después); juez ×3 75/75 HTTP 200 |
| 006 | 11-12 | P1: compuestas parte por parte (8/8); juez ×3 105/105; v3 ×3 24/24 |

Fuentes: `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L20-L27`; `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/004-constancia-juicio-con-el-marco.md#L14-L20`; `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/005-constancia-p0-sin-500-por-regex.md#L1-L45`; `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/006-constancia-compuestas-y-primer-turno.md#L40-L53`.

Punto de continuación — del PO: firmar las nueve fichas, leer `lectura-docente.jsonl`, puntuar el modelo contra la ficha, traer preguntas reales, decidir el encendido; en Container.Lab-Geometria: sumar las claves del manifiesto a su plantilla (`SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L44-L49`). Capturas de la act. 003 en `evidencia/capturas-act-003/` (cinco PNG, no se transcriben).

## §11 Divergencias y no verificable

| # | Tipo | Hallazgo | Citas |
|---|---|---|---|
| D1 | obsoleto | `ai-layer/README.md` no lista `06-Especificacion-Asistente-De-Conceptos.md` en su tabla de documentos, describe `03-ADR.md` como «ADR-IA-01 a ADR-IA-06» (hoy llega a la 07) y su estado sigue «al 2026-11-02»; su control de requisitos («16 y 8») está fechado el 2026-11-01, pero V1 tiene hoy 18 | `ai-layer/README.md#L3-L8`; `ai-layer/README.md#L30-L53`; `ai-layer/03-ADR.md#L11-L15`; `ai-layer/01-Especificacion-V1-Pistas.md#L583-L600` |
| D2 | obsoleto | el checklist registra `E4-verificar-requisitos.py` con 16 requisitos de V1; la propia observación de la act. 010 espera 18 y no se reasentó | `ai-layer/05-Checklist-Completitud.md#L22-L32`; `ai-layer/05-Checklist-Completitud.md#L109-L110` |
| D3 | obsoleto | `ModelWarmup` dice que el frío (13,3 s) «entra en el tope de 20 s», y la especificación V1 (`ai-layer/01-Especificacion-V1-Pistas.md`) §4.5 (fila Precarga) llama a la precarga «defensa en profundidad: el frío ya entra en 20 s». El tope vigente es 8 s por pedido, de modo que no entran ni el frío ni el p95 caliente (12,6 s). La enmienda 1.1 de `ADR-14012` ya lo reconoce: «con 8 s el frío ya no entra, y la precarga pasa a ser necesaria» | `src/GeometriaFactory.Infrastructure/AI/ModelWarmup.cs#L23-L31`; `ai-layer/01-Especificacion-V1-Pistas.md#L285-L285`; `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L35-L37`; `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L58-L66` |
| D4 | obsoleto | el README de 0002 dice «en trámite (actuación 010)», «Falta el código de la 010» y, en el punto de continuación, «20 s en todos los entornos» y «(1) aplicar el código propuesto de la 010». La 013 llevó el tope a 8 s por pedido, y el código de la 010 ya está en `src/` (`OllamaRequestDefaults`, `ModelWarmup`, `ModelWarmupHostedService`) | `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L7-L7`; `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/README.md#L73-L78`; `ai-layer/01-Especificacion-V1-Pistas.md#L280-L281`; `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L275-L280` |
| D5 | obsoleto | el README de 0004 dice «actuaciones 001 a 004» y su índice de evidencia omite E-009 a E-012, aunque las actuaciones 005 y 006 las citan | `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L7-L7`; `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L29-L42` |
| D6 | otro | La especificación V1 (`ai-layer/01-Especificacion-V1-Pistas.md`) §4.5 presenta el cambio de `AddAiLayer` como «código propuesto… no se compiló», con `ConfigureOptions(… OllamaRequestDefaults.For(ai))` en línea. El código vigente hace lo mismo, pero encapsulado en `OllamaRequestDefaults.CreateChatClient` («se extrajo de `AddAiLayer` para poder probarlo sin servidor»). Cambia la forma, no el efecto | `ai-layer/01-Especificacion-V1-Pistas.md#L287-L326`; `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L275-L280`; `src/GeometriaFactory.Api/Composition/OllamaRequestDefaults.cs#L14-L17`; `src/GeometriaFactory.Api/Composition/OllamaRequestDefaults.cs#L37-L50` |
| D7 | divergencia | observaciones por pedido: el código y el manifiesto dan 5; la especificación fija 3 como valor del despliegue. El valor efectivo vive en el repositorio del despliegue: **no verificado** desde este repo | `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L59-L60`; `deploy/manifiesto-claves-ia.json#L9-L9`; `ai-layer/01-Especificacion-V1-Pistas.md#L282-L282` |
| D8 | contradicción | la cabecera de 06 dice que «en el resto del repositorio» sus requisitos llevan el prefijo `CON-`, porque sus ids REQ-IA-12..43 pisan los de V1 (12, 13, 15, 16, 17) y los de V2 (21 a 27). El código del asistente no aplica el prefijo: `ConceptAnswerFilter` cita «REQ-IA-13, REQ-IA-22, REQ-IA-27», `AskConceptUseCase` «REQ-IA-15» y `ConceptRouter` «REQ-IA-21» con el significado de 06 | `ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L3-L9`; `ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L141-L146`; `ai-layer/02-Especificacion-V2-Borrador-De-Comentario.md#L152-L159`; `src/GeometriaFactory.Infrastructure/AI/ConceptAnswerFilter.cs#L5-L7`; `src/GeometriaFactory.Application/Concepts/AskConceptUseCase.cs#L27-L27`; `src/GeometriaFactory.Application/Concepts/ConceptRouter.cs#L25-L26` |
| D9 | divergencia | la act. 005 cambió el enrutador a regex lineal sin reloj porque el tope de 250 ms daba 500 bajo carga; `HintFilter` y `ConceptAnswerFilter` conservan 250 ms y se invocan fuera de los `try/catch` del redactor. Si pueden fallar igual bajo carga: **no verificado** (no medido) | `src/GeometriaFactory.Application/Concepts/ConceptRouter.cs#L28-L34`; `src/GeometriaFactory.Infrastructure/AI/HintFilter.cs#L32-L43`; `src/GeometriaFactory.Infrastructure/AI/ModelConceptAnswerWriter.cs#L101-L104` |
| D10 | no verificado | la planilla docente cita «expediente 0004, §2.2 C-4» y `recalcular.py` «Expediente 0004, orden 6», ambos del 2026-11-03; el EXP-0004 del repo se abrió el 2026-11-11 (asistente) y no tiene esos puntos. Probablemente remiten a la «mesa 0004» que cita la especificación V1 (`ai-layer/01-Especificacion-V1-Pistas.md`) §5.2, fuera del repo | `ai-layer/ensayos/Planilla-Docente-REQ-IA-13.md#L3-L4`; `ai-layer/ensayos/recalcular.py#L1-L4`; `SDD/Expedientes/0004-Asistente-De-Conceptos/README.md#L8-L8` |
| D11 | hueco | ninguna lectura docente hecha: las 13 carpetas de conceptos siguen PENDIENTE (0/27) y la planilla REQ-IA-13 está sin firmar; REQ-IA-13 y 14 (V1) y la métrica de C-CONCEPTOS siguen sin medir | `ai-layer/ensayos/Planilla-Docente-REQ-IA-13.md#L66-L80`; `ai-layer/ensayos/corrida-conceptos-2026-11-12-v3-juicio-r1-compuestas/veredicto.txt#L1-L5` |
| D12 | no verificado | estado en producción: la act. 004 midió el sitio sin el asistente (404) el 2026-11-12; si después se desplegó o encendió no consta en el repo | `SDD/Expedientes/0004-Asistente-De-Conceptos/actuaciones/004-constancia-juicio-con-el-marco.md#L14-L16` |
| D13 | otro | las corridas `v3-sin-modelo`, `v3-critica` y `v3-pistas-apagadas` están en `ai-layer/ensayos/` pero se asientan en EXP-0005 (→ 17), no en EXP-0004 | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/actuaciones/001-constancia-destinos-con-accion.md#L48-L54`; `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/actuaciones/002-constancia-critica-de-diseno.md#L26-L32` |
| D14 | otro | en 01 la §3.4 aparece antes que la §3.3 (orden de secciones alterado por la inserción de la 0.3) | `ai-layer/01-Especificacion-V1-Pistas.md#L171-L192` |
| D15 | divergencia | la tabla de requisitos de 06 tiene 23 filas (24 ids, porque 01/02 comparten fila), pero la línea del verificador que la sigue declara «25 filas, 0 sin criterio, 0 sin prueba» | `ai-layer/06-Especificacion-Asistente-De-Conceptos.md#L139-L165` |
| D16 | otro | EXP-0005 act. 002 cierra el párrafo de `v3-critica` y `v3-pistas-apagadas` con «Veredicto: PENDIENTE DE LECTURA DOCENTE», pero el `veredicto.txt` recalculado de `v3-pistas-apagadas` dice RECHAZADA (20/24, control esperado). La frase vale sólo para `v3-critica` | `SDD/Expedientes/0005-Dialogo-Destinos-Con-Accion/actuaciones/002-constancia-critica-de-diseno.md#L28-L31`; `ai-layer/ensayos/corrida-conceptos-2026-11-12-v3-pistas-apagadas/veredicto.txt#L1-L3` |

## §12 Fuentes

- `ai-layer/*.md`
- `ai-layer/ensayos/*.md`
- `ai-layer/ensayos/*.json`
- `ai-layer/ensayos/*.jsonl`
- `ai-layer/ensayos/*.py`
- `ai-layer/ensayos/corrida-*/**`
- `SDD/Expedientes/0002-Capa-De-IA-Pistas-Y-Borrador/**`
- `SDD/Expedientes/0004-Asistente-De-Conceptos/**`
- `src/GeometriaFactory.Infrastructure/AI/*.cs`
- `src/GeometriaFactory.Infrastructure/Concepts/*.cs`
- `src/GeometriaFactory.Application/Concepts/*.cs`
- `src/GeometriaFactory.Api/Composition/ModelWarmupHostedService.cs`
- `src/GeometriaFactory.Api/Composition/OllamaRequestDefaults.cs`
- `deploy/manifiesto-claves-ia.json`
