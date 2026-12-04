[← Ana Sayfa](../README.md) | [← IoMT ve Cerrahi Robot Siber Güvenliği](./iomt-ve-cerrahi-robot-siber-guvenligi.md)

# ⚖️ KVKK ve Yerli Tıbbi Cihaz Mimarisi: Tıbbi Veri Egemenliği ve Edge-AI Referans Modeli

Yüksek teknolojili tıbbi cihazlar (MR, BT, PET-CT, dijital radyografi, cerrahi robotlar ve akıllı hasta başı monitörler) yalnızca tanı ve tedavi araçları değil; aynı zamanda toplumun en mahrem **sağlık, biyometrik ve genetik verilerini** yüksek çözünürlükte üreten stratejik sensör platformlarıdır. Bu verilerin yabancı menşeli cihazların bakım, telemetri ve bulut tabanlı yapay zeka (AI) kanalları üzerinden yurt dışına aktarılması; bireysel mahremiyet ihlalinin ötesinde **hukuki uyumsuzluk** ve **ulusal veri egemenliği** sorununa dönüşmektedir.

---

## 1. Türkiye'de Tıbbi Veri Egemenliğinin Hukuki ve Stratejik Analizi

### 1.1 6698 Sayılı KVKK Madde 6: Özel Nitelikli Kişisel Veriler

**6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK) Madde 6**, kişilerin **sağlık, genetik ve biyometrik verilerini** "Özel Nitelikli Kişisel Veri" olarak tanımlamakta ve bu verilerin işlenmesini sıkı hukuki şartlara ve teknik güvenlik tedbirlerine bağlamaktadır. Tıbbi cihaz ekosisteminde Madde 6 kapsamına doğrudan giren başlıca veri sınıfları şunlardır:

* **DICOM Tıbbi Görüntüleme Verileri:** MR, BT, ultrason ve anjiyografi kesitleri yalnızca ham piksel verisi içermez; DICOM dosya başlıklarında (header tags) hasta adı, T.C. kimlik numarası, doğum tarihi, kurum kodu ve klinik tanı metaverisi yer alır. Ayrıca yüksek çözünürlüklü kraniyal MR/BT taramaları, 3B yüzey rekonstrüksiyonuyla hastanın yüz biyometrisini doğrudan ortaya çıkarabilmektedir.
* **Cerrahi Kinematik ve Endoskopik Loglar:** Cerrahi robotların kaydettiği yüksek çözünürlüklü ameliyat içi video akışları, doku haritaları, enstrüman yörüngeleri ve cerrah performans metrikleri hem hasta sağlık verisi hem de sağlık çalışanının davranışsal biyometrisi niteliğindedir.
* **Fizyolojik Telemetri ve Genomik Çıktılar:** Sürekli EKG, EEG, arteriyel basınç, anestezi derinliği ve moleküler/genetik tanı cihazı çıktıları doğrudan bireyin biyolojik kimliğini tanımlar.

> [!IMPORTANT]
> **2024 KVKK Değişiklikleri ve Yeterli Önlemler:** Madde 6 kapsamında sağlık verileri; açık rıza, kanunlarda açıkça öngörülme veya sır saklama yükümlülüğü altındaki kişilerce tıbbi teşhis, tedavi ve bakım hizmetlerinin yürütülmesi şartlarıyla işlenebilir. Ancak tüm hallerde Kişisel Verileri Koruma Kurulu'nun belirlediği **yeterli teknik ve idari önlemlerin** (şifreleme, yetki matrisi, erişim loglaması, ağ izolasyonu) eksiksiz uygulanması zorunludur.

### 1.2 6698 Sayılı KVKK Madde 9: Yurt Dışına Veri Aktarımı ve Kademeli Rejim

7499 sayılı Kanun ile 2024 yılında güncellenen **KVKK Madde 9**, kişisel verilerin yurt dışına aktarımını üç kademeli bir hukuki rejime tabi tutmaktadır:

1. **Yeterlilik Kararı:** Aktarım yapılacak ülke, uluslararası kuruluş veya sektör hakkında Kurul tarafından verilmiş yeterlilik kararının bulunması.
2. **Uygun Güvenceler:** Yeterlilik kararı yoksa; **Standart Sözleşmeler (SCC)**, Bağlayıcı Şirket Kuralları (BCR) veya Kurul onaylı yazılı taahhütnamelerin tesis edilmesi ve Kurula bildirilmesi.
3. **Arızi (İstisnai) Haller:** Yalnızca tek seferlik, süreklilik arz etmeyen durumlar için sınırlı istisnalar (örneğin ilgili kişinin muhtemel riskler hakkında bilgilendirilerek açık rıza vermesi).

**Yabancı Menşeli Tıbbi Cihazların Yarattığı Hukuki Açmaz:**
Yabancı üreticilere ait tıbbi görüntüleme cihazları ve cerrahi robotlar; **uzaktan kestirimci bakım (predictive maintenance)**, **cihaz telemetri/hata logları** ve **bulut tabanlı AI tanı/segmentasyon servisleri** kapsamında veriyi sürekli olarak ABD, AB veya Asya merkezli üretici bulutlarına aktarmaktadır:

* Bu aktarımlar sürekli ve sistematik olduğu için Madde 9'daki "arızi istisna" kapsamına **sığmaz**.
* Üreticilerle Standart Sözleşme (SCC) imzalansa dahi, yabancı ülkelerin sınır ötesi veri erişim yasaları (örneğin ABD CLOUD Act veya FISA 702) sözleşmesel güvenceleri fiilen aşabilmektedir.
* **Cumhurbaşkanlığı Dijital Dönüşüm Ofisi Bilgi ve İletişim Güvenliği Rehberi (BİGR)** ve Sağlık Bakanlığı veri yerelleştirme politikaları, kamu sağlık verilerinin yurt içinde barındırılmasını esas almaktadır. Dolayısıyla bulut bağımlı yabancı cihaz mimarileri, kamu hastaneleri için hem ağır idari para cezası riski hem de regülatif tıkanıklık üretmektedir.

| KVKK Madde 9 Aktarım Mekanizması | Tıbbi Cihaz Telemetri / Bulut AI Uygunluğu | Hukuki ve Stratejik Kısıt |
| :--- | :--- | :--- |
| **Yeterlilik Kararı (Md. 9/1)** | Teorik olarak mümkün; ancak pratikte mevcut değil | Türkiye ile başlıca tıbbi cihaz üreticisi ülkeler (ABD, Japonya, AB) arasında henüz genel yeterlilik kararı tesis edilmemiştir. |
| **Standart Sözleşmeler — SCC (Md. 9/4-c)** | İdari yükü ağır ve eksik güvenceli | 5 iş günü içinde Kurula bildirim zorunluluğu vardır; ayrıca yabancı devletlerin istihbarat/mahkeme erişim taleplerini (CLOUD Act) teknik olarak engelleyemez. |
| **Bağlayıcı Şirket Kuralları — BCR (Md. 9/4-b)** | Yalnızca çok uluslu grup içi aktarımlara sınırlı | Kamu hastaneleri ile yabancı üreticiler arasındaki veri sorumlusu–veri işleyen ilişkisinde tek başına çözüm üretmez. |
| **Arızi İstisnalar / Açık Rıza (Md. 9/6)** | **Hukuken Uygulanamaz** | Cihazın her gün otomatik log/görüntü göndermesi süreklilik arz ettiğinden "arızi" şartını ihlal eder; acil/ameliyat hastasından özgür iradeli açık rıza alınamaz. |

> [!WARNING]
> **Hukuki ve Operasyonel Kilitlenme:** Yabancı bulut bağımlı bir tıbbi cihazda yurt dışı veri çıkışını güvenlik duvarından engellediğinizde üretici garanti/bakım sözleşmesini feshedebilmekte; izin verdiğinizde ise hastane yönetimi **KVKK Madde 9** ve **BİGR** ihlali riskiyle baş başa kalmaktadır. Bu ikilem yalnızca **yerli egemen cihaz mimarisiyle** aşılabilir.

### 1.3 Ulusal Biyometrik/Genomik Veri Egemenliği ve Stratejik İstihbarat Riskleri

Tıbbi verinin yurt dışına kontrolsüz akışı yalnızca hukuki bir uyum sorunu değil, doğrudan bir **ulusal güvenlik zafiyetidir**:

* **Popülasyon Ölçeğinde Epidemiyolojik ve Genetik Profilleme:** Milyonlarca DICOM görüntüsü ve laboratuvar/genomik kaydın yabancı bulutlarda toplanması, bir ülkenin demografik sağlık profilinin, genetik yatkınlıklarının ve salgın/biyolojik kırılganlıklarının haritalanmasına zemin hazırlar.
* **Metadata Korelasyonu ve Kritik Personel Tespiti:** Hasta isimleri maskelense bile; cihaz seri numarası, hastane konumu, zaman damgası ve nadir klinik bulguların korelasyonuyla kritik kamu yöneticilerinin veya askeri personelin sağlık durumu istihbarat analizine açık hale gelebilir.
* **Tedarik Zinciri "Kill-Switch" ve Operasyonel Bağımlılık:** Bulut tabanlı lisans doğrulamasına, yabancı AI çıkarım sunucularına veya üretici uzaktan bakım tüneline bağımlı tıbbi cihazlar; jeopolitik kriz, yaptırım veya ambargo anında uzaktan işlevsiz bırakılma (kill-switch) ya da yedek parça/yazılım kesintisiyle kritik sağlık altyapısının felç edilmesi riskini taşır.

---

## 2. Teknik Çözüm: Yerli Savunma-Tabanlı Tıbbi Cihaz ve Edge-AI Referans Mimarisi

Bu hukuki ve stratejik risklerin kalıcı çözümü, veriyi yurt dışına çıkardıktan sonra sözleşmelerle korumaya çalışmak değil; **verinin yurt dışına çıkmasına gerek bırakmayan egemen bir sistem mimarisi (Privacy & Sovereignty by Design)** inşa etmektir. Savunma sanayiinin (ASELSAN, HAVELSAN ve yerli derin teknoloji ekosistemi) gömülü yapay zeka, kriptografi ve hava boşluklu ağ birikimi bu mimarinin çekirdeğini oluşturur.

### 2.1 Cihaz Üzeri (On-Device) Edge-AI Çıkarım ve Gerçek Zamanlı DICOM Anonimleştirme

* **Gömülü Edge-AI Çıkarım (On-Device Inference):** Askeri elektro-optik sistemlerde hedef tespit ve sınıflandırma için kullanılan düşük gecikmeli gömülü NPU/GPU hızlandırıcıları, tıbbi cihazın doğrudan içine entegre edilir. Tümör segmentasyonu, kanama tespiti veya cerrahi anatomik kılavuzluk gibi AI modelleri cihaz üzerinde **sıfır bulut bağımlılığıyla** ve milisaniye düzeyinde çalışır.
* **Gerçek Zamanlı DICOM De-Identification Motoru (PS3.15 Annex E):** Herhangi bir görüntünün cihaz dışına (hastane içi Ar-Ge ağına veya ulusal araştırma havuzuna) çıkması gerektiğinde, donanım tabanlı anonimleştirme hattı otomatik olarak devreye girer:
  1. **Metadata Temizliği (Tag Scrubbing):** Hasta kimliği, T.C. kimlik no, doğum tarihi ve kurum etiketleri kriptografik olarak geri döndürülemez biçimde temizlenir veya yerleşik HSM üzerinde tutulan anahtarla tek yönlü psödonimize edilir.
  2. **Piksel Düzeyinde Maskeleme (Burned-in PHI Removal):** Ultrason veya eski X-Ray görüntülerinin doğrudan piksellerine işlenmiş hasta metinleri yerel OCR/segmentasyon modeliyle karartılır.
  3. **3B Yüz Maskeleme (Defacing):** Kraniyal MR/BT serilerinde yüz kemik/yumuşak doku konturları tanısal bölgeyi bozmadan maskelenerek biyometrik yeniden kimliklendirme (re-identification) önlenir.

#### Gerçek Zamanlı DICOM Anonimleştirme Hattı (PS3.15 Annex E Uygulama Profili)

| DICOM Veri Katmanı | Örnek Hassas Etiketler / İçerik | KVKK / Biyometrik Risk | Edge-AI Cihaz Üzeri Müdahale |
| :--- | :--- | :--- | :--- |
| **Doğrudan Kimlik Etiketleri** | `(0010,0010)` PatientName, `(0010,0020)` PatientID, `(0010,0030)` BirthDate | Doğrudan kimlik ifşası (Md. 6) | Kalıcı silme veya HSM tabanlı tuzlu HMAC-SHA256 psödonimizasyon |
| **Kurum ve Cihaz Metaverisi** | `(0008,0080)` InstitutionName, `(0018,1000)` DeviceSerialNumber, `(0008,0020)` StudyDate | Metadata korelasyonu ile personel/konum tespiti | Tarih kaydırma (date shifting), kurum ve seri no genelleştirme |
| **Özel Üretici Etiketleri (Private Tags)** | Tek sayılı grup etiketleri (ör. `0009,xxxx`, `0029,xxxx`) | Gizli hasta bilgisi ve üretici telemetri sızıntısı | Beyaz liste (allowlist) dışındaki tüm özel etiketlerin düşürülmesi |
| **Piksel Matrisi (Pixel Data)** | `(7FE0,0010)` üzerine yakılmış metinler ve 3B kraniyal yüzey | OCR ile kimlik okuma veya 3B yüz rekonstrüksiyonu | Gömülü NPU üzerinde gerçek zamanlı PHI karartma ve defacing filtresi |

### 2.2 Hava Boşluklu (Air-Gapped) / Yerleşik Hastane Bulutu ve Federe Öğrenme

Yerli yapay zeka modellerinin sürekli gelişebilmesi için çok merkezli klinik veriye ihtiyaç vardır; ancak bunun için ham hasta verisinin merkezi bir sunucuya taşınması gerekmez:

* **Yerleşik (On-Premise) ve Ulusal Egemen Bulut:** Hastane içi PACS ve klinik AI sunucuları, dış internete kapalı veya sıkılaştırılmış ulusal sağlık omurgasına bağlı (air-gapped / sovereign cloud) altyapıda çalışır. Şifreleme anahtarları tamamen kurumun/ülkenin kontrolündeki millî HSM'lerde (**HYOK — Hold Your Own Key**) saklanır.
* **Federe Öğrenme (Federated Learning — FL) + Diferansiyel Mahremiyet:** Her hastanenin yerel Edge-AI düğümü, modeli yalnızca kendi hastane verisiyle yerel olarak eğitir. Ulusal koordinasyon sunucusuna ham DICOM görüntüsü veya hasta kaydı **asla gönderilmez**; yalnızca **Diferansiyel Mahremiyet (Differential Privacy)** gürültüsü eklenmiş ve **Güvenli Toplama (Secure Aggregation)** ile şifrelenmiş model ağırlık güncellemeleri (gradients) aktarılır.
* **Gradyan Tersine Mühendislik (Gradient Inversion) Koruması:** Salt ağırlık paylaşımının bile teorik olarak eğitim görüntüsünü kısmen yeniden oluşturma riskine karşı; her yerel eğitim turunda gradyan kırpma (gradient clipping), kalibre edilmiş Gauss gürültüsü ($(\varepsilon, \delta)$-DP bütçesi) ve çok partili güvenli toplama protokolü uygulanır. Böylece merkezi sunucu tek bir hastanenin bireysel güncellemesini dahi okuyamaz; yalnızca en az $N$ hastanenin toplu ortalamasını (FedAvg / FedProx) görebilir.
* **Kriptografik Model Dağıtımı:** Ulusal sunucuda güncellenen yeni tıbbi AI modeli, millî PKI altyapısıyla imzalanarak hastane düğümlerine dağıtılır; cihaz üzerindeki Secure Boot / TPM doğrulaması imzasız veya zehirlenmiş (data poisoning) modellerin yüklenmesini engeller.

```mermaid
sequenceDiagram
    participant C as "Yerli Tıbbi Cihaz (Edge-AI NPU)"
    participant H as "Hastane Egemen Bulutu (On-Premise + HSM)"
    participant F as "Ulusal Federe Öğrenme Sunucusu"

    C->>C: "Yerel AI Çıkarımı ve DICOM PS3.15 Anonimleştirme"
    C->>H: "Anonim / Şifreli Yerel Eğitim Verisi (mTLS 1.3)"
    H->>H: "Yerel Model Eğitimi + (ε, δ)-Diferansiyel Mahremiyet"
    H->>F: "Yalnızca Şifreli Gradyanlar (Secure Aggregation - Ham Veri Yok)"
    F->>F: "Çok Merkezli Ağırlık Birleştirme (FedAvg / FedProx)"
    F->>H: "Millî PKI İmzalı Yeni Küresel Model"
    H->>C: "Secure Boot / TPM Doğrulamalı Model Güncellemesi"
```

### 2.3 Mimari Karşılaştırma: Yabancı Bulut Bağımlı vs. Yerli Edge-AI ve Veri Egemenliği

```mermaid
flowchart TB
    subgraph RISK["Yabancı Bulut Bağımlı Mimari (Riskli Mevcut Durum)"]
        direction LR
        R_DEV["Yabancı Tıbbi Cihaz / Cerrahi Robot"]
        R_VPN["Sürekli Açık Üretici VPN ve Telemetri"]
        R_CLOUD["Yurt Dışı Üretici Bulutu (ABD / AB / Asya)"]
        R_AI["Yabancı Bulut AI Analitik ve Lisans Sunucusu"]
        R_THREAT["KVKK Md. 9 İhlali + Biyometrik Sızıntı + Kill-Switch Riski"]

        R_DEV -->|"Ham DICOM + Log + Kinematik Veri"| R_VPN
        R_VPN -->|"Sınır Ötesi Sürekli Aktarım"| R_CLOUD
        R_CLOUD <--> R_AI
        R_CLOUD -.->|"Hukuki ve Stratejik Zafiyet"| R_THREAT
    end

    subgraph TARGET["Yerli Edge-AI ve Veri Egemenliği Mimarisi (Hedef Model)"]
        direction LR
        T_DEV["Yerli Savunma-Tabanlı Tıbbi Cihaz"]
        T_EDGE["On-Device Edge-AI NPU + Gerçek Zamanlı DICOM Anonimleştirici"]
        T_ONPREM["Air-Gapped / On-Premise Hastane Egemen Bulutu (Millî HSM)"]
        T_FL["Ulusal Federe Öğrenme Sunucusu (Sadece Şifreli Ağırlıklar)"]
        T_SAFE["Tam KVKK Uyumu + Sıfır Yurt Dışı Çıkış + Kesintisiz Operasyon"]

        T_DEV -->|"Yerel Çıkarım (Ham Veri Çıkmaz)"| T_EDGE
        T_EDGE -->|"Anonim / Şifreli Yerel Arşiv"| T_ONPREM
        T_ONPREM <-->|"DP + Secure Aggregation (Gradients)"| T_FL
        T_FL -.->|"Stratejik Özerklik"| T_SAFE
    end
```

### 2.4 Veri Yaşam Döngüsü ve Donanım Güvenlik Katmanları (At-Rest, In-Transit, In-Use)

Yerli savunma-tabanlı bir tıbbi cihazda özel nitelikli kişisel veriler yalnızca ağ sınırında değil, cihaz içi bellekten hizmetten çıkarma (decommissioning) aşamasına kadar dört katmanda korunur:

1. **Durağan Veri (Data-at-Rest):** Cihaz üzerindeki NVMe/SSD depolama birimleri donanım tabanlı tam disk şifreleme (**AES-256-XTS**) ile korunur; şifreleme anahtarları hiçbir zaman düz metin olarak dosya sisteminde tutulmaz, yalnızca **TPM 2.0 / Millî HSM** içinden mühürlenerek (sealed key) açılır.
2. **Aktarım Halindeki Veri (Data-in-Transit):** Cihaz ile hastane PACS/HBYS düğümleri arasındaki tüm DICOM, HL7 ve FHIR trafiği karşılıklı sertifika doğrulamalı **mTLS 1.3** üzerinden akar; şifresiz eski portlar (Port 104 / düz metin MLLP) cihaz güvenlik duvarında varsayılan olarak kapalıdır.
3. **İşlem Halindeki Veri (Data-in-Use / Confidential Computing):** Gömülü Edge-AI çıkarımı ve Federe Öğrenme gradyan hesaplamaları donanım tabanlı güvenilir yürütme ortamlarında (**TEE — Trusted Execution Environment**, örn. ARM TrustZone / AMD SEV-SNP) çalıştırılır. Böylece işletim sistemi çekirdeğine yetkisiz erişim sağlansa dahi bellek içindeki hasta görüntüleri ve model ağırlıkları okunamaz.
4. **Kriptografik İmha (Crypto-Shredding) ve Cihaz Emekliliği:** Cihazın bakım, yer değişikliği veya hizmetten çıkarma (KVKK Madde 7) süreçlerinde fiziksel disk sökümü beklenmeden HSM içindeki veri şifreleme anahtarı (DEK) kriptografik olarak yok edilir; böylece cihaz üzerindeki tüm hasta kayıtları milisaniyeler içinde geri döndürülemez biçimde erişilemez hale gelir.

