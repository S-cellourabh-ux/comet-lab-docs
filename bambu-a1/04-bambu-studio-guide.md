# 04. Bambu Studio Walkthrough

This page covers the core workflow from opening your 3D model (`.STL` or `.3MF`) to sending a verified print file to the Bambu Lab A1.

```text
Model (.STL/.3MF) → Bambu Studio → Select A1 & Plate → Select Material → Orient & Configure → Slice & Inspect → Send / SD Card → Print
```

<div class="callout callout-notice">
  <div class="callout-title">&#8505; NOTICE — Network & Transfer</div>
  <div class="callout-body">
    The Bambu Lab A1 connects to <strong>2.4 GHz Wi-Fi networks only</strong>. Depending on COMET Lab network policy, either send the sliced file over the local network or export it to a <strong>Micro SD card</strong> and insert it into the printer.
  </div>
</div>

---

## Step-by-Step Slicer Workflow

### Step 1: Open Bambu Studio & Select the Machine
1. Open **Bambu Studio** on the lab workstation.
2. In the top-left **Printer** dropdown, select **`Bambu Lab A1 0.4 nozzle`** (verify the nozzle size matches what is installed on the lab machine).
3. Under **Plate Type**, confirm **`Bambu Textured PEI Plate`** is selected.

### Step 2: Import and Orient Your Model
1. Drag your `.STL` or `.3MF` file onto the build plate (or click **File → Import**).
2. Click your model to activate the top toolbar tools:
   * **Move / Arrange:** Center the part and leave space between multiple parts so edges never overlap.
   * **Lay on Face (`F`):** Click the flattest surface of your model so it sits flush on the build plate—this minimizes overhangs and maximizes bed adhesion.
   * **Scale / Rotate:** Adjust size or orientation to reduce wasted support material and improve strength along load paths.

### Step 3: Select Filament & AMS Slots
1. In the left **Filament** section, select the exact material loaded on the printer (e.g., `Generic PLA`, `Bambu PLA Basic`, `Generic PETG`).
2. If using the **AMS Lite**, assign the matching color/slot (`1`–`4`) to your model parts.

![Sample Bambu Studio Annotated Screenshot Placeholder](../images/bambu-a1/placeholder-slicer-screenshot.svg)
<p class="img-caption">Figure 4.1: Placeholder graphic — replace <code>images/bambu-a1/placeholder-slicer-screenshot.svg</code> with your own Bambu Studio screenshot (with numbered callouts 1, 2, 3).</p>

### Step 4: Slice and Inspect the Preview (Do Not Skip!)
1. Click **`Slice Plate`** in the top-right corner.
2. Bambu Studio switches to the **Preview** tab. Check three things before printing:
   * **Color Scheme → `Line Type`:** Inspect outer walls, infill, supports, and brim.
   * **Right Vertical Layer Slider:** Drag down to Layer 1 to verify the bottom of your part is flat and firmly on the bed (no floating corners).
   * **Summary Box:** Confirm total print time and filament weight (grams) look reasonable.

### Step 5: Send to Printer or Save to Micro SD
1. Click **`Print Plate`** (for LAN/Wi-Fi) or click the dropdown arrow next to it to **Export plate sliced file** to the Micro SD card.
2. Always **Safely Eject** the Micro SD card from Windows before removing it.

---

> **Next:** Go to **[05. Infill, Supports & Slicer Settings](/bambu-a1/05-infill-supports-and-settings.md)** for a detailed breakdown of every Bambu Studio tab (Quality, Strength, Speed, Support, and Others).
