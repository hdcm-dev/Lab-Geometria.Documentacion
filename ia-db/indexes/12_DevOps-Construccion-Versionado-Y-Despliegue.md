# 12 · DevOps: construcción, configuración, versionado, imágenes y despliegue

> **Propósito:** ubicar cómo se construye, se configura, se versiona, se empaqueta en imágenes y se despliega Lab-Geometria (Fábrica de Geometría): propiedades comunes, guiones de construir y correr, imágenes de `deploy/`, los cinco flujos de GitHub Actions, el entorno de desarrollo y el corpus `09-Devops` de las dos unidades de entrega.
> **Fuente primaria:** el código de construcción y despliegue (`Directory.Build.props`, `scripts/build*.sh`, `scripts/run-*.sh`, `deploy/`, `.github/workflows/`, `.devcontainer/`, `.config/`, `.gitignore`); el corpus que lo norma está en `SDD/Docs/Unidades-Entrega/*/09-Devops/`.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** la configuración de `appsettings*.json` y los proyectos (→ 04), la superficie HTTP, OpenAPI y `/v1/` (→ 06), el almacén y sus guiones de respaldo (→ 07), clave de firma, límites y cabeceras reenviadas como mecanismo (→ 08), el front por dentro (→ 09), el bundle del visor por dentro (→ 10), las puertas, `verify-*`, `test.sh`, `coverage.sh` y `assert-build-fresh.sh` (→ 11), la capa de IA (→ 20), el flujo de docs y el portal en detalle (→ 21), las versiones `_legacy/` (→ 17).

---

## §1 Mapa de archivos

```
Directory.Build.props            ← propiedades comunes a toda la solución + MinVer
.config/dotnet-tools.json        ← herramienta local dotnet-ef 10.0.11
.devcontainer/devcontainer.json  ← entorno único de desarrollo (.NET 10 + Node 22)
.gitignore                       ← base VisualStudio + bloques propios (bundle, almacén, claves, E2E)
.publish-web-offline.htm         ← página «Actualizando el laboratorio» (una línea; nada la referencia)
scripts/
  build.sh                       ← restore + build Release de GeometriaFactory.sln
  build-visor.sh                 ← ciclo corto del visor: npm ci → build → copia a wwwroot/js
  run-api.sh / run-web.sh        ← levantar cada pieza en desarrollo (Debug declarado)
deploy/
  Dockerfile                     ← imagen del servicio de datos (Api)
  Dockerfile.web                 ← imagen del front (Web) con etapa del visor
  compose.yaml                   ← composición de VERIFICACIÓN (PT-04), no de despliegue
  e2e/Dockerfile                 ← imagen de la corrida E2E (Playwright + .NET 10)
  manifiesto-claves-ia.json      ← claves AI__* que lee el código (nuevo desde la 4.0; → 20)
.github/workflows/
  ci.yml                         ← puertas en todo cambio
  e2e.yml                        ← sólo banco local desde el PR #273
  deploy-front-ftp.yml           ← canal alternativo FTP (manual)
  docs.yml / docs-programado.yml ← compuerta de docs y carril semanal de enlaces (nuevos; → 21)
SDD/Docs/Unidades-Entrega/{GeometriaFactory-Api,GeometriaFactory-Web}/09-Devops/
```

| Grupo | Archivos | Líneas | Nota |
|---|---:|---:|---|
| Raíz (`Directory.Build.props`, `.gitignore`, `.publish-web-offline.htm`) | 3 | 545 | — |
| `.config/`, `.devcontainer/` | 2 | 35 | — |
| `scripts/` del dominio | 4 | 192 | Los demás guiones de `scripts/` → 07, 11, 21 |
| `deploy/` | 5 | 368 | `manifiesto-claves-ia.json` entró después de 5f07b12 |
| `.github/workflows/` | 5 | 795 | `docs.yml` y `docs-programado.yml` entraron después de 5f07b12 |
| `09-Devops` vivo (Api 6 + Web 7) | 13 | 4 607 | — |
| `09-Devops/_legacy/` (Api 9 + Web 7) | 16 | 5 927 | Sólo ubicación (→ 17) |

Cambios desde la 4.0 (5f07b12 → 9cc8e3a): modificados `ci.yml`, `deploy-front-ftp.yml`, `e2e.yml`, Api `Entornos-Deploy.md` y Web `Pipeline-CI-CD.md`; agregados `docs.yml`, `docs-programado.yml` y `deploy/manifiesto-claves-ia.json`. Nada se borró.

---

## §2 `Directory.Build.props`

Apartamiento **AP-01** del árbol del intake §16: las propiedades viven una sola vez para toda la solución (`Directory.Build.props#L3-L8`).

| Propiedad | Valor | Motivo declarado | Cita |
|---|---|---|---|
| `TargetFramework` | `net10.0` | — | `Directory.Build.props#L10-L15` |
| `LangVersion` / `Nullable` / `ImplicitUsings` | `latest` / `enable` / `enable` | — | `Directory.Build.props#L10-L15` |
| `InvariantGlobalization` | `true` | — | `Directory.Build.props#L10-L15` |
| `TreatWarningsAsErrors` + `WarningsAsErrors` vacío | `true` | Puerta **QG-01**: cero advertencias, no se arrastran | `Directory.Build.props#L17-L20` |
| `AnalysisLevel` | `latest` | — | `Directory.Build.props#L17-L20` |
| `RestoreLockedMode` | `false` | «Regla de anclaje de versiones (intake, encabezado de la Parte C)» | `Directory.Build.props#L22-L24` |
| `Deterministic` / `GenerateDocumentationFile` | `true` / `false` | — | `Directory.Build.props#L25-L27` |
| `PackageReference MinVer` | `8.0.0`, `PrivateAssets="All"` | Decisión **D-03** de la mesa 2026-09-12; cierra PA-06 (Application) y PA-04 (Domain) | `Directory.Build.props#L29-L34`, `Directory.Build.props#L54-L56` |
| `MinVerTagPrefix` | `v` | Prefijo de `Estrategia-Versionado.md` §3.b | `Directory.Build.props#L58-L60` |

Cómo calcula MinVer, según el comentario (`Directory.Build.props#L35-L48`):

| Caso | Resultado |
|---|---|
| Commit etiquetado `v<MAJOR>.<MINOR>.<PATCH>` | Versión limpia |
| Commit sin etiqueta | Sube PATCH y agrega `-alpha.0.<altura>` (ejemplo: `0.8.1-alpha.0.134`, 2026-09-12); no es canal de anticipo |
| Clon superficial sin etiquetas | `0.0.0-alpha.0.<n>` sin fallar: por eso `ci.yml` pide `fetch-depth: 0` y los Dockerfile completan el historial |
| SHA | `AssemblyInformationalVersion = <versión>+<sha>`, puesto por el SDK con `-p:SourceRevisionId` de los dos Dockerfile |

Incoherencia interna: la cabecera habla de «los seis proyectos .NET» (`Directory.Build.props#L5-L7`) y el comentario de MinVer de «los treinta y un proyectos de la solución» (`Directory.Build.props#L50-L52`). El recuento de proyectos → 04.

