# 🤝 Katkıda Bulunma Rehberi (Contributing Guide)

[← Ana Sayfa](README.md)

**Küresel Savunma Sanayii Yapılanmaları** deposu; savunma ekonomisi, sistem mühendisliği, teknoloji politikaları, çift kullanımlı (Dual-Use) medikal mühendislik ve siber-fiziksel güvenlik alanlarında çalışan araştırmacılara, mühendislere ve politika yapıcılara açık bir doktrin ve referans projesidir.

---

## 🎯 Katkı Alanları

Aşağıdaki başlıklar altında yeni dokümanlar, teknik diyagramlar, veri tabloları veya mevcut dokümanlara güncellemeler ekleyebilirsiniz:

1. **Yeni Ülke / Ekosistem İncelemeleri** (`01-ulkeler-ve-modeller/`): İsveç (Saab), Japonya (ATLA/MHI), Brezilya (Embraer), Hindistan (DRDO/HAL), Ukrayna (Brave1) gibi örnekler.
2. **Kurumsal Mimari ve Standartlar** (`02-optimum-model-ve-turkiye-yol-haritasi/`): MOSA, FACE, SOSA, OTA ihale modelleri, fikri mülkiyet (IP) paylaşım sözleşmeleri.
3. **Dual-Use Teknoloji Transferi** (`03-dual-use-saglik-ve-teknoloji-transferi/`): Savunmadan enerji, otomotiv, tarım ve medikal cihazlara aktarım vaka analizleri.
4. **Siber-Fiziksel Güvenlik ve Mevzuat** (`04-siber-guvenlik-ve-veri-egemenligi/`): IoMT tehdit modelleme, IEC 81001-5-1, MDR, KVKK, SBOM ve Zero-Trust mimarileri.

---

## ✍️ Yazım ve Teknik Standartlar

- **Dil ve Üslup:** Analitik, kaynak dayanaklı, akademik ve sistem mühendisliği perspektifine uygun Türkçe (teknik terimler ilk geçişte İngilizce karşılığıyla birlikte verilebilir).
- **Görselleştirme:** Mimari akışlar ve karşılaştırmalar için geçerli GitHub **Mermaid** diyagramları (`flowchart`, `sequenceDiagram`, `quadrantChart`) ve Markdown tabloları kullanın.
- **Navigasyon:** Her dokümanın üst ve alt kısmında `[← Ana Sayfa](../README.md)` ve kardeş doküman bağlantıları yer almalıdır.
- **Bilgi Güvenliği (OPSEC):** Bu depo tamamen açık kaynaklı (OSINT) ve akademik literatüre dayanır. Hiçbir şekilde gizlilik dereceli, ticari sır niteliğinde veya tescilli teknik veri paylaşılmamalıdır.

---

## 🚀 Pull Request Süreci

1. Depoyu fork'layın ve yeni bir dal (branch) oluşturun:
   ```bash
   git checkout -b feature/yeni-ulke-analizi
   ```
2. İlgili dizine dokümanınızı ekleyin ve `README.md` içindeki dizin/navigasyon tablosunu güncelleyin.
3. Mermaid diyagramlarınızın ve Markdown bağlantılarınızın kırık olmadığını doğrulayın.
4. Açıklayıcı bir commit mesajıyla gönderin ve Pull Request açın:
   ```bash
   git commit -m "docs(ulkeler): Isvec Saab ve Nordic savunma modeli eklendi"
   ```

Katkılarınız için teşekkür ederiz!
