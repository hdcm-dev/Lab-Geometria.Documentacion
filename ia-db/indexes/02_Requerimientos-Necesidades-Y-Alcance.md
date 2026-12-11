# 02 · Requerimientos: necesidades de negocio, capacidades y alcance

> **Propósito:** qué se pidió y por qué. Cubre el intake y el manifiesto del producto, la visión (problema, stakeholders, objetivos OBJ-01..04, restricciones y riesgos), las nueve necesidades de negocio NB-00001..NB-00009, las capacidades F-01..F-27 con su prioridad MoSCoW, las exclusiones X-1..X-10, las reglas de arquitectura de nivel producto RA-01..RA-03, la compatibilidad de plataformas y las asunciones e incógnitas del intake.
> **Fuente primaria:** `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md` (versión 5.2, 2026-11-03, Aprobado). `SDD/Docs/00-Contexto/` (visión, alcance, compatibilidad) y `SDD/Docs/01-Necesidades-Negocio/` derivan de él; ante conflicto rige el intake.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** etapas, avance y backlog de cada capacidad (→ 03); composición en código y proyectos (→ 04); reglas RN/INV y validador (→ 05); superficie HTTP (→ 06); seguridad y sesión (→ 08); puertas técnicas y su medición (→ 11); despliegue y túnel (→ 12); glosario (→ 14); ADR (→ 15); mesas y auditorías (→ 16); `_legacy/` y migraciones (→ 17); capa de IA y F-27 en código (→ 20).

---

## §1 Mapa de fuentes del dominio

| Documento | Cita | Versión · fecha · estado | Qué aporta |
|---|---|---|---|
| Intake del producto | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L5-L21` | 5.2 · 2026-11-03 · Aprobado | Parte A negocio (§1–§12), Parte B composición (§13–§16), Parte C técnica por unidad (§17), Parte D anexos (§20–§21), §19, §22, §23 |
| Manifiesto del producto | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L9-L22` | 7.1 · 2026-09-13 · Aprobado | Bloque de producto, unidades y proyectos, grafos, flags derivados; derivado del intake **5.0** |
| Visión de producto | `SDD/Docs/00-Contexto/Vision-Producto.md#L1-L10` | 1.7 · 2026-09-13 · Aprobado | Problema, stakeholders, D-1..D-6, horizonte, OBJ-01..04, R-01..R-09, RG-01..RG-07 |
| Alcance de producto | `SDD/Docs/00-Contexto/Alcance-Producto.md#L1-L8` | 1.7 · 2026-08-11 · Aprobado | Incluido/excluido, entregables, ambientes, supuestos, criterios de aceptación, gestión de cambios |
| Compatibilidad de plataformas | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L1-L8` | 1.6 · 2026-08-14 · Aprobado | Matrices de ejecución, navegador y construcción; PT-01 medida; CP-01..CP-09 |
| Catálogo de necesidades | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L1-L15` | 1.7 (catálogo NB 1.4) · 2026-08-11 · Aprobado | Catálogo NB, recorte, dependencias, trazabilidad F→NB→CU |
| README de la categoría 01 | `SDD/Docs/01-Necesidades-Negocio/README.md#L1-L12` | 1.2 · 2026-08-09 · Aprobado | Índice navegable, orden de lectura, RACI por NB |
| Fichas NB | `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00001-Control-De-Admision-Al-Laboratorio.md#L1-L10` (y sus ocho hermanas) | 1.0 a 1.6 · 2026-08-08 a 2026-08-11 · Aprobado | Dolor, impacto, criterios de éxito, stakeholders, CU, dependencias, prioridad |

### §1.1 Qué cambió desde la ia-db 4.0

| Cambio | Cita |
|---|---|
| El intake sube de 5.1 a **5.2** (2026-11-03): entra **F-27**, pistas graduadas (capa de IA V1, nivel A0, `Could Have`), por EXP-0002 actuaciones 009 y 010; «ninguna regla, riesgo ni capacidad existente cambia»; estado anterior en `_legacy/2026-11-03/` | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1964-L1964` |
| Ningún otro archivo del dominio cambió entre 5f07b12 y 9cc8e3a (diff del inventario, no una cita del repo): visión, alcance, compatibilidad, catálogo NB, fichas y manifiesto siguen en las versiones de la tabla de arriba. Dentro del intake, la única fila nueva de §4 es F-27 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183` |

### §1.2 Precedencia

| Regla | Cita |
|---|---|
| El orquestador deriva el manifiesto de §13 del intake; el manifiesto no se completa a mano | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L22-L23` |
| Todo cambio de alcance se registra primero en intake §4 o §9 y recién después se propaga a alcance y dependientes | `SDD/Docs/00-Contexto/Alcance-Producto.md#L225-L234` |
| Las prioridades de las NB no se deciden en la categoría 01: se derivan del intake §4 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L59-L59` |

---

## §2 Problema, audiencia y propuesta de valor

### §2.1 Problema

| Tema | Resumen | Cita |
|---|---|---|
| Circuito actual | Actividad 1 (WinForms + `Describir()` → JSON); el alumno copia el texto del `TextBox` y lo pega en una página estática para verlo en 3D: «modelar → copiar → pegar → mirar» | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L115-L119` |
| Lo que falta | La cadena no tiene identidad, persistencia ni entrega; el docente no puede revisar salvo mirando la pantalla | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L119-L119` |
| Problema de fondo | Los ejemplos de la cátedra emiten valores incorrectos: área del cubo `4·l²` en lugar de `6·l²` (AN D3) y volumen del ortoedro que ignora el largo (AN D4) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L121-L121` |
| Si no se construye | La Actividad 1 sigue terminando en un texto pegado; el error de fórmula no se hace visible sobre el trabajo propio | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L123-L123` |
| Reexpresión de negocio | Igual contenido, sin jerga técnica | `SDD/Docs/00-Contexto/Vision-Producto.md#L41-L49` |

### §2.2 Stakeholders

| Rol | Quién | Categoría | Cita |
|---|---|---|---|
| Product Owner | El docente de la cátedra | Propietario | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L129-L129` |
| Dueño del problema | Cátedra de Programación 2 | Propietario | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L130-L130` |
| Equipo de desarrollo | 1 persona (el docente) más agente IA; `equipo_n = 1` | Implementador | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L131-L135` |
| Alumno | Alumno de la comisión | Beneficiario | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L132-L132` |
| Administrador | El mismo docente, cuenta única | Beneficiario y operador | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L133-L133` |

- Sin actores indirectos (auditoría, legal, soporte): laboratorio de aula. `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L137-L137`
- Doble papel: PO, lead técnico, único desarrollador humano y administrador son la misma persona; el punto de control de etapa es el cambio de sombrero. `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L139-L139`; tabla con nivel de involucramiento en `SDD/Docs/00-Contexto/Vision-Producto.md#L55-L73`.

