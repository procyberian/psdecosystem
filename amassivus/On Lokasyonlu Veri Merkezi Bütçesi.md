# QB Networks: 10 Ülkede Veri Merkezi Kurma Projesi
## Küresel altyapı, 3-2-1 yedeklilik, personel, Ar-Ge ve yatırım bütçesi
Mert, [QB Networks Infrastructure #1](https://source.masscollabs.xyz/qbnetworks/.profile/issues/1#issue-41) sayfasını inceledim.

**Benim ilk yatırım planlama tahminim, 10 lokasyonda sıfırdan bina ve veri merkezi kurmak için yaklaşık 300–600 milyon ABD doları ayırmanız gerektiği yönünde.**

Bu rakam, her lokasyonda başlangıçta yaklaşık 1 MW IT kapasitesi bulunan, büyümeye uygun tesisler kurulması varsayımına dayanıyor. Büyük ölçekli yapay zekâ eğitimi veya telekom operatörü düzeyinde uluslararası fiber ağ inşası bu bütçenin dışında.

2026 sektör karşılaştırmalarında standart veri merkezi inşaat maliyetleri yaklaşık 11,3 milyon dolar/MW, Kuzey Amerika'da daha geniş kapsamlı sıfırdan tesis geliştirme maliyeti ise ortalama 17,6 milyon dolar/MW olarak raporlanıyor. Bu tutarlar sunucu ve GPU yatırımlarının tamamını kapsamıyor. [[nextmsc.com]](https://www.nextmsc.com/industry-deep-dive/data-centre-cost-per-mw-by-region), [[theloadatlas.com]](https://theloadatlas.com/guides/data-center-construction-cost-per-mw/)

Aşağıdaki hesaplar **QB Networks için oluşturduğum ön fizibilite varsayımlarıdır**, yüklenici teklifleri veya kesin piyasa fiyatları değildir.
## 1. Hangi hizmetleri barındıracağız?
Paylaştığın altyapı planından hareketle hizmetleri altı gruba ayırıyorum.

| Hizmet grubu | Teknolojiler |
| --- | --- |
| Kod barındırma ve CI/CD | Forgejo, Woodpecker |
| İletişim | Mattermost, Mastodon, Discourse |
| Konferans ve telefon | Jitsi, Galene, Asterisk, Jami entegrasyonları |
| Depolama ve yayın | Nextcloud, PeerTube |
| Bilgi ve web | MediaWiki, statik web hizmetleri |
| Bulut ve Ar-Ge | Proxmox, OpenStack, PSD, özel bulut geliştirme |
Bunlara ek olarak:

- Siber güvenlik laboratuvarları

- GNU/Linux ve BSD geliştirme ortamları

- Dağıtık derleme sunucuları

- Yedekleme ve felaket kurtarma

- Yapay zekâ araştırmaları

- Sanallaştırma teknolojileri Ar-Ge'si

için de kapasite ayırıyorum.

---
# 2. Dünya çapında 10 lokasyon
İlk tasarım önerim:

| No. | Lokasyon | Görev |
| --- | --- | --- |
| 1 | İstanbul, Türkiye | Genel merkez, Ar-Ge ve bulut |
| 2 | Frankfurt, Almanya | Avrupa bulut hizmetleri |
| 3 | Londra, İngiltere | Avrupa iletişim altyapısı |
| 4 | Virginia, ABD | Kuzey Amerika bulut hizmetleri |
| 5 | Dallas, ABD | Kuzey Amerika yedekleme |
| 6 | São Paulo, Brezilya | Güney Amerika |
| 7 | Singapur | Güneydoğu Asya |
| 8 | Tokyo, Japonya | Doğu Asya |
| 9 | Mumbai, Hindistan | Güney Asya |
| 10 | Johannesburg, Güney Afrika | Afrika |
Bunlar kesin yer seçimleri değil, coğrafi kapsama için önerdiğim adaylardır. Elektrik bağlantısı, arazi, jeolojik riskler, veri egemenliği, fiber erişimi ve izinler incelenmeden satın alma kararı verilmemeli.

Her veri merkezinin başlangıç tasarımında:

- 1 MW kullanılabilir IT güç kapasitesi

- Yedekli enerji dağıtımı

- UPS ve jeneratör altyapısı

- Yedekli soğutma

- İki bağımsız operatör üzerinden bağlantı

- Fiziksel güvenlik

- Sunucu ve depolama salonları

- Genişleme alanı

öngörüyorum.

**Önemli:** 3-2-1 yedekleme kuralı, her veri merkezinin üç kopyasını kurmak demek değildir. Üç veri kopyası, iki farklı depolama ortamı ve en az bir uzak kopya anlamına gelir. [[sentinelone.com]](https://www.sentinelone.com/cybersecurity-101/cybersecurity/3-2-1-backup-strategy/)

Ayrıca hizmet sürekliliği için aktif-aktif veya aktif-pasif bölgeler, yedeklemeden ayrı tasarlanmalıdır.

---
# 3. Başlangıçta kaç sunucu gerekli?
Benim önerim, ilk aşamada **lokasyon başına 60 fiziksel sunucu**.

| Sunucu türü | Lokasyon başına | 10 lokasyon |
| --- | ---: | ---: |
| Sanallaştırma / Compute | 24 | 240 |
| Ceph depolama | 12 | 120 |
| Yedekleme | 6 | 60 |
| Ağ ve güvenlik hizmetleri | 4 | 40 |
| Yönetim ve izleme | 4 | 40 |
| CI/CD ve derleme | 6 | 60 |
| Ar-Ge ve test | 4 | 40 |
| **Toplam** | **60** | **600** |
Bu, kapasite hesabından ziyade hizmet çeşitliliği ve görev ayrımı için hazırladığım ilk mimari öneridir.

Örneğin 24 compute sunucusunun her biri:

- 64 fiziksel CPU çekirdeği

- 512 GB RAM

- Çift 25 GbE bağlantı

taşıyorsa bir lokasyonda yaklaşık:

- 1.536 fiziksel CPU çekirdeği

- 12 TB RAM

elde edilir.

Bütün lokasyonlarda toplam 15.360 fiziksel çekirdek ve 120 TB RAM bulunur.

Bunlar sanal makinelere tamamen tahsis edilebilecek rakamlar değildir. Yüksek erişilebilirlik rezervleri, hypervisor yükü ve arızalı düğüm toleransı düşülmelidir.

**600 sunucunun ilk günden alınması zorunlu değil.** Talep henüz oluşmadıysa 10 lokasyonun her birini 12–20 sunucuyla açmak daha ekonomik olabilir.

---
# 4. Yatırım bütçesi
Aşağıdaki modelde tüm tutarlar milyon ABD dolarıdır.

| Yatırım kalemi | 10 lokasyon toplamı |
| --- | ---: |
| Arazi ve saha hazırlığı | 15–35 |
| Bina, elektrik, UPS, jeneratör, soğutma | 120–190 |
| Sunucular ve depolama | 15–30 |
| Ağ, güvenlik ve fiber bağlantı kurulumları | 12–25 |
| Yazılım entegrasyonu ve otomasyon | 5–12 |
| İlk iki yıllık personel | 35–65 |
| Ar-Ge ve özgün bulut geliştirme | 15–35 |
| Hukuk, izin, sigorta, danışmanlık | 8–18 |
| İlk dönem enerji ve işletme giderleri | 15–30 |
| Beklenmeyen gider rezervi | 35–65 |
| **Toplam** | **275–470 milyon $** |
Bu tablo, standart CPU ağırlıklı altyapıya ve benim maliyet varsayımlarıma dayanıyor. Ülkeye göre değişen vergi, gümrük, elektrik bağlantısı ve finansman koşulları bütçeyi önemli ölçüde değiştirebilir.

Bu nedenle yatırım komitesine sunulacak **ihtiyatlı bütçe aralığını 300–600 milyon dolar** olarak belirlerdim.

600 milyon dolar, kesin harcama tahmini değil; fiyat değişimleri ve proje riskleri için daha geniş bir finansman tavanıdır.

---
# 5. Personel ihtiyacı
10 lokasyonun 24 saat işletilmesi için benim başlangıç kadro önerim:

| Personel grubu | Kişi |
| --- | ---: |
| Veri merkezi operasyonları | 80 |
| Elektrik, mekanik ve tesis mühendisliği | 40 |
| Sistem yöneticileri | 30 |
| Ağ mühendisleri | 20 |
| Siber güvenlik / SOC | 20 |
| Bulut ve DevOps mühendisleri | 25 |
| Yazılım geliştiriciler | 30 |
| Ar-Ge mühendisleri | 20 |
| Teknik destek ve müşteri hizmetleri | 20 |
| Yönetim, finans, hukuk ve satın alma | 15 |
| **Toplam** | **300 kişi** |
Bu 300 kişilik organizasyon, önerdiğim hedef işletme kadrosudur. İnşaat yüklenicilerinin çalışanlarını kapsamıyor.

Tesis başına ortalama 30 kişi gibi görünse de çalışanların önemli bölümü merkezi ekiplerde bulunabilir.

Özellikle senin düşündüğün eğitim modeline uygun olarak:

**Project Lead Developer → Alan liderleri → Committers → Contributors**

zincirini Ar-Ge ve yazılım geliştirme tarafında uygulayabiliriz.

Ancak 24 saat çalışan veri merkezi operasyonlarında vardiya mühendisleri ve tesis sorumluları için ayrıca yetki ve nöbet organizasyonu gerekir.

---
# 6. Proxmox → OpenStack → Özgün Bulut
Bu geçişi üç aşamada planlardım.
### Aşama 1: Proxmox
İlk üretim altyapısı:

- Proxmox VE

- Ceph

- Proxmox Backup Server

- Debian GNU/Linux

- Prometheus ve Grafana

- Ansible

Burada amaç, ticari hizmetleri başlatırken ekibin dağıtık sistem işletme deneyimi kazanmasıdır.
### Aşama 2: OpenStack
Ardından:

- Nova

- Neutron

- Cinder

- Keystone

- Glance

- Horizon

- Swift veya Ceph tabanlı nesne depolama

üzerinden daha kapsamlı bir IaaS platformu geliştirebilirsiniz.

Proxmox ile OpenStack arasında tek seferlik geçiş yapmak yerine, iki platformu belirli bir süre ayrı kümelerde çalıştırmayı öneriyorum.
### Aşama 3: QB Networks özgün bulut platformu
Bu aşamada özgün geliştirme alanları:

1. Sanal makine yaşam döngüsü yönetimi

2. Dağıtık kaynak zamanlayıcısı

3. Ağ yönetim düzlemi

4. Depolama yönetim katmanı

5. Kimlik ve erişim yönetimi

6. Çok bölgeli orkestrasyon

7. API ve yönetim arayüzleri

8. Ölçümleme ve faturalandırma

olabilir.

**Benim teknik önerim:** İlk aşamada yeni bir hypervisor yazmak yerine KVM üzerinde özgün bir yönetim ve orkestrasyon katmanı geliştirin. Böylece işletim sistemi ve sanallaştırma Ar-Ge'si, çalışan ticari hizmetlerden ayrılmış olur.

---
# 7. 3-2-1 yedekleme mimarisi
Örneğin İstanbul'daki kritik bir Forgejo veri kümesi için:

| Kopya | Konum | Depolama |
| --- | --- | --- |
| 1 | İstanbul | Üretim Ceph |
| 2 | İstanbul | Ayrı yedekleme sistemi |
| 3 | Frankfurt | Uzak, değiştirilemez yedek |
İkinci ve üçüncü kopyaların farklı hata alanlarında ve uygun depolama ortamlarında bulunmasını sağlamak gerekir.

Ayrıca düzenli geri yükleme testleri yapılmalıdır.

10 lokasyon arasında bütün veriyi üçer kez kopyalamak yerine, veri sınıflarına göre yedekleme politikası oluşturmak daha mantıklıdır.

Örneğin:

- Kaynak kodları: yüksek koruma

- Müşteri verileri: sözleşmeye uygun bölgesel koruma

- CI/CD geçici çıktıları: kısa saklama süresi

- Kamuya açık medya: replikasyon ve gerektiğinde yeniden oluşturma

- Şifreleme anahtarları: ayrı güvenlik ve kurtarma politikası

---
# 8. Ben olsam yatırımı nasıl başlatırdım?
600 fiziksel sunucuyla 10 binayı aynı anda açmazdım.

| Aşama | Kapsam | Önerdiğim yaklaşım |
| --- | --- | --- |
| 1 | İstanbul | 12–20 sunuculu laboratuvar ve ilk üretim |
| 2 | İstanbul + Frankfurt | İki bölgeli bulut, yedekleme |
| 3 | Üçüncü bölge | Coğrafi felaket kurtarma |
| 4 | 5 lokasyon | Uluslararası hizmet genişlemesi |
| 5 | 10 lokasyon | Tam küresel altyapı |
İlk üç aşamada kiralık veri merkezi alanı kullanarak müşteri talebini ve işletme modelini doğrulamak, sonrasında kendi binalarınızı inşa etmek finansal riski azaltabilir.
## Sonuç
QB Networks, Masscollabs Services ve PSD ekosistemi için benim başlangıç hedefim şöyle olurdu:

| Ölçüt | Planlama hedefi |
| --- | ---: |
| Küresel lokasyon | 10 |
| Başlangıç fiziksel sunucu | 600 |
| İlk aşama IT kapasitesi | 10 MW |
| Hedef işletme personeli | 300 |
| İlk iki yıl Ar-Ge bütçesi | 15–35 milyon $ |
| İhtiyatlı toplam yatırım bütçesi | **300–600 milyon $** |
Bu modelin en önemli belirsizliği sunucu sayısı değil, **müşteri kapasitesi ve hizmet seviyesi hedefleri**.

Örneğin 10 lokasyonda 1 MW'lık tesis kurmak ile her lokasyonda 10 MW'lık ticari bulut merkezi kurmak tamamen farklı yatırımlardır.

**Benim sana kritik sorum şu, Mert:**

QB Networks'ün 10 veri merkezi için hedeflediğin ölçek hangisi?

1. **Küçük:** Her lokasyonda 100 fiziksel sunucu.

2. **Orta:** Her lokasyonda 1.000 fiziksel sunucu.

3. **Büyük:** Her lokasyonda 10.000 fiziksel sunucu.

4. **Hyperscale:** Her lokasyonda 100.000 fiziksel sunucu.

Bunu belirlersek arazi büyüklüğünden MW ihtiyacına, inşaat bütçesinden yıllık personel ve Ar-Ge giderlerine kadar çok daha gerçekçi bir **10 lokasyonlu yatırım fizibilitesi** hazırlayabiliriz.
