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
- **Core parts:** ESP32, IMU (MPU6050-class gyro/accelerometer), 2x motors with drivers (stepper or encoder DC), battery pack, 3D-printed chassis.
- **Status:** researching
- **Notes:** Created 2026-12-23 after a dedupe check — no similar entry existed. Closest catalog item is the quadruped robot in [[mechanical-microcontroller-projects]] (IMU balance + gait control) — different build and purpose. The 2026-12-30 research below answers the original open questions (motor type, controller board) and adds a full BOM. Decision still pending: pick approach A, B or C (see Research update).
- **Update 2026-12-30:** Full research brief below (merged into this entry; no duplicate).

#### Research update 2026-12-30

Full research brief for an ESP32-based, 3D-printable two-wheel self-balancing robot: verified prior art, three candidate approaches, sizing constraints, and a bill of materials with AliExpress links. Merged into this existing entry (no duplicate created).

##### Prior art (verified)

- **FineBeer21 / ESP32-self-balancing-robot** — ESP32 + NEMA17 steppers + A4988 drivers, PlatformIO firmware. Printable files verified in the repo tree: `cad_models/motor_mount_base.3mf`, `cad_models/main_electronics_deck.3mf`, `cad_models/top_plate.3mf`, plus `full_assembly.step`. No remote control yet. Documented flaw: stepper vibration corrupts MPU6050 pitch readings, and low-pass filtering trades noise for phase lag. Base should print in PETG (stepper heat), upper levels in PLA. Hand-wiring on perfboard adds noise risk; the author recommends a custom PCB. https://github.com/FineBeer21/ESP32-self-balancing-robot
- **Leo (Rom1Mat)** — ESP32-S3 + NEMA17 + DRV8825, 500 Hz control loop, phone web joystick over WiFi/WebSocket, live tuning in the browser, outer PI speed loop by step-counting (no encoders), 1/16 microstepping, 90 mm wheels, 160 mm track. Most complete firmware of the set. **Caveat:** the GitHub repo contains no STL/STEP files despite the README claiming them ("to be completed with your files"); a Thingiverse listing exists but was not downloaded/inspected. Not usable as print-and-go without sourcing the meshes elsewhere. https://github.com/Rom1Mat/leo-self-balancing-robot
- **simonceglarz / self-balancing-rc-robot** — ESP32 + DC gearmotors with quadrature encoders + LSM6DSOX IMU + cascaded PID (inner angle loop, outer encoder-velocity/drift loop), SSD1306 OLED telemetry, WiFi access-point page for live tuning, optional physical joystick controller (2nd ESP32 over ESP-NOW). STL plates verified in repo: `cad/chassis/bottom_plate.stl`, `middle_plate.stl`, `top_plate_21552611.stl`. Best control engineering of the set; the encoder outer loop eliminates drift structurally. Power architecture bench-verified (2S LiPo, reverse-polarity Schottky, bulk caps, separate buck rail for logic). https://github.com/simonceglarz/self-balancing-rc-robot
- **SABR (Pharez-Ajibade)** — ESP32 + NEMA17 + TMC2208 drivers + custom KiCad PCB (PCBWay). STL mounts verified in repo (`Battery Mount.stl`, `Circuit Mount.stl`, `M1 Mount.stl`, `M2 Mount.stl`, `MPU6050 Mount.stl`, etc.). Value is mainly the failure log: rubber-band wheels had no grip on hard floors (balanced only on carpet), drivers thermally shut down, geared DC motors had a 0-40% PWM deadzone that killed small corrections, and the core lesson is that no controller gain can compensate for insufficient torque/grip — hardware first, tuning second. https://github.com/Pharez-Ajibade/SABR---A-SELF-BALANCING-ROBOT-
- **chahatesh / Self-Balancing-Robot** — smallest/simplest. ESP32 + L298N + plain DC gearmotors + MPU6050/6500/9250. STEP sources in repo; STLs on Printables (model 1767117, confirmed). Print list: 2x side panels, 2x motor brackets, 1x of every other part. L298N drops about 2 V and runs hot — substitute TB6612FNG. https://github.com/chahatesh/Self-Balancing-Robot · STLs: https://www.printables.com/model/1767117-esp32-pid-self-balancing-robot

