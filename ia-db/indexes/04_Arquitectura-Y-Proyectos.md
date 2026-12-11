# 04 · Arquitectura: unidades de entrega, proyectos, capas y composición
> **Propósito:** ubicar cómo está armado el producto: dos unidades de entrega, siete proyectos de código, la solución, el grafo de referencias con su orden topológico, la composición de raíz (ocho puertos desde la capa de IA), el arranque en dos fases, el reloj del sistema, los dos `Program.cs` y sus `appsettings`, y el mapa de los documentos de `05-Arquitectura-Tecnica` de las dos unidades con sus operaciones internas.
> **Fuente primaria:** el código (`GeometriaFactory.sln`, `src/*/*.csproj`, `src/*/Program.cs`, `src/*/appsettings*.json`, `src/GeometriaFactory.Api/Composition/{CompositionRoot,TwoPhaseStartup}.cs`, `src/GeometriaFactory.Infrastructure/Time/`) y, como documento, `SDD/Docs/Unidades-Entrega/*/05-Arquitectura-Tecnica/` (Api 3.16, Web 3.10) y `Operaciones-Internas/` de la Api.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** puntos HTTP, tipos de Contracts y tabla de traducción (→ 06); entidades, casos de uso y validador (→ 05); almacén, migraciones y `StorePreparation` (→ 07); firma, cookie, límite de tasa y cabeceras (→ 08); pantallas y servicios del front (→ 09); visor por dentro y `Contrato-Componente-Visor/` (→ 10); puertas `QG-10`/`QG-11` y pruebas de arquitectura (→ 11); `Directory.Build.props`, imágenes y despliegue (→ 12); samples (→ 13); las ADR en sí (→ 15); capa de IA, sus puertos por dentro y su prueba de arquitectura (→ 20).

Rutas relativas a la raíz del repo Lab-Geometria. En el texto, «Arq-Api» abrevia `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md` y «Arq-Web» el homónimo de `GeometriaFactory-Web`; las citas van siempre con la ruta completa.

## §1 Mapa del dominio

| Grupo | Archivos | Qué hay | Sección |
| --- | --- | --- | --- |
| Solución | `GeometriaFactory.sln` (251 líneas) | 6 proyectos de producto, visor, 4 baterías, 20 samples | ver 04 §4 |
| Proyectos | 6 `.csproj` bajo `src/` | SDK, referencias, paquetes, targets del visor | ver 04 §3, §5 |
| Hosts | `src/GeometriaFactory.Api/Program.cs` (135), `src/GeometriaFactory.Web/Program.cs` (291) | tubería y registro de servicios | ver 04 §11, §12 |
| Configuración | 4 `appsettings*.json` | llaves y valores por omisión, sin secretos | ver 04 §13 |
| Composición | `CompositionRoot.cs` (362), `TwoPhaseStartup.cs` (36) | puertos, mecanismos, casos de uso, capa de IA; arranque | ver 04 §8, §9 |
| Reloj | `src/GeometriaFactory.Infrastructure/Time/UtcSystemClock.cs` (16) | único adaptador de `ISystemClock` | ver 04 §10 |
| Documentos Api | 7 `.md` de primer nivel + 13 CU y README en `Operaciones-Internas/` | arquitectura de la unidad principal | ver 04 §6, §14 |
| Documentos Web | 6 `.md` de primer nivel | arquitectura del front y del visor | ver 04 §7 |

Cambios desde la 4.0 (5f07b12 → 9cc8e3a), todos por la capa de IA (expedientes 0002 y 0004); `GeometriaFactory.Infrastructure.csproj` suma además una fijación de seguridad: `CompositionRoot.cs` (cuatro puertos nuevos y `AddAiLayer`), `GeometriaFactory.Api.csproj` (OllamaSharp, Microsoft.Extensions.AI), `GeometriaFactory.Infrastructure.csproj` (Bcl.Cryptography fijada, Extensions.AI.Abstractions, fichas embebidas), ambos `Program.cs`, ambos `appsettings.json` (sección `AI`), `Contratos-REST.md` 1.11 → 1.13 y Arq-Web 3.9 → 3.10.

## §2 Los dos ejes: unidades de entrega y proyectos de código

| Unidad de entrega | Tipo (D8) | Proyectos que agrupa | Fuente |
| --- | --- | --- | --- |
| `GeometriaFactory-Api` (principal) | `rest-api` | Api, Domain, Application, Infrastructure, Contracts | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L9-L10` |
| `GeometriaFactory-Web` | `web-monolith` | Web, Visor, Contracts | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L9-L10` |

