[← Ana Sayfa](../README.md) | [İtki Sistemleri ve Jet Motoru →](./itki-sistemleri-jet-motoru-ve-malzeme-bilimi.md) | [Kritik Hammaddeler ve Mühimmat Ekonomisi →](./kritik-hammaddeler-enerjetikler-ve-muhimmat-ekonomisi.md)

# 🔬 Yarı İletkenler, GaN-on-SiC ve Savunma Çip Egemenliği: Modern Harbin Gerçek "Katman 1" Darboğazı

Modern savunma sanayiinde platform gövdesi, kompozit aeroyapı ve mekanik entegrasyon giderek standartlaşırken; gerçek caydırıcılık ve operasyonel üstünlük **mikroelektronik katmanına** kaymıştır. Çekirdek-Uydu Hibrit Ekosistem mimarisinde [Katman 1 (Stratejik Çekirdek)](../02-optimum-model-ve-turkiye-yol-haritasi/cekirdek-uydu-hibrit-mimarisi.md) olarak tanımlanan ağır teknolojilerin en kritik halkası, askeri sınıf yarı iletkenler ve bileşik yarı iletken (compound semiconductor) dökümhaneleridir.

Bir savaş uçağı, hava savunma radarı veya akıllı mühimmat; yerli yazılıma ve yerli gövdeye sahip olsa dahi, içindeki **MMIC (Monolithic Microwave Integrated Circuit)** güç yükselteçleri, **FPGA** mantık dizileri, **FPA (Focal Plane Array)** kızılötesi dedektörleri veya **radyasyona dayanıklı (Rad-Hard)** kontrol işlemcileri yabancı ihracat lisansına (ITAR/EAR) tabi ise, o platformun **stratejik egemenliği** kriz anında tek bir ihracat yasağıyla sıfırlanabilir.

> [!IMPORTANT]
> **Savunma Çipi Paradoksu:** Tüketici elektroniği (akıllı telefonlar, veri merkezleri) 2 nm–3 nm EUV düğümlerinde yüksek adetli dijital mantık peşinde koşarken; savunma sistemlerinin asıl darboğazı **yüksek güç/yüksek frekans (GaN-on-SiC RF)**, **aşırı sıcaklık/radyasyon dayanımı (28 nm–130 nm Rad-Hard)**, **düşük hacimli güvenilir tedarik** ve **donanım arka kapısı (Hardware Trojan) içermeyen doğrulanmış silikon**dur.

---

## 1. Savunma Sistemlerinde Yarı İletkenlerin Kritik Rolü (5 Temel Alt Sistem)

Askeri yarı iletkenler, ticari çiplerin aksine **SWaP-C** (*Size, Weight, Power and Cost* — Boyut, Ağırlık, Güç ve Maliyet) sınırlarının en uç noktalarında, −55 °C ile +125 °C (MIL-STD-883) termal aralığında, yüksek titreşim ve yoğun elektromanyetik/radyasyon ortamında kesintisiz çalışmak zorundadır.

