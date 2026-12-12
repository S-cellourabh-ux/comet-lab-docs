# 06. Loading Filament & Running Your Print

<div class="callout callout-notice">
  <div class="callout-title">&#8505; Reminder — Touchscreen Allow-List</div>
  <div class="callout-body">
    Use the touchscreen <strong>only</strong> for <code>Print Files</code>, <code>Filament</code> (Load / Unload, material and color selection), and <code>Stop</code>. Do not change any other setting.
  </div>
</div>

---

## Workflow A: Using AMS Lite (Up to 4 Spools)

Use this workflow for **AMS-compatible filaments** (such as standard PLA and PETG; never TPU or abrasive/brittle filaments).

1. Place the filament spools onto the **AMS Lite rotary holders**.
2. Push the tip of the filament gently into the matching **numbered intake slot (1–4)** until the internal motor grabs and feeds it.
3. **Material identification:**
   * **Bambu Lab RFID spools:** The printer automatically detects material type and color.
   * **Third-party spools:** Open `Filament → AMS` on the touchscreen, select the slot, tap **`Edit`**, and manually set the material type and color.
4. From the touchscreen (`Print Files`) or Bambu Studio, select your file and start the print.
5. Confirm the **AMS slot mapping** matches your print file when prompted.

<!-- TODO: Add photo of AMS Lite spool orientation and touchscreen AMS tab -->

---

## Workflow B: Using the External Spool

Required for **TPU (flexible)**, **abrasive CF/Glow** (with hardened steel nozzle), **Wood PLA**, and single-spool non-AMS prints.

1. On the touchscreen, open `Filament`, select the currently loaded filament, and press **`Unload`** to remove it safely from the hotend. *(Never yank filament manually.)*
2. Mount the new spool on the **external spool holder** and guide the filament smoothly through the external PTFE tube toward the toolhead.
3. On the touchscreen (`Filament → External Spool`), press **`Load`** and follow the on-screen instructions until filament extrudes cleanly.
4. When starting the print, make sure the **External Spool** is selected rather than an AMS slot.

---

## Printing Phase & Mandatory First-Layer Check

1. **Automated Calibration:** Depending on print settings, the Bambu Lab A1 automatically runs bed leveling, vibration calibration, and flow-rate calibration before printing. **Do not touch the machine during this process.**
2. **Mandatory Check:** Remain nearby and **physically observe the entire first layer** until smooth extrusion and solid bed adhesion are confirmed.
3. **Camera Monitoring:** You may use the live camera as an additional aid, but never rely on it instead of direct observation and prompt response to failures.

<div class="callout callout-warning">
  <div class="callout-title">&#9888; WARNING — Stop Immediately If the First Layer Fails</div>
  <div class="callout-body">
    If the filament fails to stick, curls off the plate, or begins dragging in a blob around the nozzle, press <strong><code>Stop</code></strong> immediately on the touchscreen to prevent damage to the hotend.
  </div>
</div>

<!-- TODO: Add a 3-panel photo strip showing Good First Layer vs. Bad / Detached First Layer -->
