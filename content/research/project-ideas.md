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

### Two-Wheel Self-Balancing Robot — 2026-12-23

- **What:** Two-wheeled mobile robot that stays upright on its own via closed-loop balance control (inverted-pendulum control).
- **Why:** Classic control-theory build — PID tuning, IMU sensor fusion, and motor control in one compact project.
- **Core parts:** 2× geared DC/stepper motors with encoders + motor drivers, IMU (MPU6050-class gyro/accelerometer), microcontroller (ESP32/Arduino-class), battery pack, 3D-printed chassis.
- **Status:** idea
- **Notes:** Dedupe-checked 2026-12-23 — no similar entry existed. Closest catalog item is the quadruped robot in [[mechanical-microcontroller-projects]] (IMU balance + gait control) — different build and purpose. Open questions: motor type (geared DC vs stepper), controller board, and whether wheel/encoder resolution is enough for stable PID tuning.
