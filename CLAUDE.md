# Proje: Hücresel Solunum Etkileşimli Modeli

10. sınıf biyoloji performans görevi (MEB 10. Sınıf Biyoloji, 7. Etkinlik, s. 57).
Hazırlayan: Kağan Durak, 10-D.

## Kurallar
- Tek dosya: `index.html`. HTML, CSS ve JS aynı dosyada kalsın; build aracı, framework veya npm paketi ekleme.
- Bütün metinler Türkçe olsun ve 10. sınıf seviyesine uygun, sade bir dille yazılsın.
- Bilimsel içerik yalnızca aşağıdaki "Konu bilgisi", "Besinlerin solunuma katılması", "Enerji-metabolizma ilişkisi", "Sindirim bağlantısı", "Senaryolar" ve "Ek bilgi (kitapta yok)" bölümlerine dayansın. Burada yazmayan bir bilgiyi ekleme. Emin olmadığın bir şey olursa sor.
- Kitapta tam ATP sayısı verilmiyor. ETS için "ATP'nin büyük kısmı" ifadesini kullan, 32, 34, 36 ya da 38 gibi sayılar yazma. Besinlerin kcal/g değerleri yazılabilir.
- Sayfa telefonda (400px) ve projeksiyonda (1280px+) düzgün görünsün, açık ve koyu temada okunabilsin.
- Hareketler `prefers-reduced-motion` ayarında kapansın. Butonlar en az 44px olsun.
- Sayfadaki "2026-2027 / 10D" ve altındaki "Etkileşimli model: Kağan Durak · Grup: …" yazısı kalsın. Sunum modunda sığmazsa "2026-2027 / 10D · Kağan Durak" yazılır.
- Sayfanın altındaki "© 2026 Kağan Durak · Tüm hakları saklıdır." yazısı kalsın; sunum modunda gizlidir.

## Konu bilgisi (kitap s. 56–62)
- Hücresel solunum: besinlerin hücrede parçalanıp ATP elde edilmesi. Nefes alıp vermeyle aynı şey değildir.
- Denklem: C₆H₁₂O₆ + 6O₂ → 6CO₂ + 6H₂O + ATP + ısı
- Oksijenli solunum bazı prokaryotlarda ve tüm ökaryotlarda görülür. Ökaryotlarda sitoplazmada başlar, mitokondride biter.
- Prokaryotlarda (bakteri ve arkeler) mitokondri yoktur; oksijenli ve oksijensiz solunumda ETS hücre zarının iç yüzeyindedir (kitap s. 60).
- Mitokondri: dış zar, iç zar, krista (iç zarın kıvrımları), matriks (iç sıvı).

1. **Glikoliz** (sitoplazma, oksijen gerekmez; Görsel 1.24, s. 59)
   - Glikoz (6C) → 2 piruvat (3C)
   - 2 ATP harcanır, 4 ATP üretilir → net 2 ATP
   - 2 NAD⁺ → 2 NADH
   - Oksijenli solunum, oksijensiz solunum ve fermantasyonun ortak ilk basamağı
2. **Piruvatın oksidasyonu** (mitokondri; Görsel 1.25, s. 59)
   - Her piruvattan 1 CO₂ çıkar, 1 NADH oluşur, 2C'lu Asetil-CoA kalır
   - 1 glikoz için toplam: 2 Asetil-CoA, 2 CO₂, 2 NADH
   - Glikoliz ile Krebs döngüsü arasındaki köprüdür
3. **Krebs döngüsü** (matriks; Görsel 1.26, s. 60)
   - Asetil-CoA (2C) + 4C → 6C → 5C → 4C. Her karbon azalışında CO₂ çıkar.
   - 4C'lu molekül tekrar kullanılır, bu yüzden "döngü" denir.
   - 1 glikoz için 2 tur döner. Toplam: 4 CO₂, 6 NADH, 2 FADH₂, 2 ATP
   - FAD + 2e⁻ + 2H⁺ → FADH₂
