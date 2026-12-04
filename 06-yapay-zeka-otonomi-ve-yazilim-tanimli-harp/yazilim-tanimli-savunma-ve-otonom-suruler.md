[← Ana Sayfa](../README.md) | [Savunma Sanayiinde Yapay Zeka Yönetişimi ve Etik →](./savunma-sanayiinde-yapay-zeka-yonetisimi-ve-etik.md)

# 🧠 Yazılım Tanımlı Savunma (SDD), MUM-T ve Otonom Sürü Mimarileri

21. yüzyıl harp ortamı, savunma sanayiinin temel değer üretim eksenini köklü biçimde değiştirmektedir. Soğuk Savaş döneminin ağır metal, sabit görev bilgisayarı ve 30 yıllık donanım ömrüne dayalı **Platform Merkezli Harp** anlayışı; yerini donanımı yalnızca bir "taşıyıcı gövde" (*commodity carrier*), muharebe kabiliyetini ise sürekli güncellenen algoritmalar ve dağıtık ağlar olarak konumlandıran **Yazılım Tanımlı Savunma (SDD — Software-Defined Defense)** ve **Ağ Merkezli Harp (NCW — Network-Centric Warfare)** paradigmasına bırakmaktadır.

> [!IMPORTANT]
> **Yeni Paradigma Denklemi:** Geleneksel savunma mimarisinde bir platformun muharebe etkinliği teslim alındığı gün zirvededir ve sonraki 20 yılda tehditler evrildikçe aşınır. **Yazılım Tanımlı Savunma (SDD)** mimarisinde ise donanım (AESA anten, elektro-optik sensör, itki, gövde) modüler bir taşıyıcıdır; platform, sahadan toplanan telemetri verileriyle her yazılım güncellemesinde daha ölümcül, daha dirençli ve daha akıllı hâle gelir.

---

## 1. Platform Merkezlilikten Yazılım Tanımlı Savunmaya (SDD) Geçiş

Klasik tedarik modellerinde donanım ve yazılım birbirine sıkı biçimde kenetlenmiştir (*tightly coupled*). Yeni bir radar dalga formu, elektronik harp (EH) karıştırma tekniği veya hedef sınıflandırma algoritması eklemek çoğu zaman görev bilgisayarının fiziksel olarak sökülmesini ve 3–5 yıllık sertifikasyon süreçlerini gerektirir. SDD mimarisi bu darboğazı dört temel mühendislik ilkesiyle kırar:

1. **Donanım–Yazılım Ayrıştırması (Decoupling & MOSA):** **ARINC 653** (zaman ve bellek bölümlendirmeli RTOS), **FACE** (*Future Airborne Capability Environment*) ve **SOSA** (*Sensor Open Systems Architecture*) standartları sayesinde uçuş kritik çekirdek yazılımı ile görev/yapay zeka yazılımları kesin sınırlarla izole edilir.
2. **Konteynerize Taktik İş Yükleri:** Görev bilgisayarlarında (örneğin NVIDIA Jetson Orin / askeri VPX heterojen GPU-FPGA kartları) yapay zeka modelleri ve sensör füzyonu servisleri izole konteynerler hâlinde çalıştırılır; böylece uçuş güvenliği sertifikasını bozmadan saatler içinde yeni muharebe modülleri yüklenebilir.
3. **Dağıtık Öldürme Ağı (Kill-Web):** Sabit ve kırılgan "Sensör → Komuta → Atıcı" doğrusal zinciri (*Kill-Chain*) yerine, herhangi bir sensörün herhangi bir atıcıyı dinamik olarak besleyebildiği çok katmanlı ağ topolojisi kurulur (ABD **CJADC2**, Türkiye **Çelik Kubbe / HAKİM / Advent** ekosistemi).
4. **Hızlı Taktik DevSecOps (Field-to-Code-to-Field):** Ukrayna sahasındaki FPV/EH adaptasyonu, ABD'de **Anduril (Lattice)** ve **Palantir (AIP)**, Türkiye'de **Baykar** ve **HAVELSAN** ekosistemleri; geleneksel 5 yıllık blok modernizasyonu yerine **2 haftalık hatta 48 saatlik** yazılım güncelleme döngülerini yeni operasyonel standart hâline getirmiştir.

