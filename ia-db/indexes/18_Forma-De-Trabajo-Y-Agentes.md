# 18 · Forma de trabajo: contrato de agentes, convenciones, delegación y eventualidades

> **Propósito:** cómo se trabaja en Lab-Geometria: qué hace un agente para construir, probar y cerrar un cambio, qué convenciones sigue, qué no toca sin confirmación humana, cómo se delega el merge, dónde se asientan las eventualidades del entorno y qué plan documental de la categoría 11 (producto y unidades) rige la documentación de entrega.
> **Fuente primaria:** `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md` (fuente) y `AGENTS.md` (derivado); complementan `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md`, `.editorconfig` y los tres `README.md` de la categoría 11.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** la norma de nombres y su tabla §6 (→ 14), los guiones de prueba, cobertura y verificadores de etapa (→ 11), construcción, `Directory.Build.props`, imágenes y despliegue (→ 12), el almacén y `scripts/store-path.sh` (→ 07), el catálogo de códigos de condición (→ 05), la superficie HTTP (→ 06), el corpus `SDD/Docs/` como conjunto (→ 01), las mesas que motivaron los cambios (→ 16), el contenido de `_legacy/` (→ 17).

---

## §1 Mapa del dominio

### §1.1 Archivos y rol

| Archivo | Rol | Versión declarada | Cita |
| --- | --- | --- | --- |
| `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md` | **Fuente** del contrato de agentes (`DOC-PRODUCTO-CONTRATO-AGENTES-01`, owner AG-00110, Momento 2) | frontmatter `1.0` / 2026-08-30; control de cambios llega a `1.1` / 2026-09-14 (ver 18 §9) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L1-L14` |
| `AGENTS.md` | **Derivado** del contrato; «No editar acá» | sin versión propia | `AGENTS.md#L1-L5` |
| `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md` | Bitácora `EVE-xxxxx` (`DOC-PRODUCTO-BITACORA-EVENTUALIDADES-01`) | `1.1` / 2026-08-30 | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L1-L14` |
| `SDD/Docs/Producto/11-Documentacion/README.md` | Plan documental de nivel producto (`DOC-PRODUCTO-README-01`, Momento 1) | frontmatter `1.3`; cabecera `1.4` | `SDD/Docs/Producto/11-Documentacion/README.md#L1-L28` |
| `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md` | Plan documental de la unidad Api (`DOC-API-README-01`) | frontmatter `1.1`; cabecera `2.0` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L1-L29` |
| `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md` | Plan documental de la unidad Web (`DOC-WEB-README-01`) | frontmatter `1.1`; cabecera `2.0` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L1-L29` |
| `.editorconfig` | Puerta de estilo (apartamiento AP-01) | — | `.editorconfig#L1-L43` |
| `SDD/Docs/Producto/11-Documentacion/_legacy/**` | Estados anteriores (README 1.1 del 2026-08-17, contrato 1.0 del 2026-09-14); no se indexan aquí (→ 17) | — | — |

El dominio no tuvo cambios entre la 4.0 (`5f07b12`) y `9cc8e3a`: el último commit de estas carpetas es `be83e8e` (2026-10-27, delegación del merge en `AGENTS.md`).

### §1.2 Relación fuente → derivado

```
Contrato-Agentes.md (fuente, Momento 2)
 ├─ §1 Qué es ............... → AGENTS.md «Qué es este repositorio»
 ├─ §2 Construir ............ → AGENTS.md «Construir» (sin verify-explicit-configuration)
 ├─ §3 Probar ............... → AGENTS.md «Probar»
 ├─ §4 Convenciones ......... → AGENTS.md «Convenciones» (sin la cláusula de PR inseparables)
 ├─ §5 Antes de terminar .... → AGENTS.md «Antes de terminar un cambio»
 ├─ §6 Límites .............. → AGENTS.md «Límites» + «Delegación del merge» (sólo en el derivado)
 ├─ §7 A dónde ir (12 filas)  → AGENTS.md «A dónde ir» (7 filas)
 └─ (no está en la fuente) .. → AGENTS.md «Notas del entorno» (resumen de la bitácora)
```

Regla: si divergen, manda el contrato y `AGENTS.md` se regenera; se emite en la primera corrida del Momento 2 y se refresca en cada una (`SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L24-L24`; `AGENTS.md#L3-L5`).

---

## §2 Historia del contrato y del derivado

| Versión | Fecha | Qué cambió | Cita |
| --- | --- | --- | --- |
| Contrato 1.0 | 2026-08-30 | Emisión inicial; cierra `I-02`, único bloqueante del incremento `I-1` de la Fase I (sin el contrato, el paso 4 de la fase no corría); siete puntos de `Rules-Documentacion.md` §4.2; límites tomados del incidente del almacén (2026-08-15), la propiedad de `PROMPTs/` y el despliegue local del PO | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L140-L140` |
| Contrato 1.1 | 2026-09-14 | Por R-18 de la mesa del 2026-09-14 (→ 16): §3 E2E fuera de `test.sh`; §6 contenedores protegidos pasan a `lab-geometria-web/api` y fusionar pasa al agente; §7 de diez documentos citados ocho no existían (`DD-R9-2`); `AGENTS.md` regenerado; estado anterior en `_legacy/2026-09-14/Contrato-Agentes-v1.0.md` | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L141-L141` |
| `AGENTS.md` | 2026-10-27 | Asienta la «Delegación del merge» (G1–G4, techo, testimonio) sin cambio paralelo en la fuente (ver 18 §5.3 y 18 §9) | `AGENTS.md#L67-L73` |

Commits del dominio (de la historia de las carpetas): `9058ce5` (cierra I-02 e I-01, 2026-08-30), `160770d` (el contrato dice lo que corre, 2026-09-14), `be83e8e` (delegación del merge, 2026-10-27).

---