- La integración entre unidades es de runtime (el front habla con la API por HTTP) y ordena la generación de la documentación: nivel 0 Api, nivel 1 Web (`SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L186-L196`).
- `Contracts` es el único proyecto compartido: un cambio sobre él alcanza a las dos entregas (`SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L167-L177`).
- El visor es proyecto y no unidad: produce un bundle que se copia a `wwwroot/js/`, no un artefacto desplegable (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/README.md#L15-L19`).

## §3 Los siete proyectos de código

| Proyecto | `.csproj` | SDK | Rol declarado en el `.csproj` | Fuente |
| --- | --- | --- | --- | --- |
| Domain | `src/GeometriaFactory.Domain/GeometriaFactory.Domain.csproj` | `Microsoft.NET.Sdk` | Puerta `BT-04`: cero referencias de proyecto y cero paquetes, verificado por `Domain.Tests` | `src/GeometriaFactory.Domain/GeometriaFactory.Domain.csproj#L1-L14` |
| Contracts | `src/GeometriaFactory.Contracts/GeometriaFactory.Contracts.csproj` | `Microsoft.NET.Sdk` | Puerta `BT-02`/`QG-02`: cero referencias a Domain, verificado por `Integration.Tests` | `src/GeometriaFactory.Contracts/GeometriaFactory.Contracts.csproj#L1-L15` |
| Application | `src/GeometriaFactory.Application/GeometriaFactory.Application.csproj` | `Microsoft.NET.Sdk` | Una sola dependencia (Domain); ni EF Core ni marco web | `src/GeometriaFactory.Application/GeometriaFactory.Application.csproj#L1-L17` |
| Infrastructure | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj` | `Microsoft.NET.Sdk` | Dos dependencias (Domain, Application); regla de anclaje de versiones | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L3-L17` |
| Api | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj` | `Microsoft.NET.Sdk.Web` | Tres referencias declaradas; la de Application es explícita y no transitiva | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L1-L22` |
| Web | `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj` | `Microsoft.NET.Sdk.Web` | Una referencia (Contracts); la arista hacia la Api es de runtime por `ApiBaseUrl` | `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L1-L7` |
| Visor | `visor/geometriafactory-visor.csproj` | `Microsoft.Build.NoTargets` | Nodo sin construcción .NET para que el visor figure en la solución (→ 10) | `visor/geometriafactory-visor.csproj#L1-L1` |

El marco (`net10.0`), `Nullable` y `TreatWarningsAsErrors` no están en los `.csproj` sino en `Directory.Build.props` (→ 12). Ningún `.csproj` declara `RootNamespace` distinto de su `AssemblyName`.

### §3.1 Paquetes externos

| Proyecto | Paquete | Versión | Nota | Fuente |
| --- | --- | --- | --- | --- |
| Api | `Microsoft.AspNetCore.Authentication.JwtBearer` | 10.0.11 | guardia de `CU-02` (→ 08) | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L25-L26` |
| Api | `Microsoft.AspNetCore.OpenApi` | 10.0.11 | descripción de la superficie (→ 06) | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L27-L27` |
| Api | `Microsoft.EntityFrameworkCore.Design` | 10.0.11 | sólo tiempo de diseño; `PrivateAssets=all`, fuera de la imagen | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L28-L37` |
| Api | `Scalar.AspNetCore` | 2.16.20 | explorador (→ 06) | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L38-L38` |
| Api | `OllamaSharp` | 5.5.0 | **nuevo**: adaptador concreto de `IChatClient`, elegido sólo en la composición (→ 20) | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L39-L42` |
| Api | `Microsoft.Extensions.AI` | 10.11.0 | **nuevo**: anclado para que OllamaSharp no resuelva la 10.8.0 | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L39-L43` |
| Infrastructure | `Microsoft.EntityFrameworkCore.Sqlite` | 10.0.11 | proveedor del almacén (→ 07) | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L20-L20` |
| Infrastructure | `Microsoft.IdentityModel.JsonWebTokens` | 8.22.0 | emisión del acceso firmado (→ 08) | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L21-L22` |
| Infrastructure | `Microsoft.Bcl.Cryptography` | 10.0.16 | **nuevo**: fija la transitiva vulnerable (GHSA-jhxf-6qff-p2jg); retirar cuando JsonWebTokens dependa de una versión corregida | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L23-L28` |
| Infrastructure | `Microsoft.Extensions.AI.Abstractions` | 10.11.0 | **nuevo**: sólo el contrato `IChatClient`, usado únicamente en `AI/` (→ 20) | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L29-L32` |
| Infrastructure | `Microsoft.EntityFrameworkCore.Design` | 10.0.11 | `PrivateAssets=all` | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L33-L36` |
| Domain, Contracts, Application, Web | — | — | sin `PackageReference` | sus `.csproj` (ver 04 §3) |

- **Recurso embebido nuevo en Infrastructure**: las fichas del asistente de conceptos se embeben desde `docs-as-code/ayuda/conceptos/*.md` con nombre lógico `Conceptos/<archivo>`, para que lo publicado y lo que contesta el servicio sean el mismo archivo (ARQ-4, ADR-14013; → 20, → 21) (`src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L39-L43`).
- **Web no ancla MudBlazor** (apartamiento declarado de las etapas `a` y `b`): la maqueta no usa ninguna clase de biblioteca, la etapa `b` no construye comportamiento y la versión no se puede contrastar; `PA-01`/`V-5`/`BT-02` siguen abiertos (`src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L9-L41`).

## §4 La solución y su árbol

`src/` y `tests/` son rutas de disco cuyos proyectos cuelgan de la raíz del `.sln`; `visor` y `samples` (con siete subcarpetas) son carpetas de solución (`GeometriaFactory.sln#L6-L84`, anidamiento en `GeometriaFactory.sln#L218-L247`). Formato 12.00, VS 17 (`GeometriaFactory.sln#L2-L5`).

```
GeometriaFactory.sln
├── src/ (disco)     Domain · Contracts · Application · Infrastructure · Api · Web     L6-L17
├── tests/ (disco)   Domain.Tests · Application.Tests · Integration.Tests            L18-L23
│                    E2ETests                                                         L54-L55
├── visor            geometriafactory-visor (NoTargets)                              L24-L27
└── samples          20 samples en 7 carpetas                                        L28-L85
    ├── domain          Basico · Intermedio · Avanzado
    ├── application     Basico · Intermedio · Avanzado
    ├── infrastructure  Basico · Intermedio · Avanzado
    ├── visor           Basico · Intermedio · Avanzado
    ├── api             Basico · Intermedio · Avanzado · ClienteHttpBasico
    ├── contracts       Basico · Intermedio · Avanzado
    └── web             DatosSeed
```

La capa de IA no agregó proyectos a la solución: sus piezas viven en carpetas de los proyectos existentes (`Application/Concepts`, `Infrastructure/AI`, `Infrastructure/Concepts`, `Api/Composition`; → 20), como lo muestran los `using` de la composición (`src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L1-L14`). Samples → 13; baterías → 11.

### §4.1 Dónde vive el código, por capa

Ubicación solamente (listado de las carpetas en 9cc8e3a); el contenido está en el índice que se indica.

| Proyecto | Carpetas | Remite |
| --- | --- | --- |
| Api | `Composition/` (raíz, arranque, y además `ApiDocumentation`, `ContractErrorHandler`, `ContractRateLimiting`, `CredentialAttemptThrottle`, `SecurityHeaders`, `ModelWarmupHostedService`, `OllamaRequestDefaults`); `Endpoints/` (cinco grupos más salud, prefijo, traducción, documentación de respuestas y guardia de cambio pendiente) | ver 04 §8–§9 · 06 · 08 · 20 |
| Application | `Accounts/`, `Works/`, `Concepts/`, `Ports/` (los ocho puertos de ver 04 §8.2 y sus tipos) | 05 · 08 · 20 |
| Infrastructure | `Persistence/`, `Security/`, `Figures/`, `Time/`, `AI/`, `Concepts/` | 07 · 08 · 05 · ver 04 §10 · 20 |
| Domain | `Entities/`, `Values/`, `Guards/` | 05 |
| Contracts | `Accounts/`, `Works/`, `Concepts/`, `Errors/`, `Service/` | 06 |
| Web | `Components/` (superficies), `Services/` (servicios de front), `Integration/` (salidas), `wwwroot/`, `App_Data/` | 09 · 08 |

## §5 Grafo de `ProjectReference` y orden topológico

| Proyecto | Referencia a | Fuente |
| --- | --- | --- |
| Domain | — | `src/GeometriaFactory.Domain/GeometriaFactory.Domain.csproj#L3-L7` |
| Contracts | — | `src/GeometriaFactory.Contracts/GeometriaFactory.Contracts.csproj#L3-L9` |
| Application | Domain | `src/GeometriaFactory.Application/GeometriaFactory.Application.csproj#L13-L15` |
| Infrastructure | Domain, Application | `src/GeometriaFactory.Infrastructure/GeometriaFactory.Infrastructure.csproj#L14-L17` |
| Api | Application, Infrastructure, Contracts | `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L18-L22` |
| Web | Contracts | `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L49-L51` |
| Visor | ninguna, ni hacia ni desde | `visor/geometriafactory-visor.csproj#L14-L14` |

```mermaid
flowchart LR
    Domain --> Application
    Domain --> Infrastructure
    Application --> Infrastructure
    Application --> Api
    Infrastructure --> Api
    Contracts --> Api
    Contracts --> Web
    Visor -. insumo de construcción .-> Web
    Api -. runtime HTTP, ApiBaseUrl .-> Web
```

(Flecha = «es usado por».) Siete referencias de proyecto y un insumo de construcción: ocho aristas (`SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L198-L214`).

| Nivel | Proyectos | Fuente |
| --- | --- | --- |
| 0 | Domain, Contracts, Visor | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L216-L218` |
| 1 | Application, Web | ídem |
| 2 | Infrastructure | ídem |
| 3 | Api | ídem |

- **Api declara Application aunque la reciba por Infrastructure**: `CompositionRoot` nombra los puertos, que viven en Application; es la lectura de ocho aristas de la discrepancia `X-1`, que sigue abierta en el punto de control (`src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L3-L11`).
- **Api no referencia Domain**: lo alcanza transitivamente (`src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L18-L22`).
- **Web no referencia Api ni Domain**: la arista hacia la Api es de runtime y llega por `ApiBaseUrl` (`src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L3-L7`).

### §5.1 Arista `Visor → Web`: insumo de construcción

| Pieza | Qué hace | Fuente |
| --- | --- | --- |
| Por qué en el `.csproj` | Hasta el 2026-09-12 la materializaba `scripts/build-visor.sh` invocado a mano y un clon limpio construía un front sin visor (`Web ADR-10008`) | `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L53-L60` |
| `VisorSource` | `visor/src/**/*.ts`, `package-lock.json`, `webpack.config.js`, `tsconfig.json` | `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L68-L75` |
| Target `BuildVisor` | Antes de `BeforeBuild`, incremental por `Inputs`/`Outputs`; se apaga con `-p:SkipVisorBuild=true` donde no hay Node | `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L77-L81` |
| Target `DeclareVisorAsset` | Declara el bundle y su `.map` como `Content` dentro del target, porque declarado estáticamente faltaba en la primera construcción (medido) | `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L62-L66` y `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L83-L91` |
| Target `SealVisorAsset` | Genera `VisorSeal.g.cs` con los 12 primeros hex del SHA-256 del bundle o `sin-bundle`; las páginas lo usan como `?v=<sello>`; no se usa `MapStaticAssets` porque resolvería después del guardián de aprovisionamiento | `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L93-L119` |

Bundle y `build-visor.sh` → 10 y → 12.

### §5.2 Consumidores fuera de `src/`

| Consumidor | Referencia a | Fuente |
| --- | --- | --- |
| `tests/GeometriaFactory.Domain.Tests` | Domain | `tests/GeometriaFactory.Domain.Tests/GeometriaFactory.Domain.Tests.csproj#L22-L22` |
| `tests/GeometriaFactory.Application.Tests` | Application | `tests/GeometriaFactory.Application.Tests/GeometriaFactory.Application.Tests.csproj#L22-L22` |
| `tests/GeometriaFactory.Integration.Tests` | Api, Contracts, Web | `tests/GeometriaFactory.Integration.Tests/GeometriaFactory.Integration.Tests.csproj#L32-L40` |
| `tests/GeometriaFactory.E2ETests` | ninguno (→ 11) | `tests/GeometriaFactory.E2ETests/GeometriaFactory.E2ETests.csproj` |
| `samples/{domain,application,infrastructure}/*` | Domain, Application, Infrastructure respectivamente | → 13 |
| `samples/{api,contracts,visor,web}/*` | ninguno | → 13 |

## §6 Arquitectura de la unidad `GeometriaFactory-Api`

Arq-Api: versión 3.16, `Propuesto`, 2026-09-13, 1269 líneas; cada sección repite una subsección por proyecto (Api, Domain, Application, Infrastructure), «transpuesta sin reescritura» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L1-L27`). No cambió desde la 4.0.

### §6.1 Estilo por proyecto (§2)

| Proyecto | Estilo | Propiedades | ADR (→ 15) | Fuente |
| --- | --- | --- | --- | --- |
| Api | Host delgado sobre una composición de raíz única | 6: puntos sin negocio; una composición; guardia transversal; dos traducciones; formato fijado acá; arranque en dos fases | `ADR-00001`, `00002`, `00003`, `00004`, `00006`, `00007` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L60-L71` |
| Domain | Modelo rico con invariantes, núcleo de capas hacia adentro | 4: cero dependencias (nivel 0); guardas como superficie; tiempo y unicidad por parámetro; admisibilidad única | `ADR-02001`, `02005`, `02006` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L98-L107` |
| Application | Casos de uso con inversión de dependencias | 5: una dependencia (nivel 1); puertos como frontera; autoriza y no autentica; un caso de uso, una unidad de trabajo; negativas tipadas (36 condiciones) | `ADR-04001`, `04002`, `04004`, `04005`, `04006` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L123-L133` |
| Infrastructure | Adaptadores de puerto, uno por frontera, sobre un contexto de persistencia | 5: un adaptador por puerto; la mitad no toca el almacén; unidad de trabajo por operación; se detiene y lo dice (17 condiciones); sin negocio | `ADR-06001`, `06002` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L155-L165` |

La Api hereda siete decisiones de los proyectos que ensambla y no las reabre (puertos, resultado tipado, unidad de trabajo, códigos cerrados de Contracts, formato, dirección del servicio en el front, límite de cuerpo) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L84-L96`).

