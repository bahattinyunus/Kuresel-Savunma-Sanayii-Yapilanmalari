[← Ana Sayfa](../README.md) | [← Yazılım Tanımlı Savunma ve Otonom Sürüler](./yazilim-tanimli-savunma-ve-otonom-suruler.md)

# ⚖️ Savunma Sanayiinde Yapay Zeka Yönetişimi, V&V Sertifikasyonu ve Bilişsel Güvenlik

Yazılım Tanımlı Savunma (SDD) ve otonom sürülerin muharebe sahasına girmesi, yalnızca taktik bir dönüşüm değil; **komuta sorumluluğu**, **uluslararası insancıl hukuk (IHL)**, **emniyet kritik yazılım sertifikasyonu (V&V)** ve **hasım yapay zeka güvenliği (Adversarial ML)** eksenlerinde derin bir mühendislik ve yönetişim sınavıdır. Geleneksel deterministik aviyonik sistemlerde her girdinin çıktısı matematiksel olarak önceden kanıtlanabilirken, derin öğrenme tabanlı askeri yapay zeka modelleri istatistiksel ve deterministik olmayan (*non-deterministic*) doğaları gereği klasik sertifikasyon ve hesap verebilirlik çerçevelerini zorlamaktadır.

> [!CAUTION]
> **Ölümcül Hata ve Hesap Verebilirlik Riski:** Sivil bir yapay zeka modelindeki %0,1'lik yanlış pozitif (*false positive*) oranı ticari bir reklam hatasına yol açarken; otomatik hedef teşhisi (**ATR**) yapan bir askeri sistemde aynı oran bir ambulansın veya sivil okul otobüsünün askeri zırhlı araç olarak sınıflandırılmasıyla geri döndürülemez bir savaş suçuna ve stratejik felakete dönüşebilir.

---

## 1. Askeri Yapay Zeka Karar Çerçeveleri: HITL, HOTL ve HOOTL

Askeri otonom sistemlerde insanın karar döngüsündeki konumu, **Anlamlı İnsan Kontrolü (MHC — Meaningful Human Control)** ilkesi etrafında üç ana mimari modelle tanımlanır:

1. **Döngü İçinde İnsan (HITL — Human-in-the-Loop):** Sistem hedefi tespit eder, sınıflandırır ve angajman çözümü üretir; ancak kinetik ateşleme emri **mutlaka** insan operatörün açık onayını (*positive authorization*) gerektirir.
2. **Döngü Üzerinde İnsan (HOTL — Human-on-the-Loop):** Sistem önceden tanımlanmış angajman kuralları (**ROE**) ve coğrafi/zamansal görev zarfı (*geofencing*) içinde hedeflere otonom olarak yönelir; insan komutan süreci denetler ve belirli bir zaman penceresi içinde **veto etme / iptal etme** (*abort/override*) yetkisine sahiptir.
3. **Döngü Dışında İnsan (HOOTL — Human-out-of-the-Loop):** Sistem konuşlandırıldıktan sonra herhangi bir insan müdahalesi, onayı veya aktif veto hattı olmaksızın hedef seçme ve imha kararını tamamen bağımsız icra eder.

### 1.1 Operasyonel Karar Çerçeveleri ve Hesap Verebilirlik Matrisi