## §3 Qué es el repositorio, para un agente

| Punto | Contenido | Cita |
| --- | --- | --- |
| Producto | Fábrica de Geometría, laboratorio de la cátedra: el alumno pega el JSON que emite su programa; el sistema lo interpreta, reconstruye las figuras, señala discrepancias declarado/derivado y las dibuja en 3D; el docente revisa y resuelve | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L26-L28` |
| Forma | 2 unidades de entrega (`GeometriaFactory-Api`, servicio de datos; `GeometriaFactory-Web`, pieza pública con visor) sobre **siete** proyectos de código (→ 04) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L30-L30` |
| Stack | C# / .NET 10, EF Core sobre SQLite, TypeScript + webpack en el visor | `AGENTS.md#L11-L11` |
| Corpus | `SDD/Docs/` gobierna el código con sus propias reglas de identificador, versión y trazabilidad (→ 01) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L32-L32` |

Los siete proyectos se comprueban en el árbol: seis `.csproj` bajo `src/` más `visor/geometriafactory-visor.csproj` (→ 04).

---

## §4 Ciclo de trabajo del agente

### §4.1 Construir

| Comando | Qué hace | Cita |
| --- | --- | --- |
| `bash scripts/build.sh` | Bundle del visor + solución, `Release`; termina en 0 **sin advertencias** porque `Directory.Build.props` fija `TreatWarningsAsErrors` (→ 12) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L34-L40` |
| `bash scripts/build-visor.sh` | Sólo el bundle del visor (→ 10) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L42-L46` |
| `bash scripts/verify-explicit-configuration.sh` | Comprueba «la configuración se declara siempre y en los dos lados» (el que construye y el que ejecuta), aunque el valor por omisión coincida | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L48-L48` |

`TreatWarningsAsErrors` está en `true` en `Directory.Build.props#L18-L18`.

### §4.2 Probar

| Comando | Qué hace | Cita |
| --- | --- | --- |
| `bash scripts/test.sh` | `dotnet test GeometriaFactory.sln --configuration Release`; 0 con Domain, Application e Integration en verde | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L50-L56` |
| `bash scripts/pruebas-e2e.sh` | Cuarta batería (extremo a extremo), **fuera** de `test.sh`: levanta el producto y un navegador en contenedor | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L56-L56` |
| `dotnet test tests/GeometriaFactory.Domain.Tests --configuration Release` | Subconjunto por proyecto de prueba | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L58-L62` |
| `bash scripts/coverage.sh` | Cobertura y sus dos puertas: **0** pasan, **1** alguna no, **2** no se pudo medir («una medición que no se hizo no es una medición que dio cero») | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L64-L70` |

La línea efectiva de `scripts/test.sh` coincide: `scripts/test.sh#L15-L15`. Baterías, conteos y puertas → 11.

### §4.3 Antes de dar por terminado un cambio (los cuatro, en orden)

| Paso | Esperado | Cita |
| --- | --- | --- |
| 1 · `bash scripts/build.sh` | 0 y sin advertencias | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L86-L93` |
| 2 · `bash scripts/test.sh` | 0 | ídem |
| 3 · `bash scripts/coverage.sh` | 0; el 2 **no** es aprobación | ídem |
| 4 · `git status --short` | El árbol dice sólo lo que se tocó | ídem |
| + `scripts/verify-stage-<letra>.sh` | Sólo si el cambio toca una etapa con puerta propia; en el árbol existen `c`, `d`, `e`, `f`, `g`, `h`, `i` (→ 11) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L95-L95` |
| + Bitácora | Si el entorno se resistió (puerto, permiso, herramienta ausente): entrada **con intentos descartados** (ver 18 §7) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L97-L97` |

El derivado repite la misma lista: `AGENTS.md#L42-L53`.

---

## §5 Convenciones, límites y delegación

### §5.1 Convenciones

| Convención | Regla | Cita |
| --- | --- | --- |
| Idioma | Identificadores en inglés; texto para personas en castellano; fuente de nombres `SDD/Docs/Producto/Norma-De-Nomenclatura.md` §6: un concepto ausente **se agrega primero**, no se traduce por criterio propio (→ 14) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L74-L74` |
| Códigos de condición | En inglés, sin prefijo `CONTRATO_`; los declara `ConditionCode.cs` y sus tres pares por capa; no se acuña uno sin agregarlo al catálogo (→ 05) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L76-L76` |
| Comentarios | El porqué, no el qué; se conservan los «esto se probó y falló» | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L78-L78` |
| Commits | Título de una línea; cuerpo = qué se decidió y con qué fundamento, no qué archivos; **sin acentos en el cuerpo** | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L80-L80` |
| Pull requests | Una unidad de trabajo por PR; si dos son inseparables se declaran ambas y cuál es revertible sin la otra | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L82-L82` |
| Mediciones discordantes | No se elige la que conviene: se revisan las dos; «suele estar mal la más elaborada» | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L113-L113` |

`ConditionCode.cs` vive en `src/GeometriaFactory.Domain/Values/ConditionCode.cs` (→ 05).

### §5.2 Límites: qué no se toca sin confirmación humana

