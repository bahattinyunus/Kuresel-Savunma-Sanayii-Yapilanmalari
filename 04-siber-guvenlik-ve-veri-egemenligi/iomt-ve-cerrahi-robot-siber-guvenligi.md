[← Ana Sayfa](../README.md) | [KVKK ve Yerli Tıbbi Cihaz Mimarisi →](./kvkk-ve-yerli-tibbi-cihaz-mimarisi.md)

# 🛡️ IoMT ve Cerrahi Robotlarda Siber Güvenlik: Tehdit Taksonomisi ve Derinlemesine Savunma Mimarisi

Ağa bağlı tıbbi cihazlar (**IoMT — Internet of Medical Things**) ve tele-cerrahi robotik platformları, klasik bilişim teknolojileri (BT) sistemlerinden köklü biçimde ayrılan **siber-fiziksel sistemlerdir (CPS — Cyber-Physical Systems)**. Geleneksel kurumsal BT güvenliğinde öncelik sırası **CIA** (Gizlilik – Bütünlük – Erişilebilirlik) iken, ameliyathane ve yoğun bakım ortamındaki kritik tıbbi sistemlerde bu hiyerarşi doğrudan insan hayatını merkeze alan **SIA** (**Safety / Can Güvenliği – Integrity / Bütünlük – Availability / Süreklilik**) eksenine evrilir.

> [!CAUTION]
> **Kinetik Etki Gerçeği:** Bir cerrahi robotun kontrol döngüsüne veya bir infüzyon pompasının dozaj komutuna yönelik siber müdahale, salt bir "veri ihlali" değildir; milimetrenin onda biri hassasiyetle çalışan cerrahi uç efektörlerde (end-effector) doğrudan doku hasarına, majör damar perforasyonuna veya ölümcül klinik sonuçlara yol açan **fiziksel bir saldırıdır**.

---

## 1. Siber-Fiziksel Tehdit Ortamı: IoMT ve Tele-Cerrahi Robotik

Modern hastane ortamı; hasta başı monitörler, ventilatörler, MR/BT görüntüleme sistemleri, PACS (Picture Archiving and Communication System) arşivleri ve çok eksenli cerrahi robotlar (da Vinci, Hinotori veya savunma sanayii menşeli yerli cerrahi robot prototipleri) arasında yüksek yoğunluklu bir veri ve kontrol ağı barındırır.

Bu ekosistemin saldırı yüzeyini benzersiz kılan üç yapısal dinamik vardır:

1. **Deterministik Gerçek Zamanlılık Zorunluluğu:** Cerrah konsolu ile hasta başı robotik kolları arasındaki kapalı kontrol döngüsü genellikle **1 kHz – 4 kHz** frekansında çalışır ve uçtan uca gecikme toleransı **< 10 ms** (tele-cerrahide üst sınır ~100–150 ms) seviyesindedir. Ağır ve deterministik olmayan güvenlik çözümleri (örneğin derin paket inceleme yapan klasik güvenlik duvarları) sistemin gerçek zamanlı kararlılığını bozabilir.
2. **Uzun Donanım Ömrü ve Regülatif Atalet:** Tıbbi cihazlar 10–15 yıl boyunca kesintisiz hizmet verecek şekilde tasarlanır; ancak klinik onay süreçleri nedeniyle yazılım güncellemeleri BT dünyasının hızına yetişemez.
3. **Çoklu Bağlantı Arayüzleri:** Aynı cihaz; ameliyathane içi gerçek zamanlı kontrol ağına, hastane HL7/DICOM ağına ve üreticinin uzaktan bakım (remote service) tüneline aynı anda bağlı olabilir.

---

## 2. Saldırı Yüzeyi ve Tehdit Taksonomisi (STRIDE & MITRE ATT&CK)

IoMT ve cerrahi robotik sistemlere yönelik tehditler, **STRIDE** modeli ve **MITRE ATT&CK for ICS (Endüstriyel Kontrol Sistemleri)** çerçevesinin medikal bağlama uyarlanmasıyla üç ana saldırı sınıfında incelenir.

