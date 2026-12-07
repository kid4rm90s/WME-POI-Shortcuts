# Changelog - WME POI Shortcuts

All notable changes to this project will be documented in this file.

## [2026.12.07.003] - 2026-12-07

### Added
- **Replace Multiple Lanes Merging with Lane Ending** (`WMEPOI_merge-to-lane-ending` / `MergeToLaneEndingShortcut`):
  - Generalized the 3-tier replacement engine into `replacePermanentHazard(config)` (Tier 1 future SDK → Tier 2 `W.model.actionManager.add` with `AddPermanentHazard` + `Delete` / `MultiAction` → Tier 3 UI fallback).
  - Added `_resolveReplacementDirection()` to respect `LANE_ENDING`'s one-way-only constraint (`FWD` / `REV`, no `BOTH`): preserves `FWD`/`REV`, checks the host segment via `wmeSDK.DataModel.Segments.getById()` when the source is `BOTH`, and defaults to `FWD` with a toast reminder on two-way segments.
  - Added a pre-conversion `WazeToastr.Alerts.confirm` dialog (`Convert` / `Cancel`, with `window.confirm` fallback) reminding the editor to select the ending lane side (**Left** or **Right**) and verify direction after conversion.
  - Confirmed live WME numeric types: `DANGEROUS_MERGE = 7`, `LANE_ENDING = 14`.
- **Permanent Hazard Editor "Convert to …" Button Panel** (`injectHazardConvertPanel` / `#poi-hazard-convert-panel`):
  - Injects a theme-aware button card inside `[data-testid="permanent-hazard-feature-editor"] form.attributes-form` (above `ul.additional-attributes`) for supported conversions (`SPEED_BUMP` → *Convert to Raised Crossing*, `DANGEROUS_MERGE` → *Convert to Lane Ending*), wired to the same shortcut actions and showing the bound key in the tooltip.
- **School Zone Schedule Selection in Script Tab & Instant Apply**:
  - Moved School Zone schedule selection into the Script Tab's **School Zone** box: country schedule dropdown (`_selSchoolZoneSchedule`) with refresh (`↻`), editable Schedule ID GUID input (`_inputSchoolZoneScheduleId`), and **From Sel** button (`_btnReadSelectedSchoolZoneSchedule`) to read `scheduleId` from a selected school zone via `wmeSDK.DataModel.PermanentHazards.getById()`.
  - Simplified the injected `#poi-scz-panel` card in the School Zone editor to show the active schedule and an **Apply** button synced via `_sczRefreshUi()`.
  - Upgraded `applySchoolZoneSchedule()` to apply `scheduleId` directly via `W.model.actionManager.add(new UpdateObject(legacyZone, { scheduleId }))` (with future official SDK check first and the shadow-DOM dialog kept as fallback).

---

## [2026.12.06.002] - 2026-12-06

### Added
- 3-tier write adapter for **Replace Speed Bump with Raised Crossing** (`replaceSpeedBumpWithRaisedCrosswalk`) while keeping all reads, validation, and verification on `wmeSDK` (async mode):
  - **Tier 1 (`_tryReplaceViaFutureSdk`)**: Auto-detects future `wmeSDK.DataModel.PermanentHazards.addPermanentHazard` / `deletePermanentHazard` methods when Waze ships write support.
  - **Tier 2 (`_tryReplaceViaLegacyAction`)**: Uses `W.model.actionManager.add` with `AddPermanentHazard` (`type: 15` = `RAISED_CROSSWALK`) + `Delete` wrapped in `Waze/Action/MultiAction` (single `Ctrl+Z` undo step) to preserve exact `geoJSONGeometry`, `segmentId`, and `direction` (`BOTH` / `FWD` / `REV`) with zero synthetic clicks.
  - **Tier 3**: Retains the existing draw-tool + UI delete flow as a fallback if legacy `actionManager` is unavailable.
- Passive `W.model.actionManager.add` spy (`_installLegacyHazardActionSpy`) and zero-side-effect constructor resolver (`_ensureAddPermanentHazardCtor`) to capture webpack-bundled `AddPermanentHazard` and `DeletePermanentHazard` constructors without mutating WME state or the undo stack.

### Fixed
- `_hazardExists()` and `_waitForHazardGone()` now treat `W.model.permanentHazards.getObjectById(id)?.state === 'DELETE'` as deleted. Previously, `wmeSDK.DataModel.PermanentHazards.getById()` still returned hazards staged for deletion before Save (without exposing `state`), causing duplicate delete retries and a false `"speed bump is still there — remove it manually"` warning even after the atomic `MultiAction` succeeded.

### Verified on live WME
- Confirmed `PermanentHazard` internal numeric types: `SPEED_BUMP = 1`, `RAISED_CROSSWALK = 15`.
- Confirmed `Waze/Action/UpdateObject` with `{ type: 15 }` is rejected by WME (`"Cannot change type of Permanent Hazard"`), confirming Add + Delete is required.