### §2.3 Promesa y diferenciadores

Promesa central: «el trabajo del alumno queda guardado, tiene dueño, tiene estado y se entrega», sin cambiar una coma del JSON. `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L143-L145`

| ID | Diferenciador | Cita |
|---|---|---|
| D-1 | El JSON se acepta tal como lo emite el programa: comas finales, clave `Tapas`, caras `Cuadrado`/`Rectangulo` | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L149-L149` |
| D-2 | Se **señalan** las discrepancias declarado/derivado, sin corregir ni rechazar (cubo 36.00 contra 54.00) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L150-L150` |
| D-3 | Los ortoedros se dibujan (hoy ninguno) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L151-L151` |
| D-4 | Previsualización 3D y árbol JSON dentro de la aplicación, para alumno y administrador | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L152-L152` |
| D-5 | El administrador ve, filtra y agrupa todos los trabajos por alumno | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L153-L153` |
| D-6 | La entrega tiene desenlace (aprobar/rechazar con comentario). Sólo en la visión, no en el intake | `SDD/Docs/00-Contexto/Vision-Producto.md#L92-L92` |

### §2.4 Horizonte de la visión

| Grado | Contenido | Cita |
|---|---|---|
| Comprometido | Entrega con desenlace; 19 capacidades Must; F-26 y F-25 entraron el 2026-08-09 y F-13 el 2026-08-10 | `SDD/Docs/00-Contexto/Vision-Producto.md#L98-L104` |
| Candidato | Despliegue real verificado desde la facultad, panel de resumen, exportación, despiece | `SDD/Docs/00-Contexto/Vision-Producto.md#L106-L110` |
| No previsto | Correo, múltiples administradores, edición del JSON, 2FA, calificación con nota | `SDD/Docs/00-Contexto/Vision-Producto.md#L112-L114` |
| Límite | Sin horizonte de calendario: extenderlo sería originar una decisión del PO | `SDD/Docs/00-Contexto/Vision-Producto.md#L116-L118` |

---

## §3 Objetivos y métricas de negocio

| Objetivo | Métrica | Target | Plazo | Cita |
|---|---|---|---|---|
| OBJ-01 | Etapas cerradas con OK explícito sobre las comprometidas `a`–`h` | 8 de 8 (DECISIÓN 2026-08-09) | Sin plazo calendario | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L304-L304` · `SDD/Docs/00-Contexto/Vision-Producto.md#L126-L126` |
| OBJ-02 | Alumnos habilitados con ≥ 1 trabajo en `Pendiente` o posterior | ≥ 80 % | Cierre de la primera cursada de uso | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L305-L305` |
| OBJ-03 | Trabajos en `Pendiente` que reciben desenlace (`Finalizado`/`Rechazado`) | 100 % | Cierre de la primera cursada de uso | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L306-L306` |
| OBJ-04 | Advertencias declarado/derivado visibles sobre trabajos reales | ≥ 1 por alumno que cargue un cubo de Ejemplo1 o un ortoedro | Primera entrega | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L307-L307` |

- Las cuatro métricas son de resultado de negocio; las técnicas (latencia, cobertura) viven en §17 P.10 del intake (→ 11). `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L309-L309`
- Por qué OBJ-02 y OBJ-03 son dos: `Finalizado` pasó a significar «aprobado por el administrador». `SDD/Docs/00-Contexto/Vision-Producto.md#L131-L135`
- Fuente del dato de cada métrica (listados y advertencias internos al producto). `SDD/Docs/00-Contexto/Vision-Producto.md#L137-L148`
- Los targets A-2 están confirmados desde el 2026-08-26 (ver 02 §13).

---

## §4 Capacidades F-01 a F-27 (MoSCoW)

Fuente: tabla de §4 del intake, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L155-L187`. La etapa de entrega y el avance viven en → 03.

### §4.1 Must Have (19)

| ID | Capacidad (resumen) | NB | Línea |
|---|---|---|---|
| F-01 | Configurar el administrador en el primer arranque, sólo si no existe | 00001 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L161-L161` |
| F-02 | Registro de alumno (correo, nombre, apellido) sin elegir contraseña | 00002 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L162-L162` |
| F-03 | Habilitar, bloquear, rehabilitar y dar de baja física cuentas | 00001 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L163-L163` |
| F-04 | Contraseña en el primer ingreso efectivo, desde la provisoria del sistema, sin correo (PRECISADO 2026-08-09) | 00002 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L164-L164` |
| F-05 | Inicio y cierre de sesión; cambio de contraseña exigiendo la actual | 00002 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L165-L165` |
| F-06 | Cargar un trabajo (nombre, fecha, descripción, JSON) con identificador propio | 00003 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L166-L166` |
| F-07 | Reeditar y eliminar sólo en `Borrador` | 00003 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L167-L167` |
| F-08 | Listar los propios con estado `Borrador`/`Pendiente`/`Finalizado`/`Rechazado` | 00003 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L168-L168` |
| F-09 | Validar con la tolerancia del emisor real; error con índice de figura y campo | 00004 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L169-L169` |
| F-10 | Verificar `Area` y `Volumen` desde las dimensiones; advertencias no bloqueantes | 00005 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L170-L170` |
| F-11 | Previsualización 3D y árbol JSON colapsable | 00006 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L171-L171` |
| F-12 | Listado del administrador sin `Borrador`, agrupado y filtrado por alumno | 00007 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L172-L172` |
| F-22 | **Enviar**: interpreta; si verifica → `Pendiente`; si no → `Borrador` con errores | 00004 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L173-L173` |
| F-23 | Aprobar (`Finalizado`) o rechazar (`Rechazado`), terminales, sólo administrador | 00009 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L174-L174` |
| F-24 | El administrador elimina cualquier trabajo que ve, borrado físico | 00009 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L175-L175` |
| F-26 | Resetear la contraseña de un alumno; provisoria producida por el sistema, cambio obligatorio | 00002 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L176-L176` |
| F-25 | Movimiento automático: órbita y giro independientes, se detienen al arrastrar; el bundle no consulta nada | 00006 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L177-L177` |
| F-13 | Sincronización árbol ⇄ escena por índice y disposición determinista (sube a Must el 2026-08-10) | 00006 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L178-L178` |
| F-21 | Comentario escrito del administrador, opcional al aprobar y al rechazar; no es calificación (pasó de Won't a Must el 2026-08-08) | 00009 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L187-L187` |