1. **AESA Radar Gönderme/Alma (T/R) Modülleri:** Aktif Elektronik Taramalı Dizi (AESA) radarları, burun konisinde veya gemi direğinde **1.000 ila 2.500+ adet** bağımsız T/R modülü barındırır. Her modülde yüksek güç yükselteci (HPA), düşük gürültülü yükselteç (LNA), faz kaydırıcı ve anahtarlama devreleri yer alır. T/R modülünün verimliliği doğrudan radarın tespit menzilini, soğutma ihtiyacını ve düşük görünürlüklü (stealth) hedefleri yakalama kabiliyetini belirler.
2. **Elektronik Harp (EH) Karıştırıcılar ve DRFM Mimarileri:** Modern EH podları ve karıştırıcılar, 2–18 GHz (ve milimetrik dalga 40 GHz+) aralığında geniş bantlı, anlık frekans atlamalı yüksek güç çıkışı gerektirir. Yüksek hızlı **ADC/DAC** dönüştürücüler ve **DRFM (Digital Radio Frequency Memory)** FPGA/ASIC çekirdekleri, düşman radar sinyalini nanosaniyeler içinde sayısallaştırıp sahte hedef yankısı üreterek geri basar.
3. **Arayıcı Başlıklar (RF ve IIR Seeker Heads):** Hava-hava ve hava-savunma füzelerinin burun konisindeki dar hacimde çalışan **RF arayıcılar** (X/Ku/Ka bant MMIC) ile **IIR (Imaging Infrared)** arayıcılar (HgCdTe, InSb, QWIP veya T2SL tabanlı soğutmalı FPA dedektör çipleri + ROIC okuma devreleri), füzenin elektronik karıştırmaya (ECM) ve flare aldatıcılarına karşı bağışıklığını belirler.
4. **Radyasyona Dayanıklı (Rad-Hard / Rad-Tolerant) Uzay ve Füze Çipleri:** Alçak/yer sabit yörünge (LEO/GEO) uyduları, stratejik balistik füzeler ve nükleer sertleştirilmiş komuta-kontrol sistemleri; **TID (Total Ionizing Dose)** ve **SEE (Single Event Effects — SEU/SEL)** kaynaklı bit çevrilmelerine karşı **FD-SOI / SOS** tabanlar, üçlü modüler yedeklilik (TMR) ve özel seramik paketleme gerektirir.
5. **Uç Yapay Zeka (Edge-AI) NPU ve Otonomi İşlemcileri:** Sürü İHA'lar, dolanan mühimmatlar ve GNSS-bağımsız (GPS'siz) görsel navigasyon sistemleri, bulut bağlantısı olmadan < 15 W güç zarfında gerçek zamanlı nesne tespiti, sensör füzyonu ve hedef sınıflandırması yapabilen düşük gecikmeli **NPU (Neural Processing Unit)** ve **heterojen SoC** mimarilerine dayanır.

---

## 2. Askeri RF ve Radar Uygulamalarında Teknoloji Karşılaştırması: GaN-on-SiC vs. GaAs vs. Silikon CMOS

Modern radar ve elektronik harp mimarisindeki en büyük sıçrama, 2000'li yılların standardı olan **Galyum Arsenür (GaAs)** tabanlı T/R modüllerinden, geniş bant aralıklı (Wide Bandgap — WBG) **Silisyum Karbür üzerinde Galyum Nitrür (GaN-on-SiC)** teknolojisine geçiştir.

| Teknik Parametre | Silikon CMOS / LDMOS | SiGe BiCMOS | Galyum Arsenür (GaAs) | GaN-on-Si (Silisyum Üzeri) | GaN-on-SiC (Silisyum Karbür Üzeri) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Bant Aralığı (Bandgap, eV)** | 1,12 eV | ~1,1 eV (ayarlanabilir) | 1,42 eV | 3,40 eV | **3,40 eV (Geniş Bant)** |
| **Delinme Elektrik Alanı (MV/cm)** | 0,3 | ~0,3–0,4 | 0,4 | 3,3 | **3,3 (10× Silikon)** |
| **Termal İletkenlik (W/m·K)** | 150 | 150 | 50 (Zayıf) | 150 (Taban kısıtı) | **370–490 (Üstün Isı Atımı)** |
| **Güç Yoğunluğu (W/mm)** | 0,2–0,5 | 0,1–0,3 | 1,0–1,5 | 3,0–5,0 | **6,0–10,0+ (5–8× GaAs)** |
| **Çalışma Voltajı (V)** | 1–5 V (LDMOS: 28–50 V) | 1,5–3,3 V | 5–10 V | 28–48 V | **28–50 V (Yüksek Empedans)** |
| **Etkin Frekans Bandı** | < 4 GHz (RF CMOS: mmWave düşük güç) | 10–100+ GHz (Düşük güç) | 1–40 GHz | 1–18 GHz | **1–40+ GHz (Yüksek Güç)** |
| **Güç Katma Verimliliği (PAE)** | Orta (%30–45) | Düşük–Orta | Orta (%35–45) | Yüksek (%45–55) | **Çok Yüksek (%55–70)** |
| **Radar Menzil / SWaP-C Etkisi** | Sadece dijital/arka uç | Yüksek entegrasyonlu ön uç | Büyük soğutma & düşük menzil | Düşük maliyetli S/C bant | **Aynı hacimde %50–100 menzil artışı** |
| **Birim Maliyet ve Olgunluk** | Çok düşük / Çok olgun | Düşük / Olgun | Orta / Olgun | Orta / Gelişmekte | **Yüksek / Stratejik Askeri Standart** |