| Límite | Por qué | Cita |
| --- | --- | --- |
| `PROMPTs/` de cualquier repositorio | Es del Product Owner: se lee, no se escribe | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L105-L105` |
| `SDD/Docs/_legacy/` | Registro histórico; reescribirlo hace decir a una emisión vieja algo que no dijo (→ 17) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L106-L106` |
| Intake y requerimientos técnicos | Documentos humanos: lo desalineado **se eleva, no se corrige** (→ 02) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L107-L107` |
| `PRODUCT-MANIFEST` y decisiones de `Root-Rules.md` §11 | Un apartamiento se declara, no se ejerce por conveniencia | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L108-L108` |
| Almacén de trabajo | El 2026-08-15 una corrida de guiones se llevó la cuenta de administrador; toda rutina destructiva usa **archivo propio** (→ 07) | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L109-L109` |
| Contenedores `lab-geometria-web` y `lab-geometria-api` | Despliegue real del PO: ni `exec`, ni reinicio, ni lectura de volúmenes; un servicio de prueba va aparte, en puerto libre y con almacén propio. Hasta 2026-09-14 la fila nombraba `gf-api`, `gf-web`, `gf-back`, `gf-tunnel` | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L110-L110` |
| Fusionar PR y borrar rama | **Lo hace el agente** (decisión del PO 2026-08-31, reafirmada 2026-09-14) con checks en verde y sin reserva; con reserva entrega el enlace, dice la reserva y espera; nunca con un check en rojo | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L111-L111` |

El incidente del almacén se comprueba en `scripts/store-path.sh#L13-L20`. El derivado repite la tabla en `AGENTS.md#L55-L65`, sin la frase «nunca fusiona con un check en rojo».

### §5.3 Delegación del merge (guardas G1–G4)

Asiento de `Knowledge-Conformacion-Pull-Request-Automatico` §3.1, presente **sólo en el derivado** (ver 18 §9).

| Elemento | Contenido | Cita |
| --- | --- | --- |
| Fecha y responsable | Decidida por el PO el 2026-08-31, reafirmada 2026-09-14, ampliada por escrito 2026-10-27; la ejerce el **agente** que conduce la unidad | `AGENTS.md#L69-L69` |
| Testimonio | Literal del PO del 2026-10-27: el merge automático evita «preguntas y confirmaciones tontas»; objetivo: que los subagentes orquesten el desarrollo de forma autónoma | `AGENTS.md#L70-L70` |
| Guarda G1–G4 | PR abierto y sin conflicto; `mergeable_state` `clean`; controles en verde sobre el SHA de la cabeza; merge commit atado a ese SHA. Después: borrar la rama y comprobar el 404 | `AGENTS.md#L71-L71` |
| Techo / intervalo | 60 min por PR / relectura cada 60 s | `AGENTS.md#L72-L72` |
| Excepción | Cuestionamiento particular sobre la unidad o decisión irreversible con efecto externo → se para y se hace manual; revocable por unidad sin derogar el asiento | `AGENTS.md#L73-L73` |

Los workflows que producen los checks → 12.

### §5.4 `.editorconfig`

Encabezado: «Apartamiento AP-01 (Plan-Etapa-A.md §2.3): puerta de estilo única para los seis proyectos» (`.editorconfig#L1-L1`). Los «seis» son los seis proyectos .NET del apartamiento (`SDD/Docs/Producto/Plan-Etapa-A.md#L386-L386`); el séptimo proyecto de código, el visor, es un nodo `Microsoft.Build.NoTargets` sin fuentes C# (`visor/geometriafactory-visor.csproj#L1-L4`), así que no contradice los «siete» del contrato.

| Sección | Reglas | Cita |
| --- | --- | --- |
| raíz / `[*]` | `root = true`; `utf-8`, `lf`, newline final, espacios, `indent_size = 4`, recorta espacios finales | `.editorconfig#L2-L10` |
| `[*.{json,yml,yaml,ts,js,md}]` | `indent_size = 2` | `.editorconfig#L12-L13` |
| `[*.md]` | `trim_trailing_whitespace = false` | `.editorconfig#L15-L16` |
| `[*.{cs,razor}]` | `indent_size = 4`; reglas de nombres que citan `Norma-De-Nomenclatura.md` §3 | `.editorconfig#L18-L20` |
| ↳ interfaces | `interfaces_start_with_i`: prefijo `I` + PascalCase, severidad `warning` | `.editorconfig#L21-L29` |
| ↳ campos privados | `private_fields_underscore_camel_case`: prefijo `_` + camelCase, severidad `warning` | `.editorconfig#L31-L39` |
| `[*.sh]` | `indent_size = 2`, `lf` | `.editorconfig#L41-L43` |

Las reglas de nombres van con severidad `warning`, pero `Directory.Build.props` fija `TreatWarningsAsErrors` y `AnalysisLevel` sin `EnforceCodeStyleInBuild` (`Directory.Build.props#L17-L20`; la propiedad no aparece en ningún archivo del árbol). Según la documentación oficial de .NET, el análisis de estilo (`IDExxxx`) está desactivado en la compilación por línea de comandos salvo con esa propiedad, así que estas reglas no frenarían `scripts/build.sh` (ver 18 §9; no se corrió una compilación).

---

## §6 A dónde ir, por intención

### §6.1 Tabla de la fuente (12 filas) y existencia en `9cc8e3a`

| Quiero… | Documento que da el contrato | Existe | Índice |
| --- | --- | --- | --- |
| entender el producto | `SDD/Docs/README.md` §7; `Vision-General-Sistema.md` **no emitido** (`DD-R9-2`) | sí / no | → 01 |
| levantarlo en limpio | `Guia-Onboarding-Developer.md` de Api y de Web; `Guia-Inicio-Rapido.md` **no emitida** | sí / no | → 12 |
| desplegarlo y volver atrás | `GeometriaFactory-Api/09-Devops/Guia-Publicacion-Image-Docker.md` + registro de cambios; `Guia-Despliegue.md` **no emitida** | sí / no | → 12 |
| saber si ya le pasó a alguien | `Bitacora-Eventualidades.md` | sí | ver 18 §7 |
| correr el servicio en contenedor | `Guia-Publicacion-Image-Docker.md` | sí | → 12 |
| diagnosticar una falla | Bitácora + `09-Devops/Entornos-Deploy.md`; `Runbook-Operacion.md` **no emitido** | sí / no | → 12 |
| ubicar un componente | `05-Arquitectura-Tecnica/Arquitectura-Unidad-Entrega.md`; `Recorrido-Codigo.md` **no emitido** | sí / no | → 04 |
| agregar una funcionalidad | `05-Arquitectura-Tecnica/Decisiones-Arquitectura.md`; `Guia-Contribucion.md` **no emitida** | sí / no | → 15 |
| modelo mental de una pieza | `Definicion-Modelo-De-Dominio.md`, `Glosario-Funcional.md`; `Conceptos-Fundamentales.md` **no emitido** | sí / no | → 05 |
| superficie HTTP | `GeometriaFactory-Api/05-Arquitectura-Tecnica/Contratos-REST.md` | sí | → 06 |
| ejemplo que corre | `samples/<capa>/<nivel>/`, gobernado por su `10-Examples` | sí | → 13 |
| cómo se nombra algo | `Producto/Norma-De-Nomenclatura.md` §6 | sí | → 14 |

