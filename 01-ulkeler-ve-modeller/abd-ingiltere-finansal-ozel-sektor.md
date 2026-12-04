[← Ana Sayfa](../README.md) | [Karşılaştırmalı Matris →](./karsilastirmali-matris.md)

# 🇺🇸🇬🇧 Finansal-Endüstriyel Özel Sektör Modeli: ABD ve Birleşik Krallık

> [!NOTE]
> **Arketip Özeti:** Bu modelde devlet doğrudan savunma üretimi yapmaz; **regülatör**, **temel Ar-Ge fonlayıcısı** ve **monopson (tek alıcı)** rolünü üstlenir. Üretim, sistem entegrasyonu ve sermaye tahsisi halka açık dev özel şirketler (Prime Contractors) ile risk sermayesi destekli yeni nesil savunma girişimleri (*New Defense*) tarafından yürütülür.

---

## 1. Tarihsel Evrim ve "Son Akşam Yemeği" (The Last Supper) Konsolidasyonu

Soğuk Savaş'ın sona ermesiyle birlikte ABD savunma bütçesindeki tedarik kalemlerinde yaşanan sert daralma, 1993 yılında dönemin ABD Savunma Bakan Yardımcısı William Perry'nin Pentagon'da önde gelen savunma CEO'larını bir araya getirdiği ve tarihe **"Son Akşam Yemeği" (*The Last Supper*)** olarak geçen toplantıyla yapısal bir kırılmaya dönüştü. Pentagon, sektörün yarısının ayakta kalamayacağını açıkça bildirerek yatay ve dikey birleşmeleri (M&A) teşvik etti.

Bu süreç sonunda 1990'ların başında **51 olan ana havacılık ve savunma yüklenicisi sayısı**, 2000'li yıllara gelindiğinde **5 dev ana yükleniciye (*Big Five Primes*)** indirgendi. Birleşik Krallık ise benzer bir konsolidasyonu 1999'da British Aerospace ile Marconi Electronic Systems'in birleşerek **BAE Systems**'i oluşturmasıyla tamamladı.

| Ana Yüklenici (Prime) | Menşei | Ana Uzmanlık Alanları | Öne Çıkan Amiral Gemisi Platformlar |
| :--- | :--- | :--- | :--- |
| **Lockheed Martin** | ABD | Taktik havacılık, füze savunma, uzay, döner kanat (Sikorsky) | F-35 Lightning II, F-22, HIMARS, THAAD, PAC-3 |
| **RTX (Raytheon)** | ABD | Sensörler, radarlar, güdümlü mühimmat, uçak motorları (Pratt & Whitney) | Patriot, AMRAAM, Tomahawk, F135 Motoru |
| **Northrop Grumman** | ABD | Stratejik bombardıman, uzay sistemleri, otonom İHA, nükleer caydırıcılık | B-21 Raider, Sentinel ICBM, RQ-4 Global Hawk |
| **General Dynamics** | ABD | Nükleer denizaltılar, zırhlı kara araçları, muharebe BT (GDIT) | Virginia/Columbia Sınıfı Denizaltı, M1 Abrams |
| **Boeing Defense** | ABD | Hava tankerleri, deniz karakol, ağır nakliye, uzay | P-8 Poseidon, KC-46, AH-64 Apache, F-15EX |
| **BAE Systems** | Birleşik Krallık | Deniz platformları, elektronik harp, zırhlı araçlar, mühimmat | Type 26 Fırkateyn, Astute Sınıfı, Eurofighter/GCAP |
| **Rolls-Royce** | Birleşik Krallık | Gaz türbin motorları, nükleer denizaltı tahrik sistemleri | EJ200, F135 LiftSystem, AUKUS Nükleer Reaktör |

---

## 2. Kurumsal Mimari, Ar-Ge ve Değer Zinciri

ABD ve İngiltere modelinde inovasyon, devletin erken aşama yüksek riski üstlenmesi (TRL 1–4) ve olgunlaşan teknolojilerin özel sektör tarafından ürünleştirilmesi (TRL 5–9) esasına dayanır.