### 2.1 Cerrahi Robotik Tehdit Modeli (Saldırı Yüzeyi Diyagramı)

```mermaid
flowchart TD
    subgraph EXT["Dış Ağlar ve Tedarik Zinciri"]
        VEND["Üretici Uzaktan Bakım VPN / Servis Bulutu"]
        SUP["Tedarik Zinciri / İmzasız Firmware Güncellemesi"]
    end

    subgraph HOSP["Hastane Kurumsal BT ve Klinik Ağı"]
        HIS["HBYS / EMR Sunucuları (HL7 / FHIR)"]
        PACS["PACS Görüntüleme Arşivi (DICOM)"]
        RANSOM["Yatay Hareket (Ransomware / SMB-RDP)"]
    end

    subgraph OR["Ameliyathane OT / Gerçek Zamanlı Kontrol Döngüsü"]
        CONS["Cerrah Konsolu (Master Manipülatör)"]
        LINK["Gerçek Zamanlı Kontrol ve Telemetri Hattı"]
        ARM["Hasta Başı Robotik Kollar (Slave Aktüatörler)"]
        SENS["Kuvvet / Haptik ve Endoskopi Sensörleri"]
    end

    VEND -->|"Yetkisiz Servis Erişimi / Backdoor"| ARM
    SUP -->|"Firmware Enjeksiyonu"| CONS
    RANSOM -->|"Eski OS / Zafiyet İstismarı"| PACS
    PACS -->|"Zararlı DICOM Yükü"| CONS
    HIS -->|"Düz Metin HL7 Manipülasyonu"| PACS

    CONS -->|"Komut Sahteciliği / Replay"| LINK
    LINK -->|"Gecikme (Latency) ve Jitter Enjeksiyonu"| ARM
    ARM --> SENS
    SENS -->|"Haptik Geri Bildirim Manipülasyonu"| LINK
    LINK --> CONS
```

### 2.2 Gerçek Zamanlı Kontrol Döngüsü Saldırıları (Real-Time Control Loop)

Cerrah konsolu (master) ile robotik kollar (slave) arasındaki kapalı döngü iletişimi, en kritik siber-fiziksel saldırı yüzeyidir:

* **Gecikme Enjeksiyonu (Latency Injection):** Ortadaki adam (MitM) veya ağ anahtarı düzeyinde paketlerin yapay olarak bekletilmesiyle uçtan uca gecikmenin kritik eşiğin üzerine çıkarılmasıdır. Cerrahın görsel geri bildirimi ile el hareketi arasındaki senkronizasyon bozulduğunda ("move-and-wait" stratejisine zorlanma), hassas diseksiyon sırasında damar veya sinir yaralanması riski katlanarak artar.
* **Jitter Manipülasyonu (Gecikme Varyasyonu):** Sabit gecikmeden daha tehlikeli olan değişken paket varış süreleri (jitter), PID ve empedans kontrol algoritmalarının faz marjını tüketir. Sonuç olarak robotik kolun uç efektöründe kontrolsüz osilasyon (titreşim) ve konum sapması meydana gelir.
* **Komut Sahteciliği ve Tekrarlama (Command Spoofing & Replay):** Şifrelenmemiş veya zayıf doğrulamalı kinematik paketlere müdahale edilerek eksen koordinatlarının (X, Y, Z, pitch, yaw, roll) veya hareket ölçekleme katsayısının (örneğin 5:1 hassas moddan 1:1 moda) gizlice değiştirilmesidir. Tekrarlanan (replayed) bir kesme veya koterizasyon komutu, cerrahın iradesi dışında doku hasarı oluşturur.
* **Haptik Geri Bildirim Manipülasyonu (Haptic Feedback Tampering):** Robotik kollardaki kuvvet/tork sensörlerinden cerrah konsoluna dönen dokunsal direnç verisinin bastırılması veya sahte değerlerle değiştirilmesidir. Doku direncini gerçekte olduğundan düşük hisseden cerrah, farkında olmadan sütür kopmasına veya organ duvarının delinmesine neden olacak düzeyde kuvvet uygulayabilir.

