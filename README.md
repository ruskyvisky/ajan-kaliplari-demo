# Yapay Zeka Ajanları: 5 Yöntem (Demo Dosyaları)

Bu repo, Ruskyvisky YouTube kanalındaki **5 Ajan Yöntemi** videosunda kullanılan tüm örnek dosyaları ve promptları içerir. Kod yazmadan, doğrudan Claude (veya herhangi bir sohbet penceresi) üzerinden aynı örnekleri kendin deneyebilirsin.

> Tüm dosyalar eğitim ve demo amaçlı kurgu metinlerdir.

## Dosyalar ve Yöntemler

| # | Yöntem | Demo Dosyası | Ne Yapıyoruz? |
|---|---|---|---|
| 1 | **Zincirleme** (Prompt Chaining) | [`1-toplanti-dokumu.md`](./1-toplanti-dokumu.md) | Önce kararları çıkar, insan kontrolü ekle, sonra e-posta yaz, son adımda denetle |
| 2 | **Yönlendirme** (Routing) | [`2-destek-mesajlari.md`](./2-destek-mesajlari.md) | Destek mesajlarını `fatura / teknik / hesap` diye etiketle, her türü kendi talimatıyla yanıtla |
| 3a | **Paralel Çalıştırma: Bölme** | [`3-kira-sozlesmesi.md`](./3-kira-sozlesmesi.md) | Aynı sözleşmeyi 3 temiz oturumda para, süre ve sorumluluk gözüyle inceleyip tek risk listesinde birleştir |
| 3b | **Paralel Çalıştırma: Oylama** | [`4-supheli-eposta.md`](./4-supheli-eposta.md) | Aynı şüpheli e-postayı 3 ayrı temiz oturuma sorup çoğunluk kararına bak |
| 4 | **Şef ve İşçiler** (Orchestrator-Workers) | *(Dosya yok, doğrudan prompt)* | Alt görevleri baştan bilmediğin bir araştırmayı şefe böldür, her maddeyi ayrı işçi oturumunda araştır |
| 5 | **Üretici ve Denetçi** (Evaluator-Optimizer) | [`5-menu.md`](./5-menu.md) | Bir oturumda çeviri yaptır, ikinci temiz oturumda net kurallarla denetletip `GEÇTİ` alana kadar düzelt |

## Videoda Kullanılan Promptlar

### 1. Zincirleme (`1-toplanti-dokumu.md`)
- **Adım 1:** `Bu dökümden alınan kararları madde madde çıkar. Başka bir şey yazma.`
- **Adım 2:** `Bu kararlarla müşteriye kısa ve samimi bir e-posta yaz.`
- **Adım 3 (Kontrol):** `Bu e-postada kararlarda olmayan bir bilgi var mı? Varsa göster.`

### 2. Yönlendirme (`2-destek-mesajlari.md`)
- **Yönlendirici:** `Her mesajı fatura, teknik ya da hesap diye etiketle. Yalnız tablo ver.`
- **Uzman oturum:** İlgili türdeki mesajları yeni oturuma taşıyıp yalnız o türe ait kurallarla yanıtlat.

### 3. Paralel Çalıştırma
- **Bölme (`3-kira-sozlesmesi.md` — 3 ayrı yeni oturum):**
  1. `Yalnız para maddelerine bak: kira, artış, depozito.`
  2. `Yalnız sürelere ve fesih şartlarına bak.`
  3. `Yalnız sorumluluklara bak: tadilat, arıza, hasar kimde.`
  - **Birleştirme (4. oturum):** `Bunları kiracı için tek bir risk listesinde birleştir, en riskliden başla.`
- **Oylama (`4-supheli-eposta.md` — 3 ayrı yeni oturum):**
  - `Bu e-posta dolandırıcılık mı? Önce yalnız evet ya da hayır yaz, sonra tek cümle gerekçe.`

### 4. Şef ve İşçiler
- **Şef:** `Ankara'da küçük bir kafe açmak istiyorum. Bu araştırma için hangi alt görevler gerekir? Yalnız liste ver.`
- **İşçi:** Listeden tek bir maddeyi yeni oturuma verip araştırmasını iste, sonuçları şef oturumunda birleştir.

### 5. Üretici ve Denetçi (`5-menu.md`)
- **Üretici:** `Bu menüyü İngilizceye çevir.`
- **Denetçi (yeni oturum):** Fiyatların değişmemesi, yemek adlarının (İskender, Lahmacun vb.) çevrilmemesi ve her yemeğin altında tek cümle açıklama olması kurallarını ver; `Kurallara uyuyorsa yalnız GEÇTİ yaz, uymuyorsa hataları listele.`

---

## Hangi Yöntemi Seçmelisin? (6 Soru)

1. Tek komut yetiyor mu? → Yetiyorsa orada dur.
2. Adımlar belli mi? → **Zincirleme**
3. Gelen işler farklı türlerde mi? → **Yönlendirme**
4. Parçalar birbirinden bağımsız mı? → **Paralel çalıştırma**
5. Alt görevler baştan bilinmiyor mu? → **Şef ve işçiler**
6. Kuralların net mi, düzelttikçe iyileşiyor mu? → **Üretici ve denetçi**

## Kaynak

- Anthropic — [Building Effective Agents](https://www.anthropic.com/engineering/building-effective-agents)
- Anthropic Claude Cookbooks — [`patterns/agents`](https://github.com/anthropics/claude-cookbooks/tree/main/patterns/agents)
