[← Ana Sayfa](../README.md) | [← Yarı İletken ve Çip Egemenliği](./yari-iletken-gan-ve-savunma-cip-egemenligi.md) | [Kritik Hammaddeler ve Mühimmat Ekonomisi →](./kritik-hammaddeler-enerjetikler-ve-muhimmat-ekonomisi.md)

# 🔥 İtki Sistemleri, Jet Motoru Metalurjisi ve Stratejik Egemenlik: Savunma Sanayiinin En Zor Bariyeri

Küresel savunma sanayiinde bir savaş uçağı gövdesi tasarlamak, kompozit kanat üretmek veya modern bir görev bilgisayarı yazmak bugün 15–20 ülkenin erişebildiği mühendislik kabiliyetleridir. Buna karşılık, **yüksek performanslı askeri turbofan jet motoru**, **ağır sınıf turboşaft**, **süpersonik ramjet** ve **1.500 bg tank güç grubu (motor + transmisyon)** geliştirebilmek, dünyada yalnızca 4–5 ülkenin tam bağımsız olarak aşabildiği en yüksek **Katman 1** teknoloji duvarıdır.

Bunun temel nedeni, itki sistemlerinin klasik makine mühendisliğinin ötesinde; **ileri malzeme bilimi**, **kuantum/kristalografik metalurji**, **aşırı termodinamik**, **yüksek devirli rotordinamik** ve **on binlerce saatlik deneysel test verisi (know-how)** gerektirmesidir. Bir jet motoru tersine mühendislikle birebir ölçülüp kopyalansa dahi, alaşımın döküm profili, soğutma kanallarının iç geometrisi ve ısıl işlem reçetesi bilinmeden aynı ömür ve itki değerine ulaşılamaz.

> [!CAUTION]
> **Fiziksel Sınırların Ötesinde Çalışma:** Modern bir 5. nesil savaş uçağı motorunun yüksek basınç türbini (HPT), yaklaşık **1.650 °C – 1.750 °C (1.920–2.020 K)** türbin giriş sıcaklığında (TIT) ve dakikada **15.000+ devirde** çalışır. Bu sıcaklık, kanatçığı oluşturan nikel bazlı süperalaşımın kendi **ergime noktasının (~1.350 °C) yaklaşık 300–400 °C üzerindedir**. Motorun saniyeler içinde erimemesini sağlayan şey, malzeme biliminin zirvesindeki dört katmanlı mühendislik mimarisidir.

---

## 1. Sıcak Bölüm (Hot-Section) Metalurjisi ve Malzeme Bilimi Darboğazları

Bir askeri gaz türbin motorunun performansını belirleyen temel ölçütler **itki/ağırlık oranı (T/W)**, **özgül yakıt tüketimi (SFC)** ve **revizyonlar arası ömür (TBO)** değerleridir. Bu üç parametreyi doğrudan belirleyen çekirdek teknolojiler sıcak bölümde (yanma odası ve yüksek basınç türbini) yoğunlaşır:

