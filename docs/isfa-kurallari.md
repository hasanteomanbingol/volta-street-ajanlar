# ISFA Sokak Futbolu Kuralları: Uygulama için özet

Kaynak: `docs/ISFA-STREET-FOOTBALL.pdf` (ISFA Technical Regulation, 7 sayfa). Bu dosya PDF'in uygulamayı ilgilendiren kısımlarının özetidir. "Topluluk kararı" diye işaretli maddeler PDF'in önüne geçer; diğer çelişkilerde PDF geçerlidir. Bu dosyadaki tüm kararlar kesindir.

## 1. Saha ve ekipman (bilgi amaçlı, `venues` için)
- Saha: 20 m × 10 m. Orta daire ve ceza yayı yarıçapı 1,5 m.
- Kale: 90 cm genişlik × 70 cm yükseklik.
- 1. tip penaltı noktası kale çizgisine 1,5 m, 2. tip penaltı noktası 18,5 m uzaklıktadır.
- Top: 3 numara deri top. Spor ayakkabısı zorunlu, numaralı forma ve şort giyilir.

## 2. Kadro
| Kural | Değer | Uygulamadaki karşılığı |
|---|---|---|
| Maçtaki en fazla oyuncu | 5 (3 as + 2 yedek) | `max_matchday_roster = 5`, `players_on_field = 3` |
| Maça başlamak için en az oyuncu | 2 | `min_players_to_start = 2` (altında **hükmen 3-0 yenilgi**, topluluk kararı (2026-12-12), `forfeit_score = 3-0`) |
| Oyuncu değişikliği | Sınırsız | Sınır yok |
| Kaleci | Sabit kaleci yok, kaledeki oyuncu ele dokunamaz | Mevki alanında "kaleci" seçeneği olmaz |
| Sezon boyu takım kadrosu | PDF'te ayrıca tanımlı değil; **topluluk kararı (2026-12-12): maç sınırıyla aynı, 5** | `max_season_roster = 5` |