4. **ETS** (kristalar, iç zar; Görsel 1.27, s. 61)
   - NADH ve FADH₂ elektronlarını zardaki taşıyıcılara bırakır, tekrar NAD⁺ ve FAD olarak geri döner.
   - Elektronlar taşıyıcıdan taşıyıcıya geçerken açığa çıkan enerjiyle ATP'nin büyük kısmı üretilir. Enerjinin bir kısmı ısı olarak kaybolur.
   - Son elektron alıcısı O₂'dir: ½O₂ + 2H⁺ + 2e⁻ → H₂O
   - Protonlar (H⁺) matrikste kalır ve sonda suyun yapımına katılır.
   - Olaylar enzimlerle yürüdüğü için solunum sıcaklıktan etkilenir.
- Toplam elektron taşıyıcı: 10 NADH + 2 FADH₂
- CO₂'deki karbon glikozdan gelir. Solunan O₂ ise suya dönüşür.

**Oksijensiz solunum** (s. 61)
- Son elektron alıcısı O₂ değildir; NO₃⁻, SO₄²⁻, CO₂ veya Fe³⁺ gibi inorganik maddelerdir.
- Bazı bakteri ve arkelerde görülür. Bu canlılar bataklık, dip çamuru, derin toprak ve bağırsak gibi oksijeni az ortamlarda yaşar.
- ETS kullanılır; fermantasyondan farkı budur.
- Oksijenli solunumdan daha az ATP üretilir.

## Besinlerin solunuma katılması (kitap 1.8, s. 63–66)
- Enerji üç temel besin grubundan sağlanır: karbohidrat, yağ, protein.
- Kitaptaki kahvaltı örneği (Görsel 1.28): portakal suyu = karbohidrat, yumurta = protein, tereyağı = yağ.
- Karbon iskeletleri farklı olduğu için her besin solunumun farklı basamağına katılır (Görsel 1.29).
- Karbohidrat → glikoz: glikolizden girer → piruvat → Asetil-CoA → Krebs → ETS.
- Yağ → yağ asitleri + gliserol. Yağ asitleri Asetil-CoA'ya dönüşüp Krebs'e girer. Gliserol (3C) glikolizin ara basamaklarından girer.
- Protein → amino asitler. Önce amino grubu uzaklaştırılır (NH₃). 2C'lu amino asitler Asetil-CoA'dan, 3C'lu amino asitler piruvattan, 4 ve daha fazla karbonlu amino asitler Krebs döngüsünden girer.
- Oksijenli koşulda üçünden de ortak olarak CO₂, H₂O, ATP ve ısı çıkar. Amino asit yıkımında ek olarak azotlu atık oluşur.

## Enerji-metabolizma ilişkisi (kitap 1.10, s. 73–75)
- Besinler sindirildikten sonra kan yoluyla hücrelere taşınır. Hücresel solunumla açığa çıkan enerji ATP sentezinde kullanılır, bu sırada CO₂ ve su çıkar.
- ATP'nin fosfat bağları hidrolizle koparılınca enerji serbest kalır ve şunlarda kullanılır: kas faaliyetleri, biyosentez tepkimeleri, sinirsel iletim, aktif taşıma. Enerjinin bir kısmı ısı olarak çevreye verilir.
- ATP (sözlük tanımı): Hücrenin enerji için kullandığı, enerji taşıyan molekül. Fosfat bağı koparılınca (ATP → ADP + P) enerji açığa çıkar.
- ATP → ADP + P olurken enerji açığa çıkar (ADP ve fosfat s. 19–20'de, fosfat bağlarının hidrolizi s. 75'te geçer).
- Diğer enerji gerektiren olaylar (s. 73): büyüme-gelişme, üreme, yıpranan doku ve organların onarımı, organların çalışması, vücut ısısının korunması.
- Tablo 1.4 (1 gramın enerji değeri): karbohidrat 4,0 kcal/g, yağ 9,0 kcal/g, protein 4,0 kcal/g. Karbohidrat hızlı enerji kaynağıdır; yağ uzun süreli enerji deposudur; protein gerektiğinde enerji verici olarak kullanılır.
- Yağlar bol C-H bağı içerir; karbohidratlara göre daha fazla oksijen kullanarak 2 kat daha fazla ATP üretir.
- Sindirim ve solunum katabolik (yıkım) tepkimelerdir.

## Sindirim bağlantısı (kitap 1.6, tek satırlık özetler)
- Karbohidrat: kimyasal sindirimi ağızda başlar, ince bağırsakta biter → glikoz.
- Protein: midede başlar, ince bağırsakta biter → amino asit.
- Yağ: ince bağırsakta başlar ve biter; safra (enzim değil) yağı damlacıklara ayırır, enzimler yağ asidi + gliserole ayırır.

