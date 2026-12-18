# Nömrə Axtarışı

Azərbaycan telefon nömrəsi axtarış proqramı.

## Xüsusiyyətlər
- **Operator seçimi**: Bakcell (055/099) və Nar (077/070)
- **Axtarış**: 2+ rəqəm yaz, bazada uyğun nömrələri tap
- **Temalar**: Ağ-Qırmızı / Ağ / Qara
- **Dillər**: Azərbaycan / Русский / English
- **Qiymət artımı**: 0%–500% (maya + satış qiyməti)
- Səliqəli, rəsmi görünüş

## Demo (dərhal yoxla)
Brauzerdə aç: [web/index.html](web/index.html)

## APK yığmaq (2 yol)

### 1) GitHub Actions (ən asan)
1. Bu səhifəyə get: https://github.com/Eminlist/Grok/actions
2. Soldan **Build Android APK** seç
3. **Run workflow** → **Run workflow** bas
4. 3–5 dəqiqə gözlə
5. Bitəndə **Artifacts** → `nomre-axtaris-debug` endir → ZIP içində `.apk` olacaq

### 2) Öz komputerində
```bash
git clone https://github.com/Eminlist/Grok.git
cd Grok
npm install
npx cap add android
npx cap sync
npx cap open android
```
Android Studio-da: **Build → Build APK(s)**

Ətraflı: [BUILD.md](BUILD.md)

## Baza
Nömrələr: https://github.com/Eminlist/Nomrem/tree/main/DB  
(Fayl adındakı rəqəm = maya qiyməti, məs. `Bronze_200.json` → 200 ₼)

## Repo
https://github.com/Eminlist/Grok
