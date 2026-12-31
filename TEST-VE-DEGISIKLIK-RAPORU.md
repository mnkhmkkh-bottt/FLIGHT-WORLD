# FLIGHT WORLD v0.3.9 — Değişiklik ve test raporu

Kaynak: v0.3.8 arşivi. Mevcut Three.js/Vite ve Android uygulaması korunmuştur.

## Değişen dosyalar
- src/main.js: gaz kontrolü, pistten kalkış başlangıcı, grafik kalite seçimi, duraklatma/ses, model kaynaklarının ayrılması, yükleme doğrulaması ve geri tuşu.
- src/style.css, index.html: dokunmatik gaz kontrolleri, grafik seçimi ve pist düğmesi.
- android/app/src/main/java/com/flightworld/game/MainActivity.java: yerel HTTPS kökeni üzerinden paket varlıklarının sunulması, file erişiminin kapatılması, geri tuşu ve yaşam döngüsü.
- android/app/build.gradle, package.json: sürüm 0.3.9.
- .github/workflows/build-apk.yml: kilit dosyası gerektiren npm cache kaldırıldı, temiz assets kopyası ve FLIGHT-WORLD.apk artifact adı.

## Mevcut sistem
Oyun Vite girişinden src/main.js ile açılır; başlangıçta prosedürel jet ve İstanbul sahnesi oluşturulur. Üç bölge, takip/yakın/kokpit kameraları, joystick, boost, fren, otopilot ve hangar mevcuttur. Yedi GLB dosyası ve beş WAV dosyası vardır. Jet ve helikopter prosedüreldir. Android yatay ve tam ekran yapılandırılmıştır. Şehirler stilize, gerçek coğrafi veri değildir.

## Testler
- ZIP CRC: başarılı.
- Yedi GLB: başlık, sürüm 2, toplam uzunluk ve JSON yapısı kontrol edildi; her birinde en az bir mesh var. Görsel doğruluk test edilmedi.
- npm run check: başarılı (Node sözdizimi).
- npm install: başarısız; ortamda npm registry DNS erişimi yok (EAI_AGAIN).
- Vite production build: başarılı olarak doğrulanamadı; bağımlılıklar kurulamadı.
- Android Gradle/APK: çalıştırılamadı; bu ortamda Gradle ve Android SDK yok. APK üretilmedi.
- Android WebView, dokunmatik, ses, çevrimdışı cihaz testi: cihaz olmadığı için doğrulanmadı.

## Sınırlamalar
Fizik hâlâ arcade yaklaşımıdır; gerçekçi aerodinamik, piste otomatik iniş ve tam yer operasyonları tamamlanmadı. Pistten kalkış basit bir başlangıç modudur. Hava durumu ve gün/gece döngüsü, ayrıntılı şehirler, kapsamlı LOD/instancing ve cihaz performans ölçümü tamamlanmadı. WebView yerel kaynak sunumu ve ses oynatımı cihazda test edilmelidir. Model dosyaları değiştirilmedi. APK derlemesi için aşağıdaki adımları kullanın.

## GitHub APK
ZIP içindeki ana klasörün içeriğini (gizli .github klasörü dahil) deponun köküne yükleyin. GitHub Actions > Build FLIGHT WORLD APK > Run workflow. Başarılı çalışmanın Artifacts bölümünden FLIGHT-WORLD-offline-debug-apk arşivini indirin; içinde FLIGHT-WORLD.apk bulunur. Build sırasında internet gerekir. Debug APK test içindir; dağıtım için ayrı güvenli release imzalama gerekir. Gizli anahtarları depoya koymayın.