## Senaryolar ("Bir şey bozulursa ne olur?")
Her senaryoda şunlar gösterilsin: hangi evre etkilenir, hangisi durur, hangisi devam eder, ATP üretimi ne kadar azalır (düzeyler aşağıdaki tabloda), neyin biriktiği ve neyin bittiği.

1. **Oksijen yok**
   - ETS'nin sonunda elektronları alacak madde kalmaz, zincir tıkanır ve ATP üretimi büyük ölçüde durur.
   - NADH boşalamaz, NAD⁺ tükenir. Bu yüzden piruvatın oksidasyonu ve Krebs döngüsü de durur.
   - Hücreye yalnızca glikolizin az ATP'si kalır.
   - Glikolizin sürmesi için gereken NAD⁺ fermantasyonla yenilenir.
2. **ETS'de bir taşıyıcı bozuk**
   - Elektronlar bozuk taşıyıcıda takılır, ondan sonraki taşıyıcılara geçemez. Sonuç oksijensizliğe benzer.
   - Ortamda oksijen olsa bile su oluşmaz ve ATP üretimi düşer.
3. **NAD⁺ yetersiz**
   - Elektronları taşıyacak "boş kamyonet" kalmaz.
   - Glikoliz, oksidasyon ve Krebs yavaşlar, ETS'ye az elektron gider ve ATP azalır.
   - Biriken: işlenemeyen glikoz ve piruvat (yakıt var ama elektronları taşıyacak NAD⁺ yok).
   - Azalan: NADH, CO₂ ve ATP.
   - FAD sadece Krebs'te kullanıldığı ve Krebs de yavaşladığı için FADH₂ de azalır.
   - Ek bilgi: NAD⁺ B3 vitamininden yapılır.
4. **Krebs döngüsünde 4C'lu molekül yeniden oluşamıyor**
   - Yeni gelen Asetil-CoA birleşecek molekül bulamaz ve döngü durur. Asetil-CoA birikir.
   - CO₂, NADH ve FADH₂ üretimi düşer, ETS'ye az elektron gider ve ATP azalır.
   - Glikoliz devam eder.
5. **Piruvat mitokondriye giremiyor**
   - Oksidasyon, Krebs ve ETS beslenemez.
   - Yalnızca glikolizin net 2 ATP'si kalır ve piruvat sitoplazmada birikir.
6. **Kristalar az veya hasarlı**
   - ETS taşıyıcılarının bulunduğu yüzey azalır, ATP üretimi düşer.
   - Glikoliz etkilenmez.
   - Piruvatın oksidasyonu ve Krebs başta çalışır, ama ETS az olduğu için NADH ve FADH₂ yeterince boşalamaz; NAD⁺ ve FAD azalır, bu yüzden oksidasyon ve Krebs de yavaşlar.
   - Biriken: NADH ve FADH₂. Azalan: NAD⁺, FAD, ATP.
7. **Sıcaklık çok yüksek veya çok düşük**
   - Enzimler iyi çalışamaz ve bütün evreler yavaşlar.
   - Belirli bir madde birikmez; bütün evreler birlikte yavaşlar ve ATP azalır.
   - Kitaptaki ifade: olaylar enzimlerle yürüdüğü için hücresel solunum sıcaklıktan etkilenir. Daha fazla ayrıntı ekleme.
8. **Glikoz yok**
   - Glikoliz başlayamaz ve zincirin hiçbir basamağına yakıt gitmez.
   - Not: Hücreler yağ ve proteinleri de solunumda kullanabilir; bu konu 1.8'de (s. 63) işleniyor. Ayrıntıya girme, sadece bu notu göster.

### Senaryo tablosu
✓ sürer, ↓ yavaşlar, ✕ durur. "–" olan yerde sayfada o bilgi gösterilmez.
ATP çubuğunun düzeyleri: normal / az / çok az / neredeyse hiç.

