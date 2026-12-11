# 09 · Front web Blazor: pantallas, experiencia de uso, sistema visual y maquetas

> **Propósito:** ubicar cada pantalla del front (`GeometriaFactory.Web`), su modo de render, sus componentes (incluidas la ayuda de campo, las pistas y el asistente de conceptos de la capa de IA), su cliente hacia el servicio de datos, los servicios de presentación, la hoja visual y el único guion propio, y los documentos de experiencia que la gobiernan (especificación funcional Web, wireframes, línea base visual, representaciones, maquetas HTML y su bitácora).
> **Fuente primaria:** `src/GeometriaFactory.Web/Components/` y `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Experiencia-De-Uso.md`.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** guardianes de sesión, cookie, almacén de token, protección de datos y cabeceras (→ 08); el visor 3D por dentro y el contrato de fachada como contenido (→ 10); las puertas que verifican estas pantallas (→ 11); construcción del bundle y publicación (→ 12); el composition root completo y los proyectos (→ 04); rutas HTTP del contrato (→ 06); el motor de pistas y conceptos del servicio (→ 20); el catálogo del punto de uso (→ 21); glosarios (→ 14); ADR como decisiones (→ 15); expedientes y `_legacy/` (→ 17).

---

## §1 Mapa rápido

| Necesitás… | Andá a |
| --- | --- |
| Qué ruta dibuja qué superficie y con qué modo de render | ver 09 §2 |
| Shells y componentes compartidos | ver 09 §3 |
| Pistas, «Preguntá un concepto» y los enlaces con acción del asistente | ver 09 §4 |
| Cómo habla el front con el servicio de datos | ver 09 §5 |
| Composición del front en `Program.cs` y configuración | ver 09 §6 |
| Servicios de presentación (no de seguridad) | ver 09 §7 |
| CSS, iconos y el guion propio | ver 09 §8 |
| Especificación funcional Web y CU-10001..10010 | ver 09 §9 |
| Experiencia de uso, wireframes, línea base, representaciones | ver 09 §10 |
| Maquetas HTML y su bitácora | ver 09 §11 |
| Qué cambió desde la 4.0 | ver 09 §12 |

---

## §2 Rutas y modo de render

### §2.1 Mapa de rutas

`Routes.razor` declara el reparto de las once superficies de la línea base: dos sin ruta (SUP-08 alojada, SUP-11 superpuesta) y el shell por omisión es el de **acceso**, «el error barato de los dos» si una superficie olvida declarar el suyo (`src/GeometriaFactory.Web/Routes.razor#L1-L27`). La dirección inexistente la atiende `UseStatusCodePagesWithReExecute("/no-encontrado")`, no el `<NotFound>` del enrutador (`src/GeometriaFactory.Web/Routes.razor#L30-L37`; `src/GeometriaFactory.Web/Program.cs#L243-L243`).

Todas bajo `src/GeometriaFactory.Web/Components/Pages/`.

| Ruta | Componente | Shell | Render | Superficie / CU | Nota |
| --- | --- | --- | --- | --- | --- |
| `/` | `InitialDestination.razor` | Acceso | Interactivo | NAV-01 / NAV-03 | Ofrece «Configurar el laboratorio» e «Ingresar al laboratorio» (`src/GeometriaFactory.Web/Components/Pages/InitialDestination.razor#L1-L3`, `src/GeometriaFactory.Web/Components/Pages/InitialDestination.razor#L40-L48`) |
| `/aprovisionamiento-inicial` | `InitialProvisioning.razor` | Acceso | Interactivo | SUP-10001 · CU-10004 FA-03/04 | Requisito de contraseña por `CredentialRequirement` (`src/GeometriaFactory.Web/Components/Pages/InitialProvisioning.razor#L95-L100`) |
| `/registro-de-cuenta` | `AccountRegistration.razor` | Acceso | **Estático** + POST | SUP-10002 · CU-10001 | Tres campos, ninguno de contraseña; «Enviando» por `data-gf-pending` (`src/GeometriaFactory.Web/Components/Pages/AccountRegistration.razor#L10-L41`) |
| `/ingreso` | `SignIn.razor` | Acceso | **Estático** + POST | SUP-10003 · CU-10002 | Canjea, escribe la marca y redirige (`src/GeometriaFactory.Web/Components/Pages/SignIn.razor#L19-L24`); estados `sesion-no-restablecible` y página vieja (`src/GeometriaFactory.Web/Components/Pages/SignIn.razor#L94-L98`, `src/GeometriaFactory.Web/Components/Pages/SignIn.razor#L185-L185`) |
| `/credencial-propia/establecer` | `OwnCredentialSetup.razor` | Acceso | Interactivo | SUP-10004 · CU-10003 (primera) | `src/GeometriaFactory.Web/Components/Pages/OwnCredentialSetup.razor#L1-L3` |
| `/credencial-propia/cambio-obligado` | `OwnCredentialForcedChange.razor` | Acceso | **Estático** + POST | SUP-10004 · CU-10003 (forzado, F-26) | Sabe de quién es la cuenta sin preguntarlo (`src/GeometriaFactory.Web/Components/Pages/OwnCredentialForcedChange.razor#L25-L26`, `src/GeometriaFactory.Web/Components/Pages/OwnCredentialForcedChange.razor#L134-L139`) |
| `/mi-contrasena` | `OwnCredentialChange.razor` | Trabajo | Interactivo | SUP-10004 · CU-10003 (voluntario) | El formulario sólo actúa con el circuito enganchado; sin `method="post"` (`src/GeometriaFactory.Web/Components/Pages/OwnCredentialChange.razor#L144-L157`) |
| `/mis-trabajos` | `StudentWorkPanel.razor` | Trabajo | **Estático** + POST | SUP-10005 · CU-10006 | Mensaje neutro ajeno/inexistente, RN-03 (`src/GeometriaFactory.Web/Components/Pages/StudentWorkPanel.razor#L17-L19`, `src/GeometriaFactory.Web/Components/Pages/StudentWorkPanel.razor#L115-L115`) |
| `/trabajo-nuevo` · `/trabajos/{WorkId}/editar` | `WorkSubmission.razor` | Trabajo | **Estático** + POST | SUP-10006 · CU-10005 | Texto enviado carácter por carácter (`src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L50-L53`); carga el bundle del visor con `?v=` (`src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L93-L95`) |
| `/trabajos/{WorkId}` | `WorkView.razor` | Trabajo | **Estático**; sólo `WorkResolution` interactivo | SUP-10007 · CU-10007 | Negativa única (RN-03) (`src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L25-L30`); `@rendermode` en la instancia (`src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L145-L167`) |
| `/cuentas` | `AccountsPanel.razor` | Trabajo | **Estático** + POST | SUP-10009 · CU-10004 | Provisoria copiable; diálogo irreversible sin Escape (`src/GeometriaFactory.Web/Components/Pages/AccountsPanel.razor#L28-L32`, `src/GeometriaFactory.Web/Components/Pages/AccountsPanel.razor#L108-L113`, `src/GeometriaFactory.Web/Components/Pages/AccountsPanel.razor#L132-L132`) |
| `/entrega-comision` | `ClassSubmissionList.razor` | Trabajo | **Estático**, sin escritura | SUP-10010 · CU-10008 | Grupos con `<details>`; sin filtros sobre colección vacía, H-13 (`src/GeometriaFactory.Web/Components/Pages/ClassSubmissionList.razor#L29-L30`, `src/GeometriaFactory.Web/Components/Pages/ClassSubmissionList.razor#L43-L43`, `src/GeometriaFactory.Web/Components/Pages/ClassSubmissionList.razor#L123-L123`) |
| `/estado` | `Status.razor` | `MainLayout` | Interactivo | AP-03, fuera de la línea base | Andamiaje de la etapa `a` (`src/GeometriaFactory.Web/Components/Pages/Status.razor#L1-L17`) |
| `/no-encontrado` | `NotFoundPage.razor` → `NotFoundSurface.razor` | Acceso | Interactivo | Propuesta declarada | `src/GeometriaFactory.Web/Components/Pages/NotFoundPage.razor#L1-L2`, `src/GeometriaFactory.Web/Components/Pages/NotFoundSurface.razor#L1-L13` |

