# config — uzaktan ayar dalı
servers.json: üye sunucu (DNS) listesi, APK ile AYNI XOR şemasıyla şifreli.
DNS değişince yalnızca bu dosyayı güncelle; uygulamalar açılışta/bağlantı
sorununda yeni listeyi otomatik alır (APK güncellemeye gerek yok).
Üretim "apk" dalı bundan ETKİLENMEZ.
