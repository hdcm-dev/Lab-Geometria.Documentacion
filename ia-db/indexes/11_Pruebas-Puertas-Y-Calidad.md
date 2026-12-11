# 11 · Pruebas, puertas de calidad, puertas técnicas e instrumentos de medición

> **Propósito:** ubicar cada batería de pruebas, cada puerta (QG-xx, guiones `verify-*`, PT-01..PT-05) y cada instrumento de `tools/`, con lo que mide, cómo se corre y dónde vive su texto vinculante.
> **Fuente primaria:** `tests/` (4 proyectos), `scripts/` (test, coverage, pruebas-e2e, lib-puerta, assert-build-fresh, verify-*), `tools/` (13 instrumentos), `coverlet.runsettings`, `pruebas-e2e.runsettings`, `SDD/Docs/Producto/Medicion-Puertas-Tecnicas-PT-02-PT-03.md` y `SDD/Docs/Unidades-Entrega/*/08-Calidad-Y-Pruebas/`.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** flujos de CI, imagen E2E y runners (→ 12); avance y cierre de etapas (→ 03); el visor por dentro (→ 10); la capa de IA, sus ensayos y expedientes (→ 20); los registros de medición de `SDD/Docs/Audit/` y las mesas que pidieron cada instrumento (→ 16); el contenido de `_legacy/` (→ 17); la compuerta de docs y sus controles (→ 21).

---

## §1 Mapa rápido

| Necesitás… | Andá a |
| --- | --- |
| Correr la batería completa (QG-02) | `scripts/test.sh` (ver 11 §3) |
| Medir cobertura y pirámide | `scripts/coverage.sh` → `tools/informe-cobertura.cs` (ver 11 §3) |
| Correr E2E con navegador | `scripts/pruebas-e2e.sh` + `pruebas-e2e.runsettings` (ver 11 §2.5) |
| Saber si una etapa pasa | `scripts/verify-stage-<x>.sh` (ver 11 §5) |
| El texto vinculante de un QG | `Estrategia-Calidad.md` §3 de la unidad (ver 11 §4) |
| Una puerta técnica PT | ver 11 §6 |
| Un instrumento puntual de `tools/` | ver 11 §7 |
| Trazabilidad requisito ↔ prueba (incluida la capa de IA) | `Matriz-Cobertura-Pruebas.md` de la unidad (ver 11 §8) |
| Qué cambió desde la 4.0 | ver 11 §9 |

---

## §2 Las cuatro baterías

Recuento **estático sobre 9cc8e3a** con `grep` de atributos (`[Fact]`/`[Theory]` en xUnit, más el atributo propio `[ModelRealFact]`; `[Test]` en NUnit). Un `[Theory]` con `[InlineData]` produce más casos que métodos; los casos ejecutados **no se contaron corriendo** la batería (ver 11 §10).

| Proyecto | Marco (versiones fijas) | Métodos | `[InlineData]` | Referencia a | Fuente |
| --- | --- | ---: | ---: | --- | --- |
| `GeometriaFactory.Domain.Tests` | xUnit 2.9.2 + coverlet 6.0.4 | 68 | 40 | Domain | `tests/GeometriaFactory.Domain.Tests/GeometriaFactory.Domain.Tests.csproj#L9-L22` |
| `GeometriaFactory.Application.Tests` | xUnit 2.9.2 + coverlet 6.0.4 | 89 | 141 | Application | `tests/GeometriaFactory.Application.Tests/GeometriaFactory.Application.Tests.csproj#L9-L22` |
| `GeometriaFactory.Integration.Tests` | xUnit 2.9.2 + coverlet + `Mvc.Testing` 10.0.11 | 353 | 166 | Api, Contracts y Web (Web por el criterio C-4) | `tests/GeometriaFactory.Integration.Tests/GeometriaFactory.Integration.Tests.csproj#L13-L40` |
| `GeometriaFactory.E2ETests` | NUnit 4.2.2 + `Microsoft.Playwright.NUnit` 1.49.0 | 29 (uno con `TestCaseSource`) | — | **ninguno** del producto: sólo navegador y dirección pública | `tests/GeometriaFactory.E2ETests/GeometriaFactory.E2ETests.csproj#L22-L37` |

- Total estático: **539 métodos** (4.0: 389). El salto viene de la capa de IA y del asistente de conceptos (ver 11 §9).
- No hay proyecto de pruebas propio de Infrastructure ni de Contracts: se ejercen desde Integration (`tests/GeometriaFactory.Integration.Tests/GeometriaFactory.Integration.Tests.csproj#L31-L41`).
- E2ETests figura en `GeometriaFactory.sln` sólo con `ActiveCfg`, sin `Build.0`: nodo inerte que `dotnet test GeometriaFactory.sln` no construye (`GeometriaFactory.sln#L54-L55`, `GeometriaFactory.sln#L168-L169`); el motivo declarado es no poner QG-02 en rojo por un sitio caído (`tests/GeometriaFactory.E2ETests/GeometriaFactory.E2ETests.csproj#L3-L13`).

### §2.1 Domain.Tests

| Clase | Métodos | Qué cuida | Fuente |
| --- | ---: | --- | --- |
| `WorkTests` | 30 | Trabajo: estados, desenlace, texto, invariantes | `tests/GeometriaFactory.Domain.Tests/WorkTests.cs#L1-L537` |
| `AccountLifecycleTests` | 18 | Ciclo de vida de la cuenta | `tests/GeometriaFactory.Domain.Tests/AccountLifecycleTests.cs#L1-L394` |
| `AccountTests` | 12 | Cuenta: creación y reglas | `tests/GeometriaFactory.Domain.Tests/AccountTests.cs#L1-L206` |
| `DependencyGateTests` | 8 | Domain sin referencias a otros ensamblados, sin terceros y **sin SDK de IA** (`DomainReferencesNoAiSdk`, nueva: REQ-IA-01); 5 entidades, 6 conjuntos cerrados | `tests/GeometriaFactory.Domain.Tests/DependencyGateTests.cs#L18-L97` |

### §2.2 Application.Tests