Conteo: 15 directivas `@page` en 14 archivos (`WorkSubmission` declara dos). `CredentialRequirement.razor` vive en `Pages/` pero **no es ruta** (`src/GeometriaFactory.Web/Components/Pages/CredentialRequirement.razor#L5-L7`).

### §2.2 Interactividad por página

| Hecho | Fuente |
| --- | --- |
| La interactividad es por página y no global: ni `<Routes />` ni `<HeadOutlet />` llevan modo | `src/GeometriaFactory.Web/App.razor#L3-L14`, `src/GeometriaFactory.Web/App.razor#L59-L65` |
| La credencial ya no vive en el circuito sino en el almacén del servidor, indexada por la marca (→ 08) | `src/GeometriaFactory.Web/App.razor#L16-L20` |
| El prerrenderizado queda encendido porque la etapa `b` lee el `<h1>` por HTTP | `src/GeometriaFactory.Web/App.razor#L22-L26` |
| Ocho de las catorce pantallas se dibujan en render estático de servidor («apartamiento declarado»): siete envían por POST de verdad (registro, ingreso, cambio obligado, panel del alumno, envío, vista y panel de cuentas) y la entrega de la comisión no escribe nada (sus filtros son `GET`); las seis restantes declaran `@rendermode InteractiveServer` | `src/GeometriaFactory.Web/Components/Pages/SignIn.razor#L19-L25`, `src/GeometriaFactory.Web/Components/Pages/AccountRegistration.razor#L15-L30`, `src/GeometriaFactory.Web/Components/Pages/AccountsPanel.razor#L28-L32`, `src/GeometriaFactory.Web/Components/Pages/ClassSubmissionList.razor#L29-L31` |
| El circuito tarda: sin WebSocket en el anfitrión (sólo `ServerSentEvents` y `LongPolling`); la página carga a 0,9 s y el botón responde a 6,4 s (medido 2026-09-02) → `blazor.web.js` se precarga con prioridad alta | `src/GeometriaFactory.Web/App.razor#L33-L42` |

`FocusOnNavigate` lleva el foco al `h1` al navegar (`src/GeometriaFactory.Web/Routes.razor#L28-L28`).

---

## §3 Layouts y componentes

### §3.1 Shells

| Archivo | Rol | Fuente |
| --- | --- | --- |
| `Components/Layout/AccessShell.razor` | Enlace de salto, sello de versión (segunda ubicación obligatoria) y superposición de reconexión | `src/GeometriaFactory.Web/Components/Layout/AccessShell.razor#L13-L26` |
| `Components/Layout/WorkShell.razor` | Navegación por papel con `aria-current="page"`, sello, indicador permanente del servicio de datos, superposición | `src/GeometriaFactory.Web/Components/Layout/WorkShell.razor#L35-L128` |
| `Components/Layout/MainLayout.razor` | Layout mínimo de `/estado` | `src/GeometriaFactory.Web/Components/Layout/MainLayout.razor#L1-L11` |

Destinos de navegación del shell de trabajo (`src/GeometriaFactory.Web/Components/Layout/WorkShell.razor#L161-L175`):

| Papel | Destinos |
| --- | --- |
| Alumno | Mis trabajos (`/mis-trabajos`) · Trabajo nuevo (`/trabajo-nuevo`, dibuja) · Mi contraseña (`/mi-contrasena?papel=alumno`) |
| Administrador | Entrega de la comisión · Cuentas · Mi contraseña (`?papel=administrador`) |

Sin sesión, el papel se deduce de la ruta o de `papel=administrador` en la consulta, igual que la maqueta (`src/GeometriaFactory.Web/Components/Layout/WorkShell.razor#L217-L229`).

Indicador del servicio (H-06): se dibuja **también cuando todo anda** («El laboratorio está en línea · comprobado a las HH:mm:ss»); el aviso de caída cambia según el papel (al docente le dice que actualice la dirección pública en el secreto de publicación; al alumno, que avise al docente) (`src/GeometriaFactory.Web/Components/Layout/WorkShell.razor#L80-L121`).

### §3.2 Componentes compartidos y de trabajo

