# MGS Sim

**MGS Sim** is a free microgrid and power system simulator that runs entirely in the browser. You draw a single-line diagram, or import it from an Excel template, and run the load flow, short-circuit and 24-hour hybrid dispatch studies. Nothing is installed and no data leaves the browser.

It is built for screening and teaching on off-grid and missionary electrification work: diesel–solar–BESS hybrid microgrids and small 13.8 kV distribution systems.

> **Live app:** `https://<your-username>.github.io/<repo-name>/` (after you enable GitHub Pages, see below)

---

## Features

| Area | What it does |
|---|---|
| **Single-line diagram** | Buses, lines, 2-winding transformers, utility source, diesel generators, solar PV, BESS, loads and capacitors. Drag to arrange. Breakers can be opened (in-service toggle). Includes ACSR conductor presets. |
| **Load flow** | Full AC Newton-Raphson in polar form, per unit. Generators in PV mode switch to PQ at their Q limits. Lines use the π model. Transformers use %Z and X/R with an off-nominal tap. Shows animated power-flow direction on the diagram. |
| **Study criteria** | Bus voltage limit (±5% by default), total voltage drop from the source (5%), maximum generator loading, and genset minimum loading (wet-stacking check). |
| **Short circuit** | Three-phase bolted fault at every bus using the Zbus method, IEC 60909-based. c = 1.10 above 1 kV and 1.05 at or below 1 kV. Reports Ik″, ip, Sk″ and X/R. |
| **Hour by hour (24 h)** | Runs a load flow every 15 minutes with daily load and solar profiles. The BESS has Auto EMS with SOC tracking, PV curtailment and genset minimum loading. Shows renewable share, diesel energy, fuel used and saved, and curtailment avoided. Has a playback dashboard. |
| **Study report** | One click runs all studies and gives a verdict, key results, short-circuit table and 24-hour totals. |
| **Excel** | Blank template to fill in. Import builds the diagram, with automatic layout and an import report. Export writes the project plus all results, including the 15-minute day log. |
| **Other exports** | Project JSON, diagram SVG and results CSV. Projects are also kept in the browser. |
| **Offline / install** | Works offline after the first visit (service worker) and can be installed as an app from the browser menu. |

## Quick start

1. Open the app and choose **Open example → Phased hybrid microgrid, Phase 1 (DG + PV + BESS)**, or the island hybrid microgrid.
2. Press **▶▶ Run all studies** and read the **Study report** tab.
3. Click any bus, line or device to edit its data in the right panel. Press **Run all studies** again.
4. Press **◷ Live 24 h** to watch the day play out hour by hour.

### Using the Excel template

1. Open **Excel · Import / Export → ⬇ Blank template**, or use `mgs-sim-template.xlsx`.
2. Fill in the sheets: **Settings, Buses, Lines, Transformers, Utility, Generators, Solar PV, BESS, Loads, Capacitors.**
   - Devices and branches refer to buses **by name**.
   - Powers are in **kW / kvar / kVA / kWh**. The utility fault level is in MVA.
   - *In service* is Y or N. Bus X/Y positions are optional; blank ones are laid out automatically.
3. Use **⬆ Import filled template**. The app builds the diagram, runs all studies and lists any import notes under **Alerts**.
4. Use **⬇ Export project + results** to get an editable workbook with every result sheet. Sheets named `Results – …` are ignored when you import again.

Examples (in the repository root):
- `example-phased-hybrid-microgrid-phase1.xlsx`: phased hybrid microgrid, Phase 1 (3 × 250 kW DG, 1.25 MWp PV, 1.25 MW / 2.5 MWh BESS, 2 × 1 MVA transformers, RMUs). Phase 2 rows are included with *In service* = N. Assumed values are highlighted in yellow and listed on the *Assumptions* sheet.
- `example-island-hybrid-microgrid.xlsx`: a 13.8 kV island microgrid with DG, BESS, PV and two load centres.

## Deploy on GitHub Pages

1. Create a new repository, for example `mgs-sim`, and upload **all files in this folder**, keeping the folder structure. `index.html` must be at the repository root.
2. Go to **Settings → Pages**. Under *Build and deployment*, choose **Deploy from a branch**, select your branch (for example `main` or `mgspsimulator`) and `/ (root)`, then **Save**.
3. After a minute the app is live at `https://<your-username>.github.io/mgs-sim/`.

To update the app, replace `index.html` and commit. Returning visitors get the new version the next time they open it online (`sw.js` uses network-first). If you change cached files heavily, increase `CACHE` in `sw.js`, for example `mgs-sim-v2`.

You can also test it locally with any static server, for example `python3 -m http.server`, then open `http://localhost:8000`. Opening `index.html` as a file works, but offline mode needs http(s).

## Files

All files sit in the repository root:

```
index.html                    the whole app (HTML, CSS, JS in one file)
sw.js                         service worker (offline support)
manifest.webmanifest          install-as-app metadata
mgsp-64/96/192/512.png        MGSP logo: header, tab and app icons
xlsx.full.min.js              SheetJS Community Edition 0.18.5 (Excel read/write)
LICENSE-SheetJS.txt           SheetJS licence (Apache-2.0)
mgs-sim-template.xlsx         blank Excel template
example-*.xlsx                example projects
.nojekyll                     serve files as-is on GitHub Pages
```

## Method and limitations

- **Balanced three-phase, positive sequence only.** There is no unbalanced, harmonic, transient-stability, protection-coordination or arc-flash analysis yet.
- **Loads** are constant power. **Capacitors** are constant impedance. **PV and BESS** are grid-following P/Q injections, with fault contribution of about 1.2 × rated current.
- **24-hour dispatch** uses generic daily load and solar shapes. All in-service swing gensets stay online, so there is no unit commitment or diesel-off mode yet, and curtailment can be overstated for multi-genset plants.
- **Fuel** uses a fixed specific fuel consumption (0.28 L/kWh by default, editable).
- **Default data when none is available:** XLPE 90 °C cables, total VD 5%, bus ±5%, typical genset and transformer impedances (see the *Study inputs* tab).

**Disclaimer.** MGS Sim is an engineering aid for screening, planning discussions and training. It is not a certified replacement for commercial power system software. Verify designs for construction, protection settings and technical evaluations with validated tools and data.

## Credits and licence

- Excel support: [SheetJS Community Edition](https://sheetjs.com) (Apache-2.0), bundled in `vendor/`.
- Fonts: Inter and Inter Tight via Google Fonts. The app falls back to system fonts offline.
- Add a `LICENSE` file for MGS Sim itself before you publish the repository, choosing the licence you want (for example MIT or Apache-2.0).