1. **Tek Kristal (Single-Crystal — SX) Nikel Bazlı Süperalaşımlar:** Geleneksel çok kristalli (polycrystalline) metallerde yüksek sıcaklık ve merkezkaç kuvveti altında tahribat, **tane sınırlarından (grain boundaries)** başlayan sürünme (creep) ve yorulma çatlaklarıyla gerçekleşir. 2. ve 3. nesil tek kristal süperalaşımlar (örneğin **CMSX-4, Rene N5/N6**), vakumlu Bridgman fırınlarında yönlü katılaştırma (directional solidification) ile tüm kanatçığı tek bir kristal kafesi olarak büyütür; böylece tane sınırları tamamen yok edilir. Alaşıma eklenen %3–6 oranındaki **Renyum (Re)** ve **Rutenyum (Ru)** elementleri, yüksek sıcaklıkta atomik difüzyonu yavaşlatarak sürünme ömrünü katlar.
2. **Termal Bariyer Kaplamalar (TBC — Thermal Barrier Coatings):** Tek kristal kanatçığın yüzeyi, elektron demeti fiziksel buhar biriktirme (**EB-PVD**) yöntemiyle uygulanan **Yitriya ile Stabilize Edilmiş Zirkonya (YSZ)** seramik tabakasıyla kaplanır. Yalnızca 150–300 mikron kalınlığındaki bu sütunsu seramik zırh, metal yüzey sıcaklığını **100 °C – 150 °C** düşürür.
3. **Mikro-Film Soğutma Mimarisi:** Kompresörden çekilen nispeten serin basınçlı hava (~600 °C), kanatçığın içindeki serpantin kanallardan geçirilerek lazer veya EDM ile açılmış yüzlerce mikroskobik delikten dış yüzeye üflenir. Bu ince hava filmi, yanma gazlarıyla metal arasında termal bir yastık oluşturur.
4. **Seramik Matrisli Kompozitler (SiC/SiC CMC):** 5. ve 6. nesil motorlarda (örneğin GE XA100, IHI XF9-1) nikel süperalaşımların yerini almaya başlayan **Silisyum Karbür fiber takviyeli Silisyum Karbür (SiC/SiC CMC)** parçalar, metalin **üçte biri ağırlığında** olup 1.300 °C+ sıcaklıkta soğutma havası ihtiyacını dramatik biçimde azaltır; bu da doğrudan daha yüksek itki ve daha düşük kızılötesi (IR) iz anlamına gelir.
5. **Blisk (Blade Integrated Disk) ve FADEC:** Kompresör kademelerinde kanatçık ile diskin tek parça titanyum/nikel bloktan 5 eksenli CNC veya elektrokimyasal işleme (ECM) ile üretildiği **Blisk** mimarisi ağırlığı %20–30 düşürür. Tüm bu termodinamik denge ise milisaniyeler içinde yakıt akışını, değişken stator açısını ve nozul geometrisini yöneten çift yedekli **FADEC** (*Full Authority Digital Engine Control*) dijital kontrol bilgisayarıyla sağlanır.
6. **Eklemeli İmalat (Metal 3D Printing — LPBF/EBM) ve Değişken Çevrim (Adaptive Cycle):** Modern yanma odası yakıt nozulları (GE LEAP örneği) ve karmaşık soğutma geometrileri artık onlarca kaynaklı parça yerine **Inconel 718 / Ti-6Al-4V** tozundan lazerle tek parça basılmaktadır. 6. nesil savaş uçakları için geliştirilen **üç akışlı değişken çevrimli motorlar (AETP)** ise uçuş sırasında baypas oranını değiştirerek hem süpersonik yüksek itki hem de uzun menzilli yakıt ekonomisi sağlamaktadır.

### 1.1 Jet Motoru Sıcak Bölüm ve Metalurji Bağımlılık Zinciri

```mermaid
flowchart TD
    subgraph RAW["1. Nadir Metaller & Hammadde"]
        NI["Ultra Saf Nikel (Ni) & Kobalt (Co)"]
        RE["Renyum (Re) • Rutenyum (Ru) • Hafniyum (Hf)"]
        TI["Havacılık Sınıfı Titanyum Süngeri & SiC Fiber"]
    end

    subgraph PROC["2. İleri Metalurji & Üretim Prosesleri"]
        VIM["Vakumlu İndüksiyon Ergitme (VIM / VAR)"]
        SX["Bridgman Vakum Fırını\nTek Kristal (SX) Hassas Döküm"]
        TBC["EB-PVD Termal Bariyer Kaplama (YSZ)\n& Lazer Mikro-Soğutma Delme"]
        CMC["SiC/SiC CMC Otoklav & Kimyasal Buhar İnfiltrasyonu (CVI)"]
        BLISK["5 Eksenli CNC / ECM Blisk & Şaft İşleme"]
    end

    subgraph CORE["3. Motor Çekirdeği (Gas Generator)"]
        HPC["Yüksek Basınç Kompresörü (HPC)"]
        COMB["Düşük Emisyonlu Yanma Odası"]
        HPT["Yüksek Basınç Türbini (HPT)\nTIT > 1.650 °C • 15.000+ RPM"]
    end

    subgraph CTRL["4. Kontrol & Doğrulama"]
        FADEC["Çift Yedekli FADEC & Sensör Ağı"]
        TEST["İrtifa Test Merkezi & 10.000+ Saat Kalifikasyon"]
    end

    NI --> VIM
    RE --> VIM
    TI --> BLISK
    TI --> CMC

    VIM --> SX
    SX --> TBC
    TBC --> HPT
    CMC --> COMB
    CMC --> HPT
    BLISK --> HPC

    HPC --> COMB
    COMB --> HPT
    FADEC -->|"Yakıt / Hava / Stator Kontrolü"| COMB
    HPT --> TEST
    FADEC --> TEST
```

### 1.2 İtki Sınıflarına Göre Mühendislik Darboğazları ve Geliştirme Maliyetleri

Askeri itki sistemleri tek tip değildir; bir seyir füzesi turbojeti ile 5. nesil savaş uçağı turbofanı veya 65 tonluk bir ana muharebe tankı güç grubu tamamen farklı termodinamik, ömür ve maliyet optimizasyonlarına tabidir. Özellikle havacılık motorlarında tek bir kilogram ağırlık artışı, uçak gövdesi ve yakıt yükünde **4 ila 6 kilogramlık kartopu etkisi** yaratır.

| İtki Sınıfı | Tipik Çalışma Ömrü (TBO) | Kritik Sıcaklık / Basınç Rejimi | En Zorlu Mühendislik Darboğazı | Tipik Geliştirme Süresi & Yatırım |
| :--- | :--- | :--- | :--- | :--- |
| **5. Nesil Art Yakıcılı Turbofan** | 4.000–6.000+ saat (modüler) | TIT > 1.650 °C, OPR > 30:1 | 3. Nesil SX kanatçık, SiC/SiC CMC, süperseyir ve düşük IR nozul | 10–15 yıl • 3–8 Milyar $ |
| **Askeri Turboşaft (Helikopter)** | 3.000–5.000 saat | TIT ~1.350–1.500 °C, yüksek devir | Küçük ölçekli hassas SX kanatçık, hızlı gaz tepkisi, kum/toz erozyonu | 7–10 yıl • 0,5–1,5 Milyar $ |
| **Seyir Füzesi Turbojeti** | 10–50 saat (tek kullanımlık) | TIT ~1.100–1.250 °C | Kompakt çap (< 350 mm), düşük yakıt tüketimi, 10 yıl raf ömrü (canister) | 4–6 yıl • 50–150 Milyon $ |
| **Süpersonik Ramjet / VFDR** | Dakikalar (Mach 3–5) | Yanma odası > 2.000 °C | Değişken hava alığı şok kontrolü, bor/metalize katı yakıt, termal yalıtım | 6–10 yıl • 200–600 Milyon $ |
| **1.500 bg Tank Güç Grubu** | 1.500–2.000 saat (ağır arazi) | Yüksek tork, > 50 °C çöl ortamı | Çapraz tahrikli **hidromekanik transmisyon**, soğutma paketi hacmi (kW/m³) | 6–9 yıl • 300–800 Milyon $ |

> [!NOTE]
> **Ömür ve Performans Ödünleşimi (Trade-Off):** Bir seyir füzesi turbojeti (örneğin KTJ-3200) yalnızca tek görevlik 10–50 saatlik ömür için optimize edildiğinden daha basit alaşımlarla 4–6 yılda geliştirilebilirken; insanlı savaş uçağı motoru (TF35000) binlerce termal çevrime (düşük devirden tam art yakıcıya saniyeler içinde çıkış) dayanmak zorunda olduğundan geliştirme süresi ve maliyeti 10 katına çıkar.

---

## 2. "İhracat Lisansı / ITAR Darboğazı": Küresel Vaka Analizleri

Bir ülkenin kendi savaş uçağını, helikopterini veya ana muharebe tankını tasarlaması; itki sistemi yabancı menşeli olduğu sürece **üçüncü ülkelere ihracat özgürlüğü** ve **kriz anında operasyonel sürdürülebilirlik** sağlamaz. Motor üreticisi ülke, **ITAR (International Traffic in Arms Regulations)** veya ulusal ihracat kontrol rejimleri üzerinden tek bir imza ile milyarlarca dolarlık ihracat sözleşmelerini bloke edebilir.