* **DARPA (Defense Advanced Research Projects Agency):** 1958'de Sputnik krizine yanıt olarak kurulan DARPA, 3–5 yıllık sabit süreli program yöneticileriyle çalışır. Klasik tedarik bürokrasisinden muaftır; internet (ARPANET), GPS, stealth (hayalet uçak) teknolojisi ve otonom araçlar gibi paradigma değiştirici yenilikleri doğurmuştur.
* **DIU (Defense Innovation Unit) ve DASA (Birleşik Krallık):** Geleneksel Prime şirketlerinin dışında kalan Silikon Vadisi tabanlı çift kullanımlı (*dual-use*) girişimleri hızlı sözleşme mekanizmalarıyla (**OTA — Other Transaction Authority**) doğrudan sahaya bağlamak için kurulmuştur.
* **Sermaye Piyasaları Entegrasyonu:** Şirketler NYSE ve LSE'de işlem görür. Kurumsal yatırımcılar (Vanguard, BlackRock, State Street vb.) sermaye maliyetini düşürürken, çeyreklik kâr ve hisse geri alımı (*stock buyback*) baskısı oluşturur.

```mermaid
flowchart LR
    subgraph Devlet["Devlet ve Regülasyon (Monopson)"]
        P["Pentagon / UK MoD"]
        D["DARPA & DIU (TRL 1-4 Fonlama)"]
        C["Kongre / Parlamento Bütçe Onayı"]
    end

    subgraph Sermaye["Finansal Ekosistem"]
        W["Wall Street & Borsa (NYSE / LSE)"]
        VC["Savunma Risk Sermayesi (Defense VC)"]
    end

    subgraph Sanayi["Özel Sektör Üretim ve İnovasyon"]
        PR["Big 5 Primes & BAE Systems"]
        ND["New Defense (Anduril, Palantir, Shield AI)"]
        T2["Tier 2-3 Alt Yüklenici Ağı"]
    end

    C --> P
    P -->|"Sözleşme & Tedarik"| PR
    D -->|"Yüksek Riskli Hibe & OTA"| ND
    D -->|"Temel Ar-Ge"| PR
    W -->|"Hisse & Borç Sermayesi"| PR
    VC -->|"Girişim Sermayesi"| ND
    T2 -->|"Alt Bileşenler"| PR
    ND -->|"Yazılım / Otonomi Entegrasyonu"| P
    PR -->|"Temettü & Buyback"| W
```

---

## 3. Sözleşme Rejimi: Cost-Plus vs. Fixed-Price İkilemi

Finansal-endüstriyel modelin politik ekonomisini belirleyen temel mekanizma, Pentagon'un tedarik sözleşme türleridir. İki temel uç arasında kronik bir asimetrik bilgi ve teşvik çatışması yaşanır:

| Kriter | Maliyet + Kâr (*Cost-Plus / CPFF-CPAF*) | Sabit Fiyat (*Firm-Fixed-Price / FFP*) |
| :--- | :--- | :--- |
| **Risk Dağılımı** | Maliyet aşımı riski neredeyse tamamen **devlet** üzerindedir. | Maliyet aşımı riski tamamen **yüklenici** üzerindedir. |
| **Kullanım Alanı** | Yüksek teknolojik belirsizlik içeren Ar-Ge ve prototip aşamaları. | Tasarımı olgunlaşmış seri üretim ve standart mühimmat alımları. |
| **İnovasyon ve Maliyet Etkisi** | Yüklenicinin maliyeti düşürme teşviki zayıflar; "altın kaplama" (*gold-plating*) ve takvim kayması kronikleşir. | Yüklenici verimliliğe odaklanır; ancak agresif teklifler ciddi zararlara (örn. Boeing KC-46, T-7A) yol açabilir. |
| **Tarihsel Örnek** | F-35 Geliştirme Aşaması, SLS Uzay Roketi, Sentinel ICBM. | B-21 Raider (kısmi hibrit), ticari türevli yazılımlar. |

> [!IMPORTANT]
> **Maliyet Şişmesi Paradoksu:** 2000'ler sonrası dönemde Prime şirketler, nakit akışlarının büyük kısmını içsel Ar-Ge'ye (IRAD) veya yeni fabrika kapasitesine yatırmak yerine **hisse geri alımları (buyback)** ve **temettü** ödemelerine yönlendirmiştir. Bu finansallaşma, mühendislik derinliğinin yerini finansal mühendisliğe bırakmasına neden olmuştur.