| # | Senaryo | Glikoliz | Oksidasyon | Krebs | ETS | ATP çubuğu | Biriken | Biten / azalan |
|---|---|---|---|---|---|---|---|---|
| 1 | Oksijen yok | ✓ | ✕ | ✕ | ✕ | çok az (yalnızca glikolizin net 2 ATP'si) | NADH | NAD⁺, O₂ |
| 2 | ETS'de bir taşıyıcı bozuk | ✓ | ✕ | ✕ | ✕ | çok az (yalnızca glikolizin net 2 ATP'si) | NADH | NAD⁺ |
| 3 | NAD⁺ yetersiz | ↓ | ↓ | ↓ | ↓ | az | glikoz, piruvat | NAD⁺, NADH, FADH₂, CO₂, ATP |
| 4 | 4C'lu molekül oluşamıyor | ✓ | – | ✕ | ↓ | az | Asetil-CoA | 4C'lu molekül, CO₂, NADH, FADH₂, ATP |
| 5 | Piruvat mitokondriye giremiyor | ✓ | ✕ | ✕ | ✕ | çok az (yalnızca glikolizin net 2 ATP'si) | piruvat | – |
| 6 | Kristalar az veya hasarlı | ✓ | ↓ | ↓ | ↓ | az | NADH, FADH₂ | NAD⁺, FAD, ATP |
| 7 | Sıcaklık çok yüksek veya çok düşük | ↓ | ↓ | ↓ | ↓ | az | belirli bir madde birikmez | ATP |
| 8 | Glikoz yok | ✕ | ✕ | ✕ | ✕ | neredeyse hiç | – | glikoz |

## Ek bilgi (kitapta yok)
Senaryo notları sayfada yalnızca ilgili senaryonun altında, küçük ve ayrı bir not kutusunda gösterilir; ana modelin parçası gibi durmaz.
- "Glikoz yok" senaryosu: Ek bilgi (11. sınıf): İnsülin hormonu glikozun hücreye girmesini sağlar. İnsülin yetersizse (diyabet) kanda glikoz bol olsa bile hücreye giremez; hücre için durum bu senaryoya benzer.
- "Sıcaklık" senaryosu: Ek bilgi (11. sınıf): Tiroit hormonu hücrelerde metabolizma hızını ayarlar. Fazlasında solunum hızlanır, daha çok ısı açığa çıkar; azlığında yavaşlar.
- "Oksijen yok" senaryosu (örnek): Boğulma veya uzun süre nefes tutma gibi durumlarda hücrelere yeterli oksijen gitmez.

Karşılaştırma bölümünün altındaki not (yalnızca sayfada durur, sunum slaytında gösterilmez):
- Dikkat: Oksijensiz yaşamak ≠ oksijensiz solunum. Oksijensiz ortamda yaşayan her canlı oksijensiz solunum yapmaz.
- Örneğin tetanoz bakterisi (Clostridium tetani) oksijensiz ortamda yaşar ama enerjisini ETS kullanmadan fermantasyonla elde eder.
- Derin ve kapalı yaralarda (ör. paslı çivi batması) oksijen az olduğu için çoğalabilir.
- Oksijensiz solunumu fermantasyondan ayıran şey ETS'nin kullanılmasıdır. Fermantasyon: kitap 1.9.

"ATP nereye gidiyor?" bölümündeki açıklama cümleleri:
- Kas faaliyetleri: Yürürken, koşarken ve yüzerken kaslar ATP'deki enerjiyi kullanır.
- Biyosentez: Hücre, amino asitlerden protein yapmak gibi küçük moleküllerden büyük moleküller üretirken ATP harcar.
- Sinirsel iletim: Sinir hücreleri iletim yaparken ATP'deki enerjiyi kullanır.
- Aktif taşıma: Hücre, bazı maddeleri az yoğun ortamdan çok yoğun ortama taşırken ATP harcar.

"ATP nereye gidiyor?" bölümündeki sinirsel iletim çizimi:
- Sinir hücresinden gelen uyarı kasa ulaşınca kas kasılır; iki olayda da ATP kullanılır.
- Motor nöron, uyarıyı kasa taşır (11. sınıf).
- Nöron çeşidi adı olarak yalnızca "motor nöron" yazılabilir; başka nöron çeşidi adı yazma.
- Dört çizim de sade ve şematik kalsın; aktin, miyozin, sodyum-potasyum pompası, sinaps ayrıntısı gibi ek terim yazma.