### 1.1 Geleneksel Donanım Merkezli vs. Yazılım Tanımlı Savunma (SDD)

| Mimari Boyut | Geleneksel Donanım Merkezli Model | Yazılım Tanımlı Savunma (SDD) Modeli | Operasyonel Sonuç |
| :--- | :--- | :--- | :--- |
| **Kabiliyetin Kaynağı** | Fiziksel platform, zırh kalınlığı, sabit aviyonik | Yazılım yığını, Edge-AI modelleri, ağ füzyonu | Aynı gövdeyle farklı görev profillerine anlık geçiş |
| **Güncelleme Döngüsü** | 3–5 yıl (Blok modernizasyonu / MLU) | 48 saat – 2 hafta (Taktik CI/CD & OTA) | Düşman EH ve taktiklerine cephe hızında yanıt |
| **Mimari Bağlılık** | Kapalı, üreticiye kilitli (*vendor lock-in*) | Açık standartlar (**MOSA / FACE / SOSA / DDS**) | Üçüncü parti KOBİ/start-up algoritmalarının hızla entegrasyonu |
| **Sertifikasyon Yaklaşımı** | Monolitik yazılımın baştan uca yeniden onayı | Bölümlendirilmiş onay (Uçuş kritik vs. Görev AI) | Sertifikasyon maliyetinde ve süresinde %60–80 düşüş |
| **Maliyet / Kayıp Ekonomisi** | Az sayıda, ultra pahalı, kaybedilemez platform | Yüksek kabiliyetli lider + harcanabilir (*attritable*) sürü | Asimetrik maliyet değişim oranı (*cost-exchange ratio*) |
| **Veri Akışı ve Öğrenme** | Görev sonrası manuel brifing, statik kütüphane | Otomatik telemetri, dijital ikiz, sürekli eğitim | Her sortide tüm filonun kolektif zekâsının artması |

### 1.2 Taktik Uç (Edge-AI) Donanım Yığını ve SWaP-C Optimizasyonu

Otonom platformlarda yapay zeka modelleri veri merkezinde değil, kısıtlı **SWaP-C** (*Size, Weight, Power, and Cost*) bütçesine sahip platform üstü görev bilgisayarlarında çalışmak zorundadır. Modern SDD aviyonik yığını üç temel katmandan oluşur:

* **Heterojen Hesaplama Katmanı (OpenVPX / SOSA):** Düşük gecikmeli radar/RF sinyal işleme için **FPGA**, derin öğrenme tabanlı elektro-optik/SAR görüntü işleme için dayanıklılaştırılmış (*ruggedized*) **GPU/NPU** hızlandırıcıları ve uçuş kritik deterministik kontrol için **ARM/PowerPC RTOS** çekirdekleri tek bir standart şaside birleştirilir.
* **Model Sıkıştırma ve Nicemleme (Quantization & Pruning):** Bulutta FP32 hassasiyetle eğitilen hedef teşhis (ATR) ve görsel seyrüsefer modelleri; doğruluk kaybını %1'in altında tutarak **INT8 / FP8** formatına indirgenir ve TensorRT / ONNX Runtime türevi motorlarla 15–50 Watt güç zarfında **30–60 FPS** gerçek zamanlı çıkarım (*inference*) hızına ulaşır.
* **Gerçek Zamanlı Veri Dağıtım Ara Katmanı (OMG DDS & ARINC 653):** Sensörler, yapay zeka çıkarım modülleri ve silah/uçuş yönetim bilgisayarı arasındaki iletişim; deterministik gecikme garantili **DDS (Data Distribution Service)** yayınla/abone-ol (*pub/sub*) mimarisi üzerinden yürütülür. **ARINC 653** zaman ve bellek bölümlendirmesi sayesinde bir yapay zeka konteynerindeki bellek taşması veya çökme, uçuş kontrol yazılımını fiziksel olarak etkileyemez.

---

## 2. Taktik DevSecOps ve Sürekli Entegrasyon (CI/CD) Döngüsü

Modern elektronik harp ve hava savunma ortamında statik bir yazılım, sahaya çıktığı ay içinde geçerliliğini yitirebilir. Yazılım tanımlı platformlarda **Taktik DevSecOps**, cephedeki gerçek sensör verisini otomatik olarak eğitim ve doğrulama hattına bağlayarak kapalı bir evrim döngüsü oluşturur:

```mermaid
flowchart LR
    subgraph FIELD["1. Muharebe Sahası (Taktik Uç)"]
        PLAT["İHA / SİHA / CCA / Kara Robotu"]
        TEL["Yeni Tehdit İmzası & Telemetri\n(RF Spektrum, EO/IR, SAR)"]
    end

    subgraph CLOUD["2. Taktik Bulut & AI Fabrikası"]
        LAKE["Güvenli Görev Veri Gölü\n(Otomatik Etiketleme & Anomali)"]
        TRAIN["Model Yeniden Eğitimi & Optimizasyon\n(Quantization / Pruning / SDR Dalga Formu)"]
    end

    subgraph VERIFY["3. Otomatik V&V ve Güvenlik Kapısı"]
        TWIN["Dijital İkiz & HIL Simülasyonu\n(10.000+ Sentetik Senaryo)"]
        SEC["DevSecOps Tarama & HSM İmzalama\n(SBOM, Statik Analiz, Kripto İmza)"]
    end

    subgraph DEPLOY["4. Güvenli Dağıtım (OTA)"]
        OTA["Kriptolu Taktik Veri Bağı / Yer İstasyonu\n(Zero-Trust Konteyner Dağıtımı)"]
    end

    PLAT --> TEL
    TEL -->|"Görev Sonrası / Canlı Uplink"| LAKE
    LAKE --> TRAIN
    TRAIN --> TWIN
    TWIN -->|"Başarısız Senaryo Geri Bildirimi"| TRAIN
    TWIN -->|"Doğrulama Geçti"| SEC
    SEC --> OTA
    OTA -->|"2 Hafta / 48 Saat Döngüsü"| PLAT
```

* **Ukrayna, Anduril ve Baykar vs. Legacy Prime Karşılaştırması:** Geleneksel *Prime* sözleşmelerinde bir radar tehdit kütüphanesi (MDF — Mission Data File) veya otopilot/görev yazılımı değişikliği; gereksinim dokümanı, ihale değişikliği, laboratuvar testi ve saha kabulü aşamalarıyla **18–60 ay** sürmektedir. Buna karşılık Ukrayna'da **DELTA** ve cephe FPV/EH atölyeleri, ABD'de **Anduril Lattice**, Türkiye'de ise **Baykar** (saha geri bildirimini doğrudan mühendislik ekibine bağlayan dikey çevik yapı) yazılım yamalarını **günler ile 2 hafta** arasında tüm filoya dağıtarak muharebe temposunu belirlemektedir.

---

## 3. İnsanlı–İnsansız Takım Çalışması (MUM-T) ve Sadık Kanat Adamı (CCA)

Hava harbinin geleceği, tekil 5. veya 6. nesil insanlı savaş uçaklarının yerini tamamen insansız sistemlere bırakması değil; insanlı komuta platformlarının yüksek otonomili **İşbirlikçi Muharebe Uçakları (CCA — Collaborative Combat Aircraft)** ve harcanabilir sürülerle tek bir bilişsel birim gibi çalışmasıdır (**MUM-T — Manned-Unmanned Teaming**).

### 3.1 Küresel MUM-T ve CCA Programları