Origen: F-01..F-12 traducen RF-01..RF-20; F-21..F-24 (2026-08-08) y F-25, F-26 (2026-08-09) son decisiones del PO; F-13 viene de RF y sólo cambió su prioridad. `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L157-L157`

### §4.2 Should y Could

| ID | Capacidad | MoSCoW | NB | Línea |
|---|---|---|---|---|
| F-14 | Despliegue real: front y backend en contenedores de i7infra, publicados por túnel bajo dominio propio, PT-05 desde la facultad. DECISIÓN 2026-09-06: realiza X-10; el FTP al hosting gratuito queda como alternativa | Should | 00008 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L179-L179` |
| F-15 | Panel de resumen: trabajos por alumno y por estado | Could | 00007 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L180-L180` |
| F-16 | Exportar el trabajo (JSON original y captura) | Could | — | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L181-L181` |
| F-17 | Modo despiece | Could | — | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L182-L182` |
| F-27 | Pistas graduadas sobre las observaciones de valor (capa de IA, nivel A0) | Could | — | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183` |

Lectura «prioridad ≠ etapa» y tabla de prioridad menor del alcance: `SDD/Docs/00-Contexto/Alcance-Producto.md#L112-L125`.

### §4.3 F-27 (nuevo en el intake 5.2)

| Aspecto | Contenido | Cita |
|---|---|---|
| Qué es | Cuando el validador marca área o volumen que no coinciden, el alumno puede pedir **tres pistas** de ayuda creciente que no revelan el valor correcto | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183` |
| Quién redacta | Un modelo de lenguaje; si falla, se demora o el texto no pasa el filtro, sale de una plantilla fija | ídem |
| Límites | El validador sigue decidiendo; las pistas no cambian el veredicto ni se guardan; nivel A0 (sólo texto, sin herramientas ni escrituras) | ídem |
| Interruptor | `AI:HintsEnabled`; construida y fusionada en el PR #237 con el flag apagado; en producción sigue apagado hasta la puntuación docente de utilidad | ídem |
| Por qué Could | El producto cumple su objetivo sin ella y la plantilla garantiza el piso | ídem |
| Qué no fija la fila | Modelo, servidor y tiempos: los decide `ADR-14012`; especificación en `ai-layer/01-Especificacion-V1-Pistas.md` (→ 20) | ídem |
| Fuera de la fila | V2, borrador del comentario de F-21, diferida | ídem |
| Etapa | Sin etapa del roadmap: entra por expediente (EXP-0002) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1964-L1964` |

### §4.4 Won't Have v1

| ID | Capacidad | Exclusión asociada | Línea |
|---|---|---|---|
| F-18 | Notificaciones por correo y recuperación de contraseña olvidada | X-1 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L184-L184` |
| F-19 | Múltiples administradores, roles y permisos finos | X-3 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L185-L185` |
| F-20 | Edición o corrección del JSON del alumno | X-4 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L186-L186` |

---

## §5 Reglas, modelo de estados y escenarios de negocio

El detalle de las reglas RN-02001..RN-02016 y su implementación es de → 05; acá sólo se ubica lo declarado en el intake.

| Bloque | Contenido | Cita |
|---|---|---|
| §4.1 Reglas de negocio | RN-02001..RN-02016, renumeradas desde RN-01..RN-16 por M2/M9 el 2026-08-16, mismo enunciado y orden | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L189-L224` |
| Modelo de estados del trabajo | `Borrador` → `Pendiente` (verifica) → `Finalizado`/`Rechazado` (terminales); el alumno elimina sólo `Borrador`; el administrador no ve `Borrador` y elimina el resto | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L226-L244` |
| Tres consecuencias aceptadas | Rechazo terminal (corregir = trabajo nuevo); `Borrador` = «el JSON no verificó»; comentario opcional | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L246-L250` |
| Colisión de vocabulario | `Pendiente` nombra un estado de cuenta y uno de trabajo (→ 14) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L252-L252` |

### §5.1 Historias y flujos

| Elemento | Contenido | Cita |
|---|---|---|
| Historias 1–5 (alumno) | Cargar y conservar, previsualizar, guardar borrador, error localizado, ver la advertencia 36.00 contra 54.00 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L256-L260` |
| Historias 6–8 (administrador) | Habilitar/bloquear, ver la comisión sin borradores, aprobar o rechazar con comentario (7.1), abrir con el mismo visor | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L261-L264` |
| Flujo 1 | Alta de alumno sin correo | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L268-L268` |
| Flujo 2 y 2.1 | Carga de trabajo; revisión por el administrador; E-2 con advertencia de volumen | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L270-L274` |
| Flujo 3 | Revisión por el administrador con la misma vista que el alumno | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L276-L276` |
| Flujo 4 | JSON semilla E-1: tres piezas, dos advertencias | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L278-L280` |

### §5.2 Casos límite CL-1 a CL-11

| CL | Pregunta | Respuesta (resumen) | Cita |
|---|---|---|---|
| CL-1 | Dos personas a la vez | Escritor único SQLite, WAL, un `DbContext` por operación | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L286-L286` |
| CL-2 | Corte en medio de una operación | Dos tramos independientes; el front avisa y reconecta | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L287-L287` |
| CL-3 | JSON mal formado | Queda en `Borrador` con el texto crudo | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L288-L288` |
| CL-10 | Corregir un rechazo | Carga un trabajo nuevo | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L289-L289` |
| CL-11 | Rechazo sin comentario | Válido | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L290-L290` |
| CL-4 | Valor calculado mal | Se señala y pasa a `Pendiente` igual | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L291-L291` |
| CL-5 | Pedir por URL el trabajo ajeno | «No encontrado», verificado por pertenencia en el backend | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L292-L292` |
| CL-6 | Borrar la cuenta | Baja física por el administrador, con confirmación escribiendo el correo | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L293-L293` |
| CL-7 | Olvido de contraseña | Reseteo por el administrador (F-26) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L294-L294` |
| CL-8 | Servidor propio sin luz | El front muestra estado degradado | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L295-L295` |
| CL-9 | Cambia la IP dinámica | DDNS recomendado; con IP directa hay que redesplegar el front | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L296-L296` |

---

## §6 Necesidades de negocio NB-00001 a NB-00009

### §6.1 Catálogo