### 2.3 Eski İşletim Sistemleri, Firmware ve "Sertifikasyon Donması" Problemi

Tıbbi cihaz güvenliğindeki en kronik yapısal zafiyet **Sertifikasyon Donması (Certification Freeze)** olarak adlandırılır:

* **Regülatif Kilitlenme:** FDA (510(k) / PMA) veya AB MDR (Medical Device Regulation) kapsamında klinik onay almış bir MR cihazı veya cerrahi robot üzerinde işletim sistemi yaması yapmak, "tasarım değişikliği" sayılabilmekte ve maliyetli yeniden doğrulama/sertifikasyon süreçlerini tetikleyebilmektedir. Bu nedenle hastanelerde hâlâ desteği sona ermiş (End-of-Life) Windows Embedded, eski Linux çekirdekleri veya yamasız gerçek zamanlı işletim sistemleri (VxWorks, QNX) aktif kullanımdadır.
* **Ransomware Yatay Hareketi (Lateral Movement):** Kurumsal hastane ağında bir oltalama (phishing) e-postasıyla başlayan fidye yazılımı saldırısı, yetersiz ağ segmentasyonu nedeniyle doğrudan radyoloji ve ameliyathane alt ağlarına sıçrayabilir. Cihazın kendisi kriptolanmasa bile PACS veya HBYS erişiminin kesilmesi ameliyatların durmasına ve acil servislerin kilitlenmesine yol açar.

### 2.4 Tedarik Zinciri, Uzaktan Bakım Arka Kapıları ve Protokol Zafiyetleri

* **Üretici Uzaktan Bakım (Vendor Remote Access) Riski:** Yabancı menşeli yüksek teknoloji cihazların büyük bölümü, kestirimci bakım ve hata ayıklama gerekçesiyle sürekli açık (always-on) VPN tünelleri veya sabit servis hesapları (hardcoded credentials) barındırır. Üretici ağının ele geçirilmesi, bu tünel üzerinden tüm hastane filosuna eş zamanlı erişim (supply-chain pivot) sağlar.
* **İmzasız Firmware ve Üçüncü Parti Bileşenler:** Kriptografik imza doğrulaması olmayan OTA veya USB tabanlı firmware güncellemeleri, cihaz önyükleyicisine (bootloader) kalıcı arka kapı yerleştirilmesine imkân tanır.
* **Klinik Protokol Zafiyetleri:**
  * **DICOM (Port 104 / 11112):** Varsayılan olarak şifresiz ve kimlik doğrulamasız çalışır. Dosya başlığındaki 128 baytlık preambül alanı, geçerli bir DICOM görüntüsü içine çalıştırılabilir zararlı yazılım (PE/ELF polyglot) gizlenmesine olanak tanıyabilir.
  * **HL7 v2 (MLLP):** Düz metin tabanlı mesajlaşma yapısı nedeniyle ağ içi dinleme (sniffing) ve sahte laboratuvar/hasta kaydı enjeksiyonuna açıktır.
  * **FHIR (REST/JSON):** Modern bir standart olmakla birlikte, yanlış yapılandırılmış OAuth 2.0 kapsamları ve BOLA (Broken Object Level Authorization) zafiyetleri üzerinden toplu hasta verisi sızdırılmasına yol açabilmektedir.

### 2.5 STRIDE ve MITRE ATT&CK (ICS / Medikal) Eşleştirme Matrisi

