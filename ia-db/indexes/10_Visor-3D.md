# 10 · Visor 3D: fachada, bundle TypeScript/three.js y su verificación

> **Propósito:** ubicar el proyecto de código `visor/` (fachada pública, tipos de la frontera, capa de dibujo con three.js), su configuración de empaquetado, sus dos bancos de verificación con navegador, el contrato de fachada como contenido y los siete documentos CU-12001..12007 del componente, con las divergencias entre ellos.
> **Fuente primaria:** `visor/src/**` (código) y `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/*.md` (casos de uso de la API del componente); el contrato `Definicion-Contrato-De-Fachada.md` se cita como referencia.
> **Revisión indexada:** Lab-Geometria `main` 9cc8e3a (PR #273, 2026-12-10) · ia-db 5.0
> **No cubre:** las pantallas que embeben el visor y el archivo del contrato como pieza de la especificación Web (→ 09); las puertas `verify-viewer-lifecycle` / `verify-stage-g` y las mediciones PT-02/PT-03 como resultados (→ 11); el target `BuildVisor` (ver 04 §5.1), el guion de construcción y la publicación del bundle (→ 12); los samples `samples/visor/**` y su ejecución (→ 13); las ADR del visor como decisiones (→ 15); el reporte de hallazgos de los samples como auditoría (→ 16); el lugar del visor en el grafo de proyectos (→ 04).

---

## §1 Mapa rápido

| Pregunta | Dónde mirar | Cita |
| --- | --- | --- |
| ¿Qué funciones expone el bundle? | `visor/src/main.ts` (seis + un instrumento) | `visor/src/main.ts#L45-L137` |
| ¿Qué tipos cruzan la frontera? | `visor/src/contract.ts` | `visor/src/contract.ts#L9-L87` |
| ¿Cómo se dibuja cada figura? | `visor/src/viewer/meshes.ts` | `visor/src/viewer/meshes.ts#L85-L146` |
| ¿Escena, cámara, selección, movimiento, liberación? | `visor/src/viewer/instance.ts` | `visor/src/viewer/instance.ts#L19-L404` |
| ¿Colores? | `visor/src/viewer/palette.ts` | `visor/src/viewer/palette.ts#L46-L60` |
| ¿Cómo se empaqueta? | `visor/webpack.config.js` | `visor/webpack.config.js#L8-L50` |
| ¿Cómo se verifica con navegador? | `visor/verification/*.mjs` | `visor/verification/lifecycle.mjs#L1-L11`, `visor/verification/stage-g.mjs#L1-L23` |
| ¿Qué promete la API del componente? | CU-12001..12007 | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/README.md#L12-L23` |

Estado del dominio: **sin cambios** en `visor/` ni en `Contrato-Componente-Visor/` entre la 4.0 (5f07b12) y 9cc8e3a; el último commit que tocó estas carpetas es `6cc6f86` (2026-09-12, el bundle lo genera el `.csproj` del front). Fuente: inventario de cambios y historia git del dominio (insumo del indexado, no archivo del repo).

## §2 Árbol del proyecto `visor/`

```
visor/                                  15 archivos versionados
├── geometriafactory-visor.csproj       nodo de solución INERTE (SDK NoTargets 3.7.56)
├── package.json                        scripts build / build:dev / typecheck; dependencia única: three 0.169.0
├── package-lock.json                   lockfileVersion 3, para `npm ci`
├── tsconfig.json                       ES2020, strict, declaration, sourceMap, outDir dist/
├── webpack.config.js                   biblioteca en window.GeometriaFactoryViewer; presupuesto 560 KiB
├── src/
│   ├── main.ts                         capa 2 · fachada (initialize, loadPieces, selectPiece, resize, destroy, setMotion)
│   ├── contract.ts                     tipos de la frontera (Piece, DrawOutcome, ViewerOptions, MotionOptions)
│   └── viewer/                         capa 3 · dibujo tridimensional
│       ├── README.md                   por qué la carpeta es viewer/ y no visor/
│       ├── instance.ts                 ViewerInstance
│       ├── meshes.ts                   meshFor(): malla o motivo
│       └── palette.ts                  colores por token CSS con respaldo
└── verification/                       bancos de medición sobre dist/ (no son superficie del producto)
    ├── lifecycle.html + lifecycle.mjs  PT-02 · 10 ciclos crear/liberar + aviso de selección
    └── stage-g.html + stage-g.mjs      criterios 1, 3, 4, 5 y 7 de la transición g → h
```

| Archivo | Dato clave | Cita |
| --- | --- | --- |
| `.csproj` | `EnableDefaultItems=false` (evita arrastrar 6.592 ítems de `node_modules/`); lista fuentes por glob | `visor/geometriafactory-visor.csproj#L17-L28` |
| `.csproj` | Existe por decisión del PO del 2026-09-11 (todo bajo el árbol de solución); no hay `Exec` ni `ProjectReference` | `visor/geometriafactory-visor.csproj#L3-L15` |
| `package.json` | `private: true`, licencia `UNLICENSED`, versión 0.1.0 | `visor/package.json#L1-L6` |
| `tsconfig.json` | `strict`, `noUnusedLocals`, `noUnusedParameters`, `rootDir: src` | `visor/tsconfig.json#L2-L16` |
| `viewer/README.md` | El nombre `viewer/` sale de `Norma-De-Nomenclatura.md` §6.11; la raíz `visor/` no se renombra | `visor/src/viewer/README.md#L7-L8` |

`dist/` y `node_modules/` no están versionados: los excluye el `.gitignore` de la raíz (`.gitignore#L316-L316`, `.gitignore#L439-L439`). Aparte, el `.csproj` sólo lista `src/**/*.ts`, los JSON, la configuración y `verification/**` (`visor/geometriafactory-visor.csproj#L26-L28`).

## §3 Capas y reglas transversales

| Capa | Dónde | Responsabilidad | Cita |
| --- | --- | --- | --- |
| 1 · Anfitrión | Front Blazor, fuera de `visor/` (→ 09) | Invoca la fachada, dibuja controles, consulta el movimiento reducido del sistema | `visor/src/contract.ts#L78-L83` |
| 2 · Fachada | `visor/src/main.ts` | Valida argumentos, resuelve la instancia por id y delega; no dibuja | `visor/src/main.ts#L11-L12` |
| 3 · Dibujo | `visor/src/viewer/` | Mallas, escena, cámara, bucle de animación | `visor/src/viewer/instance.ts#L7-L18` |

| Regla | Enunciado en el código | Cita |
| --- | --- | --- |
| Sin red, identidad ni configuración (RA-02) | No importa clientes, no conoce direcciones; todo llega por parámetro | `visor/src/main.ts#L14-L17`, `visor/src/viewer/instance.ts#L16-L17` |
| Motor empaquetado (PT-03) | three.js dentro del bundle, sin `externals` | `visor/webpack.config.js#L1-L4`, `visor/webpack.config.js#L31-L32` |
| Errores devueltos, no lanzados | `console.warn('[visor] <función>: <CÓDIGO>')` | `visor/src/main.ts#L19-L21`, `visor/src/main.ts#L37-L40` |
| Piezas ya reconstruidas (ADR-08006) | El bundle no interpreta el texto del alumno ni tiene claves sinónimas | `visor/src/contract.ts#L1-L7`, `visor/src/viewer/meshes.ts#L9-L12` |
| Liberar todo (PT-02) | Cada geometría, material y contexto WebGL se suelta en `dispose` | `visor/src/viewer/instance.ts#L10-L14` |

## §4 Fachada pública (`visor/src/main.ts`)

Expuesta como `window.GeometriaFactoryViewer` (`visor/webpack.config.js#L13-L16`). Las instancias viven en un `Map<string, ViewerInstance>` y los ids son `visor-N` correlativos, nunca reutilizados (`visor/src/main.ts#L34-L35`, `visor/src/main.ts#L52-L52`).

| Función | Nombre en el contrato | Firma real | Devuelve | CU | Cita |
| --- | --- | --- | --- | --- | --- |
| `initialize` | `inicializar` | `(element: HTMLElement, options?: ViewerOptions)` | id `string`; `''` si falla | CU-12001 | `visor/src/main.ts#L45-L61` |
| `loadPieces` | `cargarPiezas` | `(id, pieces: readonly Piece[])` | `DrawOutcome` | CU-12002 | `visor/src/main.ts#L72-L81` |
| `selectPiece` | `seleccionarPieza` | `(id, index: number)` | `void` | CU-12003 | `visor/src/main.ts#L83-L94` |
| `resize` | `redimensionar` | `(id)` | `void` | CU-12004 | `visor/src/main.ts#L96-L105` |
| `destroy` | `destruir` | `(id)` | `void` | CU-12005 | `visor/src/main.ts#L107-L118` |
| `setMotion` | `establecerMovimiento` | `(id, options: MotionOptions)` | `void` | CU-12007 | `visor/src/main.ts#L120-L129` |
| `liveInstanceCount` | — | `()` | `number` | — | `visor/src/main.ts#L131-L137` |

- Las seis las fijó `Norma-De-Nomenclatura.md` §5.1 y §6.6 el 2026-08-12 (`visor/src/main.ts#L4-L5`); `liveInstanceCount` es **instrumento de PT-02, no séptima función** (`visor/src/main.ts#L131-L134`).
- `loadPieces` se llamaba `loadJson` y recibía el texto; cambió el 2026-08-16 por ADR-08006 (`visor/src/main.ts#L7-L9`).
- `loadPieces` con `pieces` nulo carga `[]` (`visor/src/main.ts#L80-L80`); con id desconocido devuelve `{ drawn: [], undrawn: [] }` (`visor/src/main.ts#L75-L78`).
- `destroy` dos veces no es error: la segunda informa `UNKNOWN_INSTANCE` (`visor/src/main.ts#L107-L113`).
- El único camino de vuelta al anfitrión es `ViewerOptions.onPieceSelected` (ADR-08007), en las opciones y no como séptima función (`visor/src/contract.ts#L61-L75`).

### §4.1 Códigos que emite el código

| Código | Dónde se emite | Cita |
| --- | --- | --- |
| `INVALID_CANVAS_ELEMENT` | `initialize`, sólo si el elemento es nulo o no tiene `appendChild` | `visor/src/main.ts#L46-L49` |
| `GRAPHICS_CAPABILITY_MISSING` | `initialize`, `catch` de cualquier excepción al construir la instancia | `visor/src/main.ts#L51-L60` |
| `UNKNOWN_INSTANCE` | las cinco funciones con id | `visor/src/main.ts#L75-L77`, `visor/src/main.ts#L123-L126` |
| `INDEX_OUT_OF_RANGE` | `selectPiece` cuando `select` devuelve `false` | `visor/src/main.ts#L91-L93` |
| `NON_DRAWABLE_TYPE` | por pieza, tipo fuera de los seis (va en `undrawn`, no a consola) | `visor/src/viewer/meshes.ts#L157-L163` |
| `UNREADABLE_DIMENSION` | por pieza, falta la medida (va en `undrawn`) | `visor/src/viewer/meshes.ts#L165-L170` |

`UNREADABLE_TEXT` no existe en el código, y es deliberado: era el código del texto del alumno, que el visor ya no recibe (ver 10 §10, V-2).

## §5 Tipos de la frontera (`visor/src/contract.ts`)

| Tipo | Campos | Nota | Cita |
| --- | --- | --- | --- |
| `PieceComponent` | `position`, `role`, `type`, `declaredLength/Width/Radius/Area?` | componente de una pieza | `visor/src/contract.ts#L9-L17` |
| `Piece` | `position`, `type`, `declared/derivedArea?`, `declared/derivedVolume?`, `components[]`, `declaredLength/Width/Radius?` | medidas propias sólo en las planas del conjunto raíz | `visor/src/contract.ts#L19-L38` |
| `UndrawnPiece` | `position`, `reason` | pieza no dibujada con motivo | `visor/src/contract.ts#L40-L44` |
| `DrawOutcome` | `drawn: readonly number[]`, `undrawn: readonly UndrawnPiece[]` | «ninguna pieza desaparece sin quedar enumerada» | `visor/src/contract.ts#L46-L56` |
| `ViewerOptions` | `background?`, `onPieceSelected?(position)` | el visor avisa y resalta; no guarda la selección | `visor/src/contract.ts#L58-L76` |
| `MotionOptions` | `cameraOrbit: boolean`, `pieceSpin: boolean` | los dos obligatorios; gobernados por separado (F-25) | `visor/src/contract.ts#L78-L87` |

El estado inicial del movimiento lo fija el anfitrión, que consulta la preferencia de movimiento reducido; el bundle «no la consulta y no la conserva» (`visor/src/contract.ts#L81-L82`).

## §6 Capa de dibujo (`visor/src/viewer/`)

### §6.1 `ViewerInstance` (`instance.ts`)

| Aspecto | Comportamiento | Cita |
| --- | --- | --- |
| Estado inicial | `motion = { cameraOrbit: false, pieceSpin: false }`; foco `(0,1,0)`, radio 10 | `visor/src/viewer/instance.ts#L32-L36` |
| Construcción | `WebGLRenderer` con antialias, tamaño `clientWidth‖1 × clientHeight‖1`, lienzo agregado al elemento | `visor/src/viewer/instance.ts#L39-L45` |
| Fondo | `options.background` o el token de fondo | `visor/src/viewer/instance.ts#L49-L52` |
| Grilla | `GridHelper(60, 30)`, opacidad 0.45 | `visor/src/viewer/instance.ts#L54-L59` |
| Cámara y luces | `PerspectiveCamera(50, aspecto, 0.1, 1000)`; ambiente 0.75; direccional 1.1 en (5, 8, 6) | `visor/src/viewer/instance.ts#L61-L66` |
| Escuchas | `pointerdown`, `pointerup`, `pointerleave`, `pointermove`; arranca el bucle | `visor/src/viewer/instance.ts#L68-L76` |
| `load` | Libera lo anterior; ordena por `position` (no por llegada); sin malla → `undrawn` con motivo | `visor/src/viewer/instance.ts#L87-L115` |
| Disposición | Fila sobre X con paso proporcional al tamaño (aire = máx(25 % del tamaño, 0.5)); apoyadas sobre la grilla (planas a 0.02) | `visor/src/viewer/instance.ts#L117-L135` |
| Encuadre | Desde la caja real: `r / sen(½ fov) × 1.25`, vista de frente y desde arriba | `visor/src/viewer/instance.ts#L245-L288` |
| `select` | **Comprueba antes de tocar**: si la posición no está dibujada devuelve `false` sin apagar el resalte vigente; si está, resalte exclusivo por `emissive` = color de selección × 0.45 | `visor/src/viewer/instance.ts#L143-L173` |
| `resize` | `setSize(clientWidth‖1, clientHeight‖1)` y recalcula aspecto | `visor/src/viewer/instance.ts#L175-L179` |
| `setMotion` | `this.motion = options` (reemplazo completo) | `visor/src/viewer/instance.ts#L181-L184` |
| Bucle | órbita `+0.004` rad/cuadro a `radius × 0.6` de altura; giro `rotation.y += 0.01`; los dos se suspenden con `dragging` | `visor/src/viewer/instance.ts#L300-L326` |
| `dispose` | Cancela el bucle, quita escuchas, libera mallas y grilla, `scene.clear()`, `renderer.dispose()` + `forceContextLoss()`, saca el lienzo del DOM | `visor/src/viewer/instance.ts#L186-L215` |
| `liveMeshCount` | Mallas vivas, sólo para PT-02 | `visor/src/viewer/instance.ts#L217-L220` |

### §6.2 Selección en escena y arrastre

| Gesto | Efecto | Cita |
| --- | --- | --- |
| `pointerdown` | `dragging = true`, `pointerMoved = false` | `visor/src/viewer/instance.ts#L328-L331` |
| `pointermove` con el botón apretado | si `|movementX|+|movementY| > 2` marca el gesto como arrastre; con cualquier valor orbita la cámara a mano (`movementX × 0.005`) | `visor/src/viewer/instance.ts#L383-L403` |
| `pointerup` / `pointerleave` sin arrastre | raycast → `select(position)` y `onPieceSelected(position)` | `visor/src/viewer/instance.ts#L333-L354` |
| Identidad de la malla | `mesh.userData.piecePosition`, puesta al construirla | `visor/src/viewer/meshes.ts#L188-L190`, `visor/src/viewer/instance.ts#L377-L380` |

Si no hay `onPieceSelected`, soltar no selecciona (`visor/src/viewer/instance.ts#L344-L346`).

### §6.3 Mallas por tipo (`meshes.ts`)

| Tipo | Geometría three.js | De dónde sale cada medida | Escenario | Cita |
| --- | --- | --- | --- | --- |
| `Cube` | `BoxGeometry(a,a,a)` | `declaredLength` del componente `Face` | E-3 | `visor/src/viewer/meshes.ts#L89-L93` |
| `Orthohedron` | `BoxGeometry(L, h, W)` | `Largo`/`Ancho` de `Base`; altura = dimensión del `Lateral` que no es lado de la base (tolerancia 0.01) | E-1, E-7 | `visor/src/viewer/meshes.ts#L61-L83`, `visor/src/viewer/meshes.ts#L95-L112` |
| `Cylinder` | `CylinderGeometry(r,r,h,48)` | radio de `Cap`; altura = `Largo` de `Side` | E-1 | `visor/src/viewer/meshes.ts#L114-L123` |
| `Rectangle` / `Square` | `PlaneGeometry` | primero las de la figura, después las del primer componente | E-7 | `visor/src/viewer/meshes.ts#L125-L136` |
| `Circle` | `CircleGeometry(r,48)` | radio propio o del primer componente | E-7 | `visor/src/viewer/meshes.ts#L138-L141` |

- `MeshOutcome` es **unión discriminada** (malla o motivo) desde el 2026-08-30; retiró el respaldo `'UNKNOWN'` (`visor/src/viewer/meshes.ts#L33-L48`, `visor/src/viewer/instance.ts#L105-L111`); es el hallazgo `H-09` del reporte de los samples, cerrado el 2026-08-30 (`SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L30-L30`, `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L202-L206`).
- Medida usable: número finito ≥ 0; **un cero es legible** (E-6) y se dibuja con `MINIMUM_EXTENT = 0.0001` (`visor/src/viewer/meshes.ts#L26-L31`, `visor/src/viewer/meshes.ts#L57-L59`).
- Material `MeshStandardMaterial` (metalness 0.05, roughness 0.65, doble cara); color por tipo con respaldo `#5C5C57` (`visor/src/viewer/meshes.ts#L172-L177`).
- Las planas se acuestan (`rotation.x = −π/2`) para no verse de canto (`visor/src/viewer/meshes.ts#L181-L186`).
- Decisión declarada de la etapa g: el anfitrión entrega a una plana suelta un componente con sus propias medidas (`visor/src/viewer/meshes.ts#L148-L156`).

### §6.4 Paleta (`palette.ts`)

Colores leídos de tokens CSS del catálogo de diseño, con respaldo para la página suelta sin hoja de estilo; **cada tipo tiene su color, no se deriva del índice** (`visor/src/viewer/palette.ts#L3-L17`). El sistema visual del producto → 09.

| Uso | Token | Respaldo | Cita |
| --- | --- | --- | --- |
| Fondo | `--color-background-secondary` | `#F1F1EF` | `visor/src/viewer/palette.ts#L48-L48` |
| Grilla | `--color-border-secondary` | `#D9D9D4` | `visor/src/viewer/palette.ts#L49-L49` |
| Selección | `--color-brand-primary` | `#0F6E56` | `visor/src/viewer/palette.ts#L50-L50` |
| Cylinder | `--color-accent-module-d` | `#185FA5` | `visor/src/viewer/palette.ts#L52-L52` |
| Cube | `--color-accent-module-c` | `#854F0B` | `visor/src/viewer/palette.ts#L53-L53` |
| Orthohedron | `--color-brand-primary` | `#0F6E56` | `visor/src/viewer/palette.ts#L54-L54` |
| Rectangle | `--color-accent-module-b` | `#534AB7` | `visor/src/viewer/palette.ts#L55-L55` |
| Square | `--color-text-secondary` | `#5C5C57` | `visor/src/viewer/palette.ts#L56-L56` |
| Circle | `--color-brand-primary-dark` | `#04342C` | `visor/src/viewer/palette.ts#L57-L57` |

El ortoedro y el resalte de selección comparten el token `--color-brand-primary` (`visor/src/viewer/palette.ts#L50-L54`).

## §7 Empaquetado del bundle

| Paso | Qué | Cita |
| --- | --- | --- |
| Entrada | `./src/main.ts` | `visor/webpack.config.js#L8-L9` |
| Salida | `dist/geometriafactory-visor.js`, `clean: true` | `visor/webpack.config.js#L10-L18` |
| Biblioteca | `name: 'GeometriaFactoryViewer'`, `type: 'window'` | `visor/webpack.config.js#L13-L16` |
| Cargador | `ts-loader` para `.ts`, excluye `node_modules` | `visor/webpack.config.js#L22-L30` |
| Sin red | `externals: {}` | `visor/webpack.config.js#L31-L32` |
| Presupuesto | `hints: 'warning'`, `maxAssetSize`/`maxEntrypointSize` 560 KiB, a partir de 483 KiB medidos el 2026-08-16; declarado, no apagado | `visor/webpack.config.js#L34-L49` |
| Mapa de fuentes | la configuración no fija `devtool` | `visor/webpack.config.js#L7-L50` |

Scripts (`visor/package.json#L7-L11`): `build` = `webpack --mode production`; `build:dev` = `webpack --mode development`; `typecheck` = `tsc --noEmit`.

### §7.1 Versiones ancladas

| Paquete | Versión | Tipo | Cita |
| --- | --- | --- | --- |
| three | 0.169.0 | dependencia | `visor/package.json#L19-L21` |
| @types/three | 0.169.0 | dev | `visor/package.json#L12-L18` |
| typescript | 5.6.3 | dev | `visor/package.json#L12-L18` |
| webpack | 5.95.0 | dev | `visor/package.json#L12-L18` |
| webpack-cli | 5.1.4 | dev | `visor/package.json#L12-L18` |
| ts-loader | 9.5.1 | dev | `visor/package.json#L12-L18` |

El lock repite `three 0.169.0` como dependencia de la raíz (`visor/package-lock.json#L1-L16`). Playwright **no** es dependencia del paquete (`visor/package.json#L12-L21`): lo instalan las puertas en su contenedor (→ 11).

### §7.2 Quién lo construye y adónde va

El `.csproj` del visor no construye: quien dispara es `GeometriaFactory.Web.csproj` (target `BuildVisor`, Web ADR-10008), que corre `scripts/build-visor.sh`; la arista Visor → Web es activo de construcción, no referencia de proyecto (`visor/geometriafactory-visor.csproj#L12-L15`). El guion hace `npm ci` y `npm run build` y copia el bundle a `src/GeometriaFactory.Web/wwwroot/js/` (`scripts/build-visor.sh#L14-L31`). Detalle del target, sello de caché y guía de publicación → 12.

## §8 Bancos de verificación (`visor/verification/`)

Los dos cargan `../dist/geometriafactory-visor.js` tal cual se sirve (`visor/verification/lifecycle.html#L20-L20`, `visor/verification/stage-g.html#L25-L25`), en Chromium con `--use-gl=swiftshader` (`visor/verification/lifecycle.mjs#L37-L37`, `visor/verification/stage-g.mjs#L56-L56`), y usan los datos del escenario E-1 ya reconstruidos: cilindro, cubo y ortoedro 7×7×21 (`visor/verification/lifecycle.mjs#L20-L33`, `visor/verification/stage-g.mjs#L32-L48`).

| Banco | Qué mide | Controles | Cita |
| --- | --- | --- | --- |
| `lifecycle.html` + `lifecycle.mjs` | PT-02: 10 ciclos `initialize`/`loadPieces`/`destroy`; cuenta lienzos y `liveInstanceCount()`; vigila avisos «Too many active WebGL contexts» / «context was lost» | 11 (`exigir`), salida `CONFORME` / `NO CONFORME` | `visor/verification/lifecycle.mjs#L35-L75`, `visor/verification/lifecycle.mjs#L144-L171` |
| ídem | Aviso de selección: un clic sobre una figura avisa una vez con la posición; arrastrar y soltar no selecciona | 3 de los 11 | `visor/verification/lifecycle.mjs#L77-L135`, `visor/verification/lifecycle.mjs#L157-L159` |
| `stage-g.html` + `stage-g.mjs` | Criterios 1, 3, 5, 7 y 4 de `Roadmap-Producto.md` §5.2, por la fachada pública y por píxeles del lienzo | 5 (`anotar`), salida «N de M criterios con navegador PASAN» | `visor/verification/stage-g.mjs#L71-L214` |

| Criterio (stage-g) | Instrumento | Cita |
| --- | --- | --- |
| 1 · tres figuras dibujadas, ortoedro incluido | `drawn` = 3, `undrawn` = 0, incluye la posición 2 | `visor/verification/stage-g.mjs#L71-L83` |
| 3 · misma disposición con piezas desordenadas | dos capturas idénticas (movimiento apagado) | `visor/verification/stage-g.mjs#L88-L110` |
| 5 · sincronía árbol ↔ escena por índice | `selectPiece(2)` cambia el lienzo; clic barrido avisa con un índice dibujado | `visor/verification/stage-g.mjs#L112-L159` |
| 7 · movimientos separados, detenidos al arrastrar | capturas a 600 ms: apagados quieto, sólo órbita, sólo giro, arrastre quieto | `visor/verification/stage-g.mjs#L161-L193` |
| 4 · cero peticiones de la visualización | toda petición registrada debe ser `file://`; se mide último | `visor/verification/stage-g.mjs#L195-L205` |

- `stage-g` declara medir **sólo por la fachada pública**; `lifecycle` usa además `liveInstanceCount()`, que es instrumento y no superficie (`visor/verification/stage-g.mjs#L10-L13`, `visor/verification/lifecycle.mjs#L70-L70`).
- Ninguno de los dos verifica el retorno de orientación al apagar el giro ni la detención con la superficie no visible (`visor/verification/stage-g.mjs#L161-L193`).
- Ninguno corre con **los dos movimientos prendidos a la vez**: `lifecycle.mjs` no llama nunca a `setMotion`, así que los 10 ciclos corren con los dos apagados (estado inicial, `visor/src/viewer/instance.ts#L33-L33`), y `stage-g.mjs` los prende de a uno (`visor/verification/stage-g.mjs#L176-L181`). La especificación pide medir la liberación y la cero red con los dos prendidos (V-16, V-17). La cero red con los dos prendidos la mide el sample `visor/03-avanzado` (→ 13).
- Quién los invoca: `scripts/verify-viewer-lifecycle.sh` y `scripts/verify-stage-g.sh`, en la imagen de Playwright 1.48.0 (`scripts/verify-viewer-lifecycle.sh#L28-L38`, `scripts/verify-stage-g.sh#L74-L77`). Puertas y resultados → 11.

## §9 Contrato del componente

### §9.1 Los documentos CU-12001..12007

Carpeta `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/`. Su `README.md` (v1.0, 2026-08-16, Vigente) aclara que **no son casos de uso de la unidad**: describen la API del componente, el actor es el portal y lo que hace la persona está en CU-10007 (→ 09); viven en la unidad Web porque el visor sólo compone esa unidad (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/README.md#L1-L32`).

| CU | Función | Versión · fecha de cabecera | Última entrada de cambios | Cita |
| --- | --- | --- | --- | --- |
| CU-12001 Inicializar instancia | `initialize` | 1.1 · 2026-08-08 | 1.1 · 2026-08-29 (R-3c) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12001-Inicializar-Instancia-Del-Visor.md#L1-L8` |
| CU-12002 Cargar y dibujar | `loadPieces` | 1.1 · 2026-08-09 | 1.1 · 2026-08-29 (R-3c) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12002-Cargar-El-Texto-Del-Trabajo-Y-Dibujar.md#L1-L8` |
| CU-12003 Seleccionar por índice | `selectPiece` | 1.2 · 2026-08-11 | 1.2 · 2026-08-29 (R-3c) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12003-Seleccionar-Una-Pieza-Por-Su-Indice.md#L1-L8` |
| CU-12004 Redimensionar | `resize` | 1.1 · 2026-08-08 | 1.1 · 2026-08-29 (R-3c) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12004-Redimensionar-La-Escena.md#L1-L8` |
| CU-12005 Destruir y liberar | `destroy` | 1.1 · 2026-08-08 | 1.1 · 2026-08-29 (R-3c) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12005-Destruir-La-Instancia-Y-Liberar-Recursos.md#L1-L8` |
| CU-12006 Fachada sin backend | las seis (sample S-1) | 1.1 · 2026-08-08 | 1.1 · 2026-08-29 (R-3c) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12006-Ejercitar-La-Fachada-Sin-Backend.md#L1-L8` |
| CU-12007 Gobernar movimiento | `setMotion` | 1.2 · 2026-08-09 | 1.2 · 2026-08-29 (R-3c) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12007-Gobernar-El-Movimiento-Automatico-De-La-Escena.md#L1-L8` |

Todos en estado Aprobado, autor AG-02, con la misma estructura: propósito, actores, precondiciones, flujo principal, alternativos, excepciones, postcondiciones, criterios de aceptación, trazabilidad, notas y control de cambios (por ejemplo `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12004-Redimensionar-La-Escena.md#L30-L103`). Las entradas R-3c del 2026-08-29 (renombre de códigos de condición) están en el control de cambios de cada uno (`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12002-Cargar-El-Texto-Del-Trabajo-Y-Dibujar.md#L120-L124`).

### §9.2 Qué promete cada CU y qué hace el código

| CU · punto | Promesa | Código | Estado |
| --- | --- | --- | --- |
| 12001 paso 2, CA-04 | elemento de 0 × 0 → `INVALID_CANVAS_ELEMENT`, sin instancia | piso de tamaño 1, sin chequeo de tamaño | **diverge** (V-5) |
| 12001 paso 4, FA-03, CA-06/07 | las opciones fijan el estado inicial de los dos movimientos; ausentes → apagados | `ViewerOptions` sin movimiento; nace apagado | parcial (V-3) |
| 12002 pasos 1–7 | `cargarJson(id, texto)` devuelve dibujadas con tipo y la estructura del texto | `loadPieces(id, pieces)`, `drawn` sin tipo | **obsoleto** (V-2, V-7, V-10) |
| 12002 FA-05, CA-08 | `0.00` se dibuja | `isUsable` admite 0 + `MINIMUM_EXTENT` | coincide |
| 12003 FA-02, `INDEX_OUT_OF_RANGE` | rechazo conserva la selección vigente | comprueba antes del efecto | coincide (H-01 cerrado) |
| 12003 FA-03 | valor reservado «ninguna pieza» limpia la selección | no hay camino: todo índice no dibujado es rechazo | **diverge** (V-11) |
| 12003 paso 5 | confirma la selección efectiva | `void` | **diverge** (V-1) |
| 12004 `INVALID_CANVAS_ELEMENT` C-2 | tamaño cero en `redimensionar` → código, sin recalcular | `setSize(…‖1)`, sin código | **diverge** (V-5) |
| 12005 pasos 2–4, FA-02, §6 | libera mallas, contexto y escuchas; destruir una no toca las otras; doble `destruir` → `UNKNOWN_INSTANCE` | `dispose` + `instances.delete` por id | coincide |
| 12005 paso 5 | confirma la liberación | `void` | **diverge** (V-1) |
| 12006 pasos 3–4, CA-01 | recorre `cargarJson` y la estructura del texto | `loadPieces` | **obsoleto** (V-7) |
| 12007 paso 3, FA-01, CA-03 | el movimiento no nombrado conserva su estado | `MotionOptions` exige los dos; reemplazo | **diverge** (V-4) |
| 12007 paso 4, CA-02 | apagar el giro repone la orientación de partida | no repone | **diverge**; ver H-02 (V-8) |
| 12007 FA-05 | superficie no visible → el movimiento se detiene | sin lógica de visibilidad | **diverge** (V-9) |
| 12007 FA-04 | arrastrar suspende los dos y retoman al soltar | `dragging` en el bucle | coincide |

Citas de la tabla: `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12001-Inicializar-Instancia-Del-Visor.md#L53-L92`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12002-Cargar-El-Texto-Del-Trabajo-Y-Dibujar.md#L48-L98`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12003-Seleccionar-Una-Pieza-Por-Su-Indice.md#L47-L72`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12004-Redimensionar-La-Escena.md#L46-L70`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12005-Destruir-La-Instancia-Y-Liberar-Recursos.md#L46-L70`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12006-Ejercitar-La-Fachada-Sin-Backend.md#L49-L95`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12007-Gobernar-El-Movimiento-Automatico-De-La-Escena.md#L48-L91`; el código en 10 §4 y 10 §6.

### §9.3 El contrato de fachada como contenido

`SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md` (v2.2, Aprobado; cabecera `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L1-L10`). El archivo como pieza de la especificación Web → 09.

| Sección | Contenido | Cita |
| --- | --- | --- |
| §3.2 | Siete garantías: G-1 cero red (medida con los dos movimientos prendidos), G-2 cero persistencia, G-3 sin configuración propia, G-4 aislamiento, G-5 sin fallo silencioso, G-6 determinismo de posición, G-7 terminación controlada | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L87-L97` |
| §4.1–§4.6 | Las seis funciones: firma, qué recibe, qué devuelve | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L113-L221` |
| §5.1 | El id identifica una sola instancia viva, se invalida al destruir y no se reutiliza | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L224-L230` |
| §5.2 | Resultado de dibujo: dibujadas con tipo, no dibujadas con motivo, estructura del texto, condición general | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L232-L243` |
| §5.5 | Ocho reglas del movimiento automático | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L260-L278` |
| §6 | Siete códigos (`INVALID_CANVAS_ELEMENT` con dos casos C-1/C-2) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L282-L295` |
| §9 | Control de cambios: 2.0 absorbe ADR-08006, 2.1 ADR-08007, 2.2 R-3d (2026-08-29) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L323-L335` |

| Código (§6) | Caso | En `visor/src/` |
| --- | --- | --- |
| `GRAPHICS_CAPABILITY_MISSING` | sin capacidad 3D | `main.ts` (`catch` de `initialize`) |
| `INVALID_CANVAS_ELEMENT` C-1 | elemento inválido o tamaño nulo en `inicializar` | sólo «inválido» (falta `appendChild`) |
| `INVALID_CANVAS_ELEMENT` C-2 | tamaño cero en `redimensionar` | no existe |
| `UNKNOWN_INSTANCE` | id inexistente o liberado | `main.ts`, cinco funciones |
| `UNREADABLE_TEXT` | texto sin piezas | no existe |
| `NON_DRAWABLE_TYPE` | tipo fuera de los seis | `meshes.ts` |
| `UNREADABLE_DIMENSION` | falta la medida (`0.00` no cuenta) | `meshes.ts` |
| `INDEX_OUT_OF_RANGE` | índice no dibujado | `main.ts` (`selectPiece`) |

### §9.4 Otros documentos de la unidad Web que hablan del visor

Son del dominio de 09, que remite su contenido del visor a este índice; acá sólo se ubican.

| Documento | Qué dice del visor | Cita |
| --- | --- | --- |
| `Especificacion-Funcional.md` §10–§16 | Secciones de `GeometriaFactory-Visor`: alcance (seis funciones planas), qué es y qué no es (visualizador puro por RA-02), el contrato de fachada como concepto central | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L265-L295` |
| `Especificacion-Funcional.md` §14.1 | Seis propiedades transversales con umbral y **condiciones de medición** (cero red y liberación con los dos movimientos prendidos) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L334-L348` |
| `DX-Error-Messages.md` | Catálogo `E-VIS-xx` de las condiciones de la fachada; todavía nombra `cargarJson` y `UNREADABLE_TEXT` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/DX-Error-Messages.md#L83-L147`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/DX-Error-Messages.md#L117-L117` |
| `DX-Developer-Experience.md` | Experiencia del developer sobre la fachada (onboarding, quick-start, mensajes, métricas) | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/DX-Developer-Experience.md#L1-L8`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/03-UX-UI-DX/DX-Developer-Experience.md#L40-L231` |

## §10 Divergencias y no verificable

Se registran con sus dos fuentes. V-1..V-10 vienen de la 4.0 y se volvieron a comprobar en 9cc8e3a; V-11..V-17 son nuevas de esta regeneración.

| # | Divergencia | Fuente A (código) | Fuente B (documento) |
| --- | --- | --- | --- |
| V-1 | `selectPiece`, `resize`, `destroy` y `setMotion` devuelven `void`; el contrato declara confirmación o estado efectivo | `visor/src/main.ts#L83-L129` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L180-L215` |
| V-2 | `DrawOutcome` no trae tipo de las dibujadas, ni estructura del texto, ni condición general; `UNREADABLE_TEXT` no existe. La falta de `UNREADABLE_TEXT` es **deliberada** (el visor ya no recibe texto, ADR-08006) y el reporte de los samples la declara «no es un hallazgo» (`SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L208-L208`): lo desalineado es el contrato, que la sigue listando | `visor/src/contract.ts#L53-L56` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L238-L243`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L292-L292` |
| V-3 | `ViewerOptions` no tiene estado inicial de movimiento; la instancia nace con los dos apagados y el anfitrión debe llamar `setMotion` | `visor/src/contract.ts#L58-L76`, `visor/src/viewer/instance.ts#L33-L33` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12001-Inicializar-Instancia-Del-Visor.md#L53-L56`, contrato §5.5 regla 2 `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L272-L272` |
| V-4 | `setMotion` reemplaza los dos movimientos (`MotionOptions` exige ambos); el documento dice que el no nombrado conserva su estado | `visor/src/viewer/instance.ts#L181-L184`, `visor/src/contract.ts#L84-L87` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12007-Gobernar-El-Movimiento-Automatico-De-La-Escena.md#L54-L54`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12007-Gobernar-El-Movimiento-Automatico-De-La-Escena.md#L88-L88` |
| V-5 | Ni `initialize` ni `resize` emiten `INVALID_CANVAS_ELEMENT` por tamaño cero: el código usa 1 como piso | `visor/src/main.ts#L46-L49`, `visor/src/viewer/instance.ts#L175-L179` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12001-Inicializar-Instancia-Del-Visor.md#L89-L89`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12004-Redimensionar-La-Escena.md#L69-L69` |
| V-6 | Tres textos siguen en la etapa a: `viewer/README.md` dice que la capa 3 «está vacía», `package.json` y la cabecera de `webpack.config.js` hablan de bundle «vacío pero real»; `main.ts` dice que la capa 3 existe | `visor/src/main.ts#L11-L12` | `visor/src/viewer/README.md#L3-L5`, `visor/package.json#L5-L5`, `visor/webpack.config.js#L1-L4` |
| V-7 | CU-12002 y CU-12006 siguen previos a ADR-08006: `cargarJson(id, texto)`, «Texto del trabajo» como actor, estructura del texto y `UNREADABLE_TEXT`. El nombre `cargarJson` sobrevive además en CU-12001 CA-06, CU-12003 FA-04, CU-12005 CA-02 y CU-12007 FA-03; ningún CU usa `cargarPiezas` | `visor/src/main.ts#L72-L81` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12002-Cargar-El-Texto-Del-Trabajo-Y-Dibujar.md#L36-L58`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12002-Cargar-El-Texto-Del-Trabajo-Y-Dibujar.md#L76-L76`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12006-Ejercitar-La-Fachada-Sin-Backend.md#L55-L56`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12001-Inicializar-Instancia-Del-Visor.md#L91-L91`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12003-Seleccionar-Una-Pieza-Por-Su-Indice.md#L64-L64`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12005-Destruir-La-Instancia-Y-Liberar-Recursos.md#L83-L83`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12007-Gobernar-El-Movimiento-Automatico-De-La-Escena.md#L65-L65` |
| V-8 | Apagar el giro no repone la orientación de partida. El reporte de hallazgos cerró `H-02` por decisión del PO («apagar es **detener**»), corrigiendo los §6 de los samples y no el contrato; el contrato §4.6 / §5.5 regla 5 y CU-12007 paso 4 y CA-02 siguen pidiendo la reposición | `visor/src/viewer/instance.ts#L181-L184`, `visor/src/viewer/instance.ts#L316-L320` | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L23-L23`, `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L277-L277`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L275-L275`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12007-Gobernar-El-Movimiento-Automatico-De-La-Escena.md#L55-L55` |
| V-9 | Los movimientos no se detienen con la superficie no visible: no hay lógica de visibilidad y el bucle sigue | `visor/src/viewer/instance.ts#L300-L326` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L276-L276`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12007-Gobernar-El-Movimiento-Automatico-De-La-Escena.md#L67-L67` |
| V-10 | `DrawOutcome.drawn` es `readonly number[]`: las dibujadas van sin su tipo | `visor/src/contract.ts#L54-L54` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L240-L240` |
| V-11 | CU-12003 FA-03 promete limpiar la selección con un valor reservado; en el código todo índice no dibujado es `INDEX_OUT_OF_RANGE` y no se toca nada | `visor/src/viewer/instance.ts#L157-L160`, `visor/src/main.ts#L91-L93` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12003-Seleccionar-Una-Pieza-Por-Su-Indice.md#L63-L63` |
| V-12 | El contrato §4.2 dice que la función «se llamaba `cargarPiezas(id, piezas)` y recibía el texto», pero su propio control de cambios 2.0 dice que §4.2 pasó «de `cargarJson(id, texto)` a `cargarPiezas(id, piezas)`», y `main.ts` dice que se llamaba `loadJson`. Cuándo se introdujo el error no se pudo fijar desde las fuentes | `visor/src/main.ts#L7-L9` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L130-L133`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L331-L331` |
| V-13 | El contrato renombra la función (`cargarPiezas`, piezas reconstruidas) pero su propio «Qué devuelve» y §6 siguen hablando de estructura del texto y de «el texto recibido por `cargarPiezas`» | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L145-L147`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L292-L292` |
| V-14 | Fechas de cabecera atrasadas: los siete CU llevan la fecha de 2026-08-08..11 y su versión vigente es del 2026-08-29; el contrato dice 2026-08-09 en la cabecera y su 2.2 es del 2026-08-29 | — | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12007-Gobernar-El-Movimiento-Automatico-De-La-Escena.md#L5-L7`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/CU-12007-Gobernar-El-Movimiento-Automatico-De-La-Escena.md#L118-L118`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L5-L7` |
| V-15 | El banco `stage-g` dice medir «cuatro» criterios y «los otros tres» se miden afuera, pero anota cinco (1, 3, 5, 7, 4) y lista los de afuera como 2, 6 y otra vez 2 | `visor/verification/stage-g.mjs#L81-L81`, `visor/verification/stage-g.mjs#L108-L108`, `visor/verification/stage-g.mjs#L157-L157`, `visor/verification/stage-g.mjs#L191-L191`, `visor/verification/stage-g.mjs#L203-L203` | `visor/verification/stage-g.mjs#L3-L8`, `visor/verification/stage-g.html#L14-L16` |
| V-16 | El banco de PT-02 corre los 10 ciclos con los dos movimientos apagados (no llama a `setMotion`); la especificación pide la liberación «con los dos movimientos prendidos durante los recorridos», porque «con los movimientos apagados no se ejercitaría» | `visor/verification/lifecycle.mjs#L53-L72`, `visor/src/viewer/instance.ts#L33-L33` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L346-L346` |
| V-17 | `stage-g` mide la cero red (criterio 4) después de prender los movimientos **de a uno**, nunca los dos juntos; el contrato G-1 y la especificación fijan la medición con los dos prendidos. La cubre el sample `visor/03-avanzado` (→ 13), no el banco | `visor/verification/stage-g.mjs#L176-L181`, `visor/verification/stage-g.mjs#L195-L205` | `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Definicion-Contrato-De-Fachada.md#L91-L91`, `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/02-Especificacion-Funcional/Especificacion-Funcional.md#L342-L342` |

### §10.1 Los dos defectos del visor en el reporte de hallazgos de los samples

El reporte registra **dos defectos del visor**, `H-01` y `H-02`, y su índice de estado los da a los dos por **cerrados** el 2026-08-30 («cero vivos»); no quedaron abiertos (`SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L16-L23`, `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L72-L74`).

| Hallazgo | Qué era | Estado en el código de 9cc8e3a | Cita |
| --- | --- | --- | --- |
| `H-01` | Un `selectPiece` rechazado apagaba el resalte vigente antes de devolver `false` | **Corregido**: la comprobación va antes del efecto, y el comentario cita el sample `visor/02-intermedio` | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L76-L86`, `visor/src/viewer/instance.ts#L143-L160` |
| `H-02` | Apagar un movimiento no deshace lo que hizo (piezas y cámara quedan donde estaban) | **Cerrado por decisión** («apagar es detener»), sin cambio de código: el bucle sólo deja de incrementar. Los documentos de contrato no se alinearon (V-8) | `SDD/Docs/Audit/Reporte-Hallazgos-De-Los-Samples-2026-08-30.md#L88-L96`, `visor/src/viewer/instance.ts#L304-L320` |

### §10.2 No verificado

- **No verificado:** la ejecución de los dos bancos y del `typecheck` en 9cc8e3a; no se corrieron (piden contenedor con Playwright y un `dist/` construido, `scripts/verify-viewer-lifecycle.sh#L28-L38`).
- **No verificado:** si el control «arrastrar no selecciona» de `lifecycle.mjs` ejerce realmente el arrastre. El evento `pointermove` sintético se construye sólo con `clientX`/`clientY`, y `ViewerInstance` decide el arrastre por `movementX`/`movementY`; si esos campos llegan en 0, el control pasaría por otra razón (que no haya figura bajo el punto de soltar). Hace falta correr el banco con un registro del valor de `movementX` (`visor/verification/lifecycle.mjs#L125-L130`, `visor/src/viewer/instance.ts#L388-L392`).
- **No verificado:** el tamaño actual del bundle frente al presupuesto de 560 KiB; el único dato es el de 483 KiB del 2026-08-16, declarado en el comentario del presupuesto (`visor/webpack.config.js#L42-L44`).

## §11 Fuentes

- `visor/**` (15 archivos: código, configuración del paquete y bancos de verificación)
- `SDD/Docs/Unidades-Entrega/GeometriaFactory-Web/05-Arquitectura-Tecnica/Contrato-Componente-Visor/*.md` (README y CU-12001..12007)
