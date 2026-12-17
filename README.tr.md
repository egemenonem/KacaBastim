# KaçaBastım

**3D baskın kaça mal oldu?** Tarayıcıda çalışan, ücretsiz, giriş gerektirmeyen 3D baskı maliyet hesaplayıcısı. Filamenti, baskı süresini, elektriği, makine aşınmasını ve kâr marjını gir; önerilen satış fiyatını ve maliyet dağılımını gör. Hepsi tek bir HTML dosyasında.

🇬🇧 [English README](README.md) · 🌐 **Canlı demo:** https://egemenonem.github.io/kacabastim/

<!-- Buraya ekran görüntüsü ya da GIF ekle: ![KaçaBastım](docs/screenshot.png) -->

## Neden KaçaBastım?

Baskıya iç sesinle fiyat koyarsan çoğu zaman zarar edersin. KaçaBastım, bir baskıya gerçekten giren her şeyi toplar:

- **Tam maliyet** – filament, elektrik, makine amortismanı ve hatalı baskı payı, üstüne kâr marjın.
- **Net dağılım** – halka grafik ve çubuklar paranın nereye gittiğini gösterir.
- **Adet fiyatı** – istediğin adet için birim fiyat ve toplam.
- **Sonucu kopyala** – tek dokunuşla müşteriye gönderebileceğin fiyat özeti kopyalanır.
- **Hesap yok, kurulum yok** – tek `index.html`; girdiklerin tarayıcıda saklanır.
- **İki dil, çok para birimi** – Türkçe ve İngilizce (🌐 düğmesi), fiyatlar TL, $, € ya da £.

## Nasıl hesaplanır?

```
filament     = gram / 1000 × kg fiyatı
elektrik     = watt / 1000 × saat × kWh fiyatı
amortisman   = saat × makinenin saatlik maliyeti
ara toplam   = filament + elektrik + amortisman
hata payı    = ara toplam × hatalı baskı %
üretim       = ara toplam + hata payı
kâr          = üretim × kâr marjı %
birim fiyat  = üretim + kâr
toplam       = birim fiyat × adet
```

Dağılımdaki yüzdeler, birim satış fiyatı içindeki paylardır.

## Nasıl kullanılır?

1. Para birimini seç; filament ağırlığını (dilimleyici gösterir) ve kg fiyatını gir.
2. Baskı süresini, yazıcı gücünü (watt) ve elektrik fiyatını gir.
3. Hatalı baskı payını, saatlik amortismanı, kâr marjını ve adedi ayarla.
4. Önerilen satış fiyatını oku. Paylaşmak için **Sonucu kopyala**'ya bas.

> **İpucu:** Başlangıçtaki değerler örnektir. Kendi yazıcına ve fiyatlarına göre değiştir; bir dahaki sefere hatırlanır.

> Dil ve varsayılanlar: sayfayı ilk açtığında henüz bir şey girmediysen dili değiştirmek örnek değerleri de uygun ölçeğe çeker (Türkçe için TL, İngilizce için $). Kendi sayılarını girdikten sonra dil değişse de değerlerine dokunulmaz.

## Yerelde çalıştırma

`index.html` dosyasını güncel bir tarayıcıda açman yeterli. Dış bağımlılığı yoktur, internetsiz de çalışır.

## GitHub Pages ile yayınlama

1. `kacabastim` adında bir depo oluştur ve `index.html`, `README.md`, `README.tr.md`, `LICENSE` dosyalarını ve `docs` klasörünü yükle.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch → `main` / `/ (root)`**.
3. Bir dakika sonra uygulaman `https://<kullanıcı-adın>.github.io/kacabastim/` adresinde yayında olur.

## Bilinen sınırlamalar

- Fiyatlar yalnızca seçtiğin para biriminde biçimlendirilir; para birimleri arasında çeviri yapılmaz.
- Hazırlık süresi, işçilik, vergi ve kargo hesaba katılmaz. Gerekirse amortismana ya da kâra ekleyebilirsin.

## İlgili

Aynı geliştiriciden: [Kalıp3D](https://github.com/egemenonem/kalip3d), tarayıcıda giriş gerektirmeyen hassas 3B modelleme. İki uygulama dil tercihini paylaşır.

## Katkı

Issue ve pull request'ler açıktır.

## Lisans

[MIT](LICENSE)