| Saldırı Vektörü | STRIDE Kategorisi | MITRE ATT&CK (ICS / Enterprise) | Klinik / Siber-Fiziksel Etki | Birincil Savunma Kontrolü |
| :--- | :--- | :--- | :--- | :--- |
| **Gecikme / Jitter Enjeksiyonu** | Denial of Service / Tampering | T0814 (Denial of Service) / T0830 (MitM) | Kontrol döngüsü kararsızlığı, uç efektörde osilasyon | IEEE 802.1Qbv TSN, Watchdog & Fail-Safe frenleme |
| **Kinematik Komut Sahteciliği** | Spoofing / Tampering | T0855 (Unauthorized Command Message) | Cerrah iradesi dışında robotik kol hareketi, doku hasarı | mTLS / MACsec, donanım saat damgalı MAC doğrulama |
| **Haptik Telemetri Manipülasyonu** | Tampering | T0831 (Manipulation of Control) / T0832 | Cerrahın aşırı kuvvet uygulaması, damar/organ perforasyonu | Çift kanallı sensör füzyonu, kriptografik telemetri bütünlüğü |
| **Eski OS / Ransomware Yayılımı** | Elevation of Privilege / DoS | T1210 (Exploitation of Remote Services) | Ameliyathane ve görüntüleme sistemlerinin durması | Zero-Trust mikro-segmentasyon, 802.1X NAC, uygulama beyaz listesi |
| **Üretici VPN / Servis Arka Kapısı** | Spoofing / Elevation of Privilege | T0886 (Remote Services) / T1199 (Trusted Relationship) | Cihaz filosuna yetkisiz uzaktan erişim ve veri sızıntısı | Zaman sınırlı JIT (Just-in-Time) erişim, oturum kaydı, PAM |
| **DICOM / HL7 Protokol İstismarı** | Information Disclosure / Tampering | T0830 (MitM) / T0856 (Spoof Reporting Message) | Yanlış teşhis (tümör ekleme/silme), zararlı yazılım yayılımı | TLS 1.3 sarma (DICOM over TLS), derin medikal protokol geçidi |

---

## 3. Derinlemesine Savunma (Defense-in-Depth) Referans Mimarisi

Kritik tıbbi cihazların güvenliği, tek bir güvenlik duvarına veya yama döngüsüne emanet edilemez. Savunma sanayii aviyonik ve komuta-kontrol (C2) sistemlerinden uyarlanan çok katmanlı **Derinlemesine Savunma** mimarisi üç temel sütun üzerine inşa edilir.

### 3.1 Deterministik Ağ İzolasyonu ve Zero-Trust Hastane Mikro-Segmentasyonu

Hastane ağı; kurumsal BT, klinik bilgi sistemleri ve ameliyathane OT (Operational Technology) katmanları arasında kesin sınırlarla bölünmelidir:

* **VLAN + 802.1X NAC + SDP (Software-Defined Perimeter):** Her tıbbi cihaz sınıfı (cerrahi robotlar, görüntüleme cihazları, hasta başı monitörler) izole VLAN'lara atanır. Cihaz kimliği yalnızca MAC adresiyle değil, donanım sertifikası (IEEE 802.1AR / DevID) ile 802.1X NAC üzerinden doğrulanır.
* **Deterministik Kontrol Ağı (TSN — IEEE 802.1Qbv):** Cerrah konsolu ile robotik kollar arasındaki trafik, genel hastane ağından fiziksel veya mantıksal olarak tamamen ayrılmış, zaman duyarlı deterministik bir hat üzerinde çalışır. Kontrol paketlerine sabit zaman dilimleri (time-aware shaper) tahsis edilerek ağ tıkanıklığı kaynaklı jitter ortadan kaldırılır.
* **Protokol Farkındalıklı Geçit ve Tek Yönlü Veri Diyotu:** Ameliyathaneden PACS/HBYS'ye giden log ve görüntü akışları, DICOM/HL7 içeriğini doğrulayan medikal uygulama geçitlerinden geçirilir. Yalnızca telemetri izlemesi gereken kritik alt sistemlerde donanımsal **tek yönlü veri diyotu (Data Diode)** kullanılarak dış ağdan kontrol katmanına paket girişi fiziksel olarak imkânsız kılınır.