> [!TIP]
> **Mühendislik Çıkarımı:** GaN-on-SiC'in üstünlüğü yalnızca yüksek güç yoğunluğundan değil, **SiC alt tabanının (substrate) 490 W/m·K'ye varan termal iletkenliğinden** kaynaklanır. GaAs'ın zayıf ısı iletimi (50 W/m·K), yoğun paketlenmiş savaş uçağı burun radarlarında termal darboğaz yaratırken; GaN-on-SiC aynı güç çıkışı için soğutma yükünü dramatik biçimde azaltır, güvenilirliği (MTBF) artırır ve geniş bantlı EH/radar birleşik (multifunction RF) mimarileri mümkün kılar.

### 2.1 Platform Bazlı Yarı İletken Yoğunluğu ve Düğüm Gereksinimleri

Her savunma platformu farklı bir yarı iletken karması gerektirir. Aşağıdaki matris, ileri düğüm (leading-edge) ile olgun/bileşik yarı iletken düğümleri arasındaki gerçek operasyonel dağılımı göstermektedir:

| Savunma Platformu | Baskın Yarı İletken Bileşenleri | Kritik Düğüm / Malzeme | Operasyonel Kısıt (SWaP-C / Çevre) | İhracat / Ambargo Riski |
| :--- | :--- | :--- | :--- | :--- |
| **5. Nesil Savaş Uçağı (AESA + EH + Aviyonik)** | 1.500+ T/R MMIC, DRFM FPGA, sensör füzyonu işlemcileri | GaN-on-SiC (0,15 µm) + 7–28 nm SoC/FPGA | Yüksek termal akı, sıvı soğutma, MIL-STD-883 | **Çok Yüksek** (ITAR & EAR kontrollü FPGA/ADC) |
| **Uzun Menzilli Erken İhbar / Gemi Radarı** | 2.500–4.000+ yüksek güç T/R kanalı, huzme oluşturucu ASIC | GaN-on-SiC (0,25 µm) + 28–65 nm CMOS/SiGe | 7/24 kesintisiz görev döngüsü, yüksek ortalama güç | **Yüksek** (Yüksek güç MMIC & SiC alttaş) |
| **BVR / WVR Hava-Hava Füzesi** | RF veya IIR (FPA) arayıcı başlık, ROIC, MEMS IMU, güdüm DSP | HgCdTe/InSb FPA + GaN/GaAs + 65–130 nm Rad-Tol | 40G+ ivme, < 180 mm çap, dar pil ömrü, tek kullanımlık | **Kritik** (Soğutmalı FPA & hassas jiroskop) |
| **Otonom Sürü İHA / Dolanan Mühimmat** | Edge-AI NPU, görsel navigasyon SoC, anti-jam GNSS alıcısı | 12–28 nm ticari/endüstriyel SoC + 65 nm RF | < 15 W güç bütçesi, düşük birim maliyet (attritable) | **Orta** (COTS erişimi yüksek, yazılım/SDK riski) |
| **Askeri Gözlem / Haberleşme Uydusu (LEO/GEO)** | Rad-Hard uçuş bilgisayarı, uzay FPGA, Ka-bant SSPAs | 28–130 nm FD-SOI Rad-Hard + GaN SSPA | 100–300 krad TID, SEE/SEU dayanımı, vakumda ısı atımı | **Çok Yüksek** (Uzay sınıfı Rad-Hard & QML-V) |

### 2.2 Kızılötesi Dedektör (FPA) ve Okuma Devresi (ROIC) Darboğazı

Yarı iletken egemenliği yalnızca RF ve dijital mantıkla sınırlı değildir. **Elektro-Optik / Kızılötesi (EO/IR)** üstünlük, cıva-kadmiyum-tellür (**HgCdTe / MCT**), indiyum antimonür (**InSb**) veya Tip-II Süperörgü (**T2SL**) malzemelerinden büyütülen soğutmalı **FPA (Focal Plane Array)** sensör dizilerinin, silikon tabanlı **ROIC (Read-Out Integrated Circuit)** okuma yongalarına mikroskobik indiyum toplarıyla (**flip-chip indium bump bonding**) hibritlenmesine dayanır.

