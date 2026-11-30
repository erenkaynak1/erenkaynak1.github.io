# erenkaynak1.github.io

NEON XI'nin kök adresi. Oyun: <https://erenkaynak1.github.io/neonx-/> (kaynak: erenkaynak1/neonx-).

Bu depo yalnızca iki iş için var:
- `/.well-known/assetlinks.json`: Google Play'deki NEON XI uygulamasının (TWA) bu siteye ait olduğunu doğrular. Bu dosya silinir ya da değişirse uygulama adres çubuğuyla açılır.
- `/index.html`: kök adresi oyuna yönlendirir.

`.nojekyll` GitHub Pages'in `.well-known` klasörünü yayınlaması için gerekli; silme.

`assetlinks.json` içinde yükleme anahtarının SHA-256 parmak izi var (herkese açık bilgi; gizli değil). Play Console'a ilk yüklemeden sonra
Google'ın "Uygulama imzalama anahtarı" SHA-256'sı da aynı listeye eklenmeli. İki paket kimliği yazılı (`com.neonxi.app` planlanan,
`io.github.erenkaynak1.twa` PWABuilder'ın ilk paketi); hangisi Play'e yüklenirse o kullanılır, diğeri sonra silinebilir.