---

## [2026.11.01.015] - 2026-11-01

### Fixed
- Direction inheritance reported `direction already REV` and then left the crossing at `BOTH`. The `checked` attribute on a `wz-checkable-chip` is not the state WME saves — it can be present on a chip the data model does not agree with. `_setHazardDirection(direction, hazardId)` now treats the SDK as the only source of truth:
  - it returns immediately when `getById({ hazardId }).direction` already equals the wanted value;
  - otherwise it clicks the mapped chip and **polls the SDK** for up to ~1.2 s;
  - if the SDK still disagrees it clicks every other chip in turn and keeps whichever one makes the SDK report the wanted direction, logging `direction REV reached with chip value N (expected 2 — the chip order differs from the value mapping)` so the real mapping can be corrected later.
- The delete-control search matched on a panel wrapper's `textContent`, which contains every label in the panel. That is how an unrelated element got clicked and *edited* the hazard (`unsaved edits 1 → 2`) instead of deleting it. Matching is now attribute-only (`title`, `data-testid`, `name`, `aria-label`) plus captions of at most 24 characters.

### Added
- `_hazardExists(id)` and `_describeControl(el)` helpers.
- The post-keystroke log now states what actually happened: `after the Delete keystroke: hazard 3741731 still present, replacement -1737136518 still present (unsaved edits 1 → 2)`. If a Delete ever removes the wrong object it reads `replacement … GONE — Delete removed the wrong hazard`, which separates "the keystroke missed" from "the keystroke hit the wrong hazard".
- The control-click branch logs the element it is about to click, e.g. `clicking <wz-button data-testid="…">`, so a mis-targeted click is obvious.

---

## [2026.11.01.014] - 2026-11-01

### Fixed
- Direction inheritance was skipped with `unknown direction "REV"`. The SDK docs (WME SDK beta **v2.378-2-g8a66e74b0a**, mirror `kid4rm90s/WME-SDK-Mirror`) define the field as `BasePermanentHazard.direction: RestrictionSegmentDirection | null` and that enum is exactly `{ BOTH: "BOTH", FWD: "FWD", REV: "REV" }` — shared with `Camera`, `SchoolZone` and `SegmentRestriction`. It is **not** `SegmentDirection` (`A_TO_B` / `B_TO_A` / `TWO_WAY`) and legacy `FORWARD` / `BACKWARD` never occur. `_DIRECTION_CHIP_VALUES` now maps `FWD → 1 (A→B)`, `REV → 2 (B→A)`, `BOTH → 3 (Two way)`, with `A_TO_B`/`B_TO_A`/`TWO_WAY`/`FORWARD`/`BACKWARD` accepted as aliases so a future rename cannot silently drop the direction.
- The "chip not found" warning now prints each chip's `value`, selected marker and visible label, so a localization-dependent mismatch is diagnosable in one run.

### Added
- Stage logging around the two silent steps: `enabling the raised-crosswalk layer before deleting the source` and `removing source speed bump <id>…`. A run that appears to stop after the direction step can now be told apart from one that is stalled inside the layer switch or the delete.

### Verified against the beta docs
- `StandardPermanentHazard` = `{ direction, geometry, id, lockRank, modificationData, rank, segmentId, subTypes, type }`, where `type` is a union that includes `SPEED_BUMP` and `RAISED_CROSSWALK` — the converter's guard and its verification both use documented values.
- `PermanentHazard = Camera | SchoolZone | StandardPermanentHazard`, so the read-then-verify approach covers every hazard shape.
- `Editing` still has no delete: `clearSelection`, `getCurrentSaveMode`, `getRedoChangesCount`, `getSelection`, `getUnsavedChangesCount`, `isDrawingInProgress`, `isEditingAllowed`, `isPracticeModeOn`, `isSnapshotModeOn`, `lockEditing`, `releaseEditingLock`, `redo`, `save`, `setSelection`, `undo`, `undoAll`. Removal stays a UI action.
- `DataModel.PermanentHazards` still exposes only `getAll`, `getById`, `getAllCameras`, `getCameraById`.

---

## [2026.11.01.013] - 2026-11-01

### Added
- The speed-bump → raised-crossing converter now tracks its work through the SDK's edit counter, `Editing.getUnsavedChangesCount()` ("the number of unsaved edits"), so the state of the change can be checked **before** saving:
  - a baseline is taken before the placement, and the count is compared after the crossing appears — a new hazard that exists in the data model but did not grow the count is reported as *not staged for saving*;
  - the count is snapshotted immediately before the Delete keystroke and again afterwards — an unchanged count proves the keystroke never reached WME's delete handler (a focus problem) rather than being rejected by the data model;
  - the run finishes with `N unsaved edit(s) waiting for Save` in the console and a toast, so the number can be matched against WME's Save button before committing.
