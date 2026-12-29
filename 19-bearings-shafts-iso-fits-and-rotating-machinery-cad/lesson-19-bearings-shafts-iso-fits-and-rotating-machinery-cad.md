# Lesson 19: Bearings, Shafts ও Fits & Clearances (ISO 286 H7/g6, Ball vs Thrust Bearing ও Preload) — মোটরের শ্যাফট কীভাবে হাজার RPM-এ ঘর্ষণ ছাড়া ও না কেঁপে ঘোরে?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে ঘূর্ণায়মান যন্ত্রে কীভাবে সঠিক Bearing নির্বাচন করতে হয়, ISO 286 (`H7/g6`, `H7/k6`, `H7/p6`) অনুযায়ী Shaft ও Housing-এর মাইক্রন-মাপের Fit ডিজাইন করতে হয় এবং কীভাবে লোড দ্বিগুণ হলে Bearing-এর আয়ু ৮ গুণ কমে যায়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-17-CAD-and-Product-Design` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 10: GD&T ও Tolerance Stack-Up](../10-gdt-tolerance-stackup-and-product-launch/lesson-10-gdt-tolerance-stackup-thermal-design-and-hardware-certification.md), [Lesson 18: CNC Machining DFM](../18-cnc-machining-dfm-toolpaths-feeds-speeds-and-workholding-cad/lesson-18-cnc-machining-dfm-toolpaths-feeds-speeds-and-workholding.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-03-Core-Science`, `Part-09-Engines-Electric-Jet-Rocket`, `Part-10-Robotics-Mechanics-Control` |
| **Audio / Visual লিংক** | [Lesson 19 অডিও স্ক্রিপ্ট](lesson-19-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** একটা সাইকেলের চাকা, সিলিং ফ্যান বা ড্রোনের `BLDC` মোটর মিনিটে হাজার হাজার বার ঘোরে—অথচ লোহা লোহায় ঘষে আগুন ধরে যায় না, আবার চাকাটা ঢিলা হয়ে খুলে পড়েও না! অন্যদিকে তুমি যদি 3D প্রিন্ট বা CNC-তে ঠিক `20.00 mm` ছিদ্রের ভেতর ঠিক `20.00 mm` রড ঢোকাতে যাও, তবে সেটি কিছুতেই ঢুকবে না অথবা ঢিলা হয়ে কাঁপবে। ইঞ্জিনিয়াররা মাত্র মানুষের চুলের অর্ধেক পুরুত্বের (`10–30 মাইক্রন`) ফাঁক বা চাপ হিসাব করে কীভাবে নিখুঁত ঘূর্ণায়মান জয়েন্ট বানান?
* **প্রচলিত ভুল ধারণা (Common Myth):** নতুন CAD ডিজাইনাররা মনে করেন, `8 mm` বিয়ারিং বসানোর জন্য ঠিক `8.00 mm` শ্যাফট আঁকলেই হলো, আর যেকোনো Ball Bearing সব দিকের ধাক্কা সামলাতে পারে। আসলে ভুল Fit দিলে বিয়ারিং চ্যাপ্টা হয়ে জ্যাম হয়ে যায়, আর ভুল ধরনের বিয়ারিং দিলে অক্ষীয় ধাক্কায় (**Axial Load**) কয়েক দিনেই সেটি ভেঙে গুঁড়ো হয়ে যায়।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো একটা ভারী বই টেবিলের ওপর দিয়ে টেনে নিয়ে যাচ্ছো—ঘষা লেগে বেশ কষ্ট হচ্ছে (**Sliding Friction**)। এবার বইটার নিচে চারটা গোল কলম বা মার্বেল রেখে ধাক্কা দাও—দেখবে এক আঙুলের টোকাতেই বইটা মসৃণভাবে গড়িয়ে চলে গেল (**Rolling Friction**)! **Bearing** হলো ঠিক সেই মার্বেলের চক্কর, যা দুটি ধাতব রিংয়ের মাঝে আটকে থেকে শ্যাফটকে বিনা ঘর্ষণে ঘোরার সুযোগ দেয়। আর **Fit** হলো জুতার মাপের মতো—খুব ঢিলা হলে হাঁটতে গেলে খুলে যাবে (**Clearance Fit**), খুব টাইট হলে পা ব্যথা করবে কিন্তু নড়বে না (**Press / Interference Fit**)।
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো খেয়াল করেছ, ফিজেট স্পিনার বা সাইকেলের চাকা একবার ঘুরিয়ে দিলে অনেকক্ষণ ধরে ঘুরতে থাকে? তোমার কী মনে হয়, এর ভেতরে থাকা ছোট ছোট ইস্পাতের বলগুলো না থাকলে চাকাটা কতক্ষণ ঘুরত?"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Sliding Friction বনাম Rolling Friction):** দুটি ধাতব তল সরাসরি ঘষা খেলে ঘর্ষণ সহগ ($\mu$) হয় প্রায় `0.15–0.30` এবং প্রচুর তাপ তৈরি হয়। একটি **Ball Bearing** এই ঘষাকে গড়ানোয় বদলে দেয়, ফলে $\mu$ নেমে আসে মাত্র `0.001–0.002`-এ—অর্থাৎ প্রায় ১০০ গুণ কম ঘর্ষণ!
2. **মৌলিক নিয়ম ২ (Radial Load বনাম Axial Load):** শ্যাফটের সাথে লম্বভাবে যে ওজন পড়ে তা হলো **Radial Load** (যেমন সাইকেলের চাকার ওজন), আর শ্যাফট বরাবর ঠেলা-টানা হলো **Axial / Thrust Load** (যেমন ড্রোনের প্রপেলারের উপরের দিকে টান বা স্ক্রু জ্যাকের চাপ)। তাই লোডের দিক অনুযায়ী Deep Groove Ball Bearing, Angular Contact Bearing, নাকি Thrust Bearing লাগবে তা ঠিক করতে হয়।
3. **মৌলিক নিয়ম ৩ (ISO 286 Hole-Basis Fits — H7/g6, H7/k6, H7/p6):** পৃথিবীর কোনো মেশিন একদম শূন্য ত্রুটিতে পার্ট বানাতে পারে না। তাই CAD ড্রয়িংয়ে **ISO 286** কোড ব্যবহার হয়। বড় হাতের অক্ষর (**Hole**, যেমন `H7`) ছিদ্রের সহনশীলতা এবং ছোট হাতের অক্ষর (**Shaft**, যেমন `g6`, `k6`, `p6`) শ্যাফটের সহনশীলতা বোঝায়।
   - **Clearance Fit (`H7/g6`):** শ্যাফট সবসময় ছিদ্রের চেয়ে একটু ছোট; সহজে ঢোকে ও ঘোরে।
   - **Transition Fit (`H7/k6`):** হালকা চাপে বা হাতের ঠেলায় নিখুঁতভাবে বসে; গিয়ার বা পুলির লোকেটিংয়ে দারুণ।
   - **Interference / Press Fit (`H7/p6`):** শ্যাফট ছিদ্রের চেয়ে কয়েক মাইক্রন বড়; হাইড্রোলিক প্রেস বা তাপ (Shrink Fit) দিয়ে বসানো হয় যাতে ঘোরার সময় একচুলও পিছলে না যায়।
4. **কারণ ও ফলাফল (Cause & Effect):** ঘূর্ণায়মান শ্যাফটের ভেতরের রিং (**Inner Race**) সাধারণত **Tight/Transition Fit** করা হয় যাতে শ্যাফটের সাথে পিছলে না যায়, আর স্থির হাউজিংয়ের বাইরের রিং (**Outer Race**) রাখা হয় হালকা **Sliding Fit** যাতে তাপমাত্রায় ধাতু প্রসারিত হলেও বিয়ারিং চাপে পড়ে আটকে না যায় (**Fixed-Floating Arrangement**)।

```mermaid
flowchart LR
    A["লোডের ধরন নির্ধারণ (Radial vs Axial)"] --> B["Bearing নির্বাচন (Deep Groove / Angular / Thrust)"]
    B --> C["ISO 286 Fit ডিজাইন (Inner: Tight, Outer: Sliding)"]
    C --> D["Axial Retention (Shoulder + Circlip / Preload)"]
    D --> E["L10 Fatigue Life যাচাই (C / P)^3"]
    E --> F["নিরাপদ ও কম্পনমুক্ত ঘূর্ণায়মান CAD Assembly"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  **ISO 281 Bearing $L_{10}$ Fatigue Life** (যে সংখ্যক ঘূর্ণনে ৯০% বিয়ারিং কোনো ফাটল ছাড়াই টিকে থাকবে, মিলিয়ন রেভোলিউশনে):
  $$L_{10} = \left( \frac{C}{P} \right)^p$$
  এখানে $C$ = Basic Dynamic Load Rating (নিউটন বা কিলোনুউটন), $P$ = Equivalent Dynamic Bearing Load, এবং সূচক $p = 3$ (Ball Bearing-এর জন্য) বা $p = \frac{10}{3}$ (Roller Bearing-এর জন্য)।
  ঘণ্টায় আয়ু ($L_{10h}$), যখন ঘূর্ণন গতি $N$ (RPM):
  $$L_{10h} = \frac{L_{10} \times 10^6}{60 \cdot N}$$
  খেয়াল করো, ঘনফল ($p=3$) থাকার কারণে তুমি যদি বিয়ারিংয়ের ওপর লোড $P$ মাত্র **২ গুণ** বাড়াও, তবে বিয়ারিংয়ের আয়ু $2^3 = 8$ গুণ কমে যাবে!

| Bearing-এর ধরন | Radial Load ক্ষমতা | Axial (Thrust) Load ক্ষমতা | সর্বোচ্চ RPM | মূল ব্যবহার |
| :--- | :--- | :--- | :--- | :--- |
| **Deep Groove Ball (`608ZZ`, `6204`)** | ভালো | মাঝারি (উভয় দিকে) | খুব বেশি | ফ্যান, `BLDC` মোটর, রোবট চাকা |
| **Angular Contact Ball** | ভালো | খুব ভালো (এক দিকে; জোড়ায় উভয় দিকে) | বেশি | CNC Spindle, হাই-স্পিড রোটার |
| **Thrust Ball Bearing** | শূন্য (নেই) | চমৎকার | কম–মাঝারি | ঘূর্ণায়মান টেবিল, জ্যাক, ক্রেন হুক |
| **Tapered Roller Bearing** | অসাধারণ | অসাধারণ | মাঝারি | গাড়ির চাকার হাব, ভারী গিয়ারবক্স |
| **Sleeve / Brass Bushing** | ভালো (কম গতিতে) | কম | কম | সস্তা খেলনা, ধীরগতির হিঞ্জ |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (Runnable Python Simulation):**

```python
# ISO 286 Shaft-Hole Fit Analyzer (Nominal 20 mm) & Bearing L10 Fatigue Life

# Standard ISO 286 deviations in micrometers (um) for 20 mm nominal diameter (18..30 mm band)
HOLE_H7 = (0.0, +21.0)  # +0 to +21 um

SHAFTS = {
    "H7/g6 (Clearance / Running Fit)": (-20.0, -7.0),
    "H7/k6 (Transition / Locational Fit)": (+2.0, +15.0),
    "H7/p6 (Interference / Press Fit)": (+22.0, +35.0),
}

print("=== ISO 286 Fit Analysis (Nominal Diameter = 20.000 mm) ===")
for name, (s_min, s_max) in SHAFTS.items():
    min_clearance = HOLE_H7[0] - s_max  # negative means interference
    max_clearance = HOLE_H7[1] - s_min
    fit_type = "Clearance" if min_clearance > 0 else ("Interference" if max_clearance < 0 else "Transition")
    print(f"{name}:")
    print(f"  Min Clearance = {min_clearance:+.1f} um | Max Clearance = {max_clearance:+.1f} um -> {fit_type}")

# Ball Bearing L10 Fatigue Life: L10 = (C / P)^3 million revolutions
# Example: 6204 Deep Groove Ball Bearing (Dynamic Load Rating C = 12.8 kN)
C_kN = 12.8
rpm = 1500.0
p_exp = 3.0  # 3 for ball bearings, 10/3 for roller bearings

print("\n=== 6204 Ball Bearing L10 Life (C = 12.8 kN, Speed = 1500 RPM) ===")
for P_kN in (1.2, 2.4):
    L10_millions = (C_kN / P_kN) ** p_exp
    L10_hours = (L10_millions * 1_000_000.0) / (60.0 * rpm)
    print(f"Radial Load P = {P_kN:.1f} kN -> L10 = {L10_millions:.1f}M revs ({L10_hours:,.0f} hours)")
```

* **যাচাইকৃত আউটপুট (Verified Output):**

```text
=== ISO 286 Fit Analysis (Nominal Diameter = 20.000 mm) ===
H7/g6 (Clearance / Running Fit):
  Min Clearance = +7.0 um | Max Clearance = +41.0 um -> Clearance
H7/k6 (Transition / Locational Fit):
  Min Clearance = -15.0 um | Max Clearance = +19.0 um -> Transition
H7/p6 (Interference / Press Fit):
  Min Clearance = -35.0 um | Max Clearance = -1.0 um -> Interference

=== 6204 Ball Bearing L10 Life (C = 12.8 kN, Speed = 1500 RPM) ===
Radial Load P = 1.2 kN -> L10 = 1213.6M revs (13,485 hours)
Radial Load P = 2.4 kN -> L10 = 151.7M revs (1,686 hours)
```

* **Edge Cases ও Failure Modes:**
  1. **Over-Constrained Shaft (তাপীয় জ্যাম):** একটি লম্বা শ্যাফটের দুই প্রান্তেই যদি দুটি বিয়ারিংকে অক্ষীয়ভাবে শক্ত করে আটকে দাও, তবে মোটর গরম হয়ে শ্যাফট মাত্র `0.1 mm` লম্বা হলেই বিয়ারিংয়ের ভেতরে ভয়াবহ অভ্যন্তরীণ চাপ তৈরি হয়ে সেটি পুড়ে যাবে। সমাধান: এক প্রান্তে **Fixed Bearing**, অন্য প্রান্তে **Floating Bearing**।
  2. **Brinelling (হাতুড়ির ভুল বাড়ি):** বিয়ারিং বসানোর সময় কখনোই বাইরের রিংয়ে বাড়ি মেরে ভেতরের রিংকে শ্যাফটে ঢোকানো যাবে না—তাতে বলগুলোর চাপে রেসওয়েতে ক্ষুদ্র গর্ত (Brinelling) হয়ে চিরতরে শব্দ ও কম্পন শুরু হবে। যে রিংয়ে Press Fit হচ্ছে, চাপ কেবল সেই রিংয়েই দিতে হবে।
  3. **Lubrication Starvation বনাম Over-Greasing:** গ্রিস না থাকলে বিয়ারিং ঘর্ষণে পুড়ে যায়, আবার ভেতরের ১০০% জায়গা গ্রিস দিয়ে ভরে দিলে উচ্চ RPM-এ গ্রিস মন্থন (Churning) হয়ে উল্টো অতিরিক্ত তাপ তৈরি হয়! সাধারণত ৩০%–৫০% ফাঁকা জায়গা গ্রিস দিয়ে ভরা হয়।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | কমদামী মেশিন নির্মাতা বনাম গ্রাহক। নির্মাতা ১০০ টাকা বাঁচাতে `Ball Bearing`-এর বদলে সস্তা `Brass Bushing` বা নকল বিয়ারিং দেন, যা ওয়ারেন্টি শেষ হওয়ার পরপরই নষ্ট হয়ে যায়। |
| **Dominant Strategy** | ডিজাইনের শুরুতেই স্ট্যান্ডার্ড কোডের বিয়ারিং (`608`, `6001`, `6204`) ও `ISO 286` টলারেন্স ব্যবহার করা, যাতে পৃথিবীর যেকোনো হার্ডওয়্যার দোকানে ১০০ টাকায় রিপ্লেসমেন্ট পার্ট পাওয়া যায়। |
| **Red-Ocean / Exploitation Trap** | 3D প্রিন্ট করা প্লাস্টিক হাউজিংয়ে সরাসরি শ্যাফট না ঘুরিয়ে একটি ৫০ টাকার `608ZZ` বিয়ারিং যোগ না করলে কয়েক ঘণ্টাতেই প্লাস্টিক গলে পুরো প্রজেক্ট নষ্ট হয়ে যায়। |
| **Second-Order Effects** | নিখুঁত Bearing ও Fit পুরো যন্ত্রের শব্দ, কম্পন ও বিদ্যুৎ খরচ কমিয়ে দেয়—যা ব্যাটারি-চালিত রোবট ও ড্রোনের ফ্লাইট টাইম সরাসরি বাড়ায়। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

প্রকৌশলে **ইহসান (Ihsan)** বা কাজের নিখুঁত মান শুধু বাইরের সৌন্দর্যে নয়, বরং ভেতরের অদৃশ্য অংশেও—যেমন একটি বিয়ারিংয়ের ভেতরে ২০ মাইক্রনের সঠিক Fit। কেউ বাইরে থেকে দেখতে না পেলেও ভেতরের অংশে ফাঁকি না দেওয়াই একজন সৎ প্রকৌশলীর আমানতদারিতা। ঠিক যেমন একটি ভারী চাকা একা ঘর্ষণ সামলাতে পারে না কিন্তু ছোট ছোট বলগুলো মিলেমিশে ভার ভাগ করে নিলে বিশাল বোঝাও হালকা হয়ে যায়, তেমনি পরিবার ও সমাজে দায়িত্ব ভাগ করে নিলে কঠিন কাজও সহজ ও টেকসই হয়।

## ৭. Ultra-Creativity & Cross-Domain Synthesis (ESP ও নতুন উদ্ভাবন)

* **ESP স্মার্ট অ্যানিমোমিটার (বাতাসের গতিমাপক) বা ক্যামেরা প্যান-টিল্ট রিগ:** তুমি FreeCAD-এ একটি `608ZZ` বিয়ারিং (`OD = 22 mm`, `ID = 8 mm`, `Width = 7 mm`)-এর জন্য `22.15 mm` (FDM 3D প্রিন্ট ক্লিয়ারেন্সসহ) হাউজিং পকেট ও `1.5 mm` রিটেইনিং লিপ ডিজাইন করো। এর ভেতর দিয়ে `8 mm` শ্যাফটে একটি ছোট চুম্বক বসিয়ে পাশে `ESP`-এর সাথে একটি `Hall-Effect Sensor` জুড়ে দিলে বিনা ঘর্ষণে বছরের পর বছর নিখুঁত বাতাসের গতি মাপা যাবে!
* **ক্রস-ডোমেইন সংযোগ:** `Part-03`-এর ঘর্ষণ বল, `Part-11`-এর ড্রোন `BLDC` মোটর বিয়ারিং ও কম্পন দমন এবং `Part-16`-এর অ্যাকুস্টিক প্রেডিক্টিভ মেইনটেন্যান্স (ভাঙা বিয়ারিংয়ের শব্দ চেনা) সরাসরি এই অধ্যায়ের সাথে যুক্ত।

## ৮. Build-from-Scratch Challenge (হাতে-কলমে চ্যালেঞ্জ ও ৳০ হোম এক্সপেরিমেন্ট)

* **৳০ হোম এক্সপেরিমেন্ট ("Sliding বনাম Rolling Friction ল্যাব"):**
  ১. একটি ভারী বই টেবিলের ওপর রেখে এক আঙুল দিয়ে ঠেলে দেখো কতটা শক্তি লাগে (Sliding Friction)।
  ২. এবার বইটার নিচে সমান্তরালে ৩–৪টি গোল কলম বা পেন্সিল বসিয়ে একই আঙুল দিয়ে হালকা টোকা দাও। পার্থক্যটা নিজের হাতে অনুভব করো!
  ৩. এবার একটি কলমের ক্যাপ খুলে ও লাগিয়ে দেখো কোন জায়গাটা ঢিলা (**Clearance Fit**), আর শেষের ২ মিলিমিটারে যেখানে "ক্লিক" করে আটকে যায় সেটি কীভাবে হালকা **Interference/Snap Fit** তৈরি করে।
* **CAD ও প্রোগ্রামিং চ্যালেঞ্জ:** ওপরের Python কোডে `6204` বিয়ারিংয়ের ওপর লোড `P_kN = 0.6` এবং `P_kN = 3.6` বসিয়ে রান করো এবং দেখো $L_{10}$ আয়ু কীভাবে নাটকীয়ভাবে বদলে যায়। এরপর FreeCAD-এ একটি `22 mm` বিয়ারিং হাউজিং ব্লক আঁকো যাতে নিচে `19 mm` স্টেপ (Shoulder) থাকে।
* **Feynman Test:** "একটি বিয়ারিংয়ের ওপর ওজন দ্বিগুণ করলে তার আয়ু কেন অর্ধেক না হয়ে ৮ গুণ কমে যায়?"—এটি সহজ উদাহরণসহ কাউকে ২ মিনিটে বুঝিয়ে বলো।

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

১. **ISO 286-এ `H7/g6` এবং `H7/p6`-এর মধ্যে মূল পার্থক্য কী?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
`H7/g6` হলো Clearance Fit, যেখানে শ্যাফট সবসময় ছিদ্রের চেয়ে ছোট থাকে এবং সহজে ঘুরতে পারে। অন্যদিকে `H7/p6` হলো Interference (Press) Fit, যেখানে শ্যাফট ছিদ্রের চেয়ে কয়েক মাইক্রন বড় থাকে এবং প্রেস করে শক্তভাবে বসানো হয় যাতে পিছলে না যায়।
</details>

২. **একটি লম্বা শ্যাফটের দুই প্রান্তেই কেন Fixed Bearing বসানো বিপজ্জনক?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
মোটর বা মেশিন চললে শ্যাফট গরম হয়ে দৈর্ঘ্যে সামান্য প্রসারিত হয়। দুই প্রান্তই অক্ষীয়ভাবে শক্ত করে আটকানো থাকলে শ্যাফট বাড়ার জায়গা পায় না এবং বিয়ারিংয়ের ওপর প্রচণ্ড অভ্যন্তরীণ চাপ তৈরি হয়ে বিয়ারিং জ্যাম বা নষ্ট হয়ে যায়। তাই এক প্রান্ত Fixed এবং অন্য প্রান্ত Floating রাখা হয়।
</details>

৩. **Ball Bearing-এর লোড দ্বিগুণ করলে $L_{10}$ আয়ু কত গুণ কমে যায়?**
<details>
<summary>উত্তর দেখতে ক্লিক করো</summary>
Ball Bearing-এর $L_{10} = (C/P)^3$ সূত্র অনুযায়ী লোড $P$ দ্বিগুণ হলে আয়ু $(1/2)^3 = 1/8$ অংশে নেমে আসে, অর্থাৎ ৮ গুণ কমে যায়।
</details>

## ১০. Mastery Checklist ও Navigation

- [ ] আমি Radial ও Axial লোড আলাদা করে সঠিক Bearing নির্বাচন করতে পারি।
- [ ] আমি `H7/g6`, `H7/k6` এবং `H7/p6` Fit-এর অর্থ ও ব্যবহার জানি।
- [ ] আমি ওপরের Python কোড চালিয়ে ISO 286 Fit এবং `6204` বিয়ারিংয়ের $L_{10}$ আয়ু যাচাই করেছি।
- [ ] আমি ৳০ হোম এক্সপেরিমেন্টে Sliding বনাম Rolling Friction হাতে-কলমে পরীক্ষা করেছি।

| আগের অধ্যায় | মাস্টার সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 18: CNC Machining DFM](../18-cnc-machining-dfm-toolpaths-feeds-speeds-and-workholding-cad/lesson-18-cnc-machining-dfm-toolpaths-feeds-speeds-and-workholding.md) | [Part 17 README](../README.md) | আসছে (Lesson 20) |
