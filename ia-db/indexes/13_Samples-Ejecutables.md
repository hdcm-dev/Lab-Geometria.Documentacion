# 13 · Samples ejecutables por capa y nivel

> **Propósito:** ubicar las 20 carpetas de `samples/` (238 archivos), qué demuestra cada una, cómo se corre, contra qué snapshot se compara y qué documento de `10-Examples` la gobierna; más la colección de peticiones reproducible (`CU-00012`, muestra `S-2`) y el estado declarado de las corridas.
> **Fuente primaria:** `samples/README.md` 2.3 (2026-09-13), los `README.md` de cada carpeta y su código; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/` y `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/`.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** la arquitectura y la solución que contiene los nodos (→ 04); el dominio que ilustran (→ 05); la superficie HTTP y sus códigos (→ 06); el almacén y `scripts/store-path.sh` (→ 07); credenciales y acceso firmado (→ 08); el front (→ 09); el visor y su fachada (→ 10); la puerta `scripts/verify-solution-tree.sh` y las pruebas (→ 11); `scripts/build-visor.sh`, `run-api.sh` y el entorno contenido (→ 12); ADR (→ 15); el reporte de hallazgos y las mesas (→ 16); `_legacy/` (→ 17).

---

## §1 Panorama

| Dato | Valor | Fuente |
| --- | --- | --- |
| Carpetas | **20**, una por contrato de verificación | `samples/README.md#L14-L22` |
| Reparto | Domain 3 · Contracts 3 · Application 3 · Infrastructure 3 · Api **4** · Visor 3 · Web 1 (3×5+4+1) | `samples/README.md#L77` |
| Con código y corriendo | **17** (16 desde 2026-08-30 + `api/04` desde 2026-09-13) | `samples/README.md#L5`, `samples/README.md#L14-L22` |
| En esqueleto | **3** (`contracts/01..03`): README y comando previsto, sin código | `samples/README.md#L59-L61` |
| Estructura | `samples/<proyecto>/<NN-slug>/`: nivel extra de espacio de nombres por proyecto de código, desvío declarado de `Rules-Examples.md` §2.3 | `samples/README.md#L46-L50` |
| En la solución | Las 20: 9 `Sample.*.csproj` construidos (domain, application, infrastructure) + 11 nodos `Microsoft.Build.NoTargets/3.7.56` inertes (visor, api, contracts, web) | `samples/README.md#L24-L38`; `GeometriaFactory.sln#L32-L84` (20 proyectos `Sample.*`) |
| Decisión de origen | DC-5 del PO (2026-09-11): todo proyecto bajo el árbol de solución; la puerta de CI impide una carpeta sin nodo (→ 11) | `samples/README.md#L40-L44` |
| Gobierno | `PRODUCT-INTAKE` §16.1 y `Rules-Examples.md` §2.1 | `samples/README.md#L8` |
| Cambios entre 4.0 (5f07b12) y 5.0 (9cc8e3a) | **ninguno** en el dominio (0 archivos A/M/D/R); último cambio de `samples/README.md`: versión 2.3 del 2026-09-13 | `samples/README.md#L93-L97` |

### §1.1 Árbol

```
samples/
├── README.md                    # índice de las 20 carpetas (2.3)
├── domain/         01-basico · 02-intermedio · 03-avanzado         # dotnet run; Sample.Domain.*  -> src/GeometriaFactory.Domain
├── application/    01-basico · 02-intermedio · 03-avanzado         # dotnet run; dobles en memoria -> src/GeometriaFactory.Application
├── infrastructure/ 01-basico · 02-intermedio · 03-avanzado         # dotnet run; 02/03 con almacén propio -> src/GeometriaFactory.Infrastructure
├── contracts/      01-basico · 02-intermedio · 03-avanzado         # ESQUELETO (sólo README + nodo inerte)
├── api/            01-basico · 02-intermedio · 03-avanzado · 04-cliente-http-basico   # bash run.sh + curl
├── visor/          01-basico · 02-intermedio · 03-avanzado         # npm run verify (Playwright 1.48.0)
└── web/            01-datos-seed                                    # bash run.sh, siembra y verifica
```

Referencias de proyecto de los nueve construidos: `samples/domain/01-basico/Sample.Domain.Basico.csproj#L26`, `samples/application/01-basico/Sample.Application.Basico.csproj#L19`, `samples/infrastructure/02-intermedio/Sample.Infrastructure.Intermedio.csproj#L18`.

---

## §2 Anatomía repetida y mecanismos comunes

### §2.1 Piezas de una carpeta

| Pieza | Dónde aparece | Papel | Fuente de ejemplo |
| --- | --- | --- | --- |
| `README.md` | las 20 | copia corta de §1, §3 y §4 del documento gobernante; cabecera con estado, documento, contrato, sonda y comando previsto | `samples/domain/01-basico/README.md#L1-L14` |
| `Program.cs` + `Recorrido/` (domain) o `Actos/` (application, infrastructure/02–03) + `Bitacora.cs` | domain, application (con `Bitacora.cs`); infrastructure/02–03 (sin `Bitacora.cs`); infrastructure/01 sólo `Program.cs` | recorrido en actos numerados `[1]`, `[1b]`… que imprime renglones | `samples/domain/01-basico/Program.cs#L17-L35` |
| `tests/SalidaEsperada.cs` | los 9 .NET | snapshot de §6 transcripto en código y comparación línea por línea | `samples/domain/01-basico/tests/SalidaEsperada.cs#L15-L30` |
| `Dobles/` (`RelojFijo`, repositorios en memoria, `ValidadorDeFigurasDeclarado`) | application/01..03 | sustitutos de los puertos | `samples/application/02-intermedio/Dobles/ValidadorDeFigurasDeclarado.cs#L1-L32` |
| `Escenarios/` · `cuerpos/` · `datos/` (`E1.txt`…`E8.txt`) | **11 carpetas**: api/01, api/02, api/04, application/02, domain/02, infrastructure/01, infrastructure/02, visor/01, visor/02, visor/03, web/01 | escenarios del intake §20 «transcriptos sin modificación» (las 52 copias son idénticas entre sí; frente al intake difieren en espacios finales, ver D-13.15) | `samples/README.md#L89-L91` |
| `run.sh` + `peticiones/` o `coleccion/` + `esperado/salida.txt` | api/01 (`peticiones/`), api/02 (`coleccion/`), api/04 (`peticiones/` + `verificar.sh`); api/03 con `Actos/` y `almacenes/`; web/01 con `datos/` y `verificacion/esperado.txt` | guion HTTP con `curl` y su snapshot | `samples/api/01-basico/run.sh#L1-L15` |
| `escapar.awk` | api/01, api/02, api/04, web/01 | convierte el texto del escenario en literal JSON sin `jq` ni `python3` (no están en la imagen del entorno contenido) | `samples/api/01-basico/cuerpos/escapar.awk#L1-L5` |
| `index.html` + `anfitrion.js` + `tests/*.mjs` + `package.json` | visor/01..03 | página anfitriona que carga `visor/dist/geometriafactory-visor.js` y verificación con Playwright | `samples/visor/01-basico/index.html#L31-L33`; `samples/visor/01-basico/package.json#L6-L11` |
| `Sample.<Segmento>.<Nivel>.csproj` | las 20 | proyecto real o nodo inerte de solución | `samples/api/01-basico/Sample.Api.Basico.csproj#L1-L33` |

