[← Ana Sayfa](../README.md) | [← Çin ve Rusya](./cin-rusya-devlet-holdingleri.md) | [İsrail Askeri Kuluçka Modeli →](./israil-askeri-kulucka-modeli.md)

# 🇪🇺 Stratejik "Altın Hisse" ve Ulusal Şampiyonlar Modeli: Fransa, Almanya, İtalya

> [!NOTE]
> **Arketip Özeti:** Kıta Avrupası'nın önde gelen savunma güçleri (Fransa, Almanya, İtalya), özel hukuk şirketlerinin ticari dinamizmini korurken, **doğrudan kamu hissedarlığı** ve yasal veto yetkisi sağlayan **"Altın Hisse" (*Golden Share*)** mekanizmasıyla ulusal stratejik özerkliği (*Strategic Autonomy*) güvence altına alır.

---

## 1. Mülkiyet Mimarisi: "Altın Hisse" ve Ulusal Şampiyonlar

Avrupa savunma sanayii, ABD'deki tam finansallaşmış özel sektör ile Çin/Rusya'daki tam devlet mülkiyeti arasında **devlet destekli kapitalist bir orta yol** izler. Bu modelde devlet, kritik şirketlerin yabancı sermaye (özellikle ABD veya Çin) tarafından satın alınmasını, stratejik tesislerin kapatılmasını veya kritik fikri mülkiyetin (IP) yurt dışına taşınmasını engelleyen özel imtiyazlı hisselere veya yasal düzenlemelere (*Golden Power* / *Action Spécifique*) sahiptir.

| Ülke | Ulusal Şampiyonlar | Devlet Katılımı / Koruma Mekanizması | Temel Yetkinlik Alanları |
| :--- | :--- | :--- | :--- |
| **Fransa** | **Thales, Dassault Aviation, Naval Group, Safran, KNDS France** | Naval Group (%62 devlet), Thales (%26 devlet + veto), Safran (%11 devlet), Dassault (stratejik veto) | Nükleer denizaltı, Rafale savaş uçağı, AESA radar, jet motorları, füze |
| **Almanya** | **Rheinmetall, Hensoldt, ThyssenKrupp Marine (TKMS), Diehl, KNDS Deutschland** | Hensoldt (%25,1 devlet bloke edici azınlık), sıkı dış ticaret yasası (AWV) ile yabancı devralma vetosu | Ana muharebe tankı (Leopard 2), 155 mm mühimmat, IRIS-T, konvansiyonel denizaltı |
| **İtalya** | **Leonardo, Fincantieri** | Leonardo (%30,2 Hazine), Fincantieri (%71,3 CDP) + **Golden Power** yasası | Helikopterler, elektronik/radar, muharip gemi inşası, eğitim uçakları |
| **Pan-Avrupa** | **Airbus Defence & Space, MBDA** | Fransa-Almanya-İspanya ortak devlet hissedarlığı (Airbus); BAE-Airbus-Leonardo ortaklığı (MBDA) | Askeri nakliye (A400M), Eurofighter, uzay, seyir/hava savunma füzeleri (Meteor, Storm Shadow) |

---

## 2. Fransa'nın DGA Modeli: Teknik Otorite ve Stratejik Özerklik

