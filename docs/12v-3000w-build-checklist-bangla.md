# ১২V 3000W ইনভার্টার বিল্ড/জোড়া চেকলিস্ট (প্র্যাকটিক্যাল)

> টার্গেট: 12V ব্যাটারি থেকে 3000W (surge সহ) LF/pure sine inverter। একই পদ্ধতি স্কেল করে 2kW/4kW/5kW করা যায়, কিন্তু কারেন্ট/কপার/বাসবার বাড়াতে হবে।

## ০) আগে হিসাবটা পরিষ্কার
- 3000W / 12V = 250A (ideal)
- বাস্তবে 280–330A ধরা নিরাপদ
- 5000W হলে 460–550A (এটা 12V-এ খুব কঠিন)

**Rule:** 12V high power = current handling project.

## ১) সিস্টেম ব্লক
- [ ] Battery bank (12V, strong, low resistance)
- [ ] Main fuse/breaker + DC switch
- [ ] DC busbar (copper)
- [ ] Controller (EGS002/EG8010 বা SG3525 based)
- [ ] Gate driver/buffer stage
- [ ] MOSFET bank (parallel)
- [ ] Low-frequency transformer (12V primary, 220V secondary)
- [ ] LC output filter
- [ ] Current/voltage/temp protection
- [ ] Cooling fan

## ২) কন্ট্রোলার সিলেকশন
### Option A: EGS002/EG8010 (pure sine, easy)
- SPWM ready, protection features সহজে পাওয়া যায়
- Gate drive শক্ত করতে buffer/driver দরকার হতে পারে (MOSFET বেশি হলে)

### Option B: SG3525 (classic)
- সস্তা, সার্ভিস সহজ
- Dead-time/feedback নিজে ঠিক করতে হয়

**আপনার "ছোট চাইনিজ বোর্ড জোড়া" পদ্ধতিতে:** ১টা ভালো কন্ট্রোল বোর্ড রাখুন, পাওয়ার/MOSFET বোর্ডগুলো শুধু power stage হিসেবে ব্যবহার করুন।

## ৩) MOSFET ব্যাংক (12V side)
> সঠিক সংখ্যা MOSFET মডেল, heatsink, transformer, wiring এর উপর নির্ভর করে। নিচেরটা practical guideline।

- 12V system এ সাধারণত 60V–100V MOSFET ব্যবহার হয় (headroom সহ)।
- উদাহরণ মডেল (লোকাল বাজারে common): HY4008/IRF3205 class (নকল/কম মানের কপি সতর্কতা), বা ভালো মানের low-Rds(on) MOSFET।
- 3000W 12V এর জন্য একসেট 4 MOSFET যথেষ্ট নাও হতে পারে; অনেক বিল্ডে একাধিক MOSFET parallel করা হয়।
- **Per MOSFET gate resistor আলাদা** (10–47Ω)।
- Gate-source clamp (zener) ও pull-down resistor দিন।
- MOSFET গুলো একই heatsink plane-এ, টাইট মাউন্ট, thermal paste/pad।

**চেক:**
- [ ] সব MOSFET একই মডেল
- [ ] gate resistor আলাদা
- [ ] source lead সমান/সিমেট্রিক
- [ ] per-bank fuse আছে

## ৪) ট্রান্সফরমার (সবচেয়ে গুরুত্বপূর্ণ)
3000W 12V inverter এ transformer primary current খুব বেশি।

- Core: বড় laminated EI / toroidal (appropriate VA)।
- Primary: মোটা copper, একাধিক strand parallel winding।
- Secondary: 220V (load) + প্রয়োজন হলে feedback/aux tap।
- Center-tap দুই দিকের turns/count সমান হতে হবে (push-pull)।
- Winding টাইট, insulation ভালো, tape/margin ঠিক।

**লক্ষণ asymmetry হলে:** no-load current বেশি, গরম, buzz, MOSFET stress।

## ৫) DC Busbar / Cable / Fuse
- [ ] Battery থেকে inverter পর্যন্ত মোটা কেবল (একাধিক run লাগতে পারে)
- [ ] Copper busbar ব্যবহার করুন (ঢিলা লুগ নয়)
- [ ] Main fuse: system rating অনুযায়ী
- [ ] Per MOSFET bank fuse: fault isolation এর জন্য
- [ ] Negative/return path equally strong

**মনে রাখুন:** পাতলা তার গরম হলে ভোল্টেজ ড্রপ বাড়ে, gate drive/logic reset হতে পারে, MOSFET গরম হয়।

## ৬) Output Filter (Pure sine)
- LC filter: inductor + AC capacitor
- Inductor current rating যথেষ্ট হতে হবে
- Capacitor AC-rated (non-polar) ব্যবহার করুন
- EMI কমাতে layout পরিষ্কার রাখুন

## ৭) Protection
- [ ] Low battery cutoff (LVD)
- [ ] Overload/short-circuit protection (shunt + comparator/MCU)
- [ ] Over-temperature shutdown (NTC on heatsink)
- [ ] Over-voltage protection
- [ ] Soft start (inrush কমাতে)
- [ ] Fan control

## ৮) বিল্ড অর্ডার (ধাপে ধাপে)
1. Controller board আলাদাভাবে টেস্ট (gate/SPWM signal)।
2. MOSFET bank dry test (multimeter short test)।
3. Gate drive + MOSFET बिना transformer (low voltage, limited current) শুধু waveform দেখার জন্য (যতটা নিরাপদ সম্ভব)।
4. Transformer connect, **series bulb limiter** দিয়ে first power-up।
5. No-load test: voltage, frequency, idle current, heat।
6. Resistive load step: 200W → 500W → 1000W → 2000W → 3000W।
7. প্রতিটি ধাপে MOSFET heatsink, transformer, cable temperature চেক।
8. Surge load test (fan/fridge/motor) সাবধানে।

## ৯) সমস্যা হলে কী দেখবেন

| সমস্যা | দেখুন |
|---|---|
| No-load current বেশি | transformer saturation/asymmetry, shoot-through, wrong frequency |
| এক ব্যাংক গরম | gate resistor/wiring mismatch, bad MOSFET |
| লোডে ভোল্টেজ পড়ে | battery sag, thin cable, weak transformer, feedback issue |
| MOSFET উড়ে | dead-time নেই, overcurrent, gate spike, shorted turns |
| আউটপুট noisy/buzz | filter issue, feedback instability, loose transformer |

## ১০) 2kW/4kW/5kW স্কেলিং নোট
- 2kW: কম MOSFET/কপার, সহজ।
- 4kW: 12V-এ busbar + transformer + cooling আরো সিরিয়াস।
- 5kW: 12V-এ খুবই উচ্চ কারেন্ট; সম্ভব হলে 24V/48V system বিবেচনা করুন (কারেন্ট অর্ধেক/চার ভাগের এক ভাগ হয়)।

## ১১) আপনার জন্য পরের কাস্টম নোটে দরকার
আমাকে দিলে আরো নির্দিষ্ট প্ল্যান বানাতে পারব:
- কোন কন্ট্রোলার (EGS002/SG3525/EG8010)
- কোন MOSFET মডেল ও কয়টা
- ট্রান্সফরমার core সাইজ/ওয়্যার ডাটা
- ব্যাটারি Ah/কতগুলো
- টার্গেট লোড (ফ্যান/ফ্রিজ/মোটর/IPS)