### §6.2 Mapa de vistas

| Vista | Secciones | Contenido indexable | Remite |
| --- | --- | --- | --- |
| Lógica | §3.1–§3.4 (L190–L538) | Componentes; regla de dependencias; cobertura de CU (Api 12, Domain 13, Application 11, Infrastructure 10); los 15 puntos contra componente; los cuatro puertos como frontera | 05 · 06 |
| Procesos | §4 (L539–L575) | por proyecto | — |
| Despliegue | §5 (L576–L637) | por proyecto | 12 |
| Datos | §6 (L638–L678) | por proyecto | 07 |
| Transversales | §7 (L679–L750) | por proyecto | 08 |
| NFR | §8 (L751–L834) | incluye «Caudal sostenido» con las cifras del límite de tasa | 08 · 11 |
| Riesgos | §9 (L835–L907) | §9.1.1 «CORS: por qué no aplica hoy» | 08 |
| Trazabilidad | §10 (L908–L1176) | componente↔CU, 16 reglas, 9 invariantes, 3 reglas RA, 8 escenarios del validador | 05 |
| Puntos abiertos | §11 (L1177–L1247) | por proyecto | 03 |
| Control de cambios | §12 (L1248–L1269) | 2.0 a 3.16 | 16 · 17 |

Fuente de los rangos: los encabezados de `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L190-L1269`.

- Regla de dependencias de la Api: ninguna superficie depende de otra; la guardia antecede a cuatro superficies y once puntos; el traductor va después de las cinco; la composición construye el grafo y desaparece; la flecha de Web es de runtime (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L248-L257`).
- Los cuatro puertos como frontera; el de cuentas figura «sin identificador declarado en el intake» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L432-L444`), y el punto abierto `PA-01` quedó **cerrado** el 2026-08-20: el puerto se llama `IAccountRepository` (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L1219-L1219`); la vista de Infrastructure suma los dos mecanismos y la preparación del almacén (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L523-L538`).

## §7 Arquitectura de la unidad `GeometriaFactory-Web`