| ID | Necesidad | MoSCoW | Capacidades | CU (Api; Web) | Cita |
|---|---|---|---|---|---|
| NB-00001 | Control de admisión y de bajas | Must | F-01, F-03 | 15; 3 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L49-L49` |
| NB-00002 | Identidad propia del alumno sin correo | Must | F-02, F-04, F-05, F-26 | 15; 4 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L50-L50` |
| NB-00003 | Trabajo con dueño, estado y persistencia | Must | F-06, F-07, F-08 | 14; 2 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L51-L51` |
| NB-00004 | Interpretación fiel del dato, error localizado | Must | F-09, F-22 | 10; 2 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L52-L52` |
| NB-00005 | Visibilidad del error de cálculo | Must | F-10 | 4; 2 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L53-L53` |
| NB-00006 | Visualización dentro del producto | Must | F-11, F-13, F-25 | 3; 8 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L54-L54` |
| NB-00007 | Revisión de la comisión en un solo lugar | Must | F-12, F-15 | 4; 3 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L55-L55` |
| NB-00008 | Alcance del laboratorio desde el aula | Should | F-14 | 3; 1 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L56-L56` |
| NB-00009 | Desenlace explícito de la entrega | Must | F-21, F-23, F-24 | 9; 3 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L57-L57` |

Ocho Must y una Should; la columna Estado del catálogo dice «Propuesto» en las nueve (ver 02 §16). La columna Capacidades sale de §3.1 Fusiones (`SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L67-L77`); la columna CU reproduce las «CU previstas» del catálogo del 2026-08-11, anteriores a la consolidación de casos de uso del 2026-08-16: no describen los CU vigentes (ver 02 §16).

### §6.2 Criterios de éxito por ficha

| NB | Criterios (target) | Cita |
|---|---|---|
| NB-00001 | Unicidad del administrador (0), admisión explícita (0), 4 de 4 operaciones, protección de la baja (0), advertencia previa a la baja (100 %) | `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00001-Control-De-Admision-Al-Laboratorio.md#L63-L71` |
| NB-00002 | 12 criterios: 0 correos, alta de punta a punta, custodia y no observabilidad de la credencial, recuperación sin pérdida (3 de 3), 0 bajas para recuperar, provisoria del sistema y no repetida, 0 escrituras anónimas | `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00002-Identidad-Propia-Del-Alumno-Sin-Correo.md#L70-L85` |
| NB-00003 | Existencia propia (100 %), conservación del que no verifica (100 %), 4 de 4 estados visibles, separación entre alumnos (0), entrega ≥ 80 % | `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00003-Trabajo-Con-Dueno-Estado-Y-Persistencia.md#L64-L72` |
| NB-00004 | Batería 9 de 9, dato real 8 de 8 escenarios, localización (0 genéricos), límite `Borrador`/entrega, acción única, 0 caracteres modificados | `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00004-Interpretacion-Fiel-Del-Dato-Del-Alumno.md#L63-L72` |
| NB-00005 | ≥ 1 advertencia por alumno, no bloqueante (0), advertencia explicativa (100 %), criterio negativo con el cubo de Ejemplo2, 2 de 2 en el escenario semilla | `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00005-Visibilidad-Del-Error-De-Calculo.md#L60-L68` |
| NB-00006 | 9 criterios: 3 de 3 piezas semilla, 6 de 6 tipos, 10 de 10 recorridos, disposición estable, sincronización, vista única 4 de 4, 0 salidas, movimiento 2 de 2 (dos criterios) | `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00006-Visualizacion-Dentro-Del-Producto.md#L67-L79` |
| NB-00007 | Alcance 100 %, recorte (0 borradores), autonomía, organización 2 de 2, coincidencia 4 de 4, 1 sesión, recuento 2 de 2 (F-15) | `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00007-Revision-De-La-Comision-En-Un-Solo-Lugar.md#L63-L73` |
| NB-00008 | Acceso desde la facultad 100 %, 5 de 5 mediciones tempranas, sesión ≥ 20 min, indisponibilidad explicada, 2 de 2 piezas desplegadas | `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00008-Alcance-Del-Laboratorio-Desde-El-Aula.md#L61-L69` |
| NB-00009 | Aprobación 100 %, 2 de 2 desenlaces, exclusividad, terminalidad, comentario opcional 0 de 2, devolución visible, retiro 3 de 3 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00009-Desenlace-Explicito-De-La-Entrega.md#L64-L74` |

Cada ficha tiene diez secciones (descripción, ejemplo, impacto, problema, criterios, stakeholders, CU, dependencias, prioridad, control de cambios); índice de secciones de muestra: `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00001-Control-De-Admision-Al-Laboratorio.md#L16-L29`.

### §6.3 Criterio de recorte

| Tipo | Contenido | Cita |
|---|---|---|
| Regla | 19 Must en 8 NB; F-15 (Could) absorbida en NB-00007; F-14 (Should) con NB propia | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L61-L65` |
| Fusiones | Capacidades con el mismo dolor central en una NB | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L67-L77` |
| Particiones | 00001/00002 (docente/alumno), 00004/00005 (interpretar/verificar), 00006/00007 (ver/revisar), 00007/00009 (ver entrega/decidir), 00008 (acceso, no funcional) | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L79-L87` |
| Sin NB propia | F-13, F-25 → NB-00006; F-26 → NB-00002; F-15 → NB-00007; F-16, F-17 sin NB (X-6); F-18..F-20 sin NB (Won't); F-21 → NB-00009 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L89-L99` |
| F-27 | No figura en el recorte (ver 02 §16) | — |

### §6.4 Dependencias entre NB

Grafo acíclico; ninguna NB depende de más de tres; NB-00001 y NB-00008 sin dependencias; NB-00007 depende de 00001, 00003 y 00006; NB-00009 de 00004 y 00007. `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L101-L131`

### §6.5 Trazabilidad agregada

| Vista | Contenido | Cita |
|---|---|---|
| F → NB | Capacidad del intake a NB | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L135-L163` |
| Métrica → NB | 80 % → NB-00003 (5.º criterio); 100 % → NB-00009 (1.º); ≥ 1 advertencia → NB-00005 (1.º); 8 de 8 no baja a NB | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L165-L174` |
| NB → CU | El catálogo declara 63 CU emitidos y 105 vínculos (la tabla cita 60 identificadores distintos); son los anteriores a la consolidación 8.5, que dejó 19 CU (→ 17). Obsoleto: ver 02 §16 | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L176-L188` · `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L14-L14` |
| Posición en la cadena | Intake → NB → CU | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L210-L221` |

### §6.6 RACI

Propietario e implementador son el mismo docente en papeles distintos en las nueve; también es el beneficiario, como administrador, en NB-00001 y NB-00007 y lo comparte con el alumno en NB-00006 y NB-00009; la cátedra es consulta permanente en las nueve. `SDD/Docs/01-Necesidades-Negocio/README.md#L80-L97`. El README declara el patrón de archivo `NB-XX-<Nombre>.md`. `SDD/Docs/01-Necesidades-Negocio/README.md#L28-L36`