* **ABD — USAF CCA Programı (Increment 1 & 2):** F-35A ve geleceğin NGAD/F-47 platformlarına eşlik etmek üzere **General Atomics (YFQ-42A)** ve **Anduril Industries (YFQ-44A / Fury)** tarafından geliştirilen yarı-otonom jet insansız savaş uçaklarıdır. Amaç, 80–100 milyon dolarlık insanlı uçağı yüksek riskli IADS (Entegre Hava Savunma Sistemi) zarfına sokmadan, 20–30 milyon dolarlık CCA'ları ileri sensör, elektronik taarruz ve mühimmat taşıyıcı ("uçan şarjör") olarak kullanmaktır.
* **Avustralya — Boeing MQ-28 Ghost Bat:** RAAF liderliğinde geliştirilen, burun kısmında hızla değiştirilebilir modüler görev yükü (*swappable nose payload*) bulunan ilk operasyonel sadık kanat adamı mimarisidir. E-7A Wedgetail AWACS ve F-35A/F/A-18F ile ortak görev icra edecek şekilde tasarlanmıştır.
* **Türkiye — KAAN + Bayraktar KIZILELMA + TUSAŞ ANKA-3 Mimarisi:** Türkiye, dünyada 5. nesil insanlı savaş uçağı (**KAAN**) ile iki farklı aerodinamik profile sahip jet motorlu muharip insansız platformu (**Bayraktar KIZILELMA** — yüksek manevra/hava-hava odaklı; **TUSAŞ ANKA-3** — uçan kanat/düşük radar kesit alanlı derin darbe ve SEAD/DEAD odaklı) eş zamanlı geliştiren nadir ülkelerden biridir. Bu üçlü mimaride:
  * **KAAN**, yüksek irtifada uçan "uçan komuta-kontrol ve sensör füzyonu düğümü" (*quarterback*) rolünü üstlenir.
  * **ANKA-3**, düşük görünürlüğü (*stealth*) ile düşman radar ağının içine sızarak pasif ESM/ELINT istihbaratı toplar ve dahili silah istasyonundan hassas mühimmatla hava savunma bataryalarını baskılar.
  * **KIZILELMA**, ASELSAN **MURAD AESA** radarı ve görüş ötesi (BVR) füzelerle ileri hava üstünlüğü perdesi oluşturur ve KAAN'a veri bağı üzerinden hedef aydınlatma sağlar.

| Program / Platform | Ülke & Geliştirici | Aerodinamik & Görünürlük | Birincil MUM-T Görev Profili | İnsanlı Lider Platform |
| :--- | :--- | :--- | :--- | :--- |
| **YFQ-42A & YFQ-44A (CCA Inc-1)** | ABD (General Atomics / Anduril) | Yarı-stealth, yüksek alt-ses (*subsonic*) | İleri sensör, BVR mühimmat taşıyıcı ("uçan şarjör") | F-35A, F-22, NGAD / F-47 |
| **MQ-28 Ghost Bat** | Avustralya (Boeing Australia) | Modüler değiştirilebilir burun, düşük RCS | ISR, elektronik harp, erken ihbar uzantısı | E-7A Wedgetail, F-35A, F/A-18F |
| **Bayraktar KIZILELMA** | Türkiye (Baykar) | Düşük RCS, kanardlı yüksek manevra, kısa pist/TCG Anadolu | Hava-hava (BVR), ileri AESA radar, agresif SEAD | KAAN, F-16 Özgür, HÜRJET |
| **TUSAŞ ANKA-3** | Türkiye (TUSAŞ) | Kuyruksuz uçan kanat (*flying wing*), ultra düşük RCS | Derin taarruz, pasif ELINT/ESM, IADS delme (DEAD) | KAAN, HİK (E-7T) |

### 3.2 MUM-T ve Otonom Sürü Ağ Mimarisi

```mermaid
flowchart TD
    subgraph C2["Üst Komuta ve Stratejik Katman"]
        AWACS["HİK / AWACS & Uydu ISR\n(Geniş Alan Durumsal Farkındalık)"]
    end

    subgraph LEAD["İnsanlı Komuta Düğümü (5. Nesil)"]
        KAAN["KAAN / F-35 (MUM-T Lideri)\nİnsan Pilot: Taktik Görev Yetkilendirme (HOTL)"]
    end

    subgraph CCA["İşbirlikçi Muharebe Uçakları (CCA / Sadık Kanat)"]
        KIZIL["Bayraktar KIZILELMA\n(AESA Radar • BVR Hava-Hava • İleri Sensör)"]
        ANKA3["TUSAŞ ANKA-3\n(Stealth Uçan Kanat • SEAD/DEAD • Pasif ESM)"]
    end

    subgraph SWARM["Harcanabilir Otonom Sürü Katmanı (Mesh Network)"]
        SW1["Sürü Düğümü A\n(Bilişsel EH / Sahte Hedef)"]
        SW2["Sürü Düğümü B\n(EO/IR Keşif & Hedef İşaretleme)"]
        SW3["Sürü Düğümü C\n(Dolanan Mühimmat / Kinetik Etki)"]
    end

    AWACS <-->|"Link-16 / Ulusal Milli Veri Bağı"| KAAN
    KAAN <-->|"LPI/LPD Yönlü RF / Optik Veri Bağı"| KIZIL
    KAAN <-->|"LPI/LPD Yönlü RF / Optik Veri Bağı"| ANKA3
    KIZIL <-->|"Eşler Arası (P2P) Taktik Ağ"| ANKA3
    ANKA3 -->|"Görev Tahsisi & Sürü Tetikleme"| SW1
    KIZIL -->|"Hedef Koordinat Aktarımı"| SW2
    SW1 <-->|"Merkeziyetsiz Mesh (MANET)"| SW2
    SW2 <-->|"Merkeziyetsiz Mesh (MANET)"| SW3
    SW3 <-->|"Merkeziyetsiz Mesh (MANET)"| SW1
```