- New helpers `_unsavedChanges()` (safe async wrapper returning `null` when the SDK cannot answer) and `_describeEditState(before, after)` (a compact `(unsaved edits 3 → 4)` suffix used by every delete-path log line).

### Changed
- Delete-path logging now always carries the edit count: `deleted with the Delete key (unsaved edits 3 → 4)`, `the Delete keystroke registered no edit (unsaved edits 3 → 3) — it never reached WME's delete handler`, and the same suffix on the editor-control and manual-cleanup paths.
- `@version` bumped to `2026.11.01.013`.

---

## [2026.11.01.012] - 2026-11-01

### Added
- New shortcut **"Replace Speed Bump with Raised Crossing"** (`WMEPOI_speedbump-to-crosswalk`). Select a speed bump, press the key: the SDK reads its type, coordinates, segment and direction, WME's raised-crosswalk tool is armed, the crossing is placed on the bump's coordinates, the new hazard is verified in the data model, the direction is restored through the editor's direction chips, and **only then** is the speed bump deleted. The raised-crosswalk layer is switched on so the result is visible.
- Added `speed-bump` to `_hazardLayerMap` / `_hazardEnglishFallback` (`layer-switcher-item_permanent_hazard_speed_bump`).
- Direction is inherited through the real control: `div[data-testid="direction-editor"]` → `wz-chip-select` → `wz-checkable-chip` with `value` **1 = A→B**, **2 = B→A**, **3 = Two way**. The chip is clicked (host + inner `.wz-chip`), then re-read to confirm it carries `checked`. All lookups walk open shadow roots via `_sczDeepQueryAll`.
- `_describeHazardEditor()` now reports section headers (`headline`/`subtitle`), icons, selects, direction chips and buttons — that dump is what identified the chip control and proved there is no hazard-type switch.
- `_screenPixelFromLonLat()` resolves a lon/lat to **absolute screen pixels** using the documented SDK API — `Map.getPixelFromLonLat({ lonLat: { lon, lat } })`, falling back to `Map.getMapPixelFromLonLat({ lonLat })` plus the viewport rect, then to OpenLayers. `_mapViewportElement()` prefers `Map.getMapViewportElement()`. All calls are awaited (async mode) and results normalised from `{x,y}` / `[x,y]` / `{pixelX,pixelY}`. `_clickMapAtLonLat()` dispatches pointer/mouse events at those screen coordinates on `document.elementFromPoint(x, y)` — OpenLayers listens on whatever is painted at that pixel, so dispatching on the viewport itself can be ignored; the viewport is only the fallback.

### Notes
- The synthetic placement works: the canvas/viewport sequence places the crossing on the bump's own point (observed: source `[85.32946582, 27.65498466]` → created `[85.32946544, 27.65498495]`, ~4 cm apart, which is WME snapping to the segment). The earlier attempt failed because events were sent to `<div class="arrow--JHicq">`, a WME overlay that swallows clicks, and because a hazard tool needs a `pointermove` hover before the press.
- The raised-crosswalk layer is now switched on **as soon as the crossing exists**, before the speed bump is removed. Previously it happened after the delete, so a failed delete left an invisible crossing and the run looked like it had added nothing.
- Hazard editors are NOT inside `#edit-panel` (that panel is for venues/segments) — they render in `.permanent-hazard-feature-editor`. Every diagnostic that queried `#edit-panel` reported `(none)` for that reason; `_describeHazardEditor()` and `_findHazardDeleteControl()` now start from the hazard panel and work outwards (panel → sidebar → unambiguous document-wide shapes).
- Deletion cannot use the SDK — verified against the official beta docs (`classes/index.SDK.PermanentHazards.html`): the class has exactly `getAll`, `getById`, `getAllCameras`, `getCameraById`, and `Editing` only exposes `clearSelection`/`getSelection`/`setSelection`/`save`/`undo`/`redo`. Deletion is therefore a UI action:
  - the hazard is re-selected and `getSelection()` is checked (3 attempts) before any keystroke — pressing Delete on the new crossing would be destructive;
  - `Editing.isDrawingInProgress()` is polled first, because **a still-armed draw tool turns Delete into "cancel the drawing"**, which is why earlier runs left the hazard in place; `isEditingAllowed()` is checked too;
  - the key goes to the **map viewport** (an `Element` — WME calls `event.target.matches()`), never `document`;
  - if that fails, the editor's delete control is clicked, searched panel → sidebar → unambiguous document-wide shapes;
  - when nothing works, the log dumps sidebar controls, editor contents and `_describeDeleteRoute()` (the legacy `W.accelerators` surface), so the fallback can be wired without guessing.