Fuente de la tabla: `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L115-L130`. El derivado resume 7 filas: `AGENTS.md#L86-L96`. Los samples «no son ilustrativos: corren y se comparan contra el §6 de su documento» (`SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L132-L132`).

Comprobado en `9cc8e3a`: ninguno de los siete «no emitidos» existe en el árbol (tampoco `Guia-Contenedor`, `Guia-Extension`, `Referencia-Api` ni `Troubleshooting`), y sí existen los documentos sustitutos citados.

---

## §7 Bitácora de eventualidades (`EVE-xxxxx`)

### §7.1 Reglas

| Regla | Contenido | Cita |
| --- | --- | --- |
| Instrumento | `Rules-Documentacion.md` §0.6 y §4.2 | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L20-L20` |
| Naturaleza | **Buffer de captura, no destino**: toda entrada termina propagada a un documento permanente; ninguna se cierra sin `destino` (o `No absorbida` con motivo) | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L28-L28` |
| Campo clave | `intentos_descartados`: lo probado que no funcionó, que ningún documento permanente conserva | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L30-L30` |
| No es deriva | La deriva mide contra una línea de base aprobada; la eventualidad es un hecho del entorno no previsto | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L32-L32` |
| Nace poblada | Emitida 2026-08-30 para cerrar `I-01` (abierto desde 2026-08-29); entradas reales de implementar los dieciséis samples (2026-08-27..30); emitirla vacía habría sido «instrumento ceremonial» | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L34-L38` |
| Campos | `ambito`, `fecha`, `momento`, `sintoma`, `causa`, `resolucion`, `intentos_descartados`, `destino` | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L46-L55` |
| Triaje | En cada corte del Momento 2 (§0.6); hoy ninguna cerrada, todas con destino asignado y no propagado | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L150-L152` |

### §7.2 Entradas

| ID | Ámbito · fecha · momento | Hecho → resolución | Descartado | Destino | Cita |
| --- | --- | --- | --- | --- | --- |
| `EVE-00001` | Api · 2026-08-30 · Construcción | Kestrel del proyecto gana sobre `ASPNETCORE_URLS` (la aplica y la sobrescribe, con aviso); escucha en 5080 → publicar `-p <libre>:5080` | fijar `ASPNETCORE_URLS` a 8080; `ASPNETCORE_HTTP_PORTS=8080` | `Guia-Contenedor` | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L44-L55` |
| `EVE-00002` | producto · 2026-08-29 · Construcción | Contenedor como root deja `bin/`/`obj/` sin permiso → `-u "$(id -u):$(id -g)"` + `DOTNET_CLI_HOME`; limpiar con contenedor efímero | `rm -rf` y `chown` desde el anfitrión | `Guia-Contenedor` | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L57-L68` |
| `EVE-00003` | Infrastructure · 2026-08-29 · Construcción | SQLite WAL deja `.db`, `-wal`, `-shm`; el pozo de conexiones retiene el `-wal` → `SqliteConnection.ClearAllPools()` y borrar los tres (como `scripts/reset-db.sh`) | borrar sólo el `.db`; borrar sin soltar el pozo | `Runbook-Operacion` (entrada `OPS-XXXXX`) | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L70-L81` |
| `EVE-00004` | Visor · 2026-08-30 · Ensayo de entrega | `file://` bloquea `fetch` y módulos ES → datos por `<script>` que asigna a `window` y anfitrión como guion clásico | `fetch`, `type="module"`, servir con servidor | `Conceptos-Fundamentales` del visor | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L83-L94` |
| `EVE-00005` | producto · 2026-08-29 · Construcción | La imagen `dotnet/sdk:10.0` no trae `jq`, `python3`, `sqlite3` → no se agregan: `samples/api/01-basico/cuerpos/escapar.awk` y apps C# de un archivo (como `tools/informe-cobertura.cs`) | `apt-get install jq` (no persiste) | `Guia-Contribucion` | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L96-L107` |
| `EVE-00006` | producto · 2026-08-30 · Construcción | App de un archivo: `CS0246` sin `#:project`; `IL2026`/`IL3050` con `JsonSerializer` por reflexión, como error → `#:project <csproj>`, salida a mano o generación de origen | proyecto temporal; bajar `TreatWarningsAsErrors` (es la puerta `QG-00001`) | `Guia-Contribucion` | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L109-L120` |
| `EVE-00007` | producto · 2026-08-30 · Despliegue | Puerto ocupado y 5080 tomado por el `gf-api` de trabajo del PO → contenedor propio, puerto libre (18099) y almacén propio vía `ConnectionStrings__Store` | reutilizar `gf-api` | `Guia-Contenedor` | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L122-L133` |
| `EVE-00008` | producto · 2026-08-30 · Construcción | `coverage.sh` sale 2 con la batería en verde: el recolector muere (`Broken pipe`) por `TestResults/` acumulados en cada proyecto de prueba → borrarlos en raíz y proyectos y corregir dueño | buscar el defecto en el cambio (descartado midiendo `main` limpio); reintentar sin limpiar | `Guia-Contribucion` + mejora candidata a `coverage.sh` | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L135-L146` |

Para EVE-00001 y EVE-00007 la fuente transcribe direcciones de escucha; aquí se omiten (dirección del host, no se transcribe).

### §7.3 Triaje por destino

| Destino | Entradas | Estado del destino en `9cc8e3a` | Cita |
| --- | --- | --- | --- |
| `Guia-Contenedor` | 00001, 00002, 00007 | no existe | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L154-L160` |
| `Guia-Contribucion` | 00005, 00006, 00008 | no existe | ídem |
| `Runbook-Operacion` | 00003 | no existe | ídem |
| `Conceptos-Fundamentales` del visor | 00004 | no existe | ídem |
| `No absorbida` | ninguna | — | ídem |