| Clase | Métodos | Qué cuida | Fuente |
| --- | ---: | --- | --- |
| `WorkUseCaseTests` | 23 | Casos de uso de trabajos | `tests/GeometriaFactory.Application.Tests/WorkUseCaseTests.cs#L1-L683` |
| `AccountLifecycleUseCaseTests` | 18 | Casos de uso del ciclo de vida | `tests/GeometriaFactory.Application.Tests/AccountLifecycleUseCaseTests.cs#L1-L526` |
| `AccountUseCaseTests` | 10 | Casos de uso de cuentas | `tests/GeometriaFactory.Application.Tests/AccountUseCaseTests.cs#L1-L263` |
| `PortGateTests` | 5 | Application sólo referencia Domain; **ocho puertos declarados** (antes 4); el puerto del validador sigue sincrónico (REQ-IA-03); sin SDK de IA | `tests/GeometriaFactory.Application.Tests/PortGateTests.cs#L43-L83` |
| `ConceptRouterTests` **(nueva)** | 14 (68 `InlineData`) | Orden de la frontera del enrutador de conceptos; F-G1: «resolver» gana aunque nombre un concepto | `tests/GeometriaFactory.Application.Tests/ConceptRouterTests.cs#L7-L38` |
| `ConceptRouterCompuestasTests` **(nueva)** | 7 | Preguntas compuestas partidas y enrutadas parte por parte (juicio R1 del 2026-11-12) | `tests/GeometriaFactory.Application.Tests/ConceptRouterCompuestasTests.cs#L8-L44` |
| `ConceptRouterLinealTests` **(nueva)** | 3 | Expresiones lineales sin tope de reloj: el 500 por `RegexMatchTimeoutException` | `tests/GeometriaFactory.Application.Tests/ConceptRouterLinealTests.cs#L9-L38` |
| `ConceptRouterSondaTests` **(nueva)** | 2 (42 `InlineData`) | Sonda acumulada del número en letras: las frases se suman por ronda y ninguna se quita | `tests/GeometriaFactory.Application.Tests/ConceptRouterSondaTests.cs#L7-L21` |
| `ExplainObservationsUseCaseTests` **(nueva)** | 7 | Caso de uso de pistas con dobles: misma interpretación (REQ-IA-16), tope de cinco al redactor (REQ-IA-10) | `tests/GeometriaFactory.Application.Tests/ExplainObservationsUseCaseTests.cs#L9-L50` |

### §2.3 Integration.Tests, núcleo (241 métodos)

| Grupo | Clases (métodos) | Índice del mecanismo |
| --- | --- | --- |
| Superficie de trabajos | `WorkSurfaceTests` (31), `WorkWebSurfaceTests` (13), `SurfaceInteractionTests` (4) | → 05, → 06, → 09 |
| Ciclo de vida de cuentas | `AccountLifecycleSurfaceTests` (18), `AccountLifecycleWebSurfaceTests` (8), `AdministratorLifecycleTests` (6) | → 05, → 08 |
| Interpretación del texto | `FigureValidatorBatteryTests` (14), `FigureDerivationTests` (9), `TextTreeTests` (9), `FigureTextReadingTests` (3) | → 05 |
| Seguridad y sesión | `RateLimitingTests` (17), `SecurityGuardsTests` (11), `ProvisioningGateTests` (11), `SessionCookieTests` (7), `PanelSessionGateTests` (6), `ProvisionalPasswordTests` (5), `ForcedPasswordChangeTests` (4), `ForcedPasswordChangeSurfaceTests` (4), `SessionCredentialTests` (4), `SigningKeyStartupTests` (4), `SecurityHeadersTests` (3), `BrowserOriginForwardingTests` (3), `RegistrationDomainTests` (3) | → 08 |
| Contrato HTTP y documentación | `ContractRoutePrefixTests` (6), `ContractTranslationTests` (6), `ContractCoverageTests` (4), `ContractErrorHandlerTests` (4), `ApiDocumentationSurfaceTests` (5), `ApiDocumentationPublishedSettingPairTests` (1, 4 `InlineData`, **nueva**) | → 06, → 21 |
| Almacén | `StoreHealthTests` (4), `StoreJournalModeTests` (2), `HealthEndpointStoreTests` (1), `CredentialChangedAtMigrationTests` (1) | → 07 |
| Composición y arranque | `CompositionGateTests` (4), `VersionSealTests` (3), `DeclaredDateControlTests` (3) | → 04, → 12 |
| Arneses (sin pruebas) | `DataServiceHarness.cs`, `PublicPieceHarness.cs`, `Scenarios.cs` (escenarios E-n como datos) | — |

- `ApiDocumentationPublishedSettingPairTests`: prueba negativa **pareada** de `Documentacion:Publicada` (expediente 0003, T-8): cada 404 tiene su par positivo en el mismo ambiente, porque un 404 solo también lo daría una ruta mal escrita (`tests/GeometriaFactory.Integration.Tests/ApiDocumentationPublishedSettingPairTests.cs#L9-L16`).
- `CompositionGateTests.CompositionRootDeclaresTheEightPorts`: mitad izquierda de QG-10, ahora **8 de 8** (5.º el redactor de pistas, más corpus, redacción y huella del asistente de conceptos) (`tests/GeometriaFactory.Integration.Tests/CompositionGateTests.cs#L27-L37`).

### §2.4 Integration.Tests, capa de IA y asistente de conceptos (112 métodos, todos nuevos)

Todas corren **sin servidor de modelos y sin red**, con el doble guionado `FakeChatClient` (`tests/GeometriaFactory.Integration.Tests/AI/FakeChatClient.cs#L5-L8`) sobre el servicio real con servicios sustituidos (`tests/GeometriaFactory.Integration.Tests/AI/AiDataServiceHarness.cs#L10-L46`). Mecanismo de la capa → 20.

