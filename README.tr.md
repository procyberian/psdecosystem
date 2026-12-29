# PSD Ekosistemi Belgeleri

Bu depo, PSD Ekosistemi ile ilgili proje, yazılım, altyapı ve lisans
belgelerini bir araya getirir. İçerik ağırlıklı olarak PDF yayınlarından,
bunun yanında düzenlenebilir ODT belgelerinden, bir PPTX sunumundan ve düz
metin bir öneriden oluşur. [ABD İngilizcesi README](<README.md>) dosyası da
mevcuttur.
Bu belge Türkiye Türkçesiyle yazılmıştır; İngilizce sürüm ise hafif ve
konuşma diline yakın bir New York üslubunda ABD İngilizcesi kullanır.

## Belge Kütüphanesi

### PSD Ekosistemi ve GNU/Linux

- [PSD Ekosistemi, 1. belge](<ecosystem/PSD_Ecosystem.pdf>)
- [PSD Ekosistemi, 2. belge](<ecosystem/PSD_Ecosystem2.pdf>)
- [PSD Ekosistemi, 3. belge](<ecosystem/PSD_Ecosystem3.pdf>)
- [PSD nedir?](<ecosystem/psdnedir.pdf>)
- [Sivil PSD GNU/Linux Copyleft](<ecosystem/psdgnulinux_sivil_copyleft.pdf>)
- [Linux çekirdeğini modifiye eden şirketler ve amaçları](<ecosystem/linux_kernel_modifikasyonlari.pdf>)
- [Yazılım dünyasının bilinen manifestoları](<ecosystem/Yazılım Dünyasının Bilinen Manifestoları.md>): Agile, UNIX felsefesi, GNU, The Cathedral and the Bazaar, Reactive, DevOps ve CAMS, Software Craftsmanship, The Conscience of a Hacker, No Silver Bullet ve Cluetrain manifestolarına genel bir bakış ve önerilen ilk beş okuma listesi.
- [Ofis yazılımı sürüm stratejisi](<ecosystem/Ofis Yazılımı Sürüm Stratejisi.pdf>): İç kullanımdan (dogfooding) pilot kurumlara, beta, release candidate ve kararlı LTS sürümlerine uzanan aşamalı sürüm modeli ile Microsoft 365 tarzı Canary, Insider, Current, Enterprise ve LTSC kanalları.
- [GNU/Linux dağıtımı depo ve mimari politikaları](<ecosystem/policies.pdf>): Debian'ın main, contrib, non-free ve non-free-firmware kategorileri, Debian ile Ubuntu depo modelleri, çekirdek/topluluk/üçüncü taraf hibrit yönetişim yapısı ve GCC odaklı, sıfıra yakın bağımlılıklı GNOME dağıtım mimarisi.
- [Temel depo mimarisi ve lisans politikası](<ecosystem/base.pdf>): Başlangıç için free ve non-free olmak üzere iki katmanlı depo modeli, tek yönlü bağımlılık kuralları, stratejik avantajlar ve dağıtım büyüdükçe core, community, firmware ve commercial alt dallarına ayrılma yolu.

### Yazılım Geliştirme ve Açık Kaynak

- [Yazılım geliştirme ve açık kaynak yol haritası](<development/openfirst.pdf>): Temel pratiklerden kendi ürününü çıkarmaya ve açık kaynak dünyasında tanınmaya uzanan rehber; bilinçli pratik, kod incelemesi, eşli programlama, sistem tasarımı, test odaklı geliştirme, open-core ve MVP stratejisi, good first issue katkıları, dokümantasyon ve build in public konularını ele alır.
- [Valgrind aracının kod kalitesi ve mimari analizi](<development/valgrind_kod_kalitesi.pdf>): Valgrind'in sıfır dış bağımlılıklı tasarımını, VEX ara dilini ve dinamik ikili enstrümantasyonunu; kod standartlarını, regresyon testlerini, iş parçacığı serileştirmesinden kaynaklanan sınırlamaları ve derleyici tabanlı sanitizer'lara geçişi ele alan sistem programlama incelemesi.
- [Assembly, C ve C++ karşılaştırması ve AGPLv3-or-later odaklı paket yöneticisi mimarisi](<development/assembly_c_cpp_ve_paket_yoneticisi.pdf>): İki bölümlük sistem programlama yazısı. İlk bölüm Assembly, C ve C++ dillerini soyutlama düzeyi, taşınabilirlik, bellek yönetimi, derleme süreci ve kullanım alanları açısından karşılaştırır; ikinci bölüm GNU Toolchain üzerinde saf C ve C++ ile kendi kendini derleyebilen, kaynak koddan derleme, izole ve çapraz derleme, SPDX lisans denetimi, AGPLv3-or-later için otomatik kaynak kod paketlemesi, ELF/ABI doğrulaması ve atomik geri alma sunan özgün paket yöneticisi mimarisini ve dört aşamalı yol haritasını ele alır.

### Kullanıcı Arayüzleri ve Geliştirme