La bitácora dice «tres de los cuatro» destinos no existen, `Planificado` en el plan de la categoría (`SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L162-L162`); en el árbol indexado no existe ninguno de los cuatro (ver 18 §9). `AGENTS.md` resume cuatro entradas (00001, 00002, 00005, 00006) en «Notas del entorno» (`AGENTS.md#L77-L84`).

---

## §8 Plan documental de la categoría 11

### §8.1 Los dos ejes de estado (dualidad declarada en los tres README)

| Campo | Enum | Qué declara | Valor en los tres README |
| --- | --- | --- | --- |
| `status:` del frontmatter | `Rules-Documentacion.md` §4.1 (`Planificado`, `Borrador`, `Vigente`, `Potencialmente desactualizado`, `Superado`) | ciclo de vida del contenido | `Vigente` |
| Columna `Estado` de la tabla de artefactos | el mismo, acotado por §3 punto 3 a `Planificado`, `Vigente`, `Potencialmente desactualizado` | ídem por artefacto | `Vigente` |
| `**Estado:**` de la cabecera | `Root-Rules.md` §6 (`Borrador`, `Propuesto`, `Aprobado`, `Vigente`, `Superado`, `Archivado`) | situación de aprobación | `Propuesto` |

`Propuesto` porque la promoción del 2026-08-11 dejó fuera a los ocho README de la categoría 11; su promoción es de la Fase J. Citas: `SDD/Docs/Producto/11-Documentacion/README.md#L30-L38`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L31-L39`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L31-L39`.

### §8.2 Nivel producto: matriz de ruteo (15 filas)

| Rol | Intención | Documento planificado |
| --- | --- | --- |
| Cualquiera | qué es y por dónde entro | `Vision-General-Sistema.md` |
| Cualquiera | levantarlo en limpio | `Guia-Inicio-Rapido.md` |
| Operador | desplegar y volver atrás | `Guia-Despliegue.md` |
| Operador | correr el servicio en contenedor | `GeometriaFactory-Api/11-Documentacion/Guia-Contenedor.md` |
| Operador | falla en ejecución | `Runbook-Operacion.md` del proyecto |
| Operador, mantenedor | ¿ya le pasó a alguien? | `Bitacora-Eventualidades.md` |
| Mantenedor | dónde vive un componente | `Recorrido-Codigo.md` |
| Mantenedor | agregar funcionalidad; correr tests | `Guia-Contribucion.md` (cita la estrategia de 08) |
| Integrador | modelo mental; primer éxito | `Conceptos-Fundamentales.md`; `Guia-Onboarding-Developer.md` |
| Integrador | superficie exacta; errores | `Referencia-Api.md`; `Troubleshooting.md` |
| Integrador del visor | extender el visor | `GeometriaFactory-Web/11-Documentacion/Guia-Extension.md` |
| Agente de IA | construir, validar, qué no tocar | `AGENTS.md`, derivado de `Contrato-Agentes.md` |

Fuente: `SDD/Docs/Producto/11-Documentacion/README.md#L73-L93` (la tabla se compacta; la fuente declara que todas las celdas apuntan a `Planificado`, lo que ya no vale para la bitácora y `AGENTS.md`).

### §8.3 Nivel producto: artefactos y recuento

| Artefacto (producto) | Momento | Estado declarado | Cita |
| --- | --- | --- | --- |
| `README.md` | 1 | Vigente (última revisión 2026-08-11) | `SDD/Docs/Producto/11-Documentacion/README.md#L105-L107` |
| `Vision-General-Sistema.md`, `Guia-Inicio-Rapido.md`, `Guia-Despliegue.md` | 2 | Planificado | `SDD/Docs/Producto/11-Documentacion/README.md#L108-L110` |
| `Bitacora-Eventualidades.md` | 2, triaje en cada corte | Vigente 1.1, ocho entradas | `SDD/Docs/Producto/11-Documentacion/README.md#L111-L111` |
| `Contrato-Agentes.md` | 2, refrescado en cada corrida | Vigente **1.0** | `SDD/Docs/Producto/11-Documentacion/README.md#L112-L112` |
| `AGENTS.md` (raíz) | 2, derivado | Vigente, derivado del contrato 1.0 | `SDD/Docs/Producto/11-Documentacion/README.md#L113-L113` |

| Proyecto de código | Tipo D8 | Integrador | Mantenedor | Operador | Artefactos |
| --- | --- | --- | --- | --- | --- |
| `GeometriaFactory-Domain` | `library` | Obligatorio | Obligatorio | No aplica | 9 |
| `GeometriaFactory-Contracts` | `library` | Obligatorio | Obligatorio | No aplica | 10 |
| `GeometriaFactory-Visor` | `library` | Obligatorio | Obligatorio + `Guia-Extension` | No aplica | 11 |
| `GeometriaFactory-Application` | `library` | Obligatorio | Obligatorio | No aplica | 9 |
| `GeometriaFactory-Web` | `web-monolith` | Omitido salvo troubleshooting resumido | Obligatorio | Obligatorio | 6 |
| `GeometriaFactory-Infrastructure` | `library` | Obligatorio | Obligatorio | No aplica | 9 |
| `GeometriaFactory-Api` | `rest-api` | Obligatorio | Obligatorio | Obligatorio | 11 |
| **Total** (con 7 de producto) | | | | | **72** (8 README `Vigente`, 64 `Planificado`) |

