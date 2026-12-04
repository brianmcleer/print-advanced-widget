# Esri guidance check

Print Advanced 1.17.1, checked 4 December 2026 against Esri's developer guidance for the ArcGIS Maps SDK for JavaScript, ArcGIS authentication and Calcite, on Experience Builder 1.22 (Maps SDK 5.2.0, `@arcgis/core` from `client\pnpm-lock.yaml`). Esri has no Experience Builder skill, so the SDK guidance is applied to the map code only; jimu and jimu-ui code is left as it is.

Print Advanced does not carry a copy of Esri's out-of-the-box Print widget. It has its own renderer and calls `esri/rest/print` directly for the print service path, so there is no vendored code to diff against `client\dist\widgets`.

The widget has no automated test suite. Checks were made by reading the code, a TypeScript compile, and small script checks of the helpers that changed.

## Maps SDK for JavaScript

| Esri's point | What the widget does | How it was checked |
|---|---|---|
| No deprecated Core API widgets (`esri/widgets/*`) | None imported. The legend model comes from a headless `arcgis-legend` component (1.17.0). | Searched every source file for `esri/widgets` |
| Queries start from `layer.createQuery()` so the definition expression is kept | Page features, legend coverage and vector layer queries all start from `createQuery()`. Layer view and data source filters are joined with `AND`, each in brackets. | Read `fetchFeaturePages`, `featFilterWheres`, `vectorLayers.ts`, `pdfRenderer.ts` |
| Values in `where` clauses are quoted and checked | No user-typed value enters a `where` clause. The clauses come from the layer, its layer view filter or the Experience Builder data source. The sort field is a field name picked from the layer's own field list. | Listed every place a `where` is built |
| Query by field name, show the alias | Field pickers store `name` and show `alias`. | Read `featFieldList` and the Page name select |
| Feature labels follow Esri's order (popup title, attribute table template, label field, display field, object id) | Fixed in 1.17.1. The default page name used `displayField` first. It now follows Esri's order, then falls back to the first text field, then the object id. | Code read plus 9 script checks (popup title, `{expression/...}` skipped, table template, `$feature.X`, `$feature["X"]`, `[X]`, alias not matched) |
| Long work can be cancelled and is cancelled on unmount | Fixed in 1.17.1. Page feature lookups get an `AbortSignal`; a newer lookup cancels the old one. Every export and page preview carries its own signal through `RenderOptions.signal` to the vector layer queries, legend feature counts, REST legend and legend image requests (`esri/request`) and custom font downloads. Cancel (single exports, print service jobs and map series) and unmount abort it; capture waits end on Cancel. A cancelled request is not reported as a failed layer or an error. | Code read |
| Layers saved not visible still query | Page features query the layer directly, not the layer view, so a hidden layer still returns features. | Code read |
| Local coordinate systems: real `Point` before projecting | Coordinates are built as `Point` with the capture's spatial reference before `projectOperator`. | Read the coordinate token code in `pdfRenderer.ts` |
| No `__esri` types | None in the widget's own code (only in the editor shims). | Search |
| Popups through `mapComponent.popupDisabled`, never forced on | The widget never changes the user's map popups. `popupEnabled: false` is set only on its own offscreen capture view, which it creates and destroys. | Search for `popup` |
| Highlights through `view.highlights` | The widget does not highlight features; print area and series outlines are graphics. | Search |
| Watches use `reactiveUtils.watch` | All watches use `reactiveUtils.watch`; handles are removed on unmount. No Accessor `.watch()`. | Search |
| `esri/geometry/projection` and `geometryEngine` replaced | `projectOperator` is loaded first. `esri/geometry/projection` is only a fallback when the operator module is missing (Experience Builder 1.19, SDK 4.x). No `geometryEngine`. | Read `getPointProjector` |
| `view.ui` and breakpoints | Not used. | Search |

## Authentication

| Esri's point | What the widget does | How it was checked |
|---|---|---|
| No secret in browser code or `config.json` | No keys or passwords in config or code. Settings hold a print service URL, layouts, a logo (embedded or linked) and fonts. | Read `config.ts` and settings |
| Protected data runs as the signed-in user, tokens not in the address | Print service calls go through `esri/rest/print`; legend images and REST legends go through `esri/request`. Both use the Experience Builder sign-in. Telemetry strips `token=` from error text before sending. | Code read |
| Nothing made public as a workaround | Nothing is shared or made public by the widget. Linked logos and the epsg.io lookup are anonymous public requests. | Code read |

## Accessibility and language

| Esri's point | What the widget does | How it was checked |
|---|---|---|
| Every control has an accessible name | Inputs have labels tied to them; icon buttons (remove, help, Details) have `aria-label`. | Code read |
| Keyboard, focus, announced status | Cards open from real buttons with `aria-expanded`; focus rings are visible; progress and finished files are in live regions. | Code read |
| Motion stops under `prefers-reduced-motion` | Fixed in 1.17.1 for the new-file flash and the progress bar slide. The series segment pulse was already covered. | Code read |
| Strings from translation files | Panel, settings, progress messages, help, printed series labels, PDF and SVG layer names, notes under Details and renderer errors are translated in 39 languages (1.17.1 added 59 strings). Progress is sent as keys with values. In a PDF without a custom font, text the built-in fonts cannot draw is drawn by the browser as a picture in place (any script, right-to-left included). Non-ASCII PDF layer names are written as UTF-16 text strings. The settings panel has no hard-coded English left. | Search of `pdfRenderer.ts`, `vectorLayers.ts`, `drawing.ts`; script checks of the PDF string encoding and the Latin-1 check |

## Repo

| Point | State |
|---|---|
| Jest config | No test suite. |
| Publish guard | No hits in the widget folder (translations and `i18n` included) or the repo files (`.github` included). `i18n\backup` and `Claude outputs` are not published (`publish.ps1` excludes them). |
| `publish.ps1` source | Copies from `C:\arcgis-experience-builder-1.22`. |