* **Neden Kritik?** 77 K (−196 °C) kriyojenik sıcaklıkta çalışan MWIR/LWIR dedektörlerin piksel aralığının 15 µm'den 10 µm ve altına inmesi, aynı optik çapta hedef tespit menzilini %30–40 artırır. Bu hibrit üretim teknolojisi dünyada yalnızca birkaç ülkede (ABD, Fransa, İsrail, Çin, Japonya ve gelişmekte olan kapasitesiyle Türkiye) bulunmaktadır.

---

## 3. Küresel Savunma Yarı İletken Tedarik Zinciri ve Darboğaz Mimarisi

Yarı iletken tedarik zinciri, küresel ekonomideki en karmaşık ve coğrafi olarak en kırılgan tek-nokta bağımlılığına (Single Point of Failure — SPOF) sahiptir. Tek bir askeri ASIC veya MMIC yongasının üretimi, 4 kıtaya yayılan tasarım yazılımları, özel kimyasallar, litografi makineleri ve paketleme tesislerinin eşzamanlı çalışmasını gerektirir.

```mermaid
flowchart TD
    subgraph RAW["1. Kritik Hammadde & Alttaş (Wafer)"]
        GA["Galyum (Ga) & Germanyum (Ge)\nÇin Rafinaj Payı > %80"]
        SIC["Yarı-Yalıtkan SiC Ingot / Wafer\nABD (Wolfspeed) & Japonya"]
        CHEM["Ultra Saf Fotoresist & Florür\nJaponya (JSR, TOK, Shin-Etsu)"]
    end

    subgraph EDA["2. Tasarım & Ekipman Tekelleri"]
        SW["EDA Yazılımları & IP Çekirdekleri\nABD (Synopsys, Cadence, Siemens)"]
        LITH["Litografi & Aşındırma Ekipmanı\nHollanda (ASML EUV/DUV) • ABD • Japonya"]
        EPI["MOCVD / MBE Epitaksi Reaktörleri\nAlmanya (Aixtron) • ABD (Veeco)"]
    end

    subgraph FAB["3. Dökümhane (Foundry) Katmanı"]
        ADV["İleri Mantık Düğümleri (3nm–7nm)\nTayvan (TSMC) • G. Kore (Samsung)"]
        MAT["Olgun & Rad-Hard Düğümler (28nm–130nm)\nABD (GF/Intel) • Avrupa • Çin (SMIC)"]
        GAN["Bileşik Yarı İletken (GaN/GaAs MMIC)\nABD (Qorvo/Wolfspeed) • AB • Türkiye (AB-MikroNano)"]
    end

    subgraph PKG["4. Paketleme, Test & Doğrulama (OSAT)"]
        OSAT["2.5D/3D Gelişmiş Paketleme & Hermetik Kılıf\nTayvan • Malezya • Ulusal Güvenli Tesisler"]
        SEC["Donanım Güvenliği (Zero-Trust / X-Ray)\nTrojan & Sahte Çip Denetimi"]
    end

    subgraph DEF["5. Askeri Platform Entegrasyonu"]
        SYS["AESA Radar • EH Podu • Füze Arayıcı\nUydu Bilgisayarı • Edge-AI Otonomi"]
    end

    GA --> EPI
    SIC --> EPI
    CHEM --> LITH
    SW --> ADV
    SW --> MAT
    SW --> GAN
    LITH --> ADV
    LITH --> MAT
    EPI --> GAN

    ADV --> OSAT
    MAT --> OSAT
    GAN --> OSAT
    OSAT --> SEC
    SEC --> SYS
```

---

## 4. Küresel Jeopolitik Manzara: Çip Egemenliği Yarışı

### 4.1 ABD: CHIPS Act, Trusted Foundry'den Zero-Trust Mikroelektroniğe
ABD, 2022 tarihli **CHIPS and Science Act** (52,7 milyar dolar doğrudan teşvik) ile gelişmiş çip üretimini yeniden kıta içine çekmeyi hedeflemektedir. Savunma Bakanlığı (DoD), geleneksel **"Trusted Foundry"** (yalnızca güvenlik izinli ABD tesislerinde eski düğüm üretimi) modelinin 7 nm ve altı modern düğümlerde sürdürülemez olduğunu görerek **RAMP-C** ve **SHIP (State-of-the-Art Heterogeneous Integration Prototype)** programlarıyla **"Zero-Trust" (Sıfır Güven)** yaklaşımına geçmiştir. Bu yaklaşımda, ticari dökümhanelerde (Intel Foundry, TSMC Arizona, GlobalFoundries) üretilen yongalar, gelişmiş paketleme ve kriptografik doğrulama katmanlarıyla güvenli hale getirilir.

