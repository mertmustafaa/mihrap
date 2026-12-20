# Mihrap

Beş vakit ve Cuma namazının rekât rekât kılınışı, Namaz Modu, şehre göre namaz vakitleri, günlük takip,
tesbih sayacı, ezber çalışması ve abdestin alınışı.
Uygulamanın tamamı `index.html` içinde. Tarayıcıda çift tıklayarak açılır, kurulum gerekmez.

## Dosyalar
- `index.html`: uygulama
- `manifest.webmanifest`, `sw.js`, `icon*.png`, `icon.svg`: telefona kurulum (PWA) ve çevrimdışı çalışma

## Yapı (index.html içinde)
- `T`: namazda okunan dua ve tesbihlerin metinleri ve anlamları
- `SURE`: zamm-ı sureler (Fîl – Nâs)
- `R`: rekât şablonları (sünnet, farz, vitir, cuma); her rekâtta okunanların sırası
- `V`: vakitler ve her vaktin bölümleri (niyet, rekât şablonu, notlar)
- Namaz Modu: `buildSteps`, `renderStep`, `openGuide` (abdest de aynı ekranı kullanır)
- Vakitler: `ILLER`, `times`, `nowState`, `renderVbar`, ayarlar `openVset`
- Takip: `PANELS.takip`, `monthPanel`, yedek `exportData` / `importData`
- Tesbih: `PANELS.tesbih`, `TSB` · Ezber: `PANELS.ezber`, `EZI` · Abdest: `PANELS.abdest`, `ABD`
- Kıble: `PANELS.kible`, `qibla`, pusula `startCompass` / `onOri` (iPhone'da "Pusulayı başlat" ile izin istenir;
  pusula sensörü yalnızca `https://` üzerinden açılan sayfada çalışır)

## Namaz vakitleri
Vakitler internet olmadan cihazda hesaplanır (Diyanet yöntemi: imsak 18°, yatsı 17°, ikindi asr-ı evvel,
Diyanet temkinleriyle). Resmî takvimle 1–2 dakika fark olabilir; 📍 düğmesindeki "Dakika düzeltmesi" ile
her vakit ayrı ayrı düzeltilebilir. Şehir 81 il listesinden seçilir ya da konumdan alınır.

## Telefona kurmak (PWA)
Service worker yalnızca `https://` üzerinden çalışır; dosyayı çift tıklayıp açınca (`file://`) uygulama
çalışır ama telefona kurulamaz. Kurmak için klasörü bir yere yükleyin, örneğin:
- **Netlify Drop** (app.netlify.com/drop): klasörü sürükleyip bırakmak yeterli.
- **GitHub Pages**: dosyaları bir depoya koyup Pages'i açın.

Sonra adresi telefonda açın: Android Chrome'da "Ana ekrana ekle / Uygulamayı yükle", iPhone Safari'de
Paylaş → "Ana Ekrana Ekle". Bir kez açıldıktan sonra internetsiz de çalışır.
`index.html` değişince `sw.js` içindeki `CACHE` adını (örn. `namaz-v2`) artırmak eski önbelleği temizler.

## Kayıtlar
Takip, kaza, ezber ve vakit ayarları tarayıcının yerel deposunda (`localStorage`) tutulur.
Her adresin (bilgisayardaki dosya, yayınlanan site) deposu ayrıdır; kayıtları taşımak için
Takip → Yedek → "Yedeği indir" ve diğer tarafta "Yedekten yükle" kullanılır.
claude.ai'deki yayınlanmış sürümde kayıtlar hesapta tutuluyordu (`claude.use("db")`); o kod burada
devre dışı kalır ve sayfa otomatik olarak yerel kayda döner.