---

## §7 Exclusiones X-1 a X-10

Fuente: intake §9, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L311-L324`; reexpresadas en `SDD/Docs/00-Contexto/Alcance-Producto.md#L147-L164`.

| ID | Exclusión | Estado en el intake | Reingreso | Línea |
|---|---|---|---|---|
| X-1 | Notificaciones por correo | Vigente | No previsto (cambiaría RF-06) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L315-L315` |
| X-2 | Recuperación de contraseña olvidada | **Retirada 2026-08-09** por F-26; sigue excluida la recuperación autónoma por correo | — | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L316-L316` |
| X-3 | Múltiples administradores, roles, permisos finos | Vigente (RN-02001, INV-05) | No previsto | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L317-L317` |
| X-4 | Corrección/edición del JSON del alumno | Vigente (RN-02008) | No previsto: contradice la premisa | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L318-L318` |
| X-5 | Calificación o devolución escrita | **Retirada 2026-08-08** (entra F-21); la calificación con nota sigue excluida | — | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L319-L319` |
| X-6 | Despiece, exportar imágenes, URL compartible | Vigente | Candidato etapa `i` | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L320-L320` |
| X-7 | Ambientación a un problema real | Vigente | Candidato etapa `i` | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L321-L321` |
| X-8 | Segundo factor | Vigente | No previsto | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L322-L322` |
| X-9 | Pasarela `/api/*` en el front | Vigente, especificada para adoptarse sin rediseño; reevaluada el 2026-09-12 por `E-02` y sigue sin hacer falta | Si aparece descarga de archivos, carga directa desde el navegador, WebAssembly, o una aplicación propia JavaScript de otro origen | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L323-L323` |
| X-10 | Túnel saliente con dominio propio | **Realizada el 2026-09-06** (F-14); resuelve R-02, R-04, R-05; el hosting externo queda como canal alternativo | Cumplida | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L324-L324` |

---

## §8 Restricciones del cliente y datos personales

| Restricción | Resumen | Cita intake | Visión |
|---|---|---|---|
| Fecha objetivo | Sin fecha; avance por etapas cerradas | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L330-L330` | R-01 |
| Presupuesto | Sin presupuesto; infraestructura de costo cero declarado | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L331-L331` | R-02 |
| Red de la facultad | Bloquea direcciones dinámicas; ordena la topología | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L332-L332` | R-03 |
| Servidor propio sin IP fija | Se admite IP directa; DDNS recomendado | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L333-L333` | R-05 |
| Hosting gratuito sin estado | Los datos no viven en el hosting | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L334-L334` | R-04 |
| Host de desarrollo sin SDK .NET | Todo en Dev Container; ningún guion asume `dotnet` en el host | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L335-L335` | — |
| Formato de entrada no negociable | El servicio se adapta al JSON de `Describir()` | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L336-L336` | R-06 |
| Despliegue manual del backend | Lo ejecuta el docente; el agente entrega `Dockerfile` y `compose.yaml` | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L337-L337` | R-07 |
| Etapas en serie | Sin OK explícito no se avanza | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L338-L338` | R-08 |
| Normativa | Sin compliance sectorial; **sí aplica la Ley 25.326** (corregido en la 5.1) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L339-L339` | R-09 dice lo contrario (ver 02 §16) |

Visión R-01..R-09: `SDD/Docs/00-Contexto/Vision-Producto.md#L150-L164`.

### §8.1 Tratamiento de datos personales (intake §10, Ley 25.326 arts. 4, 6 y 16)

| Aspecto | Declarado | Cita |
|---|---|---|
| Qué se guarda | Correo, nombre y apellido del alumno, y sus trabajos | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L340-L340` |
| Finalidad | Identificar a la persona y sus trabajos en el laboratorio; ninguna otra | ídem |
| Acceso | Docente (administrador) y la persona sobre lo suyo; sin envío de correos ni cesión | ídem |
| Retención | Mientras exista la cuenta; la baja borra cuenta y trabajos | ídem |
| Respaldos | Antes de cada despliegue y al cierre de cada cuatrimestre; conservación máxima de un cuatrimestre (`PD-04`, `Mesa-2026-09-15.md` D-4; el PO puede cambiarlos) | ídem |
| Derechos | Corrección y supresión se piden al docente; el registro del front lo informa antes del envío (Web, PR #229) | ídem |

---

## §9 Riesgos de negocio

| Intake | Visión | Riesgo | Prob. / impacto | Mitigación | Cita |
|---|---|---|---|---|---|
| RN-B1 | RG-01 | Los alumnos no alcanzan la aplicación desde la facultad | Media / Alto | PT-05 temprana | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L346-L346` |
| RN-B2 | RG-02 | El hosting gratuito no sostiene el front | Media / Alto | PT-01 en la etapa `a`, en cuatro partes | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L347-L347` |
| RN-B3 | RG-03 | El validador rechaza el dato real | Alta si no se controla / Alto | Batería de **diez** casos (nueve de RT §11 + el de §21) y E-1..E-8 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L348-L348` |
| RN-B4 | RG-04 | Caída del servidor domiciliario en clase | Media / Medio | Estado degradado; sin alta disponibilidad | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L349-L349` |
| RN-B5 | RG-05 | Credenciales en claro en el tramo front→API | Alta / Alto | Aceptado por escrito; «salida documentada, no adoptada: túnel saliente» (ver 02 §16) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L350-L350` |
| RN-B6 | RG-06 | Pérdida del trabajo por olvido de contraseña | Cerrado 2026-08-09 por F-26 | — | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L351-L351` |
| RN-B7 | — | Claves de protección de datos del front sin respaldo | Media / Bajo | Aceptado (DECISIÓN 2026-09-12): cuesta un re-login | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L352-L352` |
| RN-B8 | — | El SQLite del backend sin respaldo declarado | Media / Alto | Requisito escrito; el mecanismo lo implementa el PO en su despliegue (→ 07) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L353-L353` |
| — | RG-07 | El hosting recicla el proceso cada tanto y se pierde lo que vive en memoria (observación del PO) | — | — | `SDD/Docs/00-Contexto/Vision-Producto.md#L178-L178` |

Tabla de la visión: `SDD/Docs/00-Contexto/Vision-Producto.md#L166-L178`.

---

## §10 Reglas de arquitectura de nivel producto (RA-01 a RA-03)

