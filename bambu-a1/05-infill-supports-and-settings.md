# 05. Bambu Studio Deep Dive: Quality, Infill, Supports & Settings

*This page is structured like the Slic3r Manual so you can expand each Bambu Studio tab in full detail with your own screenshots, lab presets, and visual examples.*

<div class="callout callout-caution">
  <div class="callout-title">&#9888; LAB RULE — Recommended vs. Advanced Settings</div>
  <div class="callout-body">
    Beginners should normally adjust only <strong>Layer Height</strong>, <strong>Wall Loops</strong>, <strong>Infill Density &amp; Pattern</strong>, <strong>Supports</strong>, and <strong>Brim/Adhesion</strong>. Check with lab staff before modifying advanced speeds, flow ratios, or custom G-code.
  </div>
</div>

---

## 1. Quality Tab (Layer Height & Surface Finish)

* **Layer Height (`mm`):** Controls vertical (Z-axis) resolution and print time.
  * `0.20 mm Standard` — Best default for most student prototypes (good balance of speed and smoothness).
  * `0.12 mm – 0.16 mm Fine` — Smoother curved surfaces and small text; takes noticeably longer.
  * `0.24 mm – 0.28 mm Draft` — Fast fit-checks and chunky functional blocks; visible layer lines.
* **Seam Position:** Where each layer starts and stops (`Aligned`, `Back`, `Nearest`, `Random`).

> *[Your Expansion Area: Add your Bambu Studio Quality tab screenshot and seam/ironing notes here.]*

---

## 2. Strength Tab (Walls, Top/Bottom Shells & Infill)

Strength in 3D printing comes mostly from **Wall Loops** (the outer perimeter shell), not just cranking up infill percentage.

| Part Category | Recommended Infill | Suggested Pattern | Wall Loops | Typical Use |
| :--- | :--- | :--- | :--- | :--- |
| **Quick Draft / Fit Check** | 10% – 15% | Gyroid or Grid | 2 | Visual models, rough dimensional checks |
| **Standard Prototype (Default)** | 15% – 20% | **Gyroid** | 2 – 3 | Enclosures, brackets, everyday lab parts |
| **Load-Bearing / Mechanical** | 25% – 40% | Gyroid / Cubic | 4 – 5 | Structural brackets, jigs, fixtures |

* **Why Gyroid is a great default:** Unlike `Grid`, Gyroid lines do not cross over themselves on the same layer, reducing nozzle scraping and giving balanced strength in all directions.
* **Top / Bottom Shell Layers:** Usually keep at 3–5 layers so infill does not "pillow" or show through the top surface.

> *[Your Expansion Area: Add screenshots of the Strength tab and your comparison of Bambu Studio infill patterns here.]*

---

## 3. Support Tab (Overhangs & Tree vs. Normal Supports)

Enable supports when your model has overhanging features steeper than roughly **45°** or floating horizontal bridges.

* **Normal (Auto):** Grid-like vertical pillars; best for flat horizontal overhangs.
* **Tree (Auto):** Organic branching trunks that curve around the model; usually easier to snap off and uses less filament on curved/complex parts.
* **On Build Plate Only:** Check this whenever possible so supports do not scar delicate finished surfaces of your model.

> *[Your Expansion Area: Add screenshots comparing Normal vs. Tree supports and Top Z-Distance settings here.]*

---

## 4. Others Tab (Brim, Skirt & Flush/Prime Tower)

* **Brim:** Adds a flat single-layer ring touching the bottom edge of your part to stop tall, narrow, or wide sharp-cornered parts from warping or detaching.
* **Skirt:** A detached loop printed around the part to prime nozzle pressure (usually optional on the A1 since it runs its own purge line).
* **Prime Tower:** Automatically used during multi-color AMS Lite prints to stabilize nozzle pressure after filament swaps.

> *[Your Expansion Area: Add screenshots of Brim Type (Outer/Inner/Mouse-ear) and Speed/Cooling tabs here.]*
