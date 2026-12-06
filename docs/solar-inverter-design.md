# সোলার/পিওর সাইন ওয়েভ ইনভার্টার ডিজাইন (Small to Big)

## ১) টপোলজি নির্বাচন

| টপোলজি | কোথায় ব্যবহার | সুবিধা | সীমাবদ্ধতা |
|---|---|---|---|
| Push-Pull (12/24V) | ছোট/মাঝারি (300W-1500W) | সহজ, কম MOSFET | transformer center-tap দরকার, high voltage stress |
| Full-Bridge (H-Bridge) | মাঝারি/বড় (1kW-5kW+) | high power, ভালো utilization | gate drive জটিল, shoot-through risk |
| Low-Frequency (LF) inverter | বড় লোড/মোটর/ফ্রিজ | surge handle ভালো, robust | বড়/ভারী transformer |
| High-Frequency (HF) inverter | হালকা/কমপ্যাক্ট | ছোট সাইজ | surge/inductive load এ দুর্বল হতে পারে |

## ২) মূল ব্লক
1. **DC Input:** battery, fuse/breaker, bus capacitor (low ESR)।
2. **Power Stage:** MOSFET/IGBT H-bridge বা push-pull।
3. **Gate Driver:** IR2110/IR2113, TLP250, EG8010 gate outputs + driver stage।
4. **Controller:** EG8010/EGS002 (SPWM), SG3525 (PWM), বা MCU (STM32/Arduino)।
5. **Transformer:** low-frequency iron-core (LF) বা HF transformer (HF design)।
6. **Output Filter:** LC filter for pure sine wave।
7. **Feedback/Protection:** output voltage sense, current sense, temp, fan।

## ৩) EG8010/EGS002 (Pure Sine Driver)
- EG8010/EGS002 SPWM + protection logic দেয় (board/module হিসেবে পাওয়া যায়)।
- সাধারণ ব্যবহার: EGS002 module + MOSFET driver + power bridge + transformer।
- রেফারেন্স:
  - `repos/4KW-230V-Inverter` (EGS002 based 4kW)
  - `repos/EG8010` (KiCad designs)
  - `repos/EG8010-Control-Board...5kW` (5kW LF control board)

## ৪) SG3525 ভিত্তিক ডিজাইন (ক্লাসিক)
- SG3525 PWM controller; push-pull/H-bridge drive করা যায়।
- Dead-time programming (RT/CT/discharge) জরুরি।
- Feedback দিয়ে output regulation।
- রেফারেন্স: `repos/smps/3525_pushpull.*`, `repos/smps/README` (নোট)।

## ৫) MOSFET/IGBT সিলেকশন
- ভোল্টেজ রেটিং: 12V system এ সাধারণত 60-100V MOSFET; 24V এ 100-150V; 48V এ 150-200V+ (margin সহ)।
- কারেন্ট: RMS + surge + thermal হিসাব করুন।
- Low Rds(on), adequate gate charge, body diode characteristics।
- Parallel করলে gate resistor আলাদা, layout symmetric।

## ৬) ট্রান্সফরমার (LF inverter)
- VA/W rating লোডের চেয়ে margin সহ নিন।
- Primary current উচ্চ হয় (12V 1000W ~ 100A+ DC side peaks) — তাই মোটা তার/parallel winding দরকার।
- Core saturation এড়াতে সঠিক turns/flux density।
- Secondary 220V এর জন্য winding + taps (feedback/charger tap থাকলে)।

## ৭) প্রটেকশন
- Battery low-voltage cutoff (LVD) ও recovery
- Battery over-voltage
- Overload / short-circuit protection
- Over-temperature (heatsink NTC)
- Soft-start / inrush control
- Output fuse/breaker

## ৮) টেস্ট প্ল্যান (বড় ইনভার্টার)
1. Control board alone: SPWM/gate signals verify।
2. Low voltage DC bus + series bulb limiter।
3. No-load transformer test (current/waveform/heat)।
4. Resistive load step test (bulb/heater)।
5. Inductive load (fan/motor/fridge) test with surge observation।
6. Long-run thermal test।

## ৯) Master Solar BD "ইনভার্টার তৈরি" প্লেলিস্টের সাথে মিল
- 12V/24V 3000W বানানো, 8000W pure sine wave, low-loss inverter, hybrid conversion, load test — এগুলো বড় ইনভার্টার ডিজাইনের ব্যবহারিক কেস।