**Convención de escenarios:** extensión `.txt` y no `.json`, porque `E-2` no es JSON estrictamente válido (dos comas finales) y reformatearlo rompería la comparación carácter por carácter de `RN-08` — `samples/README.md#L89-L91`.

### §2.2 La comparación corre siempre (`H-13`)

| Hecho | Fuente |
| --- | --- |
| Hasta 2026-08-30 la comparación estaba detrás de `--verificar` y el comando documentado no pasaba la bandera: siete de los nueve .NET devolvían 0 sin comparar | `samples/domain/01-basico/Program.cs#L37-L45` |
| Hoy cada `Program.cs` termina en `return SalidaEsperada.Comparar(...)` (código de salida = veredicto) | `samples/domain/01-basico/Program.cs#L47`, `samples/application/02-intermedio/Program.cs#L116`, `samples/infrastructure/01-basico/Program.cs#L104` |
| infrastructure/02 y 03 suman 1 si hubo excepciones | `samples/infrastructure/02-intermedio/Program.cs#L86`, `samples/infrastructure/03-avanzado/Program.cs#L84` |
| El snapshot vive en código y no se lee del markdown: si se leyera, el sample pasaría siempre | `samples/domain/01-basico/tests/SalidaEsperada.cs#L15-L18` |
| Los códigos de condición van en inglés (decisión `F-03`) | `samples/domain/01-basico/tests/SalidaEsperada.cs#L8-L13` |
| Momento fijo: el dominio no lee el reloj (`ADR-02006`) | `samples/domain/01-basico/Program.cs#L19-L21` |
| api/04: `verificar.sh` compara renglón a renglón contra `esperado/salida.txt`; sale 0/1/2 | `samples/api/04-cliente-http-basico/verificar.sh#L1-L20`, `samples/api/04-cliente-http-basico/verificar.sh#L60-L66` |
| visor/03: tres recorridos escriben en `esperado/.producido.txt` (ignorado por git) y `comparar.mjs` compara al final | `samples/visor/03-avanzado/tests/comun.mjs#L1-L5`; `samples/visor/03-avanzado/tests/comparar.mjs#L1-L8`; `samples/visor/03-avanzado/.gitignore#L1` |

### §2.3 Nodos inertes de solución (11 carpetas)

| Rasgo | Valor | Fuente |
| --- | --- | --- |
| SDK | `Microsoft.Build.NoTargets/3.7.56` | `samples/api/01-basico/Sample.Api.Basico.csproj#L1` |
| Ítems | `EnableDefaultItems=false`; un `None Include="**/*"` que excluye `bin/`, `obj/`, `node_modules/` y el propio csproj | `samples/api/01-basico/Sample.Api.Basico.csproj#L25-L31` |
| Lo que no hay | sin `Exec`, sin `Target`, sin `ProjectReference`; la verificación nunca se engancha a `Build` | `samples/api/01-basico/Sample.Api.Basico.csproj#L14-L16` |
| Por qué glob y no `SolutionItems` | una lista archivo por archivo envejece en silencio (opción D de P-7, la forma del nodo del visor) | `samples/api/01-basico/Sample.Api.Basico.csproj#L7-L12` |
| Efecto en cobertura | `QG-03` no cambia (medido antes y después; evidencia en el historial `3662bf9^`) | `samples/README.md#L27-L38` |

### §2.4 Reglas de seguridad compartidas

| Regla | Cómo se cumple | Fuente |
| --- | --- | --- |
| Ni dirección, ni clave de firma, ni contraseña real escritas | la dirección y la clave llegan del entorno; las contraseñas de utilería se producen al correr; la provisoria la devuelve el servicio | `samples/api/01-basico/run.sh#L10-L14`; `samples/web/01-datos-seed/run.sh#L12-L15` |
| Identidades ficticias | `identidades.env.ejemplo` con variables `GF_SEED_ADMIN_CORREO`, `GF_SEED_ADMIN_NOMBRE`, `GF_SEED_ADMIN_APELLIDO` y correos del dominio de ejemplo `ejemplo.edu` | `samples/web/01-datos-seed/identidades.env.ejemplo#L17-L27` |
| Inspección de umbral cero | `SinSecretosEnLaFuente` cuenta clave de firma, contraseña real y ruta de almacén sobre las fuentes copiadas a `Fuente/`; si no encuentra el árbol, falla en vez de dar cero | `samples/infrastructure/03-avanzado/Inspecciones/SinSecretosEnLaFuente.cs#L3-L19`; `samples/infrastructure/03-avanzado/Sample.Infrastructure.Avanzado.csproj#L22-L23` |
| Clave de firma efímera | infrastructure/03 la genera al correr; api/03 usa la del entorno o una aleatoria de `/dev/urandom` | `samples/infrastructure/03-avanzado/Actos/ActoEmitirAcceso.cs#L19-L25`; `samples/api/03-avanzado/run.sh#L35-L36` |
| No tocar el almacén de trabajo | infrastructure/02 usa un archivo hermano en el directorio de `ConnectionStrings__Store` y lo borra; infrastructure/03 crea y borra dos almacenes propios (tras la pérdida de la cuenta de administrador del 2026-08-15) | `samples/infrastructure/02-intermedio/Almacen.cs#L11-L20`, `samples/infrastructure/02-intermedio/Almacen.cs#L43`; `samples/infrastructure/03-avanzado/Almacen.cs#L1-L12` |

---

## §3 Tabla maestra por capa y nivel

Estado = última corrida **declarada** en `samples/README.md` §3 (líneas que coinciden con §6 del documento gobernante); no se corrió ningún sample al indexar (ver 13 §9). «VER canónico» es el identificador del contrato en la §9 del documento; `samples/README.md` usa la forma corta `VER-0N`, salvo `api/04` (`VER-00004`).

### §3.1 Domain (`GeometriaFactory-Domain`)

| Nivel · carpeta | Qué muestra | Cómo se corre | VER canónico · sonda | Estado declarado | Gobernante |
| --- | --- | --- | --- | --- | --- |
| Básico · `samples/domain/01-basico/` | ciclo de vida de una cuenta: configurar administrador (y rechazo del segundo), alta de alumno, habilitar con provisoria, admisibilidad en tres momentos | `dotnet run --project samples/domain/01-basico` | `VER-02001` · SD-01 | CONFORME 10/10 · 2026-09-12 | `ejemplo-01-basico-dominio.md` 2.1 |
| Intermedio · `samples/domain/02-intermedio/` | trabajo real: constituir con texto original, adoptar piezas y observaciones interpretadas afuera, enviar; escenarios E1, E3–E6, E8 | `dotnet run --project samples/domain/02-intermedio` | `VER-02002` · SD-02 | CONFORME 13/13 · 2026-09-12 | `ejemplo-02-intermedio-dominio.md` 2.1 |
| Avanzado · `samples/domain/03-avanzado/` | acceso, alcance del administrador, desenlace, reseteo; `Inspeccion/` sobre la superficie tipada (condiciones tipadas, dependencias salientes, sin reloj ni conjunto) | `dotnet run --project samples/domain/03-avanzado` | `VER-02003` · SD-03 | CONFORME 13/13 · 2026-09-12 | `ejemplo-03-avanzado-dominio.md` 2.0 |

Fuentes: `samples/README.md#L56-L58`; `samples/domain/01-basico/Program.cs#L23-L33`; `samples/domain/02-intermedio/README.md#L1-L14`; `samples/domain/03-avanzado/README.md#L19-L21`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-01-basico-dominio.md#L114`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-02-intermedio-dominio.md#L111`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-03-avanzado-dominio.md#L114`. Dominio → 05.

### §3.2 Application (`GeometriaFactory-Application`)

| Nivel · carpeta | Qué muestra | Cómo se corre | VER canónico · sonda | Estado declarado | Gobernante |
| --- | --- | --- | --- | --- | --- |
| Básico · `samples/application/01-basico/` | la cuenta entra: alta sin credencial, administrador único, admisibilidad con motivo, cambio de credencial | `dotnet run --project samples/application/01-basico` | `VER-04001` · SD-01 (README local: `SD-04001`) | CONFORME 12/12 · 2026-09-12 | `ejemplo-01-basico-aplicacion.md` 2.0 |
| Intermedio · `samples/application/02-intermedio/` | el ciclo del trabajo con los ocho escenarios del intake §20: cargar con el texto original íntegro, enviar interpretando por el puerto, consultar lo propio con los cuatro estados, retirar sólo desde `Borrador`; resultados de interpretación compuestos a mano en `ResultadosDeclarados.cs` | `dotnet run --project samples/application/02-intermedio` | `VER-04002` · SD-02 (local: `SD-04002`) | CONFORME 14/14 · 2026-09-12 | `ejemplo-02-intermedio-aplicacion.md` 2.0 |
| Avanzado · `samples/application/03-avanzado/` | el administrador: gobierno de cuentas con confirmación y arrastre, revisión de la comisión (`Semilla/ComisionDeEjemplo.cs`), desenlace, reseteo | `dotnet run --project samples/application/03-avanzado` | `VER-04003` · SD-03 (local: `SD-04003`) | CONFORME 15/15 · 2026-09-12 | `ejemplo-03-avanzado-aplicacion.md` 2.0 |

Fuentes: `samples/README.md#L62-L64`; `samples/application/01-basico/README.md#L19-L21`; `samples/application/02-intermedio/README.md#L19-L21`; `samples/application/02-intermedio/Escenarios/ResultadosDeclarados.cs#L7-L12`; `samples/application/03-avanzado/README.md#L19-L21`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-01-basico-aplicacion.md#L116`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-02-intermedio-aplicacion.md#L123`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-03-avanzado-aplicacion.md#L125`.

### §3.3 Infrastructure (`GeometriaFactory-Infrastructure`)

| Nivel · carpeta | Qué muestra | Cómo se corre | VER canónico · sonda | Estado declarado | Gobernante |
| --- | --- | --- | --- | --- | --- |
| Básico · `samples/infrastructure/01-basico/` | la mitad que **no** abre el almacén: leer el texto del alumno con tolerancias `T1`–`T4`, reconstruir piezas, derivar `Area`/`Volumen` y comparar con tolerancia 0.01 y operador estricto; E1–E8 (muestra `S-3`) | `dotnet run --project samples/infrastructure/01-basico` | `VER-06001` · SD-01 (local: `SD-06001`) | CONFORME 13/13 · 2026-09-12 | `ejemplo-01-basico-infraestructura.md` 1.1 |
| Intermedio · `samples/infrastructure/02-intermedio/` | el almacén SQLite real: materializar, consultar con recorte, listado sin componentes frente a detalle, retirar, arrastrar la baja (`Almacen.cs`, `Contexto.cs`) | `dotnet run --project samples/infrastructure/02-intermedio` (exige `ConnectionStrings__Store`) | `VER-06002` · SD-02 | CONFORME 14/14 · 2026-09-12 (almacén propio) | `ejemplo-02-intermedio-infraestructura.md` 2.0 |
| Avanzado · `samples/infrastructure/03-avanzado/` | mecanismos que no guardan: derivar y verificar credencial, provisoria, acceso firmado con cuatro reclamos, reloj por puerto, preparar el almacén; inspección `SinSecretosEnLaFuente` | `dotnet run --project samples/infrastructure/03-avanzado` (exige `ConnectionStrings__Store`) | `VER-06003` · SD-03 | CONFORME 18/18 · 2026-09-12 (almacén propio) | `ejemplo-03-avanzado-infraestructura.md` 2.0 |

Fuentes: `samples/README.md#L65-L67`; `samples/infrastructure/01-basico/README.md#L19-L21`; `samples/infrastructure/02-intermedio/README.md#L19-L21`; `samples/infrastructure/02-intermedio/Almacen.cs#L6-L13`; `samples/infrastructure/03-avanzado/README.md#L19-L21`; `samples/infrastructure/03-avanzado/Almacen.cs#L13-L30`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-01-basico-infraestructura.md#L114`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-02-intermedio-infraestructura.md#L122`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-03-avanzado-infraestructura.md#L132`. Persistencia → 07; seguridad → 08.

### §3.4 Contracts (`GeometriaFactory-Contracts`) — esqueleto

| Nivel · carpeta | Tema declarado | Comando previsto | Estado |
| --- | --- | --- | --- |
| Básico · `samples/contracts/01-basico/` | frontera de sesión y de cuentas: cuatro campos y ninguno que filtre (ni hash de contraseña ni clave de firma) | `dotnet run --project samples/contracts/01-basico` | Esqueleto — sin código |
| Intermedio · `samples/contracts/02-intermedio/` | trabajo, listado y detalle: texto original intacto, proyección que no arrastra | `dotnet run --project samples/contracts/02-intermedio` | Esqueleto — sin código |
| Avanzado · `samples/contracts/03-avanzado/` | error, desenlace y reseteo: quince códigos vivos | `dotnet run --project samples/contracts/03-avanzado` | Esqueleto — sin código |