| Boyut | HITL (Döngü İçinde) | HOTL (Döngü Üzerinde) | HOOTL (Döngü Dışında) |
| :--- | :--- | :--- | :--- |
| **İnsan Rolü** | Aktif tetikleyici ve her angajmanda onay makamı | Denetleyici, görev zarfı belirleyici ve veto otoritesi | Yalnızca ön konuşlandırma; harekât anında sıfır müdahale |
| **Tepki Süresi** | Saniyeler – Dakikalar (İnsan bilişsel gecikmesi) | Yüzlerce milisaniye – Saniyeler (Denetimli hız) | Milisaniyeler (Makine hızı / Hipersonik & CIWS hızı) |
| **Veri Bağı Bağımlılığı** | Sürekli, kesintisiz ve düşük gecikmeli C2 hattı | Kesintili C2'ye toleranslı; veto için periyodik pencere | Sıfır veri bağı (Tam DDIL / karıştırma altında çalışır) |
| **Hukuki Hesap Verebilirlik** | Net (Komutan + Operatör doğrudan sorumlu) | Paylaşımlı (Komutan + ROE tanımlayıcı + V&V otoritesi) | **Sorumluluk Boşluğu (*Accountability Gap*)** — yüksek hukuki risk |
| **Bilişsel Risk** | Aşırı yüklenme altında karar felci | **Otomasyon Yanlılığı (*Automation Bias*)** — kör onay | Kontrolsüz tırmanma (*flash war*) ve hedef sapması |
| **Kabul Edilen Kullanım** | Taarruzi SİHA angajmanları, karmaşık meskûn mahal | Çoklu sürü/CCA yönetimi, nokta hava savunma (CIWS/C-RAM) | Yalnızca savunma amaçlı ultra hızlı önleyiciler (insansız hedeflere) |

> [!NOTE]
> **Otomasyon Yanlılığı (Automation Bias) Tuzağı:** Teoride **HOTL** sistemlerde insanın veto hakkı vardır; ancak pratikte 2 saniyelik bir veto penceresinde, yapay zekânın sunduğu yüksek güven skoruna (%97) sahip bir hedefi sorgulamak insan psikolojisi için neredeyse imkânsızdır. Bu durum kâğıt üzerinde HOTL görünen bir sistemin fiilen **HOOTL** gibi çalışmasına yol açabilir.

### 1.2 Komuta Sorumluluğu ve Denetlenebilir Karar Kayıt Zinciri

Uluslararası savaş hukuku, bir silah sisteminin değil **insan komutanların** cezai ve hukuki sorumluluğunu tanır. Otonom bir sistemde "sorumluluk boşluğu" oluşmaması için hesap verebilirlik dört aşamalı bir zincirde izlenebilir kılınmalıdır:

* **Tasarım ve V&V Otoritesi:** Modelin hangi **ODD** zarfında, hangi test veri setiyle ve hangi bilinen hata oranlarıyla doğrulandığını imzalı **Model Kartı (Model Card)** ile beyan eder.
* **Harekât Komutanı:** Otonom platformun yalnızca doğrulandığı ODD içinde, belirli coğrafi/zamansal sınırlar (*geofence / time-to-live*) ve net **ROE** parametreleriyle görevlendirilmesinden sorumludur.
* **Saha Operatörü (HITL / HOTL):** Gerçek zamanlı XAI arayüzü üzerinden belirsizlik skorlarını izler, anormal davranışta veto veya güvenli iptal (*abort*) komutunu icra eder.
* **Kriptografik Karar Kara Kutusu (AI Mission Recorder):** Tıpkı havacılıktaki FDR/CVR kara kutuları gibi; sensör girdisi, model sürüm özeti (hash), XAI güven skoru, Simplex monitör durumu ve insan onay/veto zaman damgaları değiştirilemez (*tamper-evident*) biçimde kaydedilerek harekât sonrası hukuki ve teknik incelemeye (*forensic audit*) olanak tanır.

---

## 2. Uluslararası Doktrinel ve Hukuki Çerçeveler

Askeri yapay zeka yönetişimi henüz bağlayıcı tek bir küresel antlaşmaya kavuşmamış olmakla birlikte, dört ana kurumsal çerçeve küresel savunma sanayii standartlarını şekillendirmektedir:

| Çerçeve / Belge | Kurum / Kapsam | Temel İlke ve Bağlayıcılık | Teknik ve Endüstriyel Etki |
| :--- | :--- | :--- | :--- |
| **DoD Directive 3000.09 (2023 Güncellemesi)** | ABD Savunma Bakanlığı (Bağlayıcı iç direktif) | Ölümcül güç kullanımında "uygun düzeyde insan muhakemesi" (*appropriate levels of human judgment*), kıdemli yetkili incelemesi | Otonom silah sistemlerinde katı **T&E / V&V**, güvenli arıza (*fail-safe*) ve anti-tamper şartı |
| **NATO PRU (Principles of Responsible Use)** | NATO (2021/2024 AI Stratejisi — Doktrinel rehber) | 6 İlke: Hukukilik, Sorumluluk, Açıklanabilirlik/İzlenebilirlik, Güvenilirlik, Yönetilebilirlik, Önyargı Azaltma | Müttefik ortak çalışabilirliği (**STANAG**) ve NATO DIANA projelerinde zorunlu etik uyumluluk |
| **BM CCW — LAWS GGE Süreci** | Birleşmiş Milletler (Silahsızlanma müzakereleri) | Uluslararası İnsancıl Hukuk (**IHL**): **Ayrım** (sivil/asker), **Orantılılık**, **Önlem** ilkelerinin otonom sistemlere uygulanması | Tam otonom (HOOTL) anti-personel sistemlere karşı olası uluslararası kısıtlama ve iki katmanlı yaklaşım |
| **AB Yapay Zeka Yasası (EU AI Act)** | Avrupa Birliği (Bağlayıcı tüzük — Madde 2(3)) | Salt askeri ve ulusal güvenlik amaçlı sistemler kapsam **dışındadır** (*military exemption*) | **Dual-Use Kesişimi:** Sivil temel modeller, medikal/endüstriyel Edge-AI çipleri ve ticari uydu analitiği savunmaya aktarıldığında yüksek riskli (High-Risk) uyumluluk sürtünmesi doğurur |

* **Dual-Use Geçişkenliği (EU AI Act Paradoksu):** Modern savunma yapay zekâsı artık sıfırdan askeri laboratuvarlarda yazılmamakta; sivil açık kaynaklı temel modeller (LLM/VLM), ticari bilgisayarlı görü omurgaları ve sivil NPU çipleri üzerine inşa edilmektedir. Bir girişimin sivil pazarda da sattığı ikili kullanımlı (*dual-use*) bir görüntü işleme motoru, AB pazarı için **EU AI Act** şeffaflık, veri yönetişimi ve teknik dokümantasyon yükümlülüklerine tabi olmaya devam eder.

### 2.1 Uluslararası İnsancıl Hukuk (IHL) İlkelerinin Algoritmik Sınırları

BM CCW müzakerelerinin merkezinde, Cenevre Sözleşmeleri ve Ek Protokol I'de yer alan üç temel IHL ilkesinin otonom algoritmalara çevrilip çevrilemeyeceği sorusu yatar:

1. **Ayrım İlkesi (Distinction):** Askeri hedefler ile sivillerin ve sivil nesnelerin kesin biçimde ayırt edilmesi. Bilgisayarlı görü modelleri geometrik/termal imzaları sınıflandırabilir; ancak *"teslim olmakta olan bir asker"*, *"yaralı muharip"* veya *"askeri amaçla kullanılan sivil pikap"* gibi bağlamsal niyet (*intent*) ayrımlarında bağlam dışı hatalar üretmektedir.
2. **Orantılılık İlkesi (Proportionality):** Beklenen somut ve doğrudan askeri avantaj ile olası sivil kayıp/hasar (*collateral damage*) arasındaki dengenin gözetilmesi. Orantılılık matematiksel bir sabit değil, harekâtın stratejik bağlamına göre değişen **insan değer yargısıdır**; bu nedenle algoritmik olarak önceden kodlanamaz.
3. **Önlem İlkesi (Precaution):** Taarruz öncesi hedefin doğrulanması, uygun mühimmat/açı seçimi ve sivil varlığı tespit edildiğinde saldırının derhâl iptal edilmesi. Bu ilke teknik olarak platformda **kesintisiz iptal/geri çağırma (abort)** ve **kendini imha/etkisizleştirme** mekanizmalarını zorunlu kılar.

