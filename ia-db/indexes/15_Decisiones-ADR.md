# 15 · Decisiones de arquitectura (ADR) y decisiones del Product Owner

> **Propósito:** catálogo de las 69 ADR vigentes del producto (estado, fecha, relaciones de superación y retiro, índice que explica su mecanismo), los dos registros `Decisiones-Arquitectura.md` de las unidades de entrega, los apartamientos declarados del marco y las decisiones del Product Owner que constan en el corpus.
> **Fuente primaria:** `SDD/Docs/Producto/Adrs/ADR-*.md`, `SDD/Docs/Unidades-Entrega/*/05-Arquitectura-Tecnica/Adrs/ADR-*.md`, `SDD/Docs/Unidades-Entrega/*/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md`; para las decisiones D1–D11, `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md`.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** el mecanismo que cada ADR gobierna (columna «Mecanismo en»), la capa de IA y sus ensayos (→ 20), las mesas, auditorías y el detalle de A3 y D1 (→ 16), las migraciones, expedientes y las ADR archivadas en `_legacy/` (→ 17), la nomenclatura de series (→ 14).

---

## §1 Magnitudes y convenciones

### §1.1 Recuento por carpeta

| Grupo | Carpeta | ADR | Series |
|---|---|---:|---|
| Producto | `SDD/Docs/Producto/Adrs/` | 22 | 08001–08008 (contratos inter-unidad); 14001–14005 (apartamientos); 14006–14010 y 14012–14015 (capa de IA) |
| GeometriaFactory-Api | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/` | 31 | 00001–00012 (Api); 02001–02006 (Domain); 04001–04006 (Application); 06001–06007 (Infrastructure) |
| GeometriaFactory-Web | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/` | 16 | 10001–10010 (Web); 12001–12006 (Visor) |
| **Total** | | **69** | Recuento sobre 9cc8e3a, excluido `_legacy/` (6 archivos en `SDD/Docs/Producto/Adrs/_legacy/`, → 17) |

Cambio contra la ia-db 4.0 (que indexaba 5f07b12, 60 ADR): entraron **nueve** ADR de producto de la capa de IA, 14006–14010 y 14012–14015; ninguna se borró ni cambió de estado entre las 60 anteriores. El número **ADR-14011** está reservado y sin archivo (ver 15 §2.2).

### §1.2 Cabecera común

Toda ADR del corpus trae el estado en la línea 6 y la fecha en la línea 7 (`**Estado:**`, `**Fecha:**`); por eso cada fila del catálogo cita las líneas 1 a 7 (título + cabecera). Las de producto agregan `**Tipo:**` (línea 10) cuando son apartamiento o cambio de contrato: `SDD/Docs/Producto/Adrs/ADR-14001-Archivado-Central-De-La-Migracion.md#L6-L10`, `SDD/Docs/Producto/Adrs/ADR-08006-El-Visor-Recibe-Piezas-Reconstruidas-Y-No-El-Texto.md#L6-L10`. Fuera de producto, sólo ADR-10010 trae `**Tipo:**` («decisión consecuente», 15 §5.1). Las de la capa de IA traen en la línea 10 `**Origen:**` (14006–14012) o `**Trazabilidad upstream:**` (14013–14015).

Convención de serie: los dos primeros dígitos son el bloque del proyecto de código o del ámbito (00 Api, 02 Domain, 04 Application, 06 Infrastructure, 08 contratos de producto, 10 Web, 12 Visor, 14 producto transversal: apartamientos y capa de IA). Origen del mapa de bloques: → 14, → 17.

### §1.3 Estados en uso

| Estado (literal de cabecera) | ADR | Cantidad |
|---|---|---:|
| Aprobado | 08001–08005, 00001–00007, 02001–02006, 04001–04006, 06001–06007, 10001–10009, 12001–12006 | 46 |
| Aprobado por delegación del PO | 10010 | 1 |
| Aceptado | 08006–08008, 14001–14004, 00009–00012 | 11 |
| Aceptada por la mesa, por delegación del PO | 14006–14010, 14012 | 6 |
| **Propuesta**, pendiente de firma del PO (ACT-ARQ) | 14013, 14014, 14015 | 3 |
| **Superado parcialmente** | 00008 | 1 |
| **RETIRADO** | 14005 | 1 |
| Ausente (número reservado) | 14011 | 0 |

