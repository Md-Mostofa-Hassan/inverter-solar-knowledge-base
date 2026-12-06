# ইনভার্টার/সোলার রিসার্চ ওয়ার্কস্পেস (Master Solar BD + GitHub)

এই ফোল্ডারটি লোকাল রিসার্চ বেস। লক্ষ্য: ইনভার্টার রিপেয়ার/সার্ভিসিং, সোলার চার্জ কন্ট্রোলার তৈরি, চার্জ কন্ট্রোলারের শক্তি/ক্ষমতা বৃদ্ধি, এবং বড় সোলার/পিওর সাইন ওয়েভ ইনভার্টার তৈরি।

## ১) YouTube সোর্স (Master Solar BD)
- Channel: Master Solar BD (মাস্টার সোলার বিডি) — https://www.youtube.com/@Master_Solar_BD
- প্লেলিস্ট:
  - ইনভাটার সার্ভিসিং (32): https://www.youtube.com/playlist?list=PLUqyMPBryx_iAxKRTx4Wz2PO8g3Hlsujp
  - ইনভার্টার তৈরি (27): https://www.youtube.com/playlist?list=PLUqyMPBryx_i0d2Q5lNSAAvBcOLjPkabm
  - চার্জ কন্টলার (10): https://www.youtube.com/playlist?list=PLUqyMPBryx_hpHAAlbP_dC2AOIPdCiLYm

> নোট: ভিডিওর ভেতরের ভিজ্যুয়াল আমি সরাসরি দেখতে পারি না; কিন্তু টপিক/সমস্যা বললে সার্কিট-লেভেল সাহায্য করা যাবে।

## ২) লোকাল GitHub রেফারেন্স (ক্লোন করা আছে: `repos/`)

### A. ইনভার্টার তৈরি / বড় ইনভার্টার (Pure Sine / EG8010/EGS002)
- `repos/4KW-230V-Inverter` (tvixen) — 4kW 230V pure sine inverter (EGS002/Arduino based), স্কিম্যাটিক+PCB PDF/zip, কন্ট্রোলার/পাওয়ার বোর্ড/EMI filter। বড় ইনভার্টার রেফারেন্সের জন্য খুব কাজের।
  - দেখার ফাইল: `README.MD`, `Readme.pdf`, `230V Inverter/Basic/*`, `230V Inverter/Advanced/*`, `230V Inverter/doc/download/EGS002_manual_en.pdf`
- `repos/EG8010` (Millisman) — EG8010 ডিজাইন কালেকশন (KiCad), EGS002 পার্থক্য নোট, JLC production files।
  - দেখার ফাইল: `README.md`, `doc/EGS002_Differences.png`, `EG8010_A0/Schematic_EG8010_A0.pdf`, `EG8010_A1/Schematic_EG8010_A1.pdf`
- `repos/EG8010-Control-Board-for-Low-Frequency-Inverter-Power-Board-12-24-48-V--5kW` (haliltepedelen) — 12/24/48V, 5kW লো-ফ্রিকোয়েন্সি ইনভার্টার কন্ট্রোল বোর্ড (Altium: .SchDoc/.PcbDoc + PDF)।
  - দেখার ফাইল: `EG8010.pdf`, `EG8010.SchDoc`, `EG8010.PcbDoc`
- `repos/Pure-Sinewave-Inverter` (Circuit-Digest) — EGS002 ভিত্তিক ~300W pure sine inverter, স্কিম্যাটিক PNG/PDF, BOM, Gerber।

### B. SMPS / ক্লাসিক ইনভার্টার কন্ট্রোল (SG3525/TL494/UC3843)
- `repos/smps` (glocklueng) — SG3525 push-pull, TL494 boost/SEPIC/lab supply, UC3843 flyback, IR2110 full-bridge সহ LTspice `.asc` + PCB `.lay` + README নোট।
  - ইনভার্টার রিপেয়ার/ডিজাইনের বেসিক বুঝতে (PWM, gate drive, feedback) কাজে লাগবে।

### C. সোলার চার্জ কন্ট্রোলার (MPPT/PWM, ওপেন-সোর্স)
- `repos/mppt-2420-lc` (LibreSolar) — 20A MPPT solar charge controller হার্ডওয়্যার (KiCad schematics/PCB/gerber/BOM)।
  - দেখার ফাইল: `MPPT_charger_20A.pdf`, `*.sch`, `MPPT_charger_20A_bom.csv`
- `repos/charge-controller-firmware` (LibreSolar) — Libre Solar MPPT/PWM charge controller firmware (Zephyr, C/C++), চার্জিং অ্যালগরিদম, DCDC, load control, tests/docs।
  - দেখার ফাইল: `README.md`, `docs/src/overview/charger_concepts.rst`, `app/src/bat_charger.cpp`, `app/src/dcdc.cpp`
