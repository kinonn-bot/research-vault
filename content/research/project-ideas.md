---
title: Project Ideas
tags:
  - research
  - project-ideas
---

# Project Ideas

This is the canonical hub for project ideas. Every discussion of a new project idea should start here: check this note first, then append the new idea to the list below so nothing gets lost between sessions.

## How to add an idea

**Before adding anything, dedupe-check (mandatory):**

1. Read this entire note — every entry under Ideas, plus the Related notes.
2. Judge similarity by substance, not wording: same core build, same purpose, or same components means the same idea, even if the name differs.
3. **If a similar idea exists:** do not create a duplicate. Update the existing entry instead — add the new detail, bump its date, and note the merge.
4. **Only if nothing similar exists:** append a new entry, newest first.
5. Also scan the Related notes when the candidate idea could already be covered there.

Append one entry per idea, newest first:

### [Idea name] — YYYY-MM-DD

- **What:** one-line description of the build.
- **Why:** what makes it worth doing (learning, usefulness, fun).
- **Core parts:** main hardware/software components.
- **Status:** idea / researching / picked up / parked / done.
- **Notes:** links to research, constraints, or open questions.

## Related notes

- [[mechanical-microcontroller-projects]] — catalog of mechanical + microcontroller build projects.
- [[esp32-3d-printed-camera-projects]] — ESP32 + 3D-printed camera projects.
- [[esp32-cam-oled-18650-viewfinder-camera]] — ESP32-CAM + OLED portable camera.

## Ideas

### Two-Wheel Self-Balancing Robot — 2026-12-30

- **What:** Two-wheeled mobile robot that stays upright on its own via closed-loop balance control (inverted-pendulum control).
- **Why:** Classic control-theory build — PID tuning, IMU sensor fusion, and motor control in one compact project.
- **Core parts:** 2× geared DC/stepper motors with encoders + motor drivers, IMU (MPU6050-class gyro/accelerometer), microcontroller (ESP32/Arduino-class), battery pack, 3D-printed chassis.
- **Status:** researching
- **Notes:** Dedupe-checked 2026-12-23 — no similar entry existed. Closest catalog item is the quadruped robot in [[mechanical-microcontroller-projects]] (IMU balance + gait control) — different build and purpose. Open questions: motor type (geared DC vs stepper), controller board, and whether wheel/encoder resolution is enough for stable PID tuning.
- **Update 2026-12-30 (merged — this research merges into the existing entry above, no duplicate):** ESP32 + 3D-printable design brief researched with a full bill of materials and AliExpress links. Three candidate approaches identified: **A — stepper, print-and-go (recommended first build):** FineBeer21 ESP32+NEMA17 chassis (3MF files verified in-repo: `motor_mount_base.3mf`, `main_electronics_deck.3mf`, `top_plate.3mf`, plus STEP assembly) with TMC2209 drivers substituted for the reference A4988s and real rubber tires Ø90 mm substituted for any printed/plain wheels; **B — DC motors with quadrature encoders (best sustained balance):** simonceglarz design wholesale (cascaded PID: angle inner loop + encoder velocity outer loop, LSM6DSOX IMU, OLED telemetry, WiFi live tuning, optional ESP-NOW joystick on a 2nd ESP32; 3 STL plates in repo); **C — minimal DC:** chahatesh design (Printables STLs confirmed, L298N → TB6612FNG substitution advised, cheapest/fastest first balance). Also reviewed: Léo (Rom1Mat, ESP32-S3 + NEMA17 + DRV8825, 500 Hz loop, phone web joystick, live tuning — most complete firmware, but **no STL/STEP files in the GitHub repo despite README claims**; Thingiverse listing exists, unverified) and SABR (ESP32 + NEMA17 + TMC2208 + custom KiCad PCB, STL mounts in repo; key lessons: tire grip on hard floors is make-or-break, drivers thermally shut down under continuous stepper load, DC-motor deadzones kill small corrections). Sizing constraints established: torque τ = m·g·L·sinθ — keep total mass ≤1.5 kg, CoG ≤0.12 m above axle, battery low; use 48 mm-frame NEMA17 (~48–59 Ncm), **avoid** 20 mm pancake motors (~11 Ncm, e.g. AliExpress item 32586028626); run at 12 V (3S) for torque at balance-correction speeds (~8,000–12,000 microsteps/s at 1/16); stepper vibration corrupts MPU6050 readings (mitigate: TMC2209 stealthChop, foam-decoupled IMU mount, short wiring — avoid heavy low-pass filtering, phase lag worsens recovery); never connect/disconnect steppers with drivers powered. BOM A (US$45–65 electronics/wheels + US$25–40 battery/charger): ESP32 DevKit V1 ×1+spare (CP2102, measure deck hole spacing for 30- vs 38-pin before ordering), GY-521 MPU6050 ×2, NEMA17 42BYGH48 48 mm 1.7–2 A ×2, TMC2209 StepStick + heatsink ×2, Ø80–90 mm rubber wheels 5 mm bore ×2 (confirm hub interface in FineBeer STEP), MP1584EN buck ×1+spare (set 5.00 V before connecting), 3S LiPo 1300–2200 mAh XT60 (buy locally, not AliExpress), 100 µF/25 V ×4, 1000 µF ×2, main switch ≥5 A, XT60, 22 AWG silicone wire, perfboard, M3 hardware, foam pads. BOM B deltas: encoder TT gearmotors ×2, TB6612FNG, LSM6DSOX, 65 mm TT wheels, 2S pack. BOM C: plain TT kits + TB6612FNG, ~US$25–40 total. References: https://github.com/FineBeer21/ESP32-self-balancing-robot · https://github.com/simonceglarz/self-balancing-rc-robot · https://github.com/chahatesh/Self-Balancing-Robot (https://www.printables.com/model/1767117-esp32-pid-self-balancing-robot) · https://github.com/Rom1Mat/leo-self-balancing-robot · https://github.com/Pharez-Ajibade/SABR---A-SELF-BALANCING-ROBOT- . **Decision pending: pick A, B, or C** to proceed to a build plan (print list + slicer settings, wiring pinout, firmware baseline, tuning sequence).
