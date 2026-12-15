# LivingGo Pro — yazılım güncellemeleri

Her APK yalnızca kendi dosyasını okur (yanlış APK yüklenmez):

| APK | Dosya |
|---|---|
| Universal (TV kutusu, Android TV, Fire TV) | `universal.json` |
| Telefon-Tablet 64-bit | `arm64.json` |
| Eski cihaz 32-bit (hafif) | `armv7.json` |

Google Play sürümü kendini güncellemez. `apk.json` eski sürümler içindir ve artık değiştirilmez.

## 2026-12-15
Eski sürümler (9 Aralık öncesi, com.livinggo.pro.member) bu kanaldan okur: universal/arm64/armv7 artık test-stable imzalı 1.0.197 (livinggo-member-universal.apk). Eski .debug paketli dosyalar yerinde duruyor (o paket bu dosyayı reddeder).