### 4.2 Tayvan (TSMC) ve Hollanda (ASML) Yoğunlaşma Riski
Dünyadaki 7 nm altı ileri mantık çiplerinin **%90'dan fazlasının TSMC (Tayvan)** tesislerinde üretilmesi ve bunları basabilen tek **EUV (Extreme Ultraviolet)** litografi makinesinin Hollandalı **ASML** tekelinde bulunması, 21. yüzyılın en büyük jeopolitik riskidir. Tayvan Boğazı'ndaki olası bir abluka veya çatışma, yalnızca küresel sivil ekonomiyi değil, Batılı savunma sistemlerinin FPGA, GPU ve ileri işlemci tedarikini de aylarca durma noktasına getirebilir.

### 4.3 Çin'in Yerli Dökümhane Hamlesi ve Asimetrik İlerleyişi
ABD liderliğindeki ihracat kısıtlamalarına (EUV ve ileri DUV yasağı) rağmen Çin, **Büyük Fon (Big Fund I–III)** aracılığıyla 100 milyar doların üzerinde kamu sermayesi seferber etmiştir. **SMIC**, çoklu desenleme (multi-patterning DUV) teknikleriyle 7 nm sınıfına ulaşırken; Çin'in asıl stratejik hamlesi **28 nm–90 nm olgun düğümlerde** ve **SiC/GaN güç-RF yarı iletkenlerinde** küresel üretim kapasitesinin %35–40'ına yaklaşarak savunma ve otomotiv tedarik zincirinde vazgeçilmez bir ölçek kurmasıdır.

### 4.4 Avrupa Birliği: EU Chips Act ve Niş Güç Elektroniği
43 milyar avroluk **EU Chips Act**, Belçika merkezli **IMEC** Ar-Ge liderliğini korurken; Almanya (Dresden — Infineon, Bosch, TSMC ortaklığı ESMC) ve Fransa/İtalya (STMicroelectronics, GlobalFoundries) ekseninde **FD-SOI**, otomotiv mikrodenetleyicileri ve **savunma/uzay GaN-SiC** üretiminde stratejik özerklik aramaktadır.

> [!CAUTION]
> **Görünmez Tekel — EDA Yazılımları:** Küresel çip tasarımının %75+'ı yalnızca üç ABD merkezli firmanın (**Synopsys, Cadence, Siemens EDA/Mentor**) lisanslı yazılımlarına bağlıdır. Bir ülke kendi dökümhanesini kursa bile, EDA yazılım lisansları ve PDK güncellemeleri tek bir ihracat kararıyla (örneğin Huawei/HiSilicon örneğinde olduğu gibi) 24 saat içinde kesilebilir. Bu nedenle açık kaynaklı EDA (OpenROAD, Yosys) ve yerli doğrulama akışları uzun vadeli sigortadır.

### 4.5 Küresel Çip Egemenliği Stratejileri Karşılaştırma Matrisi

| Aktör / Program | Kamu Teşvik Ölçeği | Öncelikli Teknoloji Düğümleri | Savunma Odaklı Mekanizma | Temel Yapısal Darboğaz |
| :--- | :--- | :--- | :--- | :--- |
| **ABD — CHIPS Act & DoD RAMP-C** | 52,7 Milyar $ + vergi kredileri | 2 nm–4 nm mantık, 28–65 nm Rad-Hard, GaN/SiC | Zero-Trust paketleme, SHIP, Trusted Foundry dönüşümü | Yüksek fabrika işletme maliyeti ve nitelikli fab teknisyeni açığı |
| **Çin — Big Fund (I–III) & MCF** | 100+ Milyar $ (toplam kamu fonu) | 28 nm–90 nm olgun düğüm, SiC/GaN, 7 nm DUV | Askeri-Sivil Füzyon (MCF) ile SMIC/Huawei entegrasyonu | ASML EUV ve ileri EDA yazılımı ihracat ambargoları |
| **AB — EU Chips Act** | 43 Milyar € (kamu + özel) | 12–28 nm FD-SOI, güç elektroniği, fotonik, GaN | IMEC pilot hatları, ESMC Dresden, EDA/PESCO projeleri | Üye ülkeler arası finansman parçalanması ve düşük hacimli savunma talebi |
| **Japonya — METI & Rapidus** | 25+ Milyar $ | 2 nm (IBM/IMEC iş birliği), fotoresist, SiC wafer | Ekipman ve ultra saf kimyasal tekelini jeopolitik kaldıraç yapma | İleri mantık dökümhanesi işletme deneyiminin 20 yıldır kesintiye uğraması |
| **Güney Kore — K-Chips Act** | 470 Milyar $ mega-küme (2047) | 2–3 nm GAA, HBM bellek, savunma RF MMIC | Chaebol (Samsung, SK Hynix) ölçeği + ADD savunma RF programları | Ekipman (ASML) ve EDA yazılımında ABD/Hollanda bağımlılığı |