> [!WARNING]
> **İhracat ve Ortak Çalışabilirlik Boyutu:** NATO ve Batı pazarlarına otonom SİHA, dolanan mühimmat veya komuta-kontrol yazılımı ihraç eden savunma şirketleri için **NATO PRU** ve **DoD 3000.09** uyumlu V&V dokümantasyonu (Model Kartı, AI-BOM ve Simplex güvenlik kanıtları) artık yalnızca etik bir tercih değil, uluslararası ihalelere katılımın teknik ön şartı hâline gelmiştir.

---

## 3. Teknik Doğrulama ve Geçerleme (V&V) ile Sertifikasyon Çıkmazı

Havacılık ve savunmada emniyet kritik yazılımlar onlarca yıldır **DO-178C** (havacılık yazılımı), **MIL-STD-882E** (sistem güvenliği) ve **ARP4754B** standartlarıyla sertifiye edilir. Bu standartların temel varsayımı **deterministik gereksinim izlenebilirliğidir**: her satır kodun hangi gereksinimi karşıladığı ve **MC/DC** (*Modified Condition/Decision Coverage*) yapısal kapsam testini geçtiği kanıtlanır.

Ancak derin sinir ağlarında (*Deep Neural Networks*):
* Karar mantığı açık `if-else` dallarında değil, milyonlarca kayan nokta ağırlığında (parametre) gömülüdür; dolayısıyla klasik **MC/DC kod kapsamı anlamsızdır**.
* Eğitim veri setinde bulunmayan bir çevre koşulu (**OOD — Out-of-Distribution**; örneğin yoğun termal duman, olağandışı kamuflaj, yeni bir hava koşulu) modelin yüksek özgüvenle tamamen hatalı karar vermesine yol açabilir.

### 3.1 Çözüm Mimarisi: ODD Sınırlandırması, XAI ve Simplex Güvenlik Kafesi

Güncel havacılık ve savunma standart çalışma grupları (**EASA AI Concept Paper**, **EUROCAE ED-324 / SAE AS6983**) bu çıkmazı üç katmanlı bir mühendislik yaklaşımıyla aşmaktadır:

1. **Operasyonel Tasarım Alanı (ODD — Operational Design Domain) ve İstatistiksel V&V:** Yapay zeka modelinin hangi hava, ışık, irtifa, sensör gürültüsü ve tehdit koşullarında geçerli olduğu matematiksel olarak tanımlanır; **OOD Dedektörleri** (belirsizlik/entropi ölçümü) sistemin bu zarfın dışına çıktığını anlık tespit eder.
2. **Taktik Açıklanabilir Yapay Zeka (XAI — Explainable AI):** Operatörün otomasyon yanlılığına düşmemesi için ATR ve görev planlama ekranları yalnızca *"Tank — %94"* çıktısı vermez; **Grad-CAM / Saliency haritaları** ile kararın hangi termal/geometrik özelliklere dayandığını, kalibre edilmiş belirsizlik aralığını ve alternatif hipotezleri düşük bilişsel yükle sunar.
3. **Çalışma Zamanı Güvencesi (RTA — Runtime Assurance / Simplex Güvenlik Kafesi):** Sertifiye edilmesi imkânsız olan yüksek performanslı yapay zeka kontrolcüsü, **DO-178C DAL-A** düzeyinde tam sertifiye edilmiş deterministik bir **Güvenlik Monitörü** ve **Yedek (Fallback) Kontrolcü** içine hapsedilir.

### 3.2 Geleneksel Emniyet Kritik Yazılım vs. Askeri Yapay Zeka V&V Karşılaştırması