Sin documento gobernante propio: la categoría 10 se emite por unidad de entrega y Contracts es de las dos; sólo hay README y nodo inerte. Fuentes: `samples/README.md#L17-L20`, `samples/README.md#L59-L61`; `samples/contracts/01-basico/README.md#L1-L21`; `samples/contracts/02-intermedio/README.md#L1-L6`; `samples/contracts/03-avanzado/README.md#L1-L6`. Contratos → 06.

### §3.5 Api (`GeometriaFactory-Api`)

| Nivel · carpeta | Qué muestra | Cómo se corre | VER canónico · sonda | Estado declarado | Gobernante |
| --- | --- | --- | --- | --- | --- |
| Básico · `samples/api/01-basico/` | canje, guardia y envío que no verifica (E-5 y E-8 devuelven `201` en `Borrador` con observación de error); seis peticiones en `peticiones/01..06`, `esperado/codigos-del-contrato.txt` | `bash scripts/reset-db.sh`, `bash scripts/run-api.sh`, después `bash samples/api/01-basico/run.sh` con `GF_API_BASE` y `AccessToken__SigningKey` en el entorno | `VER-00001` · SD-01 | 11/13 con divergencias declaradas · 2026-08-30 | `ejemplo-01-basico-api.md` 1.1 |
| Intermedio · `samples/api/02-intermedio/` | **colección de peticiones reproducible** (`S-2`, `CU-00012`): ocho pasos en `coleccion/1..8` con los ocho escenarios como cuerpo (ver 13 §6) | íd., `bash samples/api/02-intermedio/run.sh` con `GF_API_BASE` | `VER-00002` · SD-02 | 22/23 · 2026-08-30 | `ejemplo-02-intermedio-api.md` 1.0 |
| Avanzado · `samples/api/03-avanzado/` | composición de raíz (cuatro puertos) y arranque en dos fases: **levanta el servicio dos veces**, sobre almacén sano y sobre uno de linaje desconocido que no debe llegar a escuchar; actos de arranque, salud (`A-16` sin acceso), inspección de composición | `bash scripts/build.sh`, `bash scripts/reset-db.sh`, después `bash samples/api/03-avanzado/run.sh` (puerto `GF_API_PUERTO`, por omisión 5080) | `VER-00003` · SD-03 | 9/10 · 2026-08-31 (la divergencia: el `503` de `A-16` sin camino) | `ejemplo-03-avanzado-api.md` 2.0 |
| Básico por capacidad · `samples/api/04-cliente-http-basico/` | cliente propio contra `/v1/` **sin el repositorio**: descubrir `/openapi/v1.json`, canjear como persona, listar, enviar E-1 y alcanzar la cuota leyendo el `429` con `Retry-After` | `API_EMAIL=... API_PASSWORD=... bash samples/api/04-cliente-http-basico/run.sh` (sólo `curl`, `bash`, `awk`, `sed`) | `VER-00004` · SD-00004 | CONFORME 6/6 · 2026-09-13 (servicio de la rama en el puerto 5081, desde una copia fuera del repo) | `ejemplo-04-cliente-http-basico-api.md` 1.0 |

Fuentes: `samples/README.md#L68-L71`; `samples/api/01-basico/README.md#L21`; `samples/api/01-basico/esperado/salida.txt#L1-L13`; `samples/api/02-intermedio/README.md#L21`; `samples/api/02-intermedio/run.sh#L1-L16`; `samples/api/03-avanzado/run.sh#L1-L19`; `samples/api/03-avanzado/README.md#L6`; `samples/api/03-avanzado/README.md#L31-L37`; `samples/api/04-cliente-http-basico/run.sh#L1-L26`; `samples/api/04-cliente-http-basico/esperado/salida.txt#L1-L6`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-01-basico-api.md#L116-L127`. Superficie → 06.

**api/03 en detalle:** arranca `src/GeometriaFactory.Api` con `dotnet run` sobre un directorio temporal propio; `almacenes/almacen.cs` es un archivo C# suelto (`#:package Microsoft.Data.Sqlite@10.0.11`) que lee el linaje o compone el almacén roto, porque el entorno no tiene `sqlite3` ni `python3`; `almacenes/linaje-desconocido.md` aclara que ese almacén es una condición provocada y no un dato del producto — `samples/api/03-avanzado/run.sh#L35-L67`; `samples/api/03-avanzado/almacenes/almacen.cs#L1-L12`; `samples/api/03-avanzado/almacenes/linaje-desconocido.md#L1-L7`; `samples/api/03-avanzado/Actos/ActoSalud#L1-L12`.

**api/04 en detalle:** cinco pasos y no más; la API autentica personas y no aplicaciones (`ADR-00009`), por eso no hay clave de cliente ni el sample crea cuentas; el paso 5 gasta la cuota de la persona a propósito (por omisión 60 por minuto, tope del bucle `API_TOPE_CUOTA` = 130); lo que depende del despliegue se informa con `·` y no entra al snapshot — `samples/api/04-cliente-http-basico/run.sh#L11-L26`; `samples/api/04-cliente-http-basico/run.sh#L181`; `samples/api/04-cliente-http-basico/README.md#L47-L51`; `samples/api/04-cliente-http-basico/README.md#L77`.

### §3.6 Visor (`GeometriaFactory-Visor`) — las tres partes de `S-1`

| Nivel · carpeta | Qué muestra | Cómo se corre | VER canónico · sonda | Estado declarado | Gobernante |
| --- | --- | --- | --- | --- | --- |
| Básico · `samples/visor/01-basico/` | página integradora mínima: crear la escena, dibujar las tres piezas de E-1, liberar; datos en `datos/E1.txt` + `datos/E1-piezas.js` | `bash scripts/build-visor.sh && npm --prefix samples/visor/01-basico run verify` | `VER-12001` · SD-13 | CONFORME 9/9 · 2026-09-12 | `GeometriaFactory-Web/10-Examples/ejemplo-01-basico.md` 2.0 |
| Intermedio · `samples/visor/02-intermedio/` | árbol y escena sincronizados por índice; ninguna pieza desaparece sin quedar enumerada (E2, E5–E8, `datos/piezas.js`) | íd. con `02-intermedio` (`tests/lectura-y-seleccion.mjs`) | `VER-12002` · SD-14 | CONFORME 16/16 · 2026-09-12 (documento 2.1, acto `[15]` `onPieceSelected`) | `ejemplo-02-intermedio.md` 2.1 |
| Avanzado · `samples/visor/03-avanzado/` | las seis funciones de la fachada sin backend, dos movimientos prendidos, contador de red en cero; `seis-funciones-sin-backend` (`CU-12006`), `gobierno-del-movimiento` (`CU-12007`), `puertas-tecnicas` (`PT-02`, `PT-03`), `comparar` | íd. con `03-avanzado` (cuatro `node` encadenados) | `VER-12003` · SD-15 | CONFORME 17/17 · 2026-09-12 | `ejemplo-03-avanzado.md` 2.0 |

