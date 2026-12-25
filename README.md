# nbp253-core-web-vitals

**Üniversite ve Kamu Web Sitelerinin Mobil Performans Analizi (Core Web Vitals)**

NBP253 Dönem Projesi · Proje No: 23
Hazırlayan: Kübranur Durum · Nallıhan MYO, Bilgisayar Programcılığı

## Amaç

Beş üniversite ve kamu web sitesinin (Nallıhan MYO, Hacettepe, Uşak, PTT, ÖSYM) mobil performansı Chrome Lighthouse ile ölçülmüş ve Core Web Vitals eşikleriyle karşılaştırılmıştır. Ek olarak Nallıhan MYO ana sayfasının yerel kopyasında tek bir görselin optimizasyonunun etkisine bakılmıştır.

## Dosyalar

| Dosya | Açıklama |
|---|---|
| `olcumler.xlsx` | `Sayfa1`: 5 sitenin 3'er tur ölçümü ve ortancaları. `deney`: WebP deneyinin önce/sonra tablosu. |
| `olcumler/` | Kopya deneyinin 6 Lighthouse JSON çıktısı (3 önce, 3 sonra). 5 sitenin ham JSON'ları yoktur, o değerler `olcumler.xlsx` içindedir. |
| `deney.zip` | Nallıhan MYO ana sayfasının yerel kopyası. |
| `README.md` | Bu dosya. |

Teknik rapor (PDF) ve demo videosu bağlantısı aşağıdaki "Bağlantılar" bölümündedir.

## Gerekenler

- Google Chrome (Lighthouse, DevTools içindedir)
- Visual Studio Code ve Live Server eklentisi
- Microsoft Excel (ortanca için `ORTANCA` formülü)

## Kurulum ve ölçümü tekrar etme

1. `deney.zip` dosyasını indirip bir klasöre çıkarın.
2. Klasörü VS Code ile açın. Ana sayfa dosyasına sağ tıklayıp **Open with Live Server** seçin. Sayfa `127.0.0.1:5500` adresinde açılır.
3. Chrome'da sayfa açıkken `F12` ile DevTools'u açın ve **Lighthouse** sekmesine geçin.
4. **Mode:** Navigation, **Device:** Mobile, **Categories:** yalnızca Performance seçin ve **Analyze page load** düğmesine basın.
5. Sonucu **Save as JSON** ile kaydedin. Her koşul için ölçümü 3 kez yapın.
6. Değerleri (puan, FCP, LCP, TBT, CLS, sayfa boyutu) Excel'e girip `ORTANCA` formülüyle ortancayı hesaplayın.

Deney: `nmyo-scaled.jpg` dosyası (4,69 MB) Squoosh ile 481 kB'lık WebP ile değiştirilmiş, sonra aynı ölçüm tekrarlanmıştır.

## Sonuçlar

**Kopya deneyi (3'er ölçümün ortancası)**

| Metrik | Önce | Sonra |
|---|---|---|
| Performans puanı | 31 | 29 |
| FCP | 16,1 sn | 21,8 sn |
| LCP | 47,0 sn | 33,3 sn |
| TBT | 920 ms | 1.543 ms |
| CLS | 0,11 | 0,00 |
| Sayfa boyutu | 9.599 KiB | 5.490 KiB |

- Sayfa boyutu yaklaşık %43, LCP yaklaşık %29 düşmüştür.
- Puan, FCP ve TBT ölçümler arasında çok dalgalanmıştır; net bir iyileşme görülmemiştir.
- LCP öğesi WebP'ye çevrilen görsel değildir, bu yüzden boyut ile LCP arasındaki nedensellik kanıtlanmamıştır.

**5 site:** Hiçbirinin ortanca LCP değeri 2,5 sn altına inmemiştir; hepsi 4 sn üzerindedir (5,6–23,4 sn). Ayrıntılar `olcumler.xlsx` içindeki `Sayfa1` sayfası ve raporda yer alır.

## Sınırlılıklar

- Yerel kopya canlı siteyle birebir aynı değildir; her grupta yalnızca 3 ölçüm vardır.
- Ölçümler simüle edilmiş laboratuvar verisidir, gerçek kullanıcı (saha) verisi değildir. INP ölçülmemiş, TBT vekil metrik olarak kullanılmıştır.

## Bağlantılar

- Teknik rapor (PDF): https://github.com/kubradurum/nbp253-core-web-vitals/blob/main/NBP253_Teknik_Rapor.pdf.pdf
- Demo videosu:https://drive.google.com/file/d/11CGXMmvbBqfGkb_f1u3qVKJ3ZMmvxoIg/view?usp=sharing

## Yapay zekâ kullanımı

Kaynak taraması, deney tasarımı, Şekil 6.1 grafiği, yazım/dil düzenlemesi, formül/tablo kontrolü ile rapor ve sunum taslaklarında Claude ve Gemini yardımcı araç olarak kullanılmıştır. Lighthouse ölçümleri, JSON çıktıları, Excel analizleri ve WebP deneyi tarafımdan yapılmıştır.