Fuente: intake §14, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L576-L582`. Su materialización en código → 04, → 09, → 10; CORS y exposición de la API → 06, → 15.

| Regla | Enunciado | Por qué es de producto |
|---|---|---|
| RA-01 | Ningún JavaScript del navegador invoca la API | Sostiene: sin contenido mixto, sin CORS, sin exponer la IP del servidor propio. Sigue vigente para `GeometriaFactory.Web` tras `E-02` (2026-09-12): la API se expone a otras aplicaciones propias, no al navegador del front; si aparece una aplicación propia que sea JavaScript de otro origen, CORS sólo para esa ruta (`D-01` cerrado por `ADR-00009`) |
| RA-02 | El bundle del visor es un visualizador puro: sin configuración, sin red, sin conocimiento del sistema | Hace imposible violar RA-01 desde el navegador |
| RA-03 | Todo lo que el navegador obtenga del backend pasa por el front | Descargas, imágenes y redirecciones desde el dominio del front; errores sin direcciones internas |

Contexto: la partición «el front vive donde no lo bloquean y los datos donde persisten» y las dos clases de contrato (integración entre unidades, compilación entre proyectos). `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L505-L537`

---

## §11 Compatibilidad de plataformas

### §11.1 Matrices y precedencia

| Matriz | Alcance | Cita |
|---|---|---|
| Servidor de datos | `net10.0` sobre Linux, en contenedor, servidor propio | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L48-L48` |
| Pieza pública | `net10.0` sujeto al hosting (PT-01.a) | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L49-L49` |
| Navegador | Por capacidad: WebGL, y WebSockets o long polling | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L50-L50` |
| Precedencia | Si el hosting no soporta la versión, se baja la de la pieza pública, no la del servicio de datos | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L52-L52` |

### §11.2 Proyectos de código

Domain, Application, Infrastructure, Contracts y Api: `net10.0` sobre Linux; Contracts se carga en los dos procesos; Domain no apunta a `net10.0-windows`; Web `net10.0` marcado para verificar; Visor es un script estático, Node LTS sólo en construcción. `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L56-L68`

### §11.3 Navegador y construcción

| Tema | Contenido | Cita |
|---|---|---|
| WebGL | Obligatorio; sin él la combinación no se soporta | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L70-L78` |
| Transporte | WebSockets o repliegue a long polling; el repliegue no es motivo de rediseño | ídem |
| Versión mínima de navegador | No se fija, deliberadamente | ídem |
| Construcción | Dev Container (host sin SDK), Node LTS anclado, CI del proveedor publicando la pieza pública por transferencia de archivos | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L80-L86` |

### §11.4 Resultados medidos (detalle de medición → 11)

| Medición | Resultado | Cita |
|---|---|---|
| PT-01.b en desarrollo | WebSockets; con el túnel bloqueado repliega a long polling (no a SSE), provocado y no supuesto | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L88-L126` |
| PT-01.c en desarrollo | 1245 s (20 min 45 s), un solo circuito, reconexión funcional | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L128-L164` |
| PT-01.a en el hosting | Pasa: `/estado` responde 200; el hosting soporta `net10.0` | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L166-L172` |
| Corrección a §2.4 | El hosting **no ofrece WebSockets** (sólo ServerSentEvents y LongPolling): producción en long polling, semáforo «Amarillo, y estable» | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L195-L203` |
| PT-01.c en el hosting | 1206 s (20 min 6 s), una sola conexión, semáforo verde | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L205-L226` |
| Causa de la falta de WebSocket | Documentada con el entorno del sitio verificado en el panel | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L262-L301` |

### §11.5 Restricciones, alternativas y estado

| Tema | Contenido | Cita |
|---|---|---|
| CP-01..CP-09 | Linux exclusivo; nada Windows; versión de la pieza pública sujeta al hosting; navegador por capacidad; motor gráfico dentro del paquete (PT-03); sin Node en ejecución; host sin SDK; versiones ancladas; servidor sin dirección fija | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L302-L314` |
| Alternativas | Bajar la versión de la pieza pública (no ejercida); long polling es el caso real; reciclaje sin mitigación en código; puerto convencional si la pieza pública no alcanza al servicio; sin WebGL no hay alternativa | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L316-L326` |
| Estado por plataforma | Servidor y hosting verificados; salida hosting→servidor (PT-01.d), WebGL, Node y red de la facultad (PT-05) declaradas sin verificar a la fecha del documento. En 9cc8e3a PT-05 sigue **SIN MEDIR** (`SDD/Docs/Audit/Medicion-PT-05.md#L6-L6`, → 11) | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L328-L341` |

---

## §12 Manifiesto del producto

| Tema | Contenido | Cita |
|---|---|---|
| Bloque de producto | `Nombre-Producto` Fábrica de Geometría; `Slug-Producto` `Fabrica-De-Geometria` (único derivado); `Raiz-Codigo` `GeometriaFactory`; agrupador `GeometriaFactory.sln`; unidad principal `GeometriaFactory-Api`; intake de origen 5.0 | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L11-L22` |
| Procedencia del framework | Framework SDD 13.16 (reescrita el 2026-09-13, fase M5): 25 artefactos listados, 16 movidos en el salto 13.7 → 13.16 y ninguno subió major; `DD-1`..`DD-9` declarados (→ 17) | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L28-L117` |
| Unidades de entrega | `GeometriaFactory-Api` (`rest-api`, principal) y `GeometriaFactory-Web` (`web-monolith`); ninguna redistribuible | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L137-L145` |
| Proyectos de código | Seis .NET más el Visor Node (`geometriafactory-visor`, perfil npm); Contracts es el único compartido (→ 04) | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L147-L177` |
| Flags del producto | `equipo_n` = 1; `requiere_compliance` = false | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L265-L266` |
| Flags por unidad | `tiene_auth` en las dos; `tiene_ui_final` sólo en Web; `usa_llm` false en las dos; `multi_tenant` false | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L268-L292` |

---

## §13 Asunciones e incógnitas del intake (§22)

Fuente: `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1843-L1902`. A-2, A-3, A-4 y los umbrales de A-5 fueron **confirmados por `D1` el 2026-08-26**; sólo queda vivo el caudal de 20 peticiones por minuto de A-5. `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1853-L1857`