- [PSD TUI](<interfaces/psdtui.pdf>) ve [PSD TUI, 2. belge](<interfaces/psdtui2.pdf>)
- [C++ Çekirdeği](<kernel/cppkernel.pdf>)
- [Çekirdek Programlama 101](<kernel/kernel_programming_101.pdf>)
- [Grafik arayüzlü ve Scheme destekli UEFI önyükleyici tasarımı](<kernel/bootloader.pdf>): Windows Boot Manager tarzı grafik arayüz, etkileşimli kurtarma REPL'i, gömülü s7 Scheme ve geri alma özellikli NixOS/Guix tarzı nesil yönetimi için mimari ve başlangıç kaynak kodu rehberi.
- [ARM gömülü sistemlerde GTK4, Phosh, C/C++/Assembly ve Guile Scheme mimarisi](<gtk/gnome_phosh.pdf>): Debian GNU/Linux tabanlı ARM sistemlerde Phosh ve GTK4/libadwaita arayüzü, GAS/C/C++ sistem katmanları, gömülü Guile REPL ile canlı betikleme ve Emacs/Geiser geliştirme araçlarını ele alan tam spektrumlu mimari analizi.
- [Çok dilli (polyglot) GTK4 ve Debian evrensel uygulama mimarisi](<gtk/polyglot_gtk_mimari.pdf>): GTK'yı sunum katmanı olarak konumlandıran; GObject Introspection ile sistem ve betik dillerine bağlayıcılar, C ABI, D-Bus ve soket köprüleri üzerinden masaüstü, Phosh mobil ve arayüzsüz sunucular için tek kod tabanı öneren mimari.
- [Çerçeve tabanlı yapay zeka ile işletim sistemine entegre yapay zeka](<kernel/work.pdf>)
- [Linux ve GNU geliştiricileri: Linux çekirdeğini çatallama ve lisanslama](<kernel/linuxgnudevelopers.pdf>)
- [Hurd için C++ ile kullanıcı alanı sürücüsü yazabilir miyim?](<kernel/C++ Can I write userspace drivers with C++ for hurd.pdf>)
- [Hurd](<kernel/hurd.pdf>)
- [Linux ve C++](<kernel/linuxcpp.pdf>)
- [C++ ile bellek yönetimi](<kernel/memcpp.pdf>)
- [Linux çekirdeği güvenliği öğrenme yol haritası: çekirdek geliştirmeden sorumlu araştırmaya](<kernel/psdexploit.pdf>) ([düzenlenebilir ODT](<kernel/psdexploit.odt>))
- [Linux için ağ alt sistemi](<networking/network subsystem for linux.pdf>)
- [Federe metin tabanlı sohbet ağı mimarisi ve IRC otomasyonu rehberi (İngilizce)](<networking/federated-irc-architecture-guide.pdf>)
- [Özel Matrix ve Element kurulumu rehberi (İngilizce)](<networking/matrix.pdf>): Sunucu yalıtımını, istemci özelleştirmesini, LDAP ve Active Directory entegrasyonunu ve farklı platformlardaki istemcileri ele alır.
- [matrix-rust-sdk sunumu (İngilizce)](<networking/matrix_rust_sdk_nyc_presentation.pptx>): SDK'nın mimarisini, şifrelemeyi, asenkron bot örneğini, işletim konularını ve platformlar arası kullanımı ele alır.
- [İnternetin, ağ mühendisliğinin ve GNU Emacs ekosisteminin evrimi](<networking/evo.pdf>): İnternetin ve ağ mühendisliğinin tarihini, ağ yığınlarının BSD, macOS, Linux ve Windows'ta nasıl kodlandığını ve GNU Emacs'in paralel evrimini ele alır.
- [Unix geliştirme](<unix/unixdev.pdf>) ([düzenlenebilir ODT](<unix/unixdev.odt>))

### Lisp ve Kabuk Dilleri

- [QShell deposunu inceleme rehberi](<lisp/bu depoda dikkat etmem gereken yerler nelerdir qsh.pdf>) ([Markdown](<lisp/bu depoda dikkat etmem gereken yerler nelerdir qsh.md>)): Guile tabanlı mimariyi, incelenmesi gereken temel dizinleri ve sistem betiklerinde QShell kullanımını ele alan Türkçe bir rehber.
- [Dünyayı yazılım yiyorsa, yazılımı Emacs yönetir](<lisp/gnuemacs.pdf>): İnsan ihtiyaçları, bilgisayar, yazılım, Emacs ve Emacs Lisp arasında dört halkalı bir mantık zinciri kuran teknoloji felsefesi denemesi.
- [QShell Lisp DSL mimarisi ve tasarım rehberi](<lisp/qshell_lisp.pdf>): Sistem ve yapılandırma yönetimi için Lisp tabanlı DSL tasarımı; gömülü ve bağımsız yorumlayıcı yaklaşımları, GNU Guile örneği, C/C++ ile sıfırdan Lisp çekirdeği bileşenleri, sandboxing, atomik güncellemeler ve statik sıfır bağımlılıklı paketleme.
- [GNU Emacs ekosistemi ve Visual Studio Enterprise karşılaştırması](<lisp/gnuemacs01.pdf>): GNU Assembler, C ve C++ sistem programlama için teknik karşılaştırma ve Ubuntu üzerinde açık kaynak araç zinciriyle oyun motoru geliştirme önerileri.