---

## 3. Hukuki-Teknik Uyumluluk Kontrol Matrisi (KVKK → Mühendislik Kontrolleri)

Aşağıdaki matris, 6698 sayılı KVKK ve ulusal bilgi güvenliği düzenlemelerinin tıbbi cihaz ve hastane altyapı mühendisliğindeki somut karşılıklarını eşleştirmektedir:

| Hukuki Dayanak / Madde | Hukuki Yükümlülük ve Risk | Somut Mühendislik ve Mimari Kontrolü | Doğrulama / Denetim Metriği |
| :--- | :--- | :--- | :--- |
| **KVKK Madde 4** (Genel İlkeler) | Veri minimizasyonu, amaçla sınırlılık ve ölçülülük | Yalnızca klinik işlem için gerekli sensör/DICOM alanlarının toplanması; gereksiz telemetri kanallarının donanımsal/yazılımsal kapatılması | Egress trafik analizi ve veri şeması denetimi |
| **KVKK Madde 6** (Özel Nitelikli Veri) | Sağlık, genetik ve biyometrik veriler için "yeterli önlemler" | Donanım tabanlı HSM/TPM şifreleme (AES-256), rol tabanlı erişim (RBAC), çok faktörlü kimlik doğrulama (MFA), değiştirilemez erişim logları | Kurul "Yeterli Önlemler" kontrol listesi ve sızma testi |
| **KVKK Madde 7** (Silme ve Anonimleştirme) | İşleme amacı ortadan kalkan verinin silinmesi veya anonimleştirilmesi | Cihaz çıkışı öncesi otomatik DICOM PS3.15 tag scrubbing, burned-in PHI maskeleme, 3B defacing ve kriptografik silme (crypto-shredding) | Yeniden kimliklendirme (re-identification) direnç testi |
| **KVKK Madde 9** (Yurt Dışına Aktarım) | Yeterlilik kararı veya uygun güvence olmadan sınır ötesi aktarım yasağı | **On-Device Edge-AI** çıkarımı, air-gapped yerel bakım portu, ulusal sınırlar içinde On-Premise/Egemen Bulut ve **Federe Öğrenme** | Sınır güvenlik duvarında yurt dışı IP/ASN bloklama ve sıfır egress raporu |
| **KVKK Madde 12** (Veri Güvenliği) | Hukuka aykırı erişimi ve veri sızıntısını önleme, ihlal bildirimi | Zero-Trust mikro-segmentasyon, medikal DLP, OT/Medikal IDS, SBOM tabanlı zafiyet yönetimi ve otomatik SIEM/SOAR alarm korelasyonu | 72 saat içinde ihlal tespit ve kök neden raporlama kapasitesi |
| **BİGR & Sağlık Bakanlığı Politikaları** | Kritik kamu sağlık verilerinin yurt içinde barındırılması ve kripto yerliliği | Millî HSM (HYOK) anahtar yönetimi, yerli sertifika otoritesi (PKI) entegrasyonu, yerli işletim sistemi/RTOS sertleştirmesi | BİGR uyum denetimi ve yıllık bağımsız siber güvenlik değerlendirmesi |

### 3.1 Kamu Sağlık İhaleleri İçin Teknik Veri Egemenliği Kriterleri

Kamu hastaneleri ve şehir hastanelerinin yüksek teknolojili tıbbi cihaz alımlarında **KVKK Madde 6 ve 9** uyumluluğunu kağıt üzerindeki taahhütlerden çıkarıp ölçülebilir mühendislik şartlarına bağlaması için aşağıdaki teknik kriterler şartnameye eklenmelidir:

* **Sıfır Yurt Dışı Telemetri Garantisi (Zero-Foreign-Egress):** Cihaz, internet bağlantısı tamamen kesildiğinde (air-gapped çalışma modu) tüm temel tanı, görüntüleme, cerrahi kontrol ve yerel AI işlevlerini performans kaybı olmadan sürdürebilmelidir.
* **Şeffaf Veri Akış Haritası ve SBOM Teslimi:** Üretici; cihazın açtığı tüm ağ portlarını, protokolleri, dış uç noktaları (endpoints) ve güncel **SPDX/CycloneDX SBOM** envanterini kabul muayenesi öncesinde ibraz etmelidir.
* **Yerel Bakım ve Denetlenebilir Günlükleme:** Uzaktan bakım yalnızca hastane BT/OT yöneticisinin manuel onay verdiği zaman pencerelerinde (JIT), yerel sıçrama sunucusu (bastion/PAM) üzerinden ve tam ekran/komut kaydı altında gerçekleştirilmelidir.
* **Standartlara Açık Veri Çıkışı (Vendor Lock-in Koruması):** Hasta kayıtları ve DICOM görüntüleri üreticiye özgü kapalı (proprietary) şifreli formatlarda kilitlenmemeli; standart DICOM/HL7/FHIR arayüzleriyle hastane PACS ve ulusal sağlık omurgasına doğrudan aktarılabilmelidir.

---

## 4. Stratejik Geçiş Yol Haritası ve Sonuç: Dual-Use ile Tıbbi Veri Egemenliği

Mevcut hastane envanterindeki yabancı menşeli cihazlardan tam egemen yerli tıbbi cihaz ekosistemine geçiş, kademeli bir sistem mühendisliği programı gerektirir:

1. **Kısa Vade (Mevcut Cihazların İzolasyonu — 0–12 Ay):** Yabancı menşeli cihazların yurt dışı VPN/telemetri trafiğinin hastane sınırında medikal DLP ve protokol geçitleriyle denetlenmesi, sürekli açık bakım tünellerinin kapatılarak zaman sınırlı JIT (Just-in-Time) yerel onay mekanizmasına geçilmesi.
2. **Orta Vade (Hastane Egemen Bulutu ve Anonimleştirme Geçidi — 1–3 Yıl):** Kamu ve şehir hastanelerinde millî HSM (HYOK) destekli On-Premise AI/PACS düğümlerinin kurulması, DICOM PS3.15 gerçek zamanlı anonimleştirme geçitlerinin zorunlu hale getirilmesi ve yeni kamu alımlarında **SBOM + Sıfır Yurt Dışı Egress** şartnamesinin uygulanması.
3. **Uzun Vade (Yerli Savunma-Tabanlı Cihazlar ve Ulusal Federe AI Ağı — 3–5 Yıl):** Savunma sanayii menşeli (ASELSAN vb.) gömülü Edge-AI destekli yerli MR, X-Ray ve cerrahi robot platformlarının yaygınlaştırılması; tüm eğitim-araştırma hastanelerinin ham veri paylaşmadan **Ulusal Federe Öğrenme Omurgası** üzerinde ortak tıbbi yapay zeka modelleri eğitmesi.

Tıbbi veri egemenliği, yalnızca hukuki metinler ve idari para cezalarıyla tesis edilemez; **hukukun gerektirdiği egemenliği teknik olarak mümkün kılan yerli mühendislik ürünleriyle** güvence altına alınabilir. Türkiye'nin savunma sanayiinde inşa ettiği yüksek güvenilirlikli gömülü sistem, millî kriptografi, Edge-AI ve gerçek zamanlı kontrol birikiminin sağlık teknolojilerine (**Dual-Use**) aktarılması; bir yandan yüksek katma değerli tıbbi cihaz ithalatını ikame ederken, diğer yandan vatandaşların genetik ve biyometrik verilerini küresel veri tekellerinin ve jeopolitik kırılganlıkların dışına çıkaran stratejik bir kalkan oluşturmaktadır.

> [!TIP]
> **Sistem Mühendisliği Özeti:** Yerli bir tıbbi cihazın rekabet üstünlüğü yalnızca birim maliyetinde değil; **IEC 81001-5-1** uyumlu siber dayanıklılığında, **KVKK Madde 6 ve 9** ile tasarım aşamasında bütünleşik (**Compliance-by-Design**) Edge-AI mimarisinde ve kriz anlarında dahi kesintisiz çalışabilen **sıfır dış bağımlılık** garantisinde yatmaktadır.

---

[← Ana Sayfa](../README.md) | [← IoMT ve Cerrahi Robot Siber Güvenliği](./iomt-ve-cerrahi-robot-siber-guvenligi.md)
