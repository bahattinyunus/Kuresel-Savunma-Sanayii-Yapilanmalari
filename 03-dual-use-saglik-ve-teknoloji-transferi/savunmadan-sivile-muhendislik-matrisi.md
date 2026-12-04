[← Ana Sayfa](../README.md) | [← ASELSAN ve Küresel Cerrahi Robotik](./aselsan-ve-kuresel-cerrahi-robotik.md)

# ⚙️ Savunmadan Sivile Mühendislik Matrisi ve Teknoloji Transfer Yönetişimi

Savunma sanayiinde geliştirilen alt sistemler, yalnızca nihai askeri platformlar (İHA, savaş uçağı, fırkateyn, hava savunma radarı) için değil; yüksek güvenilirlik gerektiren sivil sağlık teknolojileri ve kritik altyapılar için de doğrudan yeniden kullanılabilen temel mühendislik yapı taşlarıdır. Bu doküman; savunma alt sistemlerinden sivil tıbbi ve endüstriyel uygulamalara uzanan **çapraz alan (cross-domain) mühendislik çeviri matrisini**, performans parametrelerinin nicel karşılaştırmasını ve Türk savunma şirketleri için **Teknoloji Transfer Ofisi (TTO) / Spin-off yönetişim modelini** sistematik biçimde ortaya koymaktadır.

---

## 1. Savunma → Sivil Çapraz Alan Mühendislik Çeviri Matrisi

Aşağıdaki matris, 6 temel savunma mühendisliği disiplinindeki çekirdek alt sistemlerin, fiziksel prensiplerini koruyarak sivil tıbbi cihazlara ve kritik altyapılara nasıl dönüştüğünü özetlemektedir.

| # | Savunma Alt Sistemi ve Çekirdek Teknoloji | Sivil Tıbbi ve Kritik Altyapı Karşılığı | Ortak Fizik / Mühendislik Çekirdeği | Başlıca Adaptasyon Gereksinimleri |
| :--- | :--- | :--- | :--- | :--- |
| **1** | **AESA Radar / RF / Sinyal İşleme** (GaN/GaAs T/R modülleri, faz dizinli hüzme oluşturma, düşük gürültülü yükselteçler) | **MR RF Bobinleri**, **Ultrason Beamforming**, **Mikrodalga Meme/İnme Görüntüleme**, 5G/6G baz istasyonları | Faz uyumlu (coherent) sinyal sentezi, yüksek SNR alıcı zinciri, FPGA tabanlı gerçek zamanlı FFT/filtreleme | Yüksek manyetik alan (1.5T–3T) uyumlu ferromanyetik olmayan malzeme; SAR (Özgül Soğurma Oranı) güvenlik limitleri |
| **2** | **Elektro-Optik / Termal / FLIR** (Soğutmalı MWIR/LWIR dedektörler, lazer mesafe bulucu, çok spektrumlu füzyon) | **3D Endoskopik Görüntüleme**, **Floresans Kılavuzlu Cerrahi (ICG/NIR)**, **Termal Tanı ve Vasküler Haritalama** | Düşük ışıkta yüksek kuantum verimliliği, optik sapma düzeltme, gerçek zamanlı kontrast/kenar iyileştirme | Otoklav/kimyasal sterilizasyona dayanıklı optik kaplama, minyatürizasyon (5–10 mm trokar çapı), renk doğruluğu |
| **3** | **Hassas Servo Aktüatörler / Gimbal / Jiroskoplar** (Stabilize silah kuleleri, FOG/MEMS IMU, harmonik redüktörler) | **Haptik Cerrahi Robot Kolları**, **El Titremesi Bastıran Mikro-Manipülatörler**, **Aktif Biyonik Protezler** | Kapalı çevrim PID/empedans kontrolü, yüksek tork/ağırlık oranı, boşluksuz (zero-backlash) kinematik | Hasta güvenliği için tork/hız sınırlayıcıları, güç kesintisinde güvenli kilit/serbest bırakma, sessiz çalışma (<45 dB) |
| **4** | **Gömülü RTOS ve Aviyonik Güvenlik (DO-178C)** (ARINC 653 bölümlendirme, deterministik zamanlama, çift/üçlü yedeklilik) | **IEC 62304 Sınıf C Hayat Kritik Tıbbi Yazılımlar** (Ventilatör, infüzyon pompası, cerrahi konsol, radyoterapi kontrolü) | Sert gerçek zamanlılık (hard real-time), bellek izolasyonu, formal doğrulama ve izlenebilirlik matrisi | Hastane ağları (HL7/FHIR, DICOM) entegrasyonu, klinik çalışma sonrası kontrollü yama/güncelleme mekanizması |
| **5** | **Uç Yapay Zeka (Edge-AI) / Sensör Füzyonu / Hedef Takibi** (ATR — Otomatik Hedef Tanıma, Kalman filtreleri, düşük gecikmeli çıkarım) | **Gerçek Zamanlı Tümör Segmentasyonu**, **Otonom Radyoloji/Patoloji Triyajı**, **Cerrahi Doku Deformasyon Takibi** | Gömülü GPU/NPU üzerinde düşük gecikmeli derin öğrenme, çoklu sensör verisinin olasılıksal füzyonu | Açıklanabilir yapay zeka (XAI), klinik yanlılık (bias) denetimi, KVKK uyumlu cihaz içi anonimleştirme |
| **6** | **İleri Malzemeler / Kompozitler / Güç Elektroniği** (Titanyum/karbon fiber yapılar, GaN/SiC inverterler, yüksek yoğunluklu askeri bataryalar) | **Biyouyumlu Ortopedik/Kardiyak İmplantlar**, **Taşınabilir Saha Tanı Cihazları**, **Yüksek Yoğunluklu Medikal Bataryalar** | Eklemeli imalat (3D metal baskı), termal yönetim, yüksek verimli güç dönüştürme ve BMS | ISO 10993 biyouyumluluk testleri, tıbbi izolasyon transformatörleri (2xMOPP), UN 38.3 / IEC 62133 batarya güvenliği |

---

## 2. Altı Temel Disiplinde Mühendislik Dönüşüm Mimarisi

Matriste özetlenen her bir savunma alt sistemi, sivil tıbbi cihaza dönüşürken belirli fiziksel ve yazılımsal çekirdekleri korur, ancak klinik güvenlik zarfına göre yeniden mimarilendirilir.

### 2.1. AESA Radar / RF / Sinyal İşleme → MR RF Bobinleri, Ultrason ve Mikrodalga Görüntüleme
* **RF Ön Kat ve Faz Dizinli (Phased-Array) Mimari:** Aktif faz dizinli (AESA) radarlarda yüzlerce gönderme/alma (T/R) modülünün faz uyumlu senkronizasyonu; 1.5T ($63{,}87\text{ MHz}$) ve 3T ($127{,}74\text{ MHz}$) MR cihazlarındaki çok kanallı (16–64 kanal) paralel alıcı RF bobinleriyle aynı elektromanyetik izolasyon ve düşük gürültülü yükselteç (LNA) ilkelerine dayanır.
* **Sayısal Hüzme Oluşturma (Digital Beamforming):** Sonar ve radar sinyal işleme zincirindeki FPGA tabanlı gerçek zamanlı hüzme oluşturma ve uyarlamalı gürültü bastırma algoritmaları, yüksek çözünürlüklü 3D/4D ultrason problarında ve iyonlaştırıcı radyasyon içermeyen mikrodalga meme/inme tarayıcılarında doğrudan kullanılır.
* **Klinik Kısıt:** MR ortamında yüksek statik manyetik alan ($B_0$) ve hızlı gradyan anahtarlaması nedeniyle ferromanyetik olmayan konektör/kapasitör seçimi ve hasta dokusunda ısınmayı sınırlayan **SAR (Özgül Soğurma Oranı)** denetimi zorunludur.

### 2.2. Elektro-Optik / Termal / FLIR → 3D Endoskopi, Floresans Cerrahi ve Termal Tanı
* **Çok Spektrumlu Füzyon (Visible + NIR/SWIR):** Askeri hedefleme podlarında görünür bant ile yakın kızılötesi (NIR) görüntülerin gerçek zamanlı bindirilmesi (image fusion); **floresans kılavuzlu cerrahide** (indosiyanin yeşili — ICG boyası ile tümör sınırlarının ve damar perfüzyonunun aydınlatılması) birebir karşılık bulur.
* **Düşük Işık ve Duman/Buğu Giderme:** Gece görüş ve termal kameralardaki atmosferik saçılma/sis giderme algoritmaları, laparoskopik cerrahide elektro-koter kullanımından kaynaklanan ameliyat içi dumanın (surgical smoke) gerçek zamanlı temizlenmesine uyarlanır.
* **Klinik Kısıt:** Optik zincirin 5–10 mm trokar çapına sığacak şekilde minyatürize edilmesi ve $134^\circ\text{C}$ buhar otoklav sterilizasyon döngülerine karşı hermetik sızdırmazlık (sapphire pencere / lazer kaynak) sağlanması gerekir.

### 2.3. Hassas Servo Aktüatörler / Gimbal / Jiroskoplar → Haptik Cerrahi Robotlar ve Aktif Protezler
* **Kinematik ve Stabilizasyon:** Zırhlı araçlardaki stabilize silah kuleleri ve elektro-optik gimballerde kullanılan boşluksuz (zero-backlash) harmonik redüktörler, yüksek çözünürlüklü optik enkoderler ve fiber optik/MEMS jiroskoplar; cerrahi robotlarda **Uzaktan Hareket Merkezi (RCM — Remote Center of Motion)** kısıtını milimetrenin altında hassasiyetle koruyan kol eklemlerine dönüşür.
* **Fizyolojik Titreme Bastırma ve Haptik Geri Bildirim:** Atış kontrol sistemlerindeki mekanik titreşim sönümleme filtreleri, cerrah elindeki $6\text{ – }12\text{ Hz}$ aralığındaki fizyolojik titremeyi (tremor) süzerek mikro-cerrahi (beyin, göz, damar) hassasiyetini artırır; $1\text{ kHz}$ hızındaki tork sensörü döngüleri ise dokunun sertliğini cerrahın konsoluna iletir.
* **Aktif Biyonik Protezler:** Düşük ağırlıklı yüksek tork yoğunluklu fırçasız DC (BLDC) servo motorlar ve IMU tabanlı yürüyüş fazı kestirimi, ampute bireyler için akıllı diz/bilek protezlerine ve dış iskelet (exoskeleton) rehabilitasyon sistemlerine aktarılır.

### 2.4. Gömülü RTOS ve Aviyonik Güvenlik (DO-178C) → IEC 62304 Hayat Kritik Tıbbi Yazılım
* **Deterministik Bölümlendirme (Partitioning):** Aviyonik görev bilgisayarlarında kullanılan **ARINC 653** zaman ve bellek izolasyonu mimarisi, bir tıbbi cihazda kullanıcı arayüzü (GUI) veya ağ yığını çökse dahi solunum/infüzyon kontrol döngüsünün kesintisiz çalışmasını garanti eder.
* **Bağımsız İzleme Mimarisi (Monitor-Actuator):** Uçuş kontrol sistemlerindeki çift kanallı doğrulama mantığı, radyoterapi doz kontrolü ve kalp-akciğer makinelerinde birincil işlemcinin komutlarını bağımsız bir güvenlik denetleyicisiyle (watchdog / safety PLC) çapraz kontrol etmek için kullanılır.
* **Doğrulama Zinciri:** DO-178C DAL-A/B projelerinde oturmuş olan gereksinim izlenebilirliği, statik kod analizi (MISRA C/C++) ve değiştirilmiş koşul/karar kapsamı (MC/DC) süreçleri, **IEC 62304 Sınıf C** sertifikasyon süresini ciddi biçimde kısaltır.

### 2.5. Uç Yapay Zeka (Edge-AI) / Sensör Füzyonu → Tümör Segmentasyonu ve Otonom Triyaj
* **Otomatik Hedef Tanımadan (ATR) Lezyon Tespitine:** İHA/SİHA platformlarında kısıtlı güç zarfında (10–30 W) çalışan gerçek zamanlı nesne tespit ve takip ağları; endoskopi sırasında gerçek zamanlı polip/tümör segmentasyonu yapan ve radyoloji görüntülerinde (BT/MR) acil beyin kanaması veya pulmoner emboli triyajı gerçekleştiren **Edge-AI** modüllerine uyarlanır.
* **Deforme Olabilen Hedef Takibi:** Hareketli hedeflerin Kalman ve parçacık filtreleriyle kestirimi, cerrahi sırasında hastanın solunum ve kalp atışına bağlı olarak yer değiştiren yumuşak dokuların dinamik takibinde (motion compensation) kullanılır.
* **Veri Egemenliği:** Veriyi harici buluta göndermeden doğrudan hastane içi cihaz üzerinde işleyen uç yapay zeka mimarisi, **KVKK Madde 6 ve 9** kapsamında özel nitelikli sağlık verilerinin yurt dışına çıkmasını engelleyerek tam veri egemenliği sağlar.

### 2.6. İleri Malzemeler / Kompozitler / Güç Elektroniği → Biyouyumlu İmplantlar ve Saha Tanısı
* **Eklemeli İmalat ve Biyouyumlu Alaşımlar:** Havacılık motor ve gövde parçalarında kullanılan lazer toz yataklı füzyon (LPBF/SLM) teknolojisi ve **Ti-6Al-4V ELI** titanyum alaşımları, kemik entegrasyonunu (osseointegration) hızlandıran gözenekli kafes yapılı kişiye özel ortopedik ve kraniyal implantların üretiminde kullanılır.
* **Radyolusent Kompozitler:** Radar soğurucu veya yüksek mukavemetli karbon fiber kompozit tecrübesi, X-Ray ışınlarını soğurmadan (radyolusent) görüntüleme imkânı sunan ameliyat masaları ve C-kollu destek yapılarına aktarılır.
* **Yüksek Verimli Güç Elektroniği ve Bataryalar:** Askeri mobil sistemlerde geliştirilen GaN/SiC yüksek frekanslı güç dönüştürücüleri kompakt mobil X-Ray jeneratörlerine; askeri standartlardaki (ASPİLSAN vb.) akıllı batarya yönetim sistemleri (BMS) ise afet/saha hastanelerindeki taşınabilir ventilatör ve defibrilatörlere güç sağlar.

---

## 3. Alt Sistem Bazında Nicel Parametre Karşılaştırması

Savunma teknolojilerinin sivil sağlık alanına aktarımı, birebir kopyalama (drop-in replacement) değil; **performans zarfının yeniden optimize edilmesi (re-scoping)** sürecidir. Askeri sistemlerde çevresel dayanıklılık ($-40^\circ\text{C}$ / $+70^\circ\text{C}$, balistik şok) ve maksimum menzil öncelikliyken, tıbbi sistemlerde **hasta güvenliği, ergonomi, sterilizasyon ve toplam sahip olma maliyeti (TCO)** belirleyicidir.

### Nicel Mühendislik Parametre Karşılaştırması

| Mühendislik Parametresi | Savunma / Havacılık Hedefi | İleri Tıbbi Cihaz (MedTech) Hedefi | Transfer Mühendisliği Yorumu |
| :--- | :--- | :--- | :--- |
| **Kontrol Döngüsü Gecikmesi** | $< 1\text{ ms}$ (Uçuş kontrol / füze güdüm) | $1\text{ – }5\text{ ms}$ (Tele-cerrahi haptik döngü) | Savunma RTOS altyapısı tıbbi gereksinimi fazlasıyla karşılar. |
| **Konumlandırma Hassasiyeti** | $10\text{ – }100\text{ }\mu\text{rad}$ (EO hedefleme gimbal) | $0{,}05\text{ – }0{,}2\text{ mm}$ (Mikro-cerrahi uç efektör) | Mekanik aktarma organları minyatürize edilerek doğrudan uyarlanır. |
| **RF / Gürültü Figürü (NF)** | $< 1{,}5\text{ dB}$ (AESA radar alıcı katı) | $< 0{,}5\text{ – }1{,}0\text{ dB}$ (MR RF ön yükselteç) | Düşük gürültülü LNA tasarımı MR görüntü çözünürlüğünü doğrudan artırır. |
| **Yazılım Güvenlik Bütünlüğü** | DAL-A (DO-178C, felaket düzeyi) | Sınıf C (IEC 62304, ölüm/ağır yaralanma) | Kod kapsamı (MC/DC) ve statik analiz araç zincirleri ortak kullanılabilir. |
| **Çalışma Sıcaklığı Aralığı** | $-40^\circ\text{C}$ ila $+70^\circ\text{C}$ (MIL-STD-810) | $+10^\circ\text{C}$ ila $+40^\circ\text{C}$ (Ameliyathane) | Çevresel zarf daraltılarak birim maliyet %30–50 oranında düşürülebilir. |
| **Kaçak Akım Limiti (Hasta)** | Geçerli değil (Şasi topraklaması) | $< 10\text{ }\mu\text{A}$ (CF tipi kalp temaslı cihaz) | Güç elektroniğinde tıbbi izolasyon bariyerinin yeniden tasarımı şarttır. |
| **Hedef Birim Maliyet Baskısı** | Düşük-Orta (Performans öncelikli) | Çok Yüksek (SGK / sigorta geri ödeme tavanı) | Askeri sınıf bileşenlerin (MIL-SPEC) endüstriyel/medikal sınıfla ikamesi gerekir. |

> [!TIP]
> **Maliyet Mühendisliği Kuralı (De-Militarization):** Savunma mühendislerinin MedTech projelerinde yaptığı en yaygın hata "aşırı mühendislik"tir (over-engineering). Ameliyathane ortamında çalışacak bir devre kartında askeri sıcaklık sınıfı seramik kılıflı bileşenler kullanmak, klinik fayda sağlamadan maliyeti 3–5 kat artırır. Başarılı Dual-Use transferi, **mimariyi koruyup bileşen sınıfını optimize etmeyi** gerektirir.

### 3.1. Sağlık Dışı Sivil Kritik Altyapı Yayılımı
Aynı altı savunma alt sistemi yalnızca tıbbi cihazlara değil, ulusal kritik altyapıların (enerji, ulaşım, afet haberleşmesi) yerlileştirilmesine de doğrudan katkı sağlar:

| Savunma Disiplini | Kritik Altyapı Uygulaması | Stratejik Dayanıklılık Katkısı |
| :--- | :--- | :--- |
| **AESA / RF / Haberleşme** | 5G/6G çekirdek baz istasyonları, afet anı mobil/uydu haberleşme | Kesintisiz ulusal iletişim ve yabancı telekom bağımlılığının kırılması |
| **Elektro-Optik / Termal** | Yüksek gerilim hatları ve boru hattı otonom arıza/sızıntı denetimi | Enerji iletiminde kestirimci bakım ve yangın erken uyarısı |
| **Hassas Servo / Jiroskop** | Raylı sistem sinyalizasyon, otonom liman vinçleri ve rüzgar türbini kontrolü | Endüstriyel otomasyonda yüksek hassasiyetli yerli hareket kontrolü |
| **Aviyonik RTOS (DO-178C)** | Nükleer santral / hidroelektrik SCADA güvenliği ve metro sinyalizasyon (EN 50128) | Kritik altyapılarda deterministik ve siber-dayanıklı kontrol yazılımı |
| **Edge-AI / Sensör Füzyonu** | Akıllı şehir trafik yönetimi, otonom araç algılama ve sınır/liman güvenliği | Gerçek zamanlı kenar işleme ile düşük gecikmeli karar desteği |
| **Güç Elektroniği / Batarya** | Şebeke ölçekli enerji depolama (BESS) ve elektrikli araç çekiş inverterleri | Enerji dönüşümünde yerli güç yarı iletkeni ve batarya ekosistemi |