### 3.2 Donanım Tabanlı Güven Kökü (Hardware Root of Trust) ve Düşük Gecikmeli Kriptografi

* **HSM / TPM 2.0 ve Güvenli Önyükleme (Secure Boot):** Cihazın tüm yazılım yığını (ROM önyükleyici → RTOS çekirdeği → kinematik kontrol yazılımı → AI çıkarım modülü) donanım tabanlı güven köküne (HSM veya ayrık TPM 2.0) bağlı bir güven zinciri (Chain of Trust) ile doğrulanır. İmzasız veya eski sürüme düşürülmüş (rollback) firmware yüklemesi donanım düzeyinde reddedilir.
* **Deterministik Düşük Gecikmeli Şifreleme:** Cerrahi robotik kontrol hattında klasik yazılım tabanlı TLS el sıkışmaları gecikme dalgalanmasına yol açabilir. Bunun yerine:
  * **Katman 2 (Link Layer):** Donanım hızlandırmalı **MACsec (IEEE 802.1AE)** ile nanosaniye/mikrosaniye düzeyinde sabit gecikmeli şifreleme ve bütünlük doğrulaması sağlanır.
  * **Katman 4 (Transport Layer):** Oturum başlangıcında karşılıklı sertifika doğrulamalı **mTLS 1.3** veya gerçek zamanlı UDP akışları için **DTLS 1.3** (AES-256-GCM / ChaCha20-Poly1305, AES-NI veya FPGA kripto hızlandırıcı destekli) kullanılır.
* **Anomali Tespiti ve Fail-Safe Mekanizması:** Her kinematik kontrol paketinde monotonik artan sıra numarası ve senkronize saat damgası (PTP — IEEE 1588) bulunur. Paket gecikmesi belirlenen sınırı (örneğin 5 ms) aştığında veya bütünlük etiketi (MAC) bozulduğunda, donanımsal **Watchdog** devresi robotik kolları milisaniyeler içinde güvenli frenleme (safe-stop) durumuna geçirir.

#### Deterministik Gecikme Bütçesi ve Kriptografik Ek Yük Analizi (1 kHz Kontrol Döngüsü)

Cerrahi robotik sistemlerde güvenlik katmanının gerçek zamanlı kontrol kararlılığını bozmaması için her alt katmanın deterministik gecikme bütçesi mühendislik tasarımında sabitlenir:

| Alt Sistem / Katman | Görev ve İşlem | Hedef Gecikme Bütçesi | Güvenlik ve Determinizm Tedbiri |
| :--- | :--- | :--- | :--- |
| **Master Konsol Sensör Okuma** | El manipülatörü enkoder ve kuvvet örneklemesi | `<= 0.15 ms` | Gerçek zamanlı çekirdek (RTOS), kesme önceliği (IRQ pinning) |
| **Kriptografik Koruma (MACsec / DTLS)** | AES-256-GCM şifreleme + bütünlük etiketi (ICV) | `<= 0.08 ms` | Donanım kripto hızlandırıcı (FPGA / ASIC / AES-NI) |
| **Deterministik Ağ İletimi (TSN)** | IEEE 802.1Qbv zaman dilimli paket anahtarlama | `<= 0.25 ms` | Ayrılmış fiber/Ethernet fiziksel hattı, sıfır kuyruk tıkanıklığı |
| **Doğrulama ve Kinematik Çözüm** | Sıra no, PTP saat damgası kontrolü ve ters kinematik | `<= 0.30 ms` | Çift yedekli kontrolör, donanımsal Watchdog zamanlayıcı |
| **Aktüatör / Servo Tahrik ve Haptik Dönüş** | Motor sürücü komut uygulaması ve tork geri bildirimi | `<= 0.22 ms` | Donanım tork/hız sınırlayıcı (mechanical/firmware governor) |
| **Toplam Kapalı Döngü Bütçesi** | **Uçtan Uca Deterministik Çevrim (1 kHz = 1.00 ms)** | **`<= 1.00 ms`** | **Eşik aşımında otomatik Fail-Safe frenleme ve cerrah uyarısı** |

