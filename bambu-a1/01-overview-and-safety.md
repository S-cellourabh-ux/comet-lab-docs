# 01. Purpose, Scope & Safety Rules

## Purpose and Scope

The **Centre of Excellence for MSME Enablement of Technology (COMET) Laboratory**, established in collaboration with the National Institute for Micro, Small and Medium Enterprises (**ni-msme**) and the **Indian Institute of Technology (IIT) Hyderabad**, provides access to design-focused technologies to support rapid prototyping.

This guide is designed for learners, students, researchers, and MSME trainees who may not have prior 3D-printing experience. It covers safe, reproducible operation of the **Bambu Lab A1 3D Printer** using **Bambu Studio**, in both:
* **Standalone configuration** (External Spool), and
* **Multi-material configuration** (Automatic Material System — AMS Lite).

---

## Authorization & Supervision

| Item | Lab Requirement |
| :--- | :--- |
| **Who may operate** | Learners, students, MSME trainees, and authorized users who have completed the required lab orientation. |
| **Required training** | Basic orientation on Bambu Lab A1 operation, safety precautions, material handling, and Bambu Studio workflow. |
| **Supervision** | No continuous supervision is required after completing orientation. Users may operate independently in accordance with this SOP. |
| **Restrictions** | Users must **not** attempt unauthorized repairs, electrical work, or advanced maintenance. |

---

## Hazards and Safety Rules

Operating the Bambu Lab A1 involves **thermal, mechanical, electrical, and emission hazards**. Strict adherence to safety protocols is required.

<div class="callout callout-danger">
  <div class="callout-title">&#9888; DANGER — Heatbed Cable Check (2024 Recall of Early Units)</div>
  <div class="callout-body">
    <p>In 2024, the U.S. Consumer Product Safety Commission and Bambu Lab issued a recall for early Bambu Lab A1 printers (sold before 30 January 2024; the sixth digit of the serial number on the rear QR sticker is <code>"A"</code>). On those units, a bent or damaged heatbed cable could short-circuit and cause an electric shock or fire hazard. Printers supplied after the recall use a revised, reinforced heatbed cable with a protective sleeve.</p>
    <ul>
      <li><strong>Pre-Operation Check:</strong> Visually inspect the thick cable at the back of the heatbed before every use. Ensure it is not pinched, sharply bent, damaged, or obstructed by walls or objects.</li>
      <li><strong>Stop Immediately:</strong> Do not operate the machine if the cable appears damaged; stop and report the issue to authorized lab staff immediately.</li>
    </ul>
  </div>
</div>

<!-- TODO: Replace with your real phone photo of the rear sleeved cable -->
<!-- ![Rear heatbed cable inspection](../images/bambu-a1/safety-heatbed-cable.png) -->

### Core Operational Hazards

| Hazard | Requirement |
| :--- | :--- |
| **Hot Surfaces** | The nozzle and heated bed become very hot during operation. Allow them to cool to a safe temperature before touching them. |
| **Moving Parts** | Do not reach into the machine while it is operating to avoid pinch points. |
| **Emissions & Ventilation** | Heating 3D printing filaments produces ultrafine particles and volatile organic compounds. Operate only in a space with adequate ventilation according to facility rules. |
| **Camera Monitoring** | The integrated camera is a visual monitoring aid only. It does **not** replace the user's responsibility to observe the printer and respond to print failures or safety issues. |

<div class="callout callout-prohibited">
  <div class="callout-title">&#8856; BEWARE — DO NOT</div>
  <div class="callout-body">
    <ul>
      <li>Do <strong>not</strong> touch the nozzle or heated bed during or immediately after printing.</li>
      <li>Do <strong>not</strong> reach your hands into the machine while it is operating.</li>
      <li>Do <strong>not</strong> operate the printer if the heatbed cable is damaged, sharply bent, pinched, or otherwise compromised.</li>
      <li>Do <strong>not</strong> rely on the camera to replace direct observation of the printer or response to safety conditions.</li>
      <li>Do <strong>not</strong> force or yank filament into or out of the extruder. Use the touchscreen's <code>Load</code>/<code>Unload</code> procedure and follow the on-screen instructions.</li>
      <li>Do <strong>not</strong> change settings on the touchscreen (see Section 02).</li>
      <li>Do <strong>not</strong> attempt unauthorized electrical, mechanical, or firmware-related repairs.</li>
    </ul>
  </div>
</div>
