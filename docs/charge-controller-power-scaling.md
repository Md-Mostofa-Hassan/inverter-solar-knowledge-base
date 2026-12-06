# চার্জ কন্ট্রোলারের শক্তি/ক্ষমতা বৃদ্ধি (Power Scaling)

> লক্ষ্য: existing PWM/MPPT controller এর কারেন্ট/পাওয়ার ক্ষমতা নিরাপদে বাড়ানো।

## ১) আগে বুঝুন লিমিট কোথায়
ক্ষমতা বাড়াতে হলে সব bottleneck একসাথে ধরতে হবে:
- MOSFET (heat, Rds(on), switching loss)
- Inductor (saturation, copper loss)
- Diode ( conduction loss / reverse recovery)
- Capacitor (ripple current)
- Shunt/current sensor range
- PCB trace / wire gauge / connector
- Heatsink / airflow
- Firmware current limit

শুধু MOSFET বদলালে বেশিরভাগ সময় inductor স্যাচুরেট হয়ে বা PCB গরম হয়ে সমস্যা হয়।

## ২) MOSFET Parallel করার নিয়ম (সবচেয়ে common)
- একই মডেল/ব্যাচের MOSFET ব্যবহার করুন।
- **প্রতিটি MOSFET-এর gate-এ আলাদা gate resistor** দিন (যেমন 10-47Ω) — gate ringing/oscillation কমায়।
- Source return möglichst symmetric রাখুন (current sharing ভালো হয়)।
- MOSFET গুলো একই heatsink-এ সমানভাবে লাগান, thermal coupling ভালো রাখুন।
- Gate driver যথেষ্ট শক্তিশালী হতে হবে (মোট gate charge বাড়বে)।

## ৩) Inductor আপগ্রেড
- Peak current = Iout + (ripple/2) (buck এর জন্য)।
- Inductor এর **saturation current (Isat)** অবশ্যই peak current এর উপরে মার্জিনসহ হতে হবে।
- কোর স্যাচুরেট হলে কারেন্ট হঠাৎ বেড়ে MOSFET উড়ে যেতে পারে।
- মোটা वायर/low DCR কপার লস কমায়।

## ৪) Capacitor/Filter
- Input/output capacitor এর ripple current rating চেক করুন।
- Low ESR electrolytic + ceramic parallel ভালো ফল দেয়।
- Voltage derating রাখুন (e.g. 25V cap in 12V system ok, but margin helpful)।

## ৫) Current Sensing / Firmware
- শান্ট রেজিস্টরের wattage বাড়ান (P = I^2 * R)।
- শান্ট ভ্যালু বদলালে amplifier gain/firmware calibration আপডেট করতে হবে।
- Current limit firmware-এ সেট আছে কি না দেখুন (LibreSolar/FUGU firmware-এ আছে)।
- Over-temp derating যোগ করুন (NTC + firmware)।

## ৬) তাপ (Thermal)
- Heatsink size বাড়ান, thermal paste/pad সঠিকভাবে ব্যবহার করুন।
- ফ্যান কন্ট্রোল (temperature-based) যোগ করা যায়।
- MOSFET case temperature লোড টেস্টে মাপুন।

## ৭) উদাহরণ চিন্তা (ধারণা)
- 20A MPPT কে 40A করতে চাইলে: MOSFET parallel (2x), inductor higher Isat, thicker traces/wires, shunt recal, firmware limit change, better heatsink — সব লাগবে।
- 12V 20A = 240W, 12V 40A = 480W (battery side)। কেবল/ফিউজ/কানেক্টরও আপগ্রেড দরকার।

## ৮) টেস্ট পরিকল্পনা
1. Current-limited supply দিয়ে no-load test।
2. Low load (10-20%) দিয়ে waveform/temperature দেখুন।
3. ধাপে ধাপে লোড বাড়ান।
4. Continuous load এ 30-60 মিনিট thermal test।
5. Battery charge profile (CC/CV cutoff) verify করুন।
