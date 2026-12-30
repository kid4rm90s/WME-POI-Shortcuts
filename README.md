# WME POI Shortcuts - Waze Map Editor Script

[![Script Status](https://img.shields.io/badge/Status-Active-brightgreen.svg)](https://github.com/kid4rm90s/WME-POI-Shortcuts)
[![Version](https://img.shields.io/badge/Version-2026.12.30.001-blue.svg)](WME-POI-Shortcuts.user.js)
[![License](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)

**Speed up and simplify editing POIs (Places), Residential Point Places (RPPs), Permanent Hazards, Map Comments, and Major Traffic Events in Waze Map Editor with customizable shortcuts, country-specific brand automation, translation tools, and UI enhancements.**

Compatible with both **production** (`www.waze.com/editor`) and **beta** (`beta.waze.com/editor`) WME builds using the WME SDK (async mode).

## Description

WME POI Shortcuts is a Tampermonkey/Greasemonkey userscript that adds a dedicated **POI Shortcuts** sidebar tab, 30 bindable WME keyboard shortcuts, and contextual in-editor panels for faster everyday mapping. All shortcuts start unassigned and are bound directly inside WME's native **Settings → Keyboard Shortcuts** menu.

**Key Highlights:**

* **10 Customizable POI Shortcuts:** Configure category, lock level, and geometry (Point/Area) in collapsible cards.
* **Permanent Hazards & Conversions:** Create 12 hazard types (auto-enabling required layers) and convert Speed Bumps → Raised Crossings or Multiple Lanes Merging → Lane Endings.
* **School Zone Automation:** Draw polygon or corridor school zones with auto-naming, configurable speed limit, and country-scoped schedule selection/auto-apply.
* **Residential (RPP) Workflow:** Add RPPs with an inline HN-pill-style input, snap navpoints to the nearest segment, inherit street names, convert `OTHER` venues to Residential, and auto-open address editing.
* **Map Comment & MTE Polygon Drawing:** Create area map comments (polygon or buffered drawline) and draw Major Traffic Event (MTE) impacted-area polygons from a line with custom width.
* **Country-Specific Station Automation:** One-click brand buttons for Nepal, India, and Pakistan gas stations, plus full EV charging station automation for Nepal.
* **Venue Editing Helpers:** Quick Services icon toggles, alias swap/promote buttons, POI name translation (Google Translate / Gemini across 16 locales), and integrated Google Link Enhancer (GLE) controls.

## Features

### POI Shortcuts (10 Slots)
* 10 collapsible shortcut cards in the **POI Shortcuts** sidebar tab.
* Supports WME venue categories (localized via the SDK), lock levels **1–5**, and geometry type (**Point** or **Area**).
* Creating a POI automatically selects the new venue and applies the configured lock rank.
* Persists configuration in `localStorage` (`wme-poi-shortcuts-config`).

### Permanent Hazard Shortcuts & Conversions
* **12 Hazard Shortcuts** that automatically enable the `permanentHazards` layer group and the matching subtype layer:
  * Toll Booth, Level Crossing, School Zone (polygon), School Zone (drawline corridor), Sharp Curves, Complex Junctions, Multiple Lanes Merging, Raised Pedestrian Crossing, Pedestrian Crossing, Narrow Bridge, Lane End (abrupt), and Shoulder End (abrupt).
  * Shortcut labels adapt to your editor's localized layer-switcher names.
* **In-Place Hazard Conversions** (available both as shortcuts and as injected **Convert to …** buttons inside the Permanent Hazard editor, with the bound key shown in the tooltip):
  * **Speed Bump → Raised Crossing**
  * **Multiple Lanes Merging → Lane Ending** (prompts a confirmation reminder to choose the **Left**/**Right** lane side and verify `FWD`/`REV` direction, since Lane Ending does not allow `BOTH`).
  * Uses a 3-tier replacement flow preserving geometry, segment, and direction.

### School Zone Automation
* Create school zones using either a polygon or a buffered drawline corridor (configurable width **1–200 m**, default **10 m**).
* Automatically names new school zones after the nearest school and applies the configured speed limit (**1–100 km/h**, default **20 km/h**).
* **Schedule Selection** in the sidebar's **School Zone** box:
  * Country schedule dropdown with refresh button (**↻**).
  * Editable **Schedule ID** GUID field.
  * **From Sel** button to copy the schedule ID from a currently selected scheduled school zone.
* Saved schedule choices are country-scoped, automatically applied shortly after creating a school zone, and can be re-applied anytime from the injected **POI Shortcuts — schedule** panel inside the School Zone editor.

### Residential Point Place (RPP) Tools
* **Add Residential Point Place (RPP) similar to HN Pill:** Ensures the Residential Places layer is visible, lets you click a map point, and shows a native-HN-style inline house number input right at the click location. Press **Enter** to create the RPP, or **Esc** / **×** to cancel.
* **Snap Selected Venue Navpoint to Nearest Segment:** Moves the navigation point of any selected venue or RPP to the nearest segment (including non-drivable segments).
* **Convert OTHER to Residential:** Validates that a selected `OTHER` venue has a primary name and no existing house number, copies the name into the house number, and triggers WME's residential conversion button.
* **Residential (RPP) Sidebar Settings:**
  * **Auto-lock:** `(default L1)` or `L1`–`L6` (clamped to the editor's rank).
  * **Snap to nearest segment** (default: enabled, includes non-drivable segments).
  * **Add nearest street name** (default: enabled, inherits from the snapped segment or its nearest named connected segment).
  * **Open edit address when RPP selected** (default: disabled, clicks the edit address icon and focuses the house number input).

### Map Comment Area Shortcuts
* **Create Map Comment Area:** Draw a polygon to create an area map comment.
* **Create Map Comment Area using Drawline:** Draw a line that is buffered into a corridor polygon map comment.
* Configure corridor **Line width** (**1–200 m**, default **10 m**) and **Lock** level (clamped to your editor rank) in the sidebar's **Map Comment** box.
* Newly created comments are selected automatically and left unsaved for review.

### Major Traffic Event (MTE) Polygon Draw-Line Helper
* Injects a **POI Shortcuts — Draw line** panel inside the Events editor directly below the **Enter coordinates** button.
* Set the corridor width (**5–100 m**, default **20 m** — also synced with the sidebar's **Major Traffic Event (MTE)** box) and click **Draw line on map** to draw a line, buffer it into a polygon, and populate the MTE polygon coordinates automatically.

### Country-Specific Station Brand Automation
When a gas station or charging station venue is selected in a supported country, one-click brand buttons appear below the Categories section. Configured lock rank is read from the matching POI shortcut slot (if configured). Existing primary names are preserved as aliases.

* **Gas Stations:**
  * **Nepal (1):** `NOC` 
  * **India (13):** `ADANI`, `BP`, `GO`, `GUJ`, `HP`, `IOC`, `INDRA`, `JIO`, `MNGL`, `NAYARA`, `ONGC`, `RELIANCE`, `SHELL`.
  * **Pakistan (16):** `ASKAR`, `ATTOCK`, `BE`, `BYCO`, `CALTEX`, `GO`, `HASCOL`, `LAGUARDIA`, `N3`, `PSO`, `PUMA`, `SHELL`, `TAJ`, `TOTAL`, `ZOOM`, `TARGET`.
* **EV Charging Stations — Nepal (14):**
  * `BYD`, `CG`, `MG`, `Tata`, `Hyundai`, `NEA`, `ElectriVa`, `Yatri`, `thee GO`, `MAW Vriddhi`, `OmodaJaecoo`, `GoStation`, `EV Park`, `Other`.

### Quick Venue Services Panel
Injects clickable service icon toggles above the venue Services/Categories section for one-click toggling:
* **General venues (13):** Valet Service, Drive-Thru, WiFi, Restrooms, Credit Cards, Reservations, Outside Seating, Air Conditioning, Parking for Customers, Deliveries, Take-Away, Curbside Pickup, Wheelchair Accessible.
* **Parking lots (12):** Airport Shuttle, Car Wash, Carpool Parking, Covered, Disability Parking, EV Charging Station, On-Site Attendant, Park & Ride, Reservations, Security, Valet, Valet Service.

### Swap Primary Name & Alias Buttons
* Adds a swap/promote button to each alias row in the venue editor.
* Swaps the primary name with the chosen alias, or promotes the alias to primary when the primary name is empty.

### POI Name Translation
* Optional **Translate** button and live idle-debounced suggestion in the venue editor that appends the translated name as an **alias** (preserving the current primary name).
* **16 Supported Locales:** Various Locales including Nepali. For adding locale support, contact script author.
* **Two Translation Engines:**
  * **Google Translate** (default, no key required).
  * **Google Gemini** (`gemini-3.5-flash-lite` via REST API; requires your own key from [Google AI Studio](https://aistudio.google.com/api-keys)).
* Optional **Fallback to other engine** toggle automatically tries the secondary engine if the primary fails.

### Google Link Enhancer (GLE) Integration
* Powered by the bundled [Google Link Enhancer (kid4rm90s fork)](https://greasyfork.org/scripts/523706/code/Google%20Link%20Enhancer%20%28kid4rm90s%20fork%29.js).
* Highlights permanently closed, temporarily closed, multi-linked, invalid, and too-far Google-linked places.
* Toggle via the **POI Shortcuts** sidebar checkbox, the **GLE-fork** Layers tab checkbox, or the **Toggle Google Link Enhancer** keyboard shortcut — all three stay in sync.
* Automatically coordinates with WME PIE: suppresses PIE's GLE toggle while this script's GLE is active and restores it when disabled.

## Keyboard Shortcuts

All 30 shortcuts are registered with WME's native shortcut manager and start unassigned (`null`). Bind your preferred keys in **WME Settings → Keyboard Shortcuts**.

| Category | Shortcut Description | Shortcut ID |
| --- | --- | --- |
| **POI Slots** | POI Shortcut 1 – 10 *(updates dynamically with chosen category)* | `WMEPOI_poi1` – `WMEPOI_poi10` |
| **Hazards** | Add Toll Booth | `WMEPOI_toll-booth` |
| **Hazards** | Add Level Crossing | `WMEPOI_level-crossing` |
| **Hazards** | Create School Zone | `WMEPOI_school-zone` |
| **Hazards** | Create School Zone using Drawline | `WMEPOI_school-zone-line` |
| **Hazards** | Create Sharp Curves | `WMEPOI_sharp-curves` |
| **Hazards** | Create Complex Junctions | `WMEPOI_complex-junctions` |
| **Hazards** | Create Multiple Lanes Merging | `WMEPOI_multiple-lanes-merging` |
| **Hazards** | Create Raised Pedestrian Crossing | `WMEPOI_raised-crosswalk` |
| **Hazards** | Create Pedestrian Crossing | `WMEPOI_highway-crosswalk` |
| **Hazards** | Create Narrow Bridge | `WMEPOI_narrow-bridge` |
| **Hazards** | Create Lane End (abrupt) | `WMEPOI_both-lanes-ending` |
| **Hazards** | Create Shoulder End (abrupt) | `WMEPOI_both-shoulders-ending` |
| **Map Comments** | Create Map Comment Area | `WMEPOI_mapcomment-area` |
| **Map Comments** | Create Map Comment Area using Drawline | `WMEPOI_mapcomment-area-line` |
| **RPP & Venues** | Add Residential Point Place (RPP) similar to HN Pill | `WMEPOI_add-rpp` |
| **RPP & Venues** | Snap Selected Venue Navpoint to Nearest Segment | `WMEPOI_snap-navpoint` |
| **RPP & Venues** | Convert OTHER to Residential (Copy Name to House Number) | `WMEPOI_convert-other-to-residential` |
| **Hazard Conversions** | Replace Speed Bump with Raised Crossing | `WMEPOI_speedbump-to-crosswalk` |
| **Hazard Conversions** | Replace Multiple Lanes Merging with Lane Ending | `WMEPOI_merge-to-lane-ending` |
| **GLE** | Toggle Google Link Enhancer | `WMEPOI_toggle-gle` |

## Sidebar Configuration

Open the **POI Shortcuts** tab in WME's Scripts sidebar to configure:

| Section | Setting | Default / Range |
| --- | --- | --- |
| **POI Cards (1–10)** | Category, Lock level, Geometry | `1`–`5`, `Area` / `Point` |
| **GLE** | Enable Google Link Enhancer | Off (synced with Layers tab) |
| **POI Translate** | Show Translate button, Target locale, Engine, Fallback, Gemini API Key | Off, `ne`, `google`, Fallback On |
| **Residential (RPP)** | Auto-lock, Snap to nearest segment, Add nearest street name, Open edit address when RPP selected | `(default L1)`–`L6`, On, On, Off |
| **School Zone** | Speed limit, Line width, Country Schedule dropdown / GUID / From Sel | `20 km/h` (`1–100`), `10 m` (`1–200`) |
| **Map Comment** | Line width, Lock | `10 m` (`1–200`), editor rank clamped |
| **Major Traffic Event (MTE)** | Line width | `20 m` (`5–100`) |

## Installation

You will need a userscript manager such as **Tampermonkey** (Chrome, Edge, Firefox, Safari) or **Greasemonkey** (Firefox).

1. **Install a Userscript Manager:**
   * **Chrome / Edge / Safari:** [Tampermonkey](https://www.tampermonkey.net/)
   * **Firefox:** [Tampermonkey](https://www.tampermonkey.net/) or [Greasemonkey](https://addons.mozilla.org/en-US/firefox/addon/greasemonkey/)

2. **Install WME POI Shortcuts:**
   * Visit the Greasy Fork page: [https://greasyfork.org/en/scripts/545278-wme-poi-shortcuts](https://greasyfork.org/en/scripts/545278-wme-poi-shortcuts)
   * Or install directly: [WME-POI-Shortcuts.user.js](https://update.greasyfork.org/scripts/545278/WME%20POI%20Shortcuts.user.js)
   * Click **Install** in your userscript manager prompt.

   *(Dependencies — Turf.js v7, WazeToastr, `wme-sdk-plus`, and Google Link Enhancer fork — are loaded automatically via `@require`.)*

3. **Verify Installation:**
   * Open [Waze Map Editor](https://www.waze.com/editor) (or beta WME).
   * Check that the **POI Shortcuts** tab appears in the Scripts sidebar.

## Quick Usage

1. **Configure POI slots & settings:** Open the **POI Shortcuts** sidebar tab, pick categories/lock/geometry for slots 1–10, and adjust RPP, School Zone, Map Comment, MTE, Translation, or GLE options.
2. **Bind keyboard shortcuts:** Open WME **Settings → Keyboard Shortcuts** and assign keys to any of the `WMEPOI` actions listed above.
3. **Add POIs / RPPs / Hazards / Map Comments:** Press your bound shortcut and click/draw on the map. Review unsaved changes before saving.
4. **Use in-editor helpers:** Select a venue to see brand buttons (supported countries), service icon toggles, alias swap buttons, and the optional Translate button. Select a Speed Bump, Multiple Lanes Merging, or School Zone hazard to see conversion/schedule panels, or open an MTE in the **Events** tab to use **Draw line on map**.

## Documentation & Feedback

* **Changelog:** [CHANGELOG.md](CHANGELOG.md)
* **Release Notes:** [RELEASE_NOTES.md](RELEASE_NOTES.md)
* **Feedback & Support:** [Greasy Fork Feedback](https://greasyfork.org/scripts/545278-wme-poi-shortcuts/feedback)
* **Source Code:** [GitHub Repository](https://github.com/kid4rm90s/WME-POI-Shortcuts)

## Contributing

Contributions are welcome! Feel free to:

* **Open an Issue** on GitHub to report bugs or suggest features (such as additional country brand presets).
* **Submit a Pull Request** with improvements or fixes.

## License

Released under the [**GNU GPLv3 License**](LICENSE). See the `LICENSE` file for details.

**Disclaimer:** This script is an unofficial, community-developed tool and is not endorsed or supported by Waze or Google. Use at your own risk and always review your edits before saving.

---

**Acknowledgements**
* Service icons referenced from [WME-Place-Harmonizer](https://greasyfork.org/en/scripts/28690-wme-place-harmonizer) by the WMEPH Development Group.
* Thanks to the Waze editing community and the authors of Turf.js, WazeToastr, `wme-sdk-plus`, and Google Link Enhancer.