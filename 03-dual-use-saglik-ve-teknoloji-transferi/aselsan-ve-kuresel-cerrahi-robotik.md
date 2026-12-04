[← Ana Sayfa](../README.md) | [Savunmadan Sivile Mühendislik Matrisi →](./savunmadan-sivile-muhendislik-matrisi.md)

# 🏥 ASELSAN ve Küresel Cerrahi Robotik: Savunmadan Sağlığa Dual-Use Teknoloji Transferi

Savunma ve havacılık sanayii ile ileri tıbbi cihaz (MedTech) sektörü; dışarıdan bakıldığında birbirinden tamamen kopuk iki endüstri gibi görünse de, sistem mühendisliği ve güvenilirlik (reliability) mimarisi açısından aynı mühendislik çekirdeğini paylaşır. Bu doküman, savunma sanayiinden Sınıf IIb ve Sınıf III tıbbi cihazlara uzanan **Dual-Use (Çift Kullanım)** teknoloji transferinin stratejik ekonomisini, küresel cerrahi robotik soy ağaçlarını, **ASELSAN Sağlık Sistemleri** merkezli Türkiye ekosistemini ve askeri standartlardan klinik sertifikasyona geçişteki regülasyon darboğazlarını incelemektedir.

---

## 1. Savunmadan MedTech'e Geçişin Stratejik Ekonomisi

Yüksek güvenilirlik gerektiren askeri platformlar (uçuş kontrol sistemleri, aktif faz dizinli radarlar, elektro-optik hedefleme podları) ile hayat kritik tıbbi cihazlar (**Sınıf IIb / Sınıf III**: cerrahi robotlar, MR görüntüleme sistemleri, kalp-akciğer makineleri, ventilatörler) arasında yapısal bir mühendislik eşbiçimliliği (isomorphism) bulunur.

> [!IMPORTANT]
> **Neden Savunma Mühendisliği Doğal Olarak MedTech'e Evrilir?**
> * **Sıfır Hata Toleransı (Zero-Failure Tolerance):** Bir savaş uçağının fly-by-wire sistemindeki mikrosaniyelik determinizm gereksinimi ile bir cerrahi robotun tele-operasyon kolundaki gecikme/titreşim bastırma gereksinimi aynı kontrol teorisine dayanır.
> * **Batık Ar-Ge Maliyetinin Amortismanı (Sunk R&D Amortization):** Savunma bütçeleriyle finanse edilen temel fizik, sensör, kriyojenik soğutma ve yarı iletken Ar-Ge'si, sivil pazarda ölçeklenerek birim maliyetleri düşürür ve döngüsel savunma bütçelerine karşı finansal tampon (counter-cyclical revenue) oluşturur.
> * **Yüksek Giriş Bariyerleri:** Sınıf III tıbbi cihaz pazarı, sıradan tüketici elektroniği firmalarının aşamayacağı çok disiplinli sistem entegrasyonu, EMC/EMI uyumluluğu ve uzun soluklu doğrulama (V&V) kültürü gerektirir. Savunma ana yüklenicileri bu disipline doğuştan sahiptir.

| Stratejik Boyut | Savunma ve Havacılık Sanayii | İleri Tıbbi Cihazlar (Sınıf IIb / III) | Dual-Use Sinerji Etkisi |
| :--- | :--- | :--- | :--- |
| **Geliştirme Döngüsü** | 7 – 15 yıl (Uzun vadeli Ar-Ge) | 5 – 10 yıl (Klinik + Regülasyon) | Sabırlı sermaye ve uzun soluklu sistem mühendisliği uyumu |
| **Üretim Hacmi / Değer** | Düşük-orta hacim, çok yüksek birim değer | Orta hacim, yüksek birim değer + sarf geliri | Esnek yüksek hassasiyetli üretim hatlarının ortak kullanımı |
| **Güvenilirlik Hedefi** | Görev kritik ($10^{-7}$ – $10^{-9}$ hata/saat) | Hayat kritik (ISO 14971 risk yönetimi) | Yedekli (redundant) donanım/yazılım mimarisi transferi |
| **Tedarik Zinciri Riski** | İhracat kısıtlamaları, ambargo kırılganlığı | Tekelleşmiş küresel OEM bağımlılığı | Yerli kritik alt bileşenlerle (RF, sensör, aktüatör) stratejik özerklik |

