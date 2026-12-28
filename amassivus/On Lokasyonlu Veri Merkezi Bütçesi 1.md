# QB Networks: 10 Yıllık Küresel Veri Merkezi Bütçesi
Mert, önceki planımızdaki **10 lokasyon, 600 fiziksel sunucu, 300 personel ve lokasyon başına 1 MW IT kapasitesi** üzerinden hesaplayacağım.

Bu fizibiliteyi 2027–2036 dönemi için, ABD doları cinsinden hazırlıyorum. Kendi binalarınızın inşa edilmesini, Proxmox'tan OpenStack'e geçişi, özgün bulut platformu Ar-Ge'sini ve 3-2-1 yedekleme altyapısını kapsıyor.

**Önemli ayrım:** Bu bir yatırım planlama modeli. Ülke bazında arazi, enerji, inşaat ve personel teklifleri alınmadığı için kesin maliyet değil.

2026 verilerine göre veri merkezi inşaatı için küresel ortalama 11,3 milyon dolar/MW düzeyinde bir referans bulunuyor. Bu tutar arazi ve sunucuların tamamını kapsamıyor. [[nextmsc.com]](https://www.nextmsc.com/industry-deep-dive/data-centre-cost-per-mw-by-region)
## 1. Başlangıç yatırımı (CAPEX)


| Gider | Milyon USD |
| --- | ---: |
| 10 lokasyonda arazi alımı | 20 |
| Veri merkezi binaları | 65 |
| Elektrik, UPS, jeneratör ve soğutma | 95 |
| 600 fiziksel sunucu ve depolama | 24 |
| Ağ cihazları, güvenlik ve fiber kurulumu | 10 |
| Proje, test ve devreye alma | 6 |
| **Toplam ilk yatırım** | **220** |
Burada bina ve teknik tesisat toplamı 160 milyon dolardır. Yani MW başına 16 milyon dolarlık bir planlama ödeneği kullanıyorum.
## 2. Yıllık işletme giderleri (OPEX)
Aşağıdaki tutarlar ilk tam işletme yılı için varsayımsal bütçedir.

| Gider | Yıllık milyon USD |
| --- | ---: |
| 300 personelin maaşı ve yan hakları | 24 |
| Elektrik ve soğutma enerjisi | 5,26 |
| Tesis ve donanım bakımı | 7 |
| İnternet, transit, fiber ve bağlantılar | 5 |
| Güvenlik, sigorta ve tesis hizmetleri | 4 |
| Yazılım ve bulut Ar-Ge'si | 12 |
| Müşteri destek ve dış hizmetler | 3 |
| Hukuk, denetim ve uyumluluk | 2 |
| **Yıllık toplam** | **62,26** |
Personel maliyeti kişi başına yıllık ortalama 80.000 dolar olarak modellenmiştir. Ülkeler arasında ücret farkları olacağından bu yalnızca birleşik bir bütçe varsayımıdır.

Elektrik hesabında 10 MW kurulu IT kapasitesinin ortalama %40'ının kullanıldığını, PUE değerinin 1,5 ve elektriğin 0,10 dolar/kWh olduğunu varsayıyorum.

Bu durumda:

**4.000 kW × 1,5 × 8.760 saat × 0,10 dolar = 5.256.000 dolar/yıl.**

PUE'nin elektrik ve soğutma yükünü birlikte kapsadığını dikkate alıyorum. Uptime Institute'un 2025 araştırmasında ortalama PUE 1,54 olarak raporlanmıştı. [[datacenter...titute.com]](https://datacenter.uptimeinstitute.com/rs/711-RIA-145/images/2025.Annual.Survey.Report.pdf)
## 3. On yıllık toplam maliyet
İşletme giderlerinin dolar bazında yılda %3 arttığını varsayıyorum.

Ayrıca:

- 5. yılda 30 milyon dolar sunucu yenilemesi,

- 8. yılda 30 milyon dolar sunucu ve altyapı yenilemesi,

- toplam maliyet üzerine %15 risk rezervi

ekliyorum.

Bu hesapta yeni veri merkezi açılışı veya 600 sunucunun üzerine kapasite genişlemesi yoktur.
### Yıllara göre harcama planı
Tüm rakamlar **milyon ABD dolarıdır**.

| Yıl | İşletme | Yatırım ve yenileme | Yıllık toplam |
| --- | ---: | ---: | ---: |
| 2027 | 62,26 | 220 | 282,26 |
| 2028 | 64,12 | 0 | 64,12 |
| 2029 | 66,05 | 0 | 66,05 |
| 2030 | 68,03 | 0 | 68,03 |
| 2031 | 70,07 | 30 | 100,07 |
| 2032 | 72,17 | 0 | 72,17 |
| 2033 | 74,34 | 0 | 74,34 |
| 2034 | 76,57 | 30 | 106,57 |
| 2035 | 78,86 | 0 | 78,86 |
| 2036 | 81,23 | 0 | 81,23 |
Yuvarlamadan kaynaklanan küçük farklar olabilir.
## 4. On yıllık bütçe özeti


| Maliyet grubu | Milyon USD |
| --- | ---: |
| İlk inşaat ve altyapı yatırımı | 220,00 |
| 10 yıllık işletme giderleri | 713,70 |
| Donanım yenilemeleri | 60,00 |
| **Ara toplam** | **993,70** |
| Risk rezervi (%15) | 149,05 |
| **10 yıllık toplam** | **1.142,75** |
# Sonuç: Yaklaşık 1,14 milyar dolar
Bu senaryo için **10 yıllık toplam finansman ihtiyacını yaklaşık 1,14 milyar ABD doları** olarak hesaplıyorum.

Bunun yaklaşık:

- **220 milyon doları** ilk tesis ve donanım yatırımı,

- **714 milyon doları** on yıllık işletme,

- **60 milyon doları** donanım yenilemeleri,

- **149 milyon doları** risk rezervidir.
## 5. Bu bütçenin sınırları
1,14 milyar dolar, bütün olası harcamaların kesin üst sınırı değildir.

Özellikle şu kalemler henüz ayrıntılı fiyatlandırılmadı:

- Kurumsal vergiler, KDV ve ithalat vergileri

- Kredi faizleri ve finansman giderleri

- Ülkeye özgü elektrik bağlantı bedelleri

- Olağanüstü altyapı ve arazi geliştirme maliyetleri

- Büyük ölçekli GPU kümeleri

- Uluslararası telekom omurgasının mülkiyeti ve işletilmesi

- Ek müşteri kapasitesi için yeni sunucular

- Büyük felaketlerden kaynaklanan olağanüstü kayıplar

Ayrıca bu model, 10 tesisin 2027'de tamamen hazır ve işletmede olduğunu varsayan **tam kapasite bütçesidir**. Gerçekte aşamalı inşaat yapılırsa yıllık nakit çıkışları değişir.

Bir diğer önemli konu da 10 MW tesis kapasitesiyle 600 sunucunun gerçek elektrik tüketiminin aynı şey olmamasıdır. Bu nedenle enerji hesabındaki %40 ortalama kapasite kullanımı, gerçek sunucu konfigürasyonlarıyla doğrulanmalıdır.
## 6. QB Networks için önerim
Mert, bu büyüklükte bir yatırım için üç ayrı finansal plan oluşturmanı öneriyorum:

| Plan | Amaç |
| --- | --- |
| **Teknik fizibilite** | Sunucu, depolama, elektrik, ağ ve yedeklilik kapasitesini doğrulamak |
| **Finansal fizibilite** | CAPEX, OPEX, vergi, finansman, nakit akışı ve gelir projeksiyonu |
| **Ar-Ge bütçesi** | Proxmox, OpenStack ve özgün sanallaştırma platformunun geliştirilmesi |
Özellikle sonuncusunu ticari veri merkezi operasyonlarından ayrı bütçelemek önemli.

**Nihai değerlendirmem:** Mevcut varsayımlarla 1,14 milyar dolar makul bir ön planlama senaryosudur. Ancak yatırım kararı için bunu kesin bütçe kabul etmem. Önce 10 ülkenin her biri için ayrı arazi, inşaat, enerji, personel ve vergi hesapları hazırlanmalı, ardından gelir ve finansman modeliyle karşılaştırılmalıdır.