---

## §3 Guiones de construir y correr

| Guion | Qué hace | Configuración | Cita |
|---|---|---|---|
| `scripts/build.sh` | `dotnet restore` + `dotnet build GeometriaFactory.sln --configuration Release --no-restore` | `Release` declarado | `scripts/build.sh#L17-L28` |
| `scripts/build-visor.sh` | En `visor/`: `npm ci` (o `npm install` con aviso si falta `package-lock.json`), `npm run build`, copia `dist/geometriafactory-visor.js` (+ `.map`) a `src/GeometriaFactory.Web/wwwroot/js/` | — | `scripts/build-visor.sh#L8-L33` |
| `scripts/run-api.sh` | Resuelve el almacén (`store-path.sh`, → 07), exige `AccessToken__SigningKey` y hace `dotnet run` del Api | `Debug` por omisión vía `GF_CONFIGURATION`; `ASPNETCORE_ENVIRONMENT=Development` | `scripts/run-api.sh#L50-L96` |
| `scripts/run-web.sh` | `dotnet run` del front | `Debug` por omisión vía `GF_CONFIGURATION` | `scripts/run-web.sh#L25-L35` |

### §3.1 Reglas que los guiones declaran

| Regla | Contenido | Cita |
|---|---|---|
| La configuración se declara en los dos lados | `build.sh` produce `Release` y todo lo que levanta, prueba o publica esa salida dice `Release`; el control es `scripts/verify-explicit-configuration.sh` (→ 11) | `scripts/build.sh#L8-L16` |
| El bundle no lo genera `build.sh` | Lo genera el target `BuildVisor` de `GeometriaFactory.Web.csproj` (`Web ADR-10008`; ver 04 §5.1) | `scripts/build.sh#L21-L23` |
| `build-visor.sh` corre en el contenedor de desarrollo | El host no tiene kit de desarrollo | `scripts/build-visor.sh#L2-L7` |
| Asimetría deliberada | Los `run-*` usan `Debug` (decisión del PO); `verify-stage-c.sh` y `verify-navigation.sh` siguen en `Release` porque miden lo que se despliega; «que nadie la corrija por simetría» | `scripts/run-api.sh#L8-L26`, `scripts/run-web.sh#L10-L24` |
| Sin clave no arranca | Sin `AccessToken__SigningKey` el guion sale con 1 y explica que la guardia de `CompositionRoot` detiene el arranque; no se genera una clave al vuelo | `scripts/run-api.sh#L67-L92` |
| `run-web.sh` sin base | Marcado **[PROPUESTA SIN BASE DECLARADA]**: el intake §16 lo enumera sin contenido (`Plan-Etapa-A.md` §4) | `scripts/run-web.sh#L2-L6` |

`scripts/run-api.sh` conserva en comentario la receta del contenedor de desarrollo `gf-back` (red `gfnet`, montaje `/datos`, puerto 5080, `dotnet run -c Debug --no-build`) con una ruta absoluta del anfitrión del PO, que este índice no transcribe (`scripts/run-api.sh#L28-L49`); según el contrato de agentes, `gf-back` ya no corre (ver D-16). El punto de montaje se llama `/datos` a propósito, igual que el volumen de `deploy/Dockerfile`.

---

## §4 Configuración por entorno (lo que toca al despliegue)

Los valores por omisión de `appsettings*.json` y su lectura → 04; la semántica de seguridad → 08. Acá, lo que el despliegue tiene que proveer.

### §4.1 Servicio de datos (Api)

| Llave | Dónde | Regla | Cita |
|---|---|---|---|
| `ConnectionStrings__Store` | Variable de entorno | No se declara en `appsettings.json`; en la imagen vale `Data Source=/datos/geometriafactory.db`; en desarrollo la calcula `store-path.sh` (→ 07) | `deploy/Dockerfile#L67-L69`, `scripts/run-api.sh#L54-L59` |
| `AccessToken__SigningKey` | Variable de entorno / `.env` del servidor (modo 600) | Secreto ≥ 32 bytes; fuera del repo y de la imagen; sin ella no arranca | `scripts/run-api.sh#L67-L92`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L107-L117` |
| `ForwardedHeaders__KnownNetworks__0` | Composición del despliegue | Red del túnel (`Api ADR-00011`, `Web ADR-10009`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L107-L117` |
| `Documentacion__Publicada` | Composición | Opcional: publica OpenAPI y el explorador (→ 06) | ídem |
| `Registration__AdmittedEmailDomains__N` | Composición | Opcional; «hoy no se declara» | ídem |
| `AI__*` (8 en el Api) | Entorno del host | Ver §4.3 | `deploy/manifiesto-claves-ia.json#L5-L14` |
| Kestrel en desarrollo | `appsettings.Development.json` | `http://0.0.0.0:5080`, sin certificado | `src/GeometriaFactory.Api/appsettings.Development.json#L2-L5` |
| Puerto en imagen | `ASPNETCORE_URLS` | `http://+:8080` | `deploy/Dockerfile#L68-L69` |

### §4.2 Front (Web)

| Llave | Dónde | Regla | Cita |
|---|---|---|---|
| `ApiBaseUrl` | `appsettings.json` | `http://localhost:5080/` (valor de desarrollo) | `src/GeometriaFactory.Web/appsettings.json#L3-L3` |
| `ApiBaseUrl` en imagen | Variable de entorno | La imagen lleva el valor de desarrollo: un contenedor sin configurar arranca sano y apunta a la nada (`ADR-14003` §4); la guarda `${API_BASE_URL:?...}` vive en la composición del proyecto de contenedor, fuera del repo | `deploy/Dockerfile.web#L128-L141` |
| `ApiBaseUrl` en FTP | Secreto `API_BASE_URL` | Se reescribe en `publish/appsettings.json`; exige reinicio porque `Program.cs` la lee una sola vez | `.github/workflows/deploy-front-ftp.yml#L76-L88`, `.github/workflows/deploy-front-ftp.yml#L113-L118` |
| `DataProtection__KeysDirectory` | Composición | `/claves` en el despliegue real; por omisión `App_Data/claves` en la imagen | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L107-L117`, `deploy/Dockerfile.web#L102-L105` |
| `ForwardedHeaders__KnownNetworks__N` | Composición | Topología del host; no es secreta y no se versiona | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Entornos-Deploy.md#L114-L125` |
| `AI__HintsEnabled`, `AI__ConceptsEnabled` | Entorno del host | `false` por omisión; `ConceptsEnabled` la enciende el PO | `deploy/manifiesto-claves-ia.json#L15-L18` |
| Kestrel en desarrollo | `appsettings.Development.json` | `http://0.0.0.0:5090` | `src/GeometriaFactory.Web/appsettings.Development.json#L2-L5` |

### §4.3 Manifiesto de claves de la capa de IA

