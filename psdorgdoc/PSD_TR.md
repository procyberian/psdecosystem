# Procyberian Systems Distribution (PSD) — Kurucu Rehber

## Bölüm 1: Manifesto ve Felsefe (WE)
**Procyberian Systems Distribution (PSD)**; teknik düzlemde modernize edilmiş **UNIX ilkelerini** ve materyalist mühendislik gerçekçiliğini, toplumsal düzlemde ise Afrika kökenli **Ubuntu felsefesini ("I am because we are")** benimseyen bütüncül bir bilişim projesidir.

* **We are a community for other communities, we are a company for other companies:** Sadece kendi kazancımız için değil; tüm açık kaynak toplulukları, Linux dağıtımları, eğitim ekosistemleri ve özel mülk yazılım/donanım üreticileriyle karşılıklı yardımlaşma yoluyla var oluruz.
* **Demokratik ve Makamsız Yapı:** Resmi bir siyasi etiket taşımaksızın pratikte dayanışmacı, %100 şeffaf ve makamsız bir organizasyon modeli uygularız.

---

## Bölüm 2: Temel Depo Mimarisi (BASE)
Başlangıç aşamasında PSD paket depoları, felsefi ve hukuki sınırları netleştirmek amacıyla iki temel katmana ayrılır:

| Depo Katmanı | Lisans ve Sahiplik | Kapsam |
| :--- | :--- | :--- |
| **`free`** | %100 Özgür / Açık Kaynak | Çekirdek sistem, GCC araç zinciri, GNOME bileşenleri ve toplulukça sahiplenilip değiştirilebilen tüm yazılımlar. |
| **`non-free`** | Kapalı Kaynak / Özel Mülk | Linux kernel firmware dosyaları, özel mülk sürücüler, kapalı kaynak framework/kütüphaneler, ticari uygulamalar ve bulut/internet servisleri. |

* **Tek Yönlü Bağımlılık Kuralı:** `free` deposundaki hiçbir paket, `non-free` deposundaki bir bileşene zorunlu bağımlı olamaz.

---

## Bölüm 3: Teknik İlkeler ve Bağımlılık Politikası (POLICIES)
* **GCC Odaklı Yalın Çekirdek:** Sistemin tamamı GCC araç zinciri ile derlenebilir (self-hosting) yapıda tutulur.
* **Sıfıra Yakın Bağımlılık:** Her commit'te sistemdeki gereksiz dış bağımlılıklar azaltılır; temel araçlar statik bağlama veya izole (hermetic) derleme reçeteleriyle inşa edilir.
* **Katmanlı Yapı (`core-base` ve `core-desktop`):** Saf C/GCC tabanlı çekirdek sistem (`core-base`) ile GNOME masaüstü yığını (`core-desktop`) birbirinden ayrıştırılarak hem sunucu hem masaüstü ortamlarında maksimum yalınlık sağlanır.
* **Atomik Güncelleme:** Her commit'te derlenen paketler içerik adreslemeli önbellek ile doğrulanır ve kullanıcı sisteminde atomik olarak devreye alınır.

---

## Bölüm 4: Katkı ve Davranış Kuralları (COC)
* Tüm katılımcılar eşit haklara sahiptir; ayrıcalıklı makam yoktur.
* İletişimde yapıcı, materyalist ve dayanışmacı dil zorunludur.
* Güvenlik bildirimleri kamuya açıklanmadan önce `abuse@qbnetworks.xyz` adresine iletilir.