> [!TIP]
> **Bilişsel Yük (Cognitive Load) Kısıtı:** Bir savaş pilotu aynı anda 4–6 insansız uçağı "uzaktan kumanda" (tele-operasyon) ile uçuramaz. MUM-T mimarisinde pilot tek tek rota veya manevra vermez; **hedef odaklı üst düzey görev komutları** (*Playbook / Mission-Level Autonomy*) verir (örneğin *"Sektör B'de hava savunma baskısı kur"*). CCA'lar uçuş formasyonunu, tehdit kaçınmasını ve yakıt/mühimmat optimizasyonunu yerel Edge-AI ile otonom yönetir.

---

## 4. Otonom Sürüler, Edge-AI ve Çekişmeli Ortam Teknolojileri

Yüksek yoğunluklu bir harp ortamında uydu haberleşmesi (SATCOM) karıştırılır, GPS/GNSS sinyalleri tamamen kesilir veya sahtelenir (*spoofing*) ve merkezi komuta bağlantısı kopar. Bu nedenle otonom sürüler **DDIL (Denied, Degraded, Intermittent, Limited)** ortamında tek başına hayatta kalacak üç kritik teknoloji sütunu üzerine inşa edilir:

### 4.1 Merkeziyetsiz Konsensüs ve Görev Tahsisi (Decentralized Consensus)

Merkezi bir lider düğüme bağlı sürüler, lider vurulduğunda felç olur (*single point of failure*). Modern askeri sürüler **lidersiz (leaderless)** dağıtık algoritmalar kullanır:
* **Pazar Tabanlı Açık Artırma (CBBA — Consensus-Based Bundle Algorithm):** Her sürü düğümü yakıtı, mühimmatı, sensör açısı ve hedefe uzaklığına göre yerel bir "teklif" hesaplar; komşu düğümlerle **Gossip protokolü** üzerinden senkronize olarak hedef paylaşımını çatışmasız biçimde (örneğin iki mühimmatın aynı imha edilmiş tanka saldırmasını önleyerek) otonom tamamlar.
* **Kendi Kendini İyileştiren Ağ (Self-Healing MANET):** Sürü üyelerinden %30–40'ı hava savunma tarafından düşürülse dahi kalan düğümler dinamik yönlendirme ve yeni formasyon hesaplamasıyla görevi sürdürür.

### 4.2 GNSS-Bağımsız Seyrüsefer (GNSS-Denied Navigation)

Elektronik karıştırmanın yoğun olduğu sahalarda GPS'e bağımlı platformlar körleşir. Edge-AI tabanlı alternatif PNT (*Positioning, Navigation, and Timing*) çözümleri:
* **Görsel-Ataletsel Odometri (VIO — Visual-Inertial Odometry):** Yüksek hızlı kameralardan alınan optik akış (*optical flow*) verisinin MEMS/FOG ataletsel ölçüm birimi (IMU) ile Kalman filtresi/faktör grafiği üzerinden birleştirilmesi.
* **Uydu/Harita Eşleştirme (TRN / DSMAC & Vision-Based Localization):** İHA'nın alt kamerasından aldığı anlık arazi görüntüsünü dahili coğrafi referanslı uydu haritasıyla derin öğrenme (özellikle mevsim/ışık değişimine dayanıklı *feature matching* ağları) üzerinden eşleştirerek metre altı konum kestirimi yapması.
* **Manyetik Anomali ve Yıldız İzleyici (MagNav & Celestial Navigation):** Dünya'nın yerel manyetik alan haritası veya gündüz çalışabilen kısa dalga kızılötesi (SWIR) yıldız izleyicilerle karıştırılamaz küresel konum doğrulama.