> [!NOTE]
> **MOSA (Modüler Açık Sistem Mimarisi) ve Dual-Use Sinerjisi:** Savunma platformlarında benimsenen modüler açık sistem mimarisi (MOSA) ve standart donanım/yazılım arayüzleri, alt sistemlerin sivil tıbbi ve endüstriyel platformlara yeniden mühendislik maliyeti en aza indirilerek aktarılmasını hızlandırır.
> * Donanım soyutlama katmanları (HAL), aynı sensör sürücüsünün hem askeri görev bilgisayarında hem de IEC 62304 uyumlu tıbbi kontrol ünitesinde çalışmasını kolaylaştırır.
> * Ortak donanım platformları (FPGA/SoC modülleri), savunma ve sivil üretim hacimlerini birleştirerek yarı iletken tedarik riskini düşürür.

---

## 4. Mühendislik Transfer Akış Diyagramı

Aşağıdaki akış diyagramı, bir savunma alt sisteminin fikri mülkiyet (IP) değerlendirmesinden geçerek sivil bir tıbbi ürüne dönüşümündeki teknik ve yönetişim aşamalarını göstermektedir:

```mermaid
flowchart TD
    D1["Savunma Ar-Ge Çıktısı (Alt Sistem / Algoritma / Patent)"]
    D2{"İhracat Kontrolü & Gizlilik Taraması (MSB / SSB)"}
    D3["Kısıtlı Çekirdek: Yalnızca Askeri Kullanımda Kalır"]
    D4["Çift Kullanımlı (Dual-Use) Temiz Katman Ayrıştırması"]
    D5["TTO Değerleme & Patent Havuzu (IP Pool) Lisanslama"]
    D6["De-Militarization & Medikal Mimari Optimizasyonu"]
    D7["Klinik Eş-Tasarım & Regülasyon (IEC 60601 / 62304 / MDR)"]
    D8["Spin-Off / Ortak Girişim ile Küresel Ticarileşme"]
    D9["Telif (Royalty) & Sermaye Geri Dönüşü -> Yeni Savunma Ar-Ge'si"]

    D1 --> D2
    D2 -->|"Gizli / Kısıtlı"| D3
    D2 -->|"Temizlenebilir / Dual-Use"| D4
    D4 --> D5
    D5 --> D6
    D6 --> D7
    D7 --> D8
    D8 --> D9
    D9 -.->|"Finansal & Teknolojik Geri Besleme (Spin-In)"| D1
```

---

## 5. Türk Savunma Şirketleri İçin TTO ve Spin-Off Yönetişim Modeli

Türkiye'de TSKGV şirketlerinin (ASELSAN, TUSAŞ, ROKETSAN, HAVELSAN, ASPİLSAN) ve büyük özel savunma firmalarının elinde muazzam bir patent ve mühendislik birikimi mevcuttur. Ancak bu birikimin sivil sağlık ve kritik altyapı sektörlerine sistemli aktarımı için kurumsal bir **Teknoloji Transfer Ofisi (TTO) ve Spin-Off Yönetişim Çerçevesi** gereklidir.

### 5.1. Kurumsal Yapılanmanın 4 Temel Sütunu

1. **Çift Kullanımlı Patent Havuzları (Dual-Use Patent Pools) ve Modüler Lisanslama:**
   * Ana savunma şirketi, sivil kullanım potansiyeli taşıyan çekirdek algoritmaları, RF tasarımlarını ve mekanik alt sistemleri "gizli askeri katmandan" ayırarak **Dual-Use IP Havuzu**na aktarır.
   * Sivil girişimlere ve spin-off şirketlere, savunma uygulamaları hariç tutulmak kaydıyla **alan-spesifik münhasır lisans** (field-of-use exclusive license — örn. yalnızca tıbbi görüntüleme alanında) verilir.