| Doğrulama Boyutu | Klasik Aviyonik (DO-178C / MIL-STD-882E) | Askeri Yapay Zeka (ED-324 / EASA / RTA) | Mühendislik Çözümü |
| :--- | :--- | :--- | :--- |
| **Davranış Modeli** | Deterministik (aynı girdi → daima aynı çıktı) | İstatistiksel / Olasılıksal (yüksek boyutlu uzay) | Sınırlandırılmış risk + deterministik güvenlik zarfı |
| **Kapsam Metriği** | Yapısal kod kapsamı (**MC/DC %100**) | Veri ve **ODD kapsamı** (*corner-case* dağılımı) | Sentetik dijital ikiz + dağılım dışı (OOD) testi |
| **Gereksinim İzlenebilirliği** | Satır bazlı gereksinim ↔ kaynak kod eşleşmesi | Veri seti ↔ etiketleme ↔ model sürümü soy kütüğü | **MLOps** veri versiyonlama ve denetlenebilir veri kartları |
| **Arıza Modu Analizi** | FMEA / FTA (donanım ve yazılım hata ağaçları) | Sessiz başarısızlık (*silent failure* — yüksek özgüvenli hata) | Belirsizlik kalibrasyonu (*conformal prediction*) |
| **Çalışma Zamanı Güvencesi** | Statik zamanlama ve bellek koruması (ARINC 653) | **Simplex RTA** (Monitör + Sertifiye Fallback) | İhlal anında milisaniyeler içinde güvenli moda devir |

### 3.3 Simplex Runtime Assurance ve HITL/HOTL Yönetişim Mimarisi

```mermaid
flowchart TD
    SENS["Çoklu Sensör Füzyonu\n(EO/IR, AESA Radar, IMU, ESM)"]

    subgraph UNVERIFIED["Sertifiye Edilmemiş / Yüksek Performanslı Katman"]
        AI["Derin Öğrenme / RL Görev & ATR Motoru\n(Deterministik Olmayan AI Kontrolcü)"]
        XAI["XAI & Belirsizlik Kalibrasyon Modülü\n(Saliency, Güven Aralığı, OOD Skoru)"]
    end

    subgraph SIMPLEX["Simplex Güvenlik Kafesi (DO-178C DAL-A / Deterministik)"]
        MON["Deterministik Güvenlik & ROE Monitörü\n(Geofence, Uçuş Zarfı, Kural & IHL Kısıtları)"]
        FALL["Sertifiye Yedek Kontrolcü (Fallback)\n(Güvenli Rota / Çarpışma Önleme / Güvenli İptal)"]
        MUX["Donanımsal Karar Anahtarı (Simplex Switch)\n(HSM Korumalı Deterministik Hakem)"]
    end

    subgraph HUMAN["İnsan Yönetişim Katmanı (HITL / HOTL)"]
        OP["İnsan Komutan / Operatör Konsolu\n(Onay • Veto • Görev Zarfı Güncelleme)"]
    end

    ACT["Uçuş Aktüatörleri & Silah Güvenlik Kilidi\n(Fiziksel / Kinetik İcra)"]

    SENS --> AI
    SENS --> MON
    SENS --> FALL
    AI --> XAI
    AI -->|"Önerilen Manevra / Hedef Çözümü"| MON
    XAI -->|"Açıklanabilir Durumsal Farkındalık"| OP
    OP -->|"HITL Onayı / HOTL Veto / ROE Zarfı"| MON
    MON -->|"Güvenli & ROE Uyumlu"| MUX
    MON -->|"İhlal / OOD / Anomali Tespit Edildi"| FALL
    FALL -->|"Deterministik Güvenli Komut"| MUX
    AI -.->|"Yalnızca Monitör Onaylarsa"| MUX
    MUX --> ACT
```