| ID | Contenido | Estado | Cita |
|---|---|---|---|
| A-1 | Nombre «Fábrica de Geometría» y raíz `GeometriaFactory`; el repo sigue siendo `Lab-Geometria` | Resuelta (PO, 2026-08-08) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1875-L1875` |
| A-2 | Targets de las cuatro métricas (8 de 8, ≥ 80 %, 100 %, ≥ 1) | Confirmada | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1876-L1876` |
| A-3 | Coberturas 90/85 Domain, 85/80 Application, 85/80 con 95 en el validador, 75/70 Api; pirámide 60/40 en Api | Confirmada | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1877-L1877` |
| A-4 | Gates sin cobertura de líneas para Contracts, Web y Visor | Confirmada | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1878-L1878` |
| A-5 | NFR: 500 ms, 200 ms, p99 500 ms, 30 s de arranque, 10 s de batería; **20 pet/min sigue abierto** | Confirmada salvo el caudal | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1879-L1879` |

No son asunciones: tolerancia 0.01, los 20 min de PT-01.c, el semáforo de PT-01.b y los umbrales de las cinco puertas. `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1881-L1881`

| Marca `[A VERIFICAR]` | Estado en el intake | Cita |
|---|---|---|
| Capacidades del hosting gratuito | Resuelta 2026-08-13 (PT-01.a 200, `net10.0`) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1887-L1887` |
| Versión de MudBlazor | Sin objeto 2026-08-31: la biblioteca nunca se introdujo | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1888-L1888` |
| Imagen construida en destino desde Git | Viva (fase `i`, `BT-00026`) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1889-L1889` |
| Dominio propio para el túnel | «Viva, atada a X-10, exclusión vigente» | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1890-L1890` |
| Volumen de la comisión | Cerrada por incognoscible 2026-08-20 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1891-L1891` |

---

## §14 Alcance: entregables, ambientes y aceptación

| Tema | Contenido | Cita |
|---|---|---|
| Qué hace y cómo se entrega | Dos piezas desplegables (pública y de datos) por dos restricciones de negocio | `SDD/Docs/00-Contexto/Alcance-Producto.md#L44-L61` |
| Objetivos en términos de alcance | OBJ-01..04 acotan qué entra al compromiso | `SDD/Docs/00-Contexto/Alcance-Producto.md#L63-L72` |
| Capacidades comprometidas | 19 Must con la etapa que las entrega (→ 03) | `SDD/Docs/00-Contexto/Alcance-Producto.md#L76-L110` |
| Entregables | Producto, guion de demostración por etapa, informe de cierre, E-1..E-8 como material fijo («no se inventan datos»), ejemplos de uso, árbol `SDD/Docs/` | `SDD/Docs/00-Contexto/Alcance-Producto.md#L127-L136` |
| Ambientes | Desarrollo contenido; producción con dos destinos; sin preproducción | `SDD/Docs/00-Contexto/Alcance-Producto.md#L138-L145` |
| Supuestos e incógnitas | Reexpresión de intake §22 | `SDD/Docs/00-Contexto/Alcance-Producto.md#L166-L189` |
| Restricciones que acotan | Sin fecha y en serie; sin presupuesto; formato no negociable | `SDD/Docs/00-Contexto/Alcance-Producto.md#L191-L197` |
| Criterios de aceptación | 21 casillas por capacidad, incluido el criterio negativo del cubo de Ejemplo2 y «no encontrado» ante el trabajo ajeno | `SDD/Docs/00-Contexto/Alcance-Producto.md#L199-L223` |
| Gestión de cambios | Decide el PO; se registra primero en el intake; se aplica en un punto de control; una exclusión retirada se conserva tachada | `SDD/Docs/00-Contexto/Alcance-Producto.md#L225-L234` |

### §14.1 Resto del intake y dónde se indexa

| Sección del intake | Tema | Índice |
|---|---|---|
| §12 y §12.1 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L355-L389`) | Glosario y choque de vocabulario | → 14 |
| §13 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L391-L504`) | Unidades, proyectos y matriz de composición | → 04 |
| §15 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L586-L631`) | Etapas `a`–`i`, tipo `HI`/`HD`, capacidades por etapa | → 03 |
| §16 y §16.1 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L632-L716`) | Estructura del repo y samples | → 12, → 13 |
| §17.1 y §17.2 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L717-L1406`) | Técnica por unidad: stack, persistencia, seguridad, testing, CI, NFR, pre-ADR | → 04, → 06, → 07, → 08, → 11, → 12 |
| §18, §20, §21 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1407-L1803`) | Demo, escenarios E-1..E-8, cobertura de campos | → 05, → 13 |
| §19 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1804-L1842`) | Checklist de completitud | → 01 |
| §23 (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1903-L1927`) | Idioma de los identificadores de código | → 14 |
| Trazabilidad y control de cambios (`SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1928-L2018`) | Flags derivados, historia 1.0–5.2 | → 17 |

---

## §15 Lectura rápida por pregunta

| Pregunta | Dónde |
|---|---|
| ¿Qué capacidades son obligatorias? | ver 02 §4 |
| ¿Por qué existe una NB? | ver 02 §6 y la ficha correspondiente |
| ¿Qué quedó fuera y cuándo podría entrar? | ver 02 §7 |
| ¿Qué datos personales se guardan y por cuánto? | ver 02 §8 |
| ¿Qué navegador hace falta? | ver 02 §11 |
| ¿Qué asunción sigue abierta? | ver 02 §13 (sólo el caudal de A-5) |
| ¿En qué etapa entra una capacidad? | → 03 |

---

## §16 Divergencias y no verificable