Arq-Web: versión 3.10, `Propuesto`, fecha de cabecera 2026-09-13, 646 líneas; subsecciones para Web y Visor (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L1-L22`).

### §7.1 Estilos (§2)

| Proyecto | Estilo | Propiedades | Fuente |
| --- | --- | --- | --- |
| Web | Monolito de presentación con render en el servidor y circuito interactivo, tres capas, cliente tipado como única salida | (1) la llamada la hace el servidor del front, `RA-01`, `ADR-10001`; (2) sin estado ni persistencia, `ADR-10002`; (3) credencial de sesión del lado del servidor, `ADR-10003`; (4) superficies → servicios de front → salidas, `ADR-10004`; (5) el bundle sólo por sus seis funciones, `ADR-10006` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L42-L52` |
| Visor | Microkernel con fachada plana, en tres capas | visualizador puro (`RA-02`, `ADR-12003`); seis funciones (`ADR-12002`); motor 3D empaquetado (`ADR-12004`); disposición derivada del índice (`ADR-12005`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L76-L86` |

Web hereda cuatro decisiones del nivel 0 (Contracts `ADR-08004`, `ADR-08005`; Visor `ADR-12003`, `ADR-12002`) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L65-L74`).

### §7.2 Componentes y vistas

| Tema | Contenido | Fuente |
| --- | --- | --- |
| Componentes de Web | 8: armazón y encaminamiento, superficies (11), representaciones reutilizadas, servicios de front, sesión y estado del circuito, cliente tipado, traductor de condiciones (17 códigos), anfitrión del visor | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L105-L118` |
| Regla de dependencias de Web | ninguna superficie invoca al cliente ni al bundle; el cliente tipado es la única salida; el traductor no habla con el servicio | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L150-L159` |
| Cobertura y superficies | 10 CU de Web; 11 superficies contra componente | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L160-L194` |
| Componentes del visor | anfitrión (fuera del proyecto), fachada, registro de instancias, lector, servicio de dibujo, motor 3D; 7 CU; qué se porta | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L195-L255` |
| Procesos a NFR | §4–§8 por proyecto | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L256-L458` |
| **§8.x nuevo (3.10)** | Pistas de IA detrás de `AI:HintsEnabled` (por omisión `false`): la pieza pública no habla con ningún modelo, pide a `POST /v1/interpretaciones/pistas` servidor a servidor (`RA-01`); texto codificado, nunca `MarkupString` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L459-L466` |
| Riesgos | §9 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L467-L491` |
| Trazabilidad | 13 restricciones transversales, 16 reglas, 3 RA; 7 garantías del visor | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L492-L596` |
| Puntos abiertos | §11 (consolidado → 03) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L597-L630` |
| Control de cambios | hasta 3.10 (2026-11-02) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L631-L646` |

Ubicación en código de las tres capas: superficies en `src/GeometriaFactory.Web/Components/`, servicios en `Services/`, salidas en `Integration/` e interop con `wwwroot/js/` (→ 09).

## §8 Composición de raíz (`CompositionRoot.cs`, CU-00010)

### §8.1 Qué declara el caso de uso

| Paso | Qué | Fuente |
| --- | --- | --- |
| 1 | Conectar los cuatro puertos con sus adaptadores | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-00010-Componer-La-Aplicacion-Y-Conectar-Los-Puertos-Con-Sus-Adaptadores.md#L54-L63` |
| 2 | Conectar los dos mecanismos que no son puertos: credenciales y acceso firmado | ídem |
| 3–4 | Tomar de configuración la ubicación del almacén (volumen, nunca dentro de la imagen) y la clave de firma (variable de entorno o archivo montado) | ídem |
| 5–6 | Conectar los casos de uso y pasar al arranque (CU-00011) | ídem |
| Fallos | Clave o almacén no provistos: la construcción no se completa y el servicio no atiende; ningún mensaje incluye la ruta ni el origen de la clave (`RA-03`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-00010-Componer-La-Aplicacion-Y-Conectar-Los-Puertos-Con-Sus-Adaptadores.md#L72-L84` |

No es un punto de acceso ni traza a necesidad de negocio: «conectar un puerto con su adaptador es construcción y no capacidad» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-00010-Componer-La-Aplicacion-Y-Conectar-Los-Puertos-Con-Sus-Adaptadores.md#L31-L39`).

### §8.2 Puertos declarados y conectados

`DeclaredPorts` y `ConnectedPorts` son las dos mitades del cuadre de `QG-10` (→ 11). En 9cc8e3a son **ocho**, cuatro más que en la 4.0 (`src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L41-L74`).

| Puerto (Application) | Adaptador (Infrastructure) | Ciclo de vida | Origen | Fuente del registro |
| --- | --- | --- | --- | --- |
| `IAccountRepository` | `EfCoreAccountRepository` | Scoped | `BT-09`, etapa `c` (→ 07) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L151-L151` |
| `ISystemClock` | `UtcSystemClock` | Singleton | `BT-12`, etapa `c` (ver 04 §10) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L152-L152` |
| `IWorkRepository` | `EfCoreWorkRepository` | Scoped | `BT-10`, etapa `e` (→ 07) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L153-L153` |
| `IFigureValidator` | `LocalFigureValidator` | Singleton (sin estado ni recursos) | `BT-16`, etapa `f` (→ 05) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L155-L158` |
| `IObservationHintWriter` | `ModelObservationHintWriter` | Scoped, por fábrica | expediente 0002, `ADR-14006` (→ 20) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L297-L303` |
| `IConceptCorpus` | `DocsAsCodeConceptCorpus` | Singleton | expediente 0004, `ADR-14013` (→ 20) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L331-L331` |
| `IConceptTraceStore` | `EfCoreConceptTraceStore` | Scoped | ídem (→ 20) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L332-L332` |
| `IConceptAnswerWriter` | `ModelConceptAnswerWriter` | sin registro propio: se construye dentro de la fábrica de `AskConceptUseCase` sólo con `ConceptsModelWriter` y cliente de modelo | ídem (→ 20) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L337-L352` |

### §8.2.1 Bloques de `AddCompositionRoot`

| Bloque | Qué registra o comprueba | Fuente |
| --- | --- | --- |
| Guarda del almacén | Sin `ConnectionStrings:Store` el arranque se detiene y nombra la llave; no hay ruta por omisión (la relativa de la etapa `d` borró datos el 2026-08-15) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L86-L108` |
| `Pooling=False` | Se agrega a la cadena si no trae `Pooling`, para que `StoreHealth` no lea un archivo borrado; costo medido p99 12,3 ms a mil trabajos contra umbral de 500 | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L110-L139` |
| Almacén | `GeometriaFactoryDbContext` (SQLite), `StorePreparation` y `StoreHealth` scoped, `TwoPhaseStartup` singleton (→ 07) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L139-L144` |
| Firma | `SigningOptions` por sección; sin `SigningKey` o con menos bytes que `AccessTokenIssuer.MinimumSigningKeySizeInBytes` el arranque se detiene; el mensaje nombra la llave, nunca el valor (→ 08) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L160-L195` |
| Mecanismos | `PasswordDerivation` (iteraciones por `PasswordDerivation:Iterations`), `AccessTokenIssuer`, `ProvisionalPasswordFactory`, todos singleton; la provisoria «no es un puerto» | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L196-L203` |
| Casos de uso de cuentas | `ConfigureAdministrator`, `ResolveSignIn`, `ChangeOwnPassword` (etapa `c`); `RegistrationPolicy` por `Registration:AdmittedEmailDomains`; `RegisterAccount`, `GovernCommissionAccounts`, `ResetStudentPassword` (etapa `d`) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L205-L217` |
| Casos de uso de trabajos | `LoadAndEditOwnWork`, `ConsultOwnWorks`, `ReviewCommissionWorks`, `DeleteWork` (etapa `e`); `ResolveWork` (`A-15`, etapa `h`) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L219-L228` |
| Capa de IA | `AddAiLayer` (ver 04 §8.3) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L230-L230` |
| Autenticación | `AddJwtBearer` con los parámetros de validación del emisor, `MapInboundClaims=false`; `AddAuthorization`; el `401` de la guardia no lleva código de contrato | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L232-L243` |

`StoreConnectionName = "Store"`; su valor llega por configuración (`src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L76-L77`).

### §8.3 Capa de IA en la composición (nuevo; detalle → 20)

| Regla | Qué hace | Fuente |
| --- | --- | --- |
| Apagada por omisión | Liga `AiOptions` desde la sección `AI`; el arranque nunca falla por esta sección (sin modelo la pieza cumple su función con plantillas) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L248-L270` |
| Cupo | `HintConcurrencyGate` singleton: uno por instancia (REQ-IA-10) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L272-L273` |
| Cliente de modelo | `IChatClient` (OllamaSharp vía `OllamaRequestDefaults`) y la precarga `ModelWarmupHostedService` sólo si `Endpoint` es absoluto http/https y hay `Model` | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L275-L288` y `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L355-L361` |
| Avisos | Dirección inválida o `KeepAlive` mal formado: aviso por stderr que nombra la llave, nunca el valor | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L282-L295` |
| Pistas | `IObservationHintWriter` y `ExplainObservationsUseCase` (con `MaxObservations`); el contenido de los mensajes va a la traza sólo en desarrollo (REQ-IA-11) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L297-L308` |
| Asistente de conceptos | `AiEnablement.Evaluate` sobre las llaves presentes; clave desconocida se avisa por nombre; `ConceptWriterSettings`; `AskConceptUseCase` con corpus, trabajos, huella, reloj y cuentas | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L313-L353` |

## §9 Arranque en dos fases (`TwoPhaseStartup.cs`, CU-00011)

| Elemento | Detalle | Fuente |
| --- | --- | --- |
| Caso de uso | Disparar la preparación del almacén antes de la primera petición y exponer `A-16` sin acceso firmado; terminación propia «arranque detenido» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-00011-Arrancar-El-Servicio-Y-Dejar-El-Almacen-En-Condiciones.md#L31-L38` |
| Condiciones | Linaje de esquema desconocido o ubicación sin escritura: no atiende; almacén caído en servicio: `503` en `A-16` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-00011-Arrancar-El-Servicio-Y-Dejar-El-Almacen-En-Condiciones.md#L73-L81` |
| Clase | `PrepareStoreAsync` abre un scope, ejecuta `StorePreparation.PrepareAsync` y publica `StoreIsPrepared`, que lee el punto de salud | `src/GeometriaFactory.Api/Composition/TwoPhaseStartup.cs#L22-L35` |
| Puertas | `QG-11` (cero peticiones con preparación incompleta), `US-27`, `US-28`; `Api ADR-07` | `src/GeometriaFactory.Api/Composition/TwoPhaseStartup.cs#L5-L12` |
| Fase 1 en `Program.cs` | Omitida si `EF.IsDesignTime` (para que `scripts/migrate.sh` genere sin aplicar) | `src/GeometriaFactory.Api/Program.cs#L25-L35` |
| Fallo | Atrapa `InvalidOperationException`, traza al registro «Arranque», causa e indicación al operador por stderr, `return 78` (`EX_CONFIG`) en lugar de dejar escapar la excepción (cambio del 2026-08-30) | `src/GeometriaFactory.Api/Program.cs#L36-L64` |
| Fase 2 | Recién entonces la tubería y `RunAsync` | `src/GeometriaFactory.Api/Program.cs#L67-L127` |

Preparación por dentro (CU-06010, `StorePreparation`) → 07. El front no tiene arranque en dos fases: no tiene almacén (`ADR-10002`).

## §10 Reloj del sistema (CU-06009)

| Elemento | Detalle | Fuente |
| --- | --- | --- |
| Propósito | Devolver el momento actual, sello de alta, modificación y desenlace; es puerto para que los sellos sean verificables en prueba; no se mezcla con la `Fecha` que declara el alumno | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06009-Proveer-El-Sello-Del-Reloj-Del-Sistema.md#L32-L39` |
| Flujo | El consumidor pide; se devuelve el reloj del anfitrión | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06009-Proveer-El-Sello-Del-Reloj-Del-Sistema.md#L51-L55` |
| Adaptador | `UtcSystemClock.UtcNow => DateTimeOffset.UtcNow`; siempre UTC (`RC-06`); «el doble de prueba reemplaza a este adaptador y a nadie más» | `src/GeometriaFactory.Infrastructure/Time/UtcSystemClock.cs#L5-L16` |
| Registro | `AddSingleton<ISystemClock, UtcSystemClock>()` | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L152-L152` |
| Consumidores nuevos | `AskConceptUseCase` recibe `ISystemClock` | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L351-L351` |

El front usa otro reloj, `TimeProvider.System`, que no es el puerto (`src/GeometriaFactory.Web/Program.cs#L170-L170`).

## §11 `src/GeometriaFactory.Api/Program.cs`

Host delgado: «no decide nada»; la composición vive en `Composition/` (`src/GeometriaFactory.Api/Program.cs#L5-L6`).

| Orden | Paso | Remite | Fuente |
| --- | --- | --- | --- |
| Servicios | `AddCompositionRoot`, `AddContractRateLimiting`, `AddApiDocumentation`, `AddExceptionHandler<ContractErrorHandler>` | ver 04 §8 · 08 · 06 | `src/GeometriaFactory.Api/Program.cs#L10-L21` |
| Fase 1 | `TwoPhaseStartup` con salida 78 | ver 04 §9 | `src/GeometriaFactory.Api/Program.cs#L25-L65` |
| 1 | `UseExceptionHandler`, primero para atrapar fallos de enlace | 06 | `src/GeometriaFactory.Api/Program.cs#L67-L72` |
| 2 | `UseForwardedHeaders`, antes de todo lo que mire el origen | 08 | `src/GeometriaFactory.Api/Program.cs#L74-L78` |
| 3 | `UseSecurityHeaders` (mesa 2026-09-15, D-3) | 08 | `src/GeometriaFactory.Api/Program.cs#L80-L81` |
| 4 | `UseRouting` → `UseAuthentication` | 08 | `src/GeometriaFactory.Api/Program.cs#L83-L84` |
| 5 | `UseRateLimiter`, después de autenticar y antes de autorizar | 08 | `src/GeometriaFactory.Api/Program.cs#L86-L92` |
| 6 | `UseAuthorization` → `PendingPasswordChangeGuard` como intermediario | 08 · 06 | `src/GeometriaFactory.Api/Program.cs#L94-L100` |
| Mapeo | `MapApiDocumentation`; `MapHealthEndpoint` fuera del prefijo (única ruta sobre `app`) | 06 | `src/GeometriaFactory.Api/Program.cs#L102-L106` |
| Grupo `/v1` | `MapGroup(ContractRoutePrefix.Value)` con `ContractPolicy`; cinco grupos: autenticación, cuentas, cuentas de la comisión, trabajos y **conceptos (nuevo)** | 06 · 20 | `src/GeometriaFactory.Api/Program.cs#L108-L123` |
| Visibilidad | `public partial class Program` para que `Integration.Tests` levante la app real | 11 | `src/GeometriaFactory.Api/Program.cs#L129-L135` |

## §12 `src/GeometriaFactory.Web/Program.cs`

| Orden | Paso | Remite | Fuente |
| --- | --- | --- | --- |
| Primero | `StartupObservations` y su proveedor de logging (mesa 2026-09-01-C, `AB-2`) | 09 | `src/GeometriaFactory.Web/Program.cs#L10-L17` |
| Servicios | `AddRazorComponents().AddInteractiveServerComponents()` | 09 | `src/GeometriaFactory.Web/Program.cs#L19-L20` |
| Claves | Directorio por `DataProtection:KeysDirectory` (por omisión `App_Data/claves`); sonda de escritura que detiene el arranque; `PersistKeysToFileSystem` + `SetApplicationName`; claves sin cifrar como apartamiento declarado; `DataProtectionState` | 08 | `src/GeometriaFactory.Web/Program.cs#L62-L105` |
| Sesión | `AddCascadingAuthenticationState`; cookie `HttpOnly`, `SameSite=Strict`, `Secure` salvo en desarrollo, 8 h deslizante, desvíos a `/ingreso`; `SessionTokenStore` y `PendingCredentialChangeStore` singleton | 08 | `src/GeometriaFactory.Web/Program.cs#L107-L151` |
| Estado | `ProvisioningStateProbe`, `VersionIdentity`, `TimeProvider.System`, `DataServiceReachability`, `HttpContextAccessor` | 09 · 12 | `src/GeometriaFactory.Web/Program.cs#L153-L173` |
| Proxies | `ForwardedHeadersOptions` con redes de `ForwardedHeaders:KnownNetworks`; una red fuera de CIDR detiene el arranque (el ejemplo del comentario es una dirección de red, no se transcribe) | 08 | `src/GeometriaFactory.Web/Program.cs#L174-L198` |
| Salidas | `BrowserOriginForwardingHandler`, `SessionState`; `ApiBaseUrl` obligatorio; `AddHttpClient<DataServiceClient>` con `RequestTimeout` | 09 | `src/GeometriaFactory.Web/Program.cs#L199-L215` |
| **Nuevo** | Cliente con nombre `DataServiceClient.HintsClientName`, plazo `HintsRequestTimeout`, mismo origen reenviado (G1, mesa UX 2026-11-03) | 09 · 20 | `src/GeometriaFactory.Web/Program.cs#L217-L224` |
| Plazos | Los dos plazos del front valen 10 s y quedan por encima del tope de pistas de la Api (`AI:TimeoutSeconds`, 8 s): el servicio corta primero y devuelve la plantilla; lo fija `HintsTimeoutTests` | 09 · 20 | `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L95-L103`, `src/GeometriaFactory.Web/Integration/DataServiceClient.cs#L131-L135`, `src/GeometriaFactory.Api/appsettings.json#L20-L20` |
| Arranque | Cierra la ventana de observaciones en `ApplicationStarted` | 09 | `src/GeometriaFactory.Web/Program.cs#L226-L231` |
| Tubería | `UseForwardedHeaders` → `UseSecurityHeaders` → `UseStatusCodePagesWithReExecute("/no-encontrado")` → `UseStaticFiles` → `UseRouting` | 08 · 09 | `src/GeometriaFactory.Web/Program.cs#L233-L246` |
| Guardianes | `ProvisioningGateMiddleware` (guardián 1) → autenticación/autorización → `UnrestorableSessionMiddleware` → `PanelSessionGateMiddleware` (guardián 2) → `StaleFormMiddleware` → `UseAntiforgery` | 08 · 09 | `src/GeometriaFactory.Web/Program.cs#L248-L286` |
| Mapeo | `MapRazorComponents<App>().AddInteractiveServerRenderMode()` y `RunAsync` | 09 | `src/GeometriaFactory.Web/Program.cs#L288-L291` |

## §13 `appsettings*.json`

| Archivo | Llaves | Notas | Fuente |
| --- | --- | --- | --- |
| Api `appsettings.json` | `RateLimiting` (60 s; 60 por persona; 1200 por origen; 600 canjes por origen; 10 fallos por cuenta en 900 s) | sin ruta del almacén a propósito: llega por `ConnectionStrings__Store`; redes de proxies por `ForwardedHeaders__KnownNetworks__0` | `src/GeometriaFactory.Api/appsettings.json#L2-L11` |
| ídem | `Registration:AdmittedEmailDomains` vacío = cualquier dominio (`Api ADR-00012`) | se declaran con `Registration__AdmittedEmailDomains__0…` | `src/GeometriaFactory.Api/appsettings.json#L12-L15` |
| ídem, **nuevo** | `AI`: `Endpoint` y `Model` vacíos, `TimeoutSeconds` 8, `MaxObservations` 5, `KeepAlive` 30m, `HintsEnabled`, `ConceptsEnabled`, `ConceptsModelWriter` en `false` | la dirección del servidor de modelos llega por `AI__Endpoint`; claves leídas listadas en `deploy/manifiesto-claves-ia.json` (→ 20, → 12) | `src/GeometriaFactory.Api/appsettings.json#L16-L26` |
| ídem | `Logging`, `AllowedHosts` | — | `src/GeometriaFactory.Api/appsettings.json#L27-L34` |
| Api `appsettings.Development.json` | `Kestrel:Endpoints:Http:Url` escuchando en todas las interfaces, puerto 5080; `Microsoft.AspNetCore` en `Information` | — | `src/GeometriaFactory.Api/appsettings.Development.json#L1-L15` |
| Web `appsettings.json` | `ApiBaseUrl` del contenedor de desarrollo (localhost, puerto 5080); la real no se versiona | → 12 | `src/GeometriaFactory.Web/appsettings.json#L2-L3` |
| ídem, **nuevo** | `AI:HintsEnabled` y `AI:ConceptsEnabled` en `false`; se encienden con `AI__…=true`, el asistente en Web y en el servicio; «fusionar no lo enciende» | → 20 | `src/GeometriaFactory.Web/appsettings.json#L4-L9` |
| Web `appsettings.Development.json` | Kestrel en todas las interfaces, puerto 5090 | — | `src/GeometriaFactory.Web/appsettings.Development.json#L1-L9` |

Configuración por entorno y despliegue → 12.

## §14 Documentos de `05-Arquitectura-Tecnica` y operaciones internas

### §14.1 Api

| Documento | Versión · estado · fecha | Qué cubre | Remite | Fuente |
| --- | --- | --- | --- | --- |
| `README.md` | 2.4 · Aprobado · 2026-08-16 | Inventario consolidado del 2026-08-16, punto de entrada, ADR vigentes (12 del host), artefactos omitidos | 15 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/README.md#L15-L97` |
| `Arquitectura-Unidad-Entrega.md` | 3.16 · Propuesto · 2026-09-13 | ver 04 §6 | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L1-L14` |
| `Contratos-Abstractions.md` | 2.1 · Propuesto · 2026-08-16 | Operaciones (cara de arriba, §8), puertos (cara de abajo, §9), cuatro comprobaciones por operación (§10), esquemas por frontera (§11); Domain no aparece por diseño | 05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-Abstractions.md#L16-L32` y `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-Abstractions.md#L306-L390` |
| `Contratos-REST.md` | **1.13** · Aprobado · 2026-11-11 | Superficie HTTP; suma `IA-V1` (`POST /v1/interpretaciones/pistas`, 1.12) e `IA-V3` (`POST /v1/conceptos/consultas`, 1.13): 19 puntos, 18 bajo `/v1/` y `/salud` exento | 06 · 20 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L96-L126` |
| `Decisiones-Arquitectura.md` | 2.4 · Propuesto · 2026-08-16 | Índice de ADR por capa y categorías vacías | 15 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L1-L30` |
| `Flujo-Ejecucion.md` | 1.1 · Aprobado · 2026-08-10 | En realidad el flujo del **validador de figuras** (Infrastructure): siete pasos, tres terminaciones, tabla de derivación | 05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Flujo-Ejecucion.md#L1-L111` |
| `Modelo-Datos-Logico.md` | 1.1 · Aprobado · 2026-08-10 | Modelo lógico de Infrastructure: cinco tablas, índices, restricciones, transformación inicial | 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Modelo-Datos-Logico.md#L32-L186` |
| `Adrs/` | 31 archivos `ADR-*` (00001–00012, 02001–02006, 04001–04006, 06001–06007) | — | 15 | listado de la carpeta |

### §14.2 Operaciones internas de la Api

Trece documentos que fueron casos de uso de Infrastructure y Api en `02-Especificacion-Funcional`; «no son casos de uso de esta unidad»: describen operaciones que ninguna persona ejecuta, con su identificador original (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/README.md#L12-L48`). Todos tienen once secciones numeradas (propósito … control de cambios); los diez `CU-06…` suman una §17 «Compatibilidad de la superficie pública» (por ejemplo `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06009-Proveer-El-Sello-Del-Reloj-Del-Sistema.md#L105-L107`).

| CU | Operación | Índice que la desarrolla | Propósito |
| --- | --- | --- | --- |
| CU-00009 | Traducir el motivo del contrato a respuesta de protocolo | 06 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-00009-Traducir-El-Motivo-Del-Contrato-A-Respuesta-De-Protocolo.md#L31-L43` |
| CU-00010 | Componer la aplicación | ver 04 §8 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-00010-Componer-La-Aplicacion-Y-Conectar-Los-Puertos-Con-Sus-Adaptadores.md#L31-L40` |
| CU-00011 | Arrancar el servicio | ver 04 §9 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-00011-Arrancar-El-Servicio-Y-Dejar-El-Almacen-En-Condiciones.md#L31-L38` |
| CU-06001 | Interpretar el texto y reconstruir las piezas | 05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06001-Interpretar-El-Texto-Original-Y-Reconstruir-Las-Piezas.md#L32-L39` |
| CU-06002 | Verificar declarados contra derivados | 05 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06002-Verificar-Los-Valores-Declarados-Contra-Los-Derivados.md#L32-L39` |
| CU-06003 | Guardar y recuperar trabajos | 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06003-Guardar-Y-Recuperar-Los-Trabajos.md#L32-L39` |
| CU-06004 | Borrado físico y arrastre de la baja | 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06004-Ejecutar-El-Borrado-Fisico-Y-El-Arrastre-De-La-Baja.md#L32-L39` |
| CU-06005 | Guardar y recuperar cuentas | 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06005-Guardar-Y-Recuperar-Las-Cuentas-De-La-Comision.md#L32-L39` |
| CU-06006 | Derivar contraseña y verificar credencial | 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06006-Derivar-La-Contrasena-Y-Verificar-Una-Credencial.md#L32-L39` |
| CU-06007 | Producir la provisoria del reseteo | 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06007-Producir-La-Contrasena-Provisoria-Del-Reseteo.md#L32-L41` |
| CU-06008 | Emitir el acceso firmado | 08 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06008-Emitir-El-Acceso-Firmado.md#L32-L39` |
| CU-06009 | Proveer el sello del reloj | ver 04 §10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06009-Proveer-El-Sello-Del-Reloj-Del-Sistema.md#L32-L39` |
| CU-06010 | Preparar el almacén al arrancar | 07 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-06010-Preparar-El-Almacen-Al-Arrancar.md#L32-L39` |

`CU-00012` (colección de peticiones) no está acá: es un sample (→ 13) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/README.md#L47-L48`).

### §14.3 Web

| Documento | Versión · estado · fecha | Qué cubre | Remite | Fuente |
| --- | --- | --- | --- | --- |
| `README.md` | 2.1 · Aprobado · 2026-09-12 | Consolidación del 2026-08-16 con Visor; punto de entrada (pieza pública, anfitrión del bundle, nivel 1); omitidos | 15 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/README.md#L15-L77` |
| `Arquitectura-Unidad-Entrega.md` | 3.10 · Propuesto · 2026-09-13 | ver 04 §7 | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L1-L14` |
| `Contratos-Abstractions.md` | 1.1 · Aprobado · 2026-08-10 | Superficie pública del **Visor**: `inicializar`, `cargarJson`, `seleccionarPieza`, `redimensionar`, `destruir`, `establecerMovimiento`; esquemas, errores, versionado | 10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contratos-Abstractions.md#L48-L66` |
| `Decisiones-Arquitectura.md` | 2.3 · Propuesto · 2026-10-27 | ADR de Web (10001–10010) y Visor (12001–12006) | 15 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Decisiones-Arquitectura.md#L34-L65` |
| `Extensibilidad.md` | 1.1 · Aprobado · 2026-08-10 | El punto de extensión del producto es la fachada del visor (intake §18), ejercido por el sample S-1; reemplazables: motor 3D, capa 3, forma del identificador; no: disposición, seis funciones, siete garantías, siete códigos | 10 · 13 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Extensibilidad.md#L33-L56` |
| `Flujo-Ejecucion.md` | 1.1 · Aprobado · 2026-08-10 | Flujo del **Visor**: ciclo de vida, canalización de dibujo, bucle, liberación | 10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Flujo-Ejecucion.md#L27-L121` |
| `Adrs/` | 16 archivos `ADR-*` | — | 15 | listado de la carpeta |
| `Contrato-Componente-Visor/` | 8 archivos | — | 10 | listado de la carpeta |

La Api no tiene `Extensibilidad.md`: la sustitución de adaptadores se apoya en los puertos (ver 04 §8.2); su README lo omite por `tiene_extensibilidad=false` (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/README.md#L95-L95`).

## §15 Divergencias y no verificable

| # | Tipo | Hallazgo | Citas |
| --- | --- | --- | --- |
| D1 | Divergencia doc–código | La composición declara y conecta **ocho** puertos y la prueba de `QG-10` exige ocho; Arq-Api §2.2 (Api) dice que conecta «**exactamente cuatro**», `Contratos-Abstractions.md` §9 y CU-00010 hablan de «los cuatro», y `Pipeline-CI-CD.md` sigue fijando `QG-10` en «4 de 4» | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L45-L74`, `tests/GeometriaFactory.Integration.Tests/CompositionGateTests.cs#L36-L50`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L90-L90`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-Abstractions.md#L332-L332`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/CU-00010-Componer-La-Aplicacion-Y-Conectar-Los-Puertos-Con-Sus-Adaptadores.md#L56-L56`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L58-L58` |
| D2 | Comentario obsoleto | Junto a la lista de ocho, los comentarios de `CompositionRoot.cs` dicen que `QG-10` exige «4 de 4», «3 de 4 puertos» (etapa `e`), «Los cuatro puertos del producto», «Tres de cuatro» y «los puertos del producto siguen siendo cuatro»; también los `.csproj` de Api («nombra los cuatro puertos») y Application («los cuatro puertos de `Ports/`», que hoy tiene ocho interfaces) | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L22-L31`, `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L42-L43`, `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L146-L150`, `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L200-L202`, `src/GeometriaFactory.Api/GeometriaFactory.Api.csproj#L7-L8`, `src/GeometriaFactory.Application/GeometriaFactory.Application.csproj#L4-L5` |
| D3 | Divergencia doc–doc | Arq-Api cuenta 15 puntos (el README de 05 dice quince y diez códigos); `Contratos-REST.md` 1.13 cuenta 19, pero los encabezados de su §3 y §3.1 siguen diciendo «los diecisiete» y «dieciséis bajo `/v1/` y una exenta»; `Program.cs` mapea cinco grupos | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L297-L297`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/README.md#L53-L53`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L75-L75`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L109-L109`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L126-L126`, `src/GeometriaFactory.Api/Program.cs#L119-L123` |
| D4 | Documento desactualizado | `Contratos-Abstractions.md` (2.1, 2026-08-16) sigue presentando el repositorio de cuentas «sin identificador declarado», y el cuerpo de Arq-Api deja el nombre «al punto de control de la etapa `a`»; pero el §11 de Arq-Api cerró `PA-01` el 2026-08-20 con `IAccountRepository`, que es el nombre del código. No es una divergencia con el código: es el cierre sin propagar | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-Abstractions.md#L121-L121`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-Abstractions.md#L339-L339`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L441-L443`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L1219-L1219`, `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L47-L47` |
| D5 | Inventario contradictorio | README de la Api: su §0 dice 27 ADR y 14 documentos en `Operaciones-Internas/` (son 13 CU más el README, y el README de esa carpeta dice «trece»); §2 y §3, doce ADR (las del host); la carpeta tiene 31. La tabla de §0 lista `Flujo-Ejecucion.md` y `Modelo-Datos-Logico.md` y §6 los da por omitidos, aunque existen; §6 dice que `_legacy/` «no existe» y hay uno con 6 archivos | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/README.md#L22-L36`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/README.md#L47-L54`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/README.md#L88-L96`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/README.md#L14-L14` |
| D6 | Inventario contradictorio | README de Web: siete ADR (hay 16), omite `Flujo-Ejecucion.md` y `Extensibilidad.md` (existen, del Visor) y `_legacy/` «no existe» (hay 3 archivos) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/README.md#L30-L37`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/README.md#L68-L77` |
| D7 | Fecha no actualizada | Arq-Web pasó a 3.10 el 2026-11-02 y la cabecera sigue en 2026-09-13; en `Contratos-REST.md` la fila 1.13 precede a la 1.12 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L6-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L646-L646`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L340-L341` |
| D8 | Divergencia manifiesto–código | El manifiesto declara Web «con MudBlazor»; el `.csproj` no lo referencia y declara el apartamiento | `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md#L142-L154`, `src/GeometriaFactory.Web/GeometriaFactory.Web.csproj#L9-L13` |
| D9 | Contradicción interna | Arq-Web §2.1 ubica la credencial de sesión «en el estado del circuito»; §3.1 y `Program.cs` la ponen en un almacén con alcance de aplicación (`SessionTokenStore` singleton) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L50-L50`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L115-L115`, `src/GeometriaFactory.Web/Program.cs#L145-L147` |
| D10 | Numeración vieja | `UtcSystemClock` se rotula «CU-09» (hoy `CU-06009`) | `src/GeometriaFactory.Infrastructure/Time/UtcSystemClock.cs#L5-L6` |
| D11 | Nombre engañoso | Los dos `Flujo-Ejecucion.md` no describen una petición sino el validador (Api) y el visor (Web); el flujo HTTP se lee en los `Program.cs` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Flujo-Ejecucion.md#L1-L1`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Flujo-Ejecucion.md#L1-L1` |
| D12 | Encabezados repetidos | Arq-Api reusa números «2.1/2.2» y «3.1–3.4» dentro de cada proyecto, de modo que «§2.2» o «§3.4» son ambiguos sin el proyecto | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L60-L98` |
| D13 | Comentario obsoleto | El encabezado de `CompositionRoot` dice que sin clave de firma «el servicio arranca y no emite ningún acceso»; el código del mismo archivo detiene el arranque sin la clave o con una clave corta | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L33-L37`, `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L179-L192` |
| D14 | Comentario obsoleto | «NO ENTRA `Application CU-05` … consume el puerto de validación, que sigue sin conectar»: el validador ya se registra unas líneas antes | `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L219-L221`, `src/GeometriaFactory.Api/Composition/CompositionRoot.cs#L158-L158` |
| D15 | Hueco documental | Arq-Api 3.16 (2026-09-13) no menciona la capa de IA: ni los cuatro puertos nuevos ni `IA-V1`/`IA-V3`. Arq-Web 3.10 documenta las pistas (§8.x) pero no el asistente de conceptos, aunque Web lee `AI:ConceptsEnabled` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L1-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md#L459-L466`, `src/GeometriaFactory.Web/appsettings.json#L5-L9`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md#L340-L340` |

**Comprobado al verificar** (antes figuraba como no verificado):
- Los mensajes de arranque detenido de la Api no llevan la ruta del almacén, como exigen CU-00010 y CU-00011: los tres `InvalidOperationException` de `StorePreparation` nombran la causa sin ruta, y `Program.cs` agrega una indicación genérica (`src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L69-L74`, `src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs#L95-L111`, `src/GeometriaFactory.Api/Program.cs#L55-L58`; → 07).
- El plazo del cliente de pistas (10 s) queda por encima del tope de la Api (8 s); ver 04 §12, fila «Plazos».
- La prueba de `QG-10` cuenta ocho puertos; ver D1.

**No verificado:** que lo que la Api escribe en el registro «Arranque» (la excepción completa, con `InnerException`) tampoco contenga la ruta: depende del mensaje del proveedor de SQLite, que no se ejerció (`src/GeometriaFactory.Api/Program.cs#L52-L53`).

## §16 Fuentes

- `GeometriaFactory.sln`
- `src/*/*.csproj`
- `src/*/Program.cs`
- `src/*/appsettings*.json`
- `src/GeometriaFactory.Api/Composition/CompositionRoot.cs`
- `src/GeometriaFactory.Api/Composition/TwoPhaseStartup.cs`
- `src/GeometriaFactory.Infrastructure/Time/*.cs`
- `SDD/Docs/Unidades-Entrega/*/05-Arquitectura-Tecnica/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/05-Arquitectura-Tecnica/Operaciones-Internas/*.md`
- `SDD/Docs/Unidades-Entrega/*/05-Arquitectura-Tecnica/_legacy/**` (6 archivos en Api y 3 en Web; no se indexan → 17)
- Consultados como apoyo, de otros dominios: `SDD/Intake/PRODUCT-MANIFEST-Fabrica-De-Geometria.md`, `visor/geometriafactory-visor.csproj`, `tests/*/*.csproj`, `tests/GeometriaFactory.Integration.Tests/CompositionGateTests.cs`, `src/GeometriaFactory.Web/Integration/DataServiceClient.cs`, `src/GeometriaFactory.Infrastructure/Persistence/StorePreparation.cs`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md`