`deploy/manifiesto-claves-ia.json` (versión 1, K7 R5.4) declara las claves `AI__*` que el código lee, sólo con nombres y valores por omisión; la dirección del servidor de modelos y el nombre del modelo nunca se escriben ahí (`deploy/manifiesto-claves-ia.json#L1-L4`). Son 8 claves del Api y 2 de la Web: `AI__Endpoint` y `AI__Model` vacías y marcadas «por entorno», los interruptores en `false`; `AI__ConceptsEnabled` y `AI__ConceptsModelWriter` llevan «enciende: PO» (`deploy/manifiesto-claves-ia.json#L5-L18`). La tabla clave por clave y su contraste con el código están en → 20; la prueba `ConfigurationKeysManifestTests`, en → 11. Lo que toca al despliegue: el repositorio `Container.Lab-Geometria` compara contra el manifiesto su `docker/.env-example` (**no verificable** desde este repo). La norma por entorno (desarrollo, prueba, producción) está en Api `Entornos-Deploy.md` §11.x y §11.x.1 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L499-L562`): «fusionar no es encender» (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L543-L549`); `compose.yaml` y los Dockerfile no exigen ninguna variable nueva (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L510-L513`). Modelos, tiempos y precarga → 20.

---

## §5 Entorno de desarrollo

| Elemento | Contenido | Cita |
|---|---|---|
| Imagen del devcontainer | `mcr.microsoft.com/devcontainers/dotnet:1-10.0-trixie` + feature Node `22` | `.devcontainer/devcontainer.json#L2-L8` |
| Puertos reenviados | 5080 (Api, HTTP sin certificado), 5090 (Web) | `.devcontainer/devcontainer.json#L9-L13` |
| Post-creación | `dotnet tool restore` | `.devcontainer/devcontainer.json#L14-L15` |
| Extensiones | `ms-dotnettools.csdevkit`, `ms-dotnettools.csharp` | `.devcontainer/devcontainer.json#L15-L22` |
| Usuario | `vscode` | `.devcontainer/devcontainer.json#L23-L24` |
| Herramienta local | `dotnet-ef` 10.0.11, `rollForward: false` | `.config/dotnet-tools.json#L1-L11` |
| Contenedores del despliegue real del PO | `lab-geometria-web` y `lab-geometria-api`: no se les hace `exec` ni se reinician (→ 18) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L110-L110` |

### §5.1 `.gitignore`

Base `VisualStudio.gitignore` (`.gitignore#L1-L5`), más bloques propios:

| Bloque | Patrones | Motivo | Cita |
|---|---|---|---|
| Secretos (en la base) | `*.env` | Bloque «User-specific files» de la base, no propio | `.gitignore#L10-L12` |
| Bundle del visor | `visor/dist/` (AP-04); `src/GeometriaFactory.Web/wwwroot/js/*.js`, `*.js.map`, salvo `.gitkeep` | Artefacto generado (AP-02, → 10) | `.gitignore#L431-L444` |
| Almacén local | `*.sqlite`, `*.sqlite3`, `*.db-shm`, `*.db-wal`, `geometriafactory*.db` | Nunca entra al repo | `.gitignore#L446-L451` |
| Publicación manual | `.publish-web/` | Salida de `dotnet publish` | `.gitignore#L453-L455` |
| Volcados | `core.*` | EVE-00008: 124 MB la primera vez | `.gitignore#L457-L459` |
| Claves de protección de datos | `App_Data/`, `**/App_Data/` | Se guardan sin cifrar (apartamiento declarado) | `.gitignore#L461-L474` |
| Salida E2E | `resultados-e2e/` | Evidencia de una corrida; remite a `evidencia/<fecha>/` (ver 12 §14) | `.gitignore#L476-L482` |

---

## §6 Imágenes de `deploy/`

Las dos imágenes de ejecución son multietapa y **sin linaje** con el devcontainer (intake §17.5.P.8/P.9; `deploy/Dockerfile#L1-L4`, `deploy/Dockerfile.web#L1-L2`); la E2E es de una sola etapa.

| Imagen | Archivo | Etapas | Base final | Usuario | Puerto | Extra | Estado durable |
|---|---|---|---|---|---|---|---|
| Servicio de datos | `deploy/Dockerfile` | `build` (sdk:10.0) → `final` | `mcr.microsoft.com/dotnet/aspnet:10.0` | `$APP_UID` = 1654 (`app`) | 8080 | `curl` (healthcheck), `sqlite3` (respaldo desde el contenedor) | `VOLUME /datos` |
| Front | `deploy/Dockerfile.web` | `visor` (node:22, `npm ci` + `build-visor.sh`) → `build` (sdk:10.0, `-p:SkipVisorBuild=true`) → `final` | `aspnet:10.0` | 1654 | 8080 | `curl` | `/app/App_Data/claves` |
| E2E | `deploy/e2e/Dockerfile` | única | `mcr.microsoft.com/playwright:v1.49.0-noble` + .NET por `dotnet-install.sh --channel 10.0` | (de la base) | — | `curl`, `ca-certificates` | — |

Citas: `deploy/Dockerfile#L6-L7`, `deploy/Dockerfile#L64-L110`; `deploy/Dockerfile.web#L37-L48`, `deploy/Dockerfile.web#L53-L94`, `deploy/Dockerfile.web#L99-L126`; `deploy/e2e/Dockerfile#L16-L30`.

### §6.1 Mecanismos comunes de las dos imágenes de ejecución

| Mecanismo | Contenido | Cita |
|---|---|---|
| Autosellado de revisión | `COPY .gi[t]` (patrón tolerante a ausencia) después del `restore`; `SourceRevisionId` = `git rev-parse HEAD`, o el `ARG SOURCE_REVISION_ID` (omisión `desconocida`) si no hay `.git` | `deploy/Dockerfile#L9-L33`, `deploy/Dockerfile.web#L56-L75` |
| Clon superficial | Con `.git/shallow`, `git fetch --unshallow --tags origin`; si falla, avisa y la versión sale `0.0.0-alpha.0` («visiblemente falsa») | `deploy/Dockerfile#L35-L62`, `deploy/Dockerfile.web#L77-L94` |
| Sin root | Mesa `SDD/Docs/Audit/Mesa-2026-09-14.md` (imágenes sin `USER`) | `deploy/Dockerfile#L90-L107`, `deploy/Dockerfile.web#L119-L125` |
| Volumen preexistente de root | Hay que `chown -R 1654:1654`; si no, el Api sale con código 78 `attempt to write a readonly database` (medido 2026-09-14) y el front se niega a arrancar | `deploy/Dockerfile#L94-L102`, `deploy/Dockerfile.web#L119-L124` |
| Lista de herramientas | No crece sin motivo escrito; sin versión anclada (si se anclan, las dos juntas) | `deploy/Dockerfile#L71-L88`, `deploy/Dockerfile.web#L107-L115` |
| Bundle en la imagen del front | Entra antes de `publish`; la etapa `build` no tiene Node, por eso `SkipVisorBuild=true` | `deploy/Dockerfile.web#L68-L72` |
| Por qué existe la imagen del front | Retira los dos costos del canal FTP: el `550` al subir y la dirección escrita en el artefacto | `deploy/Dockerfile.web#L4-L20` |

La imagen E2E existe porque la primera corrida (2026-09-02) usó una imagen `gf-e2e:local` armada a mano y nunca versionada; su etiqueta debe acompañar la versión de `Microsoft.Playwright.NUnit` del proyecto E2E (`deploy/e2e/Dockerfile#L1-L15`).

### §6.2 `deploy/compose.yaml`

| Aspecto | Contenido | Cita |
|---|---|---|
| Naturaleza | **Composición de verificación** (`PT-04`): construye, migra sobre base vacía, responde salud; no es la de despliegue | `deploy/compose.yaml#L1-L9` |
| Reparto | «Si para cambiarlo hay que conocer el fuente, es del fuente; si hay que conocer el host, es del proyecto de contenedor» | `deploy/compose.yaml#L11-L22` |
| Servicio | `api` (contexto `..`, `deploy/Dockerfile`, arg `SOURCE_REVISION_ID` como respaldo), `${API_PORT:-8080}:8080`, volumen `store:/datos`, `restart: unless-stopped` | `deploy/compose.yaml#L41-L56` |
| Healthcheck | `curl --fail --silent http://localhost:8080/salud`, 30 s / 5 s / 3 reintentos / `start_period` 30 s ([ASUNCIÓN] intake §17.5) | `deploy/compose.yaml#L57-L64` |
| Clave de firma | No se declara: secreto del host, se pasa por línea de comandos | `deploy/compose.yaml#L24-L26` |
| Despliegue real | Repositorio aparte `Container.Lab-Geometria` (según el comentario: red macvlan, dirección en la LAN, volúmenes, techo de memoria, `.env`; la guía §2.2 describe otra red, ver D-18) | `deploy/compose.yaml#L7-L9` |
| Acto de desplegar | Manual y del PO; la canalización termina en un artefacto verificado | `deploy/compose.yaml#L34-L36` |
| Ruta de salud | Derivada, no declarada por ninguna fuente: decisión `A-4` / `Api BT-07` | `deploy/compose.yaml#L38-L39` |

---

## §7 Flujos de GitHub Actions

| Flujo | Disparo | Runner | Qué hace | Secretos |
|---|---|---|---|---|
| `ci` | `push` a `main`, `pull_request`, `workflow_dispatch` | `ubuntu-latest` | checkout `fetch-depth: 0` · setup-dotnet `10.0.x` · setup-node `22` · `verify-solution-tree.sh` · recálculo de corridas citadas y veredicto de la batería de conceptos (→ 20) · `build.sh` (QG-01) · `test.sh` (QG-02) · `coverage.sh` (QG-03/06/04) · `verify-stage-d/e/h.sh` | Ninguno |
| `e2e` | `push` a `main`, `pull_request`, `workflow_dispatch` | `ubuntu-latest` (los dos trabajos) | `banco-local`: chromium, la suite levanta su propio laboratorio; `resumen`: refleja el resultado. `concurrency: e2e-laboratorio`, sin cancelar | Ninguno |
| `deploy-front-ftp` | Sólo `workflow_dispatch` | `ubuntu-latest` | `build.sh` · `test.sh` · `dotnet publish` del Web · inyecta `ApiBaseUrl` · `app_offline.htm` y espera 503 · FTP con segundo intento · retira `app_offline.htm` con `if: always()` · comprueba URL y `/estado` | `API_BASE_URL`, `FTP_SERVER`, `FTP_SERVER_DIR`, `FTP_USERNAME`, `FTP_PASSWORD`, `PUBLIC_URL` |
| `docs` | `pull_request`, `push` a `main`, `workflow_dispatch` | `ubuntu-latest` | Trabajos `docs`, `portal`, `portal-imagen`, `openapi`, `instantanea-openapi` (éste sólo en `push`) | Ninguno; `contents: read` salvo `instantanea-openapi` |
| `docs-programado` | `schedule` `17 9 * * 1` (lunes), `workflow_dispatch` | `ubuntu-latest` | `enlaces-externos`: abre, actualiza o cierra un issue; sólo avisa | Ninguno; `issues: write` |

Citas: `.github/workflows/ci.yml#L37-L114`; `.github/workflows/e2e.yml#L22-L122`; `.github/workflows/deploy-front-ftp.yml#L36-L289`; `.github/workflows/docs.yml#L17-L54`, `.github/workflows/docs.yml#L136-L150`; `.github/workflows/docs-programado.yml#L17-L41`. Las puertas que ejecutan, por dentro → 11; el flujo de docs y el portal en detalle → 21.

### §7.1 `ci.yml`: por qué existe y qué cambió

| Hecho | Contenido | Cita |
|---|---|---|
| Hueco que tapa | El único flujo previo (FTP) filtraba por rutas del front; cambios de Api/Infrastructure/Domain/`scripts/` no disparaban nada (U-01 y U-03 se fusionaron rotas) | `.github/workflows/ci.yml#L1-L21` |
| Verificar vs. publicar | Verificar corre siempre; publicar toca un servidor real y es manual | `.github/workflows/ci.yml#L23-L35` |
| Historial completo | `fetch-depth: 0` para MinVer (8,5 MiB, medido 2026-09-12) | `.github/workflows/ci.yml#L49-L57` |
| DC-5 | Todo proyecto y toda carpeta de sample tienen nodo en la solución | `.github/workflows/ci.yml#L71-L75` |
| Nuevo desde la 4.0 | Recálculo de corridas citadas (`ai-layer/ensayos/recalcular.py`, con `--autoprueba`) y veredicto de la batería de conceptos (expediente 0004) (→ 20) | `.github/workflows/ci.yml#L77-L93` |
| Etapas manuales | `c` (levanta las dos piezas), `f` y `g` (navegador en contenedor), `i` (mira el despliegue) | `.github/workflows/ci.yml#L107-L114` |

### §7.2 `e2e.yml` tras el PR #273 (commit 5d96a99, 2026-12-10)

| Hecho | Contenido | Cita |
|---|---|---|
| Lo que se mudó | El trabajo `pruebas` (recorrido contra el laboratorio desplegado, con su matriz de navegadores, en el runner propio `e2e-geometria`) pasó a `hdcm-dev/Lab-Geometria.Private`; regla 11 del PO: ningún repositorio público usa máquinas de la casa; el flujo privado lleva los cuatro secretos y se dispara a mano | `.github/workflows/e2e.yml#L3-L10` |
| Lo que queda | `banco-local`, en cada cambio: no toca datos del docente ni depende de un anfitrión | `.github/workflows/e2e.yml#L12-L20` |
| Runner | `ubuntu-latest` desde el 2026-11-22; ya no hace falta la guarda contra forks | `.github/workflows/e2e.yml#L37-L46` |
| Pasos | `dotnet build tests/GeometriaFactory.E2ETests -c Release`; `playwright.ps1 install --with-deps chromium`; `dotnet test ... --settings pruebas-e2e.runsettings -- Playwright.BrowserName=chromium`, sin variables de entorno (sin `URL_BASE` la suite levanta el producto) | `.github/workflows/e2e.yml#L64-L85` |
| Artefacto | `e2e-banco-local`, `resultados-e2e/**`, 14 días | `.github/workflows/e2e.yml#L87-L96` |
| Resumen | Sólo banco local; `success` o `skipped` aceptados | `.github/workflows/e2e.yml#L98-L122` |

El flujo privado no se puede leer desde este repo: **no verificado**. Norma que lo acompaña: Web `Pipeline-CI-CD.md` §3.3 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Pipeline-CI-CD.md#L200-L230`).

### §7.3 `deploy-front-ftp.yml`

| Hecho | Contenido | Cita |
|---|---|---|
| Estado | **Canal alternativo, no productivo, desde 2026-09-06** (séptima reanudación, 2026-09-12); manual porque `main` se publicó dos veces a dos topologías el 2026-09-12; «los cinco secretos» siguen vivos (el flujo usa seis, ver D-19) | `.github/workflows/deploy-front-ftp.yml#L26-L34` |
| Disparo | Sólo `workflow_dispatch`; la nota de la «cuarta entrada» del filtro queda como antecedente | `.github/workflows/deploy-front-ftp.yml#L36-L47` |
| Anclaje (nuevo desde la 4.0) | `actions/checkout@v4.2.2`, `setup-dotnet@v4.3.1` con `10.0.403`, `setup-node@v4.4.0` con `22.23.4` (EXP-0003 folio 019) | `.github/workflows/deploy-front-ftp.yml#L48-L62` |
| Puertas antes de publicar | `build.sh` y `test.sh`, los mismos guiones del repo | `.github/workflows/deploy-front-ftp.yml#L10-L22`, `.github/workflows/deploy-front-ftp.yml#L64-L74` |
| El `550` | IIS tiene los ensamblados abiertos mientras la app corre (corrida #37, 2026-09-01); se retiraron los reintentos sobre la app viva | `.github/workflows/deploy-front-ftp.yml#L90-L111` |
| Bajar la app | Sube `app_offline.htm`, espera el 503 (hasta 150 s) y 20 s más (3 s medidos, seis veces de margen) | `.github/workflows/deploy-front-ftp.yml#L131-L187` |
| Normalización | El secreto `FTP_SERVER` pierde `ftp://` y la barra final | `.github/workflows/deploy-front-ftp.yml#L124-L129` |
| Subida | `SamKirkland/FTP-Deploy-Action@v4.3.5`, `continue-on-error`, segundo intento tras 30 s | `.github/workflows/deploy-front-ftp.yml#L189-L223` |
| Levantar siempre | Borra `app_offline.htm` con `if: always()` y espera hasta 120 s a que vuelva | `.github/workflows/deploy-front-ftp.yml#L225-L255` |
| Comprobación | `PUBLIC_URL` en 200 y `/estado` sin `class="failure"` («publicado y roto no es un éxito») | `.github/workflows/deploy-front-ftp.yml#L257-L289` |

`.publish-web-offline.htm` es una página mínima «Actualizando el laboratorio» (`.publish-web-offline.htm#L1-L1`) que ningún archivo del repo referencia; el flujo genera la suya en línea (`.github/workflows/deploy-front-ftp.yml#L142-L147`).

### §7.4 Flujos de docs (resumen; detalle → 21)

| Flujo | Hechos de construcción | Cita |
|---|---|---|
| `docs.yml` | Aparte de `ci.yml`, sin `paths`, con `pull_request` y nunca su variante `_target`, acciones con versión exacta; corre `scripts/docs-local.sh`; su cabecera dice que todo avisa salvo copia sin huella o autoprueba rota, pero en 9cc8e3a también bloquean `cobertura-conceptos`, `recall-conceptos`, `recuento-openapi` y `portal · manifiesto` (ver 21 §4.2) | `.github/workflows/docs.yml#L1-L15`, `scripts/docs-local.sh#L102-L131` |
| `docs.yml` · `portal-imagen` | Construye la imagen del portal y la prueba con curl; sin push ni login a registro | `.github/workflows/docs.yml#L80-L104` |
| `docs.yml` · `instantanea-openapi` | Sólo en `push`; empuja la rama fija `automatico/instantanea-openapi` y abre o actualiza un PR; si no puede, abre un issue y falla | `.github/workflows/docs.yml#L130-L150` |
| `docs-programado.yml` | Enlaces externos de `docs-as-code/**`, `README.md` y `SDD/Docs/**`, semanal; no frena fusiones | `.github/workflows/docs-programado.yml#L1-L16` |

---

## §8 Versionado de construcción

Fuentes normativas: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md` (v6.0) y `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Estrategia-Versionado.md` (v3.2).

| Aspecto | Regla | Cita |
|---|---|---|
| Herramienta | MinVer 8.0.0 desde las etiquetas; la versión no se escribe en ningún archivo | `Directory.Build.props#L29-L34` |
| Prefijo | `v`, fijado el 2026-08-18 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L110-L120`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Estrategia-Versionado.md#L98-L125` |
| Mensajes | Conventional Commits 1.0.0: `feat`→MINOR, `fix`→PATCH, `feat!`/`BREAKING CHANGE`→MAJOR; el resto no sube | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L54-L66` |
| Evento de etiqueta | Toda fusión a `main` que cambie código de producción recibe `v<MAJOR>.<MINOR>.<PATCH>`; la que no, queda `-alpha.0.<altura>` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L205-L215` |
| Código de producción (`PD-VER-02`) | `src/**`, `visor/**`, `Directory.Build.props`, `**/*.csproj`, `GeometriaFactory.sln`, `deploy/Dockerfile*` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L236-L243` |
| Quién etiqueta (`PD-VER-01`) | Opción (b): a mano, quien fusiona código de producción, con el número que imprime MinVer; sin job de CI | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L225-L234` |
| Momento | «Se etiqueta lo que se despliega» (mesa delegada 2026-09-15) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L134-L135` |
| Retroactivas (`PD-VER-03`) | No; `v0.9.0`/`v0.9.1` descartadas | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L245-L254` |
| MAJOR y contrato | `v1.0.0` = `8e5e2f9`, en producción desde 2026-09-13; deprecación de `/v1/` → 06 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L376-L380` |
| Sufijos | Sin canales de anticipo (§5.b) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L311-L333` |

Etiquetas alcanzables en 9cc8e3a (estado git, sin archivo que citar): `v0.1.0`, `v0.2.0`, `v0.5.0`, `v0.7.0`, `v0.8.0`, `v1.0.0`, `v1.1.0`, `v1.1.1`, `v1.1.2`, `v1.2.0`; la más reciente, `v1.2.0`, apunta a un commit del 2026-09-15. Ninguna etiqueta nueva desde la 4.0, aunque desde `v1.2.0` entraron cambios de código de producción (ver D-17). Lo que entregó cada versión → 03.

Web `Estrategia-Versionado.md` trata además qué versiona la unidad (§6), cambios incompatibles (§7) y crecimiento del punto de extensión del visor (§8) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Estrategia-Versionado.md#L214-L262`).

---

## §9 Despliegue

### §9.1 Canales

| Canal | Estado | Destino | Cita |
|---|---|---|---|
| Túnel con dominio propio sobre contenedores del servidor propio | **Vigente desde 2026-09-06** | `https://geometria.aplicada.stream` (front), `https://api-geometria.aplicada.stream` (datos) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L104-L105` |
| FTP a hosting compartido (somee.com) | Alternativo / antecedente, manual | `https://www.aplicada.somee.com` | `.github/workflows/deploy-front-ftp.yml#L26-L34`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Guia-Publicacion-Front-Ftp.md#L79-L81` |

### §9.2 Despliegue real (fase i)

Fuente: `Guia-Publicacion-Image-Docker.md` §2.2 (v1.5), verificada contra el servidor el 2026-09-14 (mesa R-13) (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L94-L135`).

| Aspecto | Contenido | Cita |
|---|---|---|
| Composición | En el servidor, fuera del repo; construye desde la URL de GitHub con `LAB_GEOMETRIA_REF` y `BUILDKIT_CONTEXT_KEEP_GIT_DIR=1` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L96-L98` |
| Servicios | Datos: `deploy/Dockerfile`, `/datos`, `GET /salud`, 512 MiB. Front: `deploy/Dockerfile.web`, `/claves`, 256 MiB | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L100-L103` |
| Red | Red de un túnel del anfitrión, sin puertos publicados | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L104-L105` |
| Variables | `LAB_GEOMETRIA_REF`, `AccessToken__SigningKey`, `ForwardedHeaders__KnownNetworks__0`, `Documentacion__Publicada`, `Registration__AdmittedEmailDomains__N`, `ApiBaseUrl`, `DataProtection__KeysDirectory` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L107-L117` |
| Usuario | uid 1654 en las dos imágenes (PR #219) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L118-L119` |
| Actualización | 1) `respaldo-almacen.sh --desde-contenedor` + copia de claves; 2) `docker compose build --pull && docker compose up -d`; 3) `healthy`, `/salud` `ready` con la versión del commit, sello del front, migraciones y recuentos, `integrity_check` ok, misma clave del front | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L121-L130` |
| Reversión | `LAB_GEOMETRIA_REF=<anterior> docker compose up -d --build`; datos con `restaurar-almacen.sh` (→ 07) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L132-L133` |
| Ventana | Detener y arrancar, sin solapamiento (sin proxy inverso; almacén de escritor único) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L74-L74` |
| Reversión por situación | Sin red en destino no se puede revertir; revertir código no revierte datos | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L152-L166` |
| Frontera | El pipeline termina en un artefacto verificado; desplegar es del PO | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L29-L45`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/README.md#L106-L116` |

