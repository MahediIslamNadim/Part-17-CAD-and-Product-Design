# Lesson 18: CNC Machining DFM (Internal Radii, 3-Axis vs 5-Axis, Feeds & Speeds ও Workholding) — ধাতুর ব্লক কেটে মাইক্রন-নিখুঁত রোবট পার্ট বানানোর ইঞ্জিনিয়ারিং

> **এক লাইনের মূল কথা:** Subtractive Manufacturing বা CNC মেশিনিংয়ের বাস্তব ফিজিক্স — গোলাকার End Mill-এর সীমাবদ্ধতা, Internal Corner Radius, Cavity $L/D$ অনুপাত, Feeds & Speeds গণনা এবং Workholding কৌশল আয়ত্ত করে ৯ গুণ দ্রুত ও সাশ্রয়ী রোবোটিক মেটাল পার্ট CAD-এ ডিজাইন করার দক্ষতা অর্জন করবে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-17-CAD-and-Product-Design` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | ৪৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 17: Injection Molding CAD](../17-injection-molding-draft-angles-undercuts-and-mold-flow/lesson-17-injection-molding-draft-angles-undercuts-and-mold-flow.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-03-Core-Science`, `Part-09-Robotics-and-Mechatronics`, `Part-05-Game-Theory-and-World` |
| **Audio / Visual লিংক** | [প্লেইন-টেক্সট বাংলা অডিও স্ক্রিপ্ট](./lesson-18-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** তুমি FreeCAD বা Fusion 360-এ দারুণ একটি অ্যালুমিনিয়াম ড্রোন মোটর মাউন্ট ডিজাইন করলে, যার ভেতরের পকেটের কোণাগুলো একদম সূচালো ৯০ ডিগ্রি! এরপর ফাইলটি CNC ফ্যাক্টরিতে পাঠালে তারা বিল চাইলো ১৫,০০০ টাকা, অথচ তোমার বন্ধু প্রায় একই পার্টের ভেতরের কোণায় মাত্র ৩.৫ মিলিমিটারের গোল বাঁক (Fillet) দিয়ে বিল পেলো মাত্র ২,০০০ টাকা! সামান্য ৪টি কোণা একটু গোল করায় দাম প্রায় ৮ গুণ কমে গেল কেন?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই ভাবেন, "CAD সফটওয়্যারে যা আঁকা যায়, CNC মেশিন তা অবিকল কেটে ফেলতে পারে — যেমন 3D প্রিন্টার পারে।" বাস্তবে CNC হলো ঘূর্ণায়মান গোলাকার কাটার (Cylindrical End Mill) দিয়ে ধাতু খোদাই করার প্রক্রিয়া; একটি গোল ড্রিল বিট দিয়ে কখনোই ভেতরের কোণা সূচালো ৯০ ডিগ্রি কাটা সম্ভব নয়!

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো তোমাকে একটি গোল চামচ বা পেনসিলের পেছন দিক দিয়ে একটা সাবানের ভেতর চারকোণা গর্ত খুঁড়তে বলা হলো। তুমি যতই চেষ্টা করো, গর্তের ভেতরের চারটি কোণা কখনোই একদম ছুঁচালো হবে না — চামচটা গোল বলে কোণাগুলো একটু গোলই থেকে যাবে! আর তুমি যদি খুব সরু একটা টুথপিক দিয়ে গভীর গর্ত খুঁড়তে যাও, তবে টুথপিকটা মট করে ভেঙে যাবে। CNC মেশিনের কাটারও ঠিক ওই গোল চামচ আর টুথপিকের মতোই!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো গোল রঙ-পেনসিল দিয়ে একটা বাক্সের ভেতরের কোণা পুরোপুরি ছুঁতে চেষ্টা করেছ? পেনসিলটা গোল বলে একদম কোণার মাথায় পৌঁছানো যায় না, তাই না? বড় বড় অ্যারোপ্লেন আর রোবটের ধাতব পার্ট যে মেশিন কাটে, তার ব্লেডও গোল! তাই বুদ্ধিমান ইঞ্জিনিয়াররা আঁকার আগেই কোণাগুলো একটু গোল করে ডিজাইন করেন।"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Internal Corner Radius > Tool Radius):** CNC End Mill একটি ঘূর্ণায়মান সিলিন্ডার। তাই কোনো পকেটের ভেতরের কোণার ব্যাসার্ধ ($R_{\text{corner}}$) কাটারের ব্যাসার্ধের ($R_{\text{tool}}$) চেয়ে অন্তত ১০–১৫% বড় রাখতে হয় ($R_{\text{corner}} \ge 1.15 \times R_{\text{tool}}$)। যদি ভেতরে একটি চারকোণা স্কয়ার পার্ট বসাতেই হয়, তবে কোণায় **Dogbone** বা **T-Bone Relief** দেওয়া হয়।
2. **মৌলিক নিয়ম ২ (Cavity Depth-to-Diameter Ratio, $L/D \le 4$):** কাটার যত সরু ও লম্বা হয়, তার দৃঢ়তা (Stiffness) ব্যাসের চতুর্থ ঘাতের ($D^4$) সাথে কমে যায়! $L/D > 4$ হলে ধাতু কাটার সময় ভয়াবহ কম্পন (**Chatter**) শুরু হয় এবং টুল ভেঙে যায়।
3. **কারণ ও ফলাফল (Cause & Effect):** CAD-এ ভেতরের কোণা খুব ছোট (`R=1 mm`) দিলে মেশিনিস্ট বাধ্য হয়ে অতি সরু (`2 mm`) কাটার ব্যবহার করেন। এতে প্রতি মিনিটে ধাতু কাটার হার (MRR) ৯ গুণ কমে যায়, মেশিনের সময় ও খরচ আকাশছোঁয়া হয়ে যায়! আর ৩-অক্ষ (3-Axis) মেশিনে পার্টের প্রতিটি নতুন দিক কাটতে নতুন করে বাঁধতে (**Workholding Setup**) হয়, যা খরচ বাড়ায়।

```mermaid
flowchart LR
    A["3D CAD মডেল (DFM চেক)"] --> B["Internal Radius ও L/D অনুপাত যাচাই"]
    B --> C["CAM সফটওয়্যার (Toolpath ও Feeds/Speeds)"]
    C --> D["Workholding (Vise / Soft Jaws-এ আটকানো)"]
    D --> E["CNC Milling (Roughing -> Finishing)"]
    E --> F["QC মাপজোখ (Caliper / CMM)"]
    F -- "Chatter বা মাপ ভুল" --> B
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  ১. **Spindle Speed (RPM):** ধাতুর অনুমোদিত কাটিং বেগ $V_c$ (মিটার/মিনিট) এবং কাটারের ব্যাস $D$ (মিমি) হলে:
  $$N = \frac{1000 \cdot V_c}{\pi \cdot D}$$
  ২. **Feed Rate ($F$, মিমি/মিনিট):** কাটারের দাঁতের সংখ্যা $z$ (Flutes) এবং প্রতি দাঁতে কাটা চিপের পুরুত্ব $f_z$ (Chip Load) হলে:
  $$F = N \cdot z \cdot f_z$$
  ৩. **Material Removal Rate (MRR, $\text{cm}^3/\text{min}$):** রেডিয়াল কাটিং প্রস্থ $a_e$ ও গভীরতা $a_p$ হলে:
  $$\text{MRR} = \frac{a_e \cdot a_p \cdot F}{1000}$$

* **CNC মেশিন ও টুলিং তুলনামূলক টেবিল:**

| বৈশিষ্ট্য | 3-Axis CNC Mill | 5-Axis CNC Mill | CNC Lathe (Turning) |
| :--- | :--- | :--- | :--- |
| **চলাচলের অক্ষ** | $X, Y, Z$ (রৈখিক) | $X, Y, Z + A, B$ (ঘূর্ণায়মান) | $X, Z$ (বস্তু ঘোরে, টুল স্থির) |
| **কোন পার্টের জন্য সেরা** | প্লেট, ব্র্যাকেট, ESP কেসিং | ড্রোন ইমপেলার, জটিল এরোস্পেস পার্ট | শ্যাফট, বুশিং, মোটর বেল |
| **Setup খরচ** | কম (প্রতি নতুন দিক = নতুন Setup) | বেশি (কিন্তু ১ Setup-এ সব দিক) | সবচেয়ে কম (সিলিন্ড্রিক্যাল পার্ট) |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (যাচাইকৃত Python DFM ও Machining Time ক্যালকুলেটর):**

```python
import math

def cnc_pocket_estimate(name, tool_d_mm, flutes, vc_m_min, chip_load_mm, pocket_depth_mm, volume_cm3):
    rpm = (1000.0 * vc_m_min) / (math.pi * tool_d_mm)
    feed_mm_min = rpm * flutes * chip_load_mm
    # আদর্শ রেডিয়াল এনগেজমেন্ট = 0.4*D, অ্যাক্সিয়াল ডেপথ = 0.5*D
    ae = 0.4 * tool_d_mm
    ap = 0.5 * tool_d_mm
    mrr_cm3_min = (ae * ap * feed_mm_min) / 1000.0
    ld_ratio = pocket_depth_mm / tool_d_mm
    time_min = volume_cm3 / mrr_cm3_min
    risk = "HIGH CHATTER/BREAKAGE" if ld_ratio > 4.0 else "SAFE DFM"
    print(f"{name}: D={tool_d_mm}mm | RPM={rpm:.0f} | Feed={feed_mm_min:.0f} mm/min | MRR={mrr_cm3_min:.2f} cm3/min | L/D={ld_ratio:.1f} ({risk}) | Time={time_min:.1f} min")
    return time_min

# Aluminum 6061 পকেট: 24 mm গভীর, 60 cm3 ধাতু কাটতে হবে
t_bad = cnc_pocket_estimate("Bad CAD (R=1.0mm) ", tool_d_mm=2.0, flutes=3, vc_m_min=180, chip_load_mm=0.015, pocket_depth_mm=24.0, volume_cm3=60.0)
t_good = cnc_pocket_estimate("DFM CAD (R=3.5mm) ", tool_d_mm=6.0, flutes=3, vc_m_min=180, chip_load_mm=0.045, pocket_depth_mm=24.0, volume_cm3=60.0)
print(f"Time Saved with DFM Corner Radius: {t_bad/t_good:.1f}x faster ({t_bad - t_good:.1f} min saved per part!)")
```

* **যাচাইকৃত আউটপুট (Verified Output):**
```text
Bad CAD (R=1.0mm) : D=2.0mm | RPM=28648 | Feed=1289 mm/min | MRR=1.03 cm3/min | L/D=12.0 (HIGH CHATTER/BREAKAGE) | Time=58.2 min
DFM CAD (R=3.5mm) : D=6.0mm | RPM=9549 | Feed=1289 mm/min | MRR=9.28 cm3/min | L/D=4.0 (SAFE DFM) | Time=6.5 min
Time Saved with DFM Corner Radius: 9.0x faster (51.7 min saved per part!)
```

* **Edge Cases ও Failure Modes:**
  1. **Thin Wall Chatter:** অ্যালুমিনিয়ামের দেয়াল $0.8\text{ mm}$-এর চেয়ে পাতলা হলে কাটিং ফোর্সে দেয়াল কাঁপতে থাকে ও বেঁকে যায়।
  2. **Rubbing instead of Cutting:** Feed Rate খুব কম হলে কাটার ধাতু না কেটে ঘষতে থাকে (Rubbing), ফলে অ্যালুমিনিয়াম গলে কাটারের গায়ে জমে (Built-Up Edge) টুল ভেঙে দেয়।
  3. **Undercuts:** সাধারণ 3-Axis টুল ওপর থেকে নিচে নামে; দেয়ালের ভেতর লুকানো খাঁজ থাকলে স্পেশাল T-Slot কাটার বা 5-Axis মেশিন লাগে।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | ডিজাইনার চায় সুন্দর ও হালকা পার্ট; CNC শপ চায় কম Setup সময় ও টুল না ভাঙুক; ক্রেতা চায় কম দাম। |
| **Dominant Strategy** | ডিজাইন পর্যায়েই DFM (Design for Manufacturing) মেনে চলা — যেমন ৩টি ফ্ল্যাট ফেস রাখা যাতে সাধারণ Vise-এ সহজে আটকানো যায় এবং `R >= 3.5 mm` দেওয়া। |
| **Red-Ocean / Exploitation Trap** | অপ্রয়োজনীয়ভাবে পুরো পার্টে `±0.01 mm` টলারেন্স লিখে দিলে ফ্যাক্টরি ৫ গুণ দাম চায়, অথচ হয়তো শুধু বিয়ারিং বসার ছিদ্রটাতেই সূক্ষ্ম টলারেন্স দরকার ছিল! |
| **Second-Order Effects** | ভালো DFM জানলে তুমি নিজেই প্রোটোটাইপের খরচ ৮০% কমিয়ে দ্রুত নতুন ভার্সন বাজারে আনতে পারবে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** ধাতব ব্লক কেটে যখন অপ্রয়োজনীয় অংশ (Chips) ফেলে দেওয়া হয়, তখনই ভেতরের আসল শক্তিশালী কাঠামো বেরিয়ে আসে। মানুষের চরিত্রও তেমন — অহংকার, অলসতা আর অন্যায়ের বাড়তি অংশ ছেঁটে ফেললে ভেতরের আসল নৈতিক রূপ প্রকাশিত হয়।
* **নৈতিক সীমারেখা (Red Lines):** অপচয় (ইসরাফ) এড়ানো ইসলামি নীতি। অযথা বড় ধাতব ব্লক থেকে ৯৫% ধাতু চিপস বানিয়ে নষ্ট না করে রিসাইকেলযোগ্য অ্যালুমিনিয়াম ব্যবহার ও Nesting/Sheet-Metal বিকল্প ভাবা একজন দায়িত্বশীল ইঞ্জিনিয়ারের কর্তব্য।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি কি আমার ডিজাইনে শুধু সৌন্দর্যের জন্য অন্যের (মেশিনিস্ট বা কারিগরের) অযথা কষ্ট ও সম্পদের অপচয় বাড়াচ্ছি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** ভাস্কর মাইকেলঅ্যাঞ্জেলো বলেছিলেন, *"পাথরের ভেতর মূর্তি আগে থেকেই আছে, আমি শুধু বাড়তি পাথরটুকু সরিয়ে দিই।"* CNC Machining হলো সেই ভাস্কর্যের ডিজিটাল ও গাণিতিক রূপ, আর 3D Printing (Additive) হলো কুমারের মাটি জোড়া দিয়ে পাত্র বানানোর রূপ!
* **ESP ও হার্ডওয়্যার সংযোগ:** একটি **ESP** বোর্ডের জন্য হেভি-ডিউটি ওয়াটারপ্রুফ CNC অ্যালুমিনিয়াম কেসিং বানালে অ্যালুমিনিয়াম নিজেই হিটসিঙ্ক (Heatsink) হিসেবে কাজ করে! তবে মনে রাখতে হবে, অ্যালুমিনিয়াম Wi-Fi সিগন্যাল ব্লক করে (Faraday Cage), তাই CNC কেসিংয়ে অ্যান্টেনার জন্য একটি SMA কানেক্টর হোল বা প্লাস্টিক উইন্ডো ডিজাইন করতে হয়।
* **"What If?" চ্যালেঞ্জ:** কী হবে যদি তুমি একটি কম-খরচের **ESP** কন্ট্রোলার ও ৩টি স্টেপার মোটর দিয়ে কাঠ ও অ্যাক্রিলিক কাটার জন্য নিজস্ব ডেস্কটপ মিনি-CNC রাউটার তৈরি করো?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও Feynman Test):** একটি পুরনো কাপড় কাচার সাবান (বা নরম আলু) এবং দুটি জিনিস নাও — একটি মোটা গোল মার্কারের ঢাকনা আর একটি সরু টুথপিক। সাবানের ভেতর গোল ঢাকনা দিয়ে চারকোণা গর্ত করার চেষ্টা করে দেখো ভেতরের কোণাগুলো কেমন গোল হয়ে যায় (Internal Radius)। এরপর টুথপিক দিয়ে গভীর গর্ত খুঁড়তে গিয়ে দেখো সেটি কীভাবে বাঁকে বা ভেঙে যায় ($L/D$ অনুপাত)। এবার ৫ বছরের শিশুকে গল্পটা বলে **Feynman Test** পাস করো।
2. **Level 2–3 (Builder / Engineer):** FreeCAD-এ একটি `60 mm x 60 mm x 20 mm` অ্যালুমিনিয়াম মোটর মাউন্ট আঁকো যেখানে প্রতিটি ভেতরের পকেটে `R = 3.5 mm` ফিলেট থাকবে এবং কোনো `L/D > 4` গর্ত থাকবে না। এরপর উপরের Python কোডটি Stainless Steel 304 (`Vc = 60 m/min`, `chip_load = 0.025 mm`) দিয়ে চালিয়ে দেখো সময় কতগুণ বাড়ে!
3. **PhD+ (Research & Invention):** High-Speed Machining (HSM)-এর **Trochoidal Milling** টুলপাথ কীভাবে রেডিয়াল এনগেজমেন্ট কমিয়ে ($a_e \approx 0.1 D$) কিন্তু অ্যাক্সিয়াল গভীরতা বাড়িয়ে ($a_p \approx 2 D$) তাপ কমায় এবং টুলের আয়ু ৩ গুণ বাড়ায় তা গাণিতিকভাবে বিশ্লেষণ করো।

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. CNC পকেটের ভেতরের কোণা কেন একদম ৯০ ডিগ্রি সূচালো বানানো যায় না, আর বক্স-আকৃতির পার্ট বসাতে হলে কী সমাধান ব্যবহার করা হয়?
<details>
<summary>উত্তর দেখো</summary>
কারণ CNC End Mill একটি ঘূর্ণায়মান গোল সিলিন্ডার, তাই কোণায় অন্তত টুলের ব্যাসার্ধের সমান গোল বাঁক থেকে যায়। বক্স-আকৃতির পার্ট বসাতে হলে কোণায় Dogbone বা T-Bone Relief কাট দেওয়া হয়।
</details>

2. উপরের Python সিমুলেশনে ভেতরের কোণার ব্যাসার্ধ `1.0 mm` থেকে `3.5 mm` করায় মেশিনিং সময় ৫৮.২ মিনিট থেকে ৬.৫ মিনিটে (৯ গুণ দ্রুত) নেমে এলো কেন?
<details>
<summary>উত্তর দেখো</summary>
কারণ `3.5 mm` ব্যাসার্ধ দেওয়ায় `2 mm` কাটারের বদলে ৩ গুণ মোটা `6 mm` কাটার ব্যবহার করা গেছে। এতে রেডিয়াল প্রস্থ ($a_e$) ও কাটিং গভীরতা ($a_p$) উভয়ই ৩ গুণ বেড়ে Material Removal Rate ($3 \times 3 = 9$ গুণ) বেড়ে গেছে।
</details>

3. একটি 3-Axis CNC মেশিনে পার্ট ডিজাইন করার সময় সবচেয়ে বড় খরচ বাড়ানোর কারণ কোনটি?
<details>
<summary>উত্তর দেখো</summary>
অতিরিক্ত Setup (পার্ট বারবার খুলে ভিন্ন কোণে আটকানো), অতি সরু ও গভীর পকেট ($L/D > 4$), এবং অপ্রয়োজনীয় জায়গায় অতি সূক্ষ্ম টলারেন্স (`±0.01 mm`) দেওয়া।
</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (গোল চামচ ও সাবানের উপমা দিয়ে বোঝাতে পারি)।
- [ ] `Internal Corner Radius`, `L/D Ratio`, `RPM`, `Feed Rate` ও `MRR` হিসাব করতে পারি।
- [ ] `3-Axis vs 5-Axis`, `Workholding` ও DFM খরচ কমানোর কৌশল বুঝেছি।
- [ ] **Build-from-Scratch Challenge** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 17: Injection Molding CAD](../17-injection-molding-draft-angles-undercuts-and-mold-flow/lesson-17-injection-molding-draft-angles-undercuts-and-mold-flow.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 19 (আসছে)` |
