# apk-test — LivingGo TEST güncelleme kanalı
Yalnızca TEST derlemeleri (com.livinggo.pro.member) bu dalı okur.
Üretim ("apk" dalı, com.livinggo.pro.member.debug) bundan ETKİLENMEZ.

## KALICI KURAL — değişmez müşteri indirme linki (2026-12-12)
Müşterilere verilen LivingGo linki tektir ve ASLA değişmez:

    https://raw.githubusercontent.com/drmoontr/livinggo-guncelleme/apk-test/livinggo-member-universal.apk

- Bu depo herkese açık kalır; adı, `apk-test` dalı ve `livinggo-member-universal.apk` dosya adı/yeri değişmez.
- Her yeni sürüm AYNI dosyanın üzerine yazılır (sürümlü ad, alt klasör, yeni dosya adı YOK).
- Yalnız test-stable imzalı LivingGo (com.livinggo.pro.member) APK konur; versionCode her zaman artar.
- `universal.json` içindeki `"file": "livinggo-member-universal.apk"` değişmez.