### §9.3 Publicación por FTP (antecedente)

| Hecho | Contenido | Cita |
|---|---|---|
| Mecanismo del hosting | Raíz sin subcarpeta; `web.config` obligatorio (sin él, 500); el que genera `dotnet publish` sirve tal cual; versión de plataforma elegida en el panel | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Guia-Publicacion-Front-Ftp.md#L79-L95` |
| Respaldo previo y espejado | Procedimiento propio de la guía | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Guia-Publicacion-Front-Ftp.md#L96-L110` |
| Ocho pasos del flujo | Obtención, plataforma, `npm ci`, bundle, publicación, inyección, FTP, verificación (QG-03: no termina en la subida) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Pipeline-CI-CD.md#L42-L60` |

### §9.4 Entornos, por documento

| Documento | Versión | Contenido principal | Cita |
|---|---|---|---|
| Api `Entornos-Deploy.md` | 3.7 | Dos ambientes (desarrollo y servidor propio, sin SLO) §1; cómo llega el código: imagen construida en destino, sin registro §3; dirección dinámica §4; configuración §5; secretos §6; respaldo §11.1; sección `AI` §11.x | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L36-L46`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L129-L146` |
| Web `Entornos-Deploy.md` | 3.4 | Dos ambientes (desarrollo y hosting público) §1; bundle no versionado §2 (→ 10); configuración con redes de proxies §4.1; secretos §5; resolución PA-05 §8 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Entornos-Deploy.md#L26-L36`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Entornos-Deploy.md#L145-L166` |