- `repos/FUGU-ARDUINO-MPPT-FIRMWARE` (AngeloCasi) — Arduino/ESP32 MPPT firmware (charging algo, protection, LCD, telemetry)।

## ৩) আপনার ৪টি লক্ষ্য অনুযায়ী কাজের ম্যাপ

### (১) ইনভার্টার রিপেয়ার/সার্ভিসিং
- চেকলিস্ট: ইনপুট/DC bus → ফিউজ/রিলে → MOSFET শর্ট → gate drive/PWM (SG3525/EG8010) → ট্রান্সফরমার → ফিডব্যাক/প্রটেকশন → আউটপুট ফিল্টার।
- রেফারেন্স: `smps` (SG3525/TL494), `4KW-230V-Inverter` (EGS002 based), Master Solar BD "ইনভাটার সার্ভিসিং" প্লেলিস্ট।

### (২) সোলার চার্জ কন্ট্রোলার তৈরি
- PWM বনাম MPPT সিলেকশন, buck converter ডিজাইন, MOSFET/inductor/diode/cap sizing, battery charging stage (bulk/absorption/float)।
- রেফারেন্স: `mppt-2420-lc` (হার্ডওয়্যার), `charge-controller-firmware` (অ্যালগরিদম), `FUGU-ARDUINO-MPPT-FIRMWARE`।

### (৩) সোলার চার্জ কন্ট্রোলারের শক্তি/ক্ষমতা বৃদ্ধি (power scaling)
- নিরাপদ পদ্ধতি: MOSFET parallel (gate resistor আলাদা), current sharing, heavier inductor, low-ESR cap, heatsink/thermal, trace/cable gauge, fuse/shunt, MCU current limit টিউন।
- সতর্কতা: শুধু MOSFET বড় করলে হবে না; inductor saturation, diode loss, PCB trace, gate drive ও thermal মিলিয়ে ডিজাইন করতে হয়।

### (৪) সোলার/বড় ইনভার্টার তৈরি
- টপোলজি: low-frequency (big transformer) বনাম high-frequency; H-bridge MOSFET/IGBT selection, gate driver (IR2110/TLP250), EGS002/EG8010 SPWM, protection।
- রেফারেন্স: `4KW-230V-Inverter` (4kW), `EG8010-Control-Board...5kW` (5kW LF), `EG8010` (control board designs)।

## ৪) কীভাবে এগোব (আমার সাথে কাজের নিয়ম)
- আপনি একটা নির্দিষ্ট সমস্যা/টার্গেট দিন (যেমন: "12V 2000W SG3525 ইনভার্টার নো আউটপুট" বা "24V 40A MPPT বানাতে চাই")।
- আমি রেফারেন্স রিপো থেকে প্রাসঙ্গিক স্কিম্যাটিক/কোড অংশ বের করে ব্যাখ্যা করব, হিসাব দেব, আর চেকলিস্ট/পরিকল্পনা বানাব।
- প্রয়োজন হলে আরও GitHub রিপো/ডক খুঁজে এই `repos/`-এ যোগ করব।

## ৫) নতুন যোগ করা নোট
- `docs/big-inverter-reference-notes.md` — 4kW/5kW রেফারেন্স (EGS002/EG8010/SG3525) থেকে সারাংশ
- `docs/12v-high-power-parallel-inverter-bangla.md` — **১২V থেকে 2kW-5kW: ছোট চাইনিজ ইনভার্টার/বোর্ড প্যারালেল করে শক্তি বাড়ানো (গবেষণা/নির্দেশনা)**
- `docs/12v-3000w-build-checklist-bangla.md` — **১২V 3000W বিল্ড/জোড়া চেকলিস্ট (স্কেল 2kW–5kW)**
- `docs/12v-5000w-busbar-cable-fuse-guide-bangla.md` — **১২V 5000W স্পেশাল নোট (বাসবার/কেবল/ফিউজ/ব্যাটারি/সার্জ)**
- `docs/transformer-copper-sizing-12v-2kw-5kw-bangla.md` — **১২V 2kW–5kW ট্রান্সফরমার/কপার সাইজিং গাইড**
- `docs/repair-case-study-template-bangla.md` — **রিপেয়ার কেস-স্টাডি টেমপ্লেট**

## ৬) পরবর্তী সংগ্রহ (ধাপে ধাপে বাড়ানো যাবে)
- EGS002/EG8010 ডেটাশিট/অ্যাপ নোট, SG3525/IR2110/TL494 datasheet
- हाई-পাওয়ার H-bridge/low-frequency inverter reference designs
- Battery charging profiles (LiFePO4/Lead-acid) ও BMS বেসিক
- আপনার Master Solar BD ভিডিওর নির্দিষ্ট টপিক অনুযায়ী নোট
