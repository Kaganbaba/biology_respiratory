# Proje: Hücresel Solunum Etkileşimli Modeli

10. sınıf biyoloji performans görevi (MEB 10. Sınıf Biyoloji, 7. Etkinlik, s. 57).
Hazırlayan: Kağan Durak, 10-D.

## Kurallar
- Tek dosya: `index.html`. HTML, CSS ve JS aynı dosyada kalsın; build aracı, framework veya npm paketi ekleme.
- Bütün metinler Türkçe olsun ve 10. sınıf seviyesine uygun, sade bir dille yazılsın.
- Bilimsel içerik yalnızca aşağıdaki "Konu bilgisi" ve "Senaryolar" bölümlerine dayansın. Burada yazmayan bir bilgiyi ekleme. Emin olmadığın bir şey olursa sor.
- Kitapta tam ATP sayısı verilmiyor. ETS için "ATP'nin büyük kısmı" ifadesini kullan, 32, 34, 36 ya da 38 gibi sayılar yazma.
- Sayfa telefonda (400px) ve projeksiyonda (1280px+) düzgün görünsün, açık ve koyu temada okunabilsin.
- Hareketler `prefers-reduced-motion` ayarında kapansın. Butonlar en az 44px olsun.
- Sayfadaki "KAĞAN DURAK · 10-D" yazısı kalsın.

## Konu bilgisi (kitap s. 56–62)
- Hücresel solunum: besinlerin hücrede parçalanıp ATP elde edilmesi. Nefes alıp vermeyle aynı şey değildir.
- Denklem: C₆H₁₂O₆ + 6O₂ → 6CO₂ + 6H₂O + ATP + ısı
- Oksijenli solunum bazı prokaryotlarda ve tüm ökaryotlarda görülür. Ökaryotlarda sitoplazmada başlar, mitokondride biter.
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

## Senaryolar ("Bir şey bozulursa ne olur?")
Her senaryoda şunlar gösterilsin: hangi evre etkilenir, hangisi durur, hangisi devam eder, ATP üretimi ne kadar azalır (çok / az / neredeyse hiç), neyin biriktiği ve neyin bittiği.

1. **Oksijen yok**
   - ETS'nin sonunda elektronları alacak madde kalmaz, zincir tıkanır ve ATP üretimi büyük ölçüde durur.
   - NADH boşalamaz, NAD⁺ tükenir. Bu yüzden piruvatın oksidasyonu ve Krebs döngüsü de durur.
   - Hücreye yalnızca glikolizin az ATP'si kalır.
2. **ETS'de bir taşıyıcı bozuk**
   - Elektronlar bozuk taşıyıcıda takılır, ondan sonraki taşıyıcılara geçemez. Sonuç oksijensizliğe benzer.
   - Ortamda oksijen olsa bile su oluşmaz ve ATP üretimi düşer.
3. **NAD⁺ yetersiz**
   - Elektronları taşıyacak "boş kamyonet" kalmaz.
   - Glikoliz, oksidasyon ve Krebs yavaşlar, ETS'ye az elektron gider ve ATP azalır.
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
7. **Sıcaklık çok yüksek veya çok düşük**
   - Enzimler iyi çalışamaz ve bütün evreler yavaşlar.
8. **Glikoz yok**
   - Glikoliz başlayamaz ve zincirin hiçbir basamağına yakıt gitmez.
   - Not: Hücreler yağ ve proteinleri de solunumda kullanabilir; bu konu 1.8'de (s. 63) işleniyor. Ayrıntıya girme, sadece bu notu göster.