Fuente: `SDD/Docs/Producto/11-Documentacion/README.md#L121-L153`. Mantenedor obligatorio en los siete; operador sólo en las dos unidades desplegables (`SDD/Docs/Producto/11-Documentacion/README.md#L135-L137`). Los «ocho README» son el de producto y uno por proyecto de código (`SDD/Docs/Producto/11-Documentacion/README.md#L38-L38`).

El reparto 8 `Vigente` / 64 `Planificado` es el de la emisión 1.0: desde la 1.3 la bitácora, el contrato y `AGENTS.md` también son `Vigente` (`SDD/Docs/Producto/11-Documentacion/README.md#L111-L113`), lo que daría 11 / 61; el texto del recuento no se actualizó (ver 18 §9).

### §8.4 Gating y omisiones (nivel producto)

| Artefacto | Dónde se omite | Fundamento |
| --- | --- | --- |
| Cuerpo operador | las cinco bibliotecas | `library` no se despliega como servicio |
| Cuerpo integrador | `GeometriaFactory-Web` | hoja del grafo, no expone API externa (intake §14) |
| `Referencia-Cli.md` | los siete | ningún proyecto expone CLI oficial; los guiones son de construcción |
| `Guia-Extension.md` | seis de siete | sólo el visor declara `tiene_extensibilidad`; la fachada del visor tiene seis funciones (→ 10) |
| `guia-integracion-<sistema>.md` | `GeometriaFactory-Web` | sin cuerpo integrador no hay guía |

Fuente: `SDD/Docs/Producto/11-Documentacion/README.md#L155-L165`. `Referencia-Api.md` se cura desde el contrato de superficie emitido, porque la Api declaró el apartamiento de la descripción formal de servicio (`SDD/Docs/Producto/11-Documentacion/README.md#L167-L167`; → 06).

### §8.5 Orden de lectura y mantenimiento

| Rol | Orden | Cita |
| --- | --- | --- |
| Integrador | `Vision-General-Sistema` → `Conceptos-Fundamentales` → `Guia-Onboarding-Developer` → `Referencia-Api` → `Troubleshooting` | `SDD/Docs/Producto/11-Documentacion/README.md#L173-L173` |
| Mantenedor | `Vision-General-Sistema` → `Recorrido-Codigo` → `Guia-Contribucion` → `Guia-Extension` | `SDD/Docs/Producto/11-Documentacion/README.md#L174-L174` |
| Operador | `Guia-Inicio-Rapido` → `Guia-Contenedor` → `Guia-Despliegue` → `Runbook-Operacion` → `Bitacora-Eventualidades` | `SDD/Docs/Producto/11-Documentacion/README.md#L175-L175` |
| Agente de IA | `AGENTS.md` → `Recorrido-Codigo` → `Guia-Contribucion` | `SDD/Docs/Producto/11-Documentacion/README.md#L176-L176` |

| Regla de mantenimiento | Contenido | Cita |
| --- | --- | --- |
| Disparadores | cierre de etapa (reemplaza al de sprint), cierre de incremento demostrable, cambio de contrato público / despliegue / ruta citada (inmediato) | `SDD/Docs/Producto/11-Documentacion/README.md#L180-L180` |
| Condición de terminado | una etapa no cierra con documentos afectados sin revisar; más de dos cortes sin revisar → `Potencialmente desactualizado` | `SDD/Docs/Producto/11-Documentacion/README.md#L182-L182` |
| Lector | reporta el punto en que tuvo que salirse de la documentación; ese punto es un hallazgo con destino | `SDD/Docs/Producto/11-Documentacion/README.md#L184-L184` |
| Ensayo de entrega | gate que no corre quien redactó; el humano lo corre el PO y es condición del Momento 3 | `SDD/Docs/Producto/11-Documentacion/README.md#L186-L186` |
| Precondición del Momento 2 | no arranca sin código (texto escrito antes de la etapa `a`; ver 18 §9) | `SDD/Docs/Producto/11-Documentacion/README.md#L188-L188` |

### §8.6 Puntos abiertos heredados (nivel producto)

| Punto | Documento que lo absorbe | Estado declarado |
| --- | --- | --- |
| Aristas de compilación, siete u ocho | `Vision-General-Sistema` | **Cerrado 2026-08-31: ocho**, siete referencias de proyecto y un activo de construcción (→ 04) |
| Nombre del cuarto puerto (repositorio de cuentas) | `Recorrido-Codigo`, `Referencia-Api` de Application | abierto, PO y equipo en etapa `a` |
| Umbral numérico de fluidez del visor | `Conceptos-Fundamentales` del visor | abierto, PO |
| Alcance de la colección de peticiones | `Guia-Onboarding-Developer` de Api | abierto, PO |
| Nombres definitivos de tipos y espacios de nombres | todo `Recorrido-Codigo` y `Referencia-Api` | abierto, equipo en etapa `a` |
| Motor de contenedores del destino y referencia al repositorio | `Guia-Despliegue`, `Guia-Contenedor` de Api | se resuelve midiendo antes de la etapa `i` |

Fuente: `SDD/Docs/Producto/11-Documentacion/README.md#L190-L203`. Los «abierto» son lo que el documento declara; su estado real en el código no se verifica aquí (→ 03).

### §8.7 Historia del README de producto