| Archivo | Rol | Fuente |
| --- | --- | --- |
| `Shared/DegradedStateOverlay.razor` | SUP-10011 · CU-10010: `#components-reconnect-modal` con un `span` por tramo (reintentando, agotado) | `src/GeometriaFactory.Web/Components/Shared/DegradedStateOverlay.razor#L54-L63` |
| `Shared/VersionSeal.razor` | CMP-09: «Versión no identificada» si es indeterminada; distintivo «preliminar» | `src/GeometriaFactory.Web/Components/Shared/VersionSeal.razor#L20-L33` |
| `Shared/Icon.razor` | Catálogo portado de la constante `ICONOS` de la maqueta; `currentColor`; tamaños `gf-icon--16/20/24`; 15 claves en el diccionario | `src/GeometriaFactory.Web/Components/Shared/Icon.razor#L1-L45` |
| `Shared/StagePlaceholder.razor` | Aviso de pantalla en construcción | `src/GeometriaFactory.Web/Components/Shared/StagePlaceholder.razor#L1-L19` |
| `Shared/AyudaDeCampo.razor` | **Nuevo (EXP-0003 T-11).** Dibuja la capa `pista` de una fila del catálogo del punto de uso; resuelve `web/<id>` al `id` del elemento y **rechaza** otra forma; sin enlace a la ayuda larga (H-08) | `src/GeometriaFactory.Web/Components/Shared/AyudaDeCampo.razor#L1-L44` |
| `Pages/CredentialRequirement.razor` | **Nuevo (EXP-0003 T-10).** Fuente única del requisito de contraseña nueva, que antes estaba copiado en cuatro pantallas; id `credential-requirement` | `src/GeometriaFactory.Web/Components/Pages/CredentialRequirement.razor#L1-L13` |
| `Shared/HintsPanel.razor` | **Nuevo (EXP-0002).** Pistas de una advertencia; ver 09 §4.1 | `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L1-L84` |
| `Shared/ConceptPanel.razor` | **Nuevo (ADR-14013).** «Preguntá un concepto»; ver 09 §4.2 | `src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L1-L135` |
| `Work/JsonTree.razor` | Árbol del texto; raíz nula contemplada; abre dos niveles (`OpenDepth = 2`); el mismo componente en envío y vista | `src/GeometriaFactory.Web/Components/Work/JsonTree.razor#L26-L77`, `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L513-L524` |
| `Work/WorkResolution.razor` | SUP-10008 · CU-10009: Aprobar, Rechazar (no destructivo) y Retirar; diálogo modal de confirmación; sin `@page` | `src/GeometriaFactory.Web/Components/Work/WorkResolution.razor#L9-L38`, `src/GeometriaFactory.Web/Components/Work/WorkResolution.razor#L106-L120`, `src/GeometriaFactory.Web/Components/Work/WorkResolution.razor#L191-L191` |
| `_Imports.razor` | Usings comunes | `src/GeometriaFactory.Web/_Imports.razor#L1-L16` |

Pantallas que usan `CredentialRequirement` con `aria-describedby="credential-requirement"`: aprovisionamiento, primera credencial, cambio obligado y cambio voluntario (`src/GeometriaFactory.Web/Components/Pages/InitialProvisioning.razor#L97-L100`, `src/GeometriaFactory.Web/Components/Pages/OwnCredentialSetup.razor#L28-L29`, `src/GeometriaFactory.Web/Components/Pages/OwnCredentialForcedChange.razor#L161-L162`, `src/GeometriaFactory.Web/Components/Pages/OwnCredentialChange.razor#L102-L105`).

---

## §4 Capa de IA en la pantalla

Todo detrás de dos banderas de la Web, **apagadas por omisión**; el motor que redacta pistas y respuestas es del servicio de datos (→ 20).

| Bandera | Valor por omisión | Qué enciende | Fuente |
| --- | --- | --- | --- |
| `AI:HintsEnabled` | `false` | «Ver pistas» en envío y vista | `src/GeometriaFactory.Web/appsettings.json#L4-L9`, `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L639-L643` |
| `AI:ConceptsEnabled` | `false` | «Preguntá un concepto»; hay que encenderlo en la Web **y** en el servicio | `src/GeometriaFactory.Web/appsettings.json#L5-L9`, `src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L116-L119` |

### §4.1 Pistas de una advertencia (`HintsPanel`)

| Regla (mesa UX 2026-11-03) | Cómo está | Fuente |
| --- | --- | --- |
| G3 · la advertencia completa queda **arriba** de las pistas, también si no llegan | La dibuja la pantalla, no el panel | `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L7-L8`, `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L141-L167` |
| G4 · rótulo único por tarjeta | «Pista redactada por IA: puede no ser exacta» (origen `Model`) o «Pista general del laboratorio»; cada nivel lo repite en texto accesible con «Pista n de 3» | `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L21-L33`, `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L52-L56` |
| G5 · foco a la pista nueva y espera anunciada | `autofocus` en el último nivel; región viva `role="status"` presente antes del envío; espera «Buscando una pista…» | `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L15-L17`, `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L58-L59`, `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L281-L288` |
| G6 · línea fija de acción | «Usá la pista para revisar tu programa…» + enlace «Cargar una versión nueva» | `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L35-L37`, `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L61-L62` |
| Divulgación progresiva (D-NIVEL3) | Nivel 1 al pedir, 2 con «Otra pista», 3 sólo con «Ver la última pista»; lo no pedido no está en el marcado; texto codificado | `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L141-L144`, `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L79-L79` |
| Caída | Banda «No pudimos traer pistas…», sin `role="alert"` para no leerla dos veces; «Probar de nuevo» con el mismo pedido (F5) | `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L39-L46`, `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L187-L191` |

Las dos superficies que la alojan:

| Superficie | Cómo pide | Quién | Fuente |
| --- | --- | --- | --- |
| Envío (SUP-10006) | Formulario `work-hints` que lleva el texto recién enviado; el servicio lo reinterpreta y no guarda nada; la vista de pistas **reemplaza** al resultado | Alumno con sesión, no administrador | `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L260-L291`, `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L645-L655` |
| Vista (SUP-10007) | Un solo formulario sin el texto: lo toma del trabajo guardado, no reenvía ni duplica (G2); pistas **dentro** de la advertencia | Sólo quien escribió el trabajo (O14) | `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L223-L280`, `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L598-L603` |

### §4.2 «Preguntá un concepto» (`ConceptPanel`)

| Aspecto | Detalle | Fuente |
| --- | --- | --- |
| Límite | Ayuda a entender y a encontrar; nunca el valor, la fórmula, el JSON ni el método | `src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L6-L11` |
| Visible | Bandera encendida **y** sesión abierta; apagado no dibuja nada ni pide | `src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L116-L119` |
| Formulario | POST de página entera `concept-ask`, `maxlength=300`, espera «Buscando en la ayuda…» | `src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L19-L27` |
| Formas de respuesta | Compuesta parte por parte (juicio R1); negativa útil con ficha plegable en `<details>` (H2); desglose, nota, origen «Redactado por IA sobre la ficha» o «Ficha de la ayuda de conceptos» | `src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L29-L94` |
| Chip de destino | `<a class="gf-concept__chip" href=… data-gf-destination=…>` | `src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L95-L98` |
| Ubicación | Envío: fuera del formulario de envío (`WorkId=null`); Vista: al lado de las pistas | `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L557-L560`, `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L314-L316` |
| `/estado` | Muestra la IA del asistente (`AssistantAi` de la salud) y si el asistente está encendido en esta pantalla, nombrando la variable y nunca la dirección (REQ-IA-29) | `src/GeometriaFactory.Web/Components/Pages/Status.razor#L51-L58` |

### §4.3 Destinos con acción (EXP-0005)

El chip del asistente no sólo lleva a una pantalla: la abre **haciendo** algo (→ 17 para el expediente).

