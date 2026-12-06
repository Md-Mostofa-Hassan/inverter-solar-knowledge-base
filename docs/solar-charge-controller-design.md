# সোলার চার্জ কন্ট্রোলার ডিজাইন (PWM / MPPT)

## ১) PWM বনাম MPPT

| বিষয় | PWM | MPPT |
|---|---|---|
| কাজের ধরন | প্যানেলকে ব্যাটারির কাছে টেনে আনে (switching) | প্যানেলকে তার max power point-এ রেখে DC-DC দিয়ে ব্যাটারিতে কনভার্ট করে |
| দক্ষতা | কম (বিশেষ করে panel V >> battery V) | বেশি |
| জটিলতা | সহজ | বেশি (MCU + DC-DC + sensing) |
| খরচ | কম | বেশি |
| কখন ভালো | ছোট সিস্টেম, panel V ব্যাটারির কাছাকাছি | বড় সিস্টেম, higher panel voltage |

## ২) চার্জিং স্টেজ (Lead-acid/LiFePO4 ভেদে সেটিং আলাদা)
- **Bulk/CC:** max current এ চার্জ।
- **Absorption/CV:** নির্দিষ্ট ভোল্টেজ ধরে কারেন্ট কমতে দেওয়া।
- **Float:** ফুল চার্জের পর কম ভোল্টেজে ধরে রাখা (lead-acid). LiFePO4 তে float সাধারণত off/low রাখা হয় (manufacturer spec অনুযায়ী)।
- **Protection:** over-voltage, over-current, over-temp, reverse polarity, battery low-voltage disconnect (LVD)।

## ৩) PWM কন্ট্রোলার ডিজাইন বেসিক
- MOSFET low-side/high-side (সাধারণত low-side easy)।
- Gate driver (MOSFET gate charge অনুযায়ী)।
- Flyback diode (inductive load থাকলে)।
- Voltage sensing divider + MCU/ comparator।
- Current sensing: shunt + amplifier।
- Temperature sensing: NTC।

### পাওয়ার হিসাব (উদাহরণ)
- সিস্টেম: 12V battery, 20A → ~240W panel side
- MOSFET loss কমাতে: low Rds(on), adequate heatsink।
- কেবল/trace: 20A continuous এর জন্য যথেষ্ট মোটা (copper thickness/width হিসাব করুন)।

## ৪) MPPT ডিজাইন বেসিক (Buck converter common)
মূল ব্লক:
1. Solar input capacitor (low ESR)
2. MOSFET half-bridge (synchronous buck) + gate driver
3. Inductor (saturation current margin সহ)
4. Output capacitor
5. Current/voltage sensing (PV side + battery side)
6. MCU (PWM + MPPT algorithm + protection)
7. Communication/display (ঐচ্ছিক)

### MPPT অ্যালগরিদম
- Perturb & Observe (P&O) — সহজ, জনপ্রিয়।
- Incremental Conductance — দ্রুত পরিবর্তনে ভালো।
- Firmware reference: `LibreSolar/charge-controller-firmware` (bat_charger.cpp, dcdc.cpp)।

## ৫) কম্পোনেন্ট সিলেকশন টিপস
- **MOSFET:** Vds margin (PV open-circuit voltage এর উপরে), low Rds(on), low Qg, heatsink plan।
- **Inductor:** ripple current (সাধারণত 20-40%) ও saturation current > peak current।
- **Diode (async buck):** Schottky low Vf, adequate current rating।
- **Capacitor:** low ESR, ripple current rating, voltage derating।
- **Current shunt:** power rating (I^2R) ও Kelvin connection ভালো।

## ৬) সেফটি/প্রটেকশন
- PV reverse polarity, battery reverse polarity।
- TVS/surge protection (PV side lightning/ surge)।
- Over-temp derating/shutdown।
- Fuse on battery line।
- Battery type সঠিক সেটিং (Lead-acid vs LiFePO4)।

## ৭) রেফারেন্স (লোকাল)
- `repos/mppt-2420-lc` — Libre Solar 20A MPPT hardware (KiCad)
- `repos/charge-controller-firmware` — Libre Solar firmware (charging stages, DCDC)
- `repos/FUGU-ARDUINO-MPPT-FIRMWARE` — Arduino/ESP32 MPPT firmware
- Master Solar BD playlist: চার্জ কন্টলার