| Versión | Fecha | Cambio |
| --- | --- | --- |
| 1.0 | 2026-08-11 | Momento 1 en la Fase H: 15 entradas de ruteo, 7 + 65 = 72 artefactos, 5 clases de omisión, 4 roles, 6 puntos heredados |
| 1.1 | 2026-08-11 | Cierra `P2-2`: `status` pasa a `Vigente` y se declara la dualidad de ejes |
| 1.2 | 2026-08-17 | Migración 8.11 → 9.9 (M4): ruta `Proyectos/…` → `Unidades-Entrega/…`; anterior en `_legacy/2026-08-17/` (→ 17) |
| 1.3 | 2026-08-30 | Bitácora, contrato y `AGENTS.md` pasan a `Vigente` (cierran `I-01`, `I-02`) |
| 1.4 | 2026-08-31 | Cierra el punto de las aristas (ocho); `PRODUCT-MANIFEST` 5.4, `Vista-Producto.md` 1.9 |

Fuente: `SDD/Docs/Producto/11-Documentacion/README.md#L205-L213`.

### §8.8 Unidades de entrega

| Aspecto | `GeometriaFactory-Api` | `GeometriaFactory-Web` |
| --- | --- | --- |
| Tipo D8 · nivel topológico | `rest-api` · 3 | `web-monolith` · 1 |
| Trazabilidad declarada | README de producto 1.1; 8 ADR; 12 casos de uso | README de producto 1.1; 7 ADR; 10 casos de uso |
| Resumen | host del servidor propio; 15 puntos de acceso; traduce códigos del contrato; prepara el almacén; único con los tres cuerpos | front, único contacto del navegador; hoja del grafo, sin cuerpo integrador |
| Consolidación (§0) | 2026-08-16; categoría con 33 % de solapamiento; `_fusion/` retirada | 2026-08-16, absorbe los de `GeometriaFactory-Visor`; `_fusion/` retirada |
| Artefactos | 11: README, `Conceptos-Fundamentales`, `Guia-Onboarding-Developer`, `guia-integracion-front-web`, `Referencia-Api`, `Troubleshooting`, `Glosario-Tecnico`, `Recorrido-Codigo`, `Guia-Contribucion`, `Guia-Contenedor`, `Runbook-Operacion` | 6: README, `Troubleshooting` (resumido), `Recorrido-Codigo`, `Guia-Contribucion`, `Guia-Contenedor`, `Runbook-Operacion` |
| Restricción más dura | ningún mensaje expone la dirección de un servicio interno: `Referencia-Api` y `Troubleshooting` documentan errores sin reproducir el defecto | ningún guion del navegador invoca el servicio de datos: la frontera se deja escrita porque romperla compila igual |
| Omitidos | `Guia-Extension`, `Referencia-Cli` | cuerpo integrador (salvo troubleshooting), `Guia-Extension`, `Referencia-Cli` |
| Apartamiento | — | `Guia-Contenedor` conserva el nombre aunque «esta unidad no se containeriza» (ver 18 §9) |
| Puntos heredados | rutas y verbos de los 15 accesos; alcance de la colección de peticiones; vigencia de la credencial y límite de tamaño del cuerpo | versión de plataforma del hosting; umbral de tiempo de respuesta; volumen de la comisión sin paginación |
| Historia | 1.0 y 1.1 (2026-08-11), 2.0 (2026-08-16, consolidación) | 1.0 y 1.1 (2026-08-11), 2.0 (2026-08-16, consolidación) |

Citas Api: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L17-L29`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L42-L71`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L73-L111`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L129-L145`.
Citas Web: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L17-L29`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L42-L70`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L72-L96`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L113-L129`.

La guía de integración de Api sale de la arista de ejecución `Web → Api`, único consumidor de la superficie, servidor a servidor; el nombre queda sujeto a confirmación en el Momento 2 (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L91-L99`). Regla dura compartida: en `Recorrido-Codigo` toda ruta citada existe (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L127-L127`).

Tras la consolidación del 2026-08-16 sólo quedan vivos tres de los ocho README; los de Domain, Application e Infrastructure (absorbidos por Api) y el del Visor (absorbido por Web) se archivaron en `SDD/Docs/_legacy/2026-08-16-consolidacion-m10/` (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L53-L59`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L53-L58`), y el de Contracts está en `SDD/Docs/_legacy/2026-08-15-migracion-8.2/` (→ 17). Las tablas de las unidades siguen listando sólo los artefactos del proyecto homónimo (11 y 6), no los de los proyectos absorbidos (ver 18 §9).

---

## §9 Divergencias y no verificable

### §9.1 Fuente contra derivado

