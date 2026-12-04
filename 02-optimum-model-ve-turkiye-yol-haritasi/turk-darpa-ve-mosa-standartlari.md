[← Ana Sayfa](../README.md) | [← Çekirdek-Uydu Hibrit Mimarisi](./cekirdek-uydu-hibrit-mimarisi.md) | [← Türkiye Yapısal Reform Önerileri](./turkiye-yapisal-reform-onerileri.md) | **Türk DARPA & MOSA Standartları**

---

# 🚀 Kurumsal ve Teknik Kaldıraçlar: İleri Savunma Araştırmaları Ajansı ("Türk DARPA"sı) ve MOSA Standartları

> [!IMPORTANT]
> **Çift Kaldıraç Prensibi:** Çekirdek-Uydu Hibrit Modeli'nin sahada çalışabilmesi iki temel kaldıraç gerektirir:
> 1. **Kurumsal Kaldıraç (Türk DARPA'sı):** Piyasanın fonlamadığı, klasik kamunun ise riskini alamadığı *yıkıcı teknolojileri (TRL 1–4)* üretmek.
> 2. **Teknik Kaldıraç (MOSA Standartları):** Üretilen yeni sensör, yazılım ve algoritmaları ana muharip platformlara *satıcı bağımlılığı (vendor lock-in) olmadan* tak-çalıştır hızıyla entegre etmek.

---

## Bölüm A: İleri Savunma Araştırmaları Ajansı ("Türk DARPA"sı) Kurumsal Tasarımı

Klasik savunma Ar-Ge kurumları, mevcut platformların **artımlı (incremental)** iyileştirmelerinde başarılıdır; ancak paradigmayı değiştiren (disruptive) teknolojiler —örneğin hayalet uçak mimarisi, GPS, internet (ARPANET) veya otonom sürüler— klasik ihale ve hibe bürokrasisinden doğmaz.

### 1. Yönetişim Yapısı ve Yasal Özerklik
* **Yatay ve Bürokrasiden Arındırılmış Organizasyon:** Ajans; yalnızca 3 katmandan oluşur: **Ajans Başkanı → Teknoloji Ofisi Direktörleri (4–6 Ofis) → Program Yöneticileri (PM)**. Ara onay komiteleri ve çoklu imza süreçleri kaldırılır.
* **Mevzuat Muafiyeti:** Özel kuruluş kanunu ile **4734 sayılı Kamu İhale Kanunu** ve klasik memuriyet/ücret skalalarından muaf tutulur. Kendi laboratuvar binasını veya dev kadrolarını kurmaz; tüm araştırmaları üniversiteler, derin teknoloji start-up'ları, KOBİ'ler ve vakıf şirketleri üzerinden sözleşmeli olarak yürütür.
* **Stratejik Hizalama:** Savunma Sanayii Başkanlığı (SSB) ve TSK'nın 15–20 yıllık tehdit öngörüleriyle hizalı çalışır, ancak proje seçiminde günlük operasyonel taleplerin baskısından bağımsızdır.
* **Ulusal Büyük Meydan Okuma (Grand Challenge) Yarışmaları:** Klasik ihale çağrılarına ek olarak, GPS'siz sürü İHA navigasyonu veya otonom siber savunma gibi somut zorluklarda üniversite ve start-up'ları doğrudan saha yarışmalarıyla fonlayan yüksek ödüllü açık teknoloji yarışmaları düzenler.
* **Şeffaf Bilgi Havuzu:** Başarıyla veya başarısızlıkla sonuçlanan her programın gizli olmayan (declassified) teknik bulguları, ulusal savunma inovasyon hafızasına işlenerek aynı deneylerin tekrar fonlanması engellenir.

### 2. Program Yöneticisi (PM) Modeli ve 3–5 Yıllık Görev Süresi
Ajansın motoru, kendi alanında dünya çapında yetkinliğe sahip, akademiden, savunma Ar-Ge'sinden veya derin teknoloji girişimlerinden **sabit 3–5 yıl süreyle** transfer edilen Program Yöneticileridir (PM):
* **Kurumsal Ataletin Önlenmesi:** Görev süresinin kesin olarak sınırlı olması, PM'de "kariyer koruma" güdüsünü ortadan kaldırır ve **"4 yıl içinde çığır açıcı bir sonuç üretme" (sense of urgency)** kültürü yaratır.
* **Geniş Yetki ve Bütçe Sorumluluğu:** Bir PM, kendi vizyonu doğrultusunda 50–150 milyon USD ölçeğinde bir teknoloji programını tasarlama, ekip seçme ve gerektiğinde başarısız alt projeyi tek imzayla sonlandırma yetkisine sahiptir.
* **Heilmeier Kriterleri (Proje Eleme Disiplini):** Ajansın fonlayacağı her program, fon almadan önce sekiz soruluk keskin bir teknik elemeden geçer:

| # | Heilmeier Sorusu (Türk DARPA Uyarlaması) | Değerlendirme ve Eleme Kriteri |
| :-: | :--- | :--- |
| **1** | Ne yapmaya çalışıyorsunuz? (Jargonsuz net tanım) | Hedeflenen kabiliyetin tek paragrafta, ölçülebilir fiziksel çıktıyla ifade edilmesi. |
| **2** | Bugün bu problem nasıl çözülüyor ve sınırları neler? | Mevcut küresel (ABD/Çin/AB) ve yerli sistemlerin teknik tavanının gerçekçi analizi. |
| **3** | Yaklaşımınızdaki radikal yenilik nedir? | Artımlı (%10–20) iyileştirme değil, mertebe (3x–10x) sıçrama potansiyeli araması. |
| **4** | Başarılı olursa harp doktrininde neyi değiştirir? | Asimetrik caydırıcılık, maliyet-etkinlik veya ambargo kırıcılık açısından stratejik etki. |
| **5** | Başlıca teknik riskler nelerdir? | Fiziksel/yazılımsal darboğazların gizlenmeden şeffaf biçimde masaya konması. |
| **6** | Maliyeti ve toplam takvimi nedir? | 2–4 yıllık kesin program ufku ve aşama bazlı kaynak planı. |
| **7** | Ara doğrulama sınavları (Go/No-Go) nelerdir? | 6–12 ayda bir laboratuvar veya sahada ölçülecek nesnel başarı eşikleri. |
| **8** | Başarılı olduğunda hangi platforma/sektöre geçecek? | Katman 1/2 entegrasyon yolu veya Dual-Use ticarileşme planının baştan tanımlanması. |

### 3. Başarısızlık Toleranslı Aşama Bazlı Fonlama (OTA — Other Transaction Authority Analoğu)
Klasik kamu fonlamasında projeler 3–5 yıllık sabit bütçelerle bağlanır ve teknik çıkmaza girilse bile "evrak tamamlamak" uğruna sürdürülür. Ajans, ABD'deki **OTA (Other Transaction Authority)** modelinin Türkiye uyarlamasını kullanır:
* **Portföy Riski ve Denetim Muafiyeti:** 10 yüksek riskli projeden 7–8'inin başarısız olması normal ve sağlıklı kabul edilir. Kuruluş kanununda, teknik hedefe ulaşılamaması nedeniyle sonlandırılan projelerin **kamu zararı doğurmayacağı** açıkça hükme bağlanır; Sayıştay ve mali denetim proje bazlı değil, **5 yıllık portföy getirisi ve usul şeffaflığı** üzerinden yapılır.
* **Sıkı Teknik Kilometre Taşları (Go/No-Go Kapıları):** Fonlar tek seferde değil, 6–12 aylık ölçülebilir fiziksel/yazılımsal hedeflere (milestone) bağlanır. Hedefi tutturamayan proje bürokratik ceza uygulanmadan hızla sonlandırılır (**Kill-Switch**) ve elde edilen negatif araştırma verisi ekosistemle paylaşılır.

```mermaid
flowchart LR
    ID["Fikir & PM Program Tasarımı<br/>(Heilmeier Kriterleri)"]
    S1["OTA Hızlı Sözleşme<br/>(≤ 45 Gün, İhale Kanunundan Muaf)"]
    P1["Faz 1: Kavram & Fizibilite<br/>(6–12 Ay | TRL 1→3)"]
    G1{"Go / No-Go<br/>Teknik Kapı 1"}
    P2["Faz 2: Laboratuvar Prototipi<br/>(12–18 Ay | TRL 3→5)"]
    G2{"Go / No-Go<br/>Teknik Kapı 2"}
    P3["Faz 3: Saha Gösterimi &<br/>MOSA Entegrasyonu (TRL 5→6)"]
    TR["Geçiş (Transition)<br/>Katman 1/2 Platformları veya<br/>Dual-Use Spin-Off"]
    KS["Hızlı Sonlandırma (Kill-Switch)<br/>Ceza Yok | Negatif Veri Arşivi"]

    ID --> S1 --> P1 --> G1
    G1 -->|"Başarılı"| P2 --> G2
    G1 -->|"Teknik Çıkmaz"| KS
    G2 -->|"Başarılı"| P3 --> TR
    G2 -->|"Ölçeklenemiyor"| KS
```

### 4. Hedef Teknoloji Portföyleri (Stratejik Teknoloji Ofisleri)

| Stratejik Ofis | Hedef Teknoloji Portföyü | Operasyonel / Doktrinel Etki |
| :--- | :--- | :--- |
| **Kuantum & PNT Ofisi** | Kuantum ivmeölçer/jiroskop, atomik saatler, kuantum radar ve kriptografi | Yoğun elektronik karıştırma ve GPS/GNSS erişiminin kesildiği (denied) ortamlarda santimetre hassasiyetinde seyrüsefer. |
| **Mikrosistemler & Nöromorfik Çip Ofisi** | Nöromorfik (beyin-esinli) düşük güçlü yapay zeka çipleri, radyasyon dayanımlı GaN/SiC yarı iletkenler | Taktik mühimmat ve mikro-İHA'larda watt-altı enerjiyle çalışan gerçek zamanlı Kenar Yapay Zeka (Edge-AI). |
| **Yönlendirilmiş Enerji (DEW) Ofisi** | Yüksek güçlü fiber lazerler, yüksek güçlü mikrodalga (HPM) sistemleri, kompakt güç/soğutma mimarileri | Maliyeti binlerce dolar olan sürü İHA'lara karşı atış başı birkaç dolar maliyetle sınırsız mühimmatlı hava savunma. |
| **Otonomi & İnsan-Makine Ekip Ofisi** | Dağıtık otonom sürü algoritmaları, bilişsel elektronik harp, İnsan-İnsansız Ekip Çalışması (MUM-T) | İnsan pilotlu KAAN ile insansız KIZILELMA/ANKA-3 platformlarının gerçek zamanlı ortak muharebe icrası. |
| **İleri Malzeme & Hipersonik Ofisi** | Ultra yüksek sıcaklık seramikleri (UHTC), metamalzemeler (radar soğurucu), scramjet yanma teknolojileri | Mach 5+ hipersonik seyir/savunma sistemleri ve yeni nesil düşük görünürlük (stealth) kaplamaları. |

### 5. Klasik Kamu Ar-Ge Mekanizmaları vs. Türk DARPA (OTA) Karşılaştırması

| Boyut | Klasik Kamu Ar-Ge / İhale Modeli | Türk DARPA (OTA) Modeli |
| :--- | :--- | :--- |
| **Teknoloji Olgunluk Odağı** | TRL 4–8 (Düşük riskli, artımlı geliştirme) | TRL 1–5 (Yüksek riskli, yıkıcı atılım) |
| **Başarısızlık Toleransı** | Sıfıra yakın (Başarısızlık idari/mali risk taşır) | %70–%80 portföy bazlı doğal başarısızlık eşiği |
| **Sözleşme Süresi ve Esnekliği** | 6–12 ay süren 4734 ihale süreçleri | ≤ 45 günde imzalanan aşama bazlı OTA sözleşmeleri |
| **Proje Yöneticisi Profili** | Kalıcı memuriyet, kurul/komisyon onayına bağımlı | 3–5 yıl rotasyonlu dünya çapında uzman, tek yetkili PM |
| **Fikri Mülkiyet (IP) Rejimi** | Çoğunlukla devlette veya ana yüklenicide hapsolur | Devlet kullanım hakkı (GPR) + geliştiricide ticari/sivil IP |
| **Denetim Yaklaşımı** | Harcama kalemi ve evrak bazlı klasik denetim | Teknik kilometre taşı (Go/No-Go) ve 5 yıllık portföy etkisi |

---

## Bölüm B: MOSA (Modüler Açık Sistem Mimarisi) Teknik Spesifikasyonu

En gelişmiş yapay zeka algoritması veya sensör bile, eğer bir muharip uçağa veya fırkateyne entegre edilmesi **3 yıl ve 50 milyon dolar** gerektiriyorsa operasyonel değerini yitirir. Bu tıkanıklığın temel sebebi, 20. yüzyıldan kalma kapalı **"kara kutu" (black-box)** ve tek tedarikçiye bağımlı platform mimarileridir.

### 1. MOSA'nın Temel İlkeleri ve Satıcı Bağımlılığının (Vendor Lock-In) Kırılması
**MOSA (Modular Open Systems Approach)**, bir platformu yekpare bir ürün olarak değil; **standartlaştırılmış fiziksel, elektriksel ve mantıksal arayüzlerle birbirine bağlanan değiştirilebilir modüller ekosistemi** olarak tasarlama mühendisliğidir:
1. **Donanım-Yazılım Ayrışması (Decoupling):** Görev yazılımları, altındaki işlemci veya sensör donanımına sıkı sıkıya bağlanmaz; donanım soyutlama katmanları (HAL) üzerinden çalışır.
2. **Anahtar Arayüzlerin Açıklığı:** Platform içi veri yolları, güç/soğutma konektörleri ve mesajlaşma protokolleri (ICD) kamuya açık veya ulusal standart olarak tanımlanır.
3. **Sürekli Teknoloji Yenileme:** Bir radar veya görev bilgisayarı modülü eskidiğinde tüm platformun gövde/kablo mimarisini değiştirmek yerine yalnızca ilgili kart/modül değiştirilir.
4. **Sertifikasyon İzolasyonu:** Uçuş kritik (safety-critical — DO-178C Seviye A) yazılımlar ile görev kritik (mission-critical — yapay zeka hedef tanıma) yazılımlar zaman ve bellek düzeyinde kesin olarak bölümlendirilir (ARINC 653). Böylece yeni bir KOBİ algoritması yüklendiğinde uçağın uçuş sertifikasyonunu baştan yapmak gerekmez.

### 2. Küresel Açık Standartların Türk Platformlarına Uyarlanması

| Uluslararası Referans Standart | Odak Alanı & Teknik Kapsam | Türkiye Uyarlaması & Hedef Platformlar |
| :--- | :--- | :--- |
| **FACE** *(Future Airborne Capability Environment)* | Havacılık görev yazılımlarının taşınabilirliği, işletim sistemi (OSS) ve I/O soyutlaması | **KAAN, HÜRJET, ATAK-2, GÖKBEY:** Farklı hava platformları arasında görev yazılımlarının yeniden kodlanmadan taşınması. |
| **SOSA** *(Sensor Open Systems Architecture)* | Açık VPX (OpenVPX) donanım yuvaları üzerinden radar, EW ve elektro-optik sensörlerin tak-çalıştır entegrasyonu | **KAAN, KIZILELMA, ANKA-3, AKINCI:** Farklı üreticilerin (Katman 1–3) ürettiği AESA radar, ESM veya EO/IR kartlarının aynı aviyonik şaside çalışması. |
| **OMS / UCI** *(Open Mission Systems)* | Otonom görev yönetimi ve insansız sistemler arası standart komut/kontrol arayüzü | **KIZILELMA, ANKA-3, TB3, SİDA Sürüleri:** İnsanlı-insansız (MUM-T) ortak harekât ve çoklu üretici sürü entegrasyonu. |
| **VICTORY / GVA** *(Generic Vehicle Architecture)* | Kara araçlarında ortak veri/güç omurgası, C4ISR ve aktif koruma sistemi (AKS) entegrasyonu | **ALTAY, Yeni Nesil ZMA, PARS, ARMA:** Farklı firmaların ürettiği AKS, atış kontrol, lazer ikaz ve durumsal farkındalık sistemlerinin tek veri yolunda birleşmesi. |
| **NATO STANAG / DDS** *(Data Distribution Service)* | Deniz platformlarında gerçek zamanlı savaş yönetim sistemi (SYS) ve sensör veri dağıtımı | **MİLGEM, İSTİF, TF-2000, MİLDEN:** ADVENT SYS üzerinde 3. parti sensör, elektronik harp ve insansız deniz aracı (SİDA) modüllerinin hızlı entegrasyonu. |

### 3. MOSA Modüler Veri Yolu ve Tak-Çalıştır Mimari Şeması

```mermaid
flowchart TD
    subgraph APP["KATMAN 3: Tak-Çalıştır Görev Uygulamaları (KOBİ / Start-up Yazılımları)"]
        direction LR
        A1["Edge-AI Hedef<br/>Teşhis Modülü"]
        A2["Otonom Sürü &<br/>Rota Planlama"]
        A3["Bilişsel Elektronik<br/>Harp Algoritması"]
        A4["Taktik Siber<br/>Savunma Ajanı"]
    end

    subgraph FACE["Yazılım Soyutlama & Bölümlendirme Katmanı (FACE / ARINC 653)"]
        direction LR
        F1["Taşınabilirlik Arayüzü (TSS/OSS)<br/>Konteynerize Görev Alanı"]
        F2["Güvenlik Duvarı & Zaman/Bellek İzolasyonu<br/>(Uçuş Kritik Sistemden Ayrıştırılmış)"]
    end

    subgraph BUS["Ortak Veri Yolu & Donanım Soyutlama (DDS / TSN / OpenVPX)"]
        B1["Yüksek Hızlı Deterministik Veri Omurgası<br/>(Standart ICD & Şifreli Veri Dağıtımı)"]
    end

    subgraph SOSA["KATMAN 1–2: Modüler Sensör ve Donanım Katmanı (SOSA / GVA)"]
        direction LR
        H1["AESA Radar &<br/>RF Kartları"]
        H2["EO/IR & Lazer<br/>Sensör Modülleri"]
        H3["Kuantum / INS<br/>Seyrüsefer Ünitesi"]
        H4["Uçuş / Platform<br/>Kontrol Bilgisayarı"]
    end

    APP <-->|"Standart API Çağrıları"| FACE
    FACE <-->|"Yayınla/Abone Ol (Pub/Sub)"| BUS
    BUS <-->|"Standart VPX / GVA Yuvaları"| SOSA
```

### 4. MOSA'da Siber Güvenlik, Çok Katmanlı Güvenlik (MLS) ve Tedarik Zinciri Bütünlüğü
Açık mimari, "güvensiz mimari" anlamına gelmez. Aksine, standartlaştırılmış arayüzler üzerinden **Sıfır Güven (Zero-Trust)** ve **Çok Katmanlı Güvenlik (Multi-Level Security — MLS)** kontrollerinin deterministik biçimde uygulanmasını kolaylaştırır:
* **Kriptografik İmzalama ve Güven Kökü (Hardware Root-of-Trust):** Platform veri yoluna bağlanan her Katman 3 donanım kartı ve görev yazılımı konteyneri, SSB/TÜBİTAK BİLGEM tarafından sağlanan donanımsal güven kökü üzerinden kriptografik olarak doğrulanmadan çalıştırılmaz.
* **Siber Uçuşa Elverişlilik (DO-326A / ED-202A):** Görev uygulamaları ile uçuş kritik veri yolları arasında tek yönlü veri diyotları (cross-domain guards) kullanılarak, bir görev modülünde oluşabilecek güvenlik açığının uçuş kontrol bilgisayarına sıçraması fiziksel/mantıksal olarak engellenir.

### 5. Ulusal Ortak Test, Doğrulama ve Sertifikasyon Altyapısı
MOSA uyumlu bir alt sistem veya algoritma geliştiren 20 kişilik bir start-up'ın önündeki en büyük engel, bu ürünün askeri standartlara uygunluğunu kanıtlayacak laboratuvar yatırımıdır. Çekirdek-Uydu modelinde bu engel **Paylaşımlı Ulusal Test Altyapısı** ile aşılır:

* **Dijital İkiz ve HIL (Hardware-in-the-Loop) Doğrulama Bulutu:** KOBİ'ler geliştirdikleri yazılımları gerçek bir KAAN veya KIZILELMA platformuna çıkmadan önce, SSB tarafından sağlanan standart MOSA uyumlu **Dijital İkiz ve HIL simülatörlerinde** test ederek ön onay alır.
* **Fiziksel Test Merkezlerinin KOBİ'lere Açılması:** TUSAŞ, ASELSAN, ROKETSAN ve TÜBİTAK SAGE bünyesindeki rüzgar tünelleri, yankısız EMC/EMI odaları, şok/titreşim (MIL-STD-810) ve balistik test poligonları tek bir **"Ulusal Test Rezervasyon Portalı"** üzerinden KOBİ'lerin erişimine açılır.
* **Sertifikasyon Kuponu (Voucher) ve Hızlı Akreditasyon:** Katman 3 firmalarının test maliyetlerinin %75–%100'ü SSDF destekli test kuponlarıyla karşılanır; böylece sermaye laboratuvar duvarlarına değil doğrudan mühendislik inovasyonuna akar.

> [!NOTE]
> **Ulusal MOSA Uyumluluk Doğrulama Otoritesi:** Açık standartların kağıt üzerinde kalmasını önlemek için SSB ve TÜBİTAK bünyesinde bağımsız bir **MOSA Uyumluluk Test Otoritesi (MUTO)** kurulmalıdır. Her yeni platform kabul testinde, ana yüklenicinin teslim ettiği donanım ve yazılım arayüzlerinin gerçekten üçüncü parti modülleri çalıştırabildiği kör entegrasyon (blind plug-fest) tatbikatlarıyla doğrulanmalıdır.

### 6. Örnek Uçtan Uca KOBİ Entegrasyon Senaryosu (90 Günde Sahaya İniş)
1. **Gün 1–30 (Geliştirme):** 15 kişilik bir Katman 3 yapay zeka start-up'ı, deniz yüzeyindeki düşük kesitli kamikaze SİDA'ları tespit eden yeni bir Edge-AI modelini ulusal MOSA/FACE yazılım geliştirme kiti (SDK) ile paketler.
2. **Gün 31–60 (Dijital İkiz & HIL Doğrulama):** Start-up, Ulusal Test Portalı üzerinden KIZILELMA/TB3 görev bilgisayarı HIL laboratuvarından çevrim içi test saati rezerve eder; yazılımın bellek, gecikme ve ARINC 653 izolasyon testlerini otomatik olarak geçer.
3. **Gün 61–90 (İmzalama & Uçuş Testi):** Kriptografik olarak imzalanan konteyner, ana yüklenicinin uçuş kritik yazılımına dokunulmadan görev bilgisayarına yüklenir; saha uçuş testinin ardından filoya dağıtılır ve start-up ihraç edilen her platform üzerinden birim telif (royalty) geliri elde etmeye başlar.

### 7. Kapalı "Kara Kutu" Mimari vs. MOSA: Operasyonel ve Mali Karşılaştırma

| Değerlendirme Kriteri | Kapalı "Kara Kutu" (Vendor Lock-In) Mimari | MOSA (Modüler Açık Sistem Mimarisi) |
| :--- | :--- | :--- |
| **Yeni Sensör / Algoritma Entegrasyon Süresi** | 18–36 ay (Ana yükleniciye bağımlı yeniden mühendislik) | 1–3 ay (Standart ICD & ARINC 653 bölümlendirme) |
| **Yaşam Döngüsü Modernizasyon Maliyeti** | Çok Yüksek (Her güncellemede tek tedarikçi fiyatlaması) | %40–%60 Daha Düşük (Rekabetçi modül/yazılım ihalesi) |
| **KOBİ & Start-up Ekosistem Katılımı** | Sınırlı (Platform arayüzlerine erişim kapalı) | Yüksek (Ulusal SDK ve Dijital İkiz üzerinden açık katılım) |
| **Sertifikasyon Kapsamı** | Küçük bir yazılım yaması için tüm sistemin yeniden testi | Yalnızca ilgili bölümlendirilmiş görev konteynerinin doğrulanması |
| **Savaş Zamanı Adaptasyon (OODA Döngüsü)** | Yavaş (Tedarikçi sözleşme ve takvim darboğazı) | Çok Hızlı (72 saat – 2 hafta içinde sahaya taktik yama dağıtımı) |

> [!TIP]
> **Sentez Sonucu:** **Türk DARPA'sı** yüksek riskli bilimsel atılımları üreten *inovasyon motoru*, **MOSA + Ortak Test Altyapısı** ise bu atılımların sahadaki Türk platformlarına aylar içinde eklenmesini sağlayan *aktarım mekanizması*dır. İkisi birlikte çalıştığında, Türkiye'nin savunma sanayii hem ağır teknolojide tam bağımsız hem de yazılım/otonomide dünyanın en çevik ekosistemlerinden biri haline gelir.

---

[← Ana Sayfa](../README.md) | [← Çekirdek-Uydu Hibrit Mimarisi](./cekirdek-uydu-hibrit-mimarisi.md) | [← Türkiye Yapısal Reform Önerileri](./turkiye-yapisal-reform-onerileri.md) | **Türk DARPA & MOSA Standartları**