| # | Tipo | Punto | Fuentes en conflicto |
|---|---|---|---|
| 1 | Hueco | F-27 (intake 5.2) no se propagó: alcance §4.2 enumera sólo F-14..F-17, el catálogo NB no la trata en §3.3 y la visión no la nombra, pese a la regla «primero el intake, después se propaga» | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183` vs `SDD/Docs/00-Contexto/Alcance-Producto.md#L116-L123`, `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L89-L99`, `SDD/Docs/00-Contexto/Alcance-Producto.md#L225-L234` |
| 2 | Contradicción | `usa_llm` = false («ningún P.11 declara uso de LLM») en la trazabilidad del intake y en el manifiesto, mientras F-27 declara que un modelo de lenguaje redacta las pistas. El manifiesto declara los flags inmutables: cambiarlos obliga a retroceder a la fase más temprana afectada | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1947-L1947`, `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L282-L282`, `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L288-L290` vs `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183` |
| 3 | Obsoleto | Manifiesto `requiere_compliance` = false porque «Intake §10 declara que no aplica ninguna normativa»; desde la 5.1 el intake dice que aplica la Ley 25.326 | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L266-L266` vs `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L339-L339` |
| 4 | Obsoleto | Visión R-09 «no aplica ninguna normativa de cumplimiento» | `SDD/Docs/00-Contexto/Vision-Producto.md#L164-L164` vs `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L339-L340` |
| 5 | Contradicción | X-10 realizada (intake §9, F-14) vs exclusión vigente con sus contras (alcance §5) y vs marca «dominio propio… viva, atada a X-10, exclusión vigente» del propio intake §22 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L324-L324` vs `SDD/Docs/00-Contexto/Alcance-Producto.md#L162-L162`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1890-L1890` |
| 6 | Obsoleto | F-14 en alcance y NB-00008 describe el despliegue de «las dos piezas» sin el túnel de la DECISIÓN 2026-09-06; ambientes de producción con «lugar público» y servidor propio; NB-00008 sigue partiendo del lugar público que no conserva los datos | `SDD/Docs/00-Contexto/Alcance-Producto.md#L120-L120`, `SDD/Docs/00-Contexto/Alcance-Producto.md#L143-L143`, `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00008-Alcance-Del-Laboratorio-Desde-El-Aula.md#L35-L35` vs `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L179-L179` |
| 7 | Contradicción | A-2..A-5 confirmadas (§22) vs «sujetos a confirmación» o «pendientes» en el intake §8, la visión §5, el alcance §6.1 y el catálogo NB §6 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1853-L1857` vs `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L300-L300`, `SDD/Docs/00-Contexto/Vision-Producto.md#L122-L122`, `SDD/Docs/00-Contexto/Alcance-Producto.md#L170-L170`, `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L223-L225` |
| 8 | Contradicción | MudBlazor: «sin objeto, nunca se introdujo» (§22) vs «con MudBlazor» en §13.1, §13.2, §16, §17.2 del intake y en el manifiesto | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1888-L1888` vs `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L404-L404`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L419-L419`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L645-L645`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1137-L1137`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1373-L1373`, `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L142-L142` |
| 9 | Contradicción | Batería obligatoria: **diez** casos en RN-B3 vs **nueve** en RG-03 y «9 de 9» en NB-00004. El intake 1.20 (2026-08-11) ya corrigió el nueve en sus propias secciones, pero no se propagó | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L348-L348`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1994-L1994` vs `SDD/Docs/00-Contexto/Vision-Producto.md#L174-L174`, `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00004-Interpretacion-Fiel-Del-Dato-Del-Alumno.md#L67-L67` |
| 10 | Contradicción | Estado de las NB: «Propuesto» en el catálogo vs «Aprobado» en cada ficha | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L49-L57` vs `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00009-Desenlace-Explicito-De-La-Entrega.md#L8-L8` |
| 11 | Otro (forma) | La tabla de contenido del intake lista «§4.2 Modelo de estados del trabajo», pero el cuerpo no tiene ese encabezado: el diagrama y la tabla de estados quedan dentro de §4.1 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L56-L56` vs `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L189-L253` |
| 12 | Obsoleto | Citas a secciones que el intake ya no tiene: «§17.6 P.9» y «§17.7 P.9» (hoy §17.1 y §17.2) | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L52-L52`, `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L324-L324` |
| 13 | Obsoleto | Trazabilidad upstream contra versiones viejas del intake: visión y alcance «1.9», catálogo NB «1.15», manifiesto «5.0» (vigente 5.2) | `SDD/Docs/00-Contexto/Vision-Producto.md#L9-L9`, `SDD/Docs/00-Contexto/Alcance-Producto.md#L9-L9`, `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L13-L13`, `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L18-L18` |
| 14 | Obsoleto | Compatibilidad (2026-08-14) describe la pieza pública en el hosting gratuito y la CI publicando por transferencia de archivos; desde F-14 el front corre en i7infra por túnel y el FTP es alternativa. El diagrama de §14, las filas de Web en §13.1 y §17.2 y el CL-9 («redesplegar el front por FTP») del intake, y el manifiesto §2.A, también ubican el front en el hosting público | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L80-L86`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L509-L524`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L404-L404`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1137-L1137`, `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L296-L296`, `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L142-L142` vs `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L179-L179` |
| 15 | Divergencia menor | El README de la categoría 01 declara el patrón `NB-XX-<Nombre>.md`; las fichas usan `NB-0000n-…` | `SDD/Docs/01-Necesidades-Negocio/README.md#L33-L33` |
| 16 | No verificado | Si F-27 está encendida en producción: el intake dice que el flag sigue apagado, y el manifiesto de claves del repo lo deja en `false` por omisión, pero el entorno del host de producción no está en el repositorio (→ 12, → 20) | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L183-L183`, `deploy/manifiesto-claves-ia.json#L15-L18` |
| 17 | Obsoleto / no verificado | Compatibilidad 1.6 da PT-05, PT-01.d, WebGL y Node de construcción «sin verificar». PT-05 sigue **SIN MEDIR** en 9cc8e3a; lo de PT-01.d, WebGL y Node no se comprobó desde este dominio (→ 11) | `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md#L337-L341` vs `SDD/Docs/Audit/Medicion-PT-05.md#L6-L6` |
| 18 | Obsoleto | La trazabilidad NB → CU del catálogo (§5.3: 63 CU y 105 vínculos) y la §7 de cada ficha citan identificadores anteriores a la consolidación 8.5 del 2026-08-16 (`CU-00001`..`CU-06010`, `CU-12001`..`CU-12007`), que pasó de 63 a 19 CU; hoy existen `CU-00021`..`CU-00029` y `CU-10001`..`CU-10010`. El propio §5.4 sigue hablando de «las 30 CU previstas», que §5.3 da por retiradas | `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L14-L14`, `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L176-L188`, `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md#L218-L218`, `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-00001-Control-De-Admision-Al-Laboratorio.md#L85-L92` vs `SDD/Docs/Audit/Migracion-8.5-Consolidacion-Decidida.md#L140-L146` |
| 19 | Obsoleto | RN-B5 del intake y RG-05 de la visión dicen que el túnel saliente es una salida «documentada, no adoptada»; el mismo intake da X-10 por realizada el 2026-09-06 | `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L350-L350`, `SDD/Docs/00-Contexto/Vision-Producto.md#L176-L176` vs `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L324-L324` |

---

## §17 Fuentes

- `SDD/Intake/*.md` — intake 5.2 y manifiesto 7.1 (el `_legacy/` del intake no se indexa: → 17)
- `SDD/Docs/00-Contexto/Vision-Producto.md`
- `SDD/Docs/00-Contexto/Alcance-Producto.md`
- `SDD/Docs/00-Contexto/Compatibilidad-Plataformas.md`
- `SDD/Docs/01-Necesidades-Negocio/Necesidades-Negocio.md`
- `SDD/Docs/01-Necesidades-Negocio/README.md`
- `SDD/Docs/01-Necesidades-Negocio/Necesidades-De-Negocio/NB-*.md`
- `SDD/Docs/01-Necesidades-Negocio/**` — incluye `_legacy/2026-08-08/` y `_legacy/2026-08-09/` (versiones previas del catálogo, del README y de las fichas NB-02..NB-08), contados pero no indexados: → 17
