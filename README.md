# کوییز کتاب — Persian Book Quiz

یک اپ اندرویدی کوییز کتاب به زبان فارسی: سؤال‌های چهارگزینه‌ای درباره‌ی کتاب‌ها، نویسنده‌ها و شخصیت‌های ادبیات فارسی و جهان — شبیه کوییز ربات کوتار پرو.

A standalone Android book-quiz app in Persian: multiple-choice questions about books, their authors and characters.

## ساختار

- `www/index.html` — the whole quiz app (single self-contained page, ~946 questions embedded in JS; the Vazirmatn font loads from Google Fonts with a system-font fallback)
- `capacitor.config.json` — app id `com.mrthirteen.bookquiz`, name «کوییز کتاب»
- `.github/workflows/build-apk.yml` — builds the debug APK on every push to `main`

## ساختن APK (گیت‌هاب اکشنز)

هر پوش به شاخه‌ی `main` به‌صورت خودکار یک APK دیباگ می‌سازد.
از تب **Actions** در گیت‌هاب، آخرین اجرا را باز کن و فایل `book-quiz-debug-apk` را از بخش Artifacts دانلود کن.

## ساختن محلی

```sh
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
# APK: android/app/build/outputs/apk/debug/app-debug.apk
```

نیاز به Node.js 20+ ،JDK 17 و Android SDK دارد.