### Birim Ekonomi ve Tekrarlayan Gelir (Razor-and-Blade) Kaldıracı
Savunma sanayii gelirleri genellikle kilometre taşı (milestone) bazlı proje sözleşmelerine ve sınırlı ömür devri lojistik desteğine dayanır. Buna karşılık cerrahi robotik ve ileri görüntüleme sistemlerinde ticari sürdürülebilirlik, donanım satışından çok **tekrarlayan gelir (recurring revenue)** mimarisine oturur:
* **Sermaye Ekipmanı vs. Sarf Malzemesi:** Küresel lider Intuitive Surgical'ın yıllık gelirlerinin **%75'inden fazlası**, tek veya sınırlı kullanımlık cerrahi enstrümanlar, steril örtüler (drapes) ve yıllık bakım-kalibrasyon sözleşmelerinden elde edilmektedir.
* **Savunma Bütçelerine Karşı Finansal Tampon:** Jeopolitik konjonktüre bağlı olarak dalgalanan askeri tedarik bütçelerinin aksine, demografik yaşlanma ve kronik hastalık artışı nedeniyle sağlık harcamaları yapısal ve sürekli büyüme gösterir. Dual-Use portföyü, savunma şirketlerinin Ar-Ge mühendislik kadrolarını barış dönemlerinde de tam kapasiteyle ve kârlı biçimde ayakta tutar.

---

## 2. Küresel Cerrahi Robotik ve MedTech Soy Ağaçları

Küresel ölçekte bugün hastanelerde standart haline gelen birçok ileri tıbbi sistem, doğrudan askeri Ar-Ge ajanslarının veya savunma-havacılık devlerinin çekirdek teknolojilerinden doğmuştur.

### 🇺🇸 ABD: DARPA Tele-Cerrahi → SRI International → Intuitive Surgical (da Vinci)
* **Askeri Köken:** 1980'lerin sonunda **DARPA** ve ABD Ordusu Tıbbi Araştırma Komutanlığı (USAMRMC), cephedeki yaralı askerlere cerrahı ateş hattına sokmadan zırhlı bir araç (MEDFAST) içinden uzaktan müdahale edebilmek için **Telepresence Surgery** (Tele-varlık Cerrahisi) programını başlattı.
* **Teknoloji Geliştirme:** Araştırma yüklenicisi **SRI International**, NASA Ames Araştırma Merkezi'nin sanal gerçeklik (VR) ve stereoskopik görselleştirme algoritmalarını, kuvvet geri bildirimli (haptic) manipülatörlerle birleştirerek ilk tele-cerrahi prototipini geliştirdi.
* **Ticarileşme (Spin-off):** 1995 yılında Frederic Moll ve ekibi, SRI International'dan ilgili patentleri lisanslayarak **Intuitive Surgical** şirketini kurdu. Askeri saha koşulları yerine sivil ameliyathanelerdeki minimal invaziv laparoskopiye odaklanan şirket, 2000 yılında FDA onayı alan **da Vinci Cerrahi Sistemi** ile küresel cerrahi robotik pazarında mutlak hakimiyet kurdu.