### Dağıtım Planlaması

- [PSD deposu değerlendirmesi ve mimari görünümü](<distributions/bu depoda dikkat etmem gereken yerler nelerdir qsh 1.pdf>) ([Markdown](<distributions/bu depoda dikkat etmem gereken yerler nelerdir qsh 1.md>)): Depoyu tasarım belgeleri olarak değerlendiren, öngörülen Çekirdek, UMFS, Guile ve QShell katmanlarını ve önerilen öncelikleri ele alan Türkçe belge.
- [Git platformlarında sürüm yayımlama süreçleri, API'ler ve açık kaynak durumu](<distributions/release_tools.pdf>): GitHub, GitLab, Forgejo ve Codeberg üzerindeki sürüm yayımlama süreçlerini, CLI araçlarının kullandığı API'leri, platformların lisans durumunu ve OpenAPI tanımlarını ele alan Türkçe genel bakış.

### MassForge

- [Git ve CI/CD platformu mimari tasarımı](<massforge/git_platform_mimari_tasarimi.pdf>) ([Markdown](<massforge/git_platform_mimari_tasarimi.md>)): C/C++ ve GNU Assembler odaklı, yüksek performanslı bir Git ve CI/CD platformunun çekirdek, depolama, CI/CD motoru, web teknolojileri ve ölçekleme başlıklarını kapsayan mimari yol haritası.
- [Forgejo kayıt onayı ve yönetici bildirim ayarları](<massforge/forgejo-kayit-onay-ayarlari.pdf>): Kayıt onayı ve e-posta bildirimlerinin yapılandırılmasını, Forgejo'nun yeniden başlatılmasını ve e-posta gönderiminin test edilmesini anlatan Türkçe rehber.
- [Forgejo ve Woodpecker CI altyapı ve bütçe planı](<massforge/forgejo_infrastructure.pdf>): Çoklu mimaride derleme ve donanım testleri için önerilen altyapıyı, donanım ihtiyaçlarını, veri merkezi kapasitesini ve tahmini maliyetleri ele alan Türkçe rapor.
- [MassForge mimari değerlendirmesi: "Centrum & Next" küresel federasyon modeli](<massforge/massforge.pdf>) ([düz metin](<massforge/massforge.txt>)): Tek alan adı ile bağımsız alan adları arasındaki federasyon tercihlerini, ActivityPub ve ForgeFed bağlantılarını, coğrafi katmanları ve petabayt ölçeğinde yedekliliği ele alan değerlendirme.
- [MassForge proje detayları: teknik mimari, geçiş ve lisanslama](<massforge/massforgedetails.pdf>): Forgejo ve Woodpecker CI ile AGPL-3.0-or-later lisans uyumunu, Strangler Fig geçişini, monorepo düzenini ve temiz oda yeniden yazım kurallarını ele alır.
- [MassForge mimarisi ve federasyon yönetimi özeti](<massforge/massforge_mimarisi_ozeti.pdf>): C/C++23 ve GNU Assembler geçişini, "Centrum & Next" katmanlarını, teknoloji yığınını ve Forgejo ile Woodpecker CI göçünü ele alan özet rapor.
- [Git barındırma platformları ve altyapı rehberi](<massforge/gitservers.pdf>): Bulut, kendi sunucuda barındırma, P2P, federe, Tor/I2P, e-posta listesi ve düşük seviyeli Git barındırma yaklaşımlarını kapsayan geniş bir rehber.
- [Birleştirme sonrası pull request dalını otomatik silme (İngilizce)](<massforge/pullrequestdeletebranch.pdf>): GitHub, GitLab, Azure DevOps ve Bitbucket'taki ayarları ve alternatif çözümleri karşılaştırır.
- [MassForge ve bağımsız Git ekosisteminin geleceği (Türkçe video)](<massforge/MassForge_ve_Bağımsız_Git_Ekosisteminin_Geleceği.mp4>): MassForge vizyonunu ve bağımsız bir Git ekosistemini ele alan video.
- [Git forge ve örnek karşılaştırma rehberi (İngilizce)](<massforge/forgejos.pdf>): Forgejo ile SourceHut'u karşılaştırır; ardından Codeberg, Disroot Git ve Masscollabs Forgejo örneklerini yönetişim, gizlilik, ölçek ve CI/CD açısından ele alır.

### Amassivus

- [On Lokasyonlu Veri Merkezi Bütçesi](<amassivus/On Lokasyonlu Veri Merkezi Bütçesi.pdf>) ([Markdown](<amassivus/On Lokasyonlu Veri Merkezi Bütçesi.md>)): QB Networks için dünyanın farklı bölgelerinde sıfırdan on veri merkezi kurulmasına yönelik ön fizibilite çalışması. Lokasyon başına yaklaşık 1 MW IT kapasitesi, toplam 600 fiziksel sunucu ve 300 kişilik işletme kadrosu varsayımıyla barındırılacak altı hizmet grubunu, aday şehirleri, yedekli enerji ve soğutmayı, 3-2-1 yedekleme mimarisini, Proxmox → OpenStack → özgün bulut geçişini, beş aşamalı açılım planını ve 300–600 milyon dolarlık ihtiyatlı yatırım aralığını ele alır.
- [On Lokasyonlu Veri Merkezi Bütçesi 1: On Yıllık Plan](<amassivus/On Lokasyonlu Veri Merkezi Bütçesi 1.pdf>) ([Markdown](<amassivus/On Lokasyonlu Veri Merkezi Bütçesi 1.md>)): Aynı on lokasyon, 600 sunucu ve 300 personel temeli üzerinden 2027–2036 dönemi için hazırlanmış on yıllık bütçe modeli. 220 milyon dolarlık ilk yatırımı (CAPEX), ilk tam işletme yılında 62,26 milyon dolarlık işletme giderini (OPEX), 5. ve 8. yıllardaki donanım yenilemelerini ve %15 risk rezervini kapsayarak yaklaşık 1,14 milyar dolarlık toplam finansman ihtiyacına ulaşır; vergiler, finansman maliyetleri, büyük GPU kümeleri ve uluslararası telekom omurgası gibi model dışında kalan kalemleri de sıralar.

### Hizmet ve Güvenilirlik Mühendisliği

- [Görev kritik hizmet manifestosu (İngilizce)](<serve/mission_critical_service_manifesto.pdf>) ([Markdown](<serve/mission_critical_service_manifesto.md>)): İnsanlığa hizmet olarak kod yazmayı, 7/24/365 güvenilirliği, tek nokta arızası olmamasını, savunmacı mühendisliği, gözlemlenebilirliği ve hızlı kurtarmayı ele alan mühendislik ilkeleri.
- [İnsanlığa hizmet manifestosu](<serve/insanliga_hizmet_manifestosu.pdf>) ([Markdown](<serve/insanliga_hizmet_manifestosu.md>)): Aynı manifestonun Türkçe sürümü; görev kritik ve hayat kritik sistemlerde hizmet, emanet ve ihsan bilincini merkeze alır.

### Topluluklar, Kuruluşlar ve Hizmetler

- [KamuNet](<networking/kamunet.pdf>)
- [DAO](<organizations/dao.pdf>) ([düzenlenebilir ODT](<organizations/dao.odt>))
- [QB Networks girişim önerisi](<organizations/qbnetworks_startup.pdf>) ([düzenlenebilir ODT](<organizations/qbnetworks_startup.odt>); [düz metin](<organizations/qbnetworks_startup.txt>))
- [Serebral](<organizations/serebral.pdf>)
- [MassCollabs hizmetleri](<organizations/mass.tr.pdf>)
- [Açık kaynak ve dış kaynak partnerlikleri temelinde büyüme ve paydaşlık stratejileri](<organizations/partnersecosystem.pdf>) ([Markdown](<organizations/partnersecosystem.md>)): yalın çekirdek ekip, ticari teknoloji üreticileri ve açık kaynak vakıflarıyla ittifaklar, sektörel dikeyler ile bağımlılık, kalite ve gelir paylaşımı risklerini ele alan partnerlik temelli büyüme yazısı.

### PSD Organizasyonu ve Yönetişim

- [PSD kurucu rehberi (Türkçe)](<psdorgdoc/PSD_TR.md>) ([PDF](<psdorgdoc/psd_tr.pdf>); [İngilizce Markdown](<psdorgdoc/PSD_EN.md>), [PDF](<psdorgdoc/psd_en.pdf>); [tam bütünleşik Türkçe rehber](<psdorgdoc/psd.pdf>)): manifesto, free ve non-free depo mimarisi, GCC odaklı bağımlılık politikaları ve davranış kurallarını bir arada sunar.
- [PSD felsefi ve yapısal manifestosu](<psdorgdoc/we.pdf>): materyalist ve pragmatik UNIX mühendisliği, Ubuntu felsefesi ve karşılıklı yardımlaşma, eşitlikçi ve şeffaf yönetişim ile açık kaynak iş modeli olmak üzere dört temel sütun.
- [Katkı ve Davranış Kuralları (Türkçe)](<psdorgdoc/COC_TR.md>) ([PDF](<psdorgdoc/coc_tr.pdf>); [İngilizce Markdown](<psdorgdoc/COC_EN.md>), [PDF](<psdorgdoc/coc_en.pdf>); [tam Türkçe sürüm](<psdorgdoc/coc.pdf>)): Ubuntu ve dayanışma ilkesi, makamsız yönetişim, materyalist iletişim, kabul edilemez davranışlar, lisans uyumu ve sorumlu güvenlik bildirimi.
- [Katkı rehberi (İngilizce)](<psdorgdoc/CONTRIBUTING.md>) ([PDF](<psdorgdoc/contributing.pdf>)): depo hedefi, dal ve commit standartları, Geliştirici Kaynak Sertifikası (DCO), zorunlu kriptografik imzalama ve hermetic derleme kontrolleri.
- [Güvenlik politikası (İngilizce)](<psdorgdoc/SECURITY.md>) ([PDF](<psdorgdoc/security.pdf>); [2. sürüm](<psdorgdoc/SECURITY (2).md>), [PDF](<psdorgdoc/security-v2.pdf>)): `abuse@qbnetworks.xyz` adresine özel bildirim, PGP anahtar hiyerarşisi, yanıt SLA'ları ve güvenli liman. 2. sürüm resmi GPG anahtar kimliği `0xA45FAA3685170E38` ile anahtar doğrulama komutlarını ekler.

### Lisanslama

- [Lisanslama 101](<licensing/lisanslama-101.pdf>) ve [Lisanslama 101, 2. belge](<licensing/lisanslama-101-2.pdf>)
- [BSD 3-Clause ve BNGPL karşılaştırması](<licensing/bsd3clause_vs_bngpl.pdf>)
- [BNGPL 1.0 veya sonrası kapsamında çerçeve](<licensing/framework_bngpl.pdf>)
- [Askerî BNGPL lisanslaması](<licensing/askerilisans.pdf>)
- [BNGPL 1.0](<licensing/bngpl-1.0.md>), [BNGPL 2.0](<licensing/bngpl-2.0.md>) ve [BNGPL 3.0](<licensing/bngpl-3.0.md>)
- [GNU Affero Genel Kamu Lisansı 3.0](<LICENSE>)
- [Creative Commons Atıf-AynıLisansla 4.0](<by-sa.markdown>)

### Dosya Sistemleri

- [Dosya sistemi ve Linux üzerinde dosya sistemi geliştirme rehberi](<filesystems/dosya_sistemi_rehberi.pdf>) ([Markdown](<filesystems/dosya_sistemi_rehberi.md>))
- [Disk güvenliği, dosya sistemleri (ZFS ve Ceph odaklı) ve adli bilişim rehberi](<filesystems/disk_ve_veri_guvenligi_rehberi.pdf>) ([Markdown](<filesystems/disk_ve_veri_guvenligi_rehberi.md>))
- [Debian PSD UMFS rehberi](<filesystems/debianpsdumfs.pdf>) ([Markdown](<filesystems/debianpsdumfs.md>))
- [UMFS teorisi](<filesystems/umfs/umfs_theory.pdf>) ([Markdown](<filesystems/umfs/umfs_theory.md>))
- [UMFS bindings](<filesystems/umfs/bu yapida bindings ne anlama gelir.pdf>) ([Markdown](<filesystems/umfs/bu yapida bindings ne anlama gelir.md>))
- [UMFS bindings, bölüm 1: Guile](<filesystems/umfs/bu yapida bindings ne anlama gelir 1.pdf>) ([Markdown](<filesystems/umfs/bu yapida bindings ne anlama gelir 1.md>))
- [UMFS bindings, bölüm 2: lisanslama](<filesystems/umfs/bu yapida bindings ne anlama gelir 2.pdf>) ([Markdown](<filesystems/umfs/bu yapida bindings ne anlama gelir 2.md>))
- [ext2/ext3 kod analizi](<filesystems/ext2-3/ext2fs_kod_analizi.pdf>) ([Markdown](<filesystems/ext2-3/ext2fs_kod_analizi.md>))
- [Hurd dosya sistemi kılavuzu](<filesystems/hurd/hurd_filesystem_guide.pdf>) ([Markdown](<filesystems/hurd/hurd_filesystem_guide.md>))
- [PSD dosya sistemi kılavuzu](<filesystems/psdfs/psd_dosya_sistemi_kilavuzu.pdf>) ([Markdown](<filesystems/psdfs/psd_dosya_sistemi_kilavuzu.md>))
- [ReFS ve Windows dosya sistemleri raporu](<filesystems/windowsfs/refs_ve_windows_dosya_sistemleri_raporu.pdf>) ([Markdown](<filesystems/windowsfs/refs_ve_windows_dosya_sistemleri_raporu.md>))

### Toplum ve Lisans Analizi

- [AGPL ve BNGPL lisanslarının Marksist açıdan karşılaştırılması](<society/lisans_society.pdf>) ([Markdown](<society/lisans_society.md>))
- [AGPL ve BNGPL lisanslarının Marksist karşılaştırması](<society/lisanslarin_marksist_karsilastirmasi.pdf>) ([Markdown](<society/lisanslarin_marksist_karsilastirmasi.md>))
- [AGPL ve BNGPL lisanslarının genişletilmiş Marksist karşılaştırması, 2. sürüm](<society/lisanslarin_marksist_karsilastirmasi_v2.pdf>) ([Markdown](<society/lisanslarin_marksist_karsilastirmasi_v2.md>))
- [Marxist-Leninist/Sosyalist/Komünist bakış açısıyla iş dünyasının analizi](society/merkez.pdf)
- [AGPLv3-or-later ile Merkeziyetsiz iş ve organizasyon modeli](society/merkeziyetsiz.pdf)

### Bellek

- [Bellek genel bakışı](<memory/bellek.pdf>)
- [Bellek ayırma, 1. belge](<memory/malloc_1.pdf>)
- [Bellek ayırma, 2. belge](<memory/malloc_2.pdf>)
- [Segmentation fault nedir?](<memory/segmentation_fault_nedir.pdf>): Yaygın nedenleri, bellek korumasını ve GDB ile Valgrind kullanarak hata ayıklamayı ele alan Türkçe genel bakış.

## Proje Geçmişi

Depoda ilk commit'ten son proje commit'ine kadar yapılan değişikliklerin
özeti:

- **7 Ekim 2026:** Üç PSD Ekosistemi yayınıyla koleksiyon başlatıldı ve iki
  PSD TUI yayını eklendi.
- **8 Ekim 2026:** C++ çekirdekleri, Hurd, C++ kullanıcı alanı sürücüleri,
  Linux, bellek yönetimi, Linux ağ iletişimi ve KamuNet hakkında belgeler
  eklendi.
- **9 Ekim 2026:** Lisanslama kılavuzları, DAO yayınları, PSD'ye giriş ve QB
  Networks girişim önerisi eklendi. `.gitignore`, `README.md` ve başlangıçta
  MIT lisanslı `LICENSE` ile depo temelleri oluşturuldu.
- **10 Ekim 2026:** Unix geliştirme belgeleri eklendi; BNGPL 1.0 yayımlandı
  ve kök `LICENSE` ile README bu lisansa göre güncellendi.
- **11 Ekim 2026:** BSD 3-Clause ile BNGPL'yi karşılaştıran, BNGPL kapsamında
  bir çerçeveyi tanıtan, Serebral için LibreOffice desteğini belgeleyen ve
  MassCollabs hizmetlerini açıklayan yayınlar eklendi.
- **12 Ekim 2026:** BNGPL 2.0 ve 3.0 yayımlandı; kök lisans ve README
  güncellendi. Askerî BNGPL belgeleri eklendi ve sivil PSD GNU/Linux
  copyleft yayını için AGPLv3-or-later istisnası kaydedildi.
- **18 Ekim 2026:** `memory/` altına üç bellek yayını eklendi.
- **18 Ekim 2026:** AGPL 3.0 lisans metni eklendi; proje geçmişi ve lisans
  koşulları belgelerde açıklandı.
- **18 Ekim 2026:** *Çekirdek Programlama 101* yayını eklendi.
- **18 Ekim 2026:** Çerçeve tabanlı ile işletim sistemine entegre yapay zekayı
  anlatan `work.pdf` ve Linux çekirdeğini çatallamayı, GPLv2, GPLv3 ve AGPLv3
  lisanslama sonuçlarıyla birlikte ele alan `linuxgnudevelopers.pdf` eklendi.
- **24 Ekim 2026:** `filesystems/` altına ext2/ext3, Hurd, PSD ve ReFS/Windows dosya
  sistemlerini kapsayan, her biri Markdown ve PDF biçiminde dosya sistemi
  belgeleri eklendi.
- **25 Ekim 2026:** `society/` altına AGPL ve BNGPL lisanslarını Marksist
  açıdan karşılaştıran, Markdown ve PDF biçiminde Türkçe belge eklendi.
- **25 Ekim 2026:** `society/` altına AGPL ve BNGPL lisanslarının Marksist
  açıdan iki ek Türkçe karşılaştırması, genişletilmiş ikinci sürümü de dahil
  olmak üzere, Markdown ve PDF biçiminde eklendi.
- **26 Ekim 2026:** Yayınlar konu klasörlerinde düzenlendi; dosya sistemi ve
  toplum belgeleri mevcut konu klasörlerinde bırakıldı.
- **26 Ekim 2026:** `filesystems/umfs/umfs_theory` eklendi; UMFS (Universal Massive
  File System) tasarımını, çekirdek ve sistem betik katmanlarını ve yapay zeka
  değerlendirmelerini ele alan Türkçe belge, Markdown ve PDF biçiminde sunuldu.
- **26 Ekim 2026:** `filesystems/umfs/` altına dil bağlayıcılarını (bindings), Guile'ın
  gömülü Lisp motoru olarak kullanımını ve GNU AGPL v3 veya üzeri lisanslamayı
  ele alan üç Türkçe UMFS notu, Markdown ve PDF biçiminde eklendi.
- **26 Ekim 2026:** Guile tabanlı mimariyi, incelenmesi gereken temel
  dizinleri ve sistem betiklerinde QShell kullanımını ele alan Türkçe QShell
  depo rehberi Markdown ve PDF biçimlerinde eklendi.
- **26 Ekim 2026:** `distributions/` altına depoyu ve öngörülen Çekirdek, UMFS, Guile
  ve QShell mimarisini değerlendiren Türkçe belge, Markdown ve PDF biçiminde
  eklendi.
- **28 Ekim 2026:** `massforge/` altına C/C++ ve GNU Assembler odaklı,
  yüksek performanslı bir Git ve CI/CD platformunun mimari tasarımını anlatan
  Türkçe belge, Markdown ve PDF biçiminde eklendi.
- **31 Ekim 2026:** `filesystems/disk_ve_veri_guvenligi_rehberi` eklendi; disk
  güvenliğini, ZFS ve Ceph odaklı dosya sistemlerini ve adli bilişimi ele alan
  Türkçe rehber, Markdown ve PDF biçiminde sunuldu.
- **8 Kasım 2026:** `ecosystem/linux_kernel_modifikasyonlari.pdf` eklendi;
  Linux çekirdeğini modifiye eden şirketleri ve amaçlarını anlatan Türkçe
  genel bakış, PDF biçiminde sunuldu.
- **10 Kasım 2026:** `kernel/psdexploit` eklendi; çekirdek geliştirme, hata
  ayıklama, fuzzing ve sorumlu açıklamayı öne çıkaran Türkçe Linux çekirdeği
  güvenliği öğrenme yol haritası, düzenlenebilir ODT ve PDF biçiminde sunuldu.
- **11 Kasım 2026:** `networking/federated-irc-architecture-guide.pdf` eklendi;
  federe metin tabanlı sohbet ağı mimarisini ve IRC otomasyonunu anlatan
  İngilizce rehber, PDF biçiminde sunuldu.
- **11 Kasım 2026:** `bellek/`, `distro/`, `fs/` ve `lısp/` klasörleri sırasıyla
  `memory/`, `distributions/`, `filesystems/` ve `lisp/` olarak yeniden
  adlandırıldı; README bağlantıları güncellendi, dosya adları korundu.
- **12 Kasım 2026:** Git platformlarında sürüm yayımlama süreçlerini,
  CLI API'lerini, lisans durumlarını ve OpenAPI tanımlarını ele alan Türkçe
  `distributions/release_tools.pdf` belgesi eklendi.
- **12 Kasım 2026:** Forgejo'da kayıt onayını ve yönetici e-posta
  bildirimlerini yapılandırmayı anlatan Türkçe
  `massforge/forgejo-kayit-onay-ayarlari.pdf` rehberi eklendi.
- **12 Kasım 2026:** Segmentation fault hatalarını, nedenlerini ve hata
  ayıklama araçlarını ele alan Türkçe `memory/segmentation_fault_nedir.pdf`
  belgesi eklendi.
- **12 Kasım 2026:** Özel Matrix ve Element kurulumunu, kimlik doğrulama
  entegrasyonunu, sunucu yalıtımını ve istemci özelleştirmesini anlatan
  İngilizce `networking/matrix.pdf` rehberi eklendi.
- **12 Kasım 2026:** matrix-rust-sdk mimarisini, şifrelemeyi, asenkron bot
  örneğini ve platformlar arası kullanımı anlatan İngilizce
  `networking/matrix_rust_sdk_nyc_presentation.pptx` sunumu eklendi.
- **13 Kasım 2026:** Çoklu mimaride derleme ve donanım testlerini kapsayan
  Türkçe Forgejo ve Woodpecker CI altyapı ve bütçe planlama raporu
  `massforge/forgejo_infrastructure.pdf` eklendi.
- **14 Kasım 2026:** Program lisansı BNGPL 3.0 veya sonraki sürümden
  AGPL 3.0 veya sonraki sürüme değiştirildi; belgeler için CC BY-SA 4.0 veya
  sonraki sürüm belirlendi. CC BY-SA 4.0 metni eklendi, ayrı AGPL metni ve
  eski lisans istisnası dosyası kaldırıldı ve README lisans bildirimleri
  güncellendi.
- **14 Kasım 2026:** `society/merkez.pdf` adlı, iş dünyasını
  Marksist-Leninist, sosyalist ve komünist bakış açısıyla ele alan belge ile
  `society/merkeziyetsiz.pdf` adlı, AGPLv3-or-later odaklı merkeziyetsiz iş ve
  organizasyon modeli eklendi.
- **17 Kasım 2026:** Görev kritik hizmet manifestoları `serve/` altına
  İngilizce ve Türkçe olarak, her biri Markdown ve PDF biçiminde eklendi.
  Belgeler 7/24/365 güvenilirliği, savunmacı mühendisliği, gözlemlenebilirliği
  ve hayat kritik sistemlerde hızlı kurtarmayı ele alır.
- **23 Kasım 2026:** MassForge mimari değerlendirmesi PDF ve düz metin
  biçiminde eklendi. Belge "Centrum & Next" federasyon modelini, ActivityPub
  bağlantılarını, coğrafi katmanları ve petabayt ölçeğinde yedekliliği ele
  alır.
- **29 Kasım 2026:** MassForge teknik mimari, geçiş ve lisanslama rehberi
  eklendi. Rehber lisans uyumunu, Strangler Fig geçişini, monorepo düzenini ve
  temiz oda yeniden yazım kurallarını ele alır.
- **30 Kasım 2026:** MassForge mimarisi ve federasyon yönetimi özet raporu ile
  MassForge vizyonunu ve bağımsız bir Git ekosisteminin geleceğini ele alan
  video eklendi.
- **1 Aralık 2026:** Git barındırma platformları ve altyapı rehberi, birleştirme
  sonrası pull request dalını otomatik silmeye dair bir not ve İnternetin, ağ
  mühendisliğinin ve GNU Emacs ekosisteminin evrimini anlatan rehber eklendi.
- **6 Aralık 2026:** `ecosystem/Yazılım Dünyasının Bilinen Manifestoları.md`
  adlı, yazılım dünyasının bilinen manifestolarını ve önerilen bir okuma
  listesini ele alan Türkçe derleme ile `ecosystem/Ofis Yazılımı Sürüm
  Stratejisi.pdf` adlı, ofis yazılımı sürüm stratejisini ve Microsoft 365
  tarzı sürüm kanallarını anlatan Türkçe rehber eklendi.
- **6 Aralık 2026:** `ecosystem/policies.pdf` adlı, GNU/Linux dağıtımı depo ve
  mimari politikalarını ele alan Türkçe rehber eklendi. Rehber Debian ve Ubuntu
  depo modellerini, hibrit yönetişim yapısını ve GCC odaklı, sıfıra yakın
  bağımlılıklı GNOME dağıtım mimarisini kapsar.
- **6 Aralık 2026:** `ecosystem/base.pdf` adlı, temel depo mimarisi ve lisans
  politikasını ele alan Türkçe rehber eklendi. Rehber başlangıçtaki free ve
  non-free ayrımını, bağımlılık kurallarını ve daha ince depo dallarına geçiş
  yolunu kapsar.
- **6 Aralık 2026:** `psdorgdoc/` organizasyon belge seti eklendi. PSD kurucu
  rehberi ve manifestosu İngilizce ve Türkçe, Katkı ve Davranış Kuralları,
  katkı rehberi ve güvenlik politikasının resmi GPG anahtar ayrıntılarını
  içeren iki sürümü yer alıyor.
- **6 Aralık 2026:** İki Türkçe GNU Emacs belgesi eklendi: yazılım ve Emacs
  üzerine bir teknoloji felsefesi denemesi ile sistem programlama ve oyun motoru
  geliştirme için GNU Emacs ekosistemi ve Visual Studio Enterprise
  karşılaştırması.
- **7 Aralık 2026:** `massforge/forgejos.pdf` adlı, Forgejo ile SourceHut'u
  karşılaştıran ve Codeberg, Disroot Git ve Masscollabs Forgejo örneklerini
  inceleyen İngilizce rehber eklendi.
- **9 Aralık 2026:** `development/openfirst.pdf` adlı, mühendislik pratiği,
  ürün stratejisi, topluluk katkısı ve build in public konularını kapsayan
  Türkçe yazılım geliştirme ve açık kaynak yol haritası eklendi.
- **10 Aralık 2026:** `lisp/qshell_lisp.pdf` adlı, sistem ve yapılandırma
  yönetimi için Lisp tabanlı DSL tasarımını ele alan Türkçe rehber eklendi.
- **12 Aralık 2026:** Açık kaynak ve dış kaynak partnerlikleriyle büyümeyi ele
  alan Türkçe strateji yazısı `organizations/partnersecosystem.pdf` ve Markdown
  kaynağı eklendi.
- **13 Aralık 2026:** Valgrind'in kod kalitesini ve mimarisini sistem
  programlama açısından inceleyen Türkçe
  `development/valgrind_kod_kalitesi.pdf` belgesi eklendi.
- **14 Aralık 2026:** Grafik arayüz, etkileşimli REPL, Scheme betik desteği ve
  nesil yönetimi içeren UEFI önyükleyici tasarımını ele alan Türkçe
  `kernel/bootloader.pdf` eklendi; kök dizindeki kalan belgeler konu
  klasörlerine taşındı.
- **14 Aralık 2026:** `gtk/` altına iki Türkçe GTK4 mimari yazısı eklendi: ARM,
  Phosh, C/C++/Assembly ve Guile Scheme tam spektrum analizi ile masaüstü,
  mobil ve arayüzsüz Debian sistemleri için çok dilli GTK4 uygulama mimarisi.
- **28 Aralık 2026:** `amassivus/` altına QB Networks veri merkezi bütçesiyle
  ilgili iki Türkçe çalışma eklendi (Markdown ve PDF): 300–600 milyon dolarlık
  yatırım aralığını öngören on lokasyonlu ön fizibilite planı ile 2027–2036
  dönemi için yaklaşık 1,14 milyar dolarlık on yıllık bütçe modeli.
- **29 Aralık 2026:** Assembly, C ve C++ karşılaştırmasını ve kendi kendini
  derleyebilen, AGPLv3-or-later odaklı C/C++ paket yöneticisi mimarisini ele
  alan Türkçe `development/assembly_c_cpp_ve_paket_yoneticisi.pdf` eklendi.

[ChangeLog](<ChangeLog>), ilk commit'ten son proje commit'ine kadar olan
değişiklikleri tarih sırasıyla ve eklenen belgelerin adlarıyla kaydeder.

## License

Copyright (c) 2026-2027 PSD Authors.

This program is free software: you can redistribute it and/or modify
it under the terms of the GNU Affero General Public License as published
by the Free Software Foundation, either version 3 of the License, or
(at your option) any later version.

This program is distributed in the hope that it will be useful,
but WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE.  See the
GNU Affero General Public License for more details.

You should have received a copy of the GNU Affero General Public License
along with this program.  If not, see <https://www.gnu.org/licenses/>.

## Documentation License

[CC BY-SA 4.0 or later](by-sa.markdown)