«Aprobado» y «Aceptado» son sinónimos de vigente: hasta 2026-08-15 las cabeceras dicen «Aprobado»; desde 2026-08-16 suele decir «Aceptado», salvo siete ADR fechadas después que conservan «Aprobado» (00003, 00004, 04004, 10008, 10009, 10010 y 12006, ésta del 2026-09-12: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-12006-Bundle-Generado-Y-Versionado-Del-Punto-De-Extension.md#L6-L7`). Las tres «Propuesta» son las únicas ADR del corpus que todavía no rigen formalmente; su código ya está en `main` con la capacidad apagada (ver 15 §9).

---

## §2 Relaciones de superación, retiro y reserva

### §2.1 Entre ADR y premisas

| ADR | Relación | Con | Alcance | Fuente |
|---|---|---|---|---|
| ADR-00008 | Superada parcialmente por | ADR-00010 (2026-09-12) | Deroga la regla 1 de §2 (sin versión en la ruta); las reglas 2 a 5 y la ausencia declarada subsisten | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00008-Sin-Versionado-De-Rutas-Y-Despliegue-Conjunto.md#L6-L7` |
| ADR-00008, ADR-08003 | Aviso de lectura (2026-09-12) | Premisa «no hay clientes de terceros» | La premisa queda superada (tarea BT-00027); el texto de 08003 se conserva como registro y, para el tramo `Web`↔`Api`, que sí compila contra el ensamblado, su política sigue rigiendo | `SDD/Docs/Producto/Adrs/ADR-08003-Versionado-Por-Compilacion-Compartida.md#L11-L11`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00008-Sin-Versionado-De-Rutas-Y-Despliegue-Conjunto.md#L12-L12` |
| ADR-00002 | Versión 1.2 | Misma premisa | §2 regla 5 deja de fundarse en ella | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00002-Formato-De-Intercambio-Y-Su-Configuracion.md#L104-L104` |
| ADR-14005 | **Retirada** el 2026-08-29, sin haber sido aceptada | — | Las dos familias se renumeraron al mapa de bloques y pasaron a cumplir la norma | `SDD/Docs/Producto/Adrs/ADR-14005-Familias-Acunadas-Por-El-Destino-Con-Ambito-De-Proyecto.md#L6-L11` |
| ADR-14012 | Supera | Punto E de la actuación 009 del expediente 0002 (`qwen3.5:35b-a3b`, 40 s), provisional | Fija modelo, servidor, tiempo y frío | `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L12-L12` |
| ADR-14012 | Enmienda 1.1 interna (actuación 013) | Su propio punto 3 | 20 s por llamada → **8 s por pedido de pistas**; «el servicio de datos corta antes que la Web» | `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L58-L66` |

No hay otras cadenas «supera / superada por» en las cabeceras de las 69 ADR.

### §2.2 Correspondencia ADR-IA → número del repositorio

Las ADR de la capa de IA nacieron como `ADR-IA-0N` en `ai-layer/03-ADR.md` y se asentaron con número del repositorio (→ 20).

| ADR-IA | Número | Estado del asiento | Fuente |
|---|---|---|---|
| 01 · dónde vive la llamada al modelo | ADR-14006 | asentada (act. 007) | `SDD/Docs/Producto/Adrs/ADR-14006-La-Llamada-Al-Modelo-Vive-Detras-De-Un-Puerto-Propio.md#L10-L10` |
| 02 · contrato de acceso y adaptador | ADR-14007 | asentada (act. 007) | `SDD/Docs/Producto/Adrs/ADR-14007-El-Acceso-Al-Modelo-Es-IChatClient-Con-OllamaSharp-En-La-Composicion.md#L10-L10` |
| 03 · capas y regla de dependencia | ADR-14008 | asentada (act. 007) | `SDD/Docs/Producto/Adrs/ADR-14008-La-Capa-De-IA-Es-Una-Carpeta-Con-Prueba-De-Arquitectura.md#L10-L10` |
| 04 · endpoint propio con plantilla | ADR-14009 | asentada (act. 007) | `SDD/Docs/Producto/Adrs/ADR-14009-Las-Pistas-Tienen-Endpoint-Propio-Con-Respaldo-De-Plantilla.md#L10-L10` |
| 05 · nombres primero a la norma | ADR-14010 | asentada (act. 007) | `SDD/Docs/Producto/Adrs/ADR-14010-Los-Nombres-De-La-Capa-De-IA-Entran-Primero-A-La-Norma.md#L10-L10` |
| 06 · V2: borrador del modelo firmado por el docente | **ADR-14011 reservado** | propuesta; se escribe cuando V2 se reabra | `ai-layer/03-ADR.md#L11-L14`, `ai-layer/03-ADR.md#L106-L106` |
| 07 · modelo, servidor, tiempo y precarga | ADR-14012 | asentada (act. 010) | `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L10-L10` |

ADR-14013 a 14015 no vienen de `ai-layer/03-ADR.md`: su trazabilidad es `ai-layer/06-Especificacion-Asistente-De-Conceptos.md` y el expediente 0004 (`SDD/Docs/Producto/Adrs/ADR-14013-El-Asistente-De-Conceptos-Responde-Con-La-Ficha.md#L8-L10`).

---

## §3 ADR de producto (22)

Ruta base: `SDD/Docs/Producto/Adrs/`.

### §3.1 Serie 08 — contratos inter-unidad

| ADR | Decisión (título destilado) | Estado | Fecha | Mecanismo en | Fuente |
|---|---|---|---|---|---|
| 08001 | Tipos de transferencia planos, sin comportamiento ni dependencias | Aprobado | 2026-08-10 | → 06 | `SDD/Docs/Producto/Adrs/ADR-08001-Tipos-De-Transferencia-Planos-Sin-Dependencias.md#L1-L7` |
| 08002 | Un único tipo de error con conjunto cerrado de diecisiete códigos | Aprobado | 2026-08-12 | → 06 | `SDD/Docs/Producto/Adrs/ADR-08002-Tipo-De-Error-Unico-Con-Conjunto-Cerrado.md#L1-L7` |
| 08003 | Versionado por compilación compartida y despliegue conjunto, sin versionado de rutas (aviso de lectura 1.2) | Aprobado | 2026-08-12 | → 06, 12 | `SDD/Docs/Producto/Adrs/ADR-08003-Versionado-Por-Compilacion-Compartida.md#L1-L7` |
| 08004 | Regla de exposición: lista cerrada de lo que nunca cruza la frontera | Aprobado | 2026-08-10 | → 06 | `SDD/Docs/Producto/Adrs/ADR-08004-Regla-De-Exposicion-De-La-Frontera.md#L1-L7` |
| 08005 | Proyección de listado separada del detalle; el comentario como bloque propio | Aprobado | 2026-08-10 | → 06 | `SDD/Docs/Producto/Adrs/ADR-08005-Proyeccion-De-Listado-Separada-Del-Detalle.md#L1-L7` |
| 08006 | El visor recibe piezas reconstruidas, no el texto del alumno | Aceptado | 2026-08-16 | → 10 | `SDD/Docs/Producto/Adrs/ADR-08006-El-Visor-Recibe-Piezas-Reconstruidas-Y-No-El-Texto.md#L1-L7` |
| 08007 | El aviso de selección va en las opciones, no en una séptima función | Aceptado | 2026-08-16 | → 10 | `SDD/Docs/Producto/Adrs/ADR-08007-El-Aviso-De-Seleccion-Va-En-Las-Opciones.md#L1-L7` |
| 08008 | La superficie HTTP se describe; el explorador no se publica solo | Aceptado | 2026-08-16 | → 06, 21 | `SDD/Docs/Producto/Adrs/ADR-08008-La-Superficie-HTTP-Se-Describe-Y-El-Explorador-No-Se-Publica-Solo.md#L1-L7` |

ADR-08006 a 08008 declaran su tipo: cambia, amplía o revierte un contrato declarado (`SDD/Docs/Producto/Adrs/ADR-08007-El-Aviso-De-Seleccion-Va-En-Las-Opciones.md#L10-L10`, `SDD/Docs/Producto/Adrs/ADR-08008-La-Superficie-HTTP-Se-Describe-Y-El-Explorador-No-Se-Publica-Solo.md#L10-L10`).

### §3.2 Serie 14 — apartamientos declarados

| ADR | Decisión (título destilado) | Estado | Fecha | Mecanismo en | Fuente |
|---|---|---|---|---|---|
| 14001 | El archivado de la migración es central, no por carpeta | Aceptado | 2026-08-16 | → 17 | `SDD/Docs/Producto/Adrs/ADR-14001-Archivado-Central-De-La-Migracion.md#L1-L7` |
| 14002 | Las familias propias del intake conservan su ancho de origen | Aceptado | 2026-08-16 | → 14, 17 | `SDD/Docs/Producto/Adrs/ADR-14002-Familias-Propias-Del-Intake-Con-Ancho-De-Origen.md#L1-L7` |
| 14003 | Dirección del backend como IP pública dinámica, actualizada a mano | Aceptado (PO 2026-08-18) | 2026-08-18 | → 12 | `SDD/Docs/Producto/Adrs/ADR-14003-Direccion-Del-Backend-Por-IP-Dinamica.md#L1-L7` |
| 14004 | Ítem obligatorio sin objeto se declara «no aplica», no se difiere | Aceptado (PO 2026-08-26) | 2026-08-24 | → 12, 17 | `SDD/Docs/Producto/Adrs/ADR-14004-Item-Obligatorio-Sin-Objeto-Se-Declara-No-Aplica.md#L1-L7` |
| 14005 | Familias acuñadas por el destino con ámbito de proyecto | **RETIRADO** sin haber sido aceptado | 2026-08-29 | → 17 | `SDD/Docs/Producto/Adrs/ADR-14005-Familias-Acunadas-Por-El-Destino-Con-Ambito-De-Proyecto.md#L1-L7` |

Detalle de los apartamientos (disparadores, saltos sobrevividos): ver 15 §8.

### §3.3 Serie 14 — capa de IA (nuevas desde la 4.0)

| ADR | Decisión (título destilado) | Estado | Fecha | Mecanismo en | Fuente |
|---|---|---|---|---|---|
| 14006 | La llamada al modelo vive detrás de un puerto propio (`IObservationHintWriter`), adaptador en `Infrastructure/AI` | Aceptada por la mesa (exp. 0002, act. 007), por delegación del PO | 2026-11-02 | → 20 | `SDD/Docs/Producto/Adrs/ADR-14006-La-Llamada-Al-Modelo-Vive-Detras-De-Un-Puerto-Propio.md#L1-L7` |
| 14007 | Acceso al modelo por `IChatClient`; adaptador OllamaSharp 5.5.0 elegido en la composición | Aceptada por la mesa (exp. 0002, act. 007), por delegación del PO | 2026-11-02 | → 20 | `SDD/Docs/Producto/Adrs/ADR-14007-El-Acceso-Al-Modelo-Es-IChatClient-Con-OllamaSharp-En-La-Composicion.md#L1-L7` |
| 14008 | La capa de IA es carpeta de Infrastructure con prueba de arquitectura, no proyecto | Aceptada por la mesa (exp. 0002, act. 007), por delegación del PO | 2026-11-02 | → 20, 11 | `SDD/Docs/Producto/Adrs/ADR-14008-La-Capa-De-IA-Es-Una-Carpeta-Con-Prueba-De-Arquitectura.md#L1-L7` |
| 14009 | Las pistas tienen endpoint propio con respaldo de plantilla; A-18 no cambia | Aceptada por la mesa (exp. 0002, act. 007), por delegación del PO | 2026-11-02 | → 20, 06 | `SDD/Docs/Producto/Adrs/ADR-14009-Las-Pistas-Tienen-Endpoint-Propio-Con-Respaldo-De-Plantilla.md#L1-L7` |
| 14010 | Los nombres de la capa de IA entran primero a la Norma de Nomenclatura | Aceptada por la mesa (exp. 0002, act. 007), por delegación del PO | 2026-11-02 | → 20, 14 | `SDD/Docs/Producto/Adrs/ADR-14010-Los-Nombres-De-La-Capa-De-IA-Entran-Primero-A-La-Norma.md#L1-L7` |
| 14012 | Modelo chico sin razonamiento, precarga y permanencia, en el servidor de modelos de la cátedra | Aceptada por la mesa (exp. 0002, act. 010), por delegación del PO | 2026-11-03 | → 20 | `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L1-L7` |
| 14013 | El asistente de conceptos responde con la ficha; el modelo sólo redacta sobre ella | **Propuesta**, pendiente de firma del PO (ACT-ARQ) | 2026-11-11 | → 20 | `SDD/Docs/Producto/Adrs/ADR-14013-El-Asistente-De-Conceptos-Responde-Con-La-Ficha.md#L1-L7` |
| 14014 | Enrutado y frontera como código puro; pedir resolver es negativa útil | **Propuesta**, pendiente de firma del PO (ACT-ARQ) | 2026-11-11 | → 20 | `SDD/Docs/Producto/Adrs/ADR-14014-El-Enrutado-Y-La-Frontera-Son-Codigo-Puro.md#L1-L7` |
| 14015 | El motivo de habilitación de la IA se expone en `/estado`, sin dirección ni modelo | **Propuesta**, pendiente de firma del PO (ACT-ARQ) | 2026-11-11 | → 20 | `SDD/Docs/Producto/Adrs/ADR-14015-El-Motivo-De-Habilitacion-De-La-IA-Se-Ve-En-Estado.md#L1-L7` |

Núcleo de cada decisión (lo que fija, no cómo se implementa; el mecanismo está en → 20):

| ADR | Alternativa elegida | Deja de valer si | Fuente |
|---|---|---|---|
| 14006 | (c) puerto por capacidad en Application (`IObservationHintWriter`), adaptador `ModelObservationHintWriter`; el validador no depende de la red (G-6); `ICommentDraftWriter` reservado para V2 | el modelo tiene que decidir algo que hoy decide el validador | `SDD/Docs/Producto/Adrs/ADR-14006-La-Llamada-Al-Modelo-Vive-Detras-De-Un-Puerto-Propio.md#L21-L37` |
| 14007 | `IChatClient` (`Microsoft.Extensions.AI.Abstractions` 10.11.0) + OllamaSharp 5.5.0, versión fija y sin clave (D-ADAPT, 5-0); `AI:Endpoint` **sin valor por omisión**: sin dirección, el puerto devuelve *degradado* y el arranque no falla | se adopta otro contrato común o PROD exige proveedor con credencial | `SDD/Docs/Producto/Adrs/ADR-14007-El-Acceso-Al-Modelo-Es-IChatClient-Con-OllamaSharp-En-La-Composicion.md#L23-L37` |
| 14008 | carpeta `Infrastructure/AI/` con dos pruebas (`DomainReferencesNoAiSdk`, `AiSdkOnlyInInfrastructureAiAndComposition`) en lugar de proyecto nuevo | la capa pasa de A0 a herramientas o agentes | `SDD/Docs/Producto/Adrs/ADR-14008-La-Capa-De-IA-Es-Una-Carpeta-Con-Prueba-De-Arquitectura.md#L23-L41` |
| 14009 | `POST /v1/interpretaciones/pistas` propio; plantilla por par (figura, campo) para *degradado* y *rechazado*; con el flag apagado la ruta responde 200 sólo con plantilla (D-FLAG, 4-1); `AI:HintsEnabled` en `false` por omisión | la latencia de PROD hace preferible un segundo plano | `SDD/Docs/Producto/Adrs/ADR-14009-Las-Pistas-Tienen-Endpoint-Propio-Con-Respaldo-De-Plantilla.md#L21-L37` |
| 14010 | la tabla §6.27 de la Norma de Nomenclatura (1.32) entra en el commit T1, antes de todo cambio en `src/` | cambia la norma | `SDD/Docs/Producto/Adrs/ADR-14010-Los-Nombres-De-La-Capa-De-IA-Entran-Primero-A-La-Norma.md#L23-L41` |
| 14012 | `qwen3.5:4b` con `think=false` (alternativa `gemma4:e4b-it-qat`); servidor de modelos de la cátedra, sólo CPU, dirección en el secreto del despliegue; frío cubierto por modelo chico **y** precarga (`ModelWarmup`, `keep_alive` `-1` en producción, `30m` por omisión); tope 8 s por pedido (enmienda 1.1) | prompt v2 bajo 4/5 y otro candidato lo supera; servidor con GPU; candidato con menos memoria o frío | `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L46-L83` |
| 14013 | contestar con la ficha de concepto versionada en `docs-as-code/ayuda/conceptos/`; el modelo sólo redacta sobre ella con `AI__ConceptsModelWriter` y sólo para medir; RAG con vectores descartado (nueve fichas) | no declarado | `SDD/Docs/Producto/Adrs/ADR-14013-El-Asistente-De-Conceptos-Responde-Con-La-Ficha.md#L18-L29` |
| 14014 | `ConceptRouter` función pura; orden inyección → tema ajeno → lo de al lado → **pedido de resolver** → operar → fichas; todo pedido de valor, fórmula, JSON, código o corrección es negativa útil con texto fijo, sin modelo | no declarado | `SDD/Docs/Producto/Adrs/ADR-14014-El-Enrutado-Y-La-Frontera-Son-Codigo-Puro.md#L18-L29` |
| 14015 | `/salud` informa `AssistantAi` con conjunto cerrado (`Habilitada`, `FaltaEndpoint`, `FaltaModelo`, `ApagadaPorParametro`, `ClaveDesconocida`) y la clave; `/estado` lo muestra; nunca dirección ni modelo | no declarado | `SDD/Docs/Producto/Adrs/ADR-14015-El-Motivo-De-Habilitacion-De-La-IA-Se-Ve-En-Estado.md#L18-L29` |

Contraste mínimo con el código de 9cc8e3a (sólo existencia, sin evaluar conducta):

| Afirmación | Código | Resultado |
|---|---|---|
| OllamaSharp 5.5.0 y `Microsoft.Extensions.AI` 10.11.0 se referencian en la Api (composición); Infrastructure sólo referencia el contrato `Microsoft.Extensions.AI.Abstractions` 10.11.0, sin OllamaSharp | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L39-L43`, `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L29-L32` | coincide |
| `IObservationHintWriter` es puerto declarado | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L45-L57` | coincide; hoy son ocho puertos (ver 15 §9) |
| Tope 8 s por omisión, `keep_alive` `30m` por omisión | `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L26-L37` | coincide |
| `think=false` en cada pedido | `src/GeometriaFactory.Api/Composition/OllamaRequestDefaults.cs#L29-L29` | coincide |
| Motivos cerrados de habilitación | `src/GeometriaFactory.Infrastructure/AI/AiEnablement.cs#L7-L19`, `src/GeometriaFactory.Contracts/Service/ServiceHealth.cs#L32-L32` | coincide |
| `ConceptRouter` como clase estática | `src/GeometriaFactory.Application/Concepts/ConceptRouter.cs#L23-L23` | coincide |

---

## §4 ADR de GeometriaFactory-Api (31)

Ruta base: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/`.

### §4.1 Serie 00 — proyecto Api

| ADR | Decisión (título destilado) | Estado | Fecha | Mecanismo en | Fuente |
|---|---|---|---|---|---|
| 00001 | Host delgado; composición de raíz como único lugar de ensamblado | Aprobado | 2026-08-10 | → 04 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00001-Host-Delgado-Con-Composicion-De-Raiz-Unica.md#L1-L7` |
| 00002 | Formato de intercambio y su configuración, fijados para los dos extremos | Aprobado | 2026-08-10 | → 06 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00002-Formato-De-Intercambio-Y-Su-Configuracion.md#L1-L7` |
| 00003 | Credencial firmada, papel por punto y guardia transversal | Aprobado | 2026-09-14 | → 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00003-Credencial-Firmada-Papel-Por-Punto-Y-Guardia-Transversal.md#L1-L7` |
| 00004 | Dos traducciones en orden, tabla única, sin inventar códigos | Aprobado | 2026-08-31 | → 06 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00004-Dos-Traducciones-Con-Tabla-Unica-Y-Sin-Codigos-Inventados.md#L1-L7` |
| 00005 | Sin paginación, con condición de reingreso declarada | Aprobado | 2026-08-10 | → 06 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00005-Sin-Paginacion-Con-Condicion-De-Reingreso-Declarada.md#L1-L7` |
| 00006 | Composición de raíz única: ciclos de vida y configuración | Aprobado | 2026-08-10 | → 04, 12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00006-Composicion-De-Raiz-Ciclos-De-Vida-Y-Configuracion.md#L1-L7` |
| 00007 | Arranque en dos fases; punto de salud sin acceso | Aprobado | 2026-08-10 | → 04, 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00007-Arranque-En-Dos-Fases-Y-Punto-De-Salud-Sin-Acceso.md#L1-L7` |
| 00008 | Sin versionado de rutas; despliegue conjunto como regla operativa | **Superado parcialmente** por ADR-00010 desde 2026-09-12 (regla 1 derogada) | 2026-08-10 | → 06, 12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00008-Sin-Versionado-De-Rutas-Y-Despliegue-Conjunto.md#L1-L7` |
| 00009 | La API autentica personas, no aplicaciones | Aceptado | 2026-09-12 | → 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00009-La-Api-Autentica-Personas-No-Aplicaciones.md#L1-L7` |
| 00010 | Versión en la ruta, sólo el MAJOR, para la superficie pública | Aceptado | 2026-09-12 | → 06 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00010-Version-En-La-Ruta-Solo-Major-Para-La-Superficie-Publica.md#L1-L7` |
| 00011 | El canje se protege por cuenta; el origen tolera una comisión | Aceptado | 2026-09-14 | → 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00011-El-Canje-Se-Protege-Por-Cuenta-Y-El-Origen-Tolera-Una-Comision.md#L1-L7` |
| 00012 | El autorregistro admite los dominios que el despliegue declara | Aceptado | 2026-09-14 | → 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00012-El-Autorregistro-Admite-Los-Dominios-Que-El-Despliegue-Declara.md#L1-L7` |

### §4.2 Serie 02 — Domain

| ADR | Decisión (título destilado) | Estado | Fecha | Mecanismo en | Fuente |
|---|---|---|---|---|---|
| 02001 | Modelo de dominio rico, invariantes explícitas, cero dependencias | Aprobado | 2026-08-10 | → 05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-02001-Modelo-De-Dominio-Rico-Con-Invariantes-Explicitas.md#L1-L7` |
| 02002 | Superficie pública: guardas con resultado tipado, no excepciones | Aprobado | 2026-08-10 | → 05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-02002-Superficie-Publica-De-Guardas-Y-Resultados-Tipados.md#L1-L7` |
| 02003 | Versionado semántico sin publicación; estabilidad de la superficie | Aprobado | 2026-08-10 | → 12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-02003-Versionado-Y-Estabilidad-De-La-Superficie.md#L1-L7` |
| 02004 | Frontera de autenticación: el dominio modela la condición, no el mecanismo | Aprobado | 2026-08-10 | → 05, 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-02004-Frontera-De-Autenticacion-Y-Autorizacion.md#L1-L7` |
| 02005 | Puerta única de admisibilidad para las guardas de acceso de la cuenta | Aprobado | 2026-08-10 | → 05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-02005-Guarda-Unica-De-Admisibilidad.md#L1-L7` |
| 02006 | El dominio no lee el reloj ni el conjunto: entran por parámetro | Aprobado | 2026-08-10 | → 04, 05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-02006-El-Dominio-No-Lee-El-Reloj-Ni-El-Conjunto.md#L1-L7` |

### §4.3 Serie 04 — Application

| ADR | Decisión (título destilado) | Estado | Fecha | Mecanismo en | Fuente |
|---|---|---|---|---|---|
| 04001 | Casos de uso con inversión de dependencias, una sola dependencia saliente | Aprobado | 2026-08-10 | → 04 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-04001-Casos-De-Uso-Con-Inversion-De-Dependencias.md#L1-L7` |
| 04002 | Cuatro puertos; qué significa que el cuarto no tenga nombre declarado | Aprobado | 2026-08-13 | → 04 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-04002-Cuatro-Puertos-Y-La-Frontera-Que-Declaran.md#L1-L7` |
| 04003 | Versionado por compilación compartida; superficie de dos caras | Aprobado | 2026-08-10 | → 12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-04003-Versionado-Y-Estabilidad-De-La-Superficie.md#L1-L7` |
| 04004 | Orden fijo de las cuatro comprobaciones de autorización, cada una en su capa | Aprobado | 2026-08-31 | → 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-04004-Orden-Fijo-De-Las-Cuatro-Comprobaciones.md#L1-L7` |
| 04005 | Un caso de uso, una unidad de trabajo | Aprobado | 2026-08-10 | → 05, 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-04005-Un-Caso-De-Uso-Una-Unidad-De-Trabajo.md#L1-L7` |
| 04006 | Resultado tipado y catálogo cerrado de treinta y seis condiciones | Aprobado | 2026-08-12 | → 05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-04006-Resultado-Tipado-Y-Catalogo-Cerrado-De-Condiciones.md#L1-L7` |

### §4.4 Serie 06 — Infrastructure

| ADR | Decisión (título destilado) | Estado | Fecha | Mecanismo en | Fuente |
|---|---|---|---|---|---|
| 06001 | Un adaptador por puerto, sin repositorio genérico ni adaptador único | Aprobado | 2026-08-10 | → 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06001-Adaptadores-Por-Puerto-Sin-Repositorio-Generico.md#L1-L7` |
| 06002 | Archivo único, escritor único, una unidad de trabajo por operación | Aprobado | 2026-08-10 | → 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06002-Un-Archivo-Escritor-Unico-Y-Una-Unidad-De-Trabajo-Por-Operacion.md#L1-L7` |
| 06003 | Criterio de comparación de correos y el índice que lo sostiene | Aprobado | 2026-08-10 | → 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06003-Comparacion-De-Correos-Y-El-Indice-Que-La-Sostiene.md#L1-L7` |
| 06004 | Derivación de clave anclada, parámetros versionados junto al valor | Aprobado | 2026-08-10 | → 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06004-Derivacion-De-Clave-Anclada-Con-Parametros-Versionados.md#L1-L7` |
| 06005 | Contraseña provisoria no adivinable, sin repetirse, transcribible de viva voz | Aprobado | 2026-08-10 | → 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06005-Contrasena-Provisoria-No-Adivinable-Y-Sin-Repetirse.md#L1-L7` |
| 06006 | Lectura tolerante en un solo lugar; tabla de derivación por tipo | Aprobado | 2026-08-10 | → 05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06006-Lectura-Tolerante-Y-Tabla-De-Derivacion-Por-Tipo.md#L1-L7` |
| 06007 | Transformaciones de esquema al arrancar, linaje inmutable, arranque detenido | Aprobado | 2026-08-10 | → 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-06007-Transformaciones-Al-Arrancar-Con-Linaje-Inmutable.md#L1-L7` |

---

## §5 ADR de GeometriaFactory-Web (16)

Ruta base: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/`.

### §5.1 Serie 10 — Web

| ADR | Decisión (título destilado) | Estado | Fecha | Mecanismo en | Fuente |
|---|---|---|---|---|---|
| 10001 | Render en el servidor con circuito interactivo; una sola salida al servicio de datos | Aprobado | 2026-08-10 | → 09 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10001-Render-En-El-Servidor-Con-Circuito-Interactivo.md#L1-L7` |
| 10002 | Sin estado propio ni persistencia; se omite el modelo de datos lógico | Aprobado | 2026-08-10 | → 09 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10002-Sin-Estado-Propio-Y-Sin-Persistencia.md#L1-L7` |
| 10003 | Credencial de sesión en el estado del circuito; las rutas acotan sin hacer cumplir | Aprobado | 2026-08-15 | → 08, 09 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10003-Credencial-De-Sesion-En-El-Estado-Del-Circuito.md#L1-L7` |
| 10004 | Tres capas de presentación: ninguna superficie llega sola al servicio | Aprobado | 2026-08-10 | → 09 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10004-Tres-Capas-De-Presentacion.md#L1-L7` |
| 10005 | Traductor único de condiciones; estado degradado como superficie | Aprobado | 2026-08-12 | → 09 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10005-Estado-Degradado-Como-Superficie.md#L1-L7` |
| 10006 | El visor se opera sólo por sus seis funciones; el front consulta el entorno | Aprobado | 2026-08-10 | → 10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10006-Aislamiento-Del-Visor-Tras-Su-Fachada.md#L1-L7` |
| 10007 | Dirección del servicio de datos desde configuración; el despliegue termina comprobando | Aprobado | 2026-08-10 | → 12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10007-Direccion-Del-Servicio-De-Datos-Desde-Configuracion.md#L1-L7` |
| 10008 | El bundle del visor lo genera el proyecto del front, y sólo él | Aprobado | 2026-09-13 | → 10, 12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10008-El-Bundle-Del-Visor-Lo-Genera-El-Proyecto-Del-Front.md#L1-L7` |
| 10009 | El front le dice al servicio de datos de dónde llegó el navegador | Aprobado | 2026-09-14 | → 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10009-El-Front-Le-Dice-Al-Servicio-De-Datos-De-Donde-Llego-El-Navegador.md#L1-L7` |
| 10010 | La ayuda de usuario acompaña sin resolver el trabajo | Aprobado por delegación (pedido del PO 2026-10-27) | 2026-10-27 | → 09, 21 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10010-La-Ayuda-De-Usuario-Acompana-Sin-Resolver-El-Trabajo.md#L1-L7` |

ADR-10010 es «decisión consecuente»: ratifica y acota la fila «Ayuda y documentación» de `Experiencia-De-Uso.md` §2.1 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10010-La-Ayuda-De-Usuario-Acompana-Sin-Resolver-El-Trabajo.md#L10-L10`).

### §5.2 Serie 12 — Visor

| ADR | Decisión (título destilado) | Estado | Fecha | Mecanismo en | Fuente |
|---|---|---|---|---|---|
| 12001 | Tres capas con fachada plana; motor de dibujo confinado a la capa interna | Aprobado | 2026-08-10 | → 10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-12001-Tres-Capas-Con-Fachada-Plana.md#L1-L7` |
| 12002 | Seis funciones planas, siete garantías, siete códigos | Aprobado | 2026-08-10 | → 10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-12002-Superficie-De-Seis-Funciones-Planas.md#L1-L7` |
| 12003 | Visualizador puro: cero red, persistencia, configuración e identidad | Aprobado | 2026-08-10 | → 10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-12003-Visualizador-Puro-Sin-Red-Ni-Identidad.md#L1-L7` |
| 12004 | Motor de dibujo empaquetado en el bundle y aislado tras la capa 3 | Aprobado | 2026-08-10 | → 10, 11 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-12004-Motor-De-Dibujo-Empaquetado-Y-Aislado.md#L1-L7` |
| 12005 | Disposición determinista derivada del índice (de posición, no de orientación) | Aprobado | 2026-08-10 | → 10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-12005-Disposicion-Determinista-Derivada-Del-Indice.md#L1-L7` |
| 12006 | Bundle generado; su versionado es el del punto de extensión | Aprobado | 2026-09-12 | → 10, 12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-12006-Bundle-Generado-Y-Versionado-Del-Punto-De-Extension.md#L1-L7` |

---

## §6 Registros `Decisiones-Arquitectura.md`

| Unidad | Fuente | Versión · fecha | Secciones útiles |
|---|---|---|---|
| GeometriaFactory-Api (Api, Infrastructure, Domain, Application) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L1-L8` | 2.4 · 2026-08-16 (última fila del control de cambios 2026-09-14) | §1 índice por proyecto; §2 las cinco decisiones del tipo `rest-api`; §3 categoría vacía; **§4 «Si la pregunta es… → la respuesta está en»**; §6 ADR de Domain y Application; §7 por qué seis y no tres; §8 cobertura; §9 categorías vacías de Infrastructure |
| GeometriaFactory-Web (Web, Visor) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L1-L8` | 2.3 · 2026-10-27 | §2 ADR vigentes; §3 las cinco decisiones exigidas; §4 por qué siete y no cinco; **§5 cobertura por categoría** (con motivo de lo vacío); §6 por qué seis y no tres en Visor |

Árbol de secciones (Api): `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L16-L239`; (Web): `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L15-L133`.

Uso: para una pregunta concreta de la Api (cuerpo excedido, puntos fuera de la guardia, vigencia de la credencial, canje, autorregistro) la tabla de consulta rápida remite a la ADR y a la sección exacta: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L96-L119`. Para Web, la cobertura por categoría declara qué categoría no lleva ADR y por qué: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L91-L120`.

Las ADR de producto (series 08 y 14) **no tienen registro propio**: ninguno de los dos documentos las lista. Entre los documentos Markdown, las 14013 y 14015 sólo se nombran fuera de la carpeta de ADR en el changelog, la Norma de Nomenclatura, `Contratos-REST.md`, el expediente 0004 y `ai-layer/06` (→ 20); el código también las cita en comentarios (p. ej. `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L53-L53`). Los registros tampoco se actualizaron a los estados de cabecera (ver 15 §9).

---

## §7 Decisiones del Product Owner

### §7.1 Asentadas en las ADR

| ADR | Decisión del PO | Fecha | Fuente |
|---|---|---|---|
| 14003 | Aprueba el apartamiento de la IP dinámica actualizada a mano | 2026-08-18 | `SDD/Docs/Producto/Adrs/ADR-14003-Direccion-Del-Backend-Por-IP-Dinamica.md#L6-L7` |
| 14004 | Acepta el «no aplica» para el ítem sin objeto; desde entonces el apartamiento rige | 2026-08-26 | `SDD/Docs/Producto/Adrs/ADR-14004-Item-Obligatorio-Sin-Objeto-Se-Declara-No-Aplica.md#L118-L118` |
| 14005 | Levanta el hallazgo H-03 y retira el apartamiento sin aceptarlo | 2026-08-29 | `SDD/Docs/Producto/Adrs/ADR-14005-Familias-Acunadas-Por-El-Destino-Con-Ambito-De-Proyecto.md#L6-L11` |
| 00009 | La API autentica personas, no aplicaciones; nace `Aceptado` sin pasar por `Propuesto` | 2026-09-12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00009-La-Api-Autentica-Personas-No-Aplicaciones.md#L44-L44` |
| 00010 | Elige la convención `/v{MAJOR}/` (E-04); descarta conservar ADR-00008 sin cambios; ratifica el 404 sin prefijo | 2026-09-12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00010-Version-En-La-Ruta-Solo-Major-Para-La-Superficie-Publica.md#L22-L22`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00010-Version-En-La-Ruta-Solo-Major-Para-La-Superficie-Publica.md#L71-L71`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00010-Version-En-La-Ruta-Solo-Major-Para-La-Superficie-Publica.md#L95-L95` |
| 10010 | Pedido literal: el producto es académico; los alumnos tienen que hacer las clases y el JSON a mano; la ayuda acompaña sin resolver | 2026-10-27 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10010-La-Ayuda-De-Usuario-Acompana-Sin-Resolver-El-Trabajo.md#L16-L18` |
| 14006–14010 | Delega la aceptación en la mesa (actuación 005 del expediente 0002); la mesa las acepta en la actuación 007 | 2026-11-02 (fecha de la ADR) | `SDD/Docs/Producto/Adrs/ADR-14006-La-Llamada-Al-Modelo-Vive-Detras-De-Un-Puerto-Propio.md#L6-L7` |
| 14012 | Aceptación por la mesa (actuación 010) por delegación; la ADR fija que el flag de la Web sigue apagado en producción hasta que el docente puntúe la utilidad, y que «decide con qué se enciende, no cuándo» | 2026-11-03 | `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L6-L7`, `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L67-L68` |
| 14013–14015 | **Pendiente**: firma (ACT-ARQ); el encendido de la capacidad es suyo después de la aceptación (D-6); sólo él puede pasar una intención a otro anillo, por escrito | — | `SDD/Docs/Producto/Adrs/ADR-14013-El-Asistente-De-Conceptos-Responde-Con-La-Ficha.md#L6-L6`, `SDD/Docs/Producto/Adrs/ADR-14014-El-Enrutado-Y-La-Frontera-Son-Codigo-Puro.md#L18-L29` |

### §7.2 Registro A3 (D1–D11)

`SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md` (1.11, 309 líneas) es de → 16: presenta ocho decisiones (§2), registra tres tomadas fuera de ellas (§4) y cuatro puntos de categoría aparcados en la fase `i` (§4bis). La tabla de las ocho `D1`–`D8`, con desenlace y cita, está en → 16 (§6.1), junto con los cuatro aparcados; acá no se repite.

Lo que → 16 no tabula, las tres de §4:

| Id | Asunto | Desenlace | Fuente |
|---|---|---|---|
| D9 | Formato del inventario de componentes | CycloneDX, salida JSON | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L232-L232` |
| D10 | Identificadores de puntos abiertos de la categoría 09 | `PD-NN`, ámbito el documento | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L233-L233` |
| D11 | El producto no estima (`equipo_n = 1`) | Retira D2 | `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L235-L235` |

Estado declarado por A3: «queda UNA sola abierta: `D7`» (`SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L246-L246`), aunque la fila 1.10 del mismo documento aclara que `D7` «no era una decisión pendiente del Product Owner: estaba diferida a la fase `i`» (`SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L299-L299`). El desenlace de `D7` (MinVer) no está en A3: ver 15 §9. Lección que el registro asienta: «decidido que no» y «sin decidir» son indistinguibles en el árbol; para D4 y D8 el registro es la única fuente (`SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L248-L255`).

---

## §8 Apartamientos declarados

Las ADR que se declaran apartamiento del marco (`Root-Rules.md` §11) en la cabecera son ADR-14001 a 14005, todas con «**Tipo:** Apartamiento declarado» en la línea 10. Hay además un apartamiento con la forma de §11 **dentro** de una ADR de unidad, sin «Tipo» en la cabecera: ADR-00004 §2.1 (última fila de la tabla). Campos 4 a 6 de cada uno:

| ADR | Apartamiento | Campo 5 · estado | Campo 6 · saltos | Disparador (campo 4) | Fuente |
|---|---|---|---|---|---|
| 14001 | Archivado central de la migración | `vigente` | 4 (8.11→9.9, 9.12→10.0, 10.0→13.3, 13.7→13.16) | que el marco declare cómo se archiva una migración estructural, o que otra migración vuelva a archivar central | `SDD/Docs/Producto/Adrs/ADR-14001-Archivado-Central-De-La-Migracion.md#L84-L86` |
| 14002 | `RN` se renumera; diez familias del intake conservan su ancho | `vigente` | 4 (mismos saltos) | que una familia pase a tener artefacto propio generado | `SDD/Docs/Producto/Adrs/ADR-14002-Familias-Propias-Del-Intake-Con-Ancho-De-Origen.md#L103-L105` |
| 14003 | Backend por IP pública dinámica, `API_BASE_URL` a mano | `vigente` | 3 (9.12→10.0, 10.0→13.3, 13.7→13.16) | IP estática o nombre DDNS | `SDD/Docs/Producto/Adrs/ADR-14003-Direccion-Del-Backend-Por-IP-Dinamica.md#L101-L103` |
| 14004 | Ítem obligatorio sin objeto → «no aplica» | `vigente` desde 2026-08-26 | 1 (13.7→13.16) | que el marco incorpore la figura o se adopte una herramienta declarativa de infraestructura | `SDD/Docs/Producto/Adrs/ADR-14004-Item-Obligatorio-Sin-Objeto-Se-Declara-No-Aplica.md#L117-L119` |
| 14005 | Familias acuñadas por el destino con ámbito de proyecto | retirado sin aceptar | — | — | `SDD/Docs/Producto/Adrs/ADR-14005-Familias-Acunadas-Por-El-Destino-Con-Ambito-De-Proyecto.md#L6-L10` |
| 00004 §2.1 | El código genérico se emite también con `409` y `403`, no sólo con `500` y `503` (dos huecos, tres motivos) | `vigente` | «0 revisados, y siete transcurridos» (hasta 10.0→13.3; la ADR 2.0 es del 2026-08-31) | que el conjunto cerrado incorpore los dos códigos, que `Definicion-Superficie-HTTP.md` §6 amplíe los destinos del genérico, o que el PO resuelva los tres motivos | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00004-Dos-Traducciones-Con-Tabla-Unica-Y-Sin-Codigos-Inventados.md#L36-L49`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00004-Dos-Traducciones-Con-Tabla-Unica-Y-Sin-Codigos-Inventados.md#L117-L117` |

Las cuatro vigentes de la serie 14 se revisaron en la fase M1 de la migración 13.7→13.16 (2026-09-13) con resultado «no contemplado»; la de 14003 quedó en versión 1.4 (`SDD/Docs/Producto/Adrs/ADR-14003-Direccion-Del-Backend-Por-IP-Dinamica.md#L120-L120`). Las ADR de la capa de IA (14006 en adelante) comparten la serie pero **no** son apartamientos: no declaran «Tipo». La revisión de apartamientos de la migración 13.7→13.16 sólo alcanzó a 14001–14004 (`SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L48-L48`, `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L72-L83`): el de ADR-00004 §2.1 quedó sin revisar y su campo 6 no se actualizó (ver 15 §9).

---

## §9 Divergencias y no verificable

| # | Fuente A | Fuente B | Observación |
|---|---|---|---|
| 1 | Registro Api: 26 ADR como «Propuesto» (00001–00007, 06001–06007, 02001–02006, 04001–04006) `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L39-L45`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L60-L66`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L154-L172` | Cabeceras: «Aprobado» (15 §4) | Rige la cabecera del archivo ADR. Sin cambio desde la 4.0 |
| 2 | Registro Web: 13 ADR como «Propuesto» (10001–10007, 12001–12006) `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L40-L46`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L57-L62` | Cabeceras: «Aprobado» (15 §5) | Ídem; en total 39 ADR con estado viejo en los registros |
| 3 | Fechas del registro Api: 00003 y 00004 2026-08-10, 00011 2026-09-13, 04002/04004/04006 2026-08-10 `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L41-L49`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L168-L172` | Cabeceras: 2026-09-14, 2026-08-31, 2026-09-14, 2026-08-13, 2026-08-31, 2026-08-12 | Rige la cabecera |
| 4 | Fechas del registro Web: 10003, 10005 y 12006 2026-08-10; 10008 2026-09-12 `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L42-L47`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L62-L62` | Cabeceras: 2026-08-15, 2026-08-12, 2026-09-12, 2026-09-13 | Rige la cabecera |
| 5 | Recuentos viejos: Api «Diez ADR… La novena y la décima entran el 2026-09-12» (tabla de 12) `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L52-L52`; «para no tener que abrir las once» `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L100-L100` es ambiguo (doce ADR, once sin la 00008 superada en parte); Web «Siete ADR» (tabla de 10) `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L51-L51` | Tablas de los mismos documentos | Obsoleto: el texto no siguió a las altas 00011, 00012, 10008–10010 |
| 6 | Título de ADR-04004 en el registro: «en un único componente» `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L170-L170` | Archivo 2.0: «cada una en su capa» `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-04004-Orden-Fijo-De-Las-Cuatro-Comprobaciones.md#L1-L1` | El registro conserva el título anterior a la versión 2.0 |
| 7 | ADR-14006 §5: «cinco en `CompositionRoot.DeclaredPorts`» `SDD/Docs/Producto/Adrs/ADR-14006-La-Llamada-Al-Modelo-Vive-Detras-De-Un-Puerto-Propio.md#L33-L33` | `DeclaredPorts` lista ocho (suma los tres del asistente de conceptos) `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L45-L57` | Obsoleto por ADR-14013; la ADR 1.0 no se enmendó. También la fila «los cuatro puertos» de la consulta rápida del registro Api `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L112-L112` |
| 8 | ADR-14013 a 14015 en estado **Propuesta** `SDD/Docs/Producto/Adrs/ADR-14013-El-Asistente-De-Conceptos-Responde-Con-La-Ficha.md#L6-L6` | Su código está en `main` (`src/GeometriaFactory.Application/Concepts/ConceptRouter.cs#L23-L23`, `src/GeometriaFactory.Infrastructure/AI/AiEnablement.cs#L7-L19`), apagado por omisión (`src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L83-L83`) | No es contradicción: las ADR declaran que «fusionar no la enciende». Sí es la única capacidad del producto construida sobre decisiones sin firma |
| 9 | ADR-14013 a 14015 tienen 29 líneas y cuatro secciones, sin «Deja de valer si» ni control de cambios `SDD/Docs/Producto/Adrs/ADR-14015-El-Motivo-De-Habilitacion-De-La-IA-Se-Ve-En-Estado.md#L14-L29` | Las otras seis de la capa de IA (14006–14010, 14012) sí llevan «Deja de valer si» y control de cambios (p. ej. `SDD/Docs/Producto/Adrs/ADR-14006-La-Llamada-Al-Modelo-Vive-Detras-De-Un-Puerto-Propio.md#L35-L47`); el resto del corpus no usa «Deja de valer si» (su plantilla es otra: alternativas, consecuencias, métricas) y todas salvo 08008 traen control de cambios (`SDD/Docs/Producto/Adrs/ADR-08001-Tipos-De-Transferencia-Planos-Sin-Dependencias.md#L80-L80`) | Hueco de forma frente a su propia familia: sin condición de reingreso ni control de cambios. 08008 tampoco tiene control de cambios |
| 10 | ADR-14011 reservado `ai-layer/03-ADR.md#L106-L106` | Sin archivo en `SDD/Docs/Producto/Adrs/` | Hueco declarado (V2 diferida), no error; la numeración salta de 14010 a 14012 |
| 11 | A3 D7 (2026-08-30): «no hay MinVer… en el árbol», diferida `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md#L170-L174` | `Directory.Build.props#L30-L32`: «LA VERSIÓN LA CALCULA MINVER DESDE LAS ETIQUETAS», decisión `D-03` de la mesa del 2026-09-12; ADR-00010 remite a `BT-00033` «(evento de etiqueta y MinVer)» `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00010-Version-En-La-Ruta-Solo-Major-Para-La-Superficie-Publica.md#L78-L78` | Obsoleto: A3 no registra el desenlace de D7, que consta en otra parte; la herramienta está en uso (mecanismo → 12, mesa → 16) |
| 12 | ADR-14003 campo 5 `vigente` `SDD/Docs/Producto/Adrs/ADR-14003-Direccion-Del-Backend-Por-IP-Dinamica.md#L102-L102` | La misma ADR registra que el 2026-09-06 el producto realizó un canal que no depende de la dirección, y que «esta revisión no decide» `SDD/Docs/Producto/Adrs/ADR-14003-Direccion-Del-Backend-Por-IP-Dinamica.md#L103-L103` | El disparador (campo 4) no se declara cumplido; la decisión de topología sigue asignada al PO (→ 12, → 16) |
| 13 | ADR-14012 §5 punto 2: la dirección del servidor de modelos «vive en el secreto del despliegue» `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L50-L51` | — | **no verificado**: el valor no está en el repositorio por diseño; sólo se comprobó que el código no trae dirección por omisión (`src/GeometriaFactory.Infrastructure/AI/AiOptions.cs#L9-L9`) |
| 14 | ADR-14012: tiempos (p95 12,6 s, frío 13,3 s; §5) `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L52-L54` y puntuaciones de juez (4,2 / 2,4 / plantilla 4,5; §6) `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L74-L75` | `ai-layer/01` §4.3, §4.5 y §4.7, su trazabilidad declarada `SDD/Docs/Producto/Adrs/ADR-14012-Modelo-Chico-Sin-Razonamiento-Con-Precarga-En-El-Servidor-De-La-Catedra.md#L11-L11` | **no verificado** en este índice: las mediciones viven en la capa de IA (→ 20) |
| 15 | ADR-00004 §2.1: apartamiento con la forma de §11, `vigente`, campo 6 «0 revisados, y siete transcurridos» `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00004-Dos-Traducciones-Con-Tabla-Unica-Y-Sin-Codigos-Inventados.md#L48-L49`; última versión 2.0 del 2026-08-31 `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-00004-Dos-Traducciones-Con-Tabla-Unica-Y-Sin-Codigos-Inventados.md#L117-L117` | Revisión de apartamientos de la migración 13.7→13.16 (2026-09-13): sólo ADR-14001 a 14004 `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L48-L48`, `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md#L72-L83` | Hueco: el apartamiento de una ADR de unidad no entró a la revisión; su contador no refleja los saltos 13.3→13.7 y 13.7→13.16 y no figura entre los «candidatos a regla del framework» aunque declara siete saltos sin revisar (→ 17) |

---

## §10 Fuentes

- `SDD/Docs/Producto/Adrs/ADR-*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Adrs/ADR-*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-*.md`
- `SDD/Docs/Unidades-Entrega/*/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md`
- `SDD/Docs/Producto/Adrs/_legacy/**` (sólo contado; contenido → 17)
- `SDD/Docs/_legacy/2026-08-15-migracion-8.2/GeometriaFactory-Contracts/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md` (sólo contado; → 17)
- `SDD/Docs/Audit/A3-Decisiones-Del-Product-Owner.md`
- `ai-layer/03-ADR.md`
- `SDD/Docs/Audit/Plan-Migracion-13.7-a-13.16.md` (contraste puntual de la revisión de apartamientos; → 17)
- `src/GeometriaFactory.Api/Composition/CompositionRoot.cs`, `src/GeometriaFactory.Api/Composition/OllamaRequestDefaults.cs`, `src/GeometriaFactory.Infrastructure/AI/AiOptions.cs`, `src/GeometriaFactory.Infrastructure/AI/AiEnablement.cs`, `src/GeometriaFactory.Contracts/Service/ServiceHealth.cs`, `src/GeometriaFactory.Application/Concepts/ConceptRouter.cs`, `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj`, `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj`, `Directory.Build.props` (contraste puntual)
