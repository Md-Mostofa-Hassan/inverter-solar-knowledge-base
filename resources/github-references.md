# GitHub References (Inverter / Solar / MPPT)

এই তালিকাটি গবেষণার জন্য কিউরেটেড ওপেন-সোর্স রেফারেন্স। (লাইসেন্স প্রতিটি রিপোর নিজের LICENSE দেখুন)

## Big / Pure Sine Inverter (EG8010/EGS002)
- https://github.com/tvixen/4KW-230V-Inverter — 4kW 230V inverter, EGS002/Arduino, schematics+PCB
- https://github.com/Millisman/EG8010 — EG8010 KiCad designs + EGS002 differences
- https://github.com/haliltepedelen/EG8010-Control-Board-for-Low-Frequency-Inverter-Power-Board-12-24-48-V--5kW — 5kW LF inverter control board (Altium)
- https://github.com/Circuit-Digest/Pure-Sinewave-Inverter — EGS002 based 300W pure sine inverter
- https://github.com/stefaweb/DC-AC-Inverter-EGS — mini DC-AC inverter with EGS002

## Classic SMPS / Inverter Control
- https://github.com/glocklueng/smps — SG3525/TL494/UC3843/IR2110 designs (LTspice + PCB)
- https://github.com/NirisonFabrice/SG3525-PWM-module — SG3525 PWM module (Proteus)
- https://github.com/XCugas-Technology/SG3525-Inverter — SG3525 pure sine inverter

## Solar Charge Controller (MPPT/PWM)
- https://github.com/LibreSolar/mppt-2420-lc — 20A MPPT charge controller hardware (KiCad)
- https://github.com/LibreSolar/charge-controller-firmware — Libre Solar MPPT/PWM firmware (Zephyr)
- https://github.com/AngeloCasi/FUGU-ARDUINO-MPPT-FIRMWARE — Arduino/ESP32 MPPT firmware
- https://github.com/danjulio/MPPT-Solar-Charger — MPPT Solar Charger docs/software

## কীভাবে ব্যবহার করবেন
```bash
# উদাহরণ: লোকাল কপি
mkdir repos && cd repos
git clone --depth 1 https://github.com/tvixen/4KW-230V-Inverter.git
```

> নোট: থার্ড-পার্টি রিপো এই KB-তে কপি করা হয়নি; লিংক/রেফারেন্স হিসেবে রাখা হয়েছে।