Fuentes: `samples/README.md#L72-L74`, `samples/README.md#L85`; `samples/visor/01-basico/README.md#L19-L35`; `samples/visor/02-intermedio/README.md#L21`; `samples/visor/03-avanzado/README.md#L21`; `samples/visor/02-intermedio/package.json#L7`; `samples/visor/03-avanzado/package.json#L7`; `samples/visor/03-avanzado/tests/seis-funciones-sin-backend.mjs#L1-L2`; `samples/visor/03-avanzado/tests/gobierno-del-movimiento.mjs#L1`; `samples/visor/03-avanzado/tests/puertas-tecnicas.mjs#L1`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/ejemplo-01-basico.md#L121`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/ejemplo-02-intermedio.md#L125`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/ejemplo-03-avanzado.md#L141`. Visor → 10.

**Navegador de verdad, no un doble:** los recorridos usan Chromium por Playwright `1.48.0` con la misma imagen que `visor/verification/lifecycle.mjs` usa para `PT-02` — `samples/visor/01-basico/tests/recorrido-basico.mjs#L1-L8`; `samples/visor/03-avanzado/tests/comun.mjs#L6`. La corrida verificada de visor/02 declara la imagen `mcr.microsoft.com/playwright:v1.48.0-jammy` — `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/ejemplo-02-intermedio.md#L147-L150`.

**Por qué dos archivos de datos en visor/01:** el visor ya no recibe el texto del alumno (`loadJson` pasó a `loadPieces` el 2026-08-16 por `ADR-08006`); el sample no reconstruye nada, y las piezas salen de correr el intérprete real sobre `E1.txt` — `samples/visor/01-basico/datos/POR-QUE-DOS-ARCHIVOS.md#L1-L13`.

### §3.7 Web (`GeometriaFactory-Web`)

| Nivel · carpeta | Qué muestra | Cómo se corre | VER canónico · sonda | Estado declarado | Gobernante |
| --- | --- | --- | --- | --- | --- |
| Básico (por capacidad `datos-seed`) · `samples/web/01-datos-seed/` | siembra el dato de la demostración: administrador, dos alumnos, los ocho escenarios enviados y dos resueltos (Pendiente 4, Borrador 2, Aprobado 1, Rechazado 1); verifica sin navegador ni front construido | `bash samples/web/01-datos-seed/run.sh` con `GF_API_BASE` (exige `run-api` y `reset-db`) | `VER-10001` · SD-62 | 13/13 sin divergencias · 2026-08-30 | `GeometriaFactory-Web/10-Examples/ejemplo-01-datos-seed.md` 1.1 |

Fuentes: `samples/README.md#L75-L76`; `samples/web/01-datos-seed/README.md#L21`; `samples/web/01-datos-seed/run.sh#L1-L22`; `samples/web/01-datos-seed/verificacion/esperado.txt#L1-L13`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/ejemplo-01-datos-seed.md#L116`. Front → 09.

---

## §4 Precondiciones y variables por tipo de sample

| Tipo | Precondiciones | Variables leídas (sólo nombres) | Salida | Fuente |
| --- | --- | --- | --- | --- |
| .NET domain / application / infrastructure/01 | entorno contenido con .NET; nada más | — | 0 si CONFORME, 1 si difiere | `samples/domain/01-basico/Program.cs#L47` |
| .NET infrastructure/02–03 | directorio configurado del almacén | `ConnectionStrings__Store` (sin ella el sample se detiene); infrastructure/03 además lee `AccessToken__SigningKey` para la inspección de umbral cero | íd. + 1 por excepciones | `samples/infrastructure/03-avanzado/Almacen.cs#L15-L18`; `samples/infrastructure/03-avanzado/Program.cs#L62-L66` |
| api/01, api/02 | `reset-db` + `run-api` dentro del entorno contenido | `GF_API_BASE` (sin ella sale 2); api/01 además `AccessToken__SigningKey` para fabricar un acceso vencido (firma de verdad con `exp` del pasado) y buscar fugas de la clave en las respuestas | 0 / 1 / 2 | `samples/api/01-basico/run.sh#L17-L21`; `samples/api/01-basico/run.sh#L128-L140`, `samples/api/01-basico/run.sh#L227`; `samples/api/02-intermedio/run.sh#L21-L24` |
| api/03 | el servicio ya construido (`scripts/build.sh`: el guion lo arranca con `dotnet run -c Debug --no-build`) y `reset-db`; el servicio lo levanta y detiene el propio sample | `GF_API_PUERTO` (5080 por omisión); `ConnectionStrings__Store` y `AccessToken__SigningKey` los fija el guion para el servicio | 0 / 1 | `samples/api/03-avanzado/run.sh#L18-L38`; `samples/api/03-avanzado/run.sh#L122-L125`; `samples/api/03-avanzado/README.md#L23-L37` |
| api/04 | un alumno (papel `Student`) ya habilitado por el administrador; ningún archivo del repo | `API_BASE_URL` (por omisión la superficie publicada `api-geometria.aplicada.stream`), `API_EMAIL`, `API_PASSWORD`, `API_TOPE_CUOTA` | 2 sin credenciales; 0/1 por `verificar.sh` | `samples/api/04-cliente-http-basico/run.sh#L29-L38`; `samples/api/04-cliente-http-basico/README.md#L27-L28` |
| visor/01..03 | archivo de guion generado (`scripts/build-visor.sh`), navegador con capacidad 3D, Node | — | código de `node` | `samples/visor/01-basico/README.md#L23-L35` |
| web/01 | `run-api` + `reset-db` | `GF_API_BASE`; identidades de `identidades.env.ejemplo` | 0 / 1 / 2 | `samples/web/01-datos-seed/run.sh#L19-L22`; `samples/web/01-datos-seed/run.sh#L238-L241` |

Las direcciones locales de prueba que traen los guiones y documentos (loopback del host con puertos 5080/5081) no se transcriben. Guiones de entorno → 12.

---

## §5 Muestras nombradas del intake §18

| Muestra | Qué es | Dónde vive | Fuente |
| --- | --- | --- | --- |
| `S-1` | página integradora sin backend, que prueba el punto de extensión | las tres carpetas de `samples/visor/` | `samples/README.md#L85` |
| `S-2` | colección de peticiones HTTP de la API | `samples/api/02-intermedio/` | `samples/README.md#L86` |
| `S-3` | juego de datos de los ocho escenarios en archivos sueltos | `samples/infrastructure/01-basico/Escenarios/` | `samples/README.md#L87` |

