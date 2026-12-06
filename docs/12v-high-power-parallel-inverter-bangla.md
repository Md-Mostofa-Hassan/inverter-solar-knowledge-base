# ১২V থেকে 2kW–5kW ইনভার্টার: ছোট চাইনিজ ইনভার্টার/মডিউল প্যারালেল করে শক্তি বাড়ানো

> আপনার বাস্তব পদ্ধতি: ১২V ব্যাটারি থেকে 2kW/3kW/4kW/5kW ইনভার্টার বানানো হয়, অনেক সময় ছোট চাইনিজ ইনভার্টার/বোর্ড প্যারালেল/জোড়া দিয়ে। এই ডকে সেই পদ্ধতির ইঞ্জিনিয়ারিং দিক, নিরাপদ উপায়, ঝুঁকি এবং টেস্ট প্ল্যান দেওয়া হলো।

## ১) ১২V-এ মূল চ্যালেঞ্জ: কারেন্ট

ধরা যাক ইনভার্টার efficiency ~85-90%। তাহলে DC side current প্রায়:

| আউটপুট পাওয়ার | 12V nominal এ আনুমানিক DC কারেন্ট (ideal) | বাস্তবে (loss ধরে) |
|---:|---:|---:|
| 2000W | ~167A | ~185–220A |
| 3000W | ~250A | ~280–330A |
| 4000W | ~333A | ~370–450A |
| 5000W | ~417A | ~460–550A |

**মানে:** ১২V-এ বড় ইনভার্টার বানানোর আসল যুদ্ধ হলো MOSFET + ট্রান্সফরমার + কেবল/বাসবার + কানেক্টর + ফিউজ + ব্যাটারি স্যাগ নিয়ন্ত্রণ।

## ২) "জোড়া/প্যারালেল" করার ৪ ধরনের উপায়

### পদ্ধতি A — একটাই কন্ট্রোলার/একটাই ট্রান্সফরমার, একাধিক MOSFET/পাওয়ার বোর্ড প্যারালেল (সবচেয়ে বাস্তবসম্মত)
এটাই সাধারণত "ছোট বোর্ড জোড়া দিয়ে বড় করা"র নিরাপদ রূপ।

**কনসেপ্ট:**
- 1টা PWM/SPWM controller (EG8010/EGS002/SG3525)
- একই gate signal থেকে একাধিক power stage চালানো
- সব power stage একই transformer-এর primary-তে যুক্ত
- DC bus common

**কেন কাজ করে:** লোড কারেন্ট এক সেট MOSFET না নিয়ে কয়েক সেট MOSFET ভাগ করে নেয়।

**শর্ত:**
- একই ধরনের MOSFET/বোর্ড ব্যবহার
- প্রতিটি MOSFET gate-এ আলাদা resistor (10–47Ω)
- Gate wiring যতটা সম্ভব সমান দৈর্ঘ্য
- Source return/kill loop কম
- প্রতিটি বোর্ড/ব্যাংকের আলাদা fuse (যাতে একটা শর্ট হলে বাকিগুলো বাঁচে)
- ভালো heatsink/airflow

### পদ্ধতি B — দুইটা সম্পূর্ণ ইনভার্টার (নিজস্ব কন্ট্রোলার+ট্রান্সফরমার) এর AC আউটপুট প্যারালেল (ঝুঁকিপূর্ণ)
এটা শুধু তখনই সম্ভব যখন দুইটা ইনভার্টার **same frequency, same phase, same voltage, same waveform** এ sync করা থাকে (master-slave/parallel kit)।

**চাইনিজ সাধারণ লো-কস্ট ইনভার্টারে এটা সাধারণত নেই।**
- দুইটার ফ্রিকোয়েন্সি/ফেজ সামান্য আলাদা হলেই একটার আউটপুট আরেকটার ওপর push করবে
- circulating current তৈরি হবে
- MOSFET/ট্রান্সফরমার গরম/উড়ে যেতে পারে

**সিদ্ধান্ত:** sync সাপোর্ট নেই এমন দুইটা সম্পূর্ণ ইনভার্টারের AC output সরাসরি জোড়া দেওয়া যাবে না।

### পদ্ধতি C — দুইটা ইনভার্টার আলাদা আলাদা লোড চালাবে (load sharing, parallel নয়)
সবচেয়ে নিরাপদ:
- ইনভার্টার-১ → কিছু লোড
- ইনভার্টার-২ → কিছু লোড
- একই ব্যাটারি ব্যাঙ্ক ব্যবহার করা যেতে পারে (কেবল/ফিউজ ঠিক থাকলে)

এটা পাওয়ার "বাড়ানো"র ব্যবহারিক বিকল্প, কিন্তু এক লোডে একসাথে নয়।

### পদ্ধতি D — এক কন্ট্রোলার + এক বড় ট্রান্সফরমার + বড় MOSFET bank (সেরা দীর্ঘমেয়াদী)
লোকাল মডিউল জোড়া দেওয়ার চেয়ে ক্লিন ডিজাইন:
- EGS002/EG8010 control
- একাধিক MOSFET parallel (proper gate resistor)
- ১২V এর জন্য বড় লো-ফ্রিকোয়েন্সি ট্রান্সফরমার
- heavy busbar

