# ইনভার্টার রিপেয়ার/সার্ভিসিং গাইড (প্র্যাকটিক্যাল)

> সতর্কতা: ইনভার্টারে উচ্চ DC (12/24/48V, high current) এবং AC (220V+) থাকে। কাজের আগে ব্যাটারি/মেইন ডিসকানেক্ট করুন, ক্যাপাসিটর ডিসচার্জ করুন, আইসোলেটেড টুল ব্যবহার করুন।

## ১) সাধারণ সিম্পটম → সম্ভাব্য কারণ

| সিম্পটম | সম্ভাব্য কারণ | প্রথমে যা চেক করবেন |
|---|---|---|
| একদম চালু হয় না / নো আউটপুট | ফিউজ উড়ে গেছে, DC ইনপুট নেই, MOSFET শর্ট, কন্ট্রোলার IC/DC-DC সাপ্লাই নেই | ফিউজ, ব্যাটারি ভোল্টেজ, ইনপুট রিভার্স প্রটেকশন, MOSFET D-S শর্ট |
| চালু হয় কিন্তু আউটপুট নেই | গেট ড্রাইভ নেই, oscillator/PWM IC কাজ করছে না, ট্রান্সফরমার ওপেন | SG3525/EG8010 Vcc, oscillation, gate signal, transformer primary |
| লো আউটপুট ভোল্টেজ | ব্যাটারি দুর্বল, ফিডব্যাক ভুল, duty কম, ট্রান্সফরমার ট্যাপ/টার্ন সমস্যা | ব্যাটারি লোডে ভোল্টেজ, feedback resistor/divider, gate amplitude |
| লোড দিলে বন্ধ/প্রটেকশন | ওভারলোড, শর্ট, current sense ভুল, ব্যাটারি স্যাগ, দুর্বল MOSFET | কারেন্ট সেন্স শান্ট/অপ-অ্যাম্প, ওভারলোড সেটিং, ব্যাটারি কেবল |
| টিকটিক/বাজ শব্দ | ট্রান্সফরমার লুজ, ফ্রিকোয়েন্সি অস্থির, protection oscillation, loose connection | মেকানিক্যাল ফিট, frequency, feedback loop, relay chatter |
| ফ্যানে গো গো/নয়েজ | ফ্যান বেয়ারিং, PWM control issue, low voltage to fan | ফ্যান 12V সরাসরি টেস্ট, কন্ট্রোলার PWM |
| MOSFET বারবার উড়ে যায় | গেট ড্রাইভ দুর্বল, dead-time নেই/কম, overload, snubber নেই, bad transformer | gate resistor/zener, shoot-through, snubber, transformer shorted turns |
| রিলে খারাপ/চ্যাটার | রিলে কয়েল/কন্টাক্ট জ্বলা, ड्राइভার transistor দুর্বল, low DC | রিলে 12V টেস্ট, driver transistor, flyback diode |

## ২) ধাপেধাপে সার্ভিসিং চেকলিস্ট

### ধাপ A: ভিজ্যুয়াল/বেসিক
- পোড়া অংশ, ফোলা ক্যাপাসিটর, ক্র্যাক solder joint, কার্বন জমা দেখুন।
- ফিউজ/পলিসুইচ/নেগেটিভ লাইন চেক করুন।

### ধাপ B: পাওয়ার সেকশন (ব্যাটারি সাইড)
- MOSFET (D-S) শর্ট টেস্ট (মাল্টিমিটার ডায়োড মোডে)।
- শান্ট রেজিস্টর, ইনপুট ক্যাপাসিটর ESR/শর্ট।
- রিভার্স পোলারিটি ডায়োড/MOSFET।

### ধাপ C: কন্ট্রোল সেকশন
- PWM/Driver IC সাপ্লাই: SG3525 (pin 13 Vc/15 Vin), EG8010/EGS002 বোর্ডের 5V/12V।
- Oscillator চলছে কি না (frequency/RT-CT বা crystal)।
- Gate drive আউটপুট আছে কি না (oscilloscope থাকলে best; না থাকলে logic probe/অনুভব অনুযায়ী)।
- Dead-time সঠিক আছে কি না (H-bridge/Push-pull এ shoot-through रोकতে জরুরি)।

### ধাপ D: ট্রান্সফরমার/আউটপুট
- Primary/secondary continuity।
- শর্টেড টার্ন সন্দেহ হলে no-load current বেশি লাগে, MOSFET গরম হয়।
- Output rectifier/filter (যদি HF DC stage থাকে), AC filter inductor/cap।

### ধাপ E: প্রটেকশন/ফিডব্যাক
- Over-current sense (shunt → op-amp/ comparator)।
- Over/under voltage sense।
- Feedback divider/optocoupler (যদি থাকে)।

## ৩) দরকারি টুল
- মাল্টিমিটার (True RMS ভালো), ক্ল্যাম্প মিটার (DC clamp হলে inverter current দেখা সহজ)।
- DC power supply / current-limited bench supply (first power-up safe)।
- Oscilloscope (gate signal/dead-time দেখার জন্য আদর্শ)।
- Soldering iron/hot air, flux, desoldering wick।
- ESR meter (ঐচ্ছিক কিন্তু কাজে লাগে)।
- Dummy load (bulb/heater/resistive load)।

## ৪) নিরাপদ পাওয়ার-আপ পদ্ধতি
1. প্রথমে MOSFET শর্ট নেই নিশ্চিত করুন।
2. Series bulb limiter (60-100W) দিয়ে প্রথম পাওয়ার-আপ করুন।
3. No-load current abnormal হলে সাথে সাথে বন্ধ।
4. Gate waveform/dead-time verify করার পর ফুল লোডে যান।

## ৫) Master Solar BD ভিডিও টপিক ম্যাপ (রিপেয়ারের সাথে মিল)
- "টিকটিকির জন্য খারাপ হয়েছে" → protection oscillation / feedback / load sensing
- "ফ্যানে গো গো নয়েজ" → fan supply/control
- "অটোকাট সহ সার্ভিসিং" → overload/low-battery cutoff setting
- "মডিউল খারাপ" → driver module replacement/repair
- "রিলে খারাপ" → relay/driver section
- "নরমাল ইনভাটার কে হাইব্রিড..." → conversion/modification planning
