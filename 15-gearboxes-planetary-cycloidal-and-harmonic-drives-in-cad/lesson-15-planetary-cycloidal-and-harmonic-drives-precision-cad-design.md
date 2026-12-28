# Lesson 15: Planetary, Cycloidal ও Harmonic Drives (Strain Wave) — রোবট হাত ও অ্যাকচুয়েটরের জন্য শূন্য-ব্যাকল্যাশ ও উচ্চ-টর্ক গিয়ারবক্স CAD ডিজাইন

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে কীভাবে সাধারণ স্পার গিয়ারের সীমাবদ্ধতা কাটিয়ে **Planetary**, **Cycloidal** এবং **Harmonic (Strain Wave)** গিয়ারবক্সের `CAD` জ্যামিতি ডিজাইন করে হাতের তালুর সমান জায়গায় `100:1` টর্ক ও প্রায় শূন্য `Backlash` অর্জন করা যায়।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-17-CAD-and-Product-Design` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫৫ মিনিট পড়া + ৭৫ মিনিট Build Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 06: Parametric CAD ও Gears](../06-parametric-and-motion-design/lesson-06-parametric-cad-gears-hinges-and-print-in-place.md), [Lesson 14: Snap-Fit, Living Hinges ও Kinematic Couplings](../14-microfluidics-precision-optics-mounts-and-snap-fit-design/lesson-14-snap-fit-cantilevers-living-hinges-and-precision-kinematic-mounts.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-10-Robotics-Mechanics-Control`, `Part-09-Engines-Electric-Jet-Rocket`, `Part-02-Thinking-Logic-Math` |
| **Audio / Visual লিংক** | [Lesson 15 প্লেইন-টেক্সট অডিও স্ক্রিপ্ট](lesson-15-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** একটি ছোট্ট `BLDC` মোটর সেকেন্ডে ১০০ বার ঘোরে কিন্তু হাত দিয়ে চেপে ধরলেই থেমে যায় (টর্ক খুব কম)। তুমি যদি সেই মোটর দিয়ে একটি রোবট হাত বানাতে চাও যেটা ১০ কেজি ওজন তুলবে এবং চুলের সমান নিখুঁত জায়গায় থামবে, তবে তোমাকে স্পিড ১০০ গুণ কমিয়ে টর্ক ১০০ গুণ বাড়াতে হবে (`100:1 Reduction`)! সাধারণ দুটি `Spur Gear` দিয়ে `100:1` করতে গেলে বড় গিয়ারটি একটি সাইকেলের চাকার সমান বিশাল হয়ে যাবে, আর দাঁতের ফাঁকা জায়গার (`Backlash`) কারণে রোবটের হাত সবসময় নড়বড় করবে! প্রশ্ন হলো: **একটি ছোট্ট চা-কাপের সমান জায়গায় কীভাবে `100:1` গিয়ার রিডাকশন করা যায়, যেখানে দাঁতগুলো কখনোই নড়বড় করে না (`Zero Backlash`) এবং একটি `3D Printer`-এও যার অনেকগুলো প্রিন্ট করা সম্ভব?**
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন, গিয়ার রিডাকশন বাড়াতে হলে সবসময় বড় থেকে আরও বড় দাঁতের চাকা লাগাতে হয়, আর লোহার গিয়ার সবসময় শক্ত এবং অনড় হতে হয়। বাস্তবে রোবোটিক্সের সবচেয়ে বিখ্যাত গিয়ারবক্স **Harmonic Drive**-এর মূল রহস্যই হলো এর ভেতরের ধাতব কাপটি (**Flexspline**) ইচ্ছাকৃতভাবে ডিম্বাকৃতি হয়ে বাঁকে! আর **Cycloidal Drive**-এ প্রচলিত কোনো ধারালো দাঁতই থাকে না—তাই সেটি `3D Printing`-এও অবিশ্বাস্য শক্তিশালী হয়।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):**
  - **Planetary Gearbox:** আমাদের সৌরজগতের মতো! মাঝখানে একটি **Sun Gear** ঘোরে, তার চারপাশে ৩–৪টি **Planet Gear** ঘোরে, আর সবার বাইরে থাকে দাঁতওয়ালা **Ring Gear**। ভার ৩–৪টি গ্রহের ওপর ভাগ হয়ে যায় বলে ছোট জায়গাতেই অনেক শক্তি সামলানো যায়।
  - **Cycloidal Drive:** ধরো একটি গোল প্লেটের চারপাশে ১০টি পেরেক (`Ring Pins`) বসানো আছে, আর ভেতরে ৯টি ঢেউখেলানো চাকা (`Cycloidal Disk`) একটু বাঁকা হয়ে (`Eccentric`) দুলছে। প্লেটটি একবার পুরো ঘুরলে ভেতরের চাকাটি মাত্র ১টি ঢেউ পেছনে সরে যায়—মানে ৯ বার ঘোরালে আউটপুট মাত্র ১ বার ঘোরে! যেহেতু অর্ধেক ঢেউ একসাথে পেরেকের গায়ে ঠেস দিয়ে থাকে, তাই ধাক্কা খেলেও ভাঙে না!
  - **Harmonic Drive (`Strain Wave`):** ধরো একটি রাবারের গ্লাসের বাইরের গায়ে ১০০টি খাঁজ আছে, আর সেটিকে একটু বড় ১০২টি খাঁজওয়ালা শক্ত বাটির ভেতর ডিম্বাকৃতি করে চেপে ঘোরানো হচ্ছে। ভেতরের ডিমটা একবার ঘুরলে রাবারের গ্লাসটি মাত্র ২টি খাঁজ সরে যায়—অর্থাৎ `50:1` রিডাকশন, আর দুটো গায়ে গায়ে লেগে থাকায় বিন্দুমাত্র ফাঁক (`Backlash`) থাকে না!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো একটা বড় রাবারের ব্যান্ডকে গোল বাটির ভেতরে ডিমের মতো চ্যাপ্টা করে ঘুরিয়ে দেখেছ? অবাক লাগবে শুনলে, রোবটের হাতের ভেতরেও ঠিক এভাবেই একটা নমনীয় ধাতব কাপ ঘুরিয়ে বিশাল শক্তি তৈরি করা হয়! চাকা বড় না করেও শুধু জ্যামিতির বুদ্ধি দিয়ে ১০০ গুণ বেশি শক্তি পাওয়া যায়!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **Load Sharing (ভার ভাগ করে দেওয়া):**
   সাধারণ `Spur Gear`-এ যেকোনো মুহূর্তে মাত্র ১ থেকে ২টি দাঁত পুরো লোড বহন করে—তাই দাঁত সহজে ভেঙে যায়। `Planetary` গিয়ারে ৩–৪টি প্ল্যানেট গিয়ার লোড ভাগ করে, `Harmonic Drive`-এ প্রায় ৩০% দাঁত একসাথে লেগে থাকে, আর `Cycloidal Drive`-এ প্রায় ৫০% লোব (`Lobes`) একসাথে পিনের গায়ে চাপ দেয়—ফলে অসাধারণ **Shock-Load Resistance** পাওয়া যায়।
2. **Differential Tooth Count (কম দাঁতের পার্থক্যে বিশাল রিডাকশন):**
   দুটি দাঁতওয়ালা রিংয়ের দাঁতের সংখ্যা যদি খুব কাছাকাছি হয় (যেমন $N_c = 102$ এবং $N_f = 100$), তবে প্রতিবার ওয়েভ ঘুরলে তাদের আপেক্ষিক সরণ হয় মাত্র $N_c - N_f = 2$ দাঁত! ফলে রিডাকশন রেশিও দাঁতের আকারের বদলে **দাঁতের পার্থক্যের** ওপর নির্ভর করে—তাই এক স্টেজেই `50:1` বা `100:1` পাওয়া যায়।
3. **Backdrivability বনাম Zero Backlash ট্রেড-অফ:**
   একটি রোবট কুকুর (`Quadruped`) লাফিয়ে মাটিতে পড়লে তার পায়ের গিয়ারবক্সকে উল্টো দিকে ঘুরতে (`Backdrivable`) দিতে হয়, নইলে গিয়ার ভেঙে যাবে—তাই সেখানে কম রেশিওর (`6:1 – 10:1`) **Planetary Drive** (Quasi-Direct Drive) ব্যবহার হয়। কিন্তু সার্জারি বা ওয়েল্ডিং রোবট হাতে চুলের সমান স্থিরতা লাগে—সেখানে উচ্চ রেশিওর (`50:1 – 120:1`) **Harmonic** বা **Cycloidal Drive** সেরা!