Las tres muestras **no** son el conjunto de las carpetas (`PRODUCT-INTAKE` 1.25 §18) — `samples/README.md#L79-L81`.

---

## §6 Colección de peticiones reproducible (`CU-00012`)

Documento: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/CU-00012-Ejercitar-La-Superficie-Con-La-Coleccion-De-Peticiones-Reproducible.md` 1.4, Aprobado, 2026-08-12 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/CU-00012-Ejercitar-La-Superficie-Con-La-Coleccion-De-Peticiones-Reproducible.md#L1-L8`). Implementación: `samples/api/02-intermedio/run.sh` + `coleccion/`.

**Reproducibilidad:** 3 pasos sobre un máximo de 5 (intake §18): reiniciar el almacén → correr el servicio → ejecutar la colección — `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/CU-00012-Ejercitar-La-Superficie-Con-La-Coleccion-De-Peticiones-Reproducible.md#L52-L60`.

| # | Archivo | Qué ejercita | Puntos de acceso |
| --- | --- | --- | --- |
| 1 | `samples/api/02-intermedio/coleccion/1-administrador` | configurar administrador y comprobar que un segundo intento no procede (`INV-05`) | A-03 |
| 2 | `samples/api/02-intermedio/coleccion/2-cuenta-de-alumno` | registrar, habilitar (devuelve provisoria) y cambiar contraseña | A-02, A-01, A-06, A-07, A-05 |
| 3 | `samples/api/02-intermedio/coleccion/3-canje-de-los-dos-papeles` | canjear como alumno y como administrador | A-01 |
| 4 | `samples/api/02-intermedio/coleccion/4-envio-de-los-ocho` | enviar los ocho escenarios como cuerpo (`cuerpos/E1..E8.txt`) | A-10 |
| 5 | `samples/api/02-intermedio/coleccion/5-listado-y-detalle` | listar y abrir detalle con los dos papeles | A-13, A-14 |
| 6 | `samples/api/02-intermedio/coleccion/6-desenlace` | aprobar uno y rechazar otro, con y sin comentario | A-15 |
| 7 | `samples/api/02-intermedio/coleccion/7-caminos-prohibidos` | forzar contra la superficie lo que las reglas prohíben (bloqueante del intake) | A-12, A-15, A-11 |
| 8 | `samples/api/02-intermedio/coleccion/8-reseteo-y-confinamiento` | resetear y comprobar confinamiento al cambio | A-09, A-05, A-13 |

Tabla: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/CU-00012-Ejercitar-La-Superficie-Con-La-Coleccion-De-Peticiones-Reproducible.md#L66-L73`. El orden no se elige en el guion: es el de `CU-00012` §4, y el paso 7 es el que justifica la colección — `samples/api/02-intermedio/run.sh#L5-L13`; `samples/api/02-intermedio/coleccion/1-administrador#L1-L8`.

| Criterio | Exige |
| --- | --- |
| CA-01 | 3 pasos desde clon limpio, dentro del entorno contenido |
| CA-02 | cuerpos idénticos a los escenarios del intake §20 (0 inventados, 0 modificados, con comas finales) |
| CA-03 | 8 envíos, 8 éxitos, 6 en `Pendiente` y 2 en `Borrador` (E-5 y E-8) |
| CA-04 | dos corridas con reinicio entre medio dan el mismo resultado |
| CA-05 | el paso 7 fuerza eliminación fuera de `Borrador`, eliminación ajena y desenlace indebido |
| CA-06 | tras el reseteo la guardia rechaza; tras el cambio, la misma petición procede |
| CA-07 | 0 claves de firma, contraseñas reales o direcciones de producción en los archivos |
| CA-08 | ejercita 13 de 15 puntos (A-01..03, A-05..07, A-09..15); A-08 y A-16 quedan fuera, declarados |

Fuente: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/CU-00012-Ejercitar-La-Superficie-Con-La-Coleccion-De-Peticiones-Reproducible.md#L108-L119`. El alcance de ocho escenarios (y no los dos de §18 `S-2`) lo resolvió el PO en `PRODUCT-INTAKE` 1.29 §18 — `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L105-L114`.

---

## §7 Documentos `10-Examples` por unidad de entrega

Cada `ejemplo-*.md` sigue las diez secciones de `Rules-Examples.md` §4.2: 1 Objetivo · 2 Nivel · 3 Prerequisites · 4 Cómo correrlo · 5 Estructura del código · 6 **Qué esperar** (snapshot) · 7 Variaciones · 8 Trazabilidad · 9 Contrato de verificación (YAML) · 10 Control de cambios — `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-01-basico-api.md#L17-L158`.

### §7.1 `GeometriaFactory-Api/10-Examples/` (README 2.1, Aprobado, 2026-09-13)

| Documento | Versión | Carpeta | Setup | CU ilustrados | VER | Evidencia en §9 |
| --- | --- | --- | --- | --- | --- | --- |
| `ejemplo-01-basico-api.md` | 1.1 | `samples/api/01-basico/` | 5-10 min | CU-00001, CU-00002, CU-00009 | VER-00001 | No verificado — sin código |
| `ejemplo-02-intermedio-api.md` | 1.0 | `samples/api/02-intermedio/` | 5-10 min | CU-00003..00008, CU-00012 | VER-00002 | No verificado — sin código |
| `ejemplo-03-avanzado-api.md` | 2.0 | `samples/api/03-avanzado/` | 10-15 min | CU-00010, CU-00011 | VER-00003 | No verificado — sin código |
| `ejemplo-04-cliente-http-basico-api.md` | 1.0 | `samples/api/04-cliente-http-basico/` | 2-5 min | CU-00022, CU-00026, CU-00028 | VER-00004 | 2026-09-13, CONFORME |
| `ejemplo-01-basico-dominio.md` | 2.1 | `samples/domain/01-basico/` | — | — | VER-02001 | VERIFICADO 2026-08-29 |
| `ejemplo-02-intermedio-dominio.md` | 2.1 | `samples/domain/02-intermedio/` | — | — | VER-02002 | VERIFICADO 2026-08-29 |
| `ejemplo-03-avanzado-dominio.md` | 2.0 | `samples/domain/03-avanzado/` | — | — | VER-02003 | VERIFICADO 2026-08-29 |
| `ejemplo-0N-<nivel>-aplicacion.md` (×3) | 2.0 | `samples/application/0N-*` | — | — | VER-04001..04003 | No verificado — sin código |
| `ejemplo-01-basico-infraestructura.md` | 1.1 | `samples/infrastructure/01-basico/` | — | — | VER-06001 | No verificado — sin código |
| `ejemplo-0N-<nivel>-infraestructura.md` (02, 03) | 2.0 | `samples/infrastructure/0N-*` | — | — | VER-06002, 06003 | No verificado — sin código |
| `CU-00012-…Coleccion-De-Peticiones-Reproducible.md` | 1.4 | `samples/api/02-intermedio/` | — | — | — | (ver 13 §6) |

