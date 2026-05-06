# OpenBuilds CAM - CLAUDE.md

## Project Overview

OpenBuilds CAM is a browser-based CAM (Computer-Aided Manufacturing) tool that converts DXF, SVG, Bitmap (BMP, JPG, PNG, GIF), and Gerber X274 files into G-code. It targets CNC routers, laser cutters, plasma cutters, pen plotters, and drag-knife machines. The application is deployed as a static site at [cam.openbuilds.com](https://cam.openbuilds.com).

**No build step. No bundler. No package manager for the main app.** All JavaScript files are loaded directly by `index.html`. Changes take effect immediately in the browser.

---

## Repository Structure

```
OpenBuilds-CAM/
├── index.html                   # Main application entry point
├── mobile.html                  # Redirect page for small screens (≤720px)
├── manifest.json                # PWA manifest
├── CHANGELOG.txt                # Release history
├── CNAME                        # GitHub Pages custom domain
├── css/
│   ├── main.css                 # Primary application styles
│   ├── grpblock.css             # Group/block layout styles
│   └── sidebarmenu.css          # Sidebar menu styles
├── js/                          # Application JavaScript (see below)
├── lib/                         # Vendored third-party libraries (see below)
├── workers/
│   └── toolpath/
│       ├── toolpath.js          # Worker management (main thread side)
│       └── worker/
│           └── toolpathworker.js # Heavy toolpath computation (Web Worker)
├── workspace/                   # Sample workspace files (.obc format)
│   ├── helloworld.obc
│   ├── helloworldlaser.obc
│   ├── helloworlddragknife.obc
│   └── helloworldplasma.obc
├── partslib/                    # Parts library
│   ├── data.json                # Library index
│   ├── index.js                 # Node.js script to rebuild data.json
│   └── DXF/                    # DXF parts organized by category
├── tests/                       # Sample G-code files for manual testing
├── research/                    # Experimental/reference files
├── fonts/                       # FontAwesome font files
└── images/                      # UI SVG/PNG assets
```

---

## JavaScript Modules (`js/`)

All files in `js/` are plain globals — no ES modules, no `import`/`export`. Functions and variables are shared across files through the global scope.

### Application Bootstrap

| File | Role |
|------|------|
| `main.js` | `$(document).ready` wiring — calls all `init*()` functions, sets up file input listeners, loads settings |
| `viewer.js` | Three.js scene/camera/renderer setup, `init3D()`, `animate()` render loop, workspace grid drawing |
| `helpers.js` | Pure utility functions (`formatDate`, `Number.toHHMMSS`, jQuery show/hide event triggers) |

### CAM Engine (`advanced-cam-*.js`)

| File | Role |
|------|------|
| `advanced-cam.js` | `initAdvancedCAM()`, `addJob()` — creates/updates toolpath entries from selected vectors |
| `advanced-cam-modal.js` | `typeofOperation()` dispatcher, per-operation UI modes (laser, CNC, drill, plasma, pen) |
| `advanced-cam-gcode.js` | `makeGcode()` / `makeGcodeExec()` — iterates `toolpathsInScene`, generates G-code string, handles all operation types |
| `advanced-cam-fillpath.js` | Pocket/raster fill path algorithm using ClipperJS; `fillPath()` |
| `advanced-cam-booleans.js` | ClipperJS helper to repair/merge clipper paths |
| `advanced-cam-geometryutils.js` | Geometry transforms (`alterGeometry`), sorting helpers (TSP basics) |
| `advanced-cam-transforms.js` | Scale/position/rotation modal UI (`showScaleWindow`) |
| `advanced-cam-tree.js` | Toolpaths tree UI (`fillTree`, `toggleToolpathVisibility`, `moveOp`) |
| `advanced-cam-doctree.js` | Document/vectors tree UI (`filldoctree`, `treeClick`) |
| `advanced-cam-drill.js` | `drill()` — generates drill toolpaths from circular geometry |
| `advanced-cam-pretty-render.js` | Mesh-based visual toolpath preview (`getMeshLineFromClipperPath`) |
| `advanced-cam-sim.js` | G-code simulation (cone animation along toolpath) |
| `advanced-cam-viewer-mouse.js` | Mouse mode switching (select/move/transform) |
| `advanced-cam-viewer-select.js` | Rubber-band selection, raycasting, `selectAll/selectNone`, `initMouseSelect()` |
| `advanced-cam-workspace-export.js` | Save/load workspace (`.obc` JSON format), `saveOnClose`, `loadLastClosedOnPageload` |
| `advanced-cam-keyboard-bindings.js` | Global keyboard shortcuts (Delete, Ctrl+Z/Y/A) |

### File Import

| File | Role |
|------|------|
| `svgparser.js` | Wraps `lw.svg-parser`; `loadSVGFile()` → `drawFile()` |
| `dxf-render.js` | Wraps `dxf-parser`; `drawDXF()` → `drawEntity()` |

### Built-in CAD Tools (`basic-cad-*.js`)

| File | Role |
|------|------|
| `basic-cad-shapes.js` | `addCircle()`, `addRectangle()`, etc. — creates Three.js Line geometry directly |
| `basic-cad-text.js` | `addText()` — renders text via opentype.js, feeds result through SVG parser |
| `basic-cad-partslib.js` | `usePartsLib()` — fetches DXF from `partslib/DXF/` and draws it |
| `basic-cad-helloworld.js` | `helloWorld*()` — loads workspace `.obc` files from `workspace/` |

### Other

| File | Role |
|------|------|
| `application-settings-controller.js` | `localStorage`-backed settings (machine dimensions, G-code preamble/postamble, feed rates) |
| `integration-machine-driver.js` | Polls `https://mymachine.openbuilds.com:3001/` to detect OpenBuilds CONTROL running locally |
| `potrace.js` | Thin wrapper around the potrace bitmap-to-SVG library |
| `viewer-ruler.js` | Draws measurement ruler overlay in Three.js scene |
| `viewer-pause.js` | Pauses WebGL render loop when browser tab loses focus |
| `unused.js` | Dead code — do not use or reference |

---

## Vendored Libraries (`lib/`)

| Library | Path | Purpose |
|---------|------|---------|
| Three.js | `lib/threejs/three.min.js` | 3D rendering engine (legacy r86-era API) |
| ClipperJS | `lib/clipperjs/clipper_unminified.js` | 2D polygon offset and boolean ops |
| jQuery | `lib/jquery/` | DOM manipulation |
| jQuery UI | `lib/jquery/jquery-ui.css` | UI widgets |
| Metro4 | `lib/metro4/` | UI framework (ribbonmenu, dialogs, splitter) |
| gl-matrix | `lib/gl-matrix.js` | Matrix/vector math (used inside Web Worker) |
| lw.svg-parser | `lib/lw.svg-parser/` | SVG parsing |
| dxf-parser | `lib/dxf/dxf-parser.js` | DXF file parsing |
| three-dxf | `lib/dxf/three-dxf.js` | DXF entity → Three.js rendering |
| opentype.js | `lib/opentypejs/` | Font rendering for built-in text tool |
| potrace | `lib/potrace/` | Bitmap tracing to vector paths |
| tbfleming/web-cam-cpp | `lib/tbfleming/` | WASM-based CAM path offsetting (used in worker) |
| FontAwesome 5 | `lib/fontawesome5/` | Icon set |

---

## Global State (Key Variables)

These are the most critical mutable globals shared across all JS files:

| Variable | Type | Description |
|----------|------|-------------|
| `objectsInScene` | `THREE.Group[]` | Imported drawing files. Each group holds `THREE.Line` children representing vectors. |
| `toolpathsInScene` | `THREE.Group[]` | Toolpath operations. Each group's `userData` holds all CAM parameters. |
| `scene` | `THREE.Scene` | The Three.js scene |
| `camera` | `THREE.Camera` | Perspective/orthographic camera |
| `renderer` | `THREE.WebGLRenderer` | WebGL renderer attached to `#renderArea` |
| `sizexmax`, `sizeymax` | `number` | Machine working area dimensions (mm), loaded from settings |
| `mouseState` | `string` | Current interaction mode: `"select"`, `"move"`, `"scale"` |
| `undoStore` | `array` | Serialized undo snapshots (capped at 10) |

### `toolpathsInScene[i].userData` CAM Parameters

The CAM operation for each toolpath is entirely stored in `userData` on the Three.js Group:

| Key | Description |
|-----|-------------|
| `camOperation` | Operation type string (e.g. `"CNC: Pocket"`, `"Laser: Vector (no path offset)"`) |
| `camToolDia` | Tool/endmill diameter (mm) |
| `camFeedrate` | Feed rate (mm/min) |
| `camPlungerate` | Plunge rate (mm/min) |
| `camZStart` | Z start height (mm) |
| `camZStep` | Z step-down per pass (mm) |
| `camZDepth` | Final Z depth (mm) |
| `camZClearance` | Z clearance/safe height (mm) |
| `camPasses` | Number of passes |
| `camDirection` | Cut direction (`"Conventional"` or `"Climb"`) |
| `camStepover` | Stepover fraction for pockets |
| `camLaserPower` | Laser power (0–100) |
| `camTabDepth` | Tab height (mm) |
| `camTabSpace` | Tab spacing (mm) |
| `camTabWidth` | Tab width (mm) |
| `visible` | Whether to include in G-code generation |
| `worker` | Reference to active Web Worker (or `false`) |

---

## Supported Operations

### CNC Routing
- `CNC: Vector (no offset)` — follows path centerline
- `CNC: Vector (path outside)` — offsets toolpath outside
- `CNC: Vector (path inside)` — offsets toolpath inside
- `CNC: Pocket` — full area clearance with raster fill
- `CNC: V-Engrave` — V-bit engraving

### Laser
- `Laser: Vector (no path offset)` — burns along path
- `Laser: Vector (path inside/outside)` — offset cuts
- `Laser: Vector (raster fill) (Beta)` — fills area with raster lines

### Drilling (from Excellon or circular geometry)
- `Drill: Continuous (Centered)` — plunge drill
- `Drill: Peck (Centered)` — peck drilling

### Plasma
- `Plasma: Vector (path outside/inside/no offset)` — with lead-in/IHS support

### Other
- `Drag Knife: Cutout` — drag knife with blade offset
- `Pen Plotter: (no offset/inside/outside/lines fill)` — servo pen plotter

---

## Web Worker Architecture

Heavy toolpath computation runs off the main thread:

1. **Main thread** (`workers/toolpath/toolpath.js`): Creates a `new Worker(...)`, serializes `toolpathsInScene[i]` via `THREE.Object3D.toJSON()`, posts it to the worker.
2. **Worker** (`workers/toolpath/worker/toolpathworker.js`): Calls `importScripts` to load ClipperJS, Three.js, gl-matrix, and tbfleming's WASM module. Runs path offset/pocket algorithms. Posts serialized result back.
3. **Main thread**: Deserializes via `THREE.ObjectLoader`, replaces entry in `toolpathsInScene`, triggers re-render.

Worker scripts must be served from the same origin (no cross-origin workers). Local development via `file://` will fail — use a local HTTP server.

---

## Settings and Persistence

- All user settings and the last workspace are stored in **`localStorage`** — there is no backend.
- Settings are read on load via `loadSettingsLocal()` / `checkSettingsLocal()`.
- The last workspace is auto-saved on `window.onbeforeunload` and offered for recovery on next load.
- Settings can be exported/imported as JSON files.
- Key `localParams` array in `application-settings-controller.js` defines which fields are persisted.

---

## File Formats

### Input
| Format | Handler |
|--------|---------|
| `.svg` | `svgparser.js` → `lw.svg-parser` |
| `.dxf` | `dxf-render.js` → `dxf-parser` + `three-dxf` |
| `.bmp`, `.jpg`, `.jpeg`, `.png`, `.gif`, `.tiff` | Bitmap trace via `potrace` |
| `.gbl`, `.gtl`, `.gbr`, `.dri` | Gerber X274 → `lib/gerber/` |
| `.txt` (Excellon) | Excellon drill file parser |

### Output
| Format | Notes |
|--------|-------|
| G-code | `.nc` / `.gcode` / `.tap` — generated by `advanced-cam-gcode.js` |
| Workspace | `.obc` (JSON wrapper around Three.js scene serialization) |

---

## Supported Machine Profiles

Machine profiles (pre-configured settings) are selectable in the Settings panel. The `application-settings-controller.js` file contains the profile definitions. Profiles include machines like:
- OpenBuilds LEAD series (1010, 1515)
- OpenBuilds ACRO
- OpenBuilds MiniMill
- OpenBuilds BlackBox 4X
- Generic CNC / Laser / Plasma configurations

---

## Development Workflow

### Running Locally

Because Web Workers require an HTTP origin, you **cannot** open `index.html` directly from the filesystem. Use a simple static server:

```bash
# Python 3
python3 -m http.server 8080

# Node.js (npx)
npx serve .

# Then open http://localhost:8080
```

### Making Changes

1. Edit files directly — no compilation or bundling required.
2. Hard-refresh (`Ctrl+Shift+R` / `Cmd+Shift+R`) the browser to pick up JS/CSS changes.
3. Clear localStorage if settings-related changes behave unexpectedly.

### Adding a New Operation Type

1. Add the operation name string to the `<select>` in `index.html` and the toolpath modal in `advanced-cam-modal.js`.
2. Add a handler branch in `typeofOperation()` (`advanced-cam-modal.js`).
3. Add a corresponding G-code generation branch in `makeGcodeExec()` (`advanced-cam-gcode.js`).
4. Add path calculation logic in `toolpathworker.js` for the new operation.

### Parts Library

The `partslib/data.json` index is generated by the Node.js script at `partslib/index.js`:

```bash
cd partslib && node index.js
```

Run this after adding/removing DXF files from `partslib/DXF/`.

---

## Code Conventions

- **JavaScript**: ES5/ES6 mix. Prefer `var` for consistency with existing code; `let`/`const` are used in newer sections.
- **No modules**: All functions are global. Avoid naming conflicts.
- **DOM manipulation**: Use jQuery (`$`) matching the existing style.
- **Three.js API**: Uses legacy `THREE.Geometry` (not `BufferGeometry`) — do not upgrade Three.js without extensive testing; the worker serialization depends on the specific API.
- **UI framework**: Metro4 for dialogs, ribbonmenu, splitter. Use `Metro.dialog`, `Metro.toast` APIs.
- **Units**: All internal coordinates are in **millimeters**. DPI conversion is handled at import time (96 DPI for SVG).
- **Coordinate origin**: Bottom-left of the machine workspace is `(0, 0)`. Z-axis: negative values go into the material.
- **`console.log` debugging**: The codebase has many `console.log` statements. Leave existing ones; add/remove for new features as needed.
- **No linter / formatter configured**: Match surrounding code style.

---

## Known Patterns and Gotchas

- **`storeUndo(true)`** must be called before any destructive change to `objectsInScene` or `toolpathsInScene` to support Ctrl+Z.
- **`fillTree()`** must be called after any change to `objectsInScene` or `toolpathsInScene` to refresh the UI trees.
- **`clearSceneFlag = true`** triggers a Three.js scene rebuild on the next animation frame — set it after modifying scene geometry.
- **`changePositionToGeoTranslate()`** must be called before serializing objects (e.g., for save/export) to bake position offsets into geometry.
- The **`inflated`** property on a toolpath's `userData` holds the computed offset path (Three.js Object3D). It is stringified separately in JSON export (`inflatedReplacer` replacer function) and must be re-parsed on load.
- **Worker scripts** use absolute paths (`/lib/...`) for `importScripts` — they rely on being served from the root of the domain.
- **Mobile redirect**: `index.html` redirects to `mobile.html` if `screen.width <= 720`. The main app requires a desktop browser.
- **`unused.js`** contains dead code from old features. Do not add new code there; do not delete it without verifying nothing references it.

---

## Deployment

The repository is deployed directly to GitHub Pages. Pushing to the `master` branch publishes to `cam.openbuilds.com` (CNAME configured). There is no CI pipeline.