```mermaid
flowchart LR
    M["High-Speed BLDC Motor (Low Torque, High RPM)"] --> CHOICE{"অ্যাপ্লিকেশন কী চায়?"}
    CHOICE -- "দ্রুত গতি + Backdrivable (রোবট পা / ড্রোন)" --> P["Planetary Gearbox (5:1 - 15:1, High Efficiency)"]
    CHOICE -- "ভারী ধাক্কা + 3D Printable (রোবট আর্ম বেস)" --> C["Cycloidal Drive (15:1 - 60:1, High Shock Load)"]
    CHOICE -- "Zero Backlash + মাইক্রন নিখুঁততা (সার্জারি / কোবট)" --> H["Harmonic Drive (50:1 - 160:1, Ultra Compact)"]
    P --> OUT["High-Torque Actuator (ESP FOC / Encoder নিয়ন্ত্রিত)"]
    C --> OUT
    H --> OUT
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

### ক) তিনটি গিয়ারবক্সের গিয়ার রেশিও সমীকরণ
- **Planetary Gearbox** (`Ring` স্থির, `Sun` ইনপুট, `Carrier` আউটপুট):
  $$i_{\text{planetary}} = 1 + \frac{Z_{\text{ring}}}{Z_{\text{sun}}}$$
- **Cycloidal Drive** (পিনের সংখ্যা $N$, ডিস্কের লোব সংখ্যা $N-1$):
  $$i_{\text{cycloidal}} = N - 1$$
- **Harmonic Drive** (`Circular Spline`-এর দাঁত $Z_c$, `Flexspline`-এর দাঁত $Z_f$, সাধারণত $Z_c - Z_f = 2$):
  $$i_{\text{harmonic}} = \frac{Z_f}{Z_c - Z_f}$$

### খ) 3D-Printable Cycloidal Disk-এর প্যারামেট্রিক `CAD` সমীকরণ (`Epitrochoid`)
যদি আউটার পিন সার্কেলের ব্যাসার্ধ $R$, পিনের ব্যাসার্ধ $R_r$, একসেন্ট্রিসিটি $E$ এবং পিনের সংখ্যা $N$ হয়, তবে ডিস্কের প্রোফাইলের প্রতিটি বিন্দু $(x(t), y(t))$ যেখানে $t \in [0, 2\pi]$:

$$\psi(t) = \arctan2\!\left(\sin\big((1-N)t\big),\; \frac{R}{E N} - \cos\big((1-N)t\big)\right)$$
$$x(t) = R\cos(t) - R_r\cos(t + \psi) - E\cos(Nt)$$
$$y(t) = -R\sin(t) + R_r\sin(t + \psi) + E\sin(Nt)$$

### গ) তুলনামূলক সারণি: রোবোটিক্স গিয়ারবক্সের ইঞ্জিনিয়ারিং ট্রেড-অফ

| বৈশিষ্ট্য | Planetary Gearbox | Cycloidal Drive | Harmonic (Strain Wave) |
| :--- | :--- | :--- | :--- |
| **এক স্টেজে রেশিও** | `3:1 – 10:1` | `10:1 – 60:1` | `50:1 – 160:1` |
| **Backlash (নড়বড়ে ভাব)** | মাঝারি (`3–15 arcmin`) | অতি কম (`< 1–3 arcmin`) | প্রায় শূন্য (`< 1 arcmin`) |
| **দক্ষতা (Efficiency)** | `90% – 97%` | `80% – 90%` | `75% – 85%` |
| **Backdrivability** | চমৎকার (`QDD` রোবট পা) | মাঝারি | খুব কম (সেল্ফ-লকিংয়ের কাছাকাছি) |
| **3D Printing উপযোগিতা** | ভালো | অসাধারণ (মসৃণ ঢেউ, ধারালো দাঁত নেই) | কঠিন (`TPU` ফ্লেক্সস্প্লাইনে পরীক্ষামূলক) |

### ঘ) কোড উদাহরণ: Python-এ প্যারামেট্রিক Cycloidal Disk প্রোফাইল জেনারেটর (`FreeCAD / Fusion 360`-এ ইমপোর্ট করার জন্য)

```python
import math