### 🇯🇵 Japonya: Kawasaki Heavy Industries & Sysmex → Hinotori; Mitsubishi Electric
* **Askeri ve Havacılık Kökeni:** Japonya'nın ağır savunma, denizaltı, füze ve havacılık devi **Kawasaki Heavy Industries (KHI)**, on yıllardır biriktirdiği yüksek hassasiyetli endüstriyel/havacılık robotik kol, harmonik redüktör ve servo kontrol teknolojilerini sağlık alanına aktarmak üzere tıbbi teşhis devi Sysmex ile **Medicaroid** ortak girişimini kurdu.
* **Ürünleşme:** 2020'de Japonya'da onaylanan **Hinotori Surgical Robot System**, 8 eksenli kompakt robotik kollarıyla insan kolunun kinematik esnekliğini taklit ederek da Vinci'nin küresel tekeline ilk ciddi Asya alternatifini oluşturdu.
* **Hassas Mekatronik Ekosistemi:** Savunma radarları ve uydu sistemleri üreten **Mitsubishi Electric**, yüksek hızlı servo sürücüleri, hassas lazer işleme ve parçacık ışını (proton/karbon iyon) radyoterapi sistemleriyle savunma-sağlık sinerjisinin bir diğer ayağını oluşturmaktadır.

### 🇮🇱 İsrail: Elbit / Rafael Elektro-Optik → Given Imaging (PillCam) & Mazor Robotics
* **Askeri Köken:** İsrail'in füze ve elektro-optik devi **Rafael** bünyesinde güdümlü mühimmatların arayıcı başlıkları (seeker heads) için minyatür optik sensörler ve kablosuz görüntü iletimi üzerine çalışan mühendis Gavriel Iddan, bu mimariyi insan sindirim sistemine uyarlama fikrini geliştirdi.
* **Spin-off Başarıları:**
  * **Given Imaging (PillCam):** Füze arayıcı başlığındaki minyatür CMOS kamera, ASIC görüntü sıkıştırma ve düşük güçlü RF verici mimarisi yutulabilir **kapsül endoskopi** cihazına dönüştü (2014'te Covidien/Medtronic tarafından satın alındı).
  * **Mazor Robotics:** İsrail savunma ekosisteminin minyatür aktüatör, 6 serbestlik dereceli (6-DOF) paralel kinematik (Stewart platformu) ve askeri navigasyon birikimi, omurga ve beyin cerrahisinde milimetrik vida yerleştirme sağlayan robotik kılavuz sistemlerine (Mazor X) aktarıldı (2018'de Medtronic tarafından 1,64 milyar dolara satın alındı).

### 🇪🇺 Avrupa: DLR (Alman Havacılık ve Uzay Merkezi) MiroSurge → Medtronic Hugo / Avatera
* **Uzay ve Havacılık Kökeni:** Almanya'nın ulusal havacılık ve uzay araştırma merkezi **DLR (Deutsches Zentrum für Luft- und Raumfahrt)**, Uluslararası Uzay İstasyonu (ISS) ve yörünge içi uydu servis görevleri için geliştirdiği hafif, tork sensörlü robotik kol teknolojisini (LWR — Lightweight Robot) cerrahi alana uyarlayarak **MiroSurge** platformunu oluşturdu.
* **Endüstriyel Yayılım:** DLR'ın esnek empedans kontrolü, çarpışma algılama ve tork geri bildirimi mimarisi; önce KUKA LBR Med platformuna, ardından **Medtronic Hugo RAS** ve Alman **Avatera** cerrahi robot sistemlerinin kinematik ve yazılım soy ağacına doğrudan temel teşkil etti.

| Ülke | Askeri / Uzay Kökeni | Teknoloji Çekirdeği | Sivil MedTech Çıktısı | Ticarileşme Modeli |
| :--- | :--- | :--- | :--- | :--- |
| **ABD** | DARPA / NASA Ames / SRI | Tele-operasyon, 3D stereoskopi, kinematik | Intuitive Surgical (da Vinci) | Lisanslama + VC destekli Spin-off |
| **Japonya** | Kawasaki Heavy Industries | 8-eksen hassas servo kollar, redüktör | Medicaroid (Hinotori) | Savunma Devi + MedTech Ortak Girişimi (JV) |
| **İsrail** | Rafael / Elbit / Technion | Füze arayıcı optiği, RF, 6-DOF navigasyon | PillCam, Mazor Robotics | Devlet kuluçkası + Küresel çıkış (M&A) |
| **Avrupa** | DLR (Alman Uzay Merkezi) | Uzay manipülatörü, tork/empedans kontrolü | MiroSurge → Medtronic Hugo / Avatera | Kamu Ar-Ge enstitüsü patent transferi |
| **Türkiye** | ASELSAN / TSKGV Ekosistemi | AESA RF, elektro-optik, jiroskop, RTOS | X-Ray, MR, Kalp-Akciğer, Cerrahi Robot | Kurum içi iş birimi + Klinik eş-tasarım |

---

## 3. Türkiye Vakası: ASELSAN Sağlık Sistemleri ve Yerli Ekosistem

Türkiye'de savunmadan sağlığa teknoloji transferinin lokomotifi, 2010'lu yılların ikinci yarısında kurumsal bir stratejiye dönüştürülen **ASELSAN Sağlık Sistemleri** yapılanması ve savunma KOBİ'lerinin (Biosys, Baykar, Arçelik vb. konsorsiyum tecrübesi dahil) oluşturduğu ekosistemdir. Türkiye'nin yılda milyarlarca doları bulan yüksek teknolojili tıbbi cihaz ithalat faturasını azaltmak ve stratejik sağlık özerkliğini tesis etmek, bu yönelimin temel politik-ekonomik gerekçesidir.

### ASELSAN'ın Çekirdek Teknoloji Transfer Alanları
1. **Görüntüleme Sistemleri (X-Ray ve Mobil Dijital Radyografi):**
   * Savunma alanındaki yüksek gerilim güç kaynakları (radar vericileri), elektro-optik dedektör arayüzleri ve gerçek zamanlı görüntü iyileştirme algoritmaları **Mobil Dijital Röntgen (ADR-M100)** ve C-kollu floroskopi sistemlerine aktarılmıştır. Düşük radyasyon dozuyla yüksek kontrast sağlayan görüntü işleme zinciri, askeri termal/EO hedef tespit filtrelerinden beslenmektedir.
2. **Manyetik Rezonans (MR) Görüntüleme — Süperiletken Mıknatıs ve RF Bobin Mühendisliği:**
   * 1.5 Tesla ve üzeri MR sistemlerinin en kritik alt bileşenleri olan **süperiletken mıknatıs tasarımı**, kriyojenik soğutma yönetimi, gradyan yükselteçler ve çok kanallı **RF alıcı/verici bobinleri**; ASELSAN'ın AESA radar T/R (Transmit/Receive) modülleri, yüksek güçlü RF amplifikatörleri ve elektromanyetik modelleme yetkinliğinin doğrudan sivil izdüşümüdür.
3. **Yaşam Destek Sistemleri (Kalp-Akciğer Makinesi ve Solunum Cihazı):**
   * Açık kalp ameliyatlarında dolaşım ve oksijenasyonu devralan **Kalp-Akciğer Makinesi**; yüksek hassasiyetli peristaltik pompa motor kontrolü, çoklu sensör füzyonu (basınç, sıcaklık, hava kabarcığı dedeksiyonu) ve arıza-güvenli (fail-safe) gömülü RTOS mimarisi gerektirir.
   * COVID-19 pandemisinde **Biosys – Baykar – ASELSAN – Arçelik** iş birliğiyle haftalar içinde seri üretime geçirilen yerli yoğun bakım ventilatörü (**Sahra / Biyovent**), savunma sanayiinin hızlı sistem entegrasyonu ve tedarik zinciri mobilizasyon kabiliyetinin en somut saha kanıtı olmuştur.
4. **Hekimlerle Eş-Tasarlanan (Clinician Co-Designed) Cerrahi Robotik:**
   * Askeri stabilize silah kuleleri (SARP) ve elektro-optik gimbal sistemlerinden elde edilen **mikro-radian hassasiyetli servo kontrol**, jiroskopik dengeleme, geri tepme/titreşim sönümleme ve optik takip teknolojileri; üniversite hastaneleri ve cerrahlarla ameliyathane ortamında birlikte tasarlanan yerli cerrahi robotik platformlarına aktarılmaktadır.

### Yerli Savunma-Sağlık Ekosistemi Ürün ve Yetkinlik Haritası

| Sistem / Ürün Grubu | Öncü Aktörler | Savunma Teknoloji Kökeni | Tıbbi Cihaz Sınıfı | Stratejik İthalat İkamesi Etkisi |
| :--- | :--- | :--- | :--- | :--- |
| **Mobil Dijital Röntgen (ADR-M100)** | ASELSAN | Yüksek gerilim radar güç kaynağı, EO görüntü işleme | Sınıf IIb | Kamu hastaneleri mobil radyografi ihtiyacında yerlileşme |
| **1.5T MR Sistemi & RF Bobinleri** | ASELSAN + Bilkent UMRAM | AESA RF amplifikatör, kriyojenik/manyetik modelleme | Sınıf IIb | En yüksek birim maliyetli tıbbi görüntüleme kaleminde özerklik |
| **Kalp-Akciğer Makinesi** | ASELSAN | Hassas motor/akış kontrolü, gömülü RTOS, sensör füzyonu | Sınıf IIb / III | Açık kalp cerrahisinde kritik yaşam destek tedarik güvenliği |
| **Yoğun Bakım Ventilatörü (Biyovent)** | Biosys – Baykar – ASELSAN – Arçelik | Hızlı sistem entegrasyonu, pnömatik valf kontrolü | Sınıf IIb | Kriz anında seri üretim mobilizasyonu ve 30+ ülkeye ihracat |
| **Otomatik Eksternal Defibrilatör (OED)** | ASELSAN | Yüksek güvenilirlikli güç elektroniği, sinyal sınıflandırma | Sınıf IIb / III | Kamusal alan acil müdahale altyapısında yerli standart |
| **Cerrahi Robotik Platformlar** | ASELSAN + Üniversite Hastaneleri | Gimbal stabilizasyon, 6-DOF servo, 3D optik takip | Sınıf IIb / III | Yüksek sarf bağımlılığı yaratan yabancı robot tekeline alternatif |

> [!NOTE]
> **Klinik Eş-Tasarım (Clinician Co-Design) İlkesi:** Savunma mühendisleri askeri isterleri (SRS) teknik şartnamelerden okumaya alışkındır; ancak cerrahi robotikte ergonomik iş akışı, sterilizasyon (draping) süresi ve doku hissi yalnızca sahadaki cerrahların tasarım döngüsüne ilk günden dahil edilmesiyle optimize edilebilir.

---

## 4. Savunmadan MedTech'e Geçiş Hattı ve TRL / CRL İlerlemesi

Savunma projelerinde olgunluk yalnızca **TRL (Teknoloji Hazırlık Seviyesi)** ile ölçülürken, tıbbi cihazlarda paralel olarak **CRL (Klinik Hazırlık Seviyesi)** ve **RRL (Regülasyon Hazırlık Seviyesi)** eşiklerinin de aşılması zorunludur.

```mermaid
flowchart LR
    subgraph SAVUNMA ["Savunma Ar-Ge Çekirdeği (TRL 4-7)"]
        A1["AESA RF / Güç Elektroniği"]
        A2["Elektro-Optik / Gimbal / Servo"]
        A3["Aviyonik RTOS / DO-178C"]
    end

    subgraph ADAPTASYON ["Dual-Use Mühendislik Adaptasyonu"]
        B1["Biyouyumluluk & Sterilizasyon Tasarımı"]
        B2["IEC 60601 Elektriksel Güvenlik & EMC"]
        B3["IEC 62304 Yazılım & ISO 14971 Risk Analizi"]
    end

    subgraph KLINIK ["Klinik & Regülasyon Hattı (CRL 1-9)"]
        C1["Pre-Klinik / Kadavra & Hayvan Testleri"]
        C2["Çok Merkezli İnsan Klinik Araştırmaları"]
        C3["CE (EU MDR) / FDA 510(k)-PMA / TİTCK Onayı"]
    end

    subgraph TİCARİ ["Ticarileşme & Ölçeklenme"]
        D1["Spin-off / JV Yapılanması"]
        D2["Hastane Satın Alma & Sarf Gelir Modeli"]
    end

    A1 --> B2
    A2 --> B1
    A3 --> B3
    B1 --> C1
    B2 --> C1
    B3 --> C1
    C1 --> C2
    C2 --> C3
    C3 --> D1
    D1 --> D2
```

### TRL – CRL Eşleşmeli Olgunluk Matrisi

```mermaid
flowchart TD
    S1["TRL 1-3 / CRL 1-2: Temel Savunma Teknolojisinin Tıbbi Kavram Kanıtı (PoC)"]
    S2["TRL 4-5 / CRL 3-4: Laboratuvar Prototipi, Fantom & Pre-Klinik Doğrulama"]
    S3["TRL 6-7 / CRL 5-6: Tasarım Dondurma, IEC 60601 Tip Testleri, İlk İnsan Kullanımı (FIH)"]
    S4["TRL 8 / CRL 7-8: Pivotal Klinik Çalışmalar & Teknik Dosya (MDR / PMA) Başvurusu"]
    S5["TRL 9 / CRL 9: Seri Üretim, Piyasa Sonrası Gözetim (PMS) & Küresel İhracat"]

    S1 --> S2 --> S3 --> S4 --> S5
```

---

## 5. Regülasyon, Sertifikasyon ve Ticarileşme Darboğazları

Savunma şirketlerinin MedTech alanında karşılaştığı en büyük zorluk teknoloji üretmek değil, **askeri standart rejiminden tıbbi regülasyon rejimine** ve **devlet-alıcı (monopson) kültüründen rekabetçi hastane pazarına** geçiş yapmaktır.

### Standartlar Arası Çeviri Haritası

| Alan | Askeri / Havacılık Standardı | Tıbbi Cihaz Karşılığı | Kritik Farklılık ve Darboğaz |
| :--- | :--- | :--- | :--- |
| **Çevresel & Mekanik** | MIL-STD-810H | IEC 60601-1 (Mekanik / Termal) | Askeri şok/titreşim yerine hasta temas sıcaklığı, sterilizasyon ve biyouyumluluk (ISO 10993) öne çıkar. |
| **Elektromanyetik (EMC)** | MIL-STD-461G | IEC 60601-1-2 | Yoğun bakım ve ameliyathanede diğer yaşam destek cihazlarıyla etkileşimsizlik ve kaçak akım ($\mu$A seviyesi) limitleri kritiktir. |
| **Yazılım Güvenliği** | DO-178C / MIL-STD-498 | IEC 62304 | Yazılım güvenlik sınıfları (A, B, C); SOUP (bilinmeyen kökenli yazılım) yönetimi ve siber güvenlik yamalarının klinik onay süreci. |
| **Kalite Yönetimi** | AS9100 / AQAP-2110 | ISO 13485 + ISO 14971 | Tasarım Geçmişi Dosyası (DHF), klinik değerlendirme raporu (CER) ve piyasa sonrası gözetim (PMS/Vigilance) zorunluluğu. |
| **Pazara Arz Onayı** | SSB / Kuvvet Kabul Testi | EU MDR (CE) / FDA 510(k) veya PMA | Sınıf III cihazlarda Onaylanmış Kuruluş (Notified Body) kuyrukları ve çok merkezli klinik deney maliyetleri 15–50 milyon USD bandına çıkabilir. |

### Klinik Araştırma ve Regülasyon Yolu Karşılaştırması
Bir savunma alt sisteminin kliniğe çıkışında seçilecek regülasyon patikası, takvim ve sermaye ihtiyacını doğrudan belirler:
* **FDA 510(k) (Eşdeğerlik Yolu):** Pazarda halihazırda onaylı bir "predicate" (öncül) cihaza teknik ve klinik eşdeğerlik kanıtlanabiliyorsa (örn. yeni bir dijital röntgen veya mevcut laparoskopik robot mimarisine yakın modül) süreç görece kısa (12–24 ay) ve düşük maliyetlidir.
* **FDA PMA (Premarket Approval) & EU MDR Sınıf III:** Tamamen yeni çalışma mekanizmasına sahip veya yüksek riskli (kalp-akciğer, otonom cerrahi müdahale) cihazlarda çok merkezli, kontrollü insan klinik araştırmaları (IDE / MDR Annex XV) zorunludur. Bu aşama 3–6 yıl sürer ve cihaz piyasaya sürüldükten sonra da **PMCF (Piyasa Sonrası Klinik Takip)** yükümlülüğü devam eder.
* **Klinik Etik ve Sorumluluk (Liability) Farkı:** Askeri projelerde operasyonel risk kullanıcı kuvvetin doktrini kapsamındayken, tıbbi cihazlarda ürün sorumluluğu (product liability) doğrudan üreticiye aittir. Bu nedenle **ISO 14971** kapsamında yapılan hata türü ve etkileri analizi (FMEA) ile **IEC 62366** kullanılabilirlik mühendisliği (insan hatasını önleyici arayüz tasarımı) hukuki ve klinik açıdan vazgeçilmezdir.

### Ticarileşme ve Spin-Off Modelleri
* **Kurum İçi İş Birimi (In-House BU) Riski:** Savunma şirketlerinin yüksek genel gider (overhead) oranları, güvenlik soruşturması süreçleri ve uzun ihale döngüleri; sivil tıbbi cihazların fiyat rekabetçiliğini ve hızlı yazılım güncelleme çevikliğini zedeler.
* **Optimal Model — Spin-Off / Ortak Girişim (JV):** Çekirdek Ar-Ge ve kritik alt bileşenler (RF bobin, aktüatör, sensör) ana savunma şirketi tarafından üretilirken; klinik doğrulama, küresel satış ağı, 7/24 hastane teknik servisi ve sarf malzeme (razor-and-blade) iş modeli **bağımsız bir MedTech spin-off şirketi** üzerinden yürütülmelidir.
* **Kamu Alım Garantisi ile Ölçeklenme:** Türkiye'de Sağlık Bakanlığı ve Şehir Hastaneleri alımlarında **yerli yenilikçi ürün alım garantisi (innovation procurement)** ve TİTCK/SGK geri ödeme listesine hızlı entegrasyon mekanizmaları, yerli MedTech spin-off'larının ilk referans hastane engelini aşmasını sağlayacaktır.

> [!WARNING]
> **Ticari Sürdürülebilirlik Eşiği:** Cerrahi robotik ve MR gibi sermaye yoğun tıbbi sistemlerde yalnızca yurt içi kamu hastanesi (DMO / Sağlık Bakanlığı) alımlarıyla Ar-Ge yatırımı geri döndürülemez. Tasarımın ilk gününden itibaren **EU MDR** ve **FDA** uyumluluğu hedeflenerek küresel ihracat ölçeğine ulaşmak şarttır.

---

[← Ana Sayfa](../README.md) | [Savunmadan Sivile Mühendislik Matrisi →](./savunmadan-sivile-muhendislik-matrisi.md)
