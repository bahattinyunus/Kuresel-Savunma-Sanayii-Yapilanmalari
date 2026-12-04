[← Ana Sayfa](../README.md) | [← Çekirdek-Uydu Hibrit Mimarisi](./cekirdek-uydu-hibrit-mimarisi.md) | **Türkiye Yapısal Reform Önerileri** | [Türk DARPA & MOSA Standartları →](./turk-darpa-ve-mosa-standartlari.md)

---

# 🇹🇷 Türkiye Savunma Sanayii İçin 6 Maddelik Yapısal Reform Yol Haritası

> [!IMPORTANT]
> **Stratejik Teşhis:** Türkiye, yarı-özerk **TSKGV vakıf şirketleri** (ASELSAN, TUSAŞ, ROKETSAN, HAVELSAN, ASPİLSAN, İŞBİR) ile **çevik özel sektör aktörlerinin** (Baykar, FNSS, Otokar, BMC, Kale, Meteksan, SDT ve yüzlerce KOBİ) bir arada bulunduğu çift motorlu yapısıyla dünyada **Çekirdek-Uydu Hibrit Modeli**ne en yakın konumdadır. Ancak ekosistemin bir üst lige (küresel ilk 5 ihracatçı ve yıkıcı teknoloji üreticisi) çıkabilmesi için mevcut yapıdaki **dikey tekelleşme, bürokratik Ar-Ge fonlaması ve sermaye sığlığı** darboğazlarının 5 yıllık disiplinli bir reform programıyla aşılması gerekmektedir.

---

## 1. Fazlandırılmış Dönüşüm Mimarisi (0–5 Yıl Yol Haritası)

```mermaid
flowchart LR
    subgraph F1["FAZ 1: 0–18 Ay (Yasal & Kurumsal Temel)"]
        direction TB
        P1A["SSB 'Make vs. Buy' &<br/>Zorunlu %30 KOBİ Kotası"]
        P1B["İleri Savunma Araştırmaları<br/>Ajansı (Türk DARPA) Kanunu"]
        P1C["MOSA Ulusal Çerçevesi &<br/>Ortak Test Portalı Açılışı"]
    end

    subgraph F2["FAZ 2: 18–36 Ay (Pilot Uygulama & Sermaye Derinleşmesi)"]
        direction TB
        P2A["İlk OTA / Başarısızlık Toleranslı<br/>Yıkıcı Teknoloji Çağrıları"]
        P2B["TSK Field-to-Lab Kuluçka &<br/>Savunma VC Fonlarının Kapanışı"]
        P2C["TSKGV Dual-Use TTO &<br/>İlk 15 Spin-Off Lisanslaması"]
    end

    subgraph F3["FAZ 3: 3–5 Yıl (Tam Ekosistem Olgunluğu & Ölçeklenme)"]
        direction TB
        P3A["Katman 1-2-3 Tam Ayrışması &<br/>MOSA Zorunlu Platform Kabulü"]
        P3B["BIST Savunma Teknolojileri<br/>Endeksi & Küresel Halka Arzlar"]
        P3C["Kendi Kendini Finanse Eden<br/>Dual-Use & İhracat Ekosistemi"]
    end

    F1 -->|"Yönetişim & Mevzuat Tamamlanması"| F2
    F2 -->|"Pilot Başarı & Sermaye Kaldıracı"| F3
```

---

## 2. Altı Yapısal Reformun Operasyonel Spesifikasyonu

### Reform 1: Rol Ayrımı ve "Dikey Tekelleşmenin" Önlenmesi

* **Mevcut Darboğaz:** Ana yüklenici konumundaki büyük vakıf şirketlerinin; görev bilgisayarı alt modüllerinden basit elektro-mekanik parçalara ve uygulama yazılımlarına kadar her kalemi kendi bünyesinde (*in-house*) üretme eğilimi, özel sektör KOBİ'lerinin ölçeklenmesini engellemekte ve mühendislik kaynaklarını stratejik olmayan işlerde tüketmektedir.
* **Hedef Mimari:** TSKGV şirketlerinin **Katman 1 (ağır Ar-Ge, motor, çip, AESA radar, stratejik sistem mimarisi)** odağına çekilmesi; alt sistem, uygulama yazılımı ve seri üretim bileşenlerinin rekabetçi Katman 2–3 ekosistemine devredilmesi.
* **Yasal ve Kurumsal Araçlar:**
  * SSB bünyesinde bağlayıcı **Make-vs-Buy (Yap veya Satın Al) Denetim Kurulu** kurulması.
  * Ana yüklenici sözleşmelerine kademeli **Zorunlu Yerli Alt Yüklenici ve Start-up Kotası** eklenmesi.
  * Kamu destekli projelerde yerli KOBİ muadili bulunan alt bileşenlerin ana yüklenici tarafından sıfırdan geliştirilmesine bütçe yasağı getirilmesi.
