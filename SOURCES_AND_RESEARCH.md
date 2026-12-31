# FLIGHT WORLD — Kaynak araştırması ve entegrasyon notları

## İncelenen açık kaynak projeler

### Overture Flight

- Repo: https://github.com/brad-richardson/overture-flight
- Kod lisansı: MIT.
- Araştırmada görülen güçlü yanlar: gerçek dünya bina/terrain/road katmanları, LOD, mobil joystick, uçuş fiziği, otopilot, bulut/atmosfer ve dinamik çözünürlük.
- Harita verileri ve terrain katmanları çalışma sırasında harici PMTiles/terrain kaynaklarından yüklenir. Bu nedenle yalnızca kaynak kodu kopyalamak çevrimdışı gerçek şehir haritası sağlamaz. Overture harita verilerinin ODbL atıf ve paylaşım şartları ayrıca uygulanır.
- Bu sürümde Overture motoru doğrudan birleştirilmemiştir; entegrasyon için temel alınabilecek teknik referans olarak incelenmiştir.

### İrtifa / Gökyüzü

- Repo: https://github.com/erendikmenn/gokyuzu
- Kod lisansı: Apache-2.0.
- Depodaki kod ile asset paketinin lisansları farklıdır. Asset paketi CC BY-NC 4.0 koşullarına tabidir ve ticari kullanım için uygun değildir; ayrıca büyük boyutludur. Bu nedenle bu projeye İrtifa/Gökyüzü model, ses veya doku paketi kopyalanmamıştır.
- Apache-2.0 kodunu temel alan bir entegrasyon yapılırsa `NOTICE` ve görünür atıf yükümlülükleri ayrıca yerine getirilmelidir.

### Three.js Flight Simulator

- Repo: https://github.com/ (kaynak arşivi kullanıcı tarafından sağlandı: `flight-sim-main.zip`)
- Arşivde MIT lisans bilgisi bulunur. Basit uçuş, atmosfer ve kamera örnekleri incelendi; bu sürüme kaynak dosyaları doğrudan kopyalanmadı.

## Neden gerçek 3B Kayseri/İstanbul henüz ekli değil?

Gerçek şehir fotogrametrisi veya ayrıntılı bina verisi, veri kaynağı ve lisans koşulları doğrulanmış, bölgeye göre hazırlanmış büyük harita varlıkları gerektirir. Bu sürümde uydurma bir şehir sahnesini gerçek veri gibi sunmamak için stilize prototip olarak etiketledik. Sonraki gerçek harita entegrasyonunda veri kaynağı, indirme boyutu, çevrimdışı saklama, cihaz performansı ve atıf koşulları birlikte ele alınmalıdır.


## Ses varlıkları ve entegrasyon (v0.3.3)

- `moobb/ESC-50`: CC0 olarak belirtilen uçak kaydı `1-36929-A.ogg` geçiş/ortam efekti olarak kullanılır.
- `Arnie016/flight-simulator-fable5`: WuxiaScrub tarafından sağlanan CC0 helikopter geçiş sesi kullanılır.
- `OpenTTD/OpenSFX`: `osfx_23.wav` pist teker temas efekti CC0 1.0 olarak kullanılır.
- Bu dosyalar `scripts/fetch-audio-assets.mjs` ile GitHub'dan indirilir. İndirme başarısız olursa oyun mevcut yerel WAV döngülerini kullanır.
- Motor devri/hız, rüzgâr karışımı, hızlanma tetiklemesi, ses seçimi ve iniş/temas tetikleme mantığı FLIGHT WORLD kodunda yürütülür.
