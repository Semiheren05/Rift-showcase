<p align="center">
  <img src="docs/img/banner.png" alt="Rift: League of Legends istatistik sitesi" width="100%">
</p>

<p align="center">
  <a href="https://rift.semiheren.com"><strong>rift.semiheren.com</strong></a>
</p>

# Rift

Rift, Riot Games API'si üzerine kurduğum Türkçe bir League of Legends istatistik sitesi. Oyuncu profili ve maç geçmişinin yanında, başka sitelerde olmayan analizler sunuyor: oturum ve tilt analizi, duo sinerjisi, arkadaş ligleri, maçın kırılma anı ve yıl özeti.

Bu repo projenin vitrini. Kaynak kod burada yer almıyor; site canlıda çalışıyor ve aşağıda özellikler, mimari ve teknik kararlar var.

## İlk 2 hafta

<p align="center">
  <img src="docs/img/istatistik.png" alt="Rift'in ilk 2 haftası: 200'den fazla tekil ziyaretçi ve 9.200'den fazla sayfa görüntüleme" width="600">
</p>

Rift 22 Kasım 2026'da yayına girdi. İlk iki haftada, sunucunun Nginx loglarından botlar ayıklanarak yapılan kaba bir ölçüme göre 200'den fazla tekil ziyaretçiye ulaştı. Bu sayılar kesin değil: bazı botlar kendini tanıtmıyor ve o dönemde loglar başka bir sitemle ortaktı. Bu yüzden 7 Aralık'tan itibaren Rift kendi ziyaret istatistiklerini tutuyor (aşağıda "Son yenilikler").

## Özellikler

- **Sihirdar arama:** Riot ID (`Ad#ETİKET`) ile 15 bölgede arama. Profilde Tek/Çift ve Esnek dereceleri, şampiyon ustalığı ve kayıtlı maçlardan şampiyon istatistikleri.
- **Maç geçmişi:** Son 20 maçın özeti (kazanma oranı, KDA, rol dağılımı). Her maç açılabiliyor: iki takım, hasar, CS, altın, görüş, eşyalar, rünler ve yasaklar.
- **Canlı oyun:** Oyundaki 10 oyuncunun şampiyonu, büyüleri, rünleri ve dereceleri. Her oyuncuya son maçlarına göre kısa etiketler veriliyor (OTP, galibiyet serisinde, şampiyonda yeni vb.).
- **Analiz sekmesi:**
  - *Oturum ve tilt:* Aralarında 60 dakikadan uzun boşluk olan maçlar ayrı oturum sayılıyor. Oturumdaki sıraya, önceki maçın sonucuna ve günün saatine göre kazanma oranı hesaplanıyor; gün × saat ısı haritası çiziliyor.
  - *Duo sinerjisi:* Aynı takımda en az 2 kez oynanan oyuncularla kazanma oranı.
  - *LP geçmişi ve hedef:* LP grafiği ve hedefe ulaşmak için kalan maç sayısı tahmini.
- **Arkadaş Ligi:** Hesap gerektirmeyen, en fazla 20 kişilik özel ligler. 7 günlük LP değişimi, form ve seriler. Kademe atlama ve pentakill gibi olaylar Discord webhook'u ya da Telegram botuyla gruba bildiriliyor; her pazartesi haftalık rapor gidiyor.
- **Maçın kırılma anı:** Maçın timeline verisinden dakika dakika altın farkı grafiği çiziliyor. Kazanan takım lehine en büyük 3 dakikalık sıçrama bulunuyor ve o aralıktaki en önemli olay (Baron, Kadim Ejder, takım savaşı...) gösteriliyor.
- **Rift Wrapped:** Yılın özeti: en çok oynanan şampiyonlar, oyun tarzı etiketi, en uzun seriler, yılın maçı ve indirilebilir hikâye görseli.
- **Şampiyon tier listesi ve lider tablosu:** Tier listesi kendi veritabanımdaki maçlardan hesaplanıyor; lider tablosu Challenger, Büyük Usta ve Usta liglerini gösteriyor.
- **Paylaşım kartları:** Profil ve lig bağlantıları Discord, WhatsApp ya da LinkedIn'e atılınca 1200×630 boyutunda bir önizleme görseli çıkıyor. Görseller sunucuda Java2D ile çiziliyor.

## Son yenilikler

**Aralık 2026**

- **Kendi ziyaret istatistikleri:** Rift artık sayfa ziyaretlerini ve profil aramalarını kendi veritabanında sayıyor. Botlar, statik dosyalar, hata sayfaları ve sayfa içinden yüklenen parçalar sayılmıyor. IP adresi saklanmıyor: tekil ziyaretçiyi ayırt etmek için IP ve tarayıcı bilgisi, o günün tarihiyle birlikte SHA-256'dan geçirilip kısaltılıyor. Kayıtlar 400 gün sonra siliniyor ve gizlilik sayfası buna göre güncellendi.
- **İstatistik API'si:** Bu veriler, `semiheren.com`'daki yönetim panelimde gösterilmek üzere `/api/stats` ucundan JSON olarak sunuluyor. Uç bir anahtarla korunuyor, anahtar yanlışsa varlığını belli etmemek için 404 dönüyor ve CORS yalnızca semiheren.com'a açık.
- **Botlar Riot kotası harcamıyor:** Arama motoru botları maç geçmişlerindeki oyuncu linklerini takip edip binlerce profil açıyor, her biri Riot API'ye istek demek oluyordu. Kota bitince gerçek kullanıcılar da hata görüyordu. Artık bir bot Rift'te kayıtlı olmayan bir profili açmaya çalışırsa Riot'a hiç gidilmeden 404 dönüyor. Kayıtlı profiller ise bağlantı önizlemeleri için çalışmaya devam ediyor.
- **Yalnızca ana sayfalar dizinleniyor:** Oyuncu sayfaları `robots.txt`'te taramaya kapatıldı ve `noindex` ile işaretlendi. Sitemap'te yalnızca ana sayfa, tier listesi ve lider tabloları var.