* **Uygulama Takvimi:**
  * *Faz 1 (0–18 Ay):* TSKGV şirketleri için "Çekirdek vs. Devredilebilir Teknoloji" envanterinin çıkarılması ve %25 başlangıç alt yüklenici kotasının yürürlüğe girmesi.
  * *Faz 2 (18–36 Ay):* Ana yüklenici projelerinde alt yüklenici kotasının %35'e çıkarılması ve birim başı telif (royalty) sözleşme şablonlarının zorunlu kılınması.
  * *Faz 3 (3–5 Yıl):* %40+ KOBİ/Start-up payına ulaşılması ve vakıf şirketlerinin gelirlerinin ağırlıklı olarak Katman 1 kritik çekirdek ve sistem mimarisinden oluşması.
* **Ölçülebilir KPI'lar:** Ana proje bütçelerindeki bağımsız KOBİ/Start-up payı (`≥ %40`), alt yüklenicilere ödeme vadesi (`≤ 45 gün`), vakıf şirketlerinin yıllık Ar-Ge harcamasında Katman 1 kritik teknoloji payı (`≥ %70`).

---

### Reform 2: "Türk DARPA"sı ve Başarısızlık Toleranslı Fon Mekanizması

* **Mevcut Darboğaz:** TÜBİTAK, KOSGEB ve klasik SSB Ar-Ge çağrıları; yoğun bürokratik evrak yükü, 4734 sayılı Kamu İhale Kanunu katılığı ve Sayıştay denetiminde "başarısız projenin kamu zararı sayılması" korkusu nedeniyle yüksek riskli, radikal (TRL 1–4) teknolojileri fonlayamamaktadır.
* **Hedef Mimari:** Klasik ihale mevzuatından muaf, 3–5 yıl görev süreli uzman Program Yöneticileri (PM) tarafından yönetilen, 10 projeden 7–8'inin başarısız olmasını doğal karşılayan özerk **İleri Savunma Araştırmaları Ajansı**nın kurulması *(detaylı teknik tasarım için bkz. [Türk DARPA & MOSA Standartları](./turk-darpa-ve-mosa-standartlari.md))*.
* **Yasal ve Kurumsal Araçlar:**
  * Özel kuruluş kanunu ile **OTA (Other Transaction Authority)** benzeri esnek sözleşme yetkisi ve "teknik başarısızlığın mali sorumluluk/kamu zararı doğurmayacağına" dair açık yasal güvence.
  * Savunma Sanayii Destekleme Fonu'ndan (SSDF) her yıl kesintisiz ayrılacak **asgari %3–%5 oranında özerk bütçe**.
* **Uygulama Takvimi:**
  * *Faz 1 (0–18 Ay):* Kuruluş kanununun çıkarılması, ilk 4 stratejik teknoloji ofisinin ve 15–20 Program Yöneticisinin atanması.
  * *Faz 2 (18–36 Ay):* İlk 50+ yüksek riskli (kuantum, nöromorfik çip, DEW, otonom sürü) projenin aşamalı Go/No-Go fonlamasıyla başlatılması.
  * *Faz 3 (3–5 Yıl):* Başarılı projelerin en az %15–%20'sinin Katman 2 platformlarına veya sivil spin-off'lara transfer edilmesi.
* **Ölçülebilir KPI'lar:** Başvurudan ilk fon aktarımına geçen süre (`≤ 60 gün`), portföydeki TRL 1–4 radikal proje oranı (`≥ %80`), 5 yıl sonunda sahaya veya ticarileşmeye geçen yıkıcı teknoloji sayısı (`≥ 10 proje`).

---

### Reform 3: Sahadan Laboratuvara (Field-to-Lab) Askeri Teknoloji Kuluçkası

