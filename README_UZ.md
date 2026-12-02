# SHIMUS RECORDER

Android uchun boshlang‘ich ekran yozish loyihasi. GitHub Actions orqali APK avtomatik yig‘iladi.

## GitHub'ga joylash

1. GitHub'dagi `SHIMUS-RECORDER` repository sahifasini oching.
2. **Add file → Upload files** tugmasini bosing.
3. Ushbu ZIP ichidagi `SHIMUS_RECORDER` papkasining ICHIDAGI barcha fayl va papkalarni tanlab yuklang. `.github` papkasi ham yuklanishi shart.
4. Commit changes bosing. Fayllar repository'ning bosh sahifasida `app`, `.github`, `build.gradle.kts` va boshqalar ko‘rinishida turishi kerak. Ichma-ich yana `SHIMUS_RECORDER` papkasi ichida qolib ketmasin.

## APK olish

1. Repository ichidagi **Actions** bo‘limiga kiring.
2. `Build Android APK` jarayoni tugashini kuting. Birinchi yig‘ilish bir necha daqiqa olishi mumkin.
3. Yashil belgi chiqqach, bajarilgan workflow'ni oching.
4. Pastdagi **Artifacts** qismidan `SHIMUS-RECORDER-APK` faylini yuklab oling.
5. ZIP arxivni oching. Ichida `app-debug.apk` bo‘ladi. Uni Android telefoningizga o‘rnating.

Har safar `main` yoki `master` branch'ga yangi kod yuborilsa, APK qayta yig‘iladi. Xohlasangiz Actions ichidan **Run workflow** bilan ham qo‘lda boshlashingiz mumkin.

## Lokal yig‘ish

Android Studio → Open → shu loyiha papkasi → Gradle Sync → Build → Build Bundle(s) / APK(s) → Build APK(s).

## Hozirgi imkoniyatlar

- Qora-oltin asosiy ekran
- Android ruxsati orqali ekran yozishni boshlash
- MP4 / H.264 formatida 30 FPS yozuv
- Yozuvni to‘xtatish
- Yozuv davomida Android foreground notification

Videolar ilovaning maxsus papkasiga saqlanadi:
`Android/data/uz.gold.screenrecorder/files/Movies/SHIMUS RECORDER/`

## Hozircha mavjud bo‘lmagan funksiyalar

FaceCam, kamera oynasini sudrab joylashtirish, suzuvchi boshqaruv paneli, pauza/davom ettirish, screenshot va ekranga chizish funksiyalari hali qo‘shilmagan. Bu ZIP yakuniy, barcha funksiyali mahsulot emas, balki ekran yozishning boshlang‘ich Android loyihasidir.

## Eslatma

Android har bir yangi ekran yozuvi uchun tizim ruxsatini alohida so‘raydi. Ilova bu tizim ogohlantirishlarini yashirmaydi.
