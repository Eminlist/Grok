# APK Yığmaq

## 1. GitHub Actions ilə (tövsiyə olunur)

1. Repo-ya get: https://github.com/Eminlist/Grok
2. **Actions** tabına bas
3. **Build Android APK** workflow-nu seç
4. **Run workflow** düyməsinə bas
5. Bitəndən sonra **Artifacts** bölməsindən `nomre-axtaris-debug` APK-nı endir

## 2. Lokal (komputerində)

```bash
git clone https://github.com/Eminlist/Grok.git
cd Grok
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Android Studio-da **Build → Build Bundle(s) / APK(s) → Build APK(s)**

## 3. Sadə PWA (APK olmadan)

`web/index.html` faylını telefonda Chrome ilə açıb **Add to Home Screen** et.

---

**Qeyd:** İlk dəfə Actions işləyəndə 3-5 dəqiqə çəkə bilər. Debug APK imzasızdır, telefona quraşdırmaq üçün "Unknown sources" aktiv olmalıdır.