| Vaka / Platform | Geliştirici Ülke | Yabancı İtki / Güç Grubu | Yaşanan Darboğaz ve Stratejik Sonuç |
| :--- | :--- | :--- | :--- |
| **Saab Gripen E/F** | İsveç | ABD — **GE F414-GE-39E** | İsveç uçağın gövdesine, AESA radarına ve MOSA yazılımına tam hakim olsa da; Kolombiya veya üçüncü ülkelere satışlarda ABD Kongresi/ITAR motor onayına tabidir. |
| **KAI KF-21 Boramae** | Güney Kore | ABD — **GE F414-GE-400K** (Hanwha lisanslı montaj) | Güney Kore seri üretimde rekor kırsa da motor çekirdeği ABD lisanslıdır; bu nedenle Hanwha Aerospace 2030'lar için **16.000 lbf sınıfı yerli turbofan** projesini başlatmıştır. |
| **K2 Black Panther** | Güney Kore | Almanya — **MTU MT883 + RENK HSWL 295** | İlk serilerde Alman güç grubu kullanıldı; Doosan DV27K dizel motoru yerlileştirilse de SNT Dynamics yerli şanzımanı uzun dayanıklılık testleri nedeniyle ancak 4. seride tam olgunlaşabildi. |
| **HAL Tejas Mk1A / Mk2** | Hindistan | ABD — **GE F404 / F414** (Yerli **GTRE Kaveri** gecikmesi) | 1986'da başlatılan yerli Kaveri motoru ağırlık ve itki hedeflerini tutturamayınca Tejas tamamen GE motoruna bağlandı; 2023–2025'te GE tedarik zinciri gecikmeleri IAF teslimatlarını dondurdu. |
| **T129 ATAK** | Türkiye | ABD/İngiltere — **LHTEC CTS800-4A** | Pakistan ile imzalanan **30 adetlik (~1,5 milyar dolar)** tarihi ihracat sözleşmesi, ABD'nin motor ihracat lisansını yıllarca onaylamaması nedeniyle iptal edildi. |
| **ALTAY AMT** | Türkiye | Almanya — **MTU / RENK** (Örtülü ambargo) | Seri üretim sözleşmesi imzalanan ALTAY tankı, Almanya'nın motor/transmisyon lisansını reddetmesiyle yıllarca gecikti; Güney Kore (HD Hyundai Infracore/SNT) ara çözümü ve yerli **BATU** devreye alındı. |
| **KAAN (MMU) Blok-10** | Türkiye | ABD — **GE F110-GE-129** (Geçici köprü) | İlk prototipler ve Blok-10/20 uçakları mevcut F110 motorlarıyla uçacak; ancak KAAN'ın gerçek 5. nesil egemenliği ve kısıtsız ihracatı yerli **TF35000** motorunun kalifikasyonuna bağlıdır. |

> [!IMPORTANT]
> **Stratejik Ders:** Yabancı motorla platform geliştirmek, ilk aşamada takvim ve maliyet riskini düşürmek için rasyonel bir "köprü stratejisi" (KAAN–F110 veya K2–MTU örneğindeki gibi) olabilir. Ancak eş zamanlı olarak **Katman 1 yerli motor programı** finanse edilmezse, platform ihracat pazarlarında jeopolitik rehin haline gelir.

### 2.1 Neden Motor Ambargosu "Sök-Tak" ile Aşılamaz? (Sistem Entegrasyon Kilidi)

Bir radar, elektro-optik pod veya görev bilgisayarı ambargoya uğradığında, **MOSA** (*Modular Open Systems Approach*) arayüzleri üzerinden 12–24 ay içinde yerli muadiliyle değiştirilebilir. Buna karşılık bir savaş uçağı veya ana muharebe tankı **motorunun etrafına inşa edilir**:

* **Hava Alığı ve Aerodinamik Eşleşme (Inlet-Engine Compatibility):** Savaş uçağının hava alığı (S-kanal/DSI), seçilen motorun kütle akış debisine (mass flow rate) ve sesüstü şok profiline göre optimize edilir. Farklı bir motora geçiş, uçağın orta/arka gövde yapısının, yakıt hatlarının, ağırlık merkezinin (CG) ve uçuş kontrol yasalarının (FLCC) baştan tasarlanmasını gerektirir.
* **Termal Yönetim ve Elektrik Gücü Bütçesi:** 5. nesil uçaklarda motor yalnızca itki üretmez; aynı zamanda yüksek güçlü AESA radarı, EH sistemleri ve aviyonikler için **megavat/yüzlerce kilovat sınıfında elektrik gücü** ve soğutma havası (bleed air / thermal sink) sağlar.
* **Şasi ve Soğutma Zarfı (Tank Güç Grupları):** 65 tonluk bir tankta farklı bir güç grubuna geçmek (örneğin MTU/RENK'ten Kore veya yerli BATU grubuna), arka motor kompartımanının (engine deck) zırh geometrisinin, egzoz/hava giriş ızgaralarının ve süspansiyon yük dağılımının yeniden mühendisliğini ve binlerce kilometrelik yeni kalifikasyon testlerini zorunlu kılar.

---

## 3. Küresel İtki Ekosistemi Katmanları: Nicel Karşılaştırma Tablosu

Dünyada askeri gaz türbin motoru geliştirme kabiliyeti dört belirgin teknoloji katmanına ayrılır:

| Katman | Ülkeler ve Ana Üreticiler | Örnek Referans Motorlar | İtki/Ağırlık (T/W) | Türbin Giriş Sıcaklığı (TIT) | Tek Kristal & CMC Olgunluğu | Ekosistem Derinliği |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Tier 1 (Tam Egemen Süper Güçler)** | **ABD** (Pratt & Whitney, GE Aerospace), **İngiltere** (Rolls-Royce) | F135, F119, XA100, EJ200 (ortak) | **9:1 – 10,5:1** | 1.700–1.850 °C | 4. Nesil SX + Seri Üretim SiC/SiC CMC + Değişken Çevrim (AETP) | Tam dikey entegrasyon, 70+ yıl veri tabanı, dev sivil havacılık çapraz finansmanı |
| **Tier 1B (Bağımsız Büyük Güçler)** | **Fransa** (Safran), **Rusya** (UEC Saturn / Klimov) | M88, AL-41F1S, Izdeliye 30 (AL-51F1) | **8:1 – 9,5:1** | 1.580–1.720 °C | 3. Nesil SX, yüksek olgunlukta TBC; sınırlı CMC entegrasyonu | Bağımsız askeri çekirdek; Rusya'da TBO ömrü Batı'ya göre daha kısa |
| **Tier 2 (Hızla Yükselen İleri Teknoloji)** | **Çin** (AECC), **Japonya** (IHI) | WS-10C, WS-15 (Emei), XF9-1 | **8,5:1 – 10:1** (hedef) | 1.650–1.800 °C | Çin: 3. Nesil SX seri üretimde; Japonya: Dünya lideri CMC & malzeme bilimi | Çin dev ölçekle TBO açığını kapatıyor; Japonya düşük adetli ama çok yüksek malzeme kalitesinde |
| **Tier 3 (Yükselen Ulusal Ekosistemler)** | **Türkiye** (TEI, TRMotor, Kale), **G. Kore** (Hanwha), **Hindistan** (GTRE) | TS1400, TF6000/10000, TF35000 (geliştirme), KTJ-3200, Kaveri | **6,5:1 – 8,5:1** (hedef) | 1.450–1.650 °C (hedef) | Türkiye: 2. Nesil SX döküm & TBC kabiliyeti kazanıldı (TS1400/TF6000) | İHA/füze/turboşaftta tam başarı; 35.000 lbf sınıfı 5. nesil turbofanda 2030'lar kritik eşik |

### 3.1 Karşılaştırmalı Ders: Çin (AECC / WS-15) vs. Hindistan (GTRE / Kaveri)

Gelişmekte olan savunma ekosistemleri için iki zıt tarihsel deneyim, itki programlarının nasıl yönetilmesi gerektiğini açıkça ortaya koyar:

* **Çin'in "İteratif Ölçek ve Kurumsal Ayrışma" Modeli:** Çin, 2016'da uçak gövdesi üreticisi AVIC'ten motor birimlerini tamamen ayırarak **AECC (Aero Engine Corporation of China)** adlı özerk dev holdingi kurdu ve 20+ milyar dolar uzun vadeli sermaye aktardı. İlk **WS-10A** motorları düşük TBO ömrü (300–500 saat) nedeniyle başarısız görülse de, Çin programı iptal etmeyip *WS-10B/C* serileriyle binlerce adet üreterek saha verisi topladı ve bu birikimle J-20 için 5. nesil **WS-15** motorunu uçuş aşamasına taşıdı.
* **Hindistan'ın "Altyapısız Sıçrama" (Kaveri) Tuzağı:** Hindistan 1986'da başlattığı **GTRE Kaveri** programında, yurt içinde yeterli tek kristal dökümhane, irtifa test hücresi ve süperalaşım metalurji tabanı kurmadan doğrudan yüksek performanslı savaş uçağı motoru hedefledi. Yetersiz fonlama ve DRDO–üretim (HAL) kopukluğu nedeniyle Kaveri 35+ yıl sonra dahi insanlı savaş uçağı isterlerini karşılayamadı ve yalnızca insansız platform (Ghatak UCAV) art yakıcısız motoru olarak revize edildi.

---

## 4. Türkiye'nin Millî İtki Ekosistemi: Platformdan Çekirdeğe Dönüşüm

Türkiye, son 10 yılda yaşadığı T129 ATAK (CTS800), ALTAY (MTU/RENK) ve SOM/ATMACA (Safran TR40) motor ambargolarını yapısal bir sıçramaya dönüştürerek **dört farklı itki sınıfında** (turbojet, turbodizel, turboşaft/turbofan ve kara aracı güç grubu) paralel ulusal programlar inşa etmiştir:

| Kurum | Motor Ailesi / Program | Güç / İtki Sınıfı | Hedef Platformlar | Stratejik Teknoloji Kazanımı |
| :--- | :--- | :--- | :--- | :--- |
| **TEI (TUSAŞ Motor Sanayii)** | **TS1400** (Turboşaft) | 1.400–1.660 shp | T625 GÖKBEY, T129 ATAK (potansiyel) | Türkiye'nin ilk yerli **tek kristal (SX) türbin kanatçığı** dökümü, TBC kaplama ve EASA/SHGM sertifikasyon altyapısı. |
| **TEI** | **PD170 / PD222** (Turbodizel) | 170–225 hp (45.000 ft irtifa) | ANKA, AKSUNGUR, Bayraktar TB3 | Yüksek irtifa çift kademeli turboşarjlı havacılık dizel motoru; seri üretim ve ihracat başarısı. |
| **TEI** | **TF6000 & TF10000** (Turbofan) | 6.000 lbf (kuru) / 10.000 lbf (art yakıcılı) | ANKA-3, KIZILELMA, Hızlı Hücumbot/İnsansız Savaş Uçağı | Art yakıcı (afterburner) teknolojisi ve **TF35000** öncesi çekirdek motor/malzeme doğrulama basamağı. |
| **TRMotor & TEI (SSB)** | **TF35000** (5. Nesil Turbofan) | ~35.000 lbf (art yakıcılı) | Millî Muharip Uçak **KAAN** | Süperseyir (supercruise), yüksek TIT süperalaşım, düşük IR izli nozul ve tam egemen 5. nesil savaş uçağı itkisi. |
| **Kale Arge** | **KTJ-3200 / KTJ-3700 / KTJ-1750** | 1,75 – 3,7 kN (Turbojet) | SOM, ATMACA, KARA ATMACA, ÇAKIR | Fransa'nın TR40 ambargosunu kıran, yüksek hızlı seyir füzelerine tam ihracat özgürlüğü sağlayan yerli turbojet ailesi. |
| **BMC Power** | **BATU / UTKU / TUNA / AZRA** | 400 – 1.500 hp (Kara Güç Grubu) | ALTAY AMT (BATU 1.500 hp), FIRTINA II (UTKU 1.000 hp), ZMA/TTZA | Yalnızca dizel motor bloğu değil; yüksek torklu çapraz tahrikli **yerli transmisyon ve soğutma paketi** entegrasyonu. |
| **TÜBİTAK SAGE / ROKETSAN** | **Katı Yakıtlı & Ramjet / Scramjet** | Süpersonik / Hipersonik (Mach 3–5+) | GÖKDOĞAN, BOZDOĞAN, GÖKHAN, TAYFUN | Kompozit katı yakıt itki sistemleri, değişken akışlı kanallı roket (**VFDR / Ramjet**) ve yüksek sıcaklık termal koruma. |

### 4.1 TF35000 (KAAN Motoru) Geliştirme Mimarisi ve Kademeli Risk Azaltma

35.000 lbf sınıfında bir 5. nesil savaş uçağı motorunu sıfırdan geliştirmek, Hindistan'ın *Kaveri* ve Çin'in *WS-15* deneyimlerinin gösterdiği üzere tek hamlede başarılabilecek bir süreç değildir. Türkiye'nin izlediği kademeli mimari, teknik riskleri aşamalı olarak sönümlemeye dayanır:

1. **Çekirdek Teknoloji Kazanımı (TS1400 → TF6000/TF10000):** TS1400 ile tek kristal döküm, nikel süperalaşım işleme ve FADEC kontrol yazılımı kazanılmış; TF6000/TF10000 ile art yakıcı (afterburner), yüksek basınçlı eksenel kompresör ve daha büyük çaplı sıcak bölüm mühendisliğine geçilmiştir.
2. **Blok-10/20 Köprü Dönemi (F110 Entegrasyonu):** KAAN gövdesinin uçuş zarfı, sensör füzyonu ve silah entegrasyonu F110 motorlarıyla olgunlaştırılırken, TF35000'in motor-gövde arayüzü (elektrik gücü, soğutma debisi, geometrik zarf) aynı takvimde dondurulmaktadır.
3. **Süperseyir (Supercruise) ve Düşük Görünürlük Hedefi:** TF35000, F110 gibi 4. nesil bir motorun kopyası değil; art yakıcı açmadan sesüstü hıza çıkabilen (yüksek kuru itki), düşük kızılötesi (IR) ve radar kesit alanına (RCS) sahip nozul/serpentin tasarımlı, yüksek elektrik üretim kapasiteli bir 5. nesil itki sistemi olarak konumlanmaktadır.

### 4.2 Kara Güç Grubu Mühendisliği: Motor Bloğu Yetmez, Transmisyon Neden Asıl Duvar?

Kamuoyunda tank motoru tartışmaları çoğunlukla 1.500 beygirlik dizel bloğa odaklanır; oysa Güney Kore'nin K2 ve Türkiye'nin ALTAY deneyiminde asıl mühendislik duvarı **çapraz tahrikli (cross-drive) hidromekanik transmisyon ve soğutma paketidir**:

* **Aşırı Tork ve Hidrostatik Dümenleme:** 65 tonluk bir ana muharebe tankı, paletler üzerinde kendi ekseni etrafında dönerken (pivot turn) veya %60 eğimde tırmanırken transmisyon dişlilerine ve kavrama paketlerine muazzam anlık tork biner.
* **Hacimsel Güç Yoğunluğu (kW/m³):** Sivil bir tır veya lokomotif motorundan farklı olarak, zırhlı tank kompartımanında motor + şanzıman + radyatör/fan grubu çok dar bir hacme sığmak zorundadır. +50 °C çöl sıcaklığında motorun hararet yapmaması ve egzoz ısısının termal kameralara hedef vermemesi için yüksek verimli, kompakt soğutma paketi ve özel metalurjik dişli alaşımları gerekir.
* **Alt Bileşen Yerlileştirmesi:** Motor bloğu dökülse dahi; yüksek basınçlı yakıt enjeksiyon sistemi (common-rail), turboşarj, elektronik kontrol ünitesi (ECU), piston segmanları ve krank mili dövmesi yerlileştirilmeden gerçek ambargo bağışıklığı sağlanamaz.

---

## 5. Stratejik Öneriler: İtki Egemenliğinde Sürdürülebilirlik İlkeleri

Jet motoru ve ağır güç grubu geliştirmek, tek bir prototipin test standında çalıştırılmasıyla (ilk ateşleme) tamamlanmaz; asıl zorluk **10.000+ saatlik ömür doğrulaması**, **seri üretim tekrarlanabilirliği (yield)** ve **küresel sertifikasyon** aşamalarıdır:

1. **Ulusal Süperalaşım ve Tek Kristal Döküm Merkezinin Ölçeklenmesi:** Türkiye'nin TF6000/TF10000 ve TF35000 programlarının darboğaza girmemesi için VIM/VAR vakum ergitme, tek kristal hassas döküm ve SiC/SiC CMC üretim kapasitesi **Katman 1 Ulusal Altyapı** statüsünde fonlanmalı; ham nikel/renyum/kobalt stokları stratejik rezerv kapsamına alınmalıdır.
2. **İrtifa Test Merkezi ve Dijital İkiz (Digital Twin) Yatırımı:** Motor geliştirme takvimini 12–15 yıldan 7–9 yıla indirmek için yüksek irtifa/yüksek Mach simülasyon test hücreleri (altitude test facility) yurt içinde tamamlanmalı ve hesaplamalı akışkanlar dinamiği (CFD) / sonlu elemanlar (FEA) dijital ikiz altyapısı ortak kullanıma açılmalıdır.
3. **Sivil Havacılık (MRO ve Alt Parça) Çapraz Finansmanı:** TEI'nin küresel sivil motor üreticilerine (GE, Safran, Pratt & Whitney) kritik parça üretiminden elde ettiği yüksek kalite disiplini (AS9100) ve nakit akışı korunarak; askeri motor Ar-Ge'si sivil/ticari havacılık ve enerji türbini (Dual-Use endüstriyel gaz türbinleri) gelirleriyle desteklenmelidir.
4. **Kara Güç Gruplarında Transmisyon ve Yardımcı Alt Sistem Önceliği:** Tank ve zırhlı araçlarda asıl darboğaz dizel motor bloğundan ziyade **hidromekanik şanzıman, tork konvertörü, yüksek basınçlı enjeksiyon pompası ve soğutma fanı**dır. BATU ve UTKU programlarında bu alt sistemlerin KOBİ tedarik tabanı (Katman 2/3) garanti siparişlerle kalıcı kılınmalıdır.
5. **Stratejik Fikri Mülkiyet (IP) Odaklı Uluslararası Ortaklıklar:** İtki egemenliği "her şeyi tek başına sıfırdan icat etmek" demek değildir. TF35000 gibi dev programlarda — motor çekirdeği fikri mülkiyet hakları ve kısıtsız ihracat lisansı (ITAR-Free) Türkiye'de kalmak şartıyla — özel alt bileşenlerde (örneğin yüksek sıcaklık seramik kaplama, test hücresi kalibrasyonu veya metalurjik dövme) stratejik ortaklıklar geliştirme takvimini 3–5 yıl kısaltabilir.
6. **"Görünmez Alt Bileşen" (C-Class) Bağımlılıklarının Kapatılması:** Bir motorun ana modülleri yerli olsa dahi; dakikada 30.000+ devirde çalışan **havacılık sınıfı hibrit seramik rulmanlar (M50 / M50NiL çeliği)**, **karbon yüzlü yüksek basınç sızdırmazlık contaları (carbon face seals)**, **yüksek sıcaklık türbin pirometreleri** ve **yakıt kontrol servo valfleri** tek bir tedarikçi ambargosuyla seri üretimi durdurabilir. Bu "görünmez C-sınıfı" parçalar için ulusal KOBİ geliştirme çağrıları açılmalıdır.

> [!WARNING]
> **Tedarik Zinciri Kör Noktası:** Küresel jet motoru programlarında gecikmelerin %40'tan fazlası ana tasarımdan değil, **özel dövme (closed-die forging)**, **havacılık rulmanı** ve **yüksek sıcaklık sensörü** gibi niş alt bileşenlerdeki tek-kaynak (single-source) darboğazlarından kaynaklanmaktadır.

### 5.1 Türkiye İtki Egemenliği Fazlı Yol Haritası ve KPI Matrisi

| Faz ve Dönem | Stratejik Odak | Somut Teknik Kilometre Taşları | Başarı Göstergesi (KPI) |
| :--- | :--- | :--- | :--- |
| **Faz 1 (Kısa Vade: 1–3 Yıl)** | Seri Üretim ve Sertifikasyon Olgunlaşması | TS1400 sivil/askeri tip sertifikasyonu ve GÖKBEY seri entegrasyonu; KTJ-3200/3700 tam seri üretim; UTKU & BATU kara aracı saha kalifikasyon testlerinin tamamlanması. | Seyir füzesi ve orta sınıf İHA itkisinde **%100 yerli tedarik**; TS1400 ve BATU'da ilk seri teslimatların başlaması. |
| **Faz 2 (Orta Vade: 3–6 Yıl)** | Art Yakıcılı Turbofan ve Çekirdek Metalurji | TF6000/TF10000'in ANKA-3 ve KIZILELMA ile uçuş kalifikasyonu; TF35000 çekirdek motor (core engine) ilk ateşleme; ulusal 3. nesil SX döküm & SiC/SiC CMC pilot hattı. | İnsansız savaş uçaklarında **ITAR-Free yerli turbofan**; ulusal irtifa test merkezinin devreye alınması; FADEC'te tam yerli çip/yazılım. |
| **Faz 3 (Uzun Vade: 6–10 Yıl)** | 5. Nesil Savaş Uçağı Motoru ve Ramjet/Hipersonik | **TF35000**'in KAAN Blok-30/40 ile uçuş sertifikasyonu ve seri üretimi; GÖKHAN ramjet motorunun envantere girişi; Dual-Use endüstriyel gaz türbini ihracatı. | KAAN'da **%100 kısıtsız küresel ihracat yeteneği**; Türkiye'nin küresel itki ekosisteminde **Tier 2 / Tier 1B** lige yükselişi. |

> [!TIP]
> **Ömür Boyu Maliyet Gerçeği:** Bir askeri jet motorunun 30 yıllık yaşam döngüsü maliyetinin yalnızca **%25–30'u ilk satın alma**, kalan **%70–75'i ise sıcak bölüm yedek parçaları (kanatçık, disk, yanma odası) ve MRO revizyonlarıdır**. Yerli motor egemenliği, yalnızca ambargoyu kırmakla kalmaz; milyarlarca dolarlık 30 yıllık bakım dövizinin yurt içinde kalmasını sağlar.

Özetle itki sistemleri, savunma sanayiinde "sabırlı sermaye" ve kesintisiz devlet-sanayi kararlılığı olmadan aşılamayan tek gerçek egemenlik eşiğidir. Türkiye'nin TS1400, PD170 ve KTJ-3200 ile kırdığı ilk bariyer, TF6000/TF10000 ve BATU ile orta sınıfa taşınmış; **TF35000** ile 5. nesil süper lig hedefine kilitlenmiştir.

> [!NOTE]
> Yarı iletken ve itki sistemleri bir ülkenin teknolojik tavanını belirlerken; uzun süreli yüksek yoğunluklu bir savaşta ordunun ne kadar dayanabileceğini **kritik hammaddeler, enerjetik kimyasallar ve mühimmat seri üretim ekonomisi** belirler. Bu üçüncü kritik sütun, bir sonraki raporda incelenmektedir.

---

[← Ana Sayfa](../README.md) | [← Yarı İletken ve Çip Egemenliği](./yari-iletken-gan-ve-savunma-cip-egemenligi.md) | [Kritik Hammaddeler ve Mühimmat Ekonomisi →](./kritik-hammaddeler-enerjetikler-ve-muhimmat-ekonomisi.md)