| Divergencia | Lado A | Lado B |
| --- | --- | --- |
| La delegación G1–G4 (2026-10-27) está en el derivado y no en la fuente, contra la regla «manda el contrato y el derivado se regenera»: una regeneración desde la fuente la borraría | `AGENTS.md#L67-L73` | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L99-L113` |
| «Las siete eventualidades completas»: la bitácora tiene ocho | `AGENTS.md#L84-L84` | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L135-L146` |
| El derivado omite «nunca fusiona con un check en rojo» y `verify-explicit-configuration.sh` | `AGENTS.md#L15-L22`; `AGENTS.md#L65-L65` | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L48-L48`; `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L111-L111` |

### §9.2 Versiones y estados internos

| Divergencia | Cita |
| --- | --- |
| Contrato: frontmatter `1.0` / 2026-08-30 frente a control de cambios `1.1` / 2026-09-14 | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L8-L9`; `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L141-L141` |
| README de producto: frontmatter `1.3` frente a cabecera `1.4`; la fila 1.4 dice que corrige el atraso de la cabecera, pero ahora el atrasado es el frontmatter | `SDD/Docs/Producto/11-Documentacion/README.md#L8-L8`; `SDD/Docs/Producto/11-Documentacion/README.md#L22-L22` |
| README de producto lista el contrato y `AGENTS.md` como derivados de la `1.0`, cuando ya rige la `1.1` | `SDD/Docs/Producto/11-Documentacion/README.md#L112-L113` |
| README de producto: §3.1 dice «ocho entradas» de la bitácora y el párrafo siguiente «siete eventualidades» | `SDD/Docs/Producto/11-Documentacion/README.md#L111-L115` |
| README de producto: su propia fila da última revisión 2026-08-11 y el frontmatter `last_review: 2026-08-30` | `SDD/Docs/Producto/11-Documentacion/README.md#L9-L9`; `SDD/Docs/Producto/11-Documentacion/README.md#L107-L107` |
| README de producto: la fila 1.4 habla de «tres puntos abiertos heredados», §7 lista seis | `SDD/Docs/Producto/11-Documentacion/README.md#L196-L201`; `SDD/Docs/Producto/11-Documentacion/README.md#L213-L213` |
| Owner: los README declaran AG-11; el contrato y la bitácora, AG-00110 | `SDD/Docs/Producto/11-Documentacion/README.md#L7-L7`; `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L7-L7` |
| README de Api y Web: frontmatter `1.1` frente a cabecera `2.0`; trazan al README de producto 1.1 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L8-L28`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L8-L28` |
| README de Web: «Antes de cualquiera de los tres» con sólo dos roles en su tabla | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L100-L105` |
| Bitácora EVE-00008: la salida citada dice `Passed: 344` y el texto «las 494 pruebas pasan», sin explicar la diferencia (puede ser el resumen de un solo proyecto de prueba; **no verificado**) | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L142-L142` |
| README de producto: el recuento sigue en 8 `Vigente` / 64 `Planificado` aunque la 1.3 pasó tres artefactos más a `Vigente` (serían 11 / 61) | `SDD/Docs/Producto/11-Documentacion/README.md#L153-L153`; `SDD/Docs/Producto/11-Documentacion/README.md#L111-L113` |

### §9.3 Documento contra árbol

| Divergencia | Lado A | Lado B |
| --- | --- | --- |
| EVE-00008 propone que `coverage.sh` borre `TestResults/` de cada proyecto; el guion sólo borra el de la raíz | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L144-L146` | `scripts/coverage.sh#L42-L42` |
| `.editorconfig` se declara «puerta de estilo», pero sin `EnforceCodeStyleInBuild` en el árbol sus reglas de nombres (`IDExxxx`) no corren en la compilación por línea de comandos, según la documentación oficial de .NET; no se corrió una compilación | `.editorconfig#L1-L1`; `.editorconfig#L21-L39` | `Directory.Build.props#L17-L20` |
| La matriz de producto manda «extender el visor» a `GeometriaFactory-Web/11-Documentacion/Guia-Extension.md`, pero el README de Web omite `Guia-Extension` («`tiene_extensibilidad` es false»): al absorber el Visor, la unidad no heredó la guía que el plan le daba a él | `SDD/Docs/Producto/11-Documentacion/README.md#L92-L92`; `SDD/Docs/Producto/11-Documentacion/README.md#L164-L164` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L94-L94` |
| El plan de producto cuenta ocho README `Vigente` y detalla cada proyecto «en el README de su propia categoría 11»; en `9cc8e3a` quedan tres, y las tablas de Api (11) y Web (6) no incluyen los artefactos de Domain, Application, Infrastructure, Contracts ni Visor | `SDD/Docs/Producto/11-Documentacion/README.md#L123-L133`; `SDD/Docs/Producto/11-Documentacion/README.md#L153-L153` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Api/11-Documentacion/README.md#L75-L89`; `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L74-L83` |
| Web «no se containeriza, se publica por transferencia al hosting»; hoy existe la imagen del front que retira la vía FTP y el contrato protege el contenedor `lab-geometria-web` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/11-Documentacion/README.md#L96-L96` | `deploy/Dockerfile.web#L1-L5`; `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L110-L110` |
| La bitácora dice que tres de los cuatro destinos no existen; en `9cc8e3a` no existe ninguno (tampoco `Guia-Contenedor` de Api) | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L162-L162` | árbol en 9cc8e3a (búsqueda por nombre) |
| Obsoleto: el resumen ejecutivo y §6 del README de producto dicen que no hay código ni tests y que nada está redactado | `SDD/Docs/Producto/11-Documentacion/README.md#L43-L43`; `SDD/Docs/Producto/11-Documentacion/README.md#L188-L188` | el árbol tiene `src/`, `tests/` y tres artefactos `Vigente` |
| Obsoleto: EVE-00007 y los «gf-*» describen el despliegue anterior a 2026-09-14; el contrato ya nombra `lab-geometria-*` | `SDD/Docs/Producto/11-Documentacion/Bitacora-Eventualidades.md#L129-L133` | `SDD/Docs/Producto/11-Documentacion/Contrato-Agentes.md#L110-L110` |

### §9.4 No verificado

| Punto | Motivo |
| --- | --- |
| Que las reglas de nombres de `.editorconfig` no frenen la compilación | **no verificado en una corrida**: se apoya en la ausencia de `EnforceCodeStyleInBuild` y en la documentación oficial («Code-style analysis is *disabled*, by default, for all .NET projects on command-line builds», learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/overview) (→ 12) |
| «15 puntos de acceso, 4 fuera de la guardia» y «8 ADR / 12 casos de uso», «7 ADR / 10 casos de uso» de los README de unidad | **no verificado** aquí: conteos de otros dominios (→ 06, → 15, → 02) |
| La ampliación del 2026-10-27 y el documento `Knowledge-Conformacion-Pull-Request-Automatico` §3.1 | **no verificado**: el Knowledge no está en el repo indexado |

---

## §10 Fuentes

- `AGENTS.md`
- `.editorconfig`
- `SDD/Docs/Producto/11-Documentacion/**`
- `SDD/Docs/Unidades-Entrega/*/11-Documentacion/**`
