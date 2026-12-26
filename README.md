# Yurt Çamaşırhanesi

Öğrenciler ortak çamaşırhanede boş bir saat seçip randevu alır. Yurt görevlileri aynı takvimden doluluğu takip eder ve gerektiğinde makineyi bakıma alır.

[Canlı demoyu aç](https://dilanurkaymak.github.io/yurt-camasirhane-demo/)

![Öğrenci ve yönetici deneyimlerini sunan demo ana sayfası](docs/tanitim.png)

## Neden geliştirdim?

Kaldığım yurtta çamaşır randevusu almak için idareye gidip görevlinin Excel çizelgesini açmasını bekliyordum. Görevli yerinde yoksa tekrar gitmem gerekiyordu. Arkadaşlarımın da yaşadığı bu sorunu çözmek için randevu işlemini telefona taşıdım.

Bir özel yurtta kullanılan ilk sürümde iki aydan kısa sürede **2.285 randevu** oluşturuldu. Bu sayı oluşturulan kayıtları gösteriyor. İptaller ve tamamlanan yıkamalar ayrı ölçülmedi.

## Bir dakikada deneyin

1. **Öğrenci olarak dene** düğmesine basın. Doluluk takviminden yarın için uygun bir makine ve saat bulun.
2. **Yeni rezervasyon** üzerinden o saati ayırın. Rezervasyonunuzun listenize eklendiğini kontrol edin.
3. **Yönetici** görünümüne geçip makine numarasına göre filtreleyin. Gerekirse **Tümünü göster** ile listeyi genişletin.
4. Aynı makineyi randevuyla çakışan bir saatte bakıma almayı deneyin. Etkilenen kayıtları inceleyip işlemi onaylayın veya geri dönün.

![Yıkama ve kurutma makinelerinin beş günlük doluluk takvimi](docs/takvim.png)

## Örnek yurt ayarları

| Ayar | Demoda nasıl çalışıyor? |
| --- | --- |
| Makineler | 5 yıkama ve 5 kurutma makinesi |
| Takvim | Bugün dahil 5 gün açılır. 3, 8 veya 14 gün de seçilebilir. |
| Kullanım hakkı | Öğrenci için haftada 2 yıkama ve 2 kurutma hakkı ayrı izlenir. |
| Randevu süresi | 2 saat 30 dakika. Kurutma için gece seçeneği de vardır. |
| Yönetim | İlk 5 kayıt gösterilir. Liste genişletilebilir ve makineye göre filtrelenebilir. |
| Görünüm | Üç tema arasından seçim yapılabilir. Bakım paneli gizlenebilir. |

<details>
<summary>Yönetici ekranını göster</summary>

![Bakım planı ve makineye göre filtrelenebilen rezervasyon listesi](docs/yonetim.png)

</details>

## Yerel kullanım ve veri sınırları

Bu depoyu indirip `index.html` dosyasını güncel bir tarayıcıda açın. HTML, CSS ve JavaScript tek dosyada çalışır. Derleme, paket kurulumu veya API anahtarı gerekmez.

Demo örnek verilerle çalışır. İki rol aynı sekmedeki kayıtları görür. Sayfayı yenilemek veya **Sıfırla** düğmesine basmak başlangıç durumunu geri getirir. Gerçek yurdun veritabanına bağlantı yoktur. Rol seçimi yalnızca arayüzü denemek içindir. Gerçek öğrenci verisi girmeyin.

Geliştiren [Dilanur](https://github.com/dilanurkaymak)

