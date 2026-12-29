# Lesson 17: Injection Molding CAD (Draft Angles, Wall Thickness, Bosses & Gate Placement) — একটি প্লাস্টিকের খেলনা বা স্মার্টফোন কেসিং মাত্র ১০ সেকেন্ডে লাখ লাখ পিস কীভাবে তৈরি হয়?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে আপনি বুঝবেন কীভাবে `3D Printing`-এর প্রোটোটাইপকে গণ-উৎপাদনের উপযোগী `Injection Molding CAD`-এ রূপান্তর করতে হয়—বিশেষ করে `Draft Angle`, `Uniform Wall Thickness`, `Rib-to-Wall Ratio`, `Undercuts`, `Gate Placement` এবং `Clamping Force` হিসাবের প্রথম-নীতি (First Principles)।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-17-CAD-and-Product-Design` |
| **Difficulty Tier** | `Level 0: Kids → Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 05: ESP Enclosure ও DFM](../05-enclosures-and-manufacturing/lesson-05-esp-enclosure-design-waterproofing-and-dfm.md), [Lesson 08: FEA, CNC ও Injection Molding](../08-fea-simulation-and-manufacturing/lesson-08-fea-stress-simulation-sheet-metal-cnc-and-injection-molding.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-03-Core-Science`, `Part-05-Game-Theory-and-World`, `Part-07-PCB-and-Embedded` |
| **Audio / Visual লিংক** | [অডিও স্ক্রিপ্ট (Plain-Text Bengali Audio)](lesson-17-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** আপনার হাতের টিভি রিমোট, লেগো ব্লক, কিংবা একটি প্লাস্টিকের পানির বোতলের ঢাকনা হাতে নিয়ে ভালো করে দেখুন। `3D Printer`-এ এমন একটি রিমোটের খাপ বানাতে ২ থেকে ৩ ঘণ্টা লাগে এবং দাম পড়ে ১০০ টাকার বেশি। অথচ ফ্যাক্টরিতে ঠিক ওই রিমোটের খাপ **মাত্র ১০ থেকে ২০ সেকেন্ডে** তৈরি হয় এবং প্রতিটি পিসের উৎপাদন খরচ পড়ে মাত্র ৫ থেকে ১০ টাকা! কিন্তু আপনি যদি আপনার `3D Printed ESP` কেসিংয়ের সেই একই CAD ফাইল ফ্যাক্টরিতে দেন, তবে ছাঁচ (Mold) বানানোর ইঞ্জিনিয়ার সাথে সাথে ফাইলটি ফিরিয়ে দিয়ে বলবেন—"এই ডিজাইন ছাঁচ থেকে বেরই হবে না, আটকে যাবে!" প্রশ্ন হলো: **কেন একটি সোজা ৯০ ডিগ্রি দেয়ালের বাক্স 3D প্রিন্ট করা গেলেও ইনজেকশন মোল্ডিংয়ে তৈরি করা যায় না?**
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই ভাবেন `3D Printing`-এ যে CAD মডেল সুন্দর প্রিন্ট হয়েছে, সেটিই সরাসরি ফ্যাক্টরিতে `Injection Molding` করা যাবে। আরও বড় ভুল ধারণা হলো—"দেয়াল যত মোটা করব, প্লাস্টিকের বক্স তত শক্তিশালী হবে!" আসলে মোল্ডিংয়ে অতিরিক্ত মোটা দেয়াল ঠান্ডা হওয়ার সময় ভেতর থেকে টেনে **Sink Marks (টোল পড়া)** ও **Warping (বেঁকে যাওয়া)** তৈরি করে এবং পার্টকে দুর্বল করে দেয়।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ফ্রিজে বরফ জমানোর **আইস-ট্রে (Ice Cube Tray)** কখনো খেয়াল করেছেন? আইস-ট্রের খোপগুলোর দেয়াল কিন্তু একদম খাড়া ৯০ ডিগ্রি সোজা নয়—নিচের দিকটা একটু সরু আর ওপরের দিকটা একটু চওড়া (হেলানো)! কেন? কারণ দেয়াল যদি একদম সোজা হতো, তবে বরফ জমে যাওয়ার পর উল্টো করে ঝাঁকালেও বরফ বের হতো না, ঘর্ষণে আটকে থাকত। `Injection Molding`-এও ইস্পাতের ছাঁচের দেয়ালে ঠিক এইরকম সামান্য ঢাল দিতে হয়—একেই বলে **Draft Angle**। আর ছাঁচের ভেতর গরম গলিত প্লাস্টিক ঢোকানোর ছোট মুখটির নাম **Gate**, আর দুই ভাগ ছাঁচ যেখানে জোড়া লাগে তার নাম **Parting Line**।
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো খেয়াল করেছ, বালু দিয়ে খেলনা বালতি উল্টো করে কেল্লা বানানোর সময় বালতির মুখ চওড়া আর তলা সরু হয় কেন? যদি বালতিটা একদম সোজা নলের মতো হতো, তবে কি বালুর কেল্লা না ভেঙে বের করা যেত?"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (Draft Angle ও Ejection Physics):** গলিত প্লাস্টিক (যেমন `ABS`, `PP`, `PC`) ঠান্ডা হওয়ার সময় সংকুচিত (Shrink) হয়ে ভেতরের কোর (Core) ছাঁচকে শক্ত করে কামড়ে ধরে। দেয়াল যদি $0^\circ$ খাড়া হয়, তবে ইজেক্টর পিন দিয়ে ধাক্কা দিলে পুরো দেয়াল জুড়ে প্রচণ্ড ঘর্ষণ তৈরি হয় এবং প্লাস্টিক ছিঁড়ে বা ঘষে নষ্ট হয়ে যায়। তাই প্রতিটি খাড়া দেয়ালে কমপক্ষে **$1^\circ$ থেকে $2^\circ$ Draft Angle** (আর খসখসে টেক্সচার থাকলে প্রতি $0.025\text{ mm}$ গভীরতার জন্য আরও $+1^\circ$) দিতে হয়—যেন পার্ট ১ মিলিমিটার নড়লেই দেয়াল থেকে মুক্ত হয়ে যায়।
2. **মৌলিক নিয়ম ২ (Uniform Wall Thickness ও Rib-to-Wall Rule):** গলিত প্লাস্টিক মোটা জায়গায় ধীরে ঠান্ডা হয় আর পাতলা জায়গায় দ্রুত ঠান্ডা হয়। অসম ঠান্ডার ফলে মোটা জায়গায় বাইরের তল ভেতরে দেবে যায় (**Sink Mark**) এবং পুরো পার্ট বেঁকে যায় (**Warping**)। তাই পুরো এনক্লোজারে দেয়ালের পুরুত্ব সমান (যেমন `ABS`-এর জন্য $2.0\text{ mm}$) রাখতে হয়। শক্তি বাড়াতে দেয়াল মোটা না করে ভেতরে পাতলা **Ribs** দিতে হয়, যার পুরুত্ব মূল দেয়ালের **$50\%\text{–}60\%$** ($0.5t \text{ থেকে } 0.6t$) হবে।
3. **মৌলিক নিয়ম ৩ (Undercuts, Parting Line ও Gate Placement):** ছাঁচ সাধারণত দুটি খণ্ডে (Cavity ও Core) সোজা এক অক্ষে খোলে। কোনো ছিদ্র বা হুক যদি এই খোলার দিকের সাথে আড়াআড়ি থাকে, তবে তাকে **Undercut** বলে—যা ছাঁচ খুলতে বাধা দেয়! এটি সরাতে দামি **Side-Action Slider** লাগে, যা মোল্ডের দাম ২–৩ লাখ টাকা বাড়িয়ে দেয়। বুদ্ধিমান CAD ডিজাইনার **Pass-Through Core (Shut-off)** ব্যবহার করে স্লাইডার ছাড়াই স্ন্যাপ-ফিট বা ছিদ্র বানান।

```mermaid
flowchart LR
    P["Plastic Pellets (ABS / PP / PC)"] -->|"Heat + Screw Pressure"| INJ["Injection Nozzle & Gate"]
    INJ -->|"High Pressure (40-100 MPa)"| CAV["Steel Mold Cavity + Core (1-2 deg Draft)"]
    CAV -->|"Uniform Wall Cooling"| COOL["Solidification & Shrinkage (0.4-2%)"]
    COOL -->|"Mold Opens at Parting Line"| EJ["Ejector Pins Push Part Out"]
    EJ --> QC["Finished Part (10-25 sec Cycle)"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  ১. **মেশিনের Clamping Force (ছাঁচ চেপে রাখার বল):** গলিত প্লাস্টিক প্রচণ্ড চাপে ($P_{\text{cavity}}$) ছাঁচে ঢোকার সময় ছাঁচকে ঠেলে খুলে ফেলতে চায়। তাই মেশিনের ক্ল্যাম্পিং বল হতে হবে:
  $$F_{\text{clamp}} = A_{\text{projected}} \times P_{\text{cavity}} \times SF$$
  এখানে $A_{\text{projected}}$ হলো পার্টিং লাইনে পার্ট ও রানারের প্রক্ষিপ্ত ক্ষেত্রফল ($\text{cm}^2$), $P_{\text{cavity}}$ হলো গড় ক্যাভিটি চাপ (যেমন `PP`-র জন্য $30\text{–}45\text{ MPa}$, `ABS/PC`-র জন্য $50\text{–}70\text{ MPa}$), এবং $SF \approx 1.15\text{–}1.25$ হলো Safety Factor।

  ২. **Break-Even Production Volume (3D Printing বনাম Injection Molding):**
  ধরি 3D প্রিন্টিংয়ে প্রতিটি পার্টের খরচ $C_{\text{3dp}}$, আর ইনজেকশন মোল্ডিংয়ে ছাঁচের এককালীন খরচ $M_{\text{mold}}$ ও প্রতি পার্টের উৎপাদন খরচ $C_{\text{im}}$। তাহলে যে সংখ্যায় ($N^*$) দুটির খরচ সমান হয়:
  $$N^* = \frac{M_{\text{mold}}}{C_{\text{3dp}} - C_{\text{im}}}$$

* **তুলনামূলক ছক (3D Printing বনাম Injection Molding DFM নিয়ম):**

| ডিজাইন বৈশিষ্ট্য | FDM / SLA 3D Printing | Injection Molding | ভুল করলে কী ঘটে? |
| :--- | :--- | :--- | :--- |
| **খাড়া দেয়াল (Draft)** | $0^\circ$ হলেই চলে | ন্যূনতম $1^\circ\text{–}2^\circ$ Draft | পার্ট ছাঁচে আটকে যায় বা দাগ পড়ে |
| **দেয়ালের পুরুত্ব** | যেকোনো পুরুত্ব চলে | সমান পুরুত্ব ($1.5\text{–}3.0\text{ mm}$) | Sink Mark, Void ও Warping |
| **Rib পুরুত্ব** | মূল দেয়ালের সমান হলেও চলে | মূল দেয়ালের $50\%\text{–}60\%$ | উল্টো পিঠে টোল (Sink) পড়ে |
| **Undercut / পাশের ছিদ্র** | সাপোর্ট দিয়ে সহজেই হয় | স্লাইডার লাগে (অতি ব্যয়বহুল) | মোল্ডের দাম দ্বিগুণ-তিনগুণ হয়ে যায় |
| **সেরা উৎপাদন সংখ্যা** | ১ থেকে ২০০ পিস | ৫০০ থেকে ১,০০,০০,০০০+ পিস | কম পিসে মোল্ড করলে বড় লোকসান |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (Runnable Python: Injection Molding Clamping Force, Rib Sizing & Break-Even Calculator):**

```python
import math

def molding_analysis(
    length_mm: float,
    width_mm: float,
    wall_mm: float,
    cavity_pressure_mpa: float,
    mold_cost_bdt: float,
    unit_im_bdt: float,
    unit_3dp_bdt: float,
    safety_factor: float = 1.2,
    num_cavities: int = 1,
):
    # Projected area in m^2 (1 mm^2 = 1e-6 m^2)
    area_m2 = (length_mm * width_mm * 1e-6) * num_cavities
    # Force in Newtons = Area (m^2) * Pressure (Pa) * SF
    force_n = area_m2 * (cavity_pressure_mpa * 1e6) * safety_factor
    clamping_tons = force_n / 9806.65  # 1 metric ton-force = 9806.65 N

    rib_min = 0.5 * wall_mm
    rib_max = 0.6 * wall_mm
    break_even_qty = math.ceil(mold_cost_bdt / (unit_3dp_bdt - unit_im_bdt))

    return {
        "projected_area_cm2": round(area_m2 * 1e4, 2),
        "required_clamping_tons": round(clamping_tons, 2),
        "recommended_rib_mm": (round(rib_min, 2), round(rib_max, 2)),
        "break_even_units": break_even_qty,
    }

if __name__ == "__main__":
    # Example: 100mm x 70mm ABS enclosure for an ESP IoT device
    res = molding_analysis(
        length_mm=100,
        width_mm=70,
        wall_mm=2.0,
        cavity_pressure_mpa=55.0,
        mold_cost_bdt=350000,
        unit_im_bdt=18,
        unit_3dp_bdt=220,
        num_cavities=2,
    )
    print("ESP Enclosure Molding Analysis:", res)
    for qty in (500, 2000, 10000):
        cost_3dp = qty * 220
        cost_im = 350000 + qty * 18
        winner = "Injection Molding" if cost_im < cost_3dp else "3D Printing"
        print(f"Qty={qty:5d} -> 3DP: BDT {cost_3dp:,} | IM: BDT {cost_im:,} -> Best: {winner}")
```

* **Edge Cases ও Failure Modes:**
  1. **Weld Lines (দুই স্রোত মিলে দুর্বল জোড়া):** গলিত প্লাস্টিক কোনো ছিদ্র বা পিনের দুই পাশ দিয়ে ঘুরে অন্য পাশে মিললে সেখানে ঠান্ডা ফ্রন্ট মিলে দুর্বল দাগ তৈরি করে। সমাধান হলো **Gate Placement** এমনভাবে করা যেন চাপ বেশি পড়া জায়গায় Weld Line না পড়ে।
  2. **Flash (প্লাস্টিক চুইয়ে পাতলা পর্দা বের হওয়া):** ক্ল্যাম্পিং ফোর্স কম হলে বা পার্টিং লাইন ক্ষয়ে গেলে ছাঁচের ফাঁক দিয়ে প্লাস্টিক বেরিয়ে ধারালো পাতলা পর্দা তৈরি করে।
  3. **Short Shot (ছাঁচ পুরো না ভরা):** দেয়াল অতিরিক্ত পাতলা (যেমন `< 0.8 mm`) হলে গলিত প্লাস্টিক শেষ প্রান্তে পৌঁছানোর আগেই জমে যায়।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | হার্ডওয়্যার স্টার্টআপ চায় কম ঝুঁকিতে বাজারে নামতে; মোল্ড ফ্যাক্টরি চায় বড় অর্ডার ও ঝামেলামুক্ত ডিজাইন; ক্রেতা চায় কম দামে টেকসই ফিনিশিং। |
| **Dominant Strategy** | প্রথম ১০০–৫০০ পিস `3D Printing` বা `Silicone Vacuum Casting` দিয়ে বাজার যাচাই (Product-Market Fit) করে তবেই স্টিল মোল্ডে বিনিয়োগ করা—এবং প্রথম দিন থেকেই DFM নিয়ম মেনে CAD করা যেন পরে আবার নতুন ডিজাইন না করতে হয়। |
| **Red-Ocean / Exploitation Trap** | বাজার যাচাই না করেই ৫–১০ লাখ টাকা দিয়ে স্টিল মোল্ড বানিয়ে ফেলা, অথবা ডিজাইনে অকারণে ৩টি Undercut রেখে মোল্ডের দাম দ্বিগুণ করে ফেলা। |
| **Second-Order Effects** | `Injection Molding` ভালোভাবে জানলে বাংলাদেশের ক্ষুদ্র ইলেকট্রনিক্স ও `ESP` উদ্যোক্তারা চীন থেকে রেডিমেড বক্স না এনে স্থানীয় প্লাস্টিক কারখানাতেই বিশ্বমানের প্রোডাক্ট বানাতে পারবেন। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** প্লাস্টিক মানুষের জীবন সহজ করেছে, কিন্তু অবহেলায় তৈরি ক্ষণস্থায়ী প্লাস্টিক নদী ও সমুদ্র দূষিত করছে। একজন দায়িত্বশীল প্রকৌশলী হিসেবে **খিলাফাহ (পৃথিবীর আমানতদারি)** মানে হলো এমন টেকসই ও রিসাইকেলযোগ্য (Mono-material + SPI Resin Code মার্কিং) পণ্য ডিজাইন করা যা বহু বছর টেকে এবং বর্জ্য কমায়।
* **নৈতিক সীমারেখা (Red Lines):** খরচ কমাতে গিয়ে শিশুদের খেলনা বা খাবারের পাত্রে বিষাক্ত রিসাইকেলড প্লাস্টিক বা দুর্বল দেয়াল ব্যবহার করা, যা ভেঙে শিশুদের গলায় আটকে যেতে পারে, তা চরম অনৈতিক।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যে প্লাস্টিক কেসিং বা পণ্যটি ডিজাইন করছি, তা কি দীর্ঘদিন টেকার মতো শক্তিশালী এবং সহজে মেরামত ও রিসাইকেল করার উপযোগী?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** প্রাচীন বাংলার **মাটির পিঠা বানানোর ছাঁচ (নকশি পিঠা / সন্দেশের ছাঁচ)** ঠিক `Injection Molding`-এর প্রথম-নীতি মেনে তৈরি! খেয়াল করে দেখবেন পিঠার ছাঁচের প্রতিটি খাঁজ ঢালু (`Draft Angle`) করা থাকে এবং নিচে তেল মেখে নেওয়া হয় (Mold Release), যাতে পিঠা না ভেঙে নিখুঁতভাবে বেরিয়ে আসে।
* **"What If?" চ্যালেঞ্জ:** ধরুন আপনি বাংলাদেশের গ্রামাঞ্চলের জন্য একটি `ESP` স্মার্ট সেচ কন্ট্রোলার বানাচ্ছেন যার প্রথম বছরে ১,৫০০ পিস বিক্রি হবে। কীভাবে আপনি **Shut-off Pass-Through** ডিজাইন ব্যবহার করে একটিও Side-Action Slider ছাড়া দুই-টুকরো সস্তা অ্যালুমিনিয়াম মোল্ডেই পুরো ওয়াটারপ্রুফ বক্স ও কেবল-গ্ল্যান্ড হোল ডিজাইন করবেন?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (শিশু ও নতুনদের জন্য — ৳০ হোম এক্সপেরিমেন্ট ও Feynman Test):**
   * **৳০ বরফ ও Draft Angle পরীক্ষা:** একটি সাধারণ সোজা দেয়ালের গ্লাস বা সিলিন্ডার কৌটা আর একটি হেলানো দেয়ালের আইস-ট্রে বা প্লাস্টিক কাপে অল্প পানি দিয়ে ফ্রিজে জমতে দিন। জমে গেলে দুটোই উল্টো করে হালকা টোকা দিন। দেখবেন হেলানো দেয়ালের বরফটি সাথে সাথেই ঝরে পড়বে, কিন্তু সোজা দেয়ালের বরফটি আঁটকে থাকবে! এটাই `Draft Angle`-এর পদার্থবিজ্ঞান।
   * **Feynman Test:** "মোটা দেয়ালের চেয়ে পাতলা সমান দেয়াল + Rib কেন বেশি শক্তিশালী ও সুন্দর হয়?"—তা ৩ বাক্যে বুঝিয়ে বলুন।
2. **Level 2–3 (Builder / Engineer):**
   * FreeCAD-এ একটি `80mm × 50mm × 25mm` মাপের `ESP` এনক্লোজার বানান যেখানে চারপাশে `2° Draft`, `2.0mm` সমান দেয়াল, `1.1mm` পুরুত্বের ৩টি ভেতরের `Rib` এবং `1.5mm` কোণার `Fillet` রয়েছে। এরপর উপরের Python কোড দিয়ে এর Clamping Force ও Break-Even সংখ্যা হিসাব করুন।
3. **PhD+ (Research & Invention):**
   * **Conformal Cooling Channels (Metal 3D Printed Mold Inserts)** কীভাবে সাধারণ সোজা ড্রিল করা কুলিং লাইনের চেয়ে মোল্ডিং সাইকেল টাইম ৩০–৪০% কমিয়ে আনে এবং Warping দূর করে, তা নিয়ে একটি তাপ-বিশ্লেষণ নোট তৈরি করুন।

## ৯. নিজেকে যাচাই করুন (Self-Check Questions)

1. `Injection Molding` ডিজাইনে প্রতিটি খাড়া দেয়ালে $1^\circ\text{–}2^\circ$ `Draft Angle` দেওয়া বাধ্যতামূলক কেন?
   <details><summary>উত্তর দেখুন</summary>প্লাস্টিক ঠান্ডা হওয়ার সময় সংকুচিত হয়ে ছাঁচের কোরকে শক্ত করে আঁকড়ে ধরে। `Draft Angle` না থাকলে পার্ট বের করার সময় পুরো দেয়াল জুড়ে প্রচণ্ড ঘর্ষণ হয় এবং পার্ট ফেটে বা ঘষে নষ্ট হয়ে যায়।</details>

2. একটি $2.0\text{ mm}$ পুরুত্বের প্লাস্টিক দেয়ালের পেছনে শক্তি বাড়াতে `Rib` দিতে চাইলে Rib-এর আদর্শ পুরুত্ব কত হওয়া উচিত?
   <details><summary>উত্তর দেখুন</summary>মূল দেয়ালের $50\%\text{–}60\%$, অর্থাৎ $1.0\text{ mm}$ থেকে $1.2\text{ mm}$। এর চেয়ে মোটা করলে সংযোগস্থলে বেশি প্লাস্টিক জমে ধীরে ঠান্ডা হবে এবং বাইরের পৃষ্ঠে Sink Mark (টোল) পড়বে।</details>

3. যদি কোনো `ESP` বক্সের স্টিল মোল্ড বানাতে ৪,০০,০০০ টাকা লাগে, মোল্ডিংয়ে প্রতি পিস ২০ টাকা আর 3D প্রিন্টিংয়ে প্রতি পিস ২২০ টাকা পড়ে, তবে কত পিসের পর `Injection Molding` লাভজনক হবে?
   <details><summary>উত্তর দেখুন</summary>$N^* = \frac{400000}{220 - 20} = 2000$ পিস। অর্থাৎ ২,০০০ পিসের বেশি উৎপাদন করতে হলে `Injection Molding` সাশ্রয়ী হবে।</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (আইস-ট্রে উপমা দিয়ে `Draft Angle` ও `Sink Mark` বোঝাতে পারি)।
- [ ] `Uniform Wall Thickness`, `Rib-to-Wall Ratio`, `Undercut` ও `Clamping Force` সূত্র বুঝেছি।
- [ ] Python কোড চালিয়ে `ESP` এনক্লোজারের Break-Even ও Clamping Force যাচাই করেছি।
- [ ] `Game Theory` (3D Print দিয়ে মার্কেট টেস্ট বনাম মোল্ড বিনিয়োগ) ও পরিবেশগত নৈতিকতা বিশ্লেষণ করেছি।
- [ ] **Build-from-Scratch Challenge** (৳০ বরফ ও Draft Angle পরীক্ষা) সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 16: Sheet Metal CAD, K-Factor ও Bend Allowance](../16-sheet-metal-bending-laser-cutting-and-welded-frames/lesson-16-sheet-metal-k-factor-bend-allowance-and-laser-cut-cad.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 18: প্রস্তুত হচ্ছে` |