- `DataModel.PermanentHazards` is **read-only** (`getAll`, `getById`, `getAllCameras`, `getCameraById`) and `wme-sdk-plus` only adds school-zone creation, so a hazard can be neither re-typed nor created through the SDK. There is no in-editor hazard-type switch in this WME build either, hence the create-then-verify-then-delete order.
- Ordering is deliberate: the old speed bump is deleted only after the replacement is confirmed near the original coordinates (60 m tolerance, existing ids excluded). If nothing is created — e.g. WME ignores the synthetic click — the user is asked to click the map, and if that also fails everything is left untouched.
- If the synthetic click is ignored, the fallback is one manual click, which is inferior to the original intent (exact coordinates) but never destructive.

---

## [2026.11.01.011] - 2026-11-01

### Changed
- The local Google Link Enhancer library was renamed to **`Google Link Enhancer (kid4rm90s fork).js`** (it now matches the script's `@name`). The beta's `@require` follows the new path:
  Fresh installs are unaffected (they pull GF `523706`); only local development needs the rename. Reload the script so Tampermonkey re-resolves the dependency.

---

## [2026.11.01.010] - 2026-11-01

### Added
- New shortcut **"Toggle Google Link Enhancer"** (`WMEPOI_toggle-gle`), assignable in WME Settings → Keyboard Shortcuts. It flips the enhancer through `setGleEnabled()`, so the POI Shortcuts panel checkbox, the `GLE-fork` checkbox in the Layers tab, the persisted `wme-poi-shortcuts-gle-enabled` flag and the PIE coexistence state all follow, and a short toast confirms the new state.
- The current state is read from `GLE.enabled` rather than the module flag, so the shortcut stays correct after the Layers-tab checkbox was used.

### Fixed
- `MapCommentAreaShortcut` and `MapCommentAreaLineShortcut` were missing from `shortcutDefaultSettings`, and `saveShortcutSettings()` only persists keys listed there — so the keys assigned to the two "Create Map Comment Area" shortcuts were silently dropped on every page load. Both (plus the new `ToggleGLEShortcut`) are now persisted.

---

## [2026.11.01.009] - 2026-11-01

### Fixed
- Ticking/unticking "Enable Google Link Enhancer" in the POI Shortcuts panel left the `GLE-fork` checkbox in the **Layers tab** untouched, so the two controls disagreed. `GoogleLinkEnhancer.enable()` now calls `LayerSwitcher.setLayerCheckboxChecked({ isChecked: true })` and `disable()` clears the layer with `removeAllFeaturesFromLayer()` before unticking it.
- Closed / not-found highlights did not come back "on time" after re-ticking that layer checkbox. `#processPlaces()` empties the layer on every run but only draws while the checkbox is ticked, so any venue edit made while the layer was hidden left it blank until the next data-model event. The library now listens for `wme-layer-checkbox-toggled` on its own layer and redraws as soon as it is ticked again.
- `GLE.enabled` was undefined after the SDK/async migration (the flag is a private `#enabled` field), so the panel checkbox always rendered unticked. A public `get/set enabled` pair restores it — assignment is fire-and-forget and routes through `enable()`/`disable()`.
- Hovering an external provider lost the closed / invalid / too-far tooltip as soon as PIE was installed. PIE's *Show external provider tooltip* feature runs `_applyExtProviderTitles()`, which writes `"<name>\nCID: <cid>"` over the row **unless `settings.EnableGLE` is true** — and POI Shortcuts is what switches PIE's GLE off while its own is active. The library now records every status tooltip it sets and re-asserts it via a `title`-attribute `MutationObserver`, so the status survives PIE's pass.

### Changed
- New `setGleEnabled(enabled, source)` helper: the panel checkbox and the Layers-tab checkbox now both go through it, so the persisted `wme-poi-shortcuts-gle-enabled` flag, GLE's state, the layer checkbox and PIE coexistence stay in step whichever one the user clicks. Layer-tab events that merely echo our own `setLayerCheckboxChecked()` call are ignored by comparing with `GLE.enabled`.
- Dropped the legacy `W.map.getOLMap().redraw()` workaround from the disable path; the SDK layer is now cleared explicitly.
- Requires Google Link Enhancer fork `2026.11.01.004` (adds `GoogleLinkEnhancer.LAYER_NAME`, layer-checkbox sync and the tooltip guard).

---

## [2026.11.01.008] - 2026-11-01

### Fixed
- The "Enable Google Link Enhancer" checkbox used `id="_cbEnableGLE"`, the **same id WME PIE uses** for its own GLE toggle. Because `getElementById()` returns the first match in document order — and jQuery's `$('#id')` uses it too — one script could bind its change handler to the *other's* checkbox, so ticking one toggle flipped the wrong GLE. Ours is now `_cbEnableGLEFork`.

### Changed
- POI Shortcuts now stands PIE's GLE down while its own is active: `suppressPieGle()` unticks PIE's `#_cbEnableGLE`, which makes PIE run `GLE.disable()` and clear its `PIE - Highlight closed Places` layer. PIE's tab is built asynchronously, so the call retries once a second for ~15 s. Unticking our own toggle calls `restorePieGle()`, which re-enables PIE's only if POI Shortcuts was the one that turned it off.
- PIE's GLE instance is IIFE-scoped and cannot be disabled directly; its checkbox is the only supported entry point. Note PIE persists `EnableGLE: false` in `localStorage['WMEPIE_Settings']`.

---

## [2026.11.01.007] - 2026-11-01

### Fixed
- The console flooded with `[SchoolZone Schedule] inject: gave up waiting for the schedule panel to mount` on every map redraw, even though the panel had been injected. Two causes:
  - `tryInjectSchoolZonePanel()` looked for its own already-injected panel **after** the "is the editor mounted" probe (`school-zone-add-schedule` / `list-item-card-revamp`). On a zone that already has a schedule there is no "Create a schedule" button, so the probe kept failing while the panel sat in the DOM — every call returned `false` forever.
  - The give-up log was outside any one-shot guard, so the `MutationObserver` (`childList`, whole document — hence OpenLayers redraws) re-logged it on every mutation.
- The already-injected check is now the first thing the function does, keyed on `data-hazard-id` stored on the panel.
- The anchor is now the school-zone banner alone; the tab-content testids are no longer required, since they differ between the empty and scheduled states.
- The observer settles exactly once (`settled` flag) and disconnects **its own** instance (`myObserver`), so a stale callback can no longer tear down an observer installed by a newer call.

### Changed
- Extracted `dropSchoolZonePanel()`; `injectSchoolZoneSchedulePanel()` no longer tears the panel down before deciding, so WME's repeated selection/editor events on plain re-renders leave the panel (and its Choose/Apply state) untouched when the same zone is still selected.

---

## [2026.11.01.006] - 2026-11-01

### Fixed
- Selecting a school zone threw `ReferenceError: selection is not defined` from `tryInjectSchoolZonePanel()`, so the schedule panel never appeared. That helper is called both directly and from a `MutationObserver` callback, so it cannot see the `selection` variable belonging to `injectSchoolZoneSchedulePanel()` — it was still reading `selection.ids[0]` for the Apply button.
- The hazard id is now passed in explicitly (`tryInjectSchoolZonePanel(wmeSDK, zone, hazardId)`), with `zone.id` as a fallback, so the Apply button always has a valid target and the observer path can never lose it.

---

## [2026.11.01.005] - 2026-11-01

### Fixed
- School zone creation was impossible: the `@require` for `wme-sdk-plus` had been dropped from the beta header, so `initWmeSdkPlus` was an undefined reference. `_ensureSdkPlus()` swallowed the `ReferenceError`, logged `wme-sdk-plus install failed` and every school-zone shortcut ended with "creation is unavailable".
- Restored `@require https://cdn.jsdelivr.net/gh/TheEditorX/wme-sdk-plus@0b212bca…/wme-sdk-plus.js` (pinned commit `0b212bcaddf3e7983b28b220d120e0dd687a74d1`).
- Corrected the `/* global */` comment to `initWmeSdkPlus` — the bundle exports that function, not a `wmeSdkPlus` object.

### Notes
- A native replacement was investigated and ruled out: `require('Waze/Action/AddPermanentHazard')` and `Waze/Model/PermanentHazard` are **not** addressable module ids, `require.s.contexts._.defined` is empty (registry not enumerable), and `W.model.permanentHazards` exposes only `getObjectById`, so the two constructors `addSchoolZone` needs cannot be obtained without sdk-plus's draw-menu capture. The only remaining alternative is hand-porting sdk-plus's React-fiber/OpenLayers geometry injection, i.e. owning more of the fragile internals than the dependency itself.

---

## [2026.11.01.004] - 2026-11-01

### Fixed
- School zone creation failed with `School zone creation is unavailable: wme-sdk-plus (addSchoolZone) did not load`. Cause: sdk-plus's `DataModel.PermanentHazards` hook installs by **driving WME's draw menu** — it clicks `#drawer wz-menu > wz-menu-sub-menu:nth-child(3) > wz-menu-item:nth-of-type(2)`, adds a throwaway hazard and captures the `PermanentHazard`/`AddPermanentHazard` constructors. Running at startup (right after `wme-initialized`) the drawer is not rendered yet, so the hook threw `Unable to find school zone drawing menu item` and `addSchoolZone` was never added.
- sdk-plus is now installed lazily on first school-zone use via `_ensureSdkPlus()`: it waits up to ~6 s for the draw-menu item, requests only the two hooks needed (`Events`, `DataModel.PermanentHazards`), probes `addSchoolZone`, and only then falls back to a dedicated synchronous SDK instance. Repeated failures log the exact selector so a WME DOM change is easy to spot.

---

## [2026.11.01.003] - 2026-11-01

### Fixed
- School zone creation still reported `addSchoolZone did not load`. `initWmeSdkPlus()` installs every hook by default, and a single failing hook (they patch WME internals — `Editing.Transactions`, `Editing.CustomActions`, `DataModel.MapComments`, `DataModel.BigJunctions`, `Middlewares`) aborts the install before `DataModel.PermanentHazards` — the one that defines `addSchoolZone` — is added. The script now requests only the two hooks it needs (`Events`, `DataModel.PermanentHazards`), probes the result, and only falls back to a dedicated synchronous SDK instance if the async SDK does not expose the method.
- The init log now states which instance the hooks landed on, or that installation failed and why.

---

## [2026.11.01.002] - 2026-11-01

### Fixed
- School zone creation failed with `wmeSDK.DataModel.PermanentHazards.addSchoolZone is not a function`. `wme-sdk-plus` is synchronous code and installs its hooks by assigning methods onto the SDK module objects (`DataModel.PermanentHazards.addSchoolZone`, …); in async mode those modules are lazy Proxies, so the assignment was never readable and the method stayed undefined. sdk-plus now gets its own **synchronous** SDK instance (scriptId `wme-poi-sdkplus`), and only the school-zone calls use it (`_getAddSchoolZoneFn()`), while everything else keeps using the async SDK.
- An explicit, readable error is thrown when sdk-plus is unavailable instead of a `TypeError`, and the init logs whether `addSchoolZone` was installed.

---

## [2026.11.01.001] - 2026-11-01

### Fixed
- Hazard shortcuts did nothing and logged nothing. `_buildHazardCallback()` wrapped the new async body in `safeAsync(...)` but never invoked the returned wrapper, so the whole callback (layer enable + toast + hazard button click / school-zone drawing) was created and immediately discarded. The wrapper is now called, restoring every hazard shortcut.

---

## [2026.10.31.002] - 2026-10-31

### ⚡ Hazard Layers via SDK (Beta)

#### Changed
- Hazard shortcuts now switch the Permanent Hazards layer on with `LayerSwitcher.setWMELayerVisibility({ layerName: 'permanentHazards', isVisible: true })` instead of clicking the layer-switcher group toggle. SDK v2.377 made that call also turn on the parent group, and made `getWMELayerVisibility` report real on-map visibility rather than the checkbox state, so the DOM attribute read is gone.
- The individual hazard layer (school zone, sharp curves, …) is still toggled through its layer-switcher checkbox, because `WmeLayerName` only exposes the group, not the hazard subtypes. The fixed 300 ms wait became a ≤1 s poll on the checkbox state.
- `ensureHazardLayersEnabled()` and `enableSpecificHazardLayer()` are now `async` and return a Promise, and `_buildHazardCallback()` awaits them instead of nesting callbacks. Worst-case wait before the hazard button is pressed drops from ~800 ms of stacked timeouts to one SDK round-trip.
- Removed the now-unused `UI_ELEMENT_WAIT_DELAY` constant.

---

## [2026.10.31.001] - 2026-10-31

### ⚡ WME SDK Async Mode (Beta)

#### Changed
- The Beta userscript now initializes the SDK with `getWmeSdk({ mode: 'async', ... })`. In async mode every SDK module method (all `DataModel` modules, `Editing`, `Map`, `State`, `Shortcuts`, `Sidebar`, `Settings`, `LayerSwitcher`) returns a Promise; only `Events` and `Errors` stay synchronous.
- All SDK reads and writes in the script are now awaited, and the functions that contain them were converted to `async`. Sequencing (create venue → select → lock, delete shortcut → create shortcut, apply selection → wait for panel) is preserved by awaiting in order.
- `wme-sdk-plus` is initialized after WME reports `wme-initialized`, because its internal `State.isInitialized()` check is synchronous and would never wait in async mode. Hook-install failures fall back to the plain SDK with a console warning.
- Venue category names and the maximum assignable lock rank are fetched once during init and cached, so the synchronous sidebar HTML builders keep working.
- Async callbacks invoked outside the await-chain (event bus handlers, `setTimeout`, debounced injections, interval polling) are routed through a new `safeAsync()` helper so rejections are logged instead of becoming unhandled promise rejections.
- Google Link Enhancer construction/enable/disable and the Google Link Enhancer toggle are guarded; failures log a warning without aborting script init.

#### Fixed
- Brand buttons and the Services panel now inject in the beta WME build. Beta replaces the `.categories-control` class with a CSS-module hash (`categoriesControl--N8mjK`) and drops the `.more-info-section.services-section` / `.service-types-control` wrappers, so the injectors no longer found an anchor. A new `_findCategoriesAnchor()` resolver tries `.categories-control`, then `[data-testid="venue-category-multiselect"]`, then a structural scan for the `form-group` that owns a `wz-multi-select` (excluding the `.wz-multiselect` payment wrapper). Both injectors use it, so the panels render across builds.
- The charging-station cost dropdown is now resolved by `data-testid="charging-station-cost-type"` first, with `label="Cost"` (beta) and `label^="Price"` (production) as fallbacks, so the cost type is set in both builds.

---

## [2026.10.29.001] - 2026-10-29

### ✨ Map Comment Area Shortcuts

#### Added
- **Create Map Comment Area** keyboard shortcut — draws a polygon on the map and creates an area map comment from it (`DataModel.MapComments.addComment`).
- **Create Map Comment Area using Drawline** keyboard shortcut — draws a line and creates a corridor-shaped map comment area by buffering the line.
- **Map Comment → Line width** setting in the POI Shortcuts sidebar tab (1–200 m, default 10 m), persisted in localStorage.
- **Map Comment → Lock** dropdown, mirroring the POI slot lock list; the chosen lock level is passed to `addComment({ lockRank })` and options stop at the editor's own rank.
- Newly created comments are selected automatically so WME opens the comment editor; the change is left unsaved for review.

---

## [2026.09.10.001] - 2026-09-10

### ✨ Gemini Translation (Beta)

#### Added
- **Gemini as an alternative translation engine** for POI names, alongside Google Translate.
  - Provider dropdown in the POI Shortcuts sidebar (Google / Gemini).
  - Automatic fallback to the other engine when the primary fails or returns no usable result.
  - Gemini API key stored in Tampermonkey sandboxed storage (`GM_setValue`/`GM_getValue`), not localStorage.
  - Uses Gemini 3.5 Flash-Lite via the REST `generateContent` endpoint with a brand-preserving translation prompt.

#### Changed
- Live translation suggestion now waits for you to finish typing (idle debounce ~1.2s) before sending a request, preventing mid-typing API calls.
- Added a stale-response guard so out-of-order results never overwrite the current text.

---

## [2025.12.17.01] - 2025-12-17

### 🐛 Bug Fixes

#### Fixed
- Added try-catch blocks around WazeWrap alert calls to prevent script crashes when WazeWrap encounters errors (e.g., `wazedevtoastr is not defined`).
- Improved error logging for alert failures.

---

## [2025.12.07.01] - 2025-12-07

### 🔧 Maintenance Release

#### Changed
- Documentation updates and improvements
- Code cleanup and optimization

#### Fixed
- Minor bug fixes and stability improvements
- Performance optimizations

---

## [2025.11.23.02] - 2025-11-23

### 🚗 Charging Station Automation - Major Feature Release

#### Added
- **Automatic Network Selection**
  - Automatically selects charging station network from WME dropdown when clicking brand buttons
  - Supports: BYD, CG Motors, Tata Motors, Hyundai Motors, Nepal Electricity Authority (NEA), ElectriVa Nepal, Maw Vriddhi
  - Uses shadow DOM traversal to navigate WME's web component architecture
  - Implements retry logic with up to 10 attempts and 200ms delays
  - Opens dropdown first and waits 300ms for dynamic menu item loading

- **Automatic Cost Type Setting**
  - Automatically sets cost type to "Paid" (FEE) for branded charging stations
  - Sets cost type to "Unspecified" (COST_TYPE_UNSPECIFIED) for generic charging stations
  - Accesses wz-select shadow DOM to click and select cost options
  - Logs human-readable labels (Free/Paid/Unspecified) for debugging

- **Automatic Payment Methods Configuration**
  - Auto-populates payment methods based on charging station brand
  - Supported methods: App, Online payment, Debit card, Credit card, Membership card, Other, Plug-in autocharge
  - **Smart Cleanup**: Removes all existing payment methods before adding new ones
  - Prevents accumulation of non-applicable payment methods when switching brands
  - Sequential addition with 400ms delays between each method to prevent conflicts
  - Click-based removal using shadow DOM `.remove-icon` elements

#### Configuration Updates
- Added `networkName` field to all charging station configurations
  - Maps button names to WME dropdown item-ids
  - `null` value for stations not in WME dropdown (MG Motors, Yatri, thee Go, OmodaJaencoo)
  - Empty string `''` for generic charging station (selects "Other")

- Added `costType` field to all charging station configurations
  - `'FEE'` for all branded charging stations
  - `'COST_TYPE_UNSPECIFIED'` for generic charging station

- Added `paymentMethods` array to all charging station configurations
  - Branded stations: `['ONLINE_PAYMENT', 'OTHER', 'DEBIT', 'APP']`
  - Generic station: `['ONLINE_PAYMENT', 'OTHER', 'DEBIT']` (no App)

#### Technical Implementation
- **New Functions**:
  - `selectChargingStationNetwork(networkName, retryCount, maxRetries)` - Shadow DOM network selection
  - `setChargingStationCostType(costType)` - Shadow DOM cost type selection
  - `setChargingStationPaymentMethods(paymentMethods)` - Shadow DOM payment method management
  - `removeAllExistingPaymentMethods()` - Cleanup function for payment method chips

- **Execution Timing** (staggered to prevent conflicts):
  - 0ms: Update venue via SDK (name, brand, aliases, website)
  - 200ms: Select network from dropdown (RETRY_INJECTION_DELAY * 2)
  - 400ms: Set cost type (RETRY_INJECTION_DELAY * 4)
  - 600ms: Set payment methods (RETRY_INJECTION_DELAY * 6)
  - 700ms: Update lock rank (RETRY_INJECTION_DELAY * 3 after cost type)

- **Shadow DOM Navigation**:
  - Network: `div → wz-autocomplete → shadowRoot → wz-text-input → shadowRoot → input`
  - Cost: `wz-select → shadowRoot → .select-box → wz-option`
  - Payment: `wz-autocomplete → shadowRoot → wz-text-input → wz-menu → wz-menu-item`
  - Payment Removal: `wz-card → wz-image-chip → shadowRoot → .remove-icon`

#### Supported Charging Stations (Nepal)
1. **BYD** - Network: BYD | Cost: Paid | Payment: App, Online, Debit, Other
2. **CG Motors** - Network: CG Motors | Cost: Paid | Payment: App, Online, Debit, Other
3. **MG Motors** - Network: N/A | Cost: Paid | Payment: App, Online, Debit, Other
4. **Tata Motors** - Network: Tata Motors | Cost: Paid | Payment: App, Online, Debit, Other
5. **Hyundai Motors** - Network: Hyundai Motors | Cost: Paid | Payment: App, Online, Debit, Other
6. **NEA (Nepal Electricity Authority)** - Network: NEA | Cost: Paid | Payment: App, Online, Debit, Other
7. **ElectriVa Nepal** - Network: ElectriVa Nepal | Cost: Paid | Payment: App, Online, Debit, Other | Hours: 24/7
8. **Yatri** - Network: N/A | Cost: Paid | Payment: App, Online, Debit, Other
9. **thee Go** - Network: N/A | Cost: Paid | Payment: App, Online, Debit, Other
10. **MAW Vriddhi** - Network: Maw Vriddhi | Cost: Paid | Payment: App, Online, Debit, Other
11. **OmodaJaencoo** - Network: N/A | Cost: Paid | Payment: App, Online, Debit, Other
12. **Generic Charging Station** - Network: Other | Cost: Unspecified | Payment: Online, Debit, Other

#### Enhanced Logging
- `[Network Selection]` - Network dropdown operations and retry attempts
- `[Cost Type]` - Cost type selection with human-readable labels
- `[Payment Methods]` - Payment method addition/removal with progress tracking
- `[Charging Station]` - Summary logs for network, cost, and payment method results

### Changed
- Updated `handleChargingStationButtonClick()` to integrate network, cost, and payment method automation
- Improved charging station button injection timing and reliability

### Fixed
- Payment methods now properly cleared when switching between different charging station brands
- Network dropdown now opens first before attempting item selection (fixes dynamic loading issue)
- Shadow DOM traversal handles nested web components correctly

---

## [Previous Versions]

### Features Already Present
- Gas station brand buttons for Nepal (NOC) and Pakistan (15+ brands)
- Charging station brand buttons for Nepal (12 charging networks)
- Swap names button for venues (swaps primary name with first alias)
- Convert OTHER venues to Residential (copies name to house number)
- Auto-open edit address for residential venues (configurable)
- Google Link Enhancer integration
- 10 customizable POI shortcuts with category, lock, and geometry settings
- Legacy keyboard shortcuts for POI creation (Ctrl+1 through Ctrl+0)
- Permanent hazard shortcuts (Toll Booth, Level Crossing, School Zone, Sharp Curves, Complex Junctions, Multiple Lanes Merging)
- UI persistence for POI shortcut configurations
- Custom sidebar tab for script settings
- Alias management with mutation observers
- Script update notifications
- WazeWrap integration for alerts and UI

---

## Development Notes

### Shadow DOM Architecture
WME uses nested shadow DOM web components that require multi-level traversal:
- Shadow roots must be accessed sequentially (cannot jump directly to deeply nested elements)
- Menu items in `wz-autocomplete` are light DOM children (not in shadow root)
- `wz-menu-item` elements use `item-id` attribute for identification
- `wz-option` elements use `value` attribute for identification
- Removal icons are inside `wz-image-chip` shadow roots

### Timing Considerations
- Menu items in dropdowns load dynamically (must open dropdown first)
- Sequential operations need delays to prevent conflicts
- Payment method removal requires 100ms between chip removals
- Payment method addition requires 400ms between selections

### Testing Checklist
- ✅ Click charging station button and verify network auto-selection
- ✅ Verify cost type auto-selection (Paid/Unspecified)
- ✅ Verify payment methods auto-population
- ✅ Switch between different brands and verify payment methods are replaced
- ✅ Check console logs for detailed operation tracking
- ✅ Verify lock rank update after all UI operations complete