| Parámetro | Pantalla | Efecto | Fuente |
| --- | --- | --- | --- |
| `?ejemplo=1` (D-2) | Envío | «Ver un ejemplo» desplegado y con foco en su rótulo; otro valor no abre nada | `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L434-L437`, `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L630-L635` |
| `?pistas=1` (D-3) | Vista | Abre el nivel 1 de la **primera** advertencia, como si se hubiera tocado su «Ver pistas»; sin advertencias, con pistas apagadas o para el docente, la página queda igual; el formulario manda | `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L620-L660` |

---

## §5 Cliente hacia el servicio de datos

| Elemento | Qué fija | Fuente |
| --- | --- | --- |
| `DataServiceClient` | **Única** salida del front al servicio; los mensajes nunca llevan la dirección del servicio (RA-03); las fallas de transporte se convierten en el error de servicio no disponible | `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L20-L27` |
| Prefijo `v1/` | En toda ruta del contrato salvo `salud`; la versión la conoce el cliente, no la configuración | `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L29-L49` |
| Plazo común | 10 s, mayor que el tope de pistas del servicio (`AI:TimeoutSeconds`, 8 s) para que el servicio corte primero y devuelva la plantilla | `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L90-L103` |
| Cliente de pistas | Cliente con nombre `GeometriaFactory.Web.Hints`, plazo propio de 10 s; lo usan pistas y conceptos | `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L124-L135` |
| Texto de indisponibilidad | «El laboratorio está en pie, pero no está pudiendo llegar a tus datos en este momento.» | `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L118-L122` |
| `DataServiceOutcome<TValue>` | Valor o `ErrorResponse`; la falla no viaja como excepción | `src/GeometriaFactory.Web/Integration/DataServiceOutcome.cs#L19-L36` |
| `BrowserOriginForwardingHandler` | Agrega `X-Forwarded-For` con el origen del navegador (→ 08) | `src/GeometriaFactory.Web/Integration/BrowserOriginForwardingHandler.cs#L15-L35` |
| `SecurityHeaders` (Web) | `UseSecurityHeaders` del front (→ 08) | `src/GeometriaFactory.Web/Integration/SecurityHeaders.cs#L22-L27` |

Operaciones y quién las llama:

| Grupo | Método (línea) | Llamado desde |
| --- | --- | --- |
| Salud y provisión | `GetServiceHealthAsync` (158), `GetLaboratoryProvisioningAsync` (189), `ConfigureAdministratorAsync` (199) | `Status`, `DataServiceReachability`; sonda de provisión (→ 08); `InitialProvisioning` |
| Sesión y credencial | `ExchangeCredentialsAsync` (206), `ChangeOwnPasswordAsync` (224) | `SignIn`; `OwnCredentialChange`, `OwnCredentialForcedChange` |
| Cuentas | `RegisterAccountAsync` (253), `ListAccountsAsync` (265), `ChangeAccountStatusAsync` (277), `DeleteAccountAsync` (296), `ResetAccountPasswordAsync` (319) | `AccountRegistration`; `AccountsPanel` |
| Trabajos | `InterpretWorkAsync` (349), `SubmitWorkAsync` (397), `ResubmitWorkAsync` (410), `DeleteWorkAsync` (425), `ResolveWorkAsync` (450), `ListWorksAsync` (473), `GetWorkAsync` (493) | `WorkSubmission`, `StudentWorkPanel`, `WorkResolution`, `ClassSubmissionList`, `WorkView` |
| Capa de IA | `ExplainObservationsAsync` (367), `AskConceptAsync` (384) | `WorkSubmission` y `WorkView`; `ConceptPanel` |

Fuentes de la tabla: `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L158-L510`, `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L904-L904`, `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L700-L700`, `src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L131-L131`. Las rutas HTTP que consumen están en → 06.

---

## §6 Composición del front y configuración

Lo que `Program.cs` hace para las pantallas (el composition root como arquitectura → 04; los guardianes → 08):

| Paso | Fuente |
| --- | --- |
| Observaciones del arranque como proveedor de log; se cierran al empezar a atender | `src/GeometriaFactory.Web/Program.cs#L16-L17`, `src/GeometriaFactory.Web/Program.cs#L231-L234` |
| `AddRazorComponents().AddInteractiveServerComponents()` | `src/GeometriaFactory.Web/Program.cs#L19-L20` |
| `VersionIdentity` singleton, resuelta una vez (R-14) | `src/GeometriaFactory.Web/Program.cs#L160-L163` |
| `DataServiceReachability` singleton: la lectura es del laboratorio, no de la sesión | `src/GeometriaFactory.Web/Program.cs#L165-L171` |
| `ApiBaseUrl` obligatoria por configuración; sin ella no arranca | `src/GeometriaFactory.Web/Program.cs#L202-L206` |
| Cliente tipado `DataServiceClient` y cliente con nombre de pistas, ambos con reenvío de origen | `src/GeometriaFactory.Web/Program.cs#L209-L224` |
| Orden de la tubería: encabezados reenviados → cabeceras → 404 reejecutado → estáticos → enrutamiento → guardián de aprovisionamiento → autenticación/autorización → sesión no restablecible → guardián del panel → formulario viejo → antifalsificación → componentes | `src/GeometriaFactory.Web/Program.cs#L238-L289` |

| Archivo | Contenido |
| --- | --- |
| `src/GeometriaFactory.Web/appsettings.json` | `ApiBaseUrl` de desarrollo (la real llega como secreto en la publicación), bloque `AI` con las dos banderas en `false`, logging (`src/GeometriaFactory.Web/appsettings.json#L1-L17`) |
| `src/GeometriaFactory.Web/appsettings.Development.json` | Kestrel escucha HTTP en el puerto 5090 (`src/GeometriaFactory.Web/appsettings.Development.json#L1-L9`) |
| `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj` | Targets `BuildVisor` (salta con `-p:SkipVisorBuild=true`) y `SealVisorAsset` (doce caracteres del SHA-256 del bundle o `sin-bundle`) (`src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L55-L80`, `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L102-L117`); detalle: ver 04 §5.1 |

---

## §7 Servicios de presentación (no de seguridad)