def generate_cycloidal_profile(R: float, R_r: float, E: float, N: int, num_points: int = 360):
    """
    R: রিং পিন সার্কেলের ব্যাসার্ধ (mm)
    R_r: প্রতিটি পিনের ব্যাসার্ধ (mm)
    E: একসেন্ট্রিসিটি (mm) — শর্ত: E < R / N
    N: আউটার পিনের সংখ্যা (ডিস্কের লোব হবে N-1, রেশিও = N-1)
    """
    if E >= R / N:
        raise ValueError("সতর্কতা: E অবশ্যই R/N এর চেয়ে ছোট হতে হবে, নইলে প্রোফাইল নিজেই নিজেকে কাটবে (Undercutting)!")
    points = []
    for k in range(num_points):
        t = (2.0 * math.pi * k) / num_points
        psi = math.atan2(
            math.sin((1 - N) * t),
            (R / (E * N)) - math.cos((1 - N) * t)
        )
        x = R * math.cos(t) - R_r * math.cos(t + psi) - E * math.cos(N * t)
        y = -R * math.sin(t) + R_r * math.sin(t + psi) + E * math.sin(N * t)
        points.append((round(x, 3), round(y, 3)))
    return points

# --- 11:1 রেশিওর 3D-প্রিন্টেবল Cycloidal Disk (N=12 পিন, 11 লোব) ---
pts = generate_cycloidal_profile(R=35.0, R_r=3.0, E=1.5, N=12, num_points=120)
print(f"মোট CAD বিন্দু তৈরি হয়েছে: {len(pts)} | রিডাকশন রেশিও: {12 - 1}:1")
print("প্রথম ৫টি (x, y) স্থানাঙ্ক (mm):", pts[:5])
```

### ঙ) Edge Cases ও Failure Modes
1. **Cycloidal Vibration (একটি ডিস্কে কাঁপুনি):** একটি মাত্র `Cycloidal Disk` একসেন্ট্রিকভাবে ঘুরলে উচ্চ `RPM`-এ ভীষণ কাঁপুনি তৈরি হয়। এর সমাধান হলো দুটি ডিস্ককে ঠিক **$180^\circ$ বিপরীত ফেজে** বসানো—যাতে একটির ভরকেন্দ্রের অসমতা আরেকটি কাটাকাটি করে দেয়!
2. **3D Printing Clearance & Friction:** `CAD`-এ তাত্ত্বিকভাবে নিখুঁত `Cycloidal` বা `Planetary` আঁকলেও `FDM 3D Printer`-এর নজল ওভার-এক্সট্রুশনের কারণে তা জাম হয়ে যেতে পারে। তাই রোলার পিনের ব্যাসার্ধে `0.15 – 0.25 mm` ক্লিয়ারেন্স (`Tolerance`) এবং ভেতরে সিলিকন বা `PTFE` গ্রিজ ব্যবহার করতে হয়।
3. **Harmonic Ratcheting & Fatigue:** `Harmonic Drive`-এ অতিরিক্ত টর্ক পড়লে `Flexspline` দাঁত টপকে (`Ratcheting`) যেতে পারে, আর প্রতি ঘূর্ণনে বারবার বাঁকার কারণে সস্তা ধাতু বা প্লাস্টিক `Fatigue Crack`-এ ফেটে যেতে পারে।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | `Precision Gearbox Giant` (যেমন জাপানের `Harmonic Drive Systems`—পেটেন্ট ও নিখুঁত মেশিনিং দিয়ে বিশাল মূল্য নেয়) বনাম `Open-Source Robotics Builder` (কম খরচে `3D-Printed Cycloidal` বা `QDD Planetary` বানাতে চায়)। |
| **Dominant Strategy** | প্রতিটি জয়েন্টে একই দামী গিয়ারবক্স না বসিয়ে জয়েন্ট অনুযায়ী অপ্টিমাইজ করা: গোড়ার ভারী জয়েন্টে `Cycloidal/Harmonic` আর হালকা দ্রুত জয়েন্টে `Planetary` + `ESP FOC` ক্লোজড-লুপ কন্ট্রোল। |
| **Red-Ocean / Exploitation Trap** | রোবট হাতের জন্য সস্তা `Spur Gear Servo` ব্যবহার করে `Software PID` দিয়ে কাঁপুনি ঠিক করার চেষ্টা করা—যান্ত্রিক `Backlash` কখনোই শুধু সফটওয়্যার দিয়ে পুরোপুরি দূর করা যায় না! |
| **Second-Order Effects** | ওপেন-সোর্স প্যারামেট্রিক `Cycloidal` ও `Planetary CAD` ডিজাইন ছড়িয়ে পড়ায় ৫০ লাখ টাকার ইন্ডাস্ট্রিয়াল রোবট হাত এখন ৫০ হাজার টাকার মধ্যে বিশ্ববিদ্যালয় ও ছোট ওয়ার্কশপে বানানো সম্ভব হচ্ছে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** মানুষের কনুই বা কাঁধের জয়েন্টে কোনো ধাতব গিয়ার না থাকলেও পেশির তন্তু ও টেন্ডনের নমনীয় টান (`Compliant Actuation`) দিয়ে আমরা একই সাথে ডিমের মতো নাজুক জিনিসও ধরতে পারি আবার ভারী বোঝাও তুলতে পারি। `Harmonic Drive`-এর নমনীয়তার ধারণাও প্রকৃতির এই নকশা থেকে অনুপ্রাণিত।
* **নৈতিক সীমারেখা (Red Lines):** উচ্চ-টর্ক গিয়ারবক্স ও রোবট অ্যাকচুয়েটর মানুষের ভারী ও ঝুঁকিপূর্ণ কাজ কমাতে, প্রস্থেটিক হাত (`Prosthetics`) এবং কৃষি অটোমেশনে ব্যবহার করা ন্যায়সঙ্গত। কিন্তু কোনো রোবট বা গিয়ারবক্সে `Torque Limit` ও `Emergency Stop` ছাড়া মানুষের কাছাকাছি চালানো চরম দায়িত্বহীনতা—কারণ `100:1` গিয়ারবক্স একটি ছোট মোটরকেও হাড় ভাঙার মতো শক্তিশালী করে ফেলে!
* **আত্মমূল্যায়ন প্রশ্ন:** আমি যখন কোনো উচ্চ-টর্ক `CAD` অ্যাকচুয়েটর ডিজাইন করি, তখন কি আমি শুধু "কত কেজি তুলবে" সেটাই হিসাব করি, নাকি দুর্ঘটনাবশত মানুষের হাত আটকে গেলে মোটর যেন সাথে সাথে থামে সেই `Safety Margin`-ও ডিজাইন করি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** অ্যাস্ট্রোনমির **Orrery** (সৌরজগতের ঘূর্ণায়মান মডেল) থেকে এসেছে `Planetary Gearbox`, আর সাপের চলার **Peristaltic Wave** (ঢেউয়ের মতো সংকোচন-প্রসারণ) থেকে এসেছে `Harmonic Strain Wave Drive`!
* **"What If?" চ্যালেঞ্জ:** ধরো তুমি বাংলাদেশের একজন পঙ্গু কৃষকের জন্য কম দামের `3D-Printed` বায়োনিক প্রস্থেটিক হাত বানাতে চাও। ওজন হতে হবে `400g`-এর কম, শব্দ কম, আর বিদ্যুৎ চলে গেলেও হাতের মুঠো যেন খুলে না পড়ে (`Self-Locking`)। তুমি কি এতে `Planetary`, `Cycloidal`, নাকি মিনি `Worm/Harmonic` ড্রাইভ ব্যবহার করবে এবং কেন?

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও Feynman Test):**
   - **৳০ কাপ ও রাবার-ব্যান্ড Harmonic মডেল:** একটি কাগজের কাপের মুখের ভেতরে আরেকটি একটু ছোট নরম প্লাস্টিকের কাপ (বা শক্ত কাগজের গোল রিং) বসাও। ভেতরের রিংটিকে দুই আঙুল দিয়ে একটু ডিম্বাকৃতি চেপে বড় কাপের ভেতরের দেয়ালের গায়ে ঘষিয়ে ঘোরাও—খেয়াল করো আঙুল একবার পুরো ঘুরলেও ভেতরের রিংটি কত ধীরে আর সামান্য ঘুরছে! এটাই `Strain Wave` (Harmonic Drive)-এর জাদু। এবার ৫ বছরের শিশুকে ৩ বাক্যে বোঝাও কেন ছোট চাকা বড় শক্তি তৈরি করতে পারে।
2. **Level 2–3 (Builder / Engineer):**
   - উপরের `generate_cycloidal_profile` Python স্ক্রিপ্টটি রান করো এবং `x, y` বিন্দুগুলো `CSV` ফাইলে সেভ করে `FreeCAD` বা `Matplotlib`-এ প্লট করে দেখো ১১টি মসৃণ ঢেউ (`Lobes`) তৈরি হয়েছে কি না। এরপর `E = 4.0` বসিয়ে দেখো কেন কোডটি `Undercutting` এরর দেয়!
3. **PhD+ (Research & Invention):**
   - একটি `10 Nm` টর্কের `ESP`-নিয়ন্ত্রিত রোবট জয়েন্টের জন্য `Dual-Stage Planetary` বনাম `Single-Stage Dual-Disk Cycloidal` গিয়ারবক্সের `Torque Density (Nm/kg)`, `Backlash`, এবং `BOM Cost` তুলনা করে ১-পৃষ্ঠার ইঞ্জিনিয়ারিং ট্রেড-অফ রিপোর্ট লেখো।

## ৯. নিজেকে যাচাই করার প্রশ্ন (Self-Check Questions)

1. একটি `Planetary Gearbox`-এ `Sun Gear`-এর দাঁত `12`টি এবং স্থির `Ring Gear`-এর দাঁত `48`টি হলে, গিয়ার রিডাকশন রেশিও কত হবে?
2. `Cycloidal Drive`-এ একটির বদলে দুটি ডিস্ককে $180^\circ$ বিপরীত কোণে বসানো হয় কেন?
3. রোবট কুকুরের পায়ে (`Quadruped`) `Harmonic Drive`-এর বদলে কম রেশিওর `Planetary Gearbox` (`Quasi-Direct Drive`) কেন বেশি জনপ্রিয়?

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (৫ বছরের শিশুকে `Planetary`, `Cycloidal` ও `Harmonic Drive` বোঝাতে পারি)।
- [ ] রিডাকশন রেশিও সমীকরণ, `Epitrochoid CAD` প্রোফাইল ও `Failure Mode` (`Vibration`, `Backlash`, `Fatigue`) বুঝেছি।
- [ ] `Game Theory` ও উচ্চ-টর্ক অ্যাকচুয়েটরের নিরাপত্তার নৈতিক সীমারেখা বিশ্লেষণ করেছি।
- [ ] **Build-from-Scratch Challenge** (৳০ কাপ-রিং এক্সপেরিমেন্ট + Python `Cycloidal` জেনারেটর) সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 14: Snap-Fit, Living Hinges ও Kinematic Couplings](../14-microfluidics-precision-optics-mounts-and-snap-fit-design/lesson-14-snap-fit-cantilevers-living-hinges-and-precision-kinematic-mounts.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 16 (আসছে)` |
