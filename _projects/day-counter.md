---
layout: page
title: Day Counter Picture Frame
caption: Custom Arduino device that counts elapsed days, housed in a 3D printed enclosure
description: >
  A custom-built picture frame that counts the days since a start date. It keeps its count
  through power outages, so it never has to be reset.
date: 2025-11-01
image:
  path: /assets/img/logo.png
  alt: Day Counter Picture Frame
links:
  - title: GitHub
    url: https://github.com/laizie/Digital-Day-Counter-Picture-Frame
---

{% include project-meta.html id="day-counter" %}

My first real hardware project. I designed the enclosure from scratch in Onshape and 3D printed it, then wrote the Arduino firmware so it keeps the right count across power cycles.

## Hardware

- **Arduino Nano:** the microcontroller brain
- **Dual 4-digit seven-segment displays:** show the day count
- **DS3231 real-time clock module:** keeps accurate time even when powered off
- **Custom 3D printed enclosure:** designed in Onshape to fit all the components cleanly

## Software

- **Arduino IDE / C++:** firmware for the Nano
- The RTC triggers the daily update at midnight
- The count is saved to EEPROM, so it survives power loss and picks back up as soon as it boots

## What I learned

It had to run 24/7. Nobody was going to reset it for me, so the firmware had to get it right on its own. The tricky part was persistence: making sure it never reset after losing power took a careful look at how the RTC and EEPROM work together, because the clock keeps time on its own battery while the count lives in memory that only changes when the firmware writes it.