## Mimari

<p align="center">
  <img src="docs/img/mimari.svg" alt="Rift mimarisi: Nginx, Spring Boot uygulaması, PostgreSQL, Riot Games API ve bildirim servisleri" width="860">
</p>

Uygulama katmanlara ayrılmış tek bir Spring Boot servisi:

| Paket | Görevi |
|---|---|
| `riot/` | Riot API istemcisi, bölge yönlendirme, rate limiter, DTO'lar |
| `ddragon/` | Data Dragon'dan şampiyon, büyü, rün ve eşya verisi, Türkçe isimler |
| `repo/` | `JdbcClient` ile PostgreSQL erişimi |
| `service/` | İş mantığı, analizler, zamanlanmış görevler |
| `web/` | Controller'lar, SEO uçları, paylaşım kartı görselleri |

## Teknik kararlar

**Rate limit:** Riot'un geliştirici anahtarında iki limit var: saniyede 20, iki dakikada 100 istek. İki pencereli bir kayan pencere (sliding window) rate limiter yazdım. Limit doluysa istek en fazla 8 saniye bekliyor, sonra kullanıcıya "yoğunluk" mesajı gösteriliyor. 429 yanıtı gelirse `Retry-After` süresi kadar bekleyip tekrar deniyor.

**Her maç bir kez çekiliyor:** Maç verisi Riot'tan yalnızca bir kez alınıp PostgreSQL'de `jsonb` olarak saklanıyor. Aynı maçtaki diğer 9 oyuncu sonradan arandığında o maç için API çağrısı yapılmıyor. `match_participants` ve `match_bans` tabloları şampiyon istatistiklerinin ve tier listesinin kaynağı.

**Arka plan işleri kotayı paylaşıyor:** Lig takibi ve LP hedefleri zamanlanmış görevlerle çalışıyor. Bu görevler bir turda en fazla 25 oyuncuya bakıyor ve API limitinin yaklaşık yarısını kullanıyor; kullanıcının arama yapacak kotası kalıyor.

**Önizleme botları kota harcamıyor:** Paylaşım kartı uçları yalnızca veritabanına bakıyor. WhatsApp ya da Discord bir linki önizlemek istediğinde Riot API'ye istek gitmiyor.

**Gizli bilgi saklanmıyor:** Arkadaş Ligi'nin yönetici anahtarı veritabanında SHA-256 özeti olarak tutuluyor. Discord bildirimlerinde `@everyone` gibi etiketler kapalı ve yalnızca `discord.com/api/webhooks/...` adresleri kabul ediliyor.

**SEO ve botlar:** Her sayfada özel başlık, açıklama, canonical adres ve Open Graph etiketleri var. `sitemap.xml` ve `robots.txt` dinamik üretiliyor; yapay zekâ asistanları için `llms.txt` var. İlk sürümde oyuncu profilleri de sitemap'teydi. Botların bu sayfaları tarayıp Riot kotasını bitirdiğini görünce profilleri dizinden çıkardım ve yalnızca ana sayfaları bıraktım. Oyuncu adı aramalarından gelebilecek trafiği, sitenin gerçek kullanıcılar için çalışır kalmasına tercih etmedim.

**Ölçüm için harici analitik aracı kullanmadım:** Google Analytics çerez bırakıyor ve KVKK gereği onay bandı gerektiriyor. Ziyaretleri kendi veritabanımda, IP adresi saklamadan sayıyorum. Böylece veriler bende kalıyor ve kendi yönetim panelimde gösterebiliyorum.

## Teknolojiler

| Alan | Kullanılan |
|---|---|
| Dil ve çatı | Java 21, Spring Boot 3.5 |
| Arayüz | Thymeleaf, sade CSS ve JavaScript |
| Veritabanı | PostgreSQL 16, Flyway |
| Dış servisler | Riot Games API (account-v1, summoner-v4, league-v4, match-v5, spectator-v5, champion-mastery-v4), Data Dragon |
| Bildirim | Discord webhook, Telegram Bot API |
| Yayın | Docker Compose, Nginx, Let's Encrypt, Ubuntu ev sunucusu |
| Test | JUnit 5 |

## Yasal

Rift, Riot Games tarafından onaylanmamıştır ve Riot Games'in ya da League of Legends'ın yapımına ya da yönetimine resmi olarak katılan kimsenin görüşlerini yansıtmaz. League of Legends ve Riot Games, Riot Games, Inc.'in ticari markalarıdır.

Bu repodaki metin ve diyagramlar © 2026 Semih Eren.