---

## 5. Donanım Güvenliği: Hardware Trojan, Sahte Çip ve Sıfır-Güven Doğrulama

Savunma mikroelektroniğinde yalnızca **tedarik sürekliliği** değil, silikonun **bütünlüğü ve güvenilirliği** de yaşamsal önem taşır. Yabancı dökümhanelerde veya kontrolsüz aracı kanallarda üretilen/paketlenen yongalar üç büyük donanım güvenliği tehdidine açıktır:

* **Donanım Truva Atları (Hardware Trojans):** Dökümhane (maske/litografi) veya üçüncü parti IP çekirdeği aşamasında çip devresine gizlice yerleştirilen mikroskobik mantık kapılarıdır. Belirli bir frekans, tarih veya şifreli tetikleyici (trigger) aldığında radarın çıkış gücünü düşürebilir, kripto anahtarını yan kanaldan (elektromanyetik/güç sızıntısı) dışarı sızdırabilir veya füze güdüm bilgisayarını kilitleyebilir ("kill switch").
* **Sahte ve Geri Dönüştürülmüş Çipler (Counterfeit / Recycled ICs):** Küresel kriz dönemlerinde gri pazardan temin edilen askeri kodlu yongaların bir bölümü, elektronik atıklardan sökülüp yeniden etiketlenmiş (remarked) ticari bileşenlerdir. Bu bileşenler −40 °C veya yüksek G yükü altında erken arızalanarak görev başarısızlığına yol açar.
* **Sıfır-Güven (Zero-Trust) Savunma Önlemleri:**
  1. **Bölünmüş Üretim (Split Manufacturing):** Kritik çipin ön uç transistör katmanı (FEOL) yüksek kapasiteli ticari dökümhanede, devre bağlantısını tanımlayan üst metal katmanları (BEOL) ise ulusal güvenli tesiste tamamlanır.
  2. **Mantık Kilitleme (Logic Locking) & PUF:** Çip, yalnızca üretim sonrası güvenli tesiste yüklenen donanım anahtarıyla (veya fiziksel olarak klonlanamayan **PUF — Physically Unclonable Function** imzasıyla) doğru işlev görür.
  3. **Tahribatlı ve Tahribatsız Doğrulama:** Örneklem bazlı **X-Ray tomografi**, akustik mikroskopi (CSAM), tersine delaminasyon (SEM görüntüleme) ve yan kanal güç analizi (SPA/DPA) ile altın referans (golden sample) karşılaştırması yapılır.

---

## 6. Türkiye'nin Yarı İletken Ekosistemi ve Egemenlik Yol Haritası

Türkiye, savunma elektroniğinde (radar, EH, elektro-optik, güdüm) dünya çapında sistem tasarım kabiliyetine ulaşmış olup, son 10 yılda bu kabiliyeti **Katman 1 silikon ve bileşik yarı iletken üretimine** indirmeye odaklanmıştır.

### 6.1 Mevcut Kurumsal Yapı Taşları