| Servicio | Qué hace | Fuente |
| --- | --- | --- |
| `DataServiceReachability` | Consulta si el servicio responde y guarda `Lectura(Responde, Momento)` durante una ventana de 15 s | `src/GeometriaFactory.Web/Services/DataServiceReachability.cs#L34-L50`, `src/GeometriaFactory.Web/Services/DataServiceReachability.cs#L96-L96` |
| `DeclaredDateText` | Presenta la fecha declarada sin convertirla (`ToDisplay`, `ToControlValue`) | `src/GeometriaFactory.Web/Services/DeclaredDateText.cs#L21-L66` |
| `StaleFormMiddleware` | Antifalsificación vencida → misma ruta con `?pagina-vieja` en vez del error del marco | `src/GeometriaFactory.Web/Services/StaleFormMiddleware.cs#L35-L35` |
| `StartupObservations` (+ proveedor) | Avisos ≥ Warning del arranque; declarados con `Motivo` contra novedades `SinDeclarar`; se exhiben en `/estado` | `src/GeometriaFactory.Web/Services/StartupObservations.cs#L47-L47`, `src/GeometriaFactory.Web/Services/StartupObservations.cs#L100-L147`, `src/GeometriaFactory.Web/Services/StartupObservations.cs#L162-L179` |
| `VersionIdentity` | Contrato del sello desde `AssemblyInformationalVersion`; `0.0.0` = sin identidad | `src/GeometriaFactory.Web/Services/VersionIdentity.cs#L20-L56` |

`Session*`, `PanelSessionGateMiddleware`, `PendingCredentialChangeStore`, `UnrestorableSessionMiddleware`, `DataProtectionState`, `ProvisioningGateMiddleware` y `ProvisioningStateProbe` → 08.

---

## §8 `wwwroot`: sistema visual e interacción

| Archivo | Líneas | Contenido |
| --- | --- | --- |
| `wwwroot/css/app.css` | 1289 | Hoja única portada de la maqueta: ningún literal de color fuera de `:root` (`src/GeometriaFactory.Web/wwwroot/css/app.css#L30-L41`); movimiento reducido (`src/GeometriaFactory.Web/wwwroot/css/app.css#L167-L167`); foco de 2 px (`src/GeometriaFactory.Web/wwwroot/css/app.css#L198-L198`); aviso de indisponibilidad y cartel de reconexión que enciende el marco (`src/GeometriaFactory.Web/wwwroot/css/app.css#L560-L609`); escena ≈4:3 y casillas de movimiento (`src/GeometriaFactory.Web/wwwroot/css/app.css#L641-L671`); árbol y observaciones (`src/GeometriaFactory.Web/wwwroot/css/app.css#L699-L759`); **nuevo** bloque `.gf-concept*` (`src/GeometriaFactory.Web/wwwroot/css/app.css#L1254-L1289`). 191 clases `.gf-*` distintas, 147 sin modificador `--` (recuento por expresión regular sobre el archivo) |
| `wwwroot/css/scaffold.css` | 19 | Sólo `/estado` (`src/GeometriaFactory.Web/wwwroot/css/scaffold.css#L1-L19`) |
| `wwwroot/interaction/surface-interaction.js` | 744 | Único guion propio, `defer`, mejora progresiva (`src/GeometriaFactory.Web/App.razor#L44-L58`): copiar, estado en curso, acción inhabilitada hasta coincidir, Escape y foco confinado; además escenas, árbol y movimientos (`src/GeometriaFactory.Web/wwwroot/interaction/surface-interaction.js#L375-L426`, `src/GeometriaFactory.Web/wwwroot/interaction/surface-interaction.js#L658-L713`) |
| `wwwroot/js/README.md` + `.gitkeep` | 6 | Carpeta reservada; el bundle del visor se genera ahí (`src/GeometriaFactory.Web/wwwroot/js/README.md#L1-L6`) |

**Cambio en el guion:** `markPending(form, submitter)` usa el botón que disparó el envío (los «Ver pistas» están fuera del formulario, asociados con `form=`) y escribe el texto en la región viva `role="status"` del formulario de inmediato (`src/GeometriaFactory.Web/wwwroot/interaction/surface-interaction.js#L137-L165`, `src/GeometriaFactory.Web/wwwroot/interaction/surface-interaction.js#L350-L354`). El guion lee 19 atributos `data-gf-*` distintos.

La lista cerrada de atributos y su cuadre en dos direcciones los lleva `scripts/verify-stage-c.sh` C-4, 3.c y 3.d (`scripts/verify-stage-c.sh#L257-L279`, `scripts/verify-stage-c.sh#L320-L337`); la puerta → 11.

---

## §9 Especificación funcional Web

Carpeta `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/`.

| Documento | Versión · estado | Contenido |
| --- | --- | --- |
| `Especificacion-Funcional.md` | 2.0 · Propuesto · 2026-08-16 | Catálogo de CU (§3), matriz NB→CU→RN→US (§4), restricciones transversales RT-01..RT-13 (§6), consumo de la fachada (§7); desde §10 secciones del visor (→ 10) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L1-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L265-L377`) |
| `Definicion-Contrato-De-Fachada.md` | 2.2 · Aprobado | Seis funciones y códigos de condición del visor (→ 10) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L1-L7`) |
| `Glosario-Funcional.md` | 2.0 · Propuesto | → 14 |
| `README.md` | 2.0 · Aprobado | Punto de entrada (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/README.md#L1-L7`) |

Casos de uso: diez sobre un mínimo de ocho; el catálogo los da a todos como «Propuesto» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L50-L66`), pero cada archivo de CU declara **«Aprobado»** en su cabecera (versiones 1.1 a 1.9; p. ej. `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10004-Administrar-Las-Cuentas-De-La-Comision.md#L5-L6`); ver 09 §13.

| CU | Qué hace la persona | Actor | Superficie | Archivo |
| --- | --- | --- | --- | --- |
| CU-10001 | Registrarse sin elegir contraseña | Alumno | SUP-10002 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10001-Registrar-La-Cuenta-De-Alumno.md#L1-L115` |
| CU-10002 | Iniciar y cerrar sesión sin exponer la credencial | Persona con cuenta | SUP-10003 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10002-Iniciar-Y-Cerrar-Sesion-Sin-Exponer-La-Credencial.md#L1-L132` |
| CU-10003 | Primera contraseña, cambio voluntario y obligado | Persona con cuenta | SUP-10004 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10003-Establecer-Y-Cambiar-La-Contrasena-Propia.md#L1-L138` |
| CU-10004 | Habilitar, bloquear, resetear, dar de baja con confirmación escrita | Administrador | SUP-10009, SUP-10001 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10004-Administrar-Las-Cuentas-De-La-Comision.md#L1-L155` |
| CU-10005 | Enviar un trabajo y ver la interpretación | Alumno | SUP-10006 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10005-Enviar-Un-Trabajo-Y-Ver-El-Resultado-De-La-Interpretacion.md#L1-L135` |
| CU-10006 | Listado propio; editar o eliminar sólo en borrador | Alumno | SUP-10005 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10006-Consultar-El-Listado-Propio-Y-Operar-Sobre-El-Borrador.md#L1-L122` |
| CU-10007 | Abrir un trabajo: escena y árbol sincronizados | Alumno dueño / Administrador | SUP-10007 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10007-Abrir-Un-Trabajo-Y-Explorarlo-En-Escena-Y-Arbol.md#L1-L149` |
| CU-10008 | Recorrer la entrega sin borradores | Administrador | SUP-10010 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10008-Recorrer-La-Entrega-De-La-Comision.md#L1-L122` |
| CU-10009 | Resolver con comentario opcional y retirar | Administrador | SUP-10008 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10009-Resolver-Un-Trabajo-Con-Comentario-Opcional.md#L1-L130` |
| CU-10010 | Estado degradado y reconexión | Cualquiera | SUP-10011 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10010-Sostener-La-Aplicacion-En-Estado-Degradado-Y-Reconexion.md#L1-L133` |

Restricciones transversales de la pieza pública (trece) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L207-L227`):

| Grupo | RT |
| --- | --- |
| Frontera con el servicio | RT-01 todo sale del servidor de la pieza · RT-03 ningún mensaje con direcciones ni trazas · RT-06 sin estado propio ni caché · RT-07 degradado explícito, vacío ≠ fallo por tipo |
| Sesión y papel (→ 08) | RT-02 credencial nunca en el navegador · RT-09 rutas del panel por papel · RT-12 cambio pendiente sólo llega a su cambio |
| Visor (→ 10) | RT-04 seis funciones de la fachada · RT-05 `destruir` obligatorio · RT-10 sin tráfico de circuito al interactuar · RT-11 sin 3D sigue el resto · RT-13 dos movimientos gobernados por el anfitrión |
| Texto | RT-08 el texto viaja carácter por carácter |

Consumo de la fachada por CU: sólo CU-10005 (previsualización) y CU-10007 (vista) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L229-L245`).