### 4.3 Bilişsel Elektronik Harp (Cognitive Electronic Warfare)

Klasik elektronik harp (EH) sistemleri, önceden istihbaratla toplanmış sabit bir "tehdit kütüphanesi" (*lookup table*) kullanır; düşman yazılım tanımlı radarı (*SDR/AESA*) frekans atlama örüntüsünü değiştirdiğinde klasik EH sistemi başarısız olur.

* **Gerçek Zamanlı Dalga Formu Adaptasyonu:** **Bilişsel EH**, uçuş sırasında karşılaştığı bilinmeyen bir radar veya veri bağı sinyalini milisaniyeler içinde karakterize eder (*RF fingerprinting*), Pekiştirmeli Öğrenme (**RL / Deep RL**) kullanarak en etkili karıştırma (*jamming*) veya aldatma (*DRFM spoofing*) dalga formunu anlık sentezler ve düşmanın tepkisini izleyerek kendi tekniğini sürekli optimize eder.
* **Dağıtık ve İşbirlikçi Elektronik Taarruz (Distributed EA):** Tek bir büyük EH uçağı yerine, hedef bölgeye farklı açılardan yaklaşan çok sayıda düşük maliyetli sürü düğümü faz eşzamanlı (*coherent*) veya çapraz açılı sahte yankı üreterek düşman AESA radarlarının yan kulakçıklarını (*sidelobes*) doyurur ve hayalet hedefler oluşturur.
* **Spektrum Farkındalığı ve LPI/LPD İletişim:** Bilişsel telsiz (*Cognitive Radio*) kullanan sürü düğümleri, düşman karıştırma enerjisinin yoğunlaştığı frekans bantlarını gerçek zamanlı terk ederek dar huzmeli (*beamforming*) ve düşük yakalanma olasılıklı (**LPI/LPD**) kanallara otonom geçiş yapar.

### 4.4 Sürü ve Edge-AI Teknolojik Olgunluk Özeti

| Alt Teknoloji Alanı | Temel Algoritma / Donanım | Çekişmeli Ortamda (DDIL) Sağladığı Avantaj | Mevcut Operasyonel Zorluk |
| :--- | :--- | :--- | :--- |
| **Merkeziyetsiz Görev Tahsisi** | CBBA, Gossip, Dağıtık Pazar Algoritmaları | Tek nokta arızasını (lider kaybı) ortadan kaldırır | Yüksek paket kaybı altında konsensüs yakınsama süresi |
| **GNSS-Bağımsız Seyrüsefer** | VIO, TRN/DSMAC, MagNav, SWIR Yıldız İzleyici | GPS karıştırma ve sahteleme altında kesintisiz görev | Gece, yoğun sis/kar ve düz deniz/çöl üzerinde görsel özellik azlığı |
| **Bilişsel Elektronik Harp** | SDR, DRFM, Deep RL, Online RF Sınıflandırma | Bilinmeyen (*zero-day*) düşman radarlarına anlık yanıt | Sınırlı platform gücü altında gerçek zamanlı eğitim/çıkarım gecikmesi |
| **Çoklu Sensör Füzyonu** | Faktör Grafiği, Erken/Geç Füzyon, Edge-AI | Fiziksel kamuflaj ve sahte hedeflere karşı yüksek doğruluk | Farklı üreticilerin sensör zaman senkronizasyonu (PTP/IEEE 1588) |

---

## 5. Askeri Otonomi Seviyeleri (Seviye 0–5 Matrisi)

Sivil otomotivdeki SAE J3016 seviyeleri, muharebe ortamındaki **ölümcül güç kullanım yetkisi** ve **çekişmeli ağ (DDIL)** gerçekliğini yansıtmaz. Aşağıdaki matris, modern NATO ve sistem mühendisliği doktrinlerine uyarlanmış **0–5 Askeri Otonomi Ölçeğini** özetler:

| Seviye | Tanım | Seyrüsefer & Uçuş | Hedef Tespit & Teşhis (ATR) | Angajman & İnsan Rolü | Tipik Platform / Örnek |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **0** | **Manuel / Tele-Operasyon** | Doğrudan operatör kumandası | Tamamen insan gözü / operatör | İnsan tetikte (**HITL** — doğrudan kontrol) | Klasik FPV kamikaze dronlar |
| **1** | **Yardımcı Otonomi** | Otopilot, irtifa/rota tutma | Sensör destekli izleme (tracking) | İnsan onaylı her alt adım (**HITL**) | İlk nesil MALE İHA'lar (MQ-1, erken TB2) |
| **2** | **Kısmi Görev Otonomisi** | Otonom kalkış/iniş, rota planlama | Otomatik nesne tespiti (operatöre öneri) | İnsan hedef seçer ve ateşler (**HITL**) | Modern TB2 / AKINCI / ANKA (otonom uçuş + insan angajmanı) |
| **3** | **Koşullu Taktik Otonomi** | Dinamik tehdit kaçınma, GNSS-siz rota | Çoklu sensör füzyonu ile ATR | Sistem önerir, insan veto edebilir (**HOTL**) | MQ-28 Ghost Bat, KIZILELMA / ANKA-3 (ilk blok MUM-T) |
| **4** | **Yüksek Sürü Otonomisi** | Merkeziyetsiz sürü formasyonu & CBBA | Dağıtık işbirlikçi teşhis & EH adaptasyonu | Görev zarfı içinde otonom; stratejik veto (**HOTL**) | İleri CCA Blokları, Kargu-Sürü / Alpagut işbirlikçi konseptleri |
| **5** | **Tam Otonomi (Stratejik Sınır)** | Tam bağımsız çok alanlı (*multi-domain*) harekât | Kendi hedef önceliklendirme & kural üretimi | İnsan döngü dışında (**HOOTL**) — *Doktrinel kırmızı çizgi* | Hukuki/etik kısıtlar nedeniyle kinetik taarruzda reddedilen sınır |

> [!WARNING]
> **Seviye 4–5 Geçişindeki Kritik Eşik:** Sensör füzyonu, seyrüsefer ve elektronik harpte Seviye 4–5 tam otonomi operasyonel bir zorunluluk hâline gelirken; **ölümcül kinetik angajman** kararında Seviye 5 (HOOTL) geçişi uluslararası insancıl hukuk (IHL), komuta sorumluluğu ve öngörülemez yapay zeka davranışları nedeniyle küresel doktrinde en keskin yönetişim tartışmasını doğurmaktadır. Bu konunun hukuki, etik ve teknik doğrulama (V&V) mimarisi bir sonraki raporda ayrıntılı olarak incelenmektedir.

---

## 6. Türk Savunma Ekosistemi İçin SDD ve Otonomi Öncelikleri

Türkiye'nin TSKGV vakıf şirketleri ile çevik özel sektör aktörlerini birleştiren hibrit yapısı, Yazılım Tanımlı Savunma dönüşümü için güçlü bir zemin sunmaktadır. Ancak **KAAN + KIZILELMA + ANKA-3 + Çelik Kubbe** mimarisinin tam potansiyeline ulaşması için dört ortak altyapı şarttır:

1. **Ulusal LPI/LPD Çok Platformlu Veri Bağı:** Farklı üreticilerin (TUSAŞ, Baykar, ASELSAN, ROKETSAN) platformları arasında yüksek bant genişlikli, tespit ve karıştırmaya dayanıklı ortak bir milli taktik veri bağı ve standart mesaj sözlüğü.
2. **Ortak Dijital İkiz ve HIL Doğrulama Merkezi:** KOBİ ve start-up'ların geliştirdiği sürü otonomisi ve bilişsel EH algoritmalarını fiziksel platforma çıkmadan önce yüksek doğruluklu sentetik harp ortamında test edebileceği paylaşımlı test altyapısı.
3. **MOSA / ARINC 653 Zorunluluğu ve Yazılım Pazar Yeri:** Platform üreticisinden bağımsız olarak üçüncü parti yapay zeka modüllerinin görev bilgisayarlarına güvenli konteyner olarak yüklenebilmesi.
4. **Sürekli Taktik DevSecOps Hattı:** İhracat yapılan dost ve müttefik filolar dahil olmak üzere, yeni tehdit imzalarının kriptografik doğrulama ile günler içinde tüm görev kütüphanelerine aktarılması.

---

[← Ana Sayfa](../README.md) | [Savunma Sanayiinde Yapay Zeka Yönetişimi ve Etik →](./savunma-sanayiinde-yapay-zeka-yonetisimi-ve-etik.md)