Fuentes: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L1-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L65-L72`; cabeceras `#L6` de cada documento (p. ej. `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-03-avanzado-api.md#L6`); evidencias en `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-01-basico-api.md#L152-L153`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-01-basico-dominio.md#L131-L134`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-04-cliente-http-basico-api.md#L195-L197`.

Decisiones del README:

| Decisión | Fuente |
| --- | --- |
| Los cuatro `ejemplo-01-basico` **no se consolidaron**: son cuatro samples con contratos distintos; se renombraron `ejemplo-0N-<nivel>-<proyecto>.md` (salida S4) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L31-L51` |
| `_fusion/` se retira; lo absorbido va a `_legacy/2026-08-16-consolidacion-m10/` (→ 17) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L50-L53` |
| Cobertura de los tres primeros: 12/12 CU (3+7+2), 13/15 puntos en la colección, 8/8 escenarios | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L78-L84` |
| El cuarto es un sample adicional por capacidad: agrega **lugar** (ejerce `/v1/` desde afuera), no cobertura; sus `CU-000NN` son de la numeración vigente y los de las filas 01–03, de la previa | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L76` |
| Convenciones: contra el servicio real, ≤5 pasos, ningún dato inventado, ninguna clave ni dirección de producción, los samples no acuñan códigos | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L118-L127` |
| Cuatro desvíos de estructura respecto de `Rules-Examples.md` §2.3 (segmento `api/`, slug del segundo sin herramienta, ningún SDK generado, `04-cliente-http-basico` con el slug que §2.3 reserva para el primero) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L129-L141` |
| Lo que ningún sample verifica (17 códigos vivos en las dos direcciones, umbrales, pirámide, cobertura) queda en `tests/GeometriaFactory.Integration.Tests` (→ 11) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L103` |

### §7.2 `GeometriaFactory-Web/10-Examples/` (README 2.1, Aprobado, 2026-08-16)

| Documento | Versión | Carpeta | VER | Evidencia en §9 |
| --- | --- | --- | --- | --- |
| `ejemplo-01-datos-seed.md` | 1.1 | `samples/web/01-datos-seed/` (único de la tabla maestra; 10-15 min; CU-10005, CU-10006, CU-10008; 3/10 CU, 8/8 escenarios) | VER-10001 | No verificado — sin código |
| `ejemplo-01-basico.md` | 2.0 | `samples/visor/01-basico/` | VER-12001 | No verificado — sin código |
| `ejemplo-02-intermedio.md` | 2.1 | `samples/visor/02-intermedio/` | VER-12002 | Verificado 2026-09-12 |
| `ejemplo-03-avanzado.md` | 2.0 | `samples/visor/03-avanzado/` | VER-12003 | No verificado — sin código |

Fuentes: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L1-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L47-L57`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/ejemplo-01-datos-seed.md#L139-L140`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/ejemplo-02-intermedio.md#L147-L150`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/ejemplo-03-avanzado.md#L164-L165`.

| Decisión | Fuente |
| --- | --- |
| La categoría se consolidó el 2026-08-16 absorbiendo los documentos de `GeometriaFactory-Visor`; los samples del visor no se fundieron con los del portal | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L32-L39` |
| Un sample de Web y no dos: `web-monolith` pide «tema custom» sólo si hay punto de extensión visual, y Web no lo tiene (`tiene_extensibilidad=false`; el único punto de extensión es la fachada del visor) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L71-L83` |
| Estructura: `/samples/web/01-datos-seed/` en lugar de `/samples/01-datos-seed/` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L115-L119` |
| La sonda entra a la matriz de sensado de Web como `SD-10062` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L67` |

---

## §8 Hallazgos que produjeron los samples (resumen)

El reporte `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md` pertenece a 16; acá sólo lo que explica el estado de las carpetas.

