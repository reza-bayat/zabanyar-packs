# ZabanYar Online Course & Flashcard Packs (`zabanyar-packs`)

مخزن رسمی دوره‌ها و بسته‌های واژگان آنلاین اپلیکیشن **زبان‌یار (ZabanYar)**.  
برنامه بدون نیاز به تنظیم دستی یا وارد کردن لینک از سمت کاربر، به‌صورت مستقیم و خودکار به این مخزن متصل است و هر زمان درس یا بسته جدیدی در این مخزن اضافه یا به‌روزرسانی شود، داخل اپلیکیشن قابل مشاهده و دریافت خواهد بود.

- **آدرس مخزن:** [`https://github.com/reza-bayat/zabanyar-packs`](https://github.com/reza-bayat/zabanyar-packs)
- **لینک Raw فهرست اصلی (`catalog.json`):**  
  `https://raw.githubusercontent.com/reza-bayat/zabanyar-packs/main/catalog.json`

---

## دوره‌های موجود در مخزن (نسخه ۲)

| شناسه (`id`) | عنوان دوره | سطح | ساختار درس‌ها | تعداد موارد | قالب فایل |
| :--- | :--- | :--- | :--- | :---: | :--- |
| `504_essential_words` | **۵۰۴ واژه کاملاً ضروری** | متوسط (`intermediate`) | ۴۲ درس مرتب‌شده (`Lesson 01` تا `Lesson 42`) | ۵۰۴ واژه | Pack JSON (تبدیل خودکار به ۴۲ درس) |
| `aef_starter_1_vocab` | **American English File Starter & Book 1** | مبتدی (`beginner`) | ۶ درس موضوعی دو‌بخشی (`Part 01` + `Part 02`) | ۷۲ عبارت | Native Course JSON |
| `aef_2_3_vocab` | **American English File Books 2 & 3** | متوسط (`intermediate`) | ۷ درس موضوعی دو‌بخشی (`Part 01` + `Part 02`) | ۷۲ عبارت | Native Course JSON |
| `aef_4_5_vocab` | **American English File Books 4 & 5** | پیشرفته (`advanced`) | ۷ درس موضوعی دو‌بخشی (`Part 01` + `Part 02`) | ۷۲ عبارت | Native Course JSON |

---

## ساختار پوشه و فایل‌های مخزن

```text
zabanyar-packs/
├── README.md
├── catalog.json
└── packs/
    ├── 504_essential_words.json
    ├── aef_starter_1_vocab.json
    ├── aef_2_3_vocab.json
    └── aef_4_5_vocab.json
```

> نکته مهم: تمام پکیج‌ها پس از دریافت توسط کاربر، مستقیماً در پایگاه‌داده محلی **Room** به‌صورت **دوره و درس (`Course -> Lesson -> Part -> Items & Examples`)** ذخیره می‌شوند و با همگام‌سازی مجدد، پیشرفت یادگیری کاربر (`learned` و سابقه مرور) حفظ می‌گردد.

---

## راهنمای افزودن یا به‌روزرسانی دوره جدید

### ۱. معرفی دوره در `catalog.json`

برای اضافه کردن هر دوره جدید، کافی است یک آبجکت به آرایه `packs` در فایل `catalog.json` اضافه کنید:

```json
{
  "id": "ielts_speaking_core",
  "titleEnglish": "IELTS Speaking Core Vocabulary",
  "titlePersian": "واژگان کلیدی اسپیکینگ آیلتس",
  "descriptionPersian": "۱۰ درس موضوعی برای تقویت مهارت گفتاری در آزمون آیلتس همراه با مثال دوزبانه.",
  "category": "ielts",
  "level": "advanced",
  "wordCount": 120,
  "version": 1,
  "deckName": "اسپیکینگ آیلتس",
  "deckDescription": "واژگان و عبارات سطح بالا برای آزمون IELTS Speaking",
  "file": "packs/ielts_speaking_core.json",
  "isBuiltInReady": false
}
```

- برای انتشار نسخه جدید یک بسته موجود، مقدار `"version"` را هم در `catalog.json` (و هم در فایل بسته در صورت استفاده از قالب Pack JSON) افزایش دهید تا در برنامه دکمه **«دریافت نسخه جدید»** برای کاربران فعال شود.
- فیلد `category` می‌تواند یکی از مقادیر `504`، `aef` یا هر دسته‌بندی دلخواه (مثل `ielts`، `toefl`، `general`) باشد.
- فیلد `level` یکی از مقادیر `beginner`، `intermediate` یا `advanced` است.

---

### ۲. انتخاب قالب فایل درس در پوشه `packs/`

سرویس دریافت آنلاین برنامه (`GitHubFlashcardService`) از **هر دو ساختار زیر** پشتیبانی می‌کند:

#### الف) قالب بومی درس‌های زبان‌یار — **Native Course JSON** *(پیشنهادی برای دوره‌های جدید و AEF)*

این قالب تمام امکانات درس از جمله دسته‌بندی چندبخشی (`Part 01` واژگان، `Part 02` عبارات/اصطلاحات)، تلفظ `IPA`، توضیحات فارسی، نوع (`word` / `phrase` / `sentence`)، برچسب‌ها (`tags`) و مثال‌های دوزبانه (`english` + `persian`) را مستقیماً پشتیبانی می‌کند:

```json
{
  "github_ielts_speaking": {
    "title": "اسپیکینگ آیلتس",
    "days": {
      "Lesson 01 • Introductions & Hometown": {
        "parts": {
          "Part 01 • Core Vocabulary": {
            "items": [
              {
                "english": "cosmopolitan",
                "persian": "جهان‌وطنی، چندفرهنگی",
                "pronunciation_us": "/ˌkɑːz.məˈpɑː.lɪ.tən/",
                "explanation": "برای توصیف شهرهایی با تنوع فرهنگی و بین‌المللی بالا به کار می‌رود.",
                "type": "word",
                "level": "advanced",
                "tags": ["ielts", "city", "lesson 01"]
              }
            ],
            "examples": [
              {
                "english": "Tehran and Toronto are vibrant, cosmopolitan cities.",
                "persian": "تهران و تورنتو شهرهایی پرنشاط و چندفرهنگی هستند."
              }
            ]
          }
        }
      }
    }
  }
}
```

#### ب) قالب ساده فلش‌کارت — **Simplified Pack JSON** *(مناسب کتاب ۵۰۴ یا وارد کردن سریع فهرست لغات)*

برنامه به‌صورت خودکار کارت‌ها را بر اساس فیلد `"lesson"` گروه‌بندی و مرتب‌سازی می‌کند (شماره درس‌های تک‌رقمی نیز به‌طور خودکار به `Lesson 01`..`Lesson 09` تبدیل می‌شوند) و آن‌ها را به ساختار کامل درس تبدیل می‌کند:

```json
{
  "packId": "toefl_essential_1",
  "titleEnglish": "TOEFL Essential Vocabulary",
  "titlePersian": "واژگان ضروری تافل",
  "deckName": "تافل ضروری",
  "deckDescription": "مجموعه درس‌های پرتکرار تافل",
  "version": 1,
  "cards": [
    {
      "term": "ubiquitous",
      "definition": "همه‌جا حاضر، بسیار رایج",
      "example": "Smartphones have become ubiquitous in modern life.",
      "examplePersian": "گوشی‌های هوشمند در زندگی امروزی همه‌گیر شده‌اند.",
      "lesson": "Lesson 01",
      "type": "word",
      "level": "advanced",
      "tags": ["toefl"],
      "note": "معمولاً در متون آکادمیک و رسمی به کار می‌رود."
    }
  ]
}
```

> فیلدهای `examplePersian`، `pronunciationUs`، `type`، `level`، `tags` و `note` در قالب ساده اختیاری هستند.

---

## انتشار تغییرات در GitHub

پس از ویرایش یا افزودن فایل‌های JSON:

```bash
git add README.md catalog.json packs/
git commit -m "Update ZabanYar lesson packs v2"
git push origin main
```

بلافاصله پس از Push روی شاخه `main`، کاربران می‌توانند با زدن دکمه **«بروزرسانی از GitHub»** در صفحه دریافت درس‌ها، نسخه جدید را مشاهده و به درس‌های خود اضافه کنند.
