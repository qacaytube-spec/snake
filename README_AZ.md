# Smooth Snake Pro — Android / Google Play hazırlıq paketi

Bu paket sənin göndərdiyin HTML oyun əsasında hazırlanıb və Android telefonlarda WebView içində tam ekran işləməsi üçün uyğunlaşdırılıb.

## Nə dəyişdirildi

- Telefon ekranı üçün `100svh/100dvh`, safe-area və tam ekran düzəlişləri əlavə edildi.
- Panel daha kompakt edildi ki, oyun sahəsi telefonda sıxılmasın.
- D-Pad düymələri mobil üçün böyüdüldü.
- WebView üçün fullscreen/immersive Android `MainActivity` əlavə edildi.
- Oyun arxa plana keçəndə avtomatik pause olur.
- App icon 48/72/96/144/192 və 512 ölçülərində yaradıldı.
- `targetSdk 35`, `compileSdk 35`, `minSdk 23` ilə Google Play üçün Android layihə strukturu hazırlandı.
- Google Play üçün store listing, privacy policy və data safety mətnləri əlavə edildi.

## Qovluqlar

- `android/` — Google Play üçün Android layihəsi.
- `android/app/src/main/assets/www/index.html` — oyunun Android daxilində açılan əsas faylı.
- `web_index_for_browser_test.html` — telefonda/kompüterdə brauzerdə test üçün eyni oyun faylı.
- `google-play/` — Play Console üçün mətnlər və 512x512 icon.

## Android build etmək

Kompüterdə Android Studio və ya Appcircle istifadə edə bilərsən.

### Android Studio ilə
1. Android Studio-da `android/` qovluğunu aç.
2. Gradle sync tamamlanmasını gözlə.
3. Test üçün: `Build > Build APK(s)`.
4. Google Play üçün: `Build > Generate Signed App Bundle / APK > Android App Bundle`.
5. Upload key yarat və `.aab` faylını Play Console-a yüklə.

### Appcircle ilə
1. Bu paketi GitHub repository-yə yüklə.
2. Appcircle-da repository-ni seç.
3. Build platform: Android.
4. Project path: `android`.
5. Build output: AAB seç.
6. Signing bölümündə upload keystore əlavə et.

## Vacib qeyd

Mən burada `.aab` faylını birbaşa build edə bilmədim, çünki sandbox mühitində Android Gradle/SDK qurulu deyil. Amma Google Play üçün lazım olan layihə strukturu və fayllar hazırdır.