Cambio del Api `Entornos-Deploy.md` desde la 4.0: 3.5 → 3.7 (3.6 del 2026-11-02 y 3.7 del 2026-11-03: sección `AI`, «fusionar no es encender», canal del front medido como manual, §5 corrige «el front sale al fusionar») (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L586-L592`).

---

## §10 Cadena de suministro

| Aspecto | Decisión | Cita |
|---|---|---|
| Inventario (SBOM) | CycloneDX, JSON, adjunto al informe de cierre de la etapa, sin firma propia (PO, 2026-08-24); se emitiría en el stage `imagen` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L59-L66`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L119-L122` |
| Generador del inventario | Ítem propio (`Rules-Devops.md` §4.6, 1.b), **abierto**, diferido como `PD-10` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L49-L58`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L119-L122` |
| Firma de imagen | No cumplida y sin objeto: la imagen no se publica en registro, se construye en destino | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L167-L179` |
| Nivel de integridad | Objetivo: el primero, con brecha: la imagen verificada no es la que corre; procedencia no emitida | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L209-L226` |
| Dependencias | Anclaje explícito de toda versión; sin actualización automática; sólo entorno de ejecución en la imagen final | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L266-L279` |
| Control `versiones-fijas` | Revisa `.github/workflows/*.yml`, `deploy/Dockerfile*` y `docker/**/Dockerfile*`: acción sin parche, versión flotante, imagen sin digest; corre en avisa (→ 21) | `docs-as-code/controles/versiones_fijas.py#L1-L14`, `scripts/docs-local.sh#L125-L127` |

Medición propia (corrida del control en lectura sobre 9cc8e3a; el control informa «8 archivos, 16 hallazgos», donde 8 es lo revisado): **16 hallazgos en 4 de los 8 archivos revisados**: 5 en `ci.yml` (`@v4`, `10.0.x`, `22`), 6 en `e2e.yml` (los mismos más `upload-artifact@v4`), 2 en `deploy/Dockerfile` y 3 en `deploy/Dockerfile.web` (bases sin `@sha256:`). `deploy-front-ftp.yml`, `docs.yml`, `docs-programado.yml` y `docker/docs/Dockerfile` (→ 21) salen limpios. Coincide con la corrida de 21. El glob no alcanza `deploy/e2e/Dockerfile`. Ver 12 §14.

Web `Supply-Chain-Seguridad.md` (v3.4) cubre las dos cadenas (NuGet y npm del visor) y las tres reglas de arquitectura como riesgo de suministro (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Supply-Chain-Seguridad.md#L301-L324`).

---

## §11 Corpus `09-Devops` (vivo)

| Documento | Api | Web |
|---|---|---|
| `README.md` | v2.4 — §4 «quince quality gates», §5 frontera del despliegue | v2.4 — §4 «once quality gates», §5 tres decisiones derivadas |
| `Pipeline-CI-CD.md` | v3.11 (727 líneas) | v3.9 (470 líneas; §3.3 tocada el 2026-12-10 sin subir versión) |
| `Estrategia-Versionado.md` | v6.0 | v3.2 |
| `Entornos-Deploy.md` | v3.7 | v3.4 |
| `Supply-Chain-Seguridad.md` | v3.3 | v3.4 |
| Guías de publicación | `Guia-Publicacion-Image-Docker.md` v1.5 | `Guia-Publicacion-Front-Ftp.md` v1.5; `Guia-Publicacion-Bundle-Visor.md` v1.0 (→ 10) |

Citas de versión: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/README.md#L5-L6`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Pipeline-CI-CD.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Estrategia-Versionado.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Entornos-Deploy.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Supply-Chain-Seguridad.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Guia-Publicacion-Front-Ftp.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Guia-Publicacion-Bundle-Visor.md#L5-L6`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/README.md#L5-L6`.

### §11.1 Stages y triggers declarados

| Unidad | Stages | Triggers | Cita |
|---|---|---|---|
| Api | `build` → `test` → `cobertura` → `imagen`; `despliegue` fuera de la canalización; quince gates | Push a rama de etapa, PR, PR que cambia un punto de acceso o el contrato, fusión a `main` (+ `imagen`), etiqueta de cierre (habilita el despliegue manual); sin calendario | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L53-L74`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L247-L260` |
| Web | Los ocho pasos del flujo de publicación; once gates | Fusión a `main` con cambios en Web, `visor/` o Contracts, disparo manual, etiqueta de cierre (ver 12 §14) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Pipeline-CI-CD.md#L153-L168` |
| Reversión Api | Volver a la etiqueta anterior y reconstruir en destino; el esquema del almacén no se deshace | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L440-L452` |

Versiones anteriores en `09-Devops/_legacy/` (fechas 2026-08-24, 09-13, 09-14, 09-15; 16 archivos): sólo ubicación (→ 17). Auditoría de la categoría → 16.

---

## §12 Onboarding: levantarlo en limpio

Las guías de onboarding de las dos unidades viven en `03-UX-UI-DX/` (→ 09 para Web; la del Api, → 06; su uso en la forma de trabajo, → 18). Secuencia mínima derivada de las fuentes de este dominio (no es un documento del repo):

| Paso | Orden | Cita |
|---|---|---|
| 1 | Abrir en el devcontainer (restaura `dotnet-ef`) | `.devcontainer/devcontainer.json#L2-L15` |
| 2 | `scripts/build.sh` | `scripts/build.sh#L24-L28` |
| 3 | `export AccessToken__SigningKey=…` (≥ 32 bytes) y `scripts/run-api.sh` → `:5080` | `scripts/run-api.sh#L81-L96` |
| 4 | `scripts/run-web.sh` → `:5090` | `scripts/run-web.sh#L25-L35`, `src/GeometriaFactory.Web/appsettings.Development.json#L2-L5` |
| 5 | Ensayo de imagen: `docker compose -f deploy/compose.yaml up` con la clave por línea de comandos | `deploy/compose.yaml#L24-L26` |
| 6 | E2E local: el banco que corre `e2e.yml` | `.github/workflows/e2e.yml#L64-L85` |

---

## §13 Qué cambió respecto de la 4.0

| Tema | 4.0 (5f07b12) | 5.0 (9cc8e3a) | Cita |
|---|---|---|---|
| `e2e.yml` | `banco-local` + `matriz` + `pruebas` contra lo desplegado, runners propios | Sólo `banco-local` y `resumen` en `ubuntu-latest`; `pruebas` mudado al repositorio privado | `.github/workflows/e2e.yml#L3-L10` |
| `deploy-front-ftp.yml` | Acciones `@v4`, versiones flotantes | Versiones exactas (checkout 4.2.2, setup-dotnet 4.3.1/10.0.403, setup-node 4.4.0/22.23.4) | `.github/workflows/deploy-front-ftp.yml#L48-L62` |
| `ci.yml` | Puertas de construcción y fases | Suma recálculo de corridas y veredicto de conceptos | `.github/workflows/ci.yml#L77-L93` |
| Flujos | 3 | 5 (`docs`, `docs-programado`) | `.github/workflows/docs.yml#L17-L23`, `.github/workflows/docs-programado.yml#L17-L22` |
| `deploy/` | 4 archivos | 5 (`manifiesto-claves-ia.json`) | `deploy/manifiesto-claves-ia.json#L1-L4` |
| Api `Entornos-Deploy.md` | 3.5 | 3.7 (sección `AI`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L586-L592` |
| Web `Pipeline-CI-CD.md` | §3.3 con runner propio | Aviso de la mudanza del 2026-12-10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Pipeline-CI-CD.md#L211-L214` |
| Alcance del índice | Incluía `assert-build-fresh.sh` | Pasa a 11; `build-visor.sh` entra a este dominio | — |

---

## §14 Divergencias y no verificable

| # | Tipo | Observación | Citas |
|---|---|---|---|
| D-1 | contradicción | `deploy/Dockerfile.web` dice en la etapa 1 que el `.csproj` del front «NO invoca a `npm`», y en la etapa 2 que el `.csproj` genera el bundle (`BuildVisor`) y por eso usa `SkipVisorBuild=true` | `deploy/Dockerfile.web#L25-L28`, `deploy/Dockerfile.web#L68-L71` |
| D-2 | divergencia declarada | `compose.yaml` declara que el intake §16, `Pipeline-Producto.md` §4 y `Entornos-Deploy.md` §3 todavía lo describen como «despliegue desde Git en destino»; la guía Api §2 lo repite, aunque su propia §2.2 lo corrige («La composición no es `deploy/compose.yaml`») | `deploy/compose.yaml#L28-L32`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L61-L61`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L98-L98` |
| D-3 | obsoleto | `.gitignore` remite a `evidencia/<fecha>/` para la evidencia elegida; no hay ninguna carpeta `evidencia/<fecha>/` en 9cc8e3a (sólo las `evidencia/` de los expedientes, sin fechas) | `.gitignore#L476-L482` |
| D-4 | obsoleto | Web `Pipeline-CI-CD.md` §3.3 sigue diciendo que `e2e.yml` corre en `[self-hosted, i7infra-dev]` y justifica «el runner propio en los dos casos», aunque el aviso agregado y `e2e.yml` dicen `ubuntu-latest`; el archivo sigue en v3.9 sin fila de control de cambios para el 2026-12-10 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Pipeline-CI-CD.md#L200-L214`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Pipeline-CI-CD.md#L223-L226`, `.github/workflows/e2e.yml#L37-L46` |
| D-5 | obsoleto | Web `Pipeline-CI-CD.md` §3.1 y Web `README.md` §5 describen la publicación automática del front al fusionar; `deploy-front-ftp.yml` sólo tiene `workflow_dispatch` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Pipeline-CI-CD.md#L160-L163`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/README.md#L101-L101`, `.github/workflows/deploy-front-ftp.yml#L36-L39` |
| D-6 | obsoleto | La cabecera de `deploy-front-ftp.yml` todavía habla del «filtro de rutas» con tres entradas, que ya no existe | `.github/workflows/deploy-front-ftp.yml#L4-L6`, `.github/workflows/deploy-front-ftp.yml#L36-L39` |
| D-7 | obsoleto | Web `Entornos-Deploy.md` §1.1 declara como producción el hosting público (FTP); el canal vigente es el túnel sobre contenedores | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/Entornos-Deploy.md#L30-L33`, `.github/workflows/deploy-front-ftp.yml#L26-L34` |
| D-8 | obsoleto | Las tablas de artefactos de los dos `README.md` dan versiones viejas (Api: 3.3, 4.0, 3.0, 1.1, 3.0; Web: 3.3, 3.0, 3.0, 1.2, 3.0) frente a las vigentes de §11 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/README.md#L48-L54`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/README.md#L38-L45` |
| D-9 | contradicción | Api `Entornos-Deploy.md` §11.x.1: la tabla y el código dan `AI__TimeoutSeconds` = 8 (actuación 013), pero el párrafo siguiente dice que 20 s «es el valor por omisión del código» | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L525-L525`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L532-L535`, `deploy/manifiesto-claves-ia.json#L8-L8` |
| D-10 | hueco | Api `Entornos-Deploy.md` §11.x lista seis llaves `AI__*`; el manifiesto declara además `AI__ConceptsEnabled` (api y web) y `AI__ConceptsModelWriter` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L501-L508`, `deploy/manifiesto-claves-ia.json#L12-L17` |
| D-11 | divergencia | Api `Entornos-Deploy.md` dice que las variables `AI__*` se agregan «en `deploy/compose.yaml` del entorno»; el `compose.yaml` del repo es de verificación y no tiene ninguna; el manifiesto ubica la plantilla en `Container.Lab-Geometria` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Entornos-Deploy.md#L551-L554`, `deploy/compose.yaml#L41-L64`, `deploy/manifiesto-claves-ia.json#L1-L2` |
| D-12 | divergencia | Api `Supply-Chain-Seguridad.md` §5.1 declara «uno» puertos publicados hacia el enrutador; el despliegue real no publica puertos (red del túnel) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L268-L272`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L104-L105` |
| D-13 | divergencia | La norma pide anclaje explícito de toda versión; `ci.yml`, `e2e.yml` y las bases de los Dockerfile usan referencias flotantes (16 hallazgos de `versiones-fijas` en 4 archivos, control en avisa; la misma medición es V-11 de 21); `deploy/e2e/Dockerfile` queda fuera del glob del control | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Supply-Chain-Seguridad.md#L268-L270`, `.github/workflows/ci.yml#L55-L69`, `.github/workflows/e2e.yml#L49-L62`, `docs-as-code/controles/versiones_fijas.py#L4-L6` |
| D-14 | contradicción | `Directory.Build.props` habla de seis proyectos .NET en la cabecera y de treinta y uno en el comentario de MinVer | `Directory.Build.props#L5-L7`, `Directory.Build.props#L50-L52` |
| D-15 | obsoleto | `deploy/Dockerfile.web` dice que `node-version: '22'` está «en los tres flujos de la canalización»; `deploy-front-ftp.yml` ahora ancla `22.23.4` | `deploy/Dockerfile.web#L34-L35`, `.github/workflows/deploy-front-ftp.yml#L59-L62` |
| D-16 | obsoleto | `scripts/run-api.sh` conserva la receta para relanzar el contenedor de desarrollo `gf-back`; el contrato de agentes dice que `gf-api`, `gf-web`, `gf-back` y `gf-tunnel` «ya no corren» desde el 2026-09-14 | `scripts/run-api.sh#L28-L49`, `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L110-L110` |
| D-17 | divergencia | `Estrategia-Versionado.md` §3.c manda etiquetar toda fusión a `main` que cambie código de producción; la última etiqueta alcanzable es `v1.2.0` (2026-09-15) y entre ella y 9cc8e3a hay 39 fusiones de primer padre; 12 de ellas cambian en total 72 archivos, todos de `src/**` y `visor/**` (`Directory.Build.props`, `GeometriaFactory.sln` y `deploy/Dockerfile*` no cambiaron) (medición git, sin archivo que citar) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L205-L215`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Estrategia-Versionado.md#L236-L243` |
| D-18 | divergencia | El comentario de `deploy/compose.yaml` dice que la composición de despliegue conoce «la red macvlan, su IP en la LAN»; la guía §2.2, verificada contra el servidor el 2026-09-14, dice que los dos servicios están en la red de un túnel, sin puertos publicados | `deploy/compose.yaml#L7-L9`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md#L104-L105` |
| D-19 | contradicción | La cabecera de `deploy-front-ftp.yml` dice «los cinco secretos que usa siguen vivos»; el flujo usa seis (`API_BASE_URL`, `FTP_SERVER`, `FTP_SERVER_DIR`, `FTP_USERNAME`, `FTP_PASSWORD`, `PUBLIC_URL`) | `.github/workflows/deploy-front-ftp.yml#L33-L34`, `.github/workflows/deploy-front-ftp.yml#L76-L78`, `.github/workflows/deploy-front-ftp.yml#L131-L137` |
| D-20 | hueco | Api `Pipeline-CI-CD.md` declara el stage `imagen` (construir `deploy/Dockerfile`, arrancarla, `QG-00013` y `PT-04`) en cada fusión a `main`; ningún flujo de `.github/workflows/` construye `deploy/Dockerfile` ni `deploy/Dockerfile.web` (el único `docker` es el portal de `docs.yml`) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L69-L70`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/Pipeline-CI-CD.md#L255-L255`, `.github/workflows/ci.yml#L95-L114`, `.github/workflows/docs.yml#L84-L94` |

**No verificado:**

| Qué | Motivo | Cita |
|---|---|---|
| El repositorio `Container.Lab-Geometria`, su `.env` y su `docker/.env-example` | Repositorio aparte, no accesible desde este | `deploy/compose.yaml#L7-L9`, `deploy/manifiesto-claves-ia.json#L1-L2` |
| El flujo `e2e.yml` de `hdcm-dev/Lab-Geometria.Private` y su runner `e2e-geometria` | Repositorio privado | `.github/workflows/e2e.yml#L3-L10` |
| El estado del sitio FTP y de los secretos del repositorio | Configuración fuera del repo | `.github/workflows/deploy-front-ftp.yml#L26-L34` |

---

## §15 Fuentes

- `Directory.Build.props`
- `.config/dotnet-tools.json`
- `.devcontainer/devcontainer.json`
- `.gitignore`
- `.publish-web-offline.htm`
- `scripts/build.sh`
- `scripts/build-visor.sh`
- `scripts/run-api.sh`
- `scripts/run-web.sh`
- `deploy/**`
- `.github/workflows/*.yml`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/09-Devops/**`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/09-Devops/**`