---

## §10 Experiencia de uso (`03-UX-UI-DX/`)

Carpeta `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/`. `Glosario-UX.md` (2.1 · Propuesto) → 14; `Guia-Onboarding-Developer.md` → 12.

### §10.1 Documentos rectores

| Documento | Versión · fecha | Qué fija |
| --- | --- | --- |
| `README.md` | 2.0 · 2026-08-16 | Variante aplicada, orden de lectura, once superficies y su recorte, artefactos omitidos (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/README.md#L30-L168`) |
| `Experiencia-De-Uso.md` | 1.5 · 2026-10-27 | Audiencia (§1), principios (§2), flujos A–F y los dos shells (§3), estados (§4), accesibilidad (§5), performance percibida (§7), errores (§8) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Experiencia-De-Uso.md#L55-L481`) |
| `Linea-Base-Visual.md` | 1.7 · Aprobado · 2026-08-11 | 11 `SUP`, 73 `CMP`, 74 `EST`, 24 `NAV`; «se cita, no se reinterpreta» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Linea-Base-Visual.md#L29-L43`); tabla de superficies (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Linea-Base-Visual.md#L45-L60`) |
| `Contrato-Datos-Maqueta.md` | 1.4 · Aprobado | Campos `DM-XX`, formato de presentación, invariantes que el sistema no puede contradecir (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Contrato-Datos-Maqueta.md#L40-L121`) |
| `Representacion-Fila-De-Trabajo.md` | 1.0 | Fila de trabajo y variante angosta (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Representacion-Fila-De-Trabajo.md#L1-L120`) |
| `Representacion-Lista-De-Observaciones.md` | 1.0 | Lista de observaciones (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Representacion-Lista-De-Observaciones.md#L1-L136`) |
| `Representacion-Sello-De-Version.md` | 1.0 | Sello CMP-09; datos que consume §4 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Representacion-Sello-De-Version.md#L104-L125`) |
| `DX-Developer-Experience.md`, `DX-Error-Messages.md` | 1.2 / 1.1 | DX y catálogo de condiciones de la fachada del visor (→ 10) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/DX-Developer-Experience.md#L1-L7`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/DX-Error-Messages.md#L1-L7`) |
| `Bitacora-Validacion-Maqueta.md` | 1.5 · Aprobado | ver 09 §11.2 |

Ayuda de usuario: la v1.5 admite ayuda sobre cómo usar el servicio con el límite «la ayuda no entrega el JSON ni las clases resueltas» (Web ADR-10010, → 15) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Experiencia-De-Uso.md#L100-L100`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Experiencia-De-Uso.md#L492-L492`).

### §10.2 Wireframes

Estructura común §1–§9: pantalla, layout, componentes, interacciones, estados, versión angosta, notas, trazabilidad, control de cambios (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Wireframes-Vista-De-Trabajo.md#L29-L195`).

| Wireframe | Versión | Superficie |
| --- | --- | --- |
| `Wireframes-Aprovisionamiento-Inicial.md` | 1.0 | SUP-10001 |
| `Wireframes-Registro-De-Cuenta.md` | 1.3 | SUP-10002 |
| `Wireframes-Ingreso.md` | 1.5 | SUP-10003 |
| `Wireframes-Credencial-Propia.md` | 1.6 | SUP-10004 |
| `Wireframes-Panel-De-Trabajos-Del-Alumno.md` | 1.1 | SUP-10005 |
| `Wireframes-Envio-De-Trabajo.md` | **1.3 · 2026-11-02** | SUP-10006 |
| `Wireframes-Vista-De-Trabajo.md` | 1.2 | SUP-10007 |
| `Wireframes-Resolucion-Del-Trabajo.md` | 1.0 | SUP-10008 |
| `Wireframes-Panel-De-Cuentas.md` | 1.8 | SUP-10009 |
| `Wireframes-Listado-De-La-Comision.md` | 1.1 | SUP-10010 |
| `Wireframes-Estado-Degradado-Y-Reconexion.md` | 1.2 | SUP-10011 |

El envío 1.3 suma a §4 «Ver pistas» y «Otra pista / Ver la última pista» detrás de `AI:HintsEnabled`; con la bandera apagada esas filas no existen (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Wireframes-Envio-De-Trabajo.md#L125-L130`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Wireframes-Envio-De-Trabajo.md#L200-L200`).

### §10.3 Ayuda y mensajes en el código

| Situación | Dónde | Fuente |
| --- | --- | --- |
| Vocabulario de claves que el laboratorio lee y «Ver un ejemplo» con el cubo del intake (6 caras de 3, área 54, volumen 27; corrección H-05) | Envío | `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L410-L449` |
| Requisito de contraseña, fuente única | Cuatro pantallas | `src/GeometriaFactory.Web/Components/Pages/CredentialRequirement.razor#L13-L13` |
| Dominio de correo no admitido: mensaje propio y `aria-describedby` sólo cuando hay error | Registro | `src/GeometriaFactory.Web/Components/Pages/AccountRegistration.razor#L85-L85`, `src/GeometriaFactory.Web/Components/Pages/AccountRegistration.razor#L131-L134` |
| «No salió ninguna observación» vs «no se pudo derivar» (banda de no comparados) | Vista | `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L292-L311` |
| Explicación de advertencia y de error, con figura y campo; ninguna genérica (RN-02009) | Envío y vista | `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L74-L78`, `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L605-L617` |
| Credencial inválida, confirmaciones y sesión no restablecible | Ingreso | `src/GeometriaFactory.Web/Components/Pages/SignIn.razor#L61-L98` |
| Trabajo ajeno o inexistente (neutro, RN-03) | Panel del alumno, vista | `src/GeometriaFactory.Web/Components/Pages/StudentWorkPanel.razor#L115-L115`, `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L25-L30` |
| Identificador interno fuera de la pantalla (H-06) | Envío | `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L294-L298` |
| Servicio de datos no alcanzable: texto único de la maqueta, sin dirección interna; aviso distinto para docente y alumno | Todas (cliente) · shell de trabajo | `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L118-L122`, `src/GeometriaFactory.Web/Components/Layout/WorkShell.razor#L95-L110` |
| Ayuda de las casillas de movimiento en texto no visible (`gf-sr-only`), no en `title` | Vista | `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L389-L399` |
| Taxonomía, tono y lo que ningún mensaje contiene | Documento | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Experiencia-De-Uso.md#L412-L449` |

---

## §11 Maquetas HTML

### §11.1 Archivos

Carpeta `SDD/Maquetas/GeometriaFactory-Web/` (validación visual, no producto).

| Archivo | Superficie | Nota |
| --- | --- | --- |
| `index.html` | Entrada | `SDD/Maquetas/GeometriaFactory-Web/index.html#L1-L114` |
| `Aprovisionamiento-Inicial.html` · `Registro-De-Cuenta.html` · `Ingreso.html` · `Credencial-Propia.html` | SUP-10001..10004 | Shell de acceso |
| `Panel-De-Trabajos-Del-Alumno.html` | SUP-10005 | |
| `Envio-De-Trabajo.html` | SUP-10006 | **Nuevo bloque de pistas** (estados `pistas-ia`, `pistas-laboratorio`, `buscando-pista`, `pistas-no-disponibles`) (`SDD/Maquetas/GeometriaFactory-Web/Envio-De-Trabajo.html#L67-L110`) |
| `Vista-De-Trabajo.html` | SUP-10007 | **Nuevo bloque de pistas** dentro de la advertencia (`SDD/Maquetas/GeometriaFactory-Web/Vista-De-Trabajo.html#L93-L136`) |
| `Resolucion-Del-Trabajo.html` | SUP-10008 | Aislada como instrumento; en el producto está alojada en la vista |
| `Panel-De-Cuentas.html` · `Listado-De-La-Comision.html` | SUP-10009 · SUP-10010 | |
| `Estado-Degradado-Y-Reconexion.html` | SUP-10011 | Superposición |
| `assets/js/Maqueta.js` | Barra de validación, `ICONOS`; **suma** los rótulos de los cuatro estados de pistas | `SDD/Maquetas/GeometriaFactory-Web/assets/js/Maqueta.js#L308-L311` |
| `assets/js/Datos-Maqueta.js` · `assets/js/Visor-Tridimensional.js` · `assets/css/Estilos-Maqueta.css` | Datos (`Contrato-Datos-Maqueta.md`), visor, estilo | 795 · 777 · 1124 líneas |
| `README.md` | Cómo se abre, barra de validación, navegación, datos, área de dibujo, panel del contrato de fachada (§6.b), accesibilidad, RA (§9) | `SDD/Maquetas/GeometriaFactory-Web/README.md#L13-L458` |

### §11.2 Bitácora de validación

`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Bitacora-Validacion-Maqueta.md` (1.5 · Aprobado):

| Iteración | Cambio | Fuente |
| --- | --- | --- |
| 1 | La resolución se aloja en la vista del trabajo | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Bitacora-Validacion-Maqueta.md#L36-L46` |
| 2 | Nace el panel del contrato de fachada | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Bitacora-Validacion-Maqueta.md#L47-L56` |
| 3 | Absorción del visor real | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Bitacora-Validacion-Maqueta.md#L57-L66` |
| 4 | Los dos movimientos automáticos | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Bitacora-Validacion-Maqueta.md#L67-L76` |

**Aprobación:** el Product Owner aprobó la maqueta explícitamente el 2026-08-09, al cierre de la iteración 4 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Bitacora-Validacion-Maqueta.md#L103-L107`). Después: §2.b dos rondas posteriores, §4 hallazgos, §5 sin resolver, §5.b ronda de la auditoría (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Bitacora-Validacion-Maqueta.md#L77-L149`).

---

## §12 Cambios desde la 4.0 (5f07b12 → 9cc8e3a)

21 archivos del dominio, ningún borrado.

| Tema | Archivos | Ver |
| --- | --- | --- |
| Pistas en envío y vista (EXP-0002, mesa UX 2026-11-03) | `HintsPanel.razor` (nuevo), `WorkSubmission.razor`, `WorkView.razor`, `DataServiceClient.cs`, `Program.cs`, `appsettings.json`, `surface-interaction.js`, maquetas de envío y vista, `Maqueta.js`, wireframe de envío 1.3 | ver 09 §4.1, §10.2, §11.1 |
| Asistente de conceptos (ADR-14013, EXP-0004) | `ConceptPanel.razor` (nuevo), `Status.razor`, `app.css`, `DataServiceClient.cs`, `appsettings.json` | ver 09 §4.2 |
| Destinos con acción del chip (EXP-0005 D-2/D-3) | `WorkSubmission.razor`, `WorkView.razor` | ver 09 §4.3 |
| Ayuda de campo de fuente única (EXP-0003 T-9..T-11) | `AyudaDeCampo.razor`, `CredentialRequirement.razor` (nuevos), cuatro pantallas de contraseña, `AccountRegistration.razor` | ver 09 §3.2, §10.3 |

---

## §13 Divergencias y no verificable

| Tipo | Hallazgo | Citas |
| --- | --- | --- |
| Obsoleto | `App.razor` dice que `Ingreso` es la **única** superficie no interactiva y que «las demás siguen declarando `InteractiveServer`»; en 9cc8e3a otras siete pantallas son estáticas y lo declaran como apartamiento | `src/GeometriaFactory.Web/App.razor#L11-L14`; `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L50-L52`; `src/GeometriaFactory.Web/Components/Pages/AccountsPanel.razor#L28-L29` |
| Obsoleto | `SignIn.razor` repite «la única superficie que no es interactiva» | `src/GeometriaFactory.Web/Components/Pages/SignIn.razor#L19-L19` |
| Obsoleto | `Status.razor` dice que `App.razor` declara el modo una vez para toda la aplicación, pero la propia página lo declara en la línea 2 y `App.razor` es por página | `src/GeometriaFactory.Web/Components/Pages/Status.razor#L1-L5`; `src/GeometriaFactory.Web/App.razor#L3-L14` |
| Obsoleto | `App.razor` dice que los atributos del guion «son nueve»; la lista autorizada de C-4 tiene treinta | `src/GeometriaFactory.Web/App.razor#L51-L54`; `scripts/verify-stage-c.sh#L257-L279` |
| Obsoleto | Cabecera del envío: «la previsualización sigue sin dibujarse» (etapa `g`); la pantalla carga el bundle y tiene «Previsualizar», escena y árbol | `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L68-L72`; `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L93-L95`; `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L534-L543` |
| Obsoleto | Cabecera de la vista: «la escena y el árbol siguen sin dibujar»; la vista carga el bundle y tiene casillas de movimiento | `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L17-L20`; `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L71-L73`; `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L389-L399` |
| Obsoleto | Las cabeceras de las pantallas citan wireframes en `SDD/Docs/Proyectos/GeometriaFactory-Web/…`, carpeta que no existe en 9cc8e3a (11 menciones; hoy `SDD/Docs/Unidades-Entrega/…`) | `src/GeometriaFactory.Web/Components/Pages/AccountRegistration.razor#L7-L7`; `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L13-L13` |
| Contradicción | `DataServiceClient.ExplainObservationsAsync` dice «sólo la llama la pantalla de envío»; también la llama la vista del trabajo | `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L360-L366`; `src/GeometriaFactory.Web/Components/Pages/WorkView.razor#L700-L700` |
| Divergencia | Wireframe de envío 1.3: rótulos «Pista automática» / «Pista de plantilla»; código y maqueta: «Pista redactada por IA: puede no ser exacta» / «Pista general del laboratorio» (G4, D-2) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Wireframes-Envio-De-Trabajo.md#L125-L125`; `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L52-L56` |
| Divergencia | Maquetas: la banda «No pudimos traer pistas» lleva `role="alert"`; el código la deja sin rol a propósito para que no se lea dos veces | `SDD/Maquetas/GeometriaFactory-Web/Envio-De-Trabajo.html#L103-L103`; `SDD/Maquetas/GeometriaFactory-Web/Vista-De-Trabajo.html#L129-L129`; `src/GeometriaFactory.Web/Components/Shared/HintsPanel.razor#L41-L46` |
| Contradicción | RT-02 dice que la credencial vive en el estado del circuito; `App.razor` dice que vive en el almacén del servidor indexada por la marca (→ 08) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L216-L216`; `src/GeometriaFactory.Web/App.razor#L16-L20` |
| Contradicción | `Linea-Base-Visual.md` dice que los identificadores «son de dos dígitos», pero su tabla usa cinco (`SUP-10001`); el código cita la forma corta (`SUP-02`, `CU-01`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Linea-Base-Visual.md#L39-L39`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Linea-Base-Visual.md#L51-L51`; `src/GeometriaFactory.Web/Components/Pages/AccountRegistration.razor#L5-L5` |
| Hueco | «Ver pistas» en la vista y «Preguntá un concepto» no figuran en `Wireframes-Vista-De-Trabajo.md`, la línea base, la especificación funcional, el README de maquetas ni la bitácora (cero menciones de «pista»); el asistente de conceptos no tiene maqueta | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Wireframes-Vista-De-Trabajo.md#L106-L123`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Bitacora-Validacion-Maqueta.md#L150-L159`; `src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L13-L17` |
| Divergencia | El marcado declara seis atributos `data-gf-*` nuevos (`concept`, `card`, `form`, `intent`, `destination` en `ConceptPanel`; `assistant-ai` en `Status`) que no están en la lista `AUTORIZADOS` de C-4 (treinta) ni en ningún documento del repo; el control 3.d exige que todo atributo del marcado `.razor` esté en la lista. 3.d es un `grep` + `comm` sobre el árbol: reproducido sin ejecutar la puerta, sobran exactamente esos seis, así que 3.d fallaría. La puerta entera **no se ejecutó** (sus pasos 3.a–3.c piden la Web levantada) (→ 11) | `src/GeometriaFactory.Web/Components/Shared/ConceptPanel.razor#L15-L15`; `src/GeometriaFactory.Web/Components/Pages/Status.razor#L55-L55`; `scripts/verify-stage-c.sh#L272-L279`; `scripts/verify-stage-c.sh#L330-L337` |
| Otro | `Icon.razor` dice portar trece iconos (nueve + cuatro); el diccionario trae quince (`Open`, `Edit` además) | `src/GeometriaFactory.Web/Components/Shared/Icon.razor#L1-L5`; `src/GeometriaFactory.Web/Components/Shared/Icon.razor#L22-L45` |
| Otro | `Especificacion-Funcional.md` mezcla Web y Visor y repite numeración: dentro de §3 hay tres «§3.1» y tres «§3.2» (Web, criterio de recorte, numeración, y lo mismo para el Visor), y §13 trae subsecciones «§5.1–§5.3» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L48-L117`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L297-L318` |
| Divergencia | El catálogo de la especificación funcional da los diez CU como «Propuesto»; los diez archivos de CU declaran «Aprobado» en su cabecera | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L54-L63`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10001-Registrar-La-Cuenta-De-Alumno.md#L5-L6`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/CU-10010-Sostener-La-Aplicacion-En-Estado-Degradado-Y-Reconexion.md#L5-L6` |
| Otro | La cabecera de `Bitacora-Validacion-Maqueta.md` dice versión 1.5 con fecha 2026-08-10; su control de cambios fecha la 1.5 el 2026-08-29 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Bitacora-Validacion-Maqueta.md#L5-L7`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/Bitacora-Validacion-Maqueta.md#L159-L159` |
| No verificado | «Ver un ejemplo» muestra un JSON completo del cubo del intake. Web ADR-10010 prohíbe entregar «el JSON ni las clases resueltas» pero admite «ejemplos que no coincidan con un trabajo práctico vigente»; si el cubo coincide con un trabajo práctico vigente no se puede decidir desde este dominio | `src/GeometriaFactory.Web/Components/Pages/WorkSubmission.razor#L436-L449`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Adrs/ADR-10010-La-Ayuda-De-Usuario-Acompana-Sin-Resolver-El-Trabajo.md#L26-L26` |
| No verificado | Los tiempos del circuito (0,9 s / 6,4 s) son una medición del 2026-09-02 citada en comentarios; no se repitió | `src/GeometriaFactory.Web/App.razor#L36-L37` |

---

## §14 Fuentes

- `src/GeometriaFactory.Web/**`
- `SDD/Maquetas/GeometriaFactory-Web/**`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/_legacy/**` (no se indexa; → 17)
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Casos-De-Uso/_legacy/**` (no se indexa; → 17)
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/_legacy/**` (no se indexa; → 17)