Bu mimari sayesinde; yapay zeka modülü ne kadar karmaşık veya sık güncelleniyor olursa olsun, uçağın yasak hava sahasına (geofence) girmesi, dost unsura kilitlenmesi veya uçuş zarfını aşması **deterministik Simplex monitörü** tarafından donanım/RTOS düzeyinde kesin olarak engellenir.

### 3.4 Dondurulmuş Model (Locked Weights) vs. Çevrimiçi Öğrenme (Online Learning) Politikası

Sertifikasyon otoritelerinin en kritik ayrımı, modelin muharebe sırasında ağırlıklarını güncelleyip güncellemediğidir:

* **Dondurulmuş Ağırlıklar (Locked / Offline-Trained Models):** Hedef teşhisi (ATR), uçuş kontrolü ve silah angajman desteğinde çalışan modeller, sahaya sürülmeden önce dijital ikiz ve HIL ortamında doğrulanıp **kriptografik olarak kilitlenir** (*read-only weights*). Sahada toplanan yeni veriler yalnızca görev sonrası güvenli DevSecOps hattında yeniden eğitilerek yeni sürüm olarak onaylanır.
* **Sınırlandırılmış Çevrimiçi Öğrenme (Bounded Online Adaptation):** Bilişsel elektronik harp (EH) gibi saniyeler içinde yeni radar dalga formlarına yanıt gerektiren ölümcül olmayan (*non-kinetic*) alt sistemlerde, çevrimiçi pekiştirmeli öğrenmeye yalnızca önceden belirlenmiş **spektrum ve güç zarfı** (örneğin dost haberleşme bantlarını fiziksel olarak maskeleyen donanım filtresi) içinde izin verilir.

> [!TIP]
> **Mühendislik Kuralı:** Kinetik etki üreten hiçbir alt sistemde uçuş içi kontrolsüz ağırlık güncellemesine (*unbounded online learning*) izin verilmez; çünkü hasım bir aktörün kasıtlı sensör girdileriyle platformun karar sınırını uçuş sırasında zehirlemesi (*in-flight poisoning*) engellenmelidir.

---

## 4. Hasım Makine Öğrenmesi (Adversarial ML) ve Bilişsel Güvenlik

Yapay zekanın muharebe sahasındaki yaygınlaşması, tamamen yeni bir taarruz ve savunma disiplinini doğurmuştur: **Bilişsel Güvenlik ve Hasım Makine Öğrenmesi (Adversarial ML)**. Düşman artık yalnızca radarınızı karıştırmakla kalmaz; yapay zeka modelinizin karar sınırlarını manipüle ederek sensörlerinizi kendi aleyhinize çevirir.

### 4.1 Askeri Yapay Zeka Tehdit Taksonomisi ve Savunma Önlemleri

| Saldırı Vektörü | Saldırı Mekanizması | Muharebe Sahası Etkisi | Teknik Savunma ve Dayanıklılık (Mitigation) |
| :--- | :--- | :--- | :--- |
| **Fiziksel Hasım Yamalar (Physical Adversarial Patches)** | Zırhlı araç veya uçak üzerine boyanan özel geometrik/termal desenlerin ATR derin öğrenme modelini aldatması | SİHA veya seyir füzesinin gerçek tankı "sivil kamyon" veya "boş arazi" olarak görmesi (*evasion*) | **Çoklu Modalite Füzyonu** (EO + Termal + SAR radar çapraz doğrulaması), hasım eğitim (*adversarial training*) |
| **Veri Zehirleme ve Arka Kapı (Data Poisoning / Backdoor)** | Eğitim veri setine veya açık kaynaklı temel modele gizli tetikleyici (*trigger*) enjekte edilmesi | Belirli bir sembol/frekans görüldüğünde dost/düşman sınıflandırmasının kasten tersine dönmesi | Küratörlü egemen veri seti, **Veri Soy Kütüğü (Data Provenance)**, ağırlık/aktivasyon kümeleme denetimi |
| **Sensör Sahteciliği (Sensor & RF Spoofing)** | LiDAR, kamera veya SDR girişine fiziksel lazer/RF gürültüsü enjekte ederek sahte hedef üretilmesi | Sürünün sahte hedeflere mühimmat harcaması veya çarpışmaya zorlanması | Fizik tabanlı tutarlılık kontrolü (*physics-informed AI*), çapraz sensör anomali tespiti |
| **Model Çıkarma ve Tersine Mühendislik (Model Extraction)** | Düşmanın ele geçirdiği enkazdan veya API sorgularından model ağırlıklarını ve karar sınırlarını kopyalaması | Düşmanın sizin ATR modelinize özel %100 etkili kamuflaj yaması üretmesi | Donanım şifreli ağırlık saklama (**HSM/TEE**), görev kaybında otomatik kriptografik sıfırlama (**Zeroization**) |