| Kurum / Girişim | Odak Alanı ve Teknoloji Düğümü | Stratejik Çıktılar ve Savunma Rolü |
| :--- | :--- | :--- |
| **TÜBİTAK BİLGEM — YİTAL** | Silikon CMOS (250 nm / 130 nm / 65 nm tasarım & üretim), Rad-Hard, Analog/Karma Sinyal | Türkiye'nin ilk ulusal yonga üretim laboratuvarı; güvenlik/kripto ASIC'leri, **ÇAKIL** işlemcisi, sensör okuma devreleri (ROIC) ve uzay sınıfı radyasyona dayanıklı devreler. |
| **AB-MikroNano (ASELSAN + Bilkent UNAM)** | **GaN-on-SiC** ve GaAs MMIC (0,25 µm / 0,15 µm kapı uzunluğu) | Türkiye'nin ilk ticari/askeri GaN dökümhanesi; **MURAD** (KAAN/AKINCI AESA), **ÇAFRAD** (TF-2000), **ALP** erken ihbar radarları ve EH sistemleri için yerli T/R modül çipleri. |
| **ÇAKIL Millî İşlemci Ailesi** | **RISC-V** açık kaynak mimarisi tabanlı 32/64-bit mikroişlemciler | Yabancı lisans/arka kapı riski olmadan savunma platformları, güdüm bilgisayarları ve güvenli haberleşme cihazlarında kullanılacak millî çekirdek. |
| **YONGATEK & Tasarım Evleri** | Fabless ASIC/SoC tasarımı, Görüntü İşleme, 5G/Haberleşme ve Edge-AI | Özel sektör çevikliğiyle geliştirilen yerli video/görüntü işleme yongaları (İHA/güdüm kameraları), haberleşme baseband yongaları ve millî IP kütüphaneleri. |
| **ASELSAN Mikroelektronik (MGEO) & KOBİ'ler** | Soğutmalı/Soğutmasız **FPA** (HgCdTe / InGaAs / VOx mikrobolometre) ve **MEMS IMU** | ASELFLIR, TOYGUN, KARAT elektro-optik sistemleri ve IIR güdümlü füze arayıcı başlıklarında dışa bağımlılığı kıran kızılötesi dedektör yongaları. |

### 6.2 Stratejik Tavsiye: "2 nm Tuzağından" Kaçınmak ve Asimetrik Çip Egemenliği

> [!WARNING]
> **Sermaye Tahsis Hatası Riski:** TSMC veya Intel ile 2 nm–3 nm tüketici mantık düğümlerinde yarışmak, tek bir fabrika için **20–30 milyar dolar CAPEX** ve yıllık milyarlarca dolar Ar-Ge gerektirir. Orta ölçekli bir savunma gücü için bu yola girmek ekonomik olarak rasyonel değildir ve mevcut kaynakları eritir.

Türkiye'nin **Çekirdek-Uydu Hibrit Modeli** ile uyumlu, yüksek getirili savunma çip stratejisi dört somut eksene oturmalıdır:

1. **Savunmaya Özel Olgun Düğümler (28 nm – 130 nm & FD-SOI):** Askeri sistemlerin hacim olarak **%85+'ı** 28 nm ile 130 nm arasındaki düğümlerde (güç yönetimi, RF ön uç, mikrokontrolcü, ADC/DAC, kripto, Rad-Hard) çalışır. Türkiye, YİTAL'in ölçeklenerek **28 nm–65 nm FD-SOI / Rad-Hard** kapasitesine sahip ulusal bir "Güvenli Dökümhane"ye (National Trusted Fab) dönüşmesine öncelik vermelidir.
2. **GaN-on-SiC ve Elektro-Optik FPA'da Tam Dikey Entegrasyon:** AB-MikroNano'nun **0,15 µm ve altı (Ka/W bant)** GaN-on-SiC MMIC kapasitesi büyütülmeli; SiC kristal büyütme (ingot/wafer) ve epitaksi (MOCVD) süreçleri yerlileştirilerek Çin/ABD alttaş ambargolarına karşı tam bağışıklık kazanılmalıdır.
3. **Chiplet Mimarisi ve İleri Paketleme (2.5D/3D OSAT):** İleri düğüm gerektiren yapay zeka (Edge-AI) hesaplama çekirdekleri ticari dökümhanelerden yalın die olarak temin edilse dahi, güvenli kripto/kontrol çekirdeklerinin yerli üretim olduğu **heterojen Chiplet paketleme** ve donanım güvenlik doğrulama tesisleri Türkiye içinde kurulmalıdır.
4. **RISC-V ve Açık Kaynak EDA Egemenliği:** ARM veya x86 mimarilerinin lisans iptali riskine karşı, tüm ulusal gömülü savunma yazılımları (özellikle MOSA uyumlu aviyonik ve güdüm bilgisayarları) **RISC-V** tabanlı **ÇAKIL** mimarisine kademeli olarak geçirilmeli; üniversite-sanayi iş birliğiyle yerli PDK (Process Design Kit) ve doğrulama araçları desteklenmelidir.
5. **Dual-Use Kapasite Dengelemesi (Sivil Ölçek Ekonomisi):** Yalnızca savunma siparişleriyle (düşük adet, yüksek çeşitlilik) çalışan bir dökümhanenin finansal olarak kendini çevirmesi mümkün değildir. Ulusal GaN/SiC ve 28–65 nm hatlarının kapasite kullanım oranını (fab utilization) %80'in üzerinde tutmak için **elektrikli araç (EV) SiC güç inverterleri**, **5G/6G baz istasyonu RF yükselteçleri**, **akıllı şebeke** ve **tıbbi görüntüleme (X-Ray/MR) dedektör yongaları** aynı üretim tabanına bağlanmalıdır.

