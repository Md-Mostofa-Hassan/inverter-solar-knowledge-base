# বড় ইনভার্টার রেফারেন্স নোট (3kW–5kW ক্লাস) — সোর্স থেকে শেখা

> এই নোটটি লোকালভাবে ক্লোন করা ওপেন-সোর্স রেফারেন্স (tvixen 4KW-230V-Inverter, Millisman/EG8010, haliltepedelen 5kW EG8010 board, glocklueng/smps) দেখে সারাংশ করা। বিস্তারিত স্কিম্যাটিক/PCB সোর্স সেই রিপোগুলোতে আছে (দেখুন `resources/github-references.md`)।

## ১) 4kW 230V Pure Sine Inverter (EGS002 + Arduino Nano) — tvixen

**সোর্স:** `tvixen/4KW-230V-Inverter` (README + PCB/Schematic/PDF)

### আর্কিটেকচার
- **Driver:** EGS002 SPWM driver board (কম খরচের চীনা মডিউল)।
- **Controller/Host:** Arduino Nano (startup/shutdown, fan control, volt/amp/watt ইত্যাদি)।
- **Power board:** 4 বা 8টা HY4008 MOSFET (10x10cm PCB)।
- **EMI filter:** toroid/ferrite winding অনুযায়ী ফিল্টার।
- **Power supply:** ছোট DC supply module (EGS002/logic এর জন্য)।

### গুরুত্বপূর্ণ মডিফিকেশন (EGS002)
README অনুযায়ী EGS002-এ মডিফিকেশন করে SPWM enable pin দিয়ে সাইনওয়েভ enable/disable করা যায় (current peak handling উন্নত করার উদ্দেশ্য):
- নির্দিষ্ট ৮টি কম্পোনেন্ট রিমুভ
- CPU-এর pin 7 lift
- ৩টি jumper wire
- R10 কে C30 পজিশনে সরানো (10k/103)

> নোট: এই মডিফিকেশন করার আগে মূল EGS002 ম্যানুয়াল ও বোর্ড রিভিশন মিলিয়ে নিন (ভুল মডে বোর্ড নষ্ট হতে পারে)।

### বিল্ড/সেফটি lessons
- 4kW ইনভার্টার মানে DC side কারেন্ট অনেক বেশি (12V সিস্টেমে অত্যন্ত বেশি)। busbar, cable gauge, fuse, connector rating critical।
- EMI filter ও মেটাল কেস ব্যবহার।
- ডিসপ্লে/মনিটরিং (Arduino Mega + I2C) আলাদা করা যেতে পারে।

## ২) 5kW Low-Frequency Inverter Control (EG8010) — haliltepedelen

**সোর্স:** `haliltepedelen/EG8010-Control-Board-for-Low-Frequency-Inverter-Power-Board-12-24-48-V--5kW`

### কী আছে
- Altium ডিজাইন ফাইল: `EG8010.SchDoc`, `EG8010.PcbDoc`, `EG8010.PrjPcb`
- PDF schematic: `EG8010.pdf`
- BOM/parts: `EG8010.xlsx`

### ডিজাইন লক্ষ্য (নাম/README থেকে)
- 12/24/48V ব্যাটারি সাপোর্ট
- 5kW low-frequency inverter power board/control
- বড় ট্রান্সফরমার + H-bridge টাইপ লো-ফ্রিকোয়েন্সি টপোলজির জন্য উপযোগী

### কেন LF 5kW attractive
- ফ্রিজ/মোটর/পাম্পের surge সামলানো সহজ
- ট্রান্সফরমার ভারী কিন্তু robust
- সার্ভিস/রিপেয়ার লোকালি সহজ

## ৩) EG8010 ডিজাইন কালেকশন — Millisman

**সোর্স:** `Millisman/EG8010`

### কী আছে
- EG8010_A0 / EG8010_A1 KiCad projects + schematic PDF/PNG + 3D/JLC production files
- `doc/EGS002_Differences.png` (EGS002 থেকে পার্থক্য)
- A0 নোট: TLP250 opto-isolated driver, totem-pole current amplifier (high gate capacitance MOSFET drive), Kelvin connections, optional 7805

### ব্যবহারিক takeaway
- MOSFET gate capacitance বেশি হলে শক্ত gate driver দরকার; শুধু লজিক আউটপুট যথেষ্ট নয়।
- Opto-isolation (TLP250) noisy power stage থেকে control side আলাদা রাখতে সাহায্য করে।
- Kelvin connection gate/source return noise কমায়।

## ৪) SG3525 Push-Pull (ক্লাসিক) — glocklueng/smps

**সোর্স:** `glocklueng/smps` (`3525_pushpull.README`, `.asc`, `.lay`)

### নোট থেকে
- উদাহরণ: 10-14V DC input → ~350V DC output (push-pull step-up), ideal ~1kW, real ~<700W, efficiency <=94%
- ব্যবহারিক অংশ: input diode (UF4007 type), snubber diode (FR207 type), layout/trace resistance গুরুত্বপূর্ণ

### SG3525 সার্ভিসিং/ডিজাইন পয়েন্ট
- VCC/VC সাপ্লাই ঠিক আছে কি না
- RT/CT oscillator frequency সঠিক
- Dead-time সেটিং
- Soft-start capacitor
- Error amp/feedback/shutdown pin অবস্থা
- Gate output A/B দুটো আসছে কি না

## ৫) বড় ইনভার্টার বানাতে/রিপেয়ার করতে común BOM ব্লক
- Power MOSFET/IGBT (parallel 가능)
- Gate driver (TLP250/IR2110/IR2113/totem-pole)
- EGS002/EG8010 বা SG3525 controller
- Low-frequency transformer (proper VA, copper, core)
- DC bus capacitors (low ESR, ripple rated)
- Current shunt + protection circuit
- NTC temp sensor + fan
- Fuse/breaker + output filter (LC)

## ৬) পরবর্তী রিসার্চ অ্যাকশন
- [ ] `4KW-230V-Inverter/Readme.pdf` ও EGS002 manual থেকে connection/pin details বের করা
- [ ] 5kW EG8010 schematic (PDF) দেখে protection/power-stage অংশ নোট করা
- [ ] SG3525 dead-time/frequency হিসাবের ছোট ক্যালকুলেটর নোট বানানো
- [ ] 12V 3000W এর জন্য MOSFET count/copper sizing পরিকল্পনা
