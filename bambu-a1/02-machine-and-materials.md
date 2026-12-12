# 02. Machine Parts, Controls & Approved Materials

## Equipment & Key Specifications

* **Required equipment:** Bambu Lab A1 3D Printer, AMS Lite (where applicable), Textured PEI Build Plate.
* **Required software:** Bambu Studio (Windows, macOS).
* **Required consumables:** Approved filament, standard dish detergent for plate cleaning.

| Item | Specification |
| :--- | :--- |
| **Build volume** | 256 × 256 × 256 mm |
| **Electrical input** | 100–240 VAC, 50/60 Hz |
| **Maximum power** | 1300 W at 220 V; 350 W at 110 V |
| **Display** | 3.5 inch, 320 × 240 IPS touchscreen |
| **Connectivity** | Wi-Fi (2.4 GHz networks only), Bambu-Bus |
| **Storage** | Micro SD card |
| **Control interfaces** | Touchscreen, app, PC application |
| **Slicer** | Bambu Studio (Windows, macOS) |

---

## Core Concepts & Hardware Identification

* **From digital model to printed part:** Bambu Studio slices your 3D model into horizontal layers and generates toolpaths that the printer deposits layer by layer.
* **Motion system:** The A1 uses an automated Cartesian system:
  * **X-axis:** Printhead moves left and right.
  * **Y-axis:** Heatbed moves forward and back.
  * **Z-axis:** Printhead gantry moves up and down.
* **Hotend and nozzle:** Integrated hotend (nozzle) module inside the toolhead alongside the extruder and part cooling fan.
* **AMS Lite:** Holds and automatically feeds up to **four** filament spools.

<div class="callout callout-caution">
  <div class="callout-title">&#9888; CAUTION — Toolhead & Hotend For Identification Only</div>
  <div class="callout-body">
    The hotend and extruder become very hot and must <strong>not</strong> be touched or disassembled by users.
  </div>
</div>

---

## Touchscreen Allow-List

<div class="callout callout-notice">
  <div class="callout-title">&#8505; NOTICE — Permitted Touchscreen Menus</div>
  <div class="callout-body">
    <p><strong>Use ONLY:</strong> <code>Print Files</code>, <code>Filament</code> (Load / Unload, material and color selection), and <code>Stop</code>.</p>
    <p><strong>DO NOT CHANGE</strong> any other setting. This includes the <code>Setting</code> menu, the <code>Control</code> screen (nozzle/bed temperature, print speed, fan, light), and the <code>Speed</code> menu (Silent, Sport, Ludicrous).</p>
  </div>
</div>

<!-- TODO: Add real photo of your A1 touchscreen home screen -->
<!-- ![Touchscreen Home Screen](../images/bambu-a1/touchscreen-home.png) -->

---

## Material Compatibility Table

<div class="callout callout-prohibited">
  <div class="callout-title">&#8856; DO NOT USE UNAPPROVED MATERIALS</div>
  <div class="callout-body">
    Only materials listed as suitable in the table below may be used on the Bambu Lab A1.
  </div>
</div>

| Material Type | A1 Print Suitability | AMS Lite Feeding | Loading Method | Important Restrictions |
| :--- | :--- | :--- | :--- | :--- |
| **PLA (Standard)** | <span class="badge badge-ok">Ideal</span> | <span class="badge badge-ok">Compatible</span> | AMS Lite or External Spool | Good general-purpose material; follow the approved material/nozzle profile. |
| **PETG** | <span class="badge badge-ok">Compatible</span> | <span class="badge badge-ok">Compatible</span> | AMS Lite or External Spool | Prints on open-frame A1; manufacturer prefers enclosed printer for best layer strength. Use approved profile. |
| **TPU (Flexible)** | <span class="badge badge-ok">Compatible</span> | <span class="badge badge-no">Not compatible</span> | **External Spool** | Too soft for AMS Lite feeding path; use approved external-spool procedure. Dry before use. |
| **PLA-CF / PETG-CF** | <span class="badge badge-warn">Hardened steel nozzle only</span> | <span class="badge badge-warn">Bambu PLA-CF only</span> | **External Spool** | Abrasive; hardened steel nozzle required (not stainless steel or brass). PETG-CF and third-party CF brands not supported in AMS Lite. |
| **ABS, ASA, PC, PA** | <span class="badge badge-no">Not recommended</span> | Mechanically compatible | **Do not use** unless specifically approved | Open-frame conditions unsuitable for routine use; enclosed printer recommended. |
| **PVA / BVOH** | <span class="badge badge-warn">Only when dry</span> | <span class="badge badge-warn">Only when dry</span> | External Spool (AMS Lite only if dry) | Highly moisture sensitive; wet filament is not supported. Dry and store per manufacturer instructions. |
| **PLA Glow** | <span class="badge badge-warn">Hardened nozzle rec.</span> | <span class="badge badge-no">Not recommended</span> | **External Spool** | Abrasive; hardened steel nozzle recommended for long-term printing. |
| **PLA Wood** | <span class="badge badge-warn">No 0.2 mm nozzle</span> | <span class="badge badge-no">May break in AMS</span> | **External Spool** | Can be brittle and snap in AMS Lite path. Do not use a 0.2 mm nozzle. |