Avrupa içinde en bütüncül savunma mimarisine sahip ülke olan Fransa, Charles de Gaulle döneminden bu yana **"tam spektrumlu stratejik özerklik"** (nükleer caydırıcılıktan savaş uçağı motoruna kadar ABD'ye bağımlı olmadan üretim) doktrinini izlemektedir.

Bu yapının kalbinde, Savunma Bakanlığı'na bağlı **DGA (*Direction Générale de l'Armement*)** yer alır:
* **Mühendislik Odaklı Tedarik:** DGA yalnızca ihale açan bir idari kurum değil; kendi bünyesinde binlerce devlet savunma mühendisi (*Ingénieurs de l'Armement*), rüzgar tüneli, balistik test merkezi ve simülasyon laboratuvarı barındıran üst düzey bir teknik otoritedir.
* **İhracat Diplomasisi (*Team France*):** Fransa devleti, Rafale savaş uçağı ve Scorpène/Barracuda denizaltı ihracatlarında finansman, siyasi garanti ve eğitim paketleriyle doğrudan pazarlama liderliği yapar.

---

## 3. AB Savunma Entegrasyonu ve İş Paylaşımı (Workshare) Çatışması

Avrupa ülkeleri tek başlarına 6. nesil savaş uçağı veya yeni nesil ana muharebe tankı gibi 50–100 milyar Euro ölçeğindeki projeleri finanse etmekte zorlandıkları için **çok uluslu konsorsiyumlar** ve AB mekanizmaları geliştirmişlerdir:

* **PESCO (Permanent Structured Cooperation) ve EDF (European Defence Fund):** AB üyesi ülkelerin ortak Ar-Ge projelerini fonlamak, mükerrer sistem geliştirilmesini önlemek ve ortak tedarik (EDIRPA / EDIP) yaratmak için kurulmuştur.
* **Juste Retour (Adil Geri Dönüş) Sorunu:** Çok uluslu projelerde her ülke, bütçeye koyduğu para oranında kendi ulusal sanayiine iş payı (*workshare*) ve teknoloji transferi talep eder. Bu siyasi ilke, mühendislik optimizasyonuyla doğrudan çatışır.

```mermaid
flowchart TD
    subgraph Ulusal["Ulusal Hükümetler & Altın Hisse"]
        FR["Fransa (DGA & Stratejik Özerklik)"]
        DE["Almanya (Bütçe & Zeitenwende)"]
        IT["İtalya (Golden Power)"]
    end

    subgraph AB["AB Kurumsal Mekanizmaları"]
        EDF["Avrupa Savunma Fonu (EDF) & PESCO"]
    end

    subgraph Sirketler["Ulusal Şampiyonlar & Konsorsiyumlar"]
        CH["Dassault / Thales / Rheinmetall / Leonardo"]
        CO["Çok Uluslu Konsorsiyumlar (Airbus / MBDA / KNDS)"]
    end

    subgraph Surtunme["Yapısal Sürtünme Noktaları"]
        WS["Workshare & IP Kavgaları (FCAS / MGCS)"]
        EX["Farklı İhracat Rejimleri (Almanya Kısıtları vs. Fransa Esnekliği)"]
    end

    FR --> CH
    DE --> CH
    IT --> CH
    EDF -->|"Ortak Ar-Ge Hibe"| CO
    CH <-->|"Ortak Girişim"| CO
    CO --> WS
    FR -.->|"İhracat Politikası Çatışması"| EX
    DE -.->|"Parlamento Onay Kısıtı"| EX
```

### Vaka Analizi: FCAS ve MGCS Darboğazları
* **FCAS / SCAF (Geleceğin Hava Muharebe Sistemi — Fransa, Almanya, İspanya):** Dassault Aviation (Fransa) ile Airbus Defence (Almanya-İspanya) arasında "uçuş kontrol sistemleri liderliği", fikri mülkiyet paylaşımı ve uçak gemisi uyumluluğu konularında yaşanan derin krizler projeyi yıllarca geciktirmiştir.
* **MGCS (Ana Kara Muharebe Sistemi — Fransa, Almanya):** KNDS (Krauss-Maffei Wegmann + Nexter) ile Rheinmetall arasındaki ana silah çapı (130 mm vs. 140 mm) ve iş paylaşımı anlaşmazlıkları projenin takvimini 2040'lara ötelemiştir.
* **Paralel Parçalanma:** Aynı kıtada eşzamanlı olarak iki ayrı 6. nesil savaş uçağı programı (**FCAS** vs. İngiltere-İtalya-Japonya ortaklı **GCAP**) yürütülmesi, Avrupa savunma bütçesinin ölçek ekonomisine ulaşmasını engellemektedir.

---

## 4. Güçlü ve Zayıf Yönlerin Sistematik Değerlendirmesi

| Boyut | Güçlü Yönler | Zayıf Yönler ve Yapısal Riskler |
| :--- | :--- | :--- |
| **Stratejik Özerklik** | Altın Hisse sayesinde kritik savunma varlıkları yabancı devralmalara karşı tam korumalıdır. | AB genelinde 170'ten fazla farklı silah sistemi tipi (ABD'de ~30) lojistik parçalanma yaratır. |
| **Teknoloji Derinliği** | Hassas mühendislik, füze teknolojisi (MBDA), denizaltı ve aviyonikte dünya standartlarında kalite. | Savunma yapay zekası, hipersonik sistemler ve LEO uzay takımyıldızlarında ABD-Çin'in gerisinde kalma riski. |
| **Sermaye ve Ölçek** | *Zeitenwende* (Almanya'nın 100 milyar € fonu) sonrası Rheinmetall gibi şirketlerde hızlı kapasite artışı. | ESG (Çevresel, Sosyal, Yönetişim) regülasyonları nedeniyle Avrupa bankalarının savunma KOBİ'lerine kredi vermekte isteksiz davranması. |
| **İhracat Yönetimi** | Fransa ve İtalya'nın devlet destekli agresif ihracat diplomasisi (Rafale, FREMM). | Almanya'nın katı ihracat kısıtlamalarının ortak Avrupa projelerinin (Eurofighter vb.) ihracatını bloke etmesi. |

> [!IMPORTANT]
> **Avrupa'nın Temel Paradoksu:** Kıta Avrupası, mühendislik birikimi ve toplam ekonomik büyüklük açısından süper güç potansiyeline sahiptir; ancak ulusal sanayi korumacılığı (*workshare*), parçalı tedarik talepleri ve aşırı regülasyon nedeniyle harcanan her Euro'nun muharip güce dönüşüm verimliliği ABD ve Güney Kore modellerinin gerisinde kalmaktadır.

---

## 5. Almanya'nın "Zeitenwende" Dönüşümü ve Rheinmetall Yükselişi

2022 sonrasında Avrupa savunma mimarisindeki en büyük kırılma, Almanya'nın Soğuk Savaş sonrası pasifist tedarik politikasını terk ederek ilan ettiği **Zeitenwende (Tarihsel Dönüm Noktası)** ve oluşturduğu **100 milyar Euro'luk özel savunma fonu** olmuştur.

* **Rheinmetall'in Süper Ölçeklenmesi:** Alman özel savunma devi Rheinmetall, devlet garantili uzun vadeli çerçeve sözleşmelerle 155 mm topçu mühimmatı üretim kapasitesini yıllık 70.000 adetten 700.000+ adet seviyesine çıkarma yatırımı başlatmış; İspanya (Expal satın alımı), Macaristan, Litvanya ve Ukrayna'da yeni üretim hatları kurarak Avrupa'nın kara sistemleri lokomotifine dönüşmüştür.
* **Almanya'daki Tedarik Bürokrasi Krizi (BAAINBw):** Bütçe artışına rağmen Almanya'nın federal tedarik kurumu **BAAINBw**, aşırı hukuki denetim ve parlamentonun 25 milyon Euro üzerindeki her sözleşmeyi tek tek onaylama zorunluluğu nedeniyle hızlı harcama yapmada ciddi darboğazlar yaşamıştır. Bu durum, acil ihtiyaçlar için ABD'den hazır alıma (F-35A, CH-47F) yönelinmesine yol açarak Fransa'nın "Avrupa'dan Al" (*Buy European*) teziyle gerilim yaratmıştır.

---

## 6. İtalya'nın "Golden Power" Doktrini ve Deniz/Havacılık Stratejisi

İtalya, **Leonardo** ve **Fincantieri** üzerinden hem Avrupa içi konsorsiyumlarda (Eurofighter, MBDA, GCAP, KNDS-Leonardo ortaklığı) hem de küresel ihracatta pragmatik bir denge siyaseti yürütür:
* **Golden Power Yasası:** İtalyan hükümeti, yalnızca dev savunma şirketlerinde değil, stratejik alt yüklenici KOBİ'lerde dahi yabancı (AB dışı ve bazen AB içi) hisse alımlarını, yönetim kurulu kararlarını ve teknoloji transferlerini tek taraflı veto etme yetkisine sahiptir.
* **İhracat Esnekliği:** Almanya'nın katı parlamento kısıtlamalarının aksine İtalya (Fincantieri'nin Mısır, Katar ve ABD Donanması Constellation sınıfı fırkateyn projeleri; Leonardo'nun helikopter ve eğitim uçağı satışları), savunma ihracatını dış politikanın aktif bir enstrümanı olarak kullanır.

---

## 7. AB Savunma Sanayii Stratejisi (EDIS) ve Yapısal Reform Arayışı

Avrupa Komisyonu, 2024'te açıkladığı **EDIS (*European Defence Industrial Strategy*)** ile kıtadaki parçalanmışlığı aşmak için üç somut hedef koymuştur:

| EDIS Hedef Göstergesi | 2030 Hedefi | Mevcut Durum ve Zorluk |
| :--- | :---: | :--- |
| **Ortak Tedarik Oranı** | En az %40 | Üye ülkeler hâlâ %80'e yakın oranda ulusal bazda alım yapmaktadır. |
| **AB İçi Savunma Ticareti** | Pazarın %35'i | Ulusal şampiyonları koruma refleksi sınır ötesi rekabeti kısıtlamaktadır. |
| **AB İçi Üretim Payı** | Tedarikin %50'si (2035'te %60) | 2022–2024 arası acil alımların %78'i AB dışından (ağırlıklı ABD ve Güney Kore) yapılmıştır. |

> [!TIP]
> **Sistem Mühendisliği Çıkarımı:** Avrupa'nın "Altın Hisse" modeli, **stratejik varlıkların ulusal elde tutulması** konusunda mükemmel bir hukuki koruma sağlar. Ancak çok uluslu projelerde siyasi *workshare* pazarlıkları yerine **en yetkin mühendislik liderliği (*Best Athlete*)** prensibine geçilmediği ve ESG kaynaklı finansman engelleri kaldırılmadığı sürece Avrupa, bütçe büyüklüğüne kıyasla düşük hız ve yüksek birim maliyet sarmalından çıkamayacaktır.

---

## 🔗 İlgili Bölümler

* [← Ana Sayfa](../README.md)
* [← Önceki Model: Çin ve Rusya](./cin-rusya-devlet-holdingleri.md)
* [Sonraki Model: İsrail Askeri Kuluçka Modeli →](./israil-askeri-kulucka-modeli.md)
* [Tüm Modellerin Karşılaştırmalı Matrisi](./karsilastirmali-matris.md)