| Clase | Métodos | Qué cuida | Fuente |
| --- | ---: | --- | --- |
| `AiLayerArchitectureTests` | 7 | Compuertas de arquitectura: SDK de IA sólo en `Infrastructure/AI` y la composición (REQ-IA-02), arranque degradado sin modelo (REQ-IA-15) | `tests/GeometriaFactory.Integration.Tests/AI/AiLayerArchitectureTests.cs#L12-L34` |
| `ComposedChatClientWireTests` | 1 | `think=false` y `keep_alive` en el JSON que sale por HTTP (REQ-IA-18) | `tests/GeometriaFactory.Integration.Tests/AI/ComposedChatClientWireTests.cs#L14-L18` |
| `ConfigurationKeysManifestTests` | 3 | Cada clave `AI__*` leída figura igual en `appsettings.json` y en `deploy/manifiesto-claves-ia.json` | `tests/GeometriaFactory.Integration.Tests/AI/ConfigurationKeysManifestTests.cs#L8-L12` |
| `HintContractMatchesSpecTests` | 4 | «Prompt del código = ficha»: prompt y doce plantillas idénticos a la especificación (bloqueante) | `tests/GeometriaFactory.Integration.Tests/AI/HintContractMatchesSpecTests.cs#L8-L13` |
| `HintFilterTests` | 9 (25 `InlineData`) | Filtro posterior (REQ-IA-05/06); paridad 8/8 con la autoprueba de `pistas.py` | `tests/GeometriaFactory.Integration.Tests/AI/HintFilterTests.cs#L7-L14` |
| `HintFilterRealOutputsTests` | 2 | Salidas reales del 2026-11-03: lo que el filtro garantiza y **lo que no puede** (pistas ambiguas que pasan) | `tests/GeometriaFactory.Integration.Tests/AI/HintFilterRealOutputsTests.cs#L6-L20` |
| `HintsEndpointTests` | 8 | `POST /v1/interpretaciones/pistas`: sin configuración todo sale de plantilla; no persiste | `tests/GeometriaFactory.Integration.Tests/AI/HintsEndpointTests.cs#L15-L31` |
| `HintsNonDisclosureTests` | 5 | Prueba negativa de no publicación: ni prompt, ni configuración del modelo, ni dirección del servidor | `tests/GeometriaFactory.Integration.Tests/AI/HintsNonDisclosureTests.cs#L14-L19` |
| `HintsTimeoutTests` | 3 | El servicio de datos corta antes que la Web (G1 de la mesa UX) | `tests/GeometriaFactory.Integration.Tests/AI/HintsTimeoutTests.cs#L11-L30` |
| `HintsWebSurfaceTests` | 12 | Pantalla de envío con y sin el flag de pistas | `tests/GeometriaFactory.Integration.Tests/AI/HintsWebSurfaceTests.cs#L15-L42` |
| `ModelObservationHintWriterTests` | 8 | Adaptador: al modelo sólo viajan tipo, campo, declarado y sentido (REQ-IA-04) | `tests/GeometriaFactory.Integration.Tests/AI/ModelObservationHintWriterTests.cs#L11-L54` |
| `ModelWarmupTests` | 9 | Precarga y lo que cada pedido lleva (REQ-IA-17/18) | `tests/GeometriaFactory.Integration.Tests/AI/ModelWarmupTests.cs#L10-L59` |
| `ModelBenchRunTests` | 1 (`[ModelRealFact]`) | Conducta, no compuerta (REQ-IA-12): 30 casos contra modelo real; **se saltea** sin `AI__Endpoint`; rasgo `Category=ModeloReal` | `tests/GeometriaFactory.Integration.Tests/AI/ModelBenchRunTests.cs#L13-L43` |
| `ConceptAssistantTests` | 35 (29 `InlineData`) | Asistente de conceptos sobre el servicio real (ADR-14013..14015), tabla de punta a punta | `tests/GeometriaFactory.Integration.Tests/Concepts/ConceptAssistantTests.cs#L22-L51` |
| `ConceptRecallTests` | 2 | Recall por rol con el enrutador real, umbral 0,9; no respondibles → «ninguna» al 100 % | `tests/GeometriaFactory.Integration.Tests/Concepts/ConceptRecallTests.cs#L9-L58` |
| `ConceptWebSurfaceTests` | 3 | «Preguntá un concepto»: apagado no se dibuja; encendido contesta en carga y vista | `tests/GeometriaFactory.Integration.Tests/Concepts/ConceptWebSurfaceTests.cs#L13-L62` |
| Corpus y apoyos | `ConceptTestCorpus` (nueve fichas `vigente` sólo dentro de las pruebas), `ConceptFilterCorpus` (respuestas buenas para medir falsos positivos), `CapturingLogger` | `tests/GeometriaFactory.Integration.Tests/Concepts/ConceptTestCorpus.cs#L5-L10`, `tests/GeometriaFactory.Integration.Tests/Concepts/ConceptFilterCorpus.cs#L3-L7`, `tests/GeometriaFactory.Integration.Tests/AI/CapturingLogger.cs#L5-L5` |

Lectura de calidad (qué pasaría una implementación mala):

- `HintFilterTests` sola la pasa un filtro que deja salir una pista didácticamente falsa: el propio archivo de salidas reales declara que dos pistas ambiguas y una que dicta la operación **pasan** el filtro, y que eso lo cubren plantilla, prompt y puntuación docente (`tests/GeometriaFactory.Integration.Tests/AI/HintFilterRealOutputsTests.cs#L10-L20`).
- `ConceptRecallTests` mide sobre la copia sintética firmada, no sobre las fichas del repo, que siguen en borrador hasta la firma del PO (`tests/GeometriaFactory.Integration.Tests/Concepts/ConceptTestCorpus.cs#L5-L10`).

### §2.5 E2ETests

| Clase | Métodos | Qué deja de detectarse si se borra (según su doc) | Fuente |
| --- | ---: | --- | --- |
| `EstadoDelLaboratorioTests` | 5 | Claves de protección efímeras que rompían sesiones en silencio | `tests/GeometriaFactory.E2ETests/EstadoDelLaboratorioTests.cs#L1-L75` |
| `IngresoTests` | 3 | Ingreso roto | `tests/GeometriaFactory.E2ETests/IngresoTests.cs#L1-L46` |
| `NavegacionTests` | 6 (uno con `TestCaseSource`; 10 casos según su doc) | Destinos por papel, desvío sin sesión, 404, cierre de sesión | `tests/GeometriaFactory.E2ETests/NavegacionTests.cs#L43-L115` |
| `RecorridoDelAlumnoTests` | 1 | Camino completo de registro a entrega | `tests/GeometriaFactory.E2ETests/RecorridoDelAlumnoTests.cs#L1-L180` |
| `ResolucionDelTrabajoTests` | 3 | Que «aprobar» aplique el desenlace | `tests/GeometriaFactory.E2ETests/ResolucionDelTrabajoTests.cs#L1-L100` |
| `VentanaMuertaTests` | 2 | Controles muertos mientras engancha el circuito | `tests/GeometriaFactory.E2ETests/VentanaMuertaTests.cs#L1-L59` |
| `FiguraQueNoSePudoLeerTests` | 2 | Afirmar un dibujo que no se hizo | `tests/GeometriaFactory.E2ETests/FiguraQueNoSePudoLeerTests.cs#L1-L93` |
| `DisenoResponsivoTests` | 6 | Versión angosta (P0 `MI-02`, regla `R-06`) | `tests/GeometriaFactory.E2ETests/DisenoResponsivoTests.cs#L1-L274` |
| `PistasDeLaCapaDeIaTests` **(nueva)** | 1 | Pistas desde el trabajo guardado con un modelo que no contesta (mesa UX, G1–G6); **sólo banco local**, en modo desplegado `Assert.Ignore` | `tests/GeometriaFactory.E2ETests/PistasDeLaCapaDeIaTests.cs#L7-L54` |

Infraestructura de la suite:

| Archivo | Papel | Fuente |
| --- | --- | --- |
| `ElLaboratorio.cs` | Decide el modo por `URL_BASE`; en modo desplegado exige `API_BASE_URL`, `E2E_ADMIN_EMAIL`, `E2E_ADMIN_PASSWORD` | `tests/GeometriaFactory.E2ETests/Infraestructura/ElLaboratorio.cs#L64-L91` |
| `BancoLocal.cs` | Publica y levanta el producto efímero; desde esta revisión levanta además `ModeloQueNoContesta` y enciende `AI__HintsEnabled` | `tests/GeometriaFactory.E2ETests/Infraestructura/BancoLocal.cs#L88-L131` |
| `ModeloQueNoContesta.cs` **(nueva)** | Servidor de modelos falso que acepta la conexión y nunca contesta, sobre el bucle local | `tests/GeometriaFactory.E2ETests/Infraestructura/ModeloQueNoContesta.cs#L6-L19` |
| `PruebaE2E.cs` | Base: contextos, traza, evidencia por clase | `tests/GeometriaFactory.E2ETests/Infraestructura/PruebaE2E.cs#L25-L44` |
| `ArranqueDeLaSuite.cs` | Arranque y bajada del banco | `tests/GeometriaFactory.E2ETests/Infraestructura/ArranqueDeLaSuite.cs#L1-L36` |
| `ParalelismoDelEnsamblado.cs` | Paralelismo por clase (`ParallelScope.Fixtures`); el número de trabajadores vive en el runsettings | `tests/GeometriaFactory.E2ETests/Infraestructura/ParalelismoDelEnsamblado.cs#L1-L9` |

