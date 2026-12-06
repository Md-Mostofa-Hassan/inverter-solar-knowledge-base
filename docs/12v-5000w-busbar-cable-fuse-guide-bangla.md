# ১২V 5000W ইনভার্টার স্পেশাল নোট (বাসবার/কেবল/ফিউজ/ব্যাটারি/সার্জ)

> 12V-এ 5000W সম্ভব, কিন্তু এটা মূলত **উচ্চ-কারেন্ট DC সিস্টেম**। এখানে ভুল মানে তার গলবে, লুগ পুড়বে, ভোল্টেজ ড্রপ হবে, MOSFET/ট্রান্সফরমার ক্ষতিগ্রস্ত হবে।

## ১) কারেন্ট বাস্তবতা
- 5000W @12V = ~417A (ideal)
- Efficiency/সার্জ ধরলে: **460–550A+** পরিকল্পনা করতে হয়
- Surge (মোটর/ফ্রিজ/পাম্প) আরো বেশি হতে পারে

তুলনা:
- 24V 5000W ≈ ~230A (অনেক সহজ)
- 48V 5000W ≈ ~115A (আরও সহজ)

**সুপারিশ:** 5kW দীর্ঘমেয়াদে 24V/48V ভালো। কিন্তু যদি 12V-তেই করতে হয়, নিচের নিয়ম মানতে হবে।

## ২) ব্যাটারি ব্যাংক (12V)
- [ ] উচ্চ কারেন্ট দিতে সক্ষম ব্যাটারি ব্যবহার করুন (low internal resistance)
- [ ] कमजोर/পুরনো ব্যাটারি মিশাবেন না
- [ ] ব্যাটারি ব্যাংক parallel করলে প্রতিটি ব্যাটারির cable length সমান রাখুন (current sharing)
- [ ] টার্মিনাল টাইট ও পরিষ্কার

**লক্ষণ ব্যাটারি দুর্বল হলে:** লোডে ভোল্টেজ স্যাগ → inverter cutoff/reset → MOSFET stress।

## ৩) DC কেবল সাইজিং (প্র্যাকটিক্যাল নিয়ম)
সঠিক সাইজ current, cable length, temperature, copper quality উপর নির্ভর করে। তাই টেবিল দেখে নিন; নিচে নিরাপদ চিন্তা:

- 500A রেঞ্জে একটাই পাতলা কেবল যথেষ্ট নয়।
- **একাধিক মোটা কেবল parallel run** করা সাধারণ সমাধান (same length)।
- যত কম দৈর্ঘ্য, তত ভালো।
- Welding cable/flexible copper cable ভালো কাজ করে (quality copper হতে হবে)।

**চেক:**
- [ ] লোডে কেবল হাত দিয়ে ধরলে খুব গরম হচ্ছে না
- [ ] কানেক্টর/লুগ গরম হচ্ছে না
- [ ] inverter input এ ভোল্টেজ ড্রপ কম

## ৪) বাসবার (Busbar)
12V 5kW-এ বাসবার strongly recommended।
- Copper busbar ব্যবহার করুন
- পর্যাপ্ত প্রস্থ/পুরুত্ব
- সব লুগ ফ্ল্যাট, টাইট বোল্ট
- MOSFET bank গুলো busbar থেকে সমান দূরত্বে নেওয়ার চেষ্টা করুন

## ৫) ফিউজ/ব্রেকার
### স্তর
1. **Main fuse/breaker** (battery main)
2. **Per bank fuse** (প্রতিটি MOSFET বোর্ড/পাওয়ার শাখা)
3. Output AC breaker/fuse

### কেন per-bank fuse দরকার
একটা MOSFET শর্ট হলে পুরো সিস্টেমের সব MOSFET না উড়ে, শুধু ঐ শাখা isolate হয়।

**ফিউজ রেটিং:** cable rating ও expected surge মাথায় রেখে দিন; খুব কম দিলে nuisance trip, খুব বেশি দিলে protection পাবে না।

## ৬) MOSFET/Power Stage (5kW, 12V)
- একাধিক MOSFET parallel লাগবেই
- প্রতিটি MOSFET gate resistor আলাদা
- আলাদা gate drive/buffer শক্তিশালী হতে হবে
- snubber/TVS/layout পরিষ্কার
- heatsink + fan বাধ্যতামূলক

**তাপ পরীক্ষা ছাড়া ফুল লোডে চালাবেন না।**

## ৭) ট্রান্সফরমার
- 5kW LF transformer বড় core দরকার
- Primary copper অনেক মোটা/একাধিক strand
- Center-tap symmetry perfect
- Clamp/bobbin শক্ত, winding loose নয়

## ৮) কানেকশন অর্ডার (নিরাপদ)
Battery → Main fuse/breaker → Busbar → Per-bank fuse → MOSFET banks → Transformer primary  
Controller supply আলাদা/স্ট্যাবল রাখুন।

## ৯) টেস্ট সিকোয়েন্স
1. Insulation/short check
2. Series bulb limiter দিয়ে no-load
3. Idle current/heat/buzz check
4. 500W step load
5. 1000/2000/3000/4000/5000W step
6. প্রতি ধাপে busbar, lug, cable, MOSFET temp মাপুন
7. Surge test (motor) শেষে MOSFET/transformer temperature দেখুন

## ১০) দ্রুত ফল্ট সংকেত
- লুগ কালো/গরম = loose/high resistance
- কেবল নরম/গরম = undersized cable
- একসাথে অনেক MOSFET উড়েছে = shoot-through / shorted transformer / no fuse isolation
- শুধু লোডে অফ = battery sag / current limit / thin cable