> [!NOTE]
> **Klinik Güvenlik Durum Makinesi (Fail-Safe Transition):** Bir siber anomali (örneğin art arda 3 pakette MAC doğrulama hatası veya jitter eşiğinin aşılması) tespit edildiğinde sistem ani güç kesintisi yapmaz; çünkü bu durum cerrahi aletin doku içinde kilitlenmesine yol açabilir. Bunun yerine kontrollü **Degraded / Safe-Hold** moduna geçilir: robotik kollar mevcut pozisyonunda elektromanyetik frenlerle sabitlenir, yüksek enerjili koter/lazer çıkışı donanımsal röle ile kesilir ve manuel mekanik serbest bırakma (manual release) prosedürü devreye alınır.

### 3.3 Zero-Trust IoMT ve Cerrahi Robotik Referans Ağ Mimarisi

```mermaid
flowchart LR
    subgraph Z1["Bölge 1: Ameliyathane Deterministik OT Ağı (TSN / MACsec)"]
        direction TB
        CON["Cerrah Konsolu (TPM 2.0 + Secure Boot)"]
        SW["TSN Anahtarı (IEEE 802.1Qbv + 802.1AE)"]
        ROB["Robotik Kollar (HSM + Watchdog Fail-Safe)"]
        CON <-->|"mTLS / MACsec (<1 ms)"| SW
        SW <-->|"Deterministik Kontrol Döngüsü"| ROB
    end

    subgraph Z2["Bölge 2: Sınır Koruma ve Medikal DMZ"]
        direction TB
        GW["Medikal Protokol Geçidi (DICOM/HL7 Sanitizer)"]
        DIODE["Tek Yönlü Veri Diyotu (Telemetri / Log)"]
        IDS["OT / Medikal IDS ve Anomali Motoru"]
        PAM["JIT Erişim Geçidi (MFA + Oturum Kaydı)"]
    end

    subgraph Z3["Bölge 3: Hastane Egemen BT ve SOC"]
        direction TB
        NAC["Zero-Trust SDP / 802.1X NAC"]
        PACS2["Şifreli PACS / HBYS (TLS 1.3)"]
        SOC["Hastane Siber Güvenlik Merkezi (SIEM/SOAR)"]
    end

    SW -->|"Sadece Onaylı Görüntü/Kayıt"| GW
    SW -->|"Salt Okunur Telemetri"| DIODE
    GW --> NAC
    DIODE --> IDS
    IDS --> SOC
    NAC <--> PACS2
    PAM -.->|"Süre Kısıtlı Onaylı Bakım"| GW
```

### 3.4 SBOM Yönetimi ve Uluslararası Regülatif Uyumluluk Matrisi

Modern tıbbi cihaz siber güvenliği, tasarım aşamasından (Security-by-Design) cihazın hizmetten çıkarılmasına kadar tüm yaşam döngüsünü kapsar. **SBOM (Software Bill of Materials — Yazılım Malzeme Listesi)**, cihaz içindeki tüm açık kaynaklı ve ticari kütüphanelerin (RTOS, sürücüler, kripto kütüphaneleri, AI çerçeveleri) makine tarafından okunabilir (**SPDX** veya **CycloneDX**) envanteridir. SBOM'un **VEX (Vulnerability Exploitability eXchange)** belgeleriyle eşleştirilmesi, yeni bir CVE yayımlandığında o zafiyetin ilgili tıbbi cihazda gerçekten istismar edilebilir olup olmadığını dakikalar içinde belirlemeyi sağlar.