### 4.2 Fiziksel Hasım Saldırıları (EO/IR & SAR) ve AI Red-Teaming Protokolü

Geleneksel siber güvenlikteki sızma testleri (*penetration testing*), yapay zeka sistemleri için tek başına yetersizdir. Özellikle **Otomatik Hedef Teşhisi (ATR)** yapan askeri ağlar, dijital ağa hiç dokunulmadan doğrudan fiziksel dünyadan manipüle edilebilir:

* **Elektro-Optik ve Termal (EO/IR) Hasım Kamuflaj:** Zırhlı araç gövdesine yerleştirilen düşük maliyetli baskılı desenler veya kontrollü ısıtıcı termal yamalar, YOLO/Transformer tabanlı nesne dedektörlerinin dikkat haritasını (*attention map*) dağıtarak hedef tespit olasılığını %90'lardan %10'un altına düşürebilmektedir.
* **Sentetik Açıklıklı Radar (SAR) Faz Manipülasyonu:** Ucuz köşe yansıtıcıların (*corner reflectors*) matematiksel olarak optimize edilmiş geometrik dizilimi, düşman SAR görüntüleme yapay zekâsının gerçek hava savunma bataryasını sahte hedef olarak görmesine veya boş araziyi tank taburu olarak sınıflandırmasına yol açar.

Modern savunma tedarik kurumları (ABD CDAO, NATO, Türkiye SSB/ASELSAN/HAVELSAN ekosistemi), sahaya sürülecek her yapay zeka modeli için 4 aşamalı bağımsız **AI Red-Teaming** protokolünü zorunlu kılmaktadır:

1. **MITRE ATLAS Tehdit Modelleme:** Modelin eğitim hattından taktik uç çıkarımına kadar tüm saldırı yüzeylerinin (*data poisoning, model evasion, prompt/sensor injection*) haritalanması.
2. **Sentetik ve Fiziksel Stres Testi:** Modellerin yalnızca temiz test veri setlerinde değil; sentetik sis, yoğun RF karıştırma, fiziksel kamuflaj yamaları ve kasıtlı veri kayması (*data drift*) altında **NIST AI RMF** metrikleriyle sınanması.
3. **Çapraz Modalite ve Fizik Tutarlılığı Denetimi:** Bir sensörün (örneğin EO kameranın) yanıltıldığı senaryoda radar, ESM ve kinematik fizik kısıtlarının çelişkiyi yakalayıp yakalayamadığının doğrulanması.
4. **Kriptografik Zeroization ve Anti-Tamper Doğrulaması:** Düşman hattı gerisine düşen bir otonom mühimmatın veya İHA'nın görev bilgisayarındaki eğitilmiş yapay zeka ağırlıklarının (IP ve taktik zafiyet barındıran değerler) fiziksel kurcalama anında milisaniyeler içinde bellekten silinmesi.