2. **Hisse Paylaşımı (Equity Sharing) ve Mühendis Teşvik Mekanizması:**
   * Teknolojiyi geliştiren mühendislerin ve proje liderlerinin, kurulacak spin-off şirketinde **kurucu ortak / hisse opsiyonu (ESOP)** alabilmesi sağlanmalıdır.
   * **Önerilen Sermaye Yapısı:** %25–35 Ana Savunma Şirketi (IP + Test Altyapısı katkısı), %25–35 Girişim Sermayesi / Stratejik MedTech Yatırımcısı (Nakit + Küresel Satış Ağı), %20–30 Kurucu Mühendis & Klinik Ekip, %10–20 Kamu / Teknoloji Fonu.
   * Başarısızlık durumunda mühendisin ana savunma şirketindeki kıdemiyle geri dönebilmesini sağlayan **"Güvenli Dönüş (Safe-Return / Sabbatical)"** politikası, risk alma iştahını dramatik biçimde artırır.
3. **Ortak Test, Sertifikasyon ve Üretim Altyapısına Erişim:**
   * Spin-off şirketleri, sıfırdan milyonlarca dolarlık EMC/EMI odası, çevresel test laboratuvarı veya temiz oda (cleanroom) kurmak yerine; ana savunma şirketinin mevcut test altyapısını **hizmet alımı veya hisse karşılığı (infrastructure-for-equity)** kullanmalıdır.
4. **İhracat Kontrolü (Export Control) ve Güvenlik Duvarı (Firewall) Uyumluluğu:**
   * Savunma şirketlerinden ayrılan sivil ürünlerin uluslararası pazarlarda **ITAR / EAR** benzeri ihracat kısıtlarına veya milli güvenlik sızıntılarına takılmaması için tasarım aşamasında **"Temiz Oda (Clean-Room) Ayrıştırması"** uygulanmalıdır.
   * Askeri kriptografi, taktik veri bağı (Link-16 / yerli veri bağı) veya sınıflandırılmış radar dalga biçimleri sivil kod tabanından tamamen arındırılmalı; MSB ve SSB kontrol listelerine göre **Dual-Use Sınıflandırma Belgesi** sürecin başında alınmalıdır.

### 5.2. Yönetişim Modellerinin Karşılaştırmalı Analizi

| Yönetişim Kriteri | Kurum İçi İş Birimi (Mevcut Ağırlıklı Model) | Bağımsız Spin-Off + TTO Lisanslama (Önerilen Model) |
| :--- | :--- | :--- |
| **Karar Alma ve İterasyon Hızı** | Yavaş (Savunma ihale ve güvenlik bürokrasisi) | Yüksek (Klinik geri bildirime göre çevik sprintler) |
| **Yatırım ve Sermaye Erişimi** | Sadece şirket öz kaynakları ve kamu hibeleri | Küresel VC fonları, stratejik sağlık yatırımcıları, halka arz |
| **Küresel Pazarlama ve İhracat** | Savunma şirketi kimliği nedeniyle sivil hastanelerde direnç | Bağımsız MedTech markası ile EU/ABD pazarına rahat erişim |
| **Mühendis Motivasyonu** | Sabit maaş + proje primi (Sınırlı risk iştahı) | Hisse opsiyonu + ticarileşme payı (Yüksek girişimcilik) |
| **Ana Şirkete Geri Besleme (Spin-In)** | Doğrudan ama hacmi sınırlı | Yüksek hacimli sivil üretimden ucuzlayan bileşen + telif geliri |

### 5.3. Savunma TTO Performans Göstergeleri (KPI) ve Hedef Çerçevesi

Kurulacak Dual-Use TTO yapılarının kağıt üzerinde kalmaması için yıllık ölçülebilir performans hedeflerine bağlanması gerekir:

| Performans Göstergesi (KPI) | Kısa Vade (1 – 2 Yıl) | Orta Vade (3 – 5 Yıl) | Stratejik Çıktı |
| :--- | :--- | :--- | :--- |
| **Dual-Use Patent Lisanslama Oranı** | Aktif portföyün %5'i | Aktif portföyün %15–20'si | Atıl askeri patentlerin ekonomiye kazandırılması |
| **Spin-Off Şirketleşme Sayısı** | Yılda 2–3 MedTech/Kritik Altyapı girişimi | 10+ ölçeklenmiş bağımsız şirket | Savunma dışı yüksek teknoloji ihracat tabanı |
| **Dış Yatırım Kaldıracı (VC / Stratejik)** | 1:1 (Kamu/Ana şirket başına özel sermaye) | 1:3 ve üzeri | Savunma bilançosuna yük olmadan büyüme |
| **Sertifikasyon Süresi (PoC → CE/MDR)** | < 36 ay (Sınıf IIb cihazlar) | < 24 ay (Ortak test altyapısı ile) | Küresel pazara zamanında giriş (Time-to-Market) |
| **Sivil & İhracat Gelir Payı** | Toplam cironun %5'i | Toplam cironun %15–20'si | Döngüsel savunma bütçelerine karşı finansal direnç |

### 5.4. İhracat Kontrolü ve Dual-Use Uyumluluk Kontrol Listesi
Türk savunma şirketlerinden doğan MedTech ve kritik altyapı spin-off'larının küresel pazarlarda hukuki veya jeopolitik engele takılmaması için aşağıdaki dört aşamalı uyumluluk kapısı (compliance gate) zorunlu tutulmalıdır:
1. **Wassenaar Düzenlemesi ve Ulusal Kontrol Listesi Taraması:** Sivil ürüne aktarılacak yüksek hassasiyetli jiroskop, termal dedektör (FPA) veya GaN RF amplifikatörünün **Wassenaar Çift Kullanımlı Mallar Listesi** eşiklerinin (örn. piksel aralığı, bant genişliği, sapma oranı) altında kalacak şekilde donanımsal/yazılımsal olarak sınırlandırılması.
2. **Temiz Oda (Clean-Room) Kod ve Donanım Ayrıştırması:** Askeri gizlilik dereceli kriptografi kütüphaneleri, elektronik harp karşı-tedbir algoritmaları ve taktik veri bağı arayüzlerinin sivil depolardan (repository) tamamen ayrılması; sivil ürünün bağımsız bir konfigürasyon yönetimi altında derlenmesi.
3. **Yabancı Alt Bileşen (ITAR-Free) Bağımsızlığı:** Sivil tıbbi cihazda kullanılacak kritik bileşenlerde üçüncü ülke ihracat lisansına (ABD ITAR / EAR) tabi parça bulunmaması; böylece hedef ihracat pazarlarında politik ambargo riskinin sıfırlanması.
4. **Kişi Güvenlik Belgesi ve Akademik İş Birliği Esnekliği:** Spin-off şirketlerinin fiziksel yerleşkelerinin ve ağlarının ana savunma tesisinin "gizli bölgelerinden" ayrıştırılması; böylece yabancı klinik danışmanların, üniversite hastanelerinin ve uluslararası onaylanmış kuruluş (Notified Body) denetçilerinin sorunsuz erişiminin sağlanması.

> [!IMPORTANT]
> **Spin-Off'tan Spin-In'e Döngüsel Üstünlük:** Başarılı bir Dual-Use ekosistemi tek yönlü değildir. Sivil sağlık pazarında on binlerce adet satılan bir sensör, kenar yapay zeka (Edge-AI) çipi veya minyatür aktüatör; ölçek ekonomisi sayesinde ucuzlayıp olgunlaşarak tekrar savunma platformlarına geri döner (**Spin-In**). Bu döngü, hem savunma bütçesinin yükünü hafifletir hem de ülkenin yüksek teknoloji ihracat tabanını genişletir.

---

[← Ana Sayfa](../README.md) | [← ASELSAN ve Küresel Cerrahi Robotik](./aselsan-ve-kuresel-cerrahi-robotik.md)