##### Approaches

- **A - Stepper, print-and-go (recommended first build):** FineBeer21 chassis files + NEMA17 x2 + **TMC2209** drivers (deviation from the reference A4988 - quieter and cooler, less IMU vibration) + real rubber tires, 80-90 mm dia. (deviation - tire grip is make-or-break per SABR). Open-loop steppers give inherent damping and no motor-matching problem. Costs: drivers run hot under continuous balancing (heatsinks/airflow needed), and there is no true position feedback, so expect drift without an outer loop; Leo's step-counting PI closes most of that gap in firmware. Recommended because the printable files are verifiably downloadable today, the electronics are simplest, and AliExpress sourcing is strongest.
- **B - DC motors with encoders (best sustained balance):** simonceglarz design wholesale. Outer velocity loop eliminates drift structurally. Costs: more parts, motor-to-motor variance, and deadzone/stiction compensation (already solved in their published code: per-motor output floors, hysteresis deadband).
- **C - Minimal DC (cheapest, fastest first balance):** chahatesh Printables chassis, TB6612FNG substituted for L298N. Weakest behaviour of the three.

##### Sizing constraints (these decide whether it balances at all)

- **Torque:** required recovery torque `tau = m * g * L * sin(theta)`, where m = total mass, L = height of centre of gravity above the wheel axle, theta = tilt angle to recover from. Sized at theta = 30 deg with a 2x margin, per motor:

  | Mass | CoG height L | tau at 30 deg | Per motor (2x margin) |
  |---|---|---|---|
  | 1.2 kg | 0.12 m | 0.71 Nm | about 71 Ncm |
  | 1.5 kg | 0.15 m | 1.10 Nm | about 110 Ncm |
  | 1.8 kg | 0.18 m | 1.59 Nm | about 159 Ncm |
  | 2.0 kg | 0.20 m | 1.96 Nm | about 196 Ncm |

  Full 30-degree recovery exceeds any NEMA17; routine corrections (under 10 deg) need roughly a third of the 30-degree value. Practical envelope: total mass at most 1.5 kg, CoG at most 0.12 m above the axle, battery mounted low near the axle, **48 mm-frame NEMA17** (about 48-59 Ncm holding torque; running torque at speed is well below holding). Wheel force `F = tau / r`: at r = 45 mm (90 mm wheel), 30/40/50 Ncm gives about 6.7 / 8.9 / 11.1 N per wheel.
- **Do not buy** the common 20 mm pancake NEMA17 (about 11 Ncm, e.g. AliExpress item 32586028626) - it fails even at very low CoG.
- **Voltage:** balance corrections need wheel surface speeds around 0.5-1 m/s, about 8,000-12,000 microsteps/s at 1/16 microstepping. Stepper torque at that rate needs voltage headroom: **12 V (3S)**, not a 7.4 V rail.
- **Vibration:** stepper steps excite the IMU and corrupt pitch readings. Mitigate at the source (TMC2209 stealthChop-class quiet drivers, thin foam-decoupled IMU mount, short wiring, rigid structure). Avoid heavy low-pass filtering - the added phase lag worsens recovery.
- **Power:** steppers draw near-rated current even at standstill, so drivers heat toward thermal shutdown: heatsinks plus airflow, bulk capacitors per driver (100 uF or more across VMOT/GND), and a separate regulated logic rail so motor sag cannot brown-out the ESP32 mid-balance. **Never connect or disconnect a stepper motor while the drivers are powered** - it destroys step/dir drivers.
- **Print:** PETG for motor mounts and base (PLA creeps under screw load and stepper heat), 4 perimeters, at least 40% infill at mounts; PLA is fine for upper plates.
- **Tuning expectation:** every reference build needed days of hand-held tuning; none are plug-and-play. That is inherent to the project, not a defect of any one design.

##### Bill of materials - Approach A (recommended)

Prices are as listed when searched (Dec 2026); verify the named variant on each page - AliExpress bundles many variants under one URL and the default selection is often wrong.