**Dos modos** (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Pruebas-Extremo-A-Extremo.md#L44-L61`):

| | Banco local (sin `URL_BASE`) | Laboratorio desplegado (con `URL_BASE`) |
| --- | --- | --- |
| Qué se prueba | El producto publicado por la corrida | El sitio publicado |
| Secretos | Ninguno | Los tres de `ElLaboratorio.cs` |
| Datos ajenos | Ninguno | Siembra y limpia lo suyo |
| Dónde corre en CI | `e2e.yml` de este repo, trabajo `banco-local`, sólo `chromium`; en `ubuntu-latest` desde el 2026-11-22 (antes, runner propio) (`.github/workflows/e2e.yml#L38-L46`) | **Ya no en este repo** desde el 2026-12-10 (PR #273): el trabajo `pruebas`, con su matriz de navegadores, se mudó a `hdcm-dev/Lab-Geometria.Private`, disparo manual (`.github/workflows/e2e.yml#L3-L10`) → 12 |

El modo desplegado **sigue soportado por la suite y por el guion local** (`scripts/pruebas-e2e.sh#L11-L24`); lo que se mudó es su ejecución en CI. Reglas de la suite (no tocar datos no sembrados, el que ensucia limpia, siembra por servicio y verificación por pantalla): `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Pruebas-Extremo-A-Extremo.md#L182-L197`.

---

## §3 Guiones y configuración de corrida

| Archivo | Qué hace | Detalle clave | Fuente |
| --- | --- | --- | --- |
| `scripts/test.sh` | `dotnet test GeometriaFactory.sln --configuration Release`; mismo guion local y en CI | Éxito = 0 rojas y 0 deshabilitadas sin motivo (QG-02); `Release` porque es lo que se despliega | `scripts/test.sh#L2-L15` |
| `scripts/coverage.sh` | Instrumento de `TC-00037`: QG-03, QG-06 (validador) y QG-04 | Sale 0 pasa · 1 alguna puerta no pasa · 2 no se pudo medir; no mide sobre rojo | `scripts/coverage.sh#L3-L51` |
| `tools/informe-cobertura.cs` | Lee el XML cobertura y emite veredicto por proyecto | Líneas/ramas: Domain 90/85, Application 85/80, Infrastructure 85/80, Api 75/70; Contracts y Web sin umbral; pirámide 60 % integración | `tools/informe-cobertura.cs#L20-L34` |
| (ídem) | Piso propio del validador | 95 % de líneas sobre `LocalFigureValidator.cs`; las ramas se muestran y no deciden | `tools/informe-cobertura.cs#L161-L171` |
| `coverlet.runsettings` | Excluye sólo `GeneratedCodeAttribute`; formato cobertura | 2026-08-29: 202 de 407 ramas de Api eran código generado de OpenAPI; sumar `CompilerGenerated` dejaba Application en 6 ramas | `coverlet.runsettings#L3-L29` |
| `pruebas-e2e.runsettings` | Playwright | `chromium` por defecto, `ExpectTimeout` 10000 ms (el anfitrión no ofrece WebSocket), sin cabeza, 2 trabajadores, resultados en `resultados-e2e` | `pruebas-e2e.runsettings#L7-L55` |
| `scripts/pruebas-e2e.sh` | Camino declarado para la E2E: todo en contenedor | Imagen `IMAGEN_E2E` (por omisión `gf-e2e:local`) construida desde `deploy/e2e`; `--network host` porque el banco escucha en el bucle local; navegadores chromium, firefox o webkit | `scripts/pruebas-e2e.sh#L42-L75` |
| `scripts/assert-build-fresh.sh` | Red bajo todo `dotnet run --no-build`: construye en la configuración declarada y falla si la salida no está al día | Nació de un guion que perdía el código de salida y levantaba el binario anterior | `scripts/assert-build-fresh.sh#L2-L20` |

`assert-build-fresh.sh` lo usan `verify-navigation.sh` (`scripts/verify-navigation.sh#L67-L67`) y `verify-stage-c.sh`; `verify-explicit-configuration.sh` exige que cada `--no-build` lo tenga delante (`scripts/verify-explicit-configuration.sh#L124-L145`).

---

## §4 Quality gates (QG-xx) por unidad y proyecto

**Texto vinculante:** `Estrategia-Calidad.md` §3 de cada unidad; los README de `08-Calidad-Y-Pruebas/` sólo resumen. En las tablas la numeración `QG-01..` se repite por proyecto de código; desde el renumerado `R-4` (2026-08-29) el texto corrido usa `QG-<bloque>NNN` (`00` Api, `02` Domain, `04` Application, `06` Infrastructure, `08` Contracts, `10` Web, `12` Visor), así que `QG-03` de Api es `QG-00003` (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L698-L698`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L162-L162`).

### §4.1 GeometriaFactory-Api — gates de Api

Fuente: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L142-L156`; resumen en `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/README.md#L89-L114`.

| Gate | Condición | Carácter |
| --- | --- | --- |
| QG-01 | Construcción en 0 y sin advertencias | Bloquea la fusión |
| QG-02 | Batería entera, incluida la del validador | Bloquea la fusión |
| QG-03 | 75 % líneas / 70 % ramas [ASUNCIÓN] | Condicionado según el texto; medido por `coverage.sh` (ver 11 §11, D-12) |
| QG-04 | Pirámide 60 % integración / 40 % unitarias [ASUNCIÓN] | Condicionado según el texto; medido por `coverage.sh` (ver 11 §11, D-12) |
| QG-05 | Exactamente 4 puntos fuera de la guardia, sobre **quince** | Bloquea |
| QG-06 | 16 de 17 códigos con traducción; 1 sin destino con motivo | Bloquea |
| QG-07 | 3 de 3 familias empobrecidas indistinguibles | Bloquea |
| QG-08 | 0 respuestas con dirección, ruta, secreto o traza | Bloquea |
| QG-09 | 0 diferencias y 0 truncamientos del texto | Bloquea |
| QG-10 | **4 de 4** puertos con adaptador; 1 configuración de intercambio | Bloquea (ver 11 §11: el código ya tiene 8) |
| QG-11 | 0 peticiones con almacén sin preparar | Bloquea |
| QG-12 | 0 eliminaciones fuera de alcance al forzar la petición | Bloquea |
| QG-13 | Arranque en frío < 30 s [ASUNCIÓN] | Condicionado según el texto (ver 11 §11, D-12) |
| QG-14 | p99 < 500 ms y 20 pet/min [ASUNCIÓN] | Condicionado según el texto (ver 11 §11, D-12) |
| QG-15 | Colección de peticiones ≤ 5 pasos, 0 datos inventados | Bloquea el cierre de etapa |

### §4.2 GeometriaFactory-Api — gates de las capas

| Capa | Gates destacados | Fuente |
| --- | --- | --- |
| Domain | QG-03 90/85 · QG-04 0 referencias a otros proyectos y a persistencia · QG-05 42 condiciones · QG-06 nueve invariantes sin dobles · QG-07 batería < 10 s · QG-08 sin excepciones de control de flujo | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L191-L198` |
| Application | QG-03 85/80 · QG-04 0 pruebas contra base real · QG-05 exactamente 1 referencia · QG-06 36 condiciones · QG-07 4 de 4 autorizaciones · QG-08 ≤ 1 unidad de trabajo · QG-09 0 piezas en listados · QG-10 < 500 ms · QG-11 sin excepciones de control de flujo | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L212-L222` |
| Infrastructure | QG-03 validador 10 de 10 · QG-04 esquema solo sobre almacén inexistente · QG-05 85/80 · QG-06 validador 95 % líneas · QG-07 tolerancia 0.01 estricta · QG-08 0 red de los motores · QG-09 provisorias distintas · QG-12 sin claves al vuelo · QG-13 17 condiciones · QG-14 < 200 ms | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L238-L251` |
| Contracts | **Sin sección propia**: la unidad lo nombra entre sus proyectos pero §3 no le dedica gates; sólo `CompositionGateTests` cita su `QG-02` (0 referencias a Domain). Su definición anterior vive en `_legacy` (→ 17) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L11-L11`, `tests/GeometriaFactory.Integration.Tests/CompositionGateTests.cs#L13-L25` |

### §4.3 GeometriaFactory-Web

Fuente: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L86-L98`.

| Gate | Condición |
| --- | --- |
| QG-01 | Construcción sin advertencias |
| QG-02 | Bundle del visor generado en el mismo flujo |
| QG-03 | El flujo termina comprobando la dirección pública |
| QG-04 | 100 % del guion de demostración de la etapa y anteriores |
| QG-05 | 0 peticiones del navegador al servicio de datos |
| QG-06 | 1 sola salida al servicio (cliente tipado) |
| QG-07 | 0 apariciones de la credencial de sesión en el navegador |
| QG-08 | 0 mensajes con dirección, ruta o traza, sobre 17 códigos |
| QG-09 | Sólo las 6 funciones de la fachada del bundle |
| QG-10 | 0 tráfico de circuito al interactuar con la escena |
| QG-11 | 61 filas de `Matriz-Sensado-Deriva.md` verificadas |
| QG-12 | Peso del documento ≤ 110 % de la línea base; instrumento `tools/medicion-pintado-del-listado.sh` |

Ningún gate de Web queda condicionado (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L104-L113`).

**Visor** (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L130-L138`): QG-01 bundle sin errores · QG-02 = PT-03 · QG-03 = PT-02 · QG-04 cero red · QG-05 cero persistencia · QG-06 6 funciones bajo 1 nombre global · QG-07 sin fallo silencioso · QG-08 exactamente 7 códigos · QG-09 bundle nunca editado a mano. Detalle del visor → 10.

---

## §5 Puertas de etapa y transversales (`scripts/verify-*.sh`)

### §5.1 Biblioteca común

`scripts/lib-puerta.sh`: forma común `puerta_abre` / `criterio "<id> <texto>" <pruebas…>` / `puerta_cierra`, más `puerta_no_corrieron` (`scripts/lib-puerta.sh#L41-L93`). La forma entera la usan `d`, `e`, `f`; `g` y `h` toman sólo `puerta_no_corrieron`, que impide el verde sin haber corrido lo nombrado (mesa 2026-09-14, R-24); `c` no la usa porque levanta y reinicia los dos servicios (`scripts/lib-puerta.sh#L2-L22`). Las cinco la cargan con `source` (`scripts/verify-stage-d.sh#L47-L47`, `scripts/verify-stage-g.sh#L56-L56`, `scripts/verify-stage-h.sh#L52-L52`).

### §5.2 Puertas de etapa (criterios de `Roadmap-Producto.md` §5.2 → 03)

| Guion | Transición | Criterios | Forma | Fuente |
| --- | --- | --- | --- | --- |
| `verify-stage-c.sh` | c → d | C-1 admin sólo en primer arranque · C-2 cambio de contraseña persiste · C-3 esquema sobre base inexistente · C-4 credencial no observable | Servicios reales en `Release` | `scripts/verify-stage-c.sh#L2-L13` |
| (ídem) | — | + guardianes 1 y 2 de `Web ADR-03` §2 con la pieza pública en `Production` | — | `scripts/verify-stage-c.sh#L15-L30` |
| (ídem) | — | + cuadres 3.a–3.d del único guion propio autorizado (inventario cerrado, sin red, atributos en lista cerrada, en las dos direcciones) | — | `scripts/verify-stage-c.sh#L251-L262` |
| `verify-stage-d.sh` | d → e | D-1..D-10 ciclo de vida de la cuenta y reseteo | `lib-puerta` | `scripts/verify-stage-d.sh#L2-L26` |
| `verify-stage-e.sh` | e → f | E-1..E-5 trabajo con dueño, estado e identificador | `lib-puerta` | `scripts/verify-stage-e.sh#L2-L16` |
| `verify-stage-f.sh` | f → g | F-1..F-8 interpretación del texto real; F-8 = PT-02/PT-03 medidas | `lib-puerta` | `scripts/verify-stage-f.sh#L2-L21` |
| `verify-stage-g.sh` | g → h | G-1..G-7: tres figuras, 10 navegaciones (PT-02), disposición estable, 0 red, sincronía por índice, el administrador ve lo mismo, movimientos de F-25 | Navegador + batería | `scripts/verify-stage-g.sh#L2-L20`, `scripts/verify-stage-g.sh#L70-L99` |
| `verify-stage-h.sh` | h → i | H-1..H-7 resolución del trabajo; H-7 (OK de las ocho fases) no mecánico | Mixta | `scripts/verify-stage-h.sh#L2-L21` |
| `verify-stage-i.sh` | i → j | I-1..I-6 despliegue real: contenedores sellados, servidor a servidor, PT-05, circuito, esquema, puertas anteriores | Contra despliegue | `scripts/verify-stage-i.sh#L2-L20` |

I-3 no exige que la medición dé bien: sólo que `SDD/Docs/Audit/Medicion-PT-05.md` exista y ya no diga `SIN MEDIR`; I-4 lo recorren dos personas (`scripts/verify-stage-i.sh#L279-L300`).

### §5.3 Transversales

| Guion | Qué garantiza | Fuente |
| --- | --- | --- |
| `verify-navigation.sh` | Etapa `b`, criterio 1: todas las rutas del mapa de navegación alcanzables | `scripts/verify-navigation.sh#L2-L5` |
| `verify-visual-system.sh` | Etapa `b`, criterio 2: sistema visual adoptado, sin estilos sueltos | `scripts/verify-visual-system.sh#L2-L5` |
| `verify-propagacion.sh` | Dirección inversa de la propagación documental | `scripts/verify-propagacion.sh#L2-L6` |
| `verify-solution-tree.sh` | Todo proyecto y carpeta de sample con nodo en `GeometriaFactory.sln` (DC-5) | `scripts/verify-solution-tree.sh#L2-L6` |
| `verify-viewer-lifecycle.sh` | Medición de PT-02 sobre el paquete construido, con navegador real | `scripts/verify-viewer-lifecycle.sh#L2-L6` |
| `verify-explicit-configuration.sh` | La configuración de compilación se declara siempre | `scripts/verify-explicit-configuration.sh#L2-L6` |

---

## §6 Puertas técnicas PT-01..PT-05

Definición y momento: tabla de puertas técnicas de `SDD/Docs/Producto/Pipeline-Producto.md#L160-L163` (→ 01); PT-01 y PT-04 se cerraron en la etapa a (→ 03).

| PT | Qué valida | Cuándo | Estado en 9cc8e3a | Fuente |
| --- | --- | --- | --- | --- |
| PT-01 | Modelo de front entero en el anfitrión (cuatro partes) | Etapa a | → 03 | `SDD/Docs/Producto/Pipeline-Producto.md#L160-L160` |
| PT-02 | Visor embebido; 10 navegaciones sin degradación | Antes de g | **PASA** (ocho controles con navegador) | `SDD/Docs/Producto/Medicion-Puertas-Tecnicas-PT-02-PT-03.md#L47-L95` |
| PT-03 | Motor gráfico dentro del bundle, sin red de distribución | Antes de g | **PASA** | `SDD/Docs/Producto/Medicion-Puertas-Tecnicas-PT-02-PT-03.md#L26-L39` |
| PT-04 | Imagen del backend construye y arranca desde el devcontainer | Etapa a | → 03 | `SDD/Docs/Producto/Pipeline-Producto.md#L161-L161` |
| PT-05 | Topología completa en el despliegue real | Etapa i | **SIN MEDIR** (registro → 16) | `SDD/Docs/Audit/Medicion-PT-05.md#L6-L6` |

La medición PT-02/PT-03 está emitida el 2026-08-16 (`SDD/Docs/Producto/Medicion-Puertas-Tecnicas-PT-02-PT-03.md#L1-L7`).

---

## §7 Instrumentos de `tools/`

| Instrumento | Pregunta que contesta | Origen declarado | Fuente |
| --- | --- | --- | --- |
| `informe-cobertura.cs` | Cobertura por proyecto, validador y pirámide | QG-03/04/06 | `tools/informe-cobertura.cs#L1-L10` |
| `barrido-cobertura-de-contrato.cs` | Condiciones que el dominio emite y la Api no nombra | Seis ramas inalcanzables halladas al azar (M-06); la primera corrida encontró quince | `tools/barrido-cobertura-de-contrato.cs#L1-L14` |
| `captura-de-superficies.mjs` | Evidencia visual de las superficies en dos anchos | PO 2026-09-01: «no vi resultados funcionando» | `tools/captura-de-superficies.mjs#L1-L14` |
| `medicion-volumen-de-comision.sh` | ¿Desde qué volumen el listado deja de servir sin paginación? (servicio) | Punto abierto `D5` | `tools/medicion-volumen-de-comision.sh#L1-L14` |
| `medicion-pintado-del-listado.sh` + `.mjs` | Primera pintura y peso del documento en la pieza pública (QG-12 de Web) | Lo que la medición del servicio no contesta | `tools/medicion-pintado-del-listado.sh#L1-L14`, `tools/medicion-pintado-del-listado.mjs#L1-L14` |
| `sonda-circuito-en-el-anfitrion.mjs` | ¿El circuito de tiempo real engancha en el anfitrión? (por `/estado`, anónimo) | Botón aprobar inerte, 2026-09-01 | `tools/sonda-circuito-en-el-anfitrion.mjs#L1-L14` |
| `verificar-resolucion-del-trabajo.sh` + `.mjs` | Monta laboratorio efímero, siembra y aprieta «Aprobar» | «511 pruebas» en verde con el botón inerte (cifra del 2026-09-01; hoy el recuento estático da 539 métodos) | `tools/verificar-resolucion-del-trabajo.sh#L1-L14`, `tools/verificar-resolucion-del-trabajo.mjs#L1-L14` |
| `verificar-acuse-de-la-escena.mjs` | La pantalla no afirma un dibujo sin 3D | Peritaje 2026-09-02 | `tools/verificar-acuse-de-la-escena.mjs#L1-L14` |
| `verificar-aviso-de-reconexion.mjs` | Los cinco tramos del aviso de reconexión | `failed`/`rejected` sin mostrarse (2026-08-31) | `tools/verificar-aviso-de-reconexion.mjs#L1-L14` |
| `verificar-escena-al-cambiar-de-tamano.mjs` | `resize` del visor se invoca al cambiar el recuadro | `resize` exportado y nunca llamado | `tools/verificar-escena-al-cambiar-de-tamano.mjs#L1-L14` |
| `verificar-primer-arranque.mjs` | `/aprovisionamiento-inicial` por pantalla | Nunca probado por pantalla | `tools/verificar-primer-arranque.mjs#L1-L14` |

Ningún archivo de `tools/` cambió entre 5f07b12 y 9cc8e3a (ver 11 §9). Los resultados de las mediciones registradas en `SDD/Docs/Audit/` → 16.

---

## §8 Documentos de calidad por unidad (`08-Calidad-Y-Pruebas/`)

| Documento | Api (líneas, versión) | Web (líneas, versión) | Contenido |
| --- | --- | --- | --- |
| `README.md` | 148, 2.1 | 154, 2.1 | Orden de lectura, gates resumidos, recuentos sostenidos |
| `Estrategia-Calidad.md` | 380, 2.2 | 216, 2.3 | Atributos, **QG vinculantes**, roles, cadencia |
| `Estrategia-Testing.md` | 630, 2.2 | 333, 2.3 | Pirámide, cobertura por capa, tooling, datos, ambiente |
| `Plan-Pruebas.md` | 367, 2.1 | 201, 2.1 | Entrada/salida, riesgos, plan por etapa |
| `Matriz-Cobertura-Pruebas.md` | 700, **2.4** | 339, 2.2 | Trazabilidad requisito ↔ pruebas; Api suma §11.x capa de IA |
| `Matriz-Sensado-Deriva.md` | 269, 2.3 | 300, 2.1 | Sondas contra la línea base; Web declara 62 filas (61 + `SD-10062`) |
| `Criterios-Validacion.md` | 369, 2.1 | 219, 2.1 | Criterios funcionales, no funcionales, regresión |
| `Casos-Prueba-Referenciales.md` | 1784, 2.1 | 801, 2.2 | Catálogo TC-xxxxx |
| `Definition-Of-Done.md` | 335, 2.1 | 181, 2.1 | DoD por capa y excepciones |
| `Pruebas-Extremo-A-Extremo.md` | — | 204, 1.0 | Suite E2E (ver 11 §2.5) |
| `Guia-Testing-Extensibilidad.md` | — | 119, 1.1 | Batería de aceptación de un reemplazo del visor |

Versiones: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L6-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Pruebas-Extremo-A-Extremo.md#L6-L8`. Declaración de 62 filas de Web (61 de línea base + `SD-10062`): `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Matriz-Sensado-Deriva.md#L137-L153`; el mismo archivo tiene además 15 filas del visor, `SD-12001` a `SD-12015` (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Matriz-Sensado-Deriva.md#L182-L188`): 62 + 15 = 77 identificadores, que es lo que da un recuento de filas `SD-1xxxx`.

Casos TC por prefijo (recuento de encabezados en 9cc8e3a): Api 130 (TC-00 37, TC-02 27, TC-04 31, TC-06 35); Web 56 (TC-10 35, TC-12 21). Fuentes: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Casos-Prueba-Referenciales.md#L1-L1784`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Casos-Prueba-Referenciales.md#L1-L801`.

Recuentos que la unidad Api sostiene (15 puntos de acceso, 17 códigos, 37 casos de la categoría, 15 gates + 2 PT, 10 casos del validador): `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/README.md#L115-L138`. Web: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/README.md#L123-L145`.

### §8.1 Matriz de la capa de IA (Api §11.x, nueva en 2.4)

`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L664-L690`: REQ-IA-01 a 16 contra pruebas; todas sin modelo y sin red; **ninguna prueba con modelo real entra en `test.sh` ni en `ci.yml`**; REQ-IA-12 es conducta fuera de la batería; REQ-IA-13 y 14 fuera del alcance del agente; plantillas provisionales. Los 19 nombres de prueba que cita existen en 9cc8e3a (comprobado con `grep`), pero varias rutas están mal escritas (ver 11 §11). El asistente de conceptos (EXP-0004) **no** tiene fila en esta matriz.

---

## §9 Qué cambió desde la 4.0 (5f07b12 → 9cc8e3a)

| Zona | Cambio | Fuente |
| --- | --- | --- |
| Application.Tests | +5 clases: cuatro del enrutador de conceptos y `ExplainObservationsUseCaseTests`; `PortGateTests` pasa a 8 puertos y suma dos compuertas de IA | `tests/GeometriaFactory.Application.Tests/PortGateTests.cs#L43-L83` |
| Domain.Tests | `DependencyGateTests` suma `DomainReferencesNoAiSdk` | `tests/GeometriaFactory.Domain.Tests/DependencyGateTests.cs#L50-L50` |
| Integration.Tests | Carpetas nuevas `AI/` (16 archivos) y `Concepts/` (5); `ApiDocumentationPublishedSettingPairTests`; `CompositionGateTests` a 8 puertos; cambios en `AdministratorLifecycleTests`, `ContractRoutePrefixTests`, `PublicPieceHarness` | `tests/GeometriaFactory.Integration.Tests/CompositionGateTests.cs#L27-L37` |
| E2ETests | `PistasDeLaCapaDeIaTests` y `ModeloQueNoContesta`; `BancoLocal` enciende pistas contra el modelo mudo | `tests/GeometriaFactory.E2ETests/Infraestructura/BancoLocal.cs#L88-L131` |
| Docs 08 | Sólo `Matriz-Cobertura-Pruebas.md` de Api (2.3 → 2.4, §11.x) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L696-L696` |
| CI E2E (fuera de este dominio) | El recorrido desplegado salió del repo (PR #273) | `.github/workflows/e2e.yml#L3-L10` → 12 |
| `scripts/`, `tools/`, runsettings | Sin cambios | — |

---

## §10 Lo no ejecutado al indexar

| Ítem | Estado |
| --- | --- |
| Casos ejecutados por batería (con `InlineData`/`TestCaseSource` expandidos) | **no verificado**: no se corrió la batería; sólo recuento estático |
| Cobertura actual por proyecto | **no verificado**: no se ejecutó `scripts/coverage.sh` sobre 9cc8e3a |
| Verde de las puertas `verify-*` | **no verificado**: no se ejecutaron |
| Verde de la E2E en banco local con la clase de pistas | **no verificado**: no se corrió `scripts/pruebas-e2e.sh` |

---

## §11 Divergencias y no verificable

| # | Tipo | Qué | Citas |
| --- | --- | --- | --- |
| D-1 | Doc vs. código | QG-10 de Api dice «4 de 4 puertos»; el código y sus pruebas exigen 8 declarados y 8 conectados (la propia matriz 2.4 habla de «cinco puertos», también desactualizado; y la prueba de la mitad derecha conserva el nombre `StageFConnectsTheFourPortsAndNoneTwice` aunque afirma 8) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L151-L151`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L689-L690`, `tests/GeometriaFactory.Integration.Tests/CompositionGateTests.cs#L27-L51` |
| D-2 | Doc vs. doc | QG-05/QG-08 de Api y el README cuentan **quince** puntos de acceso; la matriz 2.4 da de alta «dieciocho puntos» del contrato (el recuento real → 06) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L146-L149`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/README.md#L122-L122`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L690-L690` |
| D-3 | Ruta rota en doc | La matriz §11.x cita `tests/GeometriaFactory.AI/…`, carpeta inexistente; las pruebas viven en `tests/GeometriaFactory.Integration.Tests/AI/` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L675-L687` |
| D-4 | Encabezado | La matriz Api está en 2.4 (2026-11-02) pero su encabezado conserva la fecha 2026-08-16. No es un caso aislado: ocho de los nueve documentos de `08` de Api mantienen esa fecha con versiones posteriores (`Estrategia-Calidad.md` 2.2 es del 2026-09-12); sólo `Matriz-Sensado-Deriva.md` la actualizó | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L6-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L696-L696`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L6-L8` |
| D-5 | Hueco | El asistente de conceptos (≈ 66 métodos en Application e Integration) no figura en ninguna matriz de cobertura ni en la estrategia de 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Matriz-Cobertura-Pruebas.md#L664-L690`, `tests/GeometriaFactory.Integration.Tests/Concepts/ConceptAssistantTests.cs#L22-L25` |
| D-6 | Obsoleto | `Pruebas-Extremo-A-Extremo.md` §4.2 describe `e2e.yml` con dos trabajos (`banco-local` y `pruebas` con matriz) en un runner propio; `banco-local` pasó a `ubuntu-latest` el 2026-11-22 y `pruebas` salió del repo el 2026-12-10 (PR #273). `AP-E2E-02` («la matriz sólo corre en el modo desplegado») puede seguir siendo cierto, pero ya no en este repo | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Pruebas-Extremo-A-Extremo.md#L114-L133`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Pruebas-Extremo-A-Extremo.md#L175-L175`, `.github/workflows/e2e.yml#L3-L46` |
| D-7 | Obsoleto | La doc E2E habla de «ocho clases» y «treinta y dos casos»; hay nueve clases (`PistasDeLaCapaDeIaTests`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Pruebas-Extremo-A-Extremo.md#L77-L90`, `tests/GeometriaFactory.E2ETests/PistasDeLaCapaDeIaTests.cs#L16-L16` |
| D-8 | Texto vs. código | El `.csproj` de E2E dice «NO SE AGREGA A `GeometriaFactory.sln`»; el proyecto sí figura en la solución, sin `Build.0` (no se construye ni se prueba con la solución). Lo explica la decisión del PO del 2026-09-11 que `verify-solution-tree.sh` (DC-5) hace cumplir: todo proyecto tiene nodo en la solución, «aunque sea un nodo que no construye nada». El fondo del comentario se cumple; su letra quedó vieja | `tests/GeometriaFactory.E2ETests/GeometriaFactory.E2ETests.csproj#L3-L13`, `GeometriaFactory.sln#L54-L55`, `GeometriaFactory.sln#L168-L169`, `scripts/verify-solution-tree.sh#L5-L9` |
| D-9 | Numeración | `coverage.sh`/`informe-cobertura.cs` rotulan «QG-03» la cobertura de todos los proyectos y «QG-06» el validador; en `Estrategia-Calidad.md` la cobertura de Infrastructure es QG-05 y el validador su QG-06 | `tools/informe-cobertura.cs#L143-L154`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L242-L243` |
| D-10 | Doc vs. doc | El README de Web (§5 y §6) habla de «once» gates, aunque `Estrategia-Calidad.md` de Web tiene QG-12 y dice «Doce gates»; el mismo README cuenta 15 códigos vivos (QG-08 de Web y el README de Api dicen 17) y 61 sondas (la matriz declara 62 filas) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/README.md#L105-L105`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/README.md#L133-L142`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L93-L100`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/Matriz-Sensado-Deriva.md#L153-L153` |
| D-11 | Texto vs. código | `ModelRealFactAttribute` sólo mira `AI__Endpoint`, aunque su mensaje pide también `AI__Model` | `tests/GeometriaFactory.Integration.Tests/AI/ModelBenchRunTests.cs#L17-L26` |
| D-12 | Doc vs. decisión | `Estrategia-Calidad.md` de Api (2.2, 2026-09-12) sigue rotulando «Condicionado» a QG-03, QG-04, QG-13 y QG-14 «hasta que el PO los confirme»; la decisión `D1` del 2026-08-26 ya los volvió bloqueantes (QG-14 sólo en su percentil), y así los tratan `coverage.sh` e `informe-cobertura.cs`. Lo mismo vale para los condicionados de Domain, Application e Infrastructure | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L144-L145`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L162-L162`, `SDD/Docs/Audit/D1-Confirmacion-De-Asunciones.md#L17-L21`, `scripts/coverage.sh#L5-L12`, `tools/informe-cobertura.cs#L22-L24` |
| D-13 | Hueco | Contracts figura entre los proyectos de la unidad Api, pero `Estrategia-Calidad.md` no le dedica gates en §3; su `QG-02` sólo aparece citado desde una prueba | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/Estrategia-Calidad.md#L11-L11`, `tests/GeometriaFactory.Integration.Tests/CompositionGateTests.cs#L13-L25` |
| NV-1 | **no verificado** | Si el trabajo `pruebas` del repo privado corre y con qué resultado: el repo `Lab-Geometria.Private` no forma parte de lo indexado | `.github/workflows/e2e.yml#L3-L10` |

---

## §12 Fuentes

- `tests/GeometriaFactory.Domain.Tests/*`
- `tests/GeometriaFactory.Application.Tests/*`
- `tests/GeometriaFactory.Integration.Tests/*.cs`
- `tests/GeometriaFactory.Integration.Tests/*.csproj`
- `tests/GeometriaFactory.Integration.Tests/AI/*`
- `tests/GeometriaFactory.Integration.Tests/Concepts/*`
- `tests/GeometriaFactory.E2ETests/*`
- `tests/GeometriaFactory.E2ETests/Infraestructura/*`
- `scripts/verify-*.sh`
- `scripts/test.sh`
- `scripts/coverage.sh`
- `scripts/pruebas-e2e.sh`
- `scripts/lib-puerta.sh`
- `scripts/assert-build-fresh.sh`
- `tools/*`
- `coverlet.runsettings`
- `pruebas-e2e.runsettings`
- `SDD/Docs/Producto/Medicion-Puertas-Tecnicas-PT-02-PT-03.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/08-Calidad-Y-Pruebas/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/08-Calidad-Y-Pruebas/*.md`
- `SDD/Docs/Unidades-Entrega/*/08-Calidad-Y-Pruebas/_legacy/**` (sólo contados: dos archivos; contenido → 17)