> [!IMPORTANT]
> **Sertifikasyon ve Güvenlik Bütünlüğü:** Askeri yapay zekâda "yüksek doğruluk" tek başına bir başarı ölçütü değildir. Hasım manipülasyonuna dayanıklı olmayan %99 doğruluklu bir ATR modeli, muharebe sahasında %92 doğruluklu ancak çoklu sensör füzyonlu ve OOD farkındalıklı bir modelden çok daha tehlikelidir.

---

## 5. Stratejik Sentez: Sürdürülebilir Askeri AI Ekosistemi İçin 4 İlke

1. **Hız ile Güvenlik Arasında Mimari Denge:** Yazılım Tanımlı Savunma'nın 2 haftalık güncelleme hızını korurken emniyeti feda etmemenin tek yolu, **Simplex Güvenlik Kafesi** ile uçuş/silah kritik deterministik çekirdeği yapay zeka katmanından donanım düzeyinde ayırmaktır.
2. **İnsan Kontrolünün Mühendislikle Güvenceye Alınması:** *Meaningful Human Control* yalnızca bir politika belgesi değil; XAI arayüz tasarımı, belirsizlik kalibrasyonu ve otomasyon yanlılığını önleyen kokpit/yer istasyonu ergonomisiyle kurulan bir sistem mühendisliği özelliğidir.
3. **Egemen Veri ve Model Zinciri:** Yabancı menşeli kara kutu temel modeller veya denetlenmemiş eğitim veri setleri, muharebe anında gizli arka kapı (*backdoor*) ve bilişsel manipülasyon riski taşır; ulusal savunma veri gölleri ve egemen V&V test merkezleri stratejik zorunluluktur.
4. **Sürekli Kırmızı Takım (MITRE ATLAS) Kültürü:** Her yeni otonom yazılım sürümü, sahaya OTA ile dağıtılmadan önce dijital ikiz ortamında otomatik hasım saldırı (*adversarial perturbation*) testlerinden geçmelidir.

### 5.1 Tedarik ve Saha Kabulü İçin Askeri Yapay Zeka Yönetişim Kapıları

| Kabul Kapısı | Zorunlu Teknik Çıktı / Kanıt | İlgili Standart / Çerçeve | Başarısızlık Hâlinde Karar |
| :--- | :--- | :--- | :--- |
| **1. ODD & Sınır Tanımı** | Sayısal çalışma zarfı, çevresel/sensör kısıt matrisi ve OOD dedektör eşikleri | EASA AI / EUROCAE ED-324 | Saha konuşlandırması reddedilir |
| **2. Simplex RTA Doğrulaması** | Deterministik güvenlik monitörü ve sertifiye yedek kontrolcü HIL kanıtı | DO-178C (DAL-A/B) / MIL-STD-882E | Kinetik ve uçuş kritik entegrasyon engellenir |
| **3. XAI & Operatör Testi** | Gerçek zamanlı belirsizlik kalibrasyonu ve otomasyon yanlılığı ergonomisi testi | NATO PRU / DoD 3000.09 | HOTL yetkisi verilmez, yalnızca HITL izin verilir |
| **4. MITRE ATLAS Red-Team** | Fiziksel yama (EO/IR, SAR), veri zehirleme ve sensör sahteleme raporu | MITRE ATLAS / NIST AI RMF | OTA güncelleme paketi kriptografik olarak imzalanmaz |
| **5. Veri Soy Kütüğü & Zeroization** | Egemen veri seti envanteri, SBOM/AI-BOM ve donanım silme (anti-tamper) testi | NATO STANAG / FIPS 140-3 | İhracat veya ileri cephe kullanım izni askıya alınır |
| **6. IHL / ROE İptal Mekanizması** | Bağımsız görev iptali (*abort*), geofencing ve karar kara kutusu kaydı | BM CCW IHL / DoD 3000.09 | Operasyonel kabul (*IOC*) onaylanmaz |

---

[← Ana Sayfa](../README.md) | [← Yazılım Tanımlı Savunma ve Otonom Sürüler](./yazilim-tanimli-savunma-ve-otonom-suruler.md)