- **ESP32 DevKit V1** (ESP-WROOM-32, CP2102 preferred) x1, plus 1 spare - [item 32790946216](https://aliexpress.com/item/32790946216.html) · Type-C variant: [item 1005009638993873](https://aliexpress.com/item/1005009638993873.html) · *Measure the deck hole spacing in the CAD first: 30-pin vs 38-pin boards differ.*
- **GY-521 MPU6050** (I2C) x2 (clones vary in quality; buy a spare) - [item 1005009707191819](https://aliexpress.com/item/1005009707191819.html)
- **NEMA17 42BYGH48, 48 mm body, 1.7-2 A, 4-lead** x2 - [item 33006897376](https://aliexpress.com/item/33006897376.html) · shorter/cheaper alternative: [item 4000329570564](https://aliexpress.com/item/4000329570564.html)
- **TMC2209 StepStick + heatsink** (BIGTREETECH) x2 - [item 33047241001](https://aliexpress.com/item/33047241001.html) *(select the TMC2209 variant on the page; the same listing also offers TMC2208/2130)* · budget alternative DRV8825: [category search](https://aliexpress.com/w/wholesale-stepper-driver-drv8825.html)
- **Wheels 80-90 mm dia., rubber tire, 5 mm bore + clamp hub** x2 - [category search](https://aliexpress.com/w/wholesale-wheel-for-robot.html) *(filter for rubber tire, not hard plastic; confirm the hub interface against `full_assembly.step` - the NEMA17 shaft is 5 mm round)*
- **MP1584EN buck converter, 3 A** x1, plus spare - [item 1005008741961699](https://aliexpress.com/item/1005008741961699.html) *(set output to 5.00 V before connecting the ESP32)*
- **3S LiPo 11.1 V, 1300-2200 mAh, XT60** x1 + balance charger - **buy locally from a hobby shop, not AliExpress** (shipping restrictions on lithium cells, counterfeit capacity)
- **Consumables:** 100 uF/25 V electrolytics x4 (one per driver), 1000 uF x2, 100 nF ceramics, main switch rated at least 5 A DC, XT60 pair, 22 AWG silicone wire, perfboard 70x90 mm, M3 screws/standoffs/heat-set inserts, thin foam pads (IMU isolation), blue threadlock. Optional: 4010 fan for the drivers, SSD1306 OLED for telemetry.

Estimate: **US$45-65** for electronics/wheels, plus **US$25-40** for battery/charger bought locally.

##### BOM deltas - Approach B

- Encoder TT gearmotors x2 - [item 1005010649373235](https://aliexpress.com/item/1005010649373235.html)
- TB6612FNG dual motor driver x1 - [item 32465698640](https://aliexpress.com/item/32465698640.html)
- LSM6DSOX IMU x1 - [category search](https://aliexpress.com/w/wholesale-lsm6dsox.html) *(MPU6050 fallback requires a firmware change)*
- 65 mm TT wheels - [category search](https://aliexpress.com/w/wholesale-tire-tt-motor.html)
- 2S battery instead of 3S - holder (cells not included, buy branded cells locally): [item 1005004511462136](https://aliexpress.com/item/1005004511462136.html)
- 2nd ESP32 + analog joystick module, only if the physical ESP-NOW controller is wanted.
- OLED (SSD1306) for telemetry - part of the reference design.

##### BOM deltas - Approach C

- Plain TT motor/wheel kits (same TT wheel search link as B) + TB6612FNG + MPU6050 + 2S LiPo. About **US$25-40** total. Deadzone/stiction must be compensated in firmware.

##### Uncertainty flags

- Leo's printable files are **unverified** - absent from the GitHub repo despite README claims; the Thingiverse listing was not inspected.
- FineBeer21 3MF count/orientation (e.g. motor mount x1 or x2 per file) must be confirmed against the STEP assembly in the slicer before printing.
- Torque figures are sizing estimates; the real CoG depends on print density and battery placement. Weigh the assembled robot low (battery near axle) or no motor choice will save it.
- AliExpress prices and variant bundles as found at search time (Dec 2026); category-search links were used where no item page surfaced for the exact part (wheels, DRV8825, LSM6DSOX).

##### Next step

Pick A, B or C. On request: build plan with exact print list and slicer settings, wiring pinout, firmware baseline, and tuning sequence.