এটা আপনার "জোড়া দিয়ে বানানো" অভিজ্ঞতাকে আরো নির্ভরযোগ্য প্রোডাক্টে রূপ দেয়।

## ৩) পদ্ধতি A সঠিকভাবে করার নিয়ম (গুরুত্বপূর্ণ)

### 3.1 Gate drive
- এক controller থেকে দুই/তিন বোর্ড চালালে gate signal দুর্বল হতে পারে।
- দরকার হলে buffer/totem-pole driver বা gate driver IC ব্যবহার করুন।
- প্রতিটি MOSFET gate resistor আলাদা: `Rgate = 10–47Ω` (বোর্ড/মসফেট অনুযায়ী)।
- Gate-source এ zener (যেমন 15V) surge ক্ল্যাম্প হিসেবে ভালো।

### 3.2 Current sharing
- MOSFET গুলো ম্যাচড হলে ভালো।
- আলাদা source wiring/trace length সমান রাখলে sharing ভালো হয়।
- প্রতিটি ব্যাংকে ছোট shunt/fuse দিয়ে fault isolate করুন।

### 3.3 DC bus / wiring (১২V-এ সবচেয়ে critical)
- বাসবার ব্যবহার করুন (copper)।
- ব্যাটারি থেকে মোটা কেবল একাধিক parallel run।
- লুজ কানেকশন = গরম = ভোল্টেজ ড্রপ = MOSFET stress।
- Fuse per bank + main fuse/breaker।

উদাহরণ (rule-of-thumb, বাস্তবে cable table দেখে নিন):
- 300A continuous এর জন্য অনেক মোটা কেবল/একাধিক কেবল লাগবে; connector rating যাচাই করুন।

### 3.4 Transformer
- ১২V high power-এ primary copper খুব মোটা দরকার।
- একাধিক parallel wire ব্যবহার করা হয়।
- Center-tap symmetry জরুরি (push-pull)। asymmetry হলে DC bias → core saturation → heat।
- 3kW-5kW at 12V = বড় core (যেমন বড় toroidal/laminated EI) + adequate winding area।

### 3.5 Battery bank
- ১২V-এ 3000W মানে ব্যাটারি থেকেও 300A+ টানা।
- সঠিক Ah/CCA, কম ইন্টারনাল রেজিস্ট্যান্স, ভালো সংযোগ দরকার।
- ব্যাটারি স্যাগ হলে inverter low-voltage cutoff এ যাবে বা waveform খারাপ হবে।

## ৪) সাধারণ ভুল (যা MOSFET উড়ায়)
- AC output সরাসরি জোড়া (unsynced inverter)
- gate resistor শেয়ার করা (একটার ringing আরেকটায় যায়)
- একটি MOSFET গরম, বাকিগুলো ঠান্ডা (current sharing fail)
- পাতলা তার/লুজ লুগ
- ট্রান্সফরমার স্যাচুরেশন
- Dead-time নেই → shoot-through
- ব্যাটারি দুর্বল, লোড দিলে ভোল্টেজ পড়ে যায়

## ৫) সেফ টেস্ট প্ল্যান (জোড়া করার পর)
1. **No-load, series bulb limiter** দিয়ে চালু করুন।
2. প্রতিটি MOSFET/bank এর temperature আলাদা করে দেখুন (একটা বেশি গরম = sharing সমস্যা)।
3. Primary current waveform দেখলে ভালো; না হলে clamp meter + thermal check।
4. ধাপে ধাপে লোড: 500W → 1000W → 1500W...
5. Full load এ ৩০–৬০ মিনিট thermal soak test।
6. Cold start + heavy load surge (মোটর/ফ্রিজ) test।

## ৬) আপনার Master Solar BD ভিডিওর সাথে সম্পর্কিত টপিক
চ্যানেলে আছে: “ইনভার্টার একত্রে করে শক্তি বৃদ্ধি, পার্ট-১/২” এবং 3000W/8000W বানানোর ভিডিও। 
আপনার পরের কাজ হিসেবে: কোন ভিডিওতে কোন কানেকশন পদ্ধতি দেখানো হয়েছে (same transformer নাকি আলাদা) সেটা ভিডিও ধরে নোটে যোগ করা যাবে।

## ৭) সুপারিশ (১২V 3kW–5kW এর জন্য)
- **Best:** 1 controller + parallel MOSFET bank + 1 big 12V transformer (পদ্ধতি A/D)
- **OK:** আলাদা ইনভার্টার আলাদা লোড (পদ্ধতি C)
- **Avoid:** unsynced AC output parallel (পদ্ধতি B)

> যদি আপনি চান, আমি পরের নোটে "১২V 3000W" এর জন্য একটি practical build checklist বানাব (MOSFET count ধারণা, DC cable/busbar, fuse, transformer copper sizing guideline, test steps)।
