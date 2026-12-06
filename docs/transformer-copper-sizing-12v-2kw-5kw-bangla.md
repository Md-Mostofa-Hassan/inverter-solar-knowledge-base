# ১২V 2kW–5kW ইনভার্টার ট্রান্সফরমার/কপার সাইজিং গাইড (প্র্যাকটিক্যাল)

> লক্ষ্য: 12V DC থেকে 2kW–5kW inverter বানাতে transformer ঠিকভাবে নির্বাচন/বানানো। ভুল transformer = বেশি no-load current, গরম, low output, MOSFET death।

## ১) প্রথমে VA হিসাব
- 2000W লোড → ~2500VA (PF/efficiency ধরলে)
- 3000W → ~3500–4000VA
- 4000W → ~5000VA
- 5000W → ~6000VA+

(সার্জ লোড/মোটর থাকলে margin বেশি দিন)

## ২) 12V primary current আবার মনে রাখুন
- 2kW: ~185–220A
- 3kW: ~280–330A
- 4kW: ~370–450A
- 5kW: ~460–550A

Primary winding-কে এই কারেন্ট সামলাতে হবে।

## ৩) Core selection (LF inverter)
- Laminated EI silicon steel core সাধারণ। 
- Core area (cross section) VA বাড়লে বাড়াতে হয়।
- Undersized core = saturation, high idle current, overheating.

**Practical rule:** একই VA রেটিংয়ের পুরনো/ভালো UPS transformer থেকে শুরু করা যায়, কিন্তু winding quality যাচাই করতে হবে।

## ৪) Turns (concept)
Low-frequency transformer-এ turns per volt সাধারণত core area/frequency (50Hz) দিয়ে হিসাব হয়।

- Turns/Volt ≈ 45 / (Ac * Bm) (একটা common formula; Ac = core area in cm^2, Bm = flux density in Tesla)
- Bm সাধারণত 1.2–1.5T range এ রাখা হয় (core quality অনুযায়ী)

**উদাহরণ ধারণা (শুধু বোঝার জন্য):**
- Core area যত বড়, turns/volt তত কম।
- turns কমালে copper মোটা নিতে জায়গা মেলে, কিন্তু Bm বাড়লে saturation risk।

> চূড়ান্ত turns আপনার core মেপে হিসাব করুন। অনুমান করে winding করবেন না।

## ৫) Copper/wire sizing
### Primary (12V side)
- খুব মোটা কপার দরকার।
- একসাথে একতা খুব মোটা তার না পেলে **একাধিক তার parallel** করে winding করা হয়।
- Parallel strands একই length/turn count হতে হবে।
- Current density rule-of-thumb: ~2.5–4 A/mm^2 (cooling/দীর্ঘ সময় লোডের উপর নির্ভর)।

উদাহরণ (ধারণা):
- 300A @ 3 A/mm^2 → ~100 mm^2 copper total (parallel strands মিলিয়ে)

এটা বড় সংখ্যা—তাই busbar-like parallel copper/wire bundle লাগে।

### Secondary (220V side)
- Secondary current কম: 3000W/220V ≈ 13.6A (ideal), বাস্তবে ~16-18A।
- তাই secondary তুলনামূলক পাতলা, কিন্তু insulation ভালো দরকার।

## ৬) Center-tap symmetry (Push-pull এর জন্য জরুরি)
- Primary এর দুই half (CT থেকে দুই প্রান্ত) turns এবং resistance সমান হতে হবে।
- অসম হলে DC bias তৈরি হয় → core একদিকে saturate → idle current বেড়ে যায় → MOSFET গরম/উড়ে।

**টেস্ট:** দুই half winding এর resistance মেপে তুলনা করুন (খুব কাছাকাছি হতে হবে)।

## ৭) Winding tips
- [ ] Primary আগে না পরে কেমন করবেন সেটা ডিজাইন অনুযায়ী; leakage/insulation বিবেচনা করুন
- [ ] insulation tape/layer insulation ভালো দিন
- [ ] bobbin শক্ত
- [ ] all joints well soldered/crimped
- [ ] center tap জোড়া মজবুত (high current point)

## ৮) No-load test
Transformer বানানোর পর:
- ছোট fuse/limiter দিয়ে 12V দিন (inverter board দিয়ে)
- No-load current বেশি হলে: turns কম, core saturating, winding short, asymmetry
- গুনগুন শব্দ স্বাভাবিক সীমায়; জোরে buzz = সমস্যা

## ৯) সাধারণ ভুল
- VA ছোট কিন্তু লোড বড়
- Primary copper পাতলা
- Center tap অসম
- Core gap/loose core (EI clamp loose)
- Thin wire দিয়ে 12V high current চালানো
- সেকেন্ডারি ঠিক কিন্তু প্রাইমারি कमजोर

## ১০) আপনার জন্য কাস্টম হিসাব দিতে লাগবে
- Core type (EI/toroidal)
- Core tongue width/stack thickness (cm)
- Target watt (2k/3k/4k/5k)
- Battery (12V)
- Frequency (50Hz)
- Desired output (220V)
 
এই তথ্য দিলে আমি turns/primary-secondary copper estimate বের করে দিতে পারব।