### 6.3 Türkiye Savunma Yarı İletken Yol Haritası — Fazlı Uygulama ve KPI Matrisi

| Faz ve Dönem | Stratejik Odak | Somut Teknik Hedefler | Başarı Göstergesi (KPI) |
| :--- | :--- | :--- | :--- |
| **Faz 1 (Kısa Vade: 1–3 Yıl)** | GaN-on-SiC Ölçeklenmesi ve Tasarım Ekosistemi | AB-MikroNano seri üretim kapasitesinin artırılması; 0,15 µm Ka-bant MMIC kalifikasyonu; YONGATEK & KOBİ fabless tasarım fonları. | Ulusal AESA radar T/R modüllerinde **%90+ yerli GaN MMIC** oranı; yılda 500+ mikroelektronik tasarım mühendisi yetiştirilmesi. |
| **Faz 2 (Orta Vade: 3–6 Yıl)** | Ulusal Güvenli Dökümhane ve İleri Paketleme (OSAT) | 65 nm / 28 nm FD-SOI & Rad-Hard pilot/seri dökümhane hattı; yerli SiC ingot/wafer üretimi; hermetik seramik ve 2.5D Chiplet paketleme tesisi. | Kritik füze/uydu kripto ve kontrol çiplerinde **%100 yurt içi paketleme ve Zero-Trust doğrulama**; SiC alttaşta dış bağımlılığın < %30'a inmesi. |
| **Faz 3 (Uzun Vade: 6–10 Yıl)** | RISC-V Platform Standartlaşması ve Dual-Use İhracat | ÇAKIL RISC-V işlemcilerinin tüm yeni SSB projelerinde (MOSA) zorunlu çekirdek olması; yerli GaN güç çiplerinin sivil EV, 5G/6G ve enerji şebekelerine ihracı. | Savunma çip ekosisteminin sivil Dual-Use gelirleriyle kendi Ar-Ge'sinin **%50+'sini finanse etmesi** ve küresel GaN MMIC ihracatında ilk 5 ülke arasına giriş. |

**Yönetişim Notu:** Bu üç fazlı dönüşümün başarıya ulaşması, tek bir kurumun tekelinde kalmamasına bağlıdır. **SSB** ve **Sanayi ve Teknoloji Bakanlığı** eş güdümünde kurulacak bir **Ulusal Mikroelektronik Koordinasyon Kurulu**, YİTAL ve AB-MikroNano'nun altyapısını çoklu proje wafer (MPW — Multi-Project Wafer) programlarıyla üniversitelere ve özel sektör *fabless* girişimlerine açarak tasarım-üretim döngüsünü hızlandırmalıdır.

> [!NOTE]
> Yarı iletkenler modern platformun "beyni ve sinir sistemi" ise, bu platformu havada, karada veya denizde hareket ettiren "kalp ve kas sistemi" **itki teknolojileridir**. Bir sonraki raporda jet motorları, tek kristal türbin kanatçığı metalurjisi ve ITAR ihracat darboğazları incelenmektedir.

---

[← Ana Sayfa](../README.md) | [İtki Sistemleri ve Jet Motoru →](./itki-sistemleri-jet-motoru-ve-malzeme-bilimi.md) | [Kritik Hammaddeler ve Mühimmat Ekonomisi →](./kritik-hammaddeler-enerjetikler-ve-muhimmat-ekonomisi.md)