| Standart / Regülasyon | Kapsam ve Odak Alanı | Tıbbi Cihaz Mühendisliği Gereksinimleri |
| :--- | :--- | :--- |
| **IEC 81001-5-1** | Sağlık yazılımı ve sağlık BT sistemleri güvenlik yaşam döngüsü | Güvenli tasarım, tehdit modelleme, güvenlik doğrulama testleri, zafiyet yönetimi ve güvenli güncelleme süreçleri. |
| **ISO/IEC 27001** | Bilgi Güvenliği Yönetim Sistemi (BGYS) | Hastane ve üretici kurumlarında risk değerlendirmesi, erişim kontrolü, ağ güvenliği ve olay müdahale yönetişimi. |
| **FDA Premarket Cybersecurity Guidance (Section 524B)** | ABD pazarına giren "Siber Cihazlar" (Cyber Devices) için zorunlu onay kriterleri | Zorunlu **SBOM** sunumu, SPDF (Secure Product Development Framework), piyasaya arz sonrası koordineli zafiyet bildirimi ve yama taahhüdü. |
| **EU MDR (2017/745) & EU CRA (Cyber Resilience Act)** | Avrupa Birliği tıbbi cihaz ve dijital ürün siber dayanıklılık mevzuatı | Yaşam döngüsü boyunca siber güvenlik, 24 saat içinde aktif istismar bildirimi, varsayılan güvenli yapılandırma (Secure-by-Default). |

---

## 4. Savunma Sanayii Mirasının IoMT Güvenliğine Stratejik Katkısı

Savunma sanayii kuruluşları (Türkiye'de ASELSAN, HAVELSAN ve millî kripto ekosistemi; küresel ölçekte Thales, Elbit, RTX), onlarca yıldır **emniyet-kritik (safety-critical)** ve **düşman elektronik/siber harp ortamında çalışan** sistemler geliştirmektedir. Bu mühendislik mirasının medikal siber güvenliğe doğrudan aktarılan dört temel yetkinliği şunlardır:

1. **Emniyet-Kritik Yazılım Güvencesi (DO-178C / MIL-STD-882E):** Havacılık ve silah sistemlerinde kullanılan deterministik bellek yönetimi, biçimsel doğrulama (formal verification) ve hata ağacı analizleri (FTA), cerrahi robot yazılımlarında "sertifikasyon donması" sorununu modüler ve güvenli yama mimarisiyle aşmayı sağlar.
2. **Millî Donanım Kripto Modülleri ve HSM:** Düşük gecikmeli askerî haberleşme kriptosu (taktik veri linkleri için geliştirilen FPGA/ASIC çekirdekleri), cerrahi robotların 1 kHz kontrol döngüsüne gecikme eklemeden askeri düzeyde şifreleme kazandırır.
3. **Elektromanyetik Sızma ve Yan Kanal Koruması (TEMPEST / EMC):** Ameliyathane cihazlarının hem dış elektromanyetik girişime (EMI) karşı bağışıklığı hem de yan kanal saldırılarına (side-channel power/EM leakage) karşı kalkanlanması savunma laboratuvarı standartlarıyla sağlanır.
4. **Sürekli Kırmızı Takım (Red-Teaming) ve Donanım Tersine Mühendislik Disiplini:** Tedarik zincirindeki üçüncü parti çiplerin ve gömülü yazılımların donanım arka kapılarına (hardware Trojans) karşı X-ray, JTAG/SWD kilit denetimi ve ikili kod (binary) analiziyle doğrulanması, klasik sivil medikal üreticilerin erişemediği bir güvence katmanı sunar.

> [!IMPORTANT]
> Siber güvenlik tek başına ağ katmanını ve kontrol döngüsünü korur; ancak cihazın ürettiği tıbbi verilerin hangi ülke sunucularına aktarıldığı ve hukuki/stratejik egemenliğin nasıl sağlanacağı ayrı bir mimari gereksinimdir. Bu boyut, bir sonraki dokümanda **6698 sayılı KVKK** ve **Yerli Edge-AI Referans Mimarisi** ekseninde incelenmektedir.

---

[← Ana Sayfa](../README.md) | [KVKK ve Yerli Tıbbi Cihaz Mimarisi →](./kvkk-ve-yerli-tibbi-cihaz-mimarisi.md)