## 3. Süre
- Normal süre 2 × 15 dakika, devre arası 5 dakika.
- **Eleme maçları:** beraberlikte 2 × 5 dakika uzatma; yine eşitlikte **2. tip penaltılar**.
- Lig maçı beraberlikle biter (PDF'te lig maçında uzatma tanımlı değil).
- Maç dönemleri: `first_half`, `second_half`, `extra_first`, `extra_second`, `shootout`.

## 4. Hakemler ve resmi görevliler
Her maçta 4 görevli bulunur: **baş hakem, yardımcı hakem, sekreter, zaman hakemi**.
- **Zaman hakemi:** maç süresini ve atılan oyuncunun 2 dakikasını tutar, faulleri sayar, maç sonucunu kaydeder.
- **Sekreter:** maç olaylarını kaydeder, molaları duyurur, yedek kulübesini denetler.

Uygulamada görevliler yalnızca **kayıt** olarak tutulur (`match_officials`: head_referee | referee | secretary | timekeeper) ve onları admin atar. **Maçları, sonuçları ve maç olaylarını yalnızca admin girer** (topluluk kararı (2026-12-12)). Hakemlerin ve organizatörlerin uygulamada ayrı bir rolü yoktur.

## 5. Disiplin
- **Sarı kart (uyarı):** sportmenliğe aykırı davranış, karara itiraz, kuralları tekrar tekrar ihlal etme, oyunu geciktirme, 3 m mesafeye uymama, izinsiz sahaya giriş veya sahadan çıkış.
- **Kırmızı kart (oyundan atılma):** ciddi faul, şiddetli hareket, tükürme, gol veya gol fırsatını kasıtlı elle engelleme, açık gol pozisyonunu faulle engelleme, küfür, **aynı maçta ikinci sarı kart**.
- Atılan oyuncu soyunma odasına gönderilir. **2 dakika sonra** takım eksik oyuncunun yerine başka bir oyuncu sokabilir.
- Maç sonrası ceza: PDF'te tanımlı değil; **topluluk kararı (2026-12-12): kırmızı kart gören oyuncu takımının bir sonraki resmi maçında oynayamaz (1 maç ceza)**. Değer `red_card_suspension_matches = 1` olarak yapılandırılır. Ceza, maç kadrosu girilirken otomatik uygulanır: cezalı oyuncu kadroya seçilemez.

## 6. Faul sınırı ve penaltılar
- Doğrudan fauller takım faul sayısına eklenir. **Her devrede 3 faul serbesttir; 4. faulden itibaren her faul 2. tip penaltıyla cezalandırılır.** Faul sayısı **her dönemin başında sıfırlanır**: 1. devre, 2. devre ve uzatmanın her iki devresi (topluluk kararı (2026-12-12): uzatmada sıfırlanır).
- PDF'in 7. sayfasında "takım başına 5'ten fazla faul" diye ikinci bir ifade geçiyor ve 3/devre kuralıyla çelişiyor. **topluluk kararı (2026-12-12): 3/devre kuralı geçerli**, `foul_limit_per_half = 3`.
- **1. tip penaltı:** kale çizgisine 1,5 m mesafeden atılır, faul yapan takımdan bir oyuncu bir direğe bağlı ve hareketsiz bekler. Ceza alanında elle oynama, kaleye oturma, diz çökme veya kaleyi oynatma gibi durumlarda verilir.
- **2. tip penaltı:** 18,5 m mesafeden boş kaleye atılır. Gol olursa oyun ortadan başlar, gol olmazsa rakip kalenin arkasından başlar.
- **Atış sırasında gol:** Maç skoruna eklenir. **Eleme maçındaki seri penaltılar** ise maç skoruna ve gol krallığına **eklenmez**. (**topluluk kararı (2026-12-12)**). Seri penaltı sonucu, maçın kazananını belirlemek için ayrıca (`shootout_home`, `shootout_away`) saklanır.

## 7. Volta Street lig formatı: Serbest lig + play-off (topluluk kararı, 2026-12-12)

PDF dönemsel (fikstürlü) bir lig öngörüyor. Volta Street bunun yerine **serbest lig** oynar. Bu bölüm PDF'in puan tablosu ve tablodan çıkarma kurallarının yerine geçer.

### 7.1 Normal sezon (serbest lig)
- **Sabit fikstür yoktur.** Takımlar normal sezon boyunca istedikleri rakiple istedikleri zaman maç yapar.
- Puanlama: galibiyet **3**, beraberlik **1**, mağlubiyet **0** (`points_win/draw/loss`). Normal sezonda beraberlik geçerli bir sonuçtur, uzatma oynanmaz.
- **Hükmen yenilgi:** Maça yeterli oyuncuyla (en az 2) gelmeyen ya da hiç gelmeyen takım **0-3 yenik** sayılır. Hükmen goller oyunculara yazılmaz, gol krallığına girmez; yalnızca takımın attığı ve yediği gole eklenir. *(topluluk kararı (2026-12-12))*
- **Sıralama:** Takımlar **maç başına ortalama puana** (PPG = puan ÷ oynanan maç) göre sıralanır.
- **Play-off barajı:** Normal sezonda **en az 8 maç** oynayan takımlar sıralamaya ve play-off'a girmeye hak kazanır (`min_matches_for_ranking = 8`). 8 maçtan az oynayan takımlar tabloda gösterilir, ama "baraj altı" olarak ayrı listelenir ve kaç maçı kaldığı yazılır.
- **PPG eşitliğinde sıralama ölçütleri** (PDF'teki sıra, serbest lige uyarlanmış):
  1. İkili averaj (eşit takımlar birbiriyle oynadıysa)
  2. Maç başına averaj
  3. Maç başına atılan gol (çok olan önde)
  4. Maç başına yenilen gol (az olan önde)
  5. Kırmızı kart (az olan önde)
  6. Sarı kart (az olan önde)
  7. Hâlâ eşitlik varsa: kura (admin girer)

  Takımlar farklı sayıda maç oynadığı için gol ve averaj ölçütleri **maç başına** hesaplanır. (topluluk kararı (2026-12-12))
- Tablo sütunları: O, G, B, M, AG, YG, Av, P, **PPG**.
- **Rakip sınırı yok** (topluluk kararı (2026-12-12)): Aynı iki takım normal sezonda istedikleri kadar karşılaşabilir (`max_meetings_per_pair = null`).
- **Maçlar hakemli ve Volta Street organizasyonunda** (topluluk kararı (2026-12-12)): Maç yapmak isteyen takımlar uygulamadan **maç talebi** oluşturur (rakip, tercih edilen tarih ve saat). Volta Street maçı organize eder: **admin** maçı sisteme girer, saha ve saati belirler, hakemleri atar. Maç olaylarını ve sonucu **yalnızca admin** girer; kaptanlar ve üyeler sonuç giremez veya onaylayamaz. Maçın durumları: talep → planlandı → oynandı / hükmen / iptal.
- **Maça çıkmama:** Planlanmış bir maça gelmeyen takım 0-3 hükmen yenik sayılır. **Planlanmış iki maçına çıkmayan takım ihraç edilir** (topluluk kararı (2026-12-12)). İhraç edilen takım ve sonuçları tablodan **silinmez**; takım "ihraç" olarak işaretlenir ve yeni maç talep edemez.

### 7.2 Play-off
- Normal sezon bittiğinde (`regular_season_ends_at`; tarih daha sonra belirlenecek, uygulamada admin girer), baraj üstü takımlar arasından PPG sıralamasındaki **ilk 8 takımla** tek maçlık eleme ağacı kurulur.
- Eşleşme: **1–8, 4–5, 2–7, 3–6** (çeyrek final). Yarı finalde 1/8 ile 4/5 maçının galibi, 2/7 ile 3/6 maçının galibi karşılaşır. Ağaç sabittir, her turdan sonra yeniden eşleştirme yapılmaz. (topluluk kararı (2026-12-12))
- Eleme kuralları PDF'ten gelir: beraberlikte 2 × 5 dakika uzatma, eşitlik sürerse 2. tip penaltı serisi. Seri penaltılar maç skoruna ve gol krallığına sayılmaz.
- Play-off maçları normal sezon tablosunu (PPG) etkilemez. Gol krallığı normal sezon, play-off ve toplam olarak ayrı ayrı gösterilebilir.

### 7.3 Kapsam dışı
- Baraj üstünde 8'den az takım kalması: Topluluk bu durumu kendisi çözecek. Uygulama ağacı yalnızca en az 8 uygun takım olduğunda otomatik kurar; aksi hâlde admine uyarı gösterir. Bu durum için özel bir mantık yazılmaz ve soru sorulmaz.

## 8. Veri modeli için çıkarımlar
- `match_events`: `goal | own_goal | penalty_goal_type1 | penalty_goal_type2 | penalty_miss | foul | yellow_card | red_card | substitution | timeout`. Her olayda `period`, `minute`, `team_id`, `player_id` alanları bulunur.
- Takım faul sayısı ile sarı ve kırmızı kart toplamları `match_events` tablosundan **türetilir**, ayrı bir sayaç tutulmaz.
- Aynı maçta ikinci sarı kart girildiğinde otomatik kırmızı kart önerilir.
- Bir devredeki 4. ve sonraki fauller girilirken arayüz "2. tip penaltı" uyarısı gösterir.
- Kadro girişinde bir maçta 5'ten fazla oyuncu seçilemez.
