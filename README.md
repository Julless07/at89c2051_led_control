# at89c2051_led_control
KiCad schematic and breakdown of an AT89C2051 LED control circuit (university lab exercise 06)

1. What it is (2 zdania)

2. How it works (blokowo, bez przepisywania datasheeta)

3. What went wrong / How I'd debug it (najważniejsza sekcja pod serwis i rozwiązywanie problemów!)

## What it is
University lab schematic (Circuit 06: LED control with AT89C2051) recreated and documented in KiCad as a learning exercise.

## How it works
- **Power supply:** 7–9 V input regulated down to +5 V via 7805TV (IC2) with filtering capacitor C4 (220 µF / 25 V).
- **Clock:** 12 MHz quartz crystal (Q1) with two 22 pF load capacitors (C1, C2).
- **Reset:** RC reset circuit (R9 47 Ω, C3 220 µF / 25 V) ensuring proper startup.
- **I/O:** 4 switches (S1–S4) on port P3 controlling 8 LEDs (LED1–LED8) with 220 Ω current-limiting resistors.

## What I learned / Notes
- Noticeable discrepancy between the lab description (mentions LED1–LED2 and U2) and the actual schematic (shows 8 LEDs and IC2 7805TV).
- To debug if LEDs don't light up: check +5 V output on 7805TV, LED polarity, and continuity on the switch lines.