---

## 4. "New Defense" Dalgası: Yazılım Tanımlı Harp ve Risk Sermayesi

2010'ların sonundan itibaren geleneksel Prime oligopolüne karşı Silikon Vadisi destekli **New Defense** akımı yükselmiştir. Bu şirketler "önce kendi sermayenle geliştir, sonra çalışan ürünü sabit fiyatla sat" (*commercial-first*) felsefesiyle Cost-Plus düzenini sarsmaktadır:

* **Anduril Industries:** *Lattice* yapay zeka komuta-kontrol işletim sistemi, otonom İHA'lar (Altius, Fury) ve sensör kuleleriyle donanımı yazılımın bir uzantısı olarak konumlandırır.
* **Palantir Technologies:** *Gotham* ve *AIP* platformlarıyla savaş alanı veri füzyonu, hedefleme ve lojistik optimizasyonunda yazılım tekelini geleneksel Prime'ların elinden almıştır.
* **Shield AI:** GPS ve iletişimin kesildiği ortamlarda (A2/AD) görev yapabilen *Hivemind* otonom pilot yazılımıyla insansız sürü ve CCA (*Collaborative Combat Aircraft*) programlarında kritik rol oynar.
* **SpaceX (Starlink / Starshield):** Fırlatma maliyetlerini bir mertebe düşürerek ULA (Lockheed–Boeing ortaklığı) tekelini kırmış ve alçak yörünge (LEO) askeri haberleşmesinde standart belirleyici olmuştur.

---

## 5. Yapısal Darboğazlar: Mühimmat Krizi ve Barış Zamanı Optimizasyonu

2022 sonrası Ukrayna savaşı ve Hint-Pasifik caydırıcılık gereksinimleri, ABD-İngiltere modelinin en büyük yapısal zafiyetini ortaya çıkardı: **Yüksek yoğunluklu konvansiyonel bir savaşta seri üretim (surge) kapasitesinin yetersizliği.**

1. **Tam Zamanında (Just-in-Time) Tedarik Kırılganlığı:** Barış zamanı kârlılığını maksimize etmek için stokların ve yedek üretim hatlarının kapatılması; 155 mm topçu mühimmatı, Javelin, Stinger ve Patriot önleme füzelerinin üretimini artırmayı yıllar süren bir darboğaza sokmuştur.
2. **Alt Yüklenici (Tier 2–3) Çöküşü:** Katı roket yakıtı motorları (SRM), dökümhaneler, hassas optik ve özel alaşım üreten yüzlerce küçük işletme son 30 yılda piyasadan çekilmiş; tek kaynaklı (*single-source*) kırılganlıklar doğmuştur.
3. **Deniz İnşa Kapasitesi Erozyonu:** ABD tersaneleri, nükleer denizaltı ve muhrip bakım-inşa takvimlerinde ciddi gecikmeler yaşarken (AUKUS hedefleri dahil), Çin'in gemi inşa kapasitesinin çok gerisinde kalmıştır.

> [!WARNING]
> **Stratejik Çıkarım:** Finansal-endüstriyel özel sektör modeli, **çığır açıcı inovasyon ve yüksek teknoloji platformlarda** küresel liderliğini korumaktadır; ancak yüksek adetli, düşük maliyetli ve yıpratma savaşına dayanıklı üretim kapasitesi için devletin uzun vadeli alım garantileri (*multi-year procurement*) ve stratejik stok politikalarıyla piyasaya yeniden müdahale etmesi zorunlu hale gelmiştir.

---

## 6. Birleşik Krallık Boyutu: Savunma Bakanlığı (MoD), DE&S ve AUKUS/GCAP Dinamikleri

Birleşik Krallık, ABD ile aynı finansal-özel sektör genetiğini paylaşmakla birlikte daha küçük bir iç bütçeye sahip olduğu için **stratejik ortaklıklar ve seçici niş üstünlük** üzerine kurulu bir varyant uygular:

* **DE&S (*Defence Equipment and Support*):** Tedarik ve lojistiği yöneten bu yapı, Soğuk Savaş sonrası "en ucuz ticari teklif" (*Value for Money*) odaklı yaklaşımı nedeniyle Ajax zırhlı aracı ve Type 45 muhriplerinin tahrik sistemi gibi programlarda ciddi gecikme ve maliyet aşımları yaşamıştır.
* **BAE Systems'in Transatlantik Kimliği:** BAE Systems, gelirlerinin yaklaşık %45'ini ABD'deki yan kuruluşu (**BAE Systems Inc.**) üzerinden elde eden ve Pentagon'un doğrudan Tier-1 yüklenicisi olarak kabul edilen tek Avrupalı devdir.
* **AUKUS ve GCAP Konsorsiyumları:** İngiltere, nükleer tahrikli denizaltı (SSN-AUKUS — Rolls-Royce reaktörleri) ve 6. nesil savaş uçağı (**GCAP** — İngiltere, İtalya, Japonya) projeleriyle ABD ve Hint-Pasifik tedarik zincirlerine derinlemesine entegre olarak ulusal ölçek kısıtını aşmaya çalışmaktadır.

---

## 7. Güncel Reform Girişimleri: Replicator, NDIA ve Tedarik Modernizasyonu

Pentagon, 2023–2026 döneminde Prime oligopolünün yarattığı hantallığı kırmak için üç temel yapısal reformu devreye almıştır:

1. **Replicator İnisiyatifi:** Çin'in sayısal üstünlüğünü (*mass*) dengelemek amacıyla 18–24 ay içinde binlerce düşük maliyetli, yıpranabilir (*attritable*) otonom hava/deniz/kara sistemini *New Defense* şirketlerinden hızlı tedarikle sahaya sürme programı.
2. **MOSA (Modüler Açık Sistem Mimarisi) Zorunluluğu:** Prime şirketlerin platformları kapalı donanım/yazılım ekosistemlerine ("vendor lock-in") hapsetmesini engellemek için tüm yeni Pentagon ihalelerinde açık arayüz standartları yasal zorunluluk haline getirilmiştir.
3. **Çok Yıllı Tedarik (*Multi-Year Procurement — MYP*):** Mühimmat üreticilerine (Patriot PAC-3, GMLRS, JASSM, LRASM) tek yıllık bütçe yerine 5 yıllık kesin alım garantisi verilerek özel sektörün yeni fabrika ve alt yüklenici yatırımı yapması teşvik edilmektedir.

| Reform Mekanizması | Hedeflediği Darboğaz | Beklenen Sistemik Etki |
| :--- | :--- | :--- |
| **OTA (Other Transaction Authority)** | FAR (Federal Acquisition Regulation) bürokrasisi | Start-up'ların sözleşme süreçlerinin 24 aydan 3–6 aya inmesi |
| **MOSA Zorunluluğu** | Prime şirketlerin fikri mülkiyet ve bakım tekeli | Üçüncü parti yazılımların (Shield AI, Palantir) tak-çalıştır entegrasyonu |
| **OSC (Office of Strategic Capital)** | Tier 2–3 kritik bileşenlerde özel sermaye eksikliği | Çip, nadir toprak ve roket yakıtı tesislerine düşük faizli kamu-özel kredi |
| **Replicator / DIU Ölçeklenmesi** | Yüksek birim maliyetli az sayıda platform tuzağı | Yazılım tanımlı, sürü tabanlı ve ucuz otonom sistemlerin kitle üretimi |

---

## 8. Sistem Mühendisliği Özeti: Modelin Çıkarımları

* **Başarılı Olduğu Alanlar:** TRL 1–4 arası yüksek riskli temel araştırma (DARPA), derin sermaye piyasalarıyla Ar-Ge finansmanı, yazılım tanımlı harp (AI/C2) ve küresel standart belirleme.
* **Kırılgan Olduğu Alanlar:** Barış zamanı hissedar kâr baskısının yarattığı üretim kapasitesi daralması, Cost-Plus sözleşmelerin tetiklediği aşırı maliyet şişmesi ve yüksek yoğunluklu konvansiyonel mühimmat tedariki.

---

## 🔗 İlgili Bölümler

* [← Ana Sayfa](../README.md)
* [Sonraki Model: Çin ve Rusya — Merkezi Devlet Holdingleri →](./cin-rusya-devlet-holdingleri.md)
* [Tüm Modellerin Karşılaştırmalı Matrisi](./karsilastirmali-matris.md)