| Dato | Valor | Fuente |
| --- | --- | --- |
| Estado | **14 emitidos: 12 cerrados, 2 retirados (`H-04`, `H-07`), 0 vivos** | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L16-L35` |
| Defectos reales en código | `H-01` (una selección rechazada borraba la vigente, visor) y `H-02` (apagar un movimiento = **detener**, decisión del PO); los dos del visor | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L22-L23`; `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L72-L74` |
| `H-13` | siete de nueve samples .NET no verificaban con su comando → comparación siempre, 9/9 CONFORME (ver 13 §2.2) | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L34` |
| Recuento histórico (16 samples, 2026-08-30) | cinco exactos (los tres de domain, `infrastructure/01-basico`, `web/01-datos-seed`); el resto con divergencias declaradas, luego absorbidas al pasar los §6 a 2.0 salvo api/01–03 (inferido de comparar con el estado de `samples/README.md` §3) | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L57-L69`; `samples/README.md#L56-L76` |
| Abiertos fuera del producto | matriz de propagación de ADR en el framework, disparador (iii) de `ADR-00004` §2.1, rol conciliador de la mesa | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L37-L43` |

---

## §9 Divergencias y no verificable

| Id | Tipo | Observación | Fuentes |
| --- | --- | --- | --- |
| D-13.1 | divergencia | La evidencia de §9 de 12 de los 17 `ejemplo-*.md` dice «No verificado — sin código», mientras `samples/README.md` §3 registra corridas CONFORME (application, infrastructure, visor/01, visor/03, web/01) o con divergencias (api/01–03). Sólo los tres de dominio, visor/02 y api/04 registran evidencia. | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-01-basico-aplicacion.md#L135-L136`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/ejemplo-01-datos-seed.md#L139-L140`; `samples/README.md#L62-L75` |
| D-13.2 | obsoleto | Los README de `10-Examples` siguen en la pasada de diseño: Api §1 habla de «tres markdown explicativos» (la carpeta tiene 13 `ejemplo-*.md` y `CU-00012`), declara las tres primeras carpetas «esqueletadas» y §3 pone `VER-00001..3` en «No verificado — sin código»; Web §1 y §3, lo mismo para `VER-10001`. | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L57-L59`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L92-L94`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L43-L45`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L65` |
| D-13.3 | contradicción | api/01: su README dice «las 13 líneas coinciden con §6» desde la corrección del 2026-08-30; `samples/README.md` §3 lo registra 11/13 con divergencias declaradas. | `samples/api/01-basico/README.md#L6`; `samples/README.md#L68` |
| D-13.4 | obsoleto | api/03: 9/10 en `samples/README.md` y en su README; la tabla de recuento del reporte §2 sigue en 7/10, aunque el control de cambios 6.0 del mismo reporte registra el paso de 7/10 a 9/10 (→ 16). | `samples/README.md#L70`; `samples/api/03-avanzado/README.md#L6`; `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L64`; `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L280` |
| D-13.5 | obsoleto | Los README de las carpetas citan la versión del documento gobernante como «1.0» aunque el documento está en 2.0 o 2.1 (domain/01 → 2.1, application/01..03 → 2.0, infrastructure/02–03 → 2.0, api/03 → 2.0, visor/01 → 2.0, visor/03 → 2.0) o en 1.1 (api/01, infrastructure/01); y los de api/01–03 y application/01 rotulan el enlace con el nombre previo al renombre (`ejemplo-0N-<nivel>.md`) aunque la ruta apunta al nuevo. | `samples/domain/01-basico/README.md#L7`; `samples/application/01-basico/README.md#L7`; `samples/infrastructure/02-intermedio/README.md#L7`; `samples/api/01-basico/README.md#L7`; `samples/api/03-avanzado/README.md#L7`; `samples/visor/01-basico/README.md#L7`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-01-basico-dominio.md#L6`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/ejemplo-02-intermedio-infraestructura.md#L6` |
| D-13.6 | divergencia | Sondas: `samples/README.md` §3 asigna `SD-01/02/03` a application e infrastructure/01, pero sus README locales dicen `SD-04001..04003` y `SD-06001`; domain/02–03 dicen `SD-02002`/`SD-02003`; web dice `SD-62` frente a `SD-10062` del README de Web. Los VER se abrevian `VER-0N` frente a los canónicos `VER-02001`, `VER-04001`, `VER-06001`, `VER-12001`, `VER-10001`. | `samples/README.md#L56-L75`; `samples/application/01-basico/README.md#L9`; `samples/infrastructure/01-basico/README.md#L9`; `samples/domain/02-intermedio/README.md#L9`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L67` |
| D-13.7 | obsoleto | Enlaces a `SDD/Docs/Proyectos/…` (ruta inexistente desde la migración 8.0, según `samples/README.md` 2.0) siguen en la «Sonda de sensado» de api/01–03 y en documento y sonda de contracts/01–03. | `samples/api/01-basico/README.md#L9`; `samples/contracts/01-basico/README.md#L7-L9`; `samples/README.md#L100` |
| D-13.8 | divergencia | `samples/README.md` §5 dice que los escenarios `.txt` están en «las siete carpetas que los usan»; en 9cc8e3a son **once** (ver 13 §2.1). | `samples/README.md#L91` |
| D-13.9 | obsoleto | `samples/README.md` §2 remite al desvío declarado en «los siete `README.md` de la categoría 10»; desde la consolidación del 2026-08-16 la categoría tiene dos README, uno por unidad de entrega. | `samples/README.md#L50`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L31-L35` |
| D-13.10 | otro | La fila de `web/01-datos-seed/` en la tabla §3 de `samples/README.md` está partida en dos renglones: el estado cae en un renglón que empieza con espacio y la tabla Markdown se corta. | `samples/README.md#L75-L76` |
| D-13.11 | divergencia | `datos/POR-QUE-DOS-ARCHIVOS.md` nombra `E1-piezas.json`, pero el archivo y el `<script>` de la página son `E1-piezas.js`; el README de visor/01 todavía dice «cargar el texto del escenario» y «pegar el texto de E-1 en el área de texto», cuando la página aclara que el visor no la lee (y el área es de sólo lectura). | `samples/visor/01-basico/datos/POR-QUE-DOS-ARCHIVOS.md#L3-L5`; `samples/visor/01-basico/index.html#L24-L33`; `samples/visor/01-basico/README.md#L21`; `samples/visor/01-basico/README.md#L36` |
| D-13.12 | obsoleto | `samples/README.md` cita evidencia de corridas en `git show 3662bf9^:evidencia/…` (la carpeta se retiró del árbol, PR #207); en la trazabilidad del README de Api, el **rótulo** del enlace a `CU-00012` muestra la ruta previa `../02-Especificacion-Funcional/Casos-De-Uso/CU-00012-…` y la versión 1.2, aunque el destino es el archivo de `10-Examples/` (que existe, en 1.4). | `samples/README.md#L97`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/README.md#L11`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/CU-00012-Ejercitar-La-Superficie-Con-La-Coleccion-De-Peticiones-Reproducible.md#L6` |
| D-13.13 | contradicción | En el reporte de hallazgos, `H-12` figura «Cerrado 08-31» en el índice §0 y en §8, y «ABIERTO» en el título de §5bis.3 (→ 16). | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L33`; `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L175`; `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L237` |
| D-13.14 | otro | `api/04` usa por omisión la superficie publicada (`api-geometria.aplicada.stream`) y su paso 5 agota a propósito la cuota de la persona; correrlo sin `API_BASE_URL` pega contra producción. Declarado en el README. | `samples/api/04-cliente-http-basico/run.sh#L29`; `samples/api/04-cliente-http-basico/README.md#L51` |
| D-13.15 | divergencia | Medido al verificar: las 52 copias de `E1.txt`…`E8.txt` en las 11 carpetas son idénticas entre sí (un hash por escenario). Contra los bloques de `PRODUCT-INTAKE` §20, `E-2` y `E-5`…`E-8` coinciden carácter por carácter; `E-1`, `E-3` y `E-4` difieren sólo en los espacios al final de renglón (el intake los trae en 32, 8 y 8 renglones; los samples no). Choca con la letra de «sin modificación» (`samples/README.md` §5), de `CA-02` (0 textos modificados) y del README de Web («carácter por carácter»). | `samples/README.md#L91`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/CU-00012-Ejercitar-La-Superficie-Con-La-Coleccion-De-Peticiones-Reproducible.md#L113`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/README.md#L57`; `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1442-L1501`; `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1562-L1577`; `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1594-L1609`; `samples/infrastructure/01-basico/Escenarios/E1.txt#L1-L5` |
| NV-13.1 | **no verificado** | Ningún sample se corrió al indexar (regla de lectura sola); los estados son los declarados, última corrida 2026-09-13. Motivo: los .NET y los de api/web exigen build, almacén y servicio con turno de cómputo. | `samples/README.md#L54-L76` |
| NV-13.2 | **no verificado** | Si los espacios finales de `E-1`, `E-3` y `E-4` en el intake son parte del dato o un efecto de la edición del markdown no lo dice ninguna fuente leída; tampoco se corrió ninguna sonda para ver si la diferencia cambia un resultado (D-13.15). | `samples/README.md#L91`; `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md#L1442-L1501` |

---

## §10 Fuentes

- `samples/README.md`
- `samples/**`
- `samples/visor/03-avanzado/.gitignore`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/10-Examples/*.md`
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/10-Examples/*.md`
- `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md` (consultado; su índice es 16)
- `GeometriaFactory.sln` (consultado; su índice es 04)
- `SDD/Intake/PRODUCT-INTAKE-Fabrica-De-Geometria.md` (consultado §20 para D-13.15; su índice es 02)