* **Mevcut Darboğaz:** Akademi ve teknokentlerdeki mühendisler sahadaki gerçek taktik darboğazları (elektronik karıştırma ortamında haberleşme, GPS'siz seyrüsefer, düşük maliyetli anti-dron) doğrudan deneyimleyememekte; TSK bünyesindeki teknik personel ise edindiği saha tecrübesini girişime dönüştürememektedir.
* **Hedef Mimari:** İsrail'in Unit 8200 / Talpiot ekosisteminin Türkiye'ye uyarlanmış hali; TSK'nın Siber Savunma, Elektronik Harp, İnsansız Sistemler ve Yazılım Geliştirme birliklerinde görev yapan üstün yetenekli mühendislerin görev sonrası çekirdek sermaye ile kendi derin teknoloji girişimlerini kurduğu kurumsal hat.
* **Yasal ve Kurumsal Araçlar:**
  * MSB ve SSB ortaklığında **Teknoloji Yedek Subaylığı / Sözleşmeli Ar-Ge Mühendisliği** programının genişletilmesi.
  * Görevini tamamlayan mühendislere gizli olmayan (declassified) saha problem setleri üzerinden **Hızlı Çekirdek Sermaye (Seed Grant)** ve 18 aylık teknokent kuluçka paketi sağlanması.
  * TSK birlikleri ile start-up'lar arasında güvenli veri paylaşımını sağlayan **Taktik Deneyim ve İhtiyaç Portalı**.
* **Uygulama Takvimi:**
  * *Faz 1 (0–18 Ay):* MSB-SSB-YÖK protokolü ile seçkin mühendislik öğrencilerinin teknik askerlik/proje birliklerine yerleştirilmesi.
  * *Faz 2 (18–36 Ay):* İlk mezun grubunun kuluçka merkezlerine alınması ve en az 25 saha-kökenli derin teknoloji start-up'ının kurulması.
  * *Faz 3 (3–5 Yıl):* Yıllık 50+ yeni girişimin sisteme dahil olduğu sürdürülebilir *Field-to-Lab* döngüsünün oturması.
* **Ölçülebilir KPI'lar:** Yılda kurulan saha-kökenli girişim sayısı (`≥ 30/yıl`), bu girişimlerin 24 ay içinde ilk TSK/SSB pilot sözleşmesini alma oranı (`≥ %40`), nitelikli teknik personel elde tutma/ekosistemde kalma oranı (`≥ %85`).

---

### Reform 4: Savunma Girişim Sermayesi (Defense VC) ve Borsa Entegrasyonu

* **Mevcut Darboğaz:** Türkiye'deki özel savunma şirketlerinin büyümesi neredeyse tamamen devlet avanslarına ve yüksek maliyetli ticari banka kredilerine dayanmaktadır. Bu yapı, erken aşama derin teknoloji firmalarının "ölüm vadisinde" (Valley of Death) elenmesine yol açmaktadır.
* **Hedef Mimari:** Kamu-özel ortaklı **Savunma Girişim Sermayesi Fonları (Defense VC)** ile erken aşama ölçeklenmenin desteklenmesi, olgunlaşan şirketlerin ise **Borsa İstanbul (BIST)** üzerinden ulusal ve stratejik uluslararası sermayeye erişmesi.
* **Yasal ve Kurumsal Araçlar:**
  * SSDF ve Türkiye Kalkınma Fonu öncülüğünde, özel banka ve sanayi gruplarının katılımıyla **Fonların Fonu (Fund of Funds)** yapısında Savunma Derin Teknoloji VC'lerinin kurulması.
  * SPK ve BIST iş birliğiyle, ulusal güvenlik kısıtları ve **Altın Hisse / Yabancı Pay Sınırı** güvenceleri tanımlanmış özel bir **"BIST Savunma ve Derin Teknoloji Pazarı"** oluşturulması.
  * Savunma start-up'larına yatırım yapan kurumsal yatırımcılara yüksek oranlı Ar-Ge vergi indirimi sağlanması.
* **Uygulama Takvimi:**
  * *Faz 1 (0–18 Ay):* İlk 250–500 milyon USD büyüklüğündeki kamu-özel Savunma VC fonunun kurulması ve BIST özel pazar mevzuatının yayımlanması.
  * *Faz 2 (18–36 Ay):* 40+ derin teknoloji firmasına Seri A/B yatırımı yapılması; en az 5–8 orta/büyük özel savunma şirketinin halka arzı.
  * *Faz 3 (3–5 Yıl):* Özel savunma ekosisteminde banka kredisi bağımlılığının %50'nin altına inmesi ve 1 milyar USD+ toplam VC hacmine ulaşılması.
* **Ölçülebilir KPI'lar:** Aktif Savunma VC fon büyüklüğü (`≥ 1 milyar USD`), halka açık özel savunma/havacılık şirketi sayısı (`≥ 15`), erken aşama savunma start-up'larının 3 yıllık hayatta kalma oranı (`≥ %65`).

---

### Reform 5: Kurumsallaşmış Dual-Use (Çift Kullanım) Teknoloji Transfer Ofisleri

* **Mevcut Darboğaz:** Savunma sanayiinde kamu kaynaklarıyla geliştirilen yüksek teknolojiler (elektro-optik, hassas servo kontrol, sinyal işleme, malzeme bilimi, batarya sistemleri) ağırlıklı olarak kapalı askeri projelerde hapsolmakta; sivil sağlık, enerji, demiryolu ve otomotiv sektörlerine transferi münferit girişimlerle sınırlı kalmaktadır.
* **Hedef Mimari:** TSKGV şirketleri ve büyük özel savunma firmalarının bünyesinde, sivil kullanıma uygun patentleri aktif olarak **spin-off (yan şirket)** modeline dönüştüren ve özel girişimcilere lisanslayan profesyonel Teknoloji Transfer Ofislerinin (TTO) kurulması.
* **Yasal ve Kurumsal Araçlar:**
  * 6769 sayılı Sınai Mülkiyet Kanunu ve SSB sözleşmelerinde, askeri gizlilik derecesi bulunmayan teknolojilerin sivil lisanslanmasını teşvik eden **Otomatik Dual-Use Declassification (Sınıflandırmadan Çıkarma) Prosedürü**.
  * TSKGV şirket yöneticilerinin performans karnelerine **sivil ticarileşme ve spin-off geliri** metriğinin eklenmesi.
  * Sağlık Bakanlığı, Enerji Bakanlığı ve Sanayi Bakanlığı alımlarında yerli Dual-Use ürünlere (ör. yerli MR, cerrahi robot, akıllı şebeke yazılımı) kamu alım garantisi (offset/yerli katkı) verilmesi.
* **Uygulama Takvimi:**
  * *Faz 1 (0–18 Ay):* TSKGV bünyesinde Merkezi Dual-Use TTO kurulması ve ticarileşebilir ilk 200 patentin kataloglanması.
  * *Faz 2 (18–36 Ay):* Sağlık (tıbbi görüntüleme/robotik), enerji (batarya/güç elektroniği) ve ulaştırma alanlarında ilk 15–20 spin-off şirketin faaliyete geçmesi.
  * *Faz 3 (3–5 Yıl):* Savunma kökenli sivil teknolojilerin yıllık 1+ milyar USD sivil ciro ve ihracat üretir hale gelmesi.
* **Ölçülebilir KPI'lar:** Sivil sektöre lisanslanan savunma patenti sayısı (`≥ 150`), kurulan Dual-Use spin-off sayısı (`≥ 30`), savunma şirketlerinin toplam cirosunda sivil/çift kullanımlı ürün payı (`≥ %20`).

---

### Reform 6: Ortak Test, Sertifikasyon ve Açık Mimari (MOSA) Standartları

* **Mevcut Darboğaz:** Küçük ve orta ölçekli özel sektör firmalarının önündeki en yüksek finansal ve zamansal bariyer; rüzgar tüneli, balistik poligon, EMC/EMI laboratuvarı, çevresel test (MIL-STD-810) ve askeri uçuşa elverişlilik sertifikasyonudur. Ayrıca ana platformların kapalı mimarisi, yeni yazılım ve sensörlerin entegrasyonunu imkânsız veya aşırı pahalı kılmaktadır.
* **Hedef Mimari:** TSKGV şirketleri ve TÜBİTAK elindeki ulusal test altyapılarının dijital bir rezervasyon portalı üzerinden KOBİ'lere sembolik ücretle/ücretsiz açılması ve tüm yeni nesil Türk platformlarında **MOSA (Modüler Açık Sistem Mimarisi)** standardının yasal zorunluluk haline getirilmesi.
* **Yasal ve Kurumsal Araçlar:**
  * **Ulusal Savunma Test ve Sertifikasyon Altyapısı Paylaşım Yönetmeliği** (kamu destekli kurulan tüm test merkezlerinin kapasitesinin en az %25'ini KOBİ/Start-up'lara ayırma şartı).
  * SSB **MOSA Uyumluluk Direktifi:** KAAN, KIZILELMA, MİLGEM, ALTAY ve yeni nesil tüm platformlarda açık veri yolu ve arayüz standardı zorunluluğu.
  * KOBİ'ler için **Test ve Sertifikasyon Kuponu (Testing Voucher)** mekanizması.
* **Uygulama Takvimi:**
  * *Faz 1 (0–18 Ay):* Ulusal Test Portalının devreye alınması, mevcut test merkezlerinin envanterlenmesi ve MOSA teknik kılavuzlarının yayımlanması.
  * *Faz 2 (18–36 Ay):* Seçili pilot platformlarda (ör. insansız hava/deniz araçları) ilk 3. parti tak-çalıştır yazılım/sensör entegrasyonlarının tamamlanması.
  * *Faz 3 (3–5 Yıl):* Tüm yeni SSB tedarik ihalelerinde MOSA uyumluluğunun ön şart (gate criteria) haline gelmesi.
* **Ölçülebilir KPI'lar:** KOBİ'lerin test/sertifikasyon maliyetinde düşüş (`≥ %60`), yeni bir yazılım/sensör modülünün platforma entegrasyon süresi (`18-24 aydan ≤ 3 aya düşüş`), Ulusal Test Portalı üzerinden tamamlanan KOBİ test sayısı (`≥ 500/yıl`).

---

## 3. Kurumlar Arası Yönetişim ve Koordinasyon Matrisi

Reformların başarısı, kurumlar arası yetki çakışmalarının giderilmesine ve net bir sorumluluk (RACI) dağılımına bağlıdır: *(**S:** Sorumlu/Yürütücü, **O:** Onay/Regülatör, **K:** Katkı Sağlayan/Ortak, **B:** Bilgi/Geri Bildirim)*

| Reform Başlığı | SSB | TSKGV | TÜBİTAK | BIST / SPK | TSK (MSB) | Özel Sektör & KOBİ |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| **1. Rol Ayrımı & Kota** | **O / S** | **S** | B | B | K | **K** |
| **2. Türk DARPA & OTA** | **O** | K | **K** | B | **K** | **S** (Proje Yürütücü) |
| **3. Field-to-Lab Kuluçka** | **S** | K | K | B | **O / S** | **K** |
| **4. Defense VC & Borsa** | **K** | K | B | **O / S** | B | **S** |
| **5. Dual-Use TTO & Spin-Off** | **O** | **S** | **K** | K | B | **S** |
| **6. Ortak Test & MOSA** | **O / S** | **S** | **S** | B | **K** | **K** |

---

## 4. Finansman Kaldıraç Mimarisi ve Mali Sürdürülebilirlik

Bu 6 reformun hayata geçirilmesi merkezi bütçeye kontrolsüz bir yük bindirmemelidir; aksine **kamu çekirdek kaynağını özel sermaye ve ihracat gelirleriyle kaldıraçlayan** karma bir finansman mimarisi öngörülür:

| Finansman Kanalı | Hedeflenen Reform(lar) | İşleyiş ve Kaldıraç Mekanizması |
| :--- | :--- | :--- |
| **SSDF Özerk Yeniden Tahsisi (%3–%5)** | Reform 2 (Türk DARPA) & Reform 6 (Ortak Test) | Mevcut Savunma Sanayii Destekleme Fonu'ndan ayrılan payın klasik alımlar yerine yüksek riskli TRL 1–4 ve ortak test altyapısına yönlendirilmesi. |
| **Kamu-Özel Fonların Fonu (1:3 Kaldıraç)** | Reform 3 (Field-to-Lab) & Reform 4 (Defense VC) | Kamunun koyduğu her 1 birim çekirdek sermayeye karşılık özel bankalar, sanayi grupları ve uluslararası stratejik fonlardan 3 birim eş-yatırım çekilmesi. |
| **BIST Savunma Pazarı & Öz Sermaye** | Reform 4 (Borsa Entegrasyonu) | Olgunlaşan Katman 2–3 şirketlerinin yüksek faizli banka kredisi yerine halka arz yoluyla düşük maliyetli uzun vadeli öz sermaye toplaması. |
| **Dual-Use Lisans & Spin-Off Gelirleri** | Reform 1 (Rol Ayrımı) & Reform 5 (Dual-Use TTO) | Sivil sağlık, enerji ve otomotiv sektörlerine lisanslanan savunma patentlerinden elde edilen telif gelirlerinin yeniden Katman 1 Ar-Ge'sine aktarılması. |
| **Eximbank & İhracat Odaklı Geri Dönüş** | Tüm Ekosistem (Katman 2 & 3) | Güney Kore modeline benzer şekilde, uzun vadeli ihracat kredileriyle küresel pazar payının büyütülmesi ve ölçek ekonomisiyle birim maliyetlerin düşürülmesi. |

> [!NOTE]
> **Yönetişim İzleme ve Hesap Verebilirlik Döngüsü:** Reform takviminin kâğıt üzerinde kalmaması için SSB koordinasyonunda yılda iki kez **Ulusal Savunma Ekosistemi Olgunluk Raporu** yayımlanmalı; zorunlu KOBİ kotası, test portalı kullanım oranları, OTA proje başarı/sonlandırma istatistikleri ve Dual-Use spin-off gelirleri şeffaf KPI karneleriyle üst karar mercilerine sunulmalıdır.

---

## 5. Risk Analizi ve Azaltım (Mitigation) Matrisi

| Risk Kategorisi | Olasılık / Etki | Potansiyel Kırılma Noktası | Azaltım (Mitigation) Stratejisi |
| :--- | :---: | :--- | :--- |
| **Kurumsal Direnç (In-House Kültürü)** | Yüksek / Yüksek | Büyük vakıf şirketlerinin alt yüklenici kotalarını yan kuruluşlar veya kağıt üstü ihalelerle aşmaya çalışması. | Bağımsız SSB Make-vs-Buy denetimi; üst yönetim primlerinin KOBİ entegrasyonu ve Katman 1 başarısına bağlanması. |
| **Sayıştay & İhale Mevzuatı Çatışması** | Yüksek / Yüksek | Başarısızlık toleranslı projelerin (Türk DARPA) klasik kamu zararı denetimine takılması ve yöneticilerin risk almaktan kaçınması. | Kuruluş kanununda "teknik başarısızlık muafiyeti"nin açıkça düzenlenmesi; performans denetiminin proje bazlı değil **portföy bazlı** yapılması. |
| **Bilgi Güvenliği & IP Sızıntısı** | Orta / Kritik | Açık mimari (MOSA) ve KOBİ katılımının artmasıyla gizli askeri verilerin siber veya fiziksel sızıntı riskinin büyümesi. | Çok katmanlı güvenlik (MLS), arayüz verisi ile gizli algoritma/çekirdek verisinin kesin ayrımı ve KOBİ'lere sıfır-güven (Zero-Trust) siber sertifikasyon desteği. |
| **Yetenek Göçü (Beyin Göçü)** | Yüksek / Yüksek | Yetişen derin teknoloji ve yazılım mühendislerinin yurt dışına göç etmesi. | Savunma VC üzerinden hisse opsiyonu (ESOP) mekanizmasının yaygınlaştırılması; Field-to-Lab girişimcilerine küresel ölçekte rekabetçi sermaye ve vergi teşviki. |
| **Tedarik Zinciri Kalite Standartları** | Orta / Orta | Hızla büyüyen KOBİ'lerin askeri kalite (AS9100, AQAP) ve teslimat takvimi standartlarını tutturamaması. | Katman 1–2 şirketlerinin KOBİ'lere kalite mühendisliği mentorluğu sağlaması ve Ulusal Test Portalı üzerinden erken aşama doğrulama. |

> [!WARNING]
> **Kritik Başarı Koşulu:** Bu 6 reform birbirinden bağımsız politika önerileri değil, **birbirini besleyen tek bir sistemdir**. Örneğin; MOSA standartları (Reform 6) ve alt yüklenici kotaları (Reform 1) olmadan, Türk DARPA (Reform 2) veya Field-to-Lab (Reform 3) üzerinden doğan start-up'lar ürünlerini ana platformlara entegre edemez ve Defense VC (Reform 4) çıkış (exit) mekanizması bulamaz.

---

[← Ana Sayfa](../README.md) | [← Çekirdek-Uydu Hibrit Mimarisi](./cekirdek-uydu-hibrit-mimarisi.md) | **Türkiye Yapısal Reform Önerileri** | [Türk DARPA & MOSA Standartları →](./turk-darpa-ve-mosa-standartlari.md)
