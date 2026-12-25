# CLAUDE.md

Salih Açıkgöz'ün kişisel sitesi (CV + portfolyo): https://salihacikgoz.com
Statik HTML/CSS/JS, framework yok. Genel bilgi ve dosya listesi için `README.md`.

Son güncelleme: 2026-12-25 (markalar 89 → 176, cpasturkiye.com referansları). Önceki: 2026-11-26 (Çalıştığım markalar: 89 marka, yuvarlak logolar, sektör seçici, Jale + cpasturkiye kaynakları). Önceki: 2026-11-25 (vaka hikâyeleri, 2. makale, Yazılar ikonlu satırlar). Önceki: 2026-10-18 (İngilizce sürüm `/en/`). Önceki: 2026-10-17 (büyük görsel/hareket yenilemesi: ikonlar, bento, proje kapakları, cam
rakamlar, yüzen menü, açılış koreografisi, dev SA amblemli altbilgi; ayrıntılar "Hareketler ve
görsel dil (2026-10-17)" maddesinde).
Önceki: 2026-10-11 (sosyal medya ikonları, hareketler, firma/okul logoları, Markalar, WebP).

## Çalışma şekli

- Kullanıcıyla Türkçe konuş.
- Değişiklikten sonra sayfayı **Brave**'de aç (kullanıcı Brave kullanıyor, 2026-11-25; Safari'de açma):
  `python3 -m http.server 8765` + `open -a "Brave Browser" http://127.0.0.1:8765/#bölüm`; kullanıcı kontrol edip
  "pushla" deyince commit + push yap. Push'tan sonra `gh run watch` ile FTP yayınını
  bekle, sonra `curl https://salihacikgoz.com/...` ile canlıda doğrula ve sonucu bildir.
- Commit mesajları: `feat:` / `fix:` / `docs:` + Türkçe açıklama.
- Proje iki bilgisayarda çalışılıyor:
  - **Mac:** sayfayı `open -a "Brave Browser" <adres>` ile aç. Headless ekran görüntüsü alınamıyor
    (Chrome yok, Brave headless çalışmıyor); kullanıcıdan ekran görüntüsü iste, mobil için
    Brave'de Geliştirici Araçları (Opt+Cmd+I) > cihaz araç çubuğu (Cmd+Shift+M) öner; eski CSS görünürse Cmd+Shift+R. Görsel kırpma için `sips` kullan.
  - **Windows:** sayfayı `start index.html` ile aç. Chrome headless çalışıyor:
    `chrome.exe --headless=new --hide-scrollbars --window-size=1280,760 --screenshot=<png> file:///...`
    (dar genişlikte headless mobil görüntü güvenilir değil, taşma varmış gibi görünür).
    Kırpma için Python + Pillow var. `gh` kurulu: `/c/Program Files/GitHub CLI/gh.exe`.

## Sayfa yapısı (index.html, sırayla)

1. Header: `logo-mark.png` (SA amblemi) + isim; menü: Hakkımda, Yetkinlikler, Deneyim,
   Sonuçlar (`#brands`), Eğitim, Projeler, Araçlar, Yazılar, İletişim. Logo, altbilgi logosu ve
   "yukarı çık" `href="/"`; ana sayfada script.js yenilemeden başa kaydırıp adresten `#etiket`i siler
   (kullanıcı adreste `#top` görünmesini yanlış anlaşılır buldu, 2026-10-17). Kaydırınca (>40px) yüzen cam hapa
   dönüşür (`.nav.scrolled`), ilerleme çubuğu (`.scroll-progress`) hapın altında; o an bakılan
   bölümün menü bağlantısı degrade alt çizgiyle işaretli (`a.active`, sadece masaüstü).
2. Hero: unvan, isim, açıklama, butonlar, iletişim satırı + profil fotoğrafı.
3. Rakam şeridi (`.stats`): 100+ Firmaya Reklam Çalışması · 22+ Sektörde Reklam Deneyimi ·
   %76 Reklam Başarı Oranı (kullanıcının verdiği rakamlar; "reklam çalışması" olarak geçmeli).
4. Profesyonel Özet (`.summary`): 5 önemli ifade `.hl` (beyaz, kalın). Kaydırdıkça kelime kelime
   aydınlanır (`.sw.on`), bir kez yanan sönmez.
5. Temel Yetkinlikler (6 kart, **bento**: `.bento`, geniş kartlar `.wide` sırayla 1, 4, 5; satırlar
   geniş+dar / dar+geniş / geniş+dar; geniş kartlarda sağ altta soluk büyük ikon `.card-art`, telefonda dar kartlarda da var (tek sütunda sadece bazılarında olunca kötü duruyordu, 2026-10-18), masaüstünde sadece geniş kartlarda; mobilde
   tek sütun). Her kartta degradeli kutuda çizgi ikon (`.card-icon`, satır içi SVG).
6. İş Deneyimi: BrotherHustle (Ara 2024 – Halen), Deniz Egece Enstitü (Eyl 2022 – Eyl 2024).
   İş Deneyimi ve Eğitim zaman çizelgesinde nokta yerine kurum logosu (`.timeline-logo`, 44px beyaz kutu,
   mobilde 36px; `images/kurumlar/`): BrotherHustle ve Deniz Egece kendi sitelerinden, üniversiteler
   Vikipedi/Commons'tan; Topkapı ve Anadolu'nun sadece amblemi kesildi (2026-10-11, kullanıcı beğendi).
6b. **Rakamlarla Sonuçlar** (vaka çalışması, 2026-10-17; `#brands` bölümünün üst kısmı, `alt`):
   giriş cümlesi ("Son 2 yılda, hiçbirinde CPAS reklamı olmayan markalara sıfırdan kurduğum ve
   yönettiğim reklamların toplamı") → 4 büyük rakam (`.results-figures`, görününce sayar): ₺92M ciro
   (91,95M), 16,4x ortalama ROAS (16,45x, harcamayla ağırlıklı), ₺5,6M yönetilen bütçe (5,59M),
   68 **aktif** reklam hesabı (üstteki "100+ firma" ile çelişmesin diye "aktif") — telefonda ₺92M tam genişlik, diğer üçü tek satırda küçük kartlar (kullanıcı ilk mobil halini beğenmedi: 68 tek kalıyordu, her şey çok uzundu) → süreç 01 Trendyol
   katalog entegrasyonu → 02 Meta CPAS kurulumu → 03 Kampanya yönetimi & optimizasyon → 4 vaka kartı
   (`.cases`, masaüstünde 2×2, telefonda yana kaydırılan şerit + "Diğer vakalar için kaydırın →"; harcama/ciro çubuğu): Kadın Giyim ₺1,67M→₺38,2M 22,9x 60.121 satış ~₺28 reklam/satış;
   Ev Tekstili ₺454 bin→₺10,2M 22,5x 9.455; Ayakkabı ₺435 bin→₺8,4M 19,2x 8.878; Mobilya · Küçük
   bütçe ₺50 bin→₺1,3M 25,8x 1.334 → kaynak notu (Meta Reklam Yöneticisi, 2024–2026, ciro = Meta'nın
   atfettiği satış). **Veri:** kullanıcının panel ekran görüntüleri (`vaka-calismasi/`, `.gitignore`'da,
   sadece Windows'ta; marka adları içerir). Tüm veriler Meta'dan, ~2 yıllık toplam (kullanıcı:
   "1,5-2 yıldır bu işi yapıyorum"). Kartlarda **marka adı yok**, sadece sektör; kadın giyim kartı
   HiCCUP (logolarda ilk sırada, kullanıcı "dokunmayalım, sorun yok" dedi). "Net Getiri ₺86M"
   (ciro − harcama) bilerek kullanılmadı: kâr gibi algılanır. Başlık "Rakamlarla Sonuçlar",
   menüde "Sonuçlar" (kullanıcı sordu, böyle kaldı).
   **Dinamik güncelleme (2026-11-18, Jale API):** üstteki 4 rakam artık otomatik; **elle değiştirme**.
   Jale = kullanıcının CPAS müşterilerini takip ettiği panel (`jale.cpasturkiye.com`, partner API:
   `/customers`, `/products?customerId&from&to` (en çok 366 gün, sayfalı), `/insights?type=findings|actions|signals`;
   başlık `X-API-Key`; istek sınırı var → 429 + `Retry-After`). Jale verisi ~Ekim 2026'dan başlıyor, eski geçmiş yok.
   Kural (kullanıcı): **sadece ekle, asla silme**. Başlangıç = ekran görüntüsü toplamları (17 Ekim 2026'ya kadar,
   `sync/reklam-verileri.json` > `baseline`); sonrası müşteri×ay kovaları olarak üstüne eklenir, API'den kaybolan
   müşteri/ay korunur, son 7 günü kapsayan aylar yeniden çekilir (Meta atıf düzeltmesi), aktif hesap sayısı
   hiç düşmez (`accountsHigh`). Betik `sync/jale_sync.py`, testler `python3 sync/test_jale_sync.py`; her gün 06:00
   (İstanbul) `.github/workflows/jale-sync.yml` çalışır, değişince commit + `deploy.yml` tetikler. `sync/` deploy'a gitmez.
   **Repo herkese açık:** veri dosyasına/loglara marka adı yazma, müşteri kimlikleri sha256 ile karmalı.
   Anahtar: GitHub Secrets `JALE_API_KEY`, `JALE_BASE_URL`; Mac'te `.env` (gitignore'da).
   **Vaka kartları da Jale'ye bağlı (2026-11-25, `sync/vakalar.py`, testler `python3 sync/test_vakalar.py`):** veri dosyasında
   `cases` = sayfa sırasıyla kartlar, her biri `key` (karmalı müşteri kimliği) + `baseline` (ekran görüntüsü toplamı;
   ciro = harcama × ROAS). Her gün baseline + o müşterinin aylık kovaları yazılır: başlık, çubuk, ROAS, satış, reklam/satış.
   `key: null` = sabit kart (Ayakkabı, çalışma bitti). Kart ekleme/sıra değiştirmede `cases` listesini de güncelle, yoksa
   senkron "kart sayısı" hatasıyla durur. Kartlar zaten kategori liderleri (Jale'de kategori alanı var, 2026-11-25'te kontrol edildi).
   Aday vakalar (Meta geçmiş toplamları gelince): ev aksesuarı (Home Design kategorisi), Elektronik (5 haftada 37x).
   Jale'de müşterinin `targetRoas`'ı = markanın **Trendyol içi reklamlarının ortalama ROAS'ı** (kullanıcı, 2026-11-24);
   "CPAS, markanın kendi Trendyol reklamlarından verimli" karşılaştırması için kullanılabilir. `/products` uzun aralıkta
   (90 gün) zaman aşımına uğradı (2026-11-24); kısa aralıkla dene.
   **Vaka hikâyeleri (2026-11-24/25):** her kartın en altında `.case-story`: **tek cümle**, benzer uzunlukta, sol kenarı
   degradeli soluk not kutusu, `margin-top: auto` ile kartlarda alta hizalı (ilk sürüm çizgili düz yazıydı, kullanıcı
   "dağınık" buldu). Rakam kalabalığı yok (kullanıcı "20x falan karışık" dedi). "Sıfırdan kurduk" kartlarda tekrar etmez,
   giriş cümlesi zaten söylüyor. Hikâyeyi kullanıcı anlatır, ben sadeleştiririm; TR+EN birlikte.
   Ev Tekstili "~3 kat verimli" = 22,5x / hedef 8x. **Ayakkabı** kartı (2026-11-25): iki aday
   markadan, 19,2x'in Trendyol ortalamasının (13x) üstünde kaldığı marka seçildi (diğerinin ortalaması 27x, vaka olamazdı).
   Cümle: en iyi 7 günlük ROAS 33,6x = ortalamanın 2 katından fazla; marka çalışmayı bıraktığı için geçmiş zaman.
   Windows'taki `vaka-calismasi/` görüntüsüyle bir kez doğrula. Kullanıcı 5. vaka olarak
   bir ev aksesuarı markası da istiyor: Meta'dan harcama/ciro/satış/tarih toplamları gelince eklenir (5 kartta 2×2 düzenini
   yeniden düşün). Marka adlarını repoya yazma, sohbette kullanıcıyla konuş.
   Senkron commit attığı için çalışmaya başlamadan önce `git pull` yap.
   **Mobil (kullanıcı telefonda ekran görüntüsüyle iki tur düzeltti, sonunda "daha iyi oldu"):**
   küçük rakam kartlarında rakamlar üste yaslı (`justify-content: flex-start`), vaka istatistiklerinde
   rakamlar alta yaslı (`space-between`) — etiket iki satıra düşse de hizalı kalsın; etiket kısa
   tutuldu ("Reklam/satış", eskiden "Satış başı reklam" iki satıra düşüyordu). Telefonda vaka şeridi
   ekran kenarına taşar: `.section.alt > *` kuralı margin'leri ezdiği için `.section.alt > .cases`
   ile yazıldı. Yeni etiket eklerken telefonda tek satıra sığmasına dikkat et.
   Altında Çalıştığım Markalar (`.brands-title` "Çalıştığım markalardan bazıları", 2026-10-11): 176 Trendyol mağazası logosu (2026-11-26: 20 → 50 → 89; 2026-12-25: 176, cpasturkiye.com `/api/settings` listesindeki 175 mağaza + sadece bizde olan Smartest Premium), sabit ızgara
   (`.brands-grid`, masaüstü 10 sütun, mobil 5 sütun), **yuvarlak** logolar (2026-11-26, tek tip görünsün diye), baştan renkli, hover'da kalkar;
   **açılışta ilk 20 (telefonda 15) logo**, gerisi `.brands-more` "Tümünü gör (50)" ile açılır (`.open`), sektör seçilince o sektörün hepsi (`.filtered`); GA4 `brands_more`; tıklayınca Trendyol
   mağazası açılır, GA4'e `brand_click` (`brand`). Liste cpasturkiye.com'daki "Reklamlarını CPAS
   Türkiye'nin yönettiği mağazalardan bazıları"ndan + **Jale'deki ACTIVE ve PAUSED müşteriler** (ONBOARDING hariç; kullanıcı: "hepsini ben yönetiyorum, iki taraftan toplayalım"; Jale'de mağaza kimliği yok, Trendyol aramasıyla eşleştirildi, logo = mağaza sayfasındaki `header.icon`, `cdn.dsmcdn.com/seller-store/uploads/<id>/…`; Gen Farma (cinsel sağlık) bilerek eklenmedi) (site Next.js'e geçti; liste artık `https://cpasturkiye.com/api/settings` > `references`, logolar `/api/logo?file=…&w=160`; takipçi sayısı tarayıcıda trendyol.com sekmesinden fetch ile); logolar `images/markalar/<slug>.webp` (160px).
   Sıra: Trendyol takipçi sayısı (çoktan aza; API `apigw.trendyol.com/discovery-sellerstore-gateway-service/api/follow/?sellerId=<id>`,
   sadece trendyol.com sayfasından fetch edilebilir; `&countryCode=TR&culture=tr-TR&storefrontId=1&language=tr&channelId=1` şart, yoksa 400), **istisna: Diversey her zaman 2. sırada**
   (büyük marka, kullanıcı istedi). **Sektör filtresi (2026-11-25; 2026-11-26'dan beri kayan seçici):** tek kutu içinde sekmeler, degrade dolgu (`.brand-filter-ind`) seçilene kayar, **telefonda alt çizgili sekmeler** (kutusuz, sağ kenar sönük, seçilen ortaya kayar; denenip seçilmeyenler: kutusuz haplar, 2-3 satır, açılır menü), kısa etiketler (Moda, Bakım & Sağlık, Anne-Bebek, Gıda, Evcil Hayvan, Otomotiv) tek satır (`.brand-filters` > `.brand-filter[data-filter]`, HTML'de sabit,
   TR+EN), her `li`'de `data-sector` (giyim [etiket "Moda", takı dahil], ev, elektronik, kozmetik [etiket "Bakım & Sağlık"], bebek, gida, temizlik, evcil, otomotiv; "Diğer" sekmesi **olmasın**, her firmaya gerçek kategorisi verilir (kullanıcı, 2026-11-26); Jale kategorilerinden, Jale'de olmayanlar tahmin).
   Varsayılan "Tümü" = eski ızgara. GA4 `brand_filter` (`sector`). Yeni marka eklerken `data-sector` ver ve hap sayısını güncelle.
   Denenip seçilmeyenler (2026-11-26 deneme sayfasında A/B/C ve 4 filtre stili gösterildi, kullanıcı A+B + kayan seçici seçti): iki katmanlı büyük/küçük logo düzeni, ikonlu haplar, alt çizgili sekmeler; sektör başlıklı gruplar, logo altında ad+sektör etiketi ("çok karıştı").
   Kayan şerit (marquee) denendi, kullanıcı sevmedi; gri/kısık logolar
   da istenmedi. Toplam takipçi (~4,96M) cümlesi önerildi, eklenmedi.
7. Eğitim: zaman çizelgesi (Topkapı YL → Anadolu AÖF ön lisans → Akdeniz lisans), altında
   ayrı "Sertifikalar" ve "Diller" blokları (`.info-cols`); maddelerde solda degradeli rozet
   (`.info-badge`: sertifikada madalya ikonu, dillerde "TR"/"EN").
8. Öne Çıkan Projeler (`.projects-grid`): Hazume, CPAS Türkiye, E-Ticaret Marka Danışmanlıkları,
   Web & Mobil Geliştirme (Deep Cafe, FBSM). Kartın ikonu üstte degradeli **kapağa** dönüşür
   (ızgara deseni + parlayan ikon; renk `--c`: Hazume turuncu, CPAS mavi, E-ticaret mor, Web turkuaz).
   Kapakta resim/marka adı yok.
9. Araçlar & Teknolojiler: 4 grup — Reklam & Analitik, Yapay Zeka (metin, görsel, video,
   müzik, kodlama), Tasarım & Kreatif, Web & Yazılım. AI araçları kullanıcının seçtikleri; ChatGPT,
   Cursor, Copilot kullanmıyor, ekleme.
10. Yazılar (`#writing`, 2026-11-25): her makale **aynı kompakt kart** (`.post-tile`), masaüstünde **yan yana 2'li ızgara** (tam genişlik alt alta satırlar "tüm ekranı kaplıyor" bulundu), en yeni solda: üstte solda **ikon kutusu** (`.post-icon`, 48px, yanında meta + başlık, sağda ok; altında 2 satır açıklama; `.card-icon` gibi degradeli,
    satır içi SVG; TV yazısında TV+telefon, Şikayetvar'da ünlemli konuşma balonu; resimli kapaklar "büyük" bulundu), ortada meta + başlık + tek satır açıklama (kullanıcı iki kez "çok büyük" dedi, küçük tut; açıklamayı sonra geri istedi), sağda yuvarlak ok
    (`.post-arrow`, ok SVG maske — metin "→" dairede yamuk duruyordu). Mobilde 44px ikon + başlık, açıklama/ok gizli.
    Denenip beğenilmeyenler: "öne çıkan büyük kart + ince satırlar" (biri fotolu biri fotosuz), büyük kapaklı yan yana 2 kart
    ("çok büyük"), solda küçük resimli kapak (yine "büyük"). Yeni makale = yeni `.post-tile` + konusuna uygun çizgi ikon (TR+EN).
11. İletişim (düz zemin; solda ikonlu 4 kart `.contact-card.has-icon` + altında `.contact-extra` satırı: solda küçük sosyal ikonlar
    (`.social-links`: Instagram `salihacikgoz0`, X `SalihAcikgoz0`, Medium `@salihacikgoz`, LinkedIn en sonda — kullanıcı sosyal medyalar başta olsun dedi), sağda sade "Özgeçmiş (PDF) ↓").
    Sosyal hesap eklerken ikon + JSON-LD `sameAs`'e de ekle; tıklamalar `contact_click` (`method`).
12. Dev SA amblemi (`.big-mark`, `images/big-mark.webp`, `main`'in sonunda): `logo.png`'den Pillow ile
    üretilmiş kontur (mavi→mor ince kenar, içi çok soluk). İletişim'e `margin-top: -40px` ile biner,
    alt kısmı altbilgiye sönerek karışır, görününce yükselir. Önce dev "SALİH AÇIKGÖZ" yazısı denendi,
    kullanıcı "bir tık narsist" buldu → amblem; ilk yerleşim çok boşluk yaratmıştı, sıkılaştırıldı.
    Görseli yeniden üretirken WebP'yi `exact=True` ile kaydet (yoksa saydam piksellerin rengi siyaha
    döner, kanalları aynalayınca koyu çizgi çıkıyor).
13. Altbilgi (`.footer-rich`): üstte degrade çizgi; solda logo + isim, ortada telif + altında
    "İstanbul · SS:DD" canlı saat (`#localTime`), sağda yuvarlak "yukarı çık" (`.to-top`).

Bölüm zeminleri sırayla düz / `alt` değişir; bölüm eklerken sıralamayı koru. Markalar eklenince
(2026-10-11) sonrakiler kaydı: Eğitim düz, Projeler `alt`, Araçlar düz, Yazılar `alt`, İletişim düz.

## İngilizce sürüm (`/en/`, 2026-10-18)

- `en/index.html` = ana sayfanın birebir İngilizce kopyası (aynı yapı, aynı `style.css`/`script.js`; yerel
  adresler `../` ile başlar). Menünün sağında `.lang-switch` hapı (TR sayfada "EN", EN sayfada "TR");
  telefonda hamburgerin solunda. GA4'e `lang_switch` (`to`). İki sayfada da `hreflang` (tr, en, x-default=tr),
  `og:locale:alternate`; `sitemap.xml`'de iki adres `xhtml:link` ile bağlı.
- **Ana sayfada metin/rakam değişince `en/index.html`'i de güncelle** (JSON-LD dahil). İlk sürüm bir Python
  değiştirme listesiyle TR'den üretildi; artık iki dosya ayrı, elle senkron tutulur.
- Rakamlar EN'de İngilizce yazımla: 16.4x, ₺5.6M, ₺454K, 60,121, 76% (₺ kalıyor). `script.js` sayı biçimini
  `<html lang>`'e göre seçer (`numLocale`). Logo/yukarı çık kaydırması `.logo, .footer-brand, .to-top` ile.
- Makale Türkçe; EN kartında "(in Turkish)" yazıyor.
- **İngilizce CV:** kaynak `cv/kaynak-en.html` → `salih-acikgoz-cv-en.pdf` (EN sayfası buna bağlı; üretim ve tek sayfa
  kuralı Türkçeyle aynı, komutta dosya adlarını değiştir). CV bilgisi değişince **iki CV'yi de** güncelle.
  `cv_download` olayı `lang` parametresiyle (tr/en) gider.
- Kurum adları özgün: "Deniz Egece Enstitü", "CPAS Türkiye". Trendyol/Hepsiburada hero'da isimleriyle
  "(Turkey's leading e-commerce marketplaces)" diye tanıtılıyor (kullanıcı isimler açıkça geçsin dedi).
- Geçiş efekti (2026-10-18, kullanıcı "efektli" istedi): `@view-transition { navigation: auto; }` — eski sayfa
  bulanıklaşıp söner, yenisi netleşir; `.nav` `view-transition-name: site-nav` ile yerinde kalır (tüm site içi
  geçişlerde, makaleler dahil). Firefox'ta efekt yok, normal geçiş.
- **Anahtar `[ TR | EN ]`** (2026-10-18, önce 🌐+"EN" hapıydı; kullanıcı "daha havalı" istedi): iki seçenek yan yana,
  seçili dilin altında logo degradeli dolgu (`.lang-switch::before`; EN sayfada `.ls-right`). Hover'da dolgu
  karşı dile 5px uzanır; basınca `.switching` ile karşıya kayar (0,3 sn), 280 ms sonra sayfa değişir (yeni
  sekmede açma hariç). Bayrak önerilmedi (dil ≠ ülke).
- **Dil değişince aynı nokta:** tıklayınca bölüm + bölüm içi oran `sessionStorage` (`langJump`) ile aktarılır,
  karşı sayfa ilk çizimden önce tam oraya kayar (adreste `#` yok; `#bölüm` denendi, başlık ekranın tepesine
  yapışıyordu — kullanıcı "başlık kayıyor" dedi). Böyle gelinince kaydırma animasyonları kapalı (`calm`
  bayrağı = `reduceMotion || langJump`); fare efektleri açık kalır.
- **Dairesel açılım (dil geçişine özel):** yeni sayfa 🌐 düğmesinden büyüyen daireyle açılır (`html.vt-lang`,
  `vt-circle`/`vt-recede`, 0,85 sn), eski sayfa arkada küçülüp kararır; makale geçişleri bulanıklıkla kalır.
  Ayar iki sayfanın `<head>`'indeki satır içi script'te (ilk çizimden önce olmalı, script.js'te geç kalıyordu)
  ve `<link rel="expect" href="#page-ready" blocking="render">` + `</body>` öncesi `#page-ready` ile çizim,
  script.js kaydırmayı yapana kadar bekler. Geçişte menü sabit (`site-nav` grubunda animasyon yok, eskisi gizli) ve yeni
  sayfada kaydırmadan hemen sonra `.scrolled` verilir — yoksa telefonda tam genişlikten hapa dönüşürken menü
  kayboluyor gibi görünüyordu (kullanıcı telefonda fark etti). Bu yetmedi: **telefonda (≤780px) menü ayrı katmana
  hiç alınmaz** (`view-transition-name: none`), sayfayla birlikte geçer; eski sayfa orada küçülmez, sadece kararır
  (`vt-recede-soft`). Muhtemelen Safari yapışkan menüyü kaydırılmamış yerine çiziyordu; Windows Chrome'da
  tekrarlanamadı. Kullanıcı telefonda "şuan oldu" dedi (2026-10-18). Masaüstünde menü sabit kalıyor. DevTools ekran görüntüsü geçiş katmanını çekmiyor;
  `document.getAnimations()` ile doğrula.
- 781–1080px arası menü sıkılaşır; 781–940px arası logodaki isim gizlenir (menü sığsın diye).

## Yazılar (makaleler)

- Her makale `yazilar/<slug>/index.html` (temiz adres: `/yazilar/<slug>/`). Ortak `style.css` ve
  `script.js` kullanır; yerel adresler `../../` ile başlar ve `?v=dev` ile biter. Görseller
  `images/yazilar/` altında, WebP (~1200px, kalite 82); og görseli JPEG kalır.
- İlk makale: "Şikayetvar'ın Satışlara Etkisi" (Medium'dan taşındı, 10 Nisan 2025). Medium RSS'i
  (`medium.com/feed/@salihacikgoz`) tam metni verir; Medium sayfası doğrudan 403 döner.
- İkinci makale: "TV Reklamları Aslında Kime Çalışıyor?" (`/yazilar/tv-reklamlari-kime-calisiyor/`, Medium'da
  24 Kasım 2026; siteye 2026-11-25 eklendi). Medium alt başlığı `.article-lead` olarak h1 altında; 6 koyu infografik
  (`images/yazilar/tv-*.webp`), og = ilk görselden kırpma. Kaynakça `.article-sources` (küçük yazı).
  Medium görselleri RSS'teki adreste `max/2000` ve `curl -L` ile iner. Mac'te Pillow yok, `sips` WebP yazamıyor:
  geçici bir venv'e `pip install pillow` kurup çevir.
- Kullanıcının tercihi: ana sayfada makale kartında **resim yok**, sadece ikon kutusu (sayfa yapısı madde 10;
  krem çizimli kart ve küçük resimli kapaklar denendi, beğenilmedi). Makale içinde çizimler koyu çerçevede, hafif kısık (`brightness .88`) duruyor.
  Tablolar resim değil gerçek HTML tablo. Okuma süresi ("4 dk") kaldırıldı, kullanıcı istemedi — ekleme.
- Yeni makale eklerken: sayfa + ana sayfaya kart + `sitemap.xml` + BlogPosting JSON-LD + og görseli
  (1200×630). Medium'da da yayınlıysa canonical konusunu hatırlat (kullanıcı şimdilik Medium'da
  bırakmayı seçti, aşağıda "Kaldığımız yer"e bak; zorlama).
- Makale sayfalarını yerelde `open` ile açınca Safari üst klasördeki görselleri yüklemez;
  önizleme için `python3 -m http.server 8765` çalıştırıp `http://127.0.0.1:8765/` aç.

## CV (PDF)

- Kaynak `cv/kaynak.html` (tek sayfa A4, açık tema, ATS dostu, fotoğrafsız). `cv/` deploy'a gitmez.
- Sitede bilgi değişince CV'yi de güncelle ve PDF'i yeniden üret; **tek sayfa kalmalı**
  (`/Count 1` ile kontrol et, taşarsa madde metinlerini kısalt):
  `"/c/Program Files/Google/Chrome/Application/chrome.exe" --headless=new --no-pdf-header-footer
  --print-to-pdf="<repo>\salih-acikgoz-cv.pdf" "file:///<repo>/cv/kaynak.html"`
- İndirmeler GA4'e `cv_download` olayı olarak gider.
- Kullanıcı CV'yi hero'da **istemedi** ve iddialı kart/buton sevmedi ("çok arayıştaymışım
  gibi"); sadece iletişimde sade, küçük bir bağlantı olarak kalmalı.

## Kişisel bilgiler (kaynak: kullanıcı + LinkedIn PDF)

- Güncel iş: **BrotherHustle**. LinkedIn'de hâlâ eski adı "İşim Dijital" yazıyor —
  siteye **İşim Dijital yazma**, BrotherHustle kalacak.
- Eğitim:
  - İstanbul Topkapı Üniversitesi — Yapay Zeka, Tezli Yüksek Lisans (2026 – devam)
  - Anadolu Üniversitesi Açıköğretim — Yapay Zeka Destekli Kodlama, Ön Lisans (2026 – devam)
  - Akdeniz Üniversitesi — İşletme Enformatiği, Lisans (2018 – 2022), 3.70, bölüm birincisi
    (Yüksek Onur Belgesi de var ama kullanıcı sitede/CV'de **istemedi**)
- Sertifika: Makine Öğrenmesi Operasyonları 101. Diller: Türkçe (ana dil), İngilizce
  (profesyonel çalışma).
- Deniz Egece: LinkedIn özetinde "Yönetim Bilişim Sistemi Uzmanı" da geçiyor; sitede
  "Dijital Pazarlama Uzmanı" kullanılıyor.

## Tasarım kararları (kullanıcının tercihleri)

- Koyu tema (`--bg: #0b0f14`), vurgu `--accent: #4f9dff`; logo degradesi
  mavi → mor (`#2f7bff` → `#6a2cff`), rakamlar da bu degradeyle.
- Profil fotoğrafı (`profile.jpg`, 608×760, bel hizası kadraj):
  - Masaüstü: hero'da sağda 320px dikey kart, 16px köşe, alt kısmı zemine karışır.
  - Mobil: kartvizit düzeni — solda 120px foto (14px köşe), sağında unvan + isim.
  - Kullanıcı **fazla zoom'lu kadrajı sevmedi**; mobilde de masaüstüyle aynı foto.
  - Tam daire foto ve fotoğraf üstünde rozet/yazı **istenmiyor**.
- Farklı türde bilgileri (okul / sertifika / dil) aynı kart ızgarasına **koyma**;
  kullanıcı bunu sevmedi, ayrı bloklar istiyor.
- Meta CPAS en önemli uzmanlık ama Araçlar'da **ayrıca işaretlenmiyor** (kullanıcı istemedi);
  tüm etiketler aynı, sade/koyu. Dolgulu mavi etiket "seçili buton/filtre" gibi duruyordu.
- "Araçlar & Teknolojiler" başlığı kalsın (alternatifler önerildi, kullanıcı değiştirmedi).
- Bölüm geçişleri net olsun (kullanıcı "her yer aynı, sıkıcı" dedi, 2026-09-30): `alt` bölümlerde
  köşelerden mavi/mor radial ışık + üst/alt kenarda degrade çizgi (`border-image`); her
  `.section-title` altında logo degradesiyle 44px çizgi. `alt` bölümlerin içeriği düz
  bölümlerle aynı hizada (`calc(var(--max-width) - 48px)`).
- Araçlar grupları `.tool-group` kutularında, her grubun rengi `--c` (RGB) ile: `tg-ads` mavi,
  `tg-ai` mor, `tg-design` pembe, `tg-web` turkuaz. Sol şerit + soldan sönen degrade zemin;
  etiketlerin içi koyu kalır, sadece kenarlık renk alır. Yeni grup eklerken yeni `tg-*` rengi ver.
- Hareketler (2026-10-11, kullanıcı 404'teki havayı istedi, hepsini beğendi): hero'da dolaşan mavi/mor
  ışık + sönen ızgara (`.hero-bg`; ilk sürüm fazla yavaştı, fark edilmedi → 9-11 sn), rakam şeridi
  sırayla aşağıdan belirir ve aynı anda hızlıca (1,2 sn) 0'dan sayar; düşük değerler belirme sırasında
  soluk kalıyor. Uzun süreler (2,5 sn), tam görünmeyi beklemek (mobilde 0+ bekledi) ve saymayı tamamen
  kaldırmak denendi, kullanıcı bu son halde karar kıldı (2026-10-11), güncel işte
  nabız atan yeşil `.live` nokta ("Halen"), bölümler kaydırınca belirir + başlık çizgisi çizilir
  (`.reveal`, script.js bitince sınıfı kaldırır ki kart hover'ı bozulmasın). Hepsi
  `prefers-reduced-motion`'da kapalı. Hareketleri belirgin yap; çok sakin olunca kullanıcı göremiyor.
- **Hareketler ve görsel dil (2026-10-17, kullanıcı "baya canlı olsun" dedi, hepsini beğendi):**
  - Hero açılışı: öğeler bulanıktan netleşerek sırayla gelir, isim harf harf yükselir (`.ch`),
    unvan (eyebrow) bir kez rastgele harflerden çözülür (`scramble`), foto perde gibi aşağıdan açılır
    (`photo-curtain`, `backwards` dolgu; `both` olursa 3D eğilmeyi kilitler). Hero'da 3. ışık pembe.
  - Fareyle (sadece `(hover: hover) and (pointer: fine)`): hero fotoğrafı 3D eğilir + parlama; hero
    butonları mıknatıslı; kartlarda içte imleci izleyen ışık (`.card::before`) ve dönen degrade kenar
    (`.card::after`, `@property --spin`, sadece hover'da döner); marka logoları 3D eğilir.
  - "İletişime Geç" degradeli, ara ara üstünden parlama geçer. Rakamlar cam kartlarda, renkleri akar.
  - Araç etiketleri grup görününce sırayla zıplar (`tag-pop`, `backwards` dolgu), hover'da grubun rengi.
  - Bölüm başlıkları: kelimeler maskeden kayarak çıkar (`.section-title .w`).
  - Zaman çizelgesi çizgisi: firma ekrana girince bir kez mavi→mor çizilir ve **dolu kalır**
    (`.line-pending`).
  - Sayfaya %5 film greni (`body::after`, SVG gürültü).
  - Hepsi `prefers-reduced-motion`'da kapalı. Lighthouse mobil (2026-10-17): Erişilebilirlik,
    En İyi Uygulamalar, SEO 100.
  - **Efekt sayısı doygun:** awwwards 2026 kazananlarında ölçülülük öne çıkıyor; kullanıcıya da
    "bundan sonrası içerikten gelmeli (vaka çalışması)" dendi. Yeni efekt önermeden önce bunu düşün.
- İş Deneyimi'nde **firma üstte** (h3), pozisyon altta — iki işte unvan aynı olduğu için. CV'de de aynı.
- Öne çıkan projelerde "CPAS Türkiye" başlığı (cpasturkiye.com değil).
- E-Ticaret Marka Danışmanlıkları'nda müşteri marka adı (asfamoda, Kozagen vb.) **yazma**.
- Hazume kullanıcının kendi projesi: ev hanımlarının evde yaptığı yemekleri satabildiği
  sipariş platformu. Reklam/pazarlama projesi gibi anlatma; rakip marka adı (Yemeksepeti
  vb.) geçirme. "Kendi girişimim" gibi ifadeler de istenmiyor.

## Dikkat

- **Görsel formatı (2026-10-11):** sayfadaki `<img>` görselleri **WebP** (Pillow: `quality=82, method=6`;
  şeffaf logolar `lossless=True`). JPEG/PNG kalanlar bilerek: og görselleri (`og-image.jpg`,
  `yazilar/*-og.jpg`; bazı uygulamalar WebP önizleme göstermiyor), JSON-LD `image`'daki `profile.jpg`,
  site ikonları (PNG/ICO), `logo-mark.png` ve `logo.png` (kaynak dosyalar). Yeni görsel eklerken WebP yap.
  Site Cloudflare arkasında = zaten CDN; ayrıca CDN kurma (kullanıcı sordu, gerek yok dendi).

- `404.html` bağımsız bir sayfa: stil içinde gömülü, tüm adresler tam (`https://salihacikgoz.com/...`)
  çünkü her derinlikte açılabilir; `?v=dev` kullanmaz. `.htaccess` ile bağlı (`ErrorDocument`).
  `.htaccess` ayrıca `www.` adresini 301 ile `salihacikgoz.com`'a yönlendirir (HTTPS'i Cloudflare yapar).
  `noindex`, GA4'e `page_not_found` olayı gönderir. Kullanıcı "havalı" istedi, beğendi (2026-09-30).
- `images/salihacikgoz.JPG` (orijinal foto) ve `Profile.pdf` (LinkedIn dışa aktarımı)
  `.gitignore`'da; sadece ilk bilgisayarda var, repoya/sunucuya gitmemeli.
- `*.md` dosyaları deploy'da hariç tutulur (sunucuda herkese açık olmasın).
- Site Cloudflare arkasında; CSS/JS/görseller 7 gün önbellekleniyor. `index.html`'deki her
  yerel dosya adresi `?v=dev` ile bitmeli (ör. `images/yeni.png?v=dev`). Deploy sırasında
  `?v=dev` commit kodu ile değiştirilir, böylece her yayında önbellek atlanır.
  **İstisna:** site ikonları (`images/site-icon-48.png`, `images/site-icon-192.png`,
  `images/apple-touch-icon.png`, kökte yedek `favicon.ico`) sabit adreste, `?v=` yok — Google arama
  sonucundaki logo sabit adres ve 48'in katı kare ikon ister. Koyu zemin (#0b0f14) üzerine SA
  amblemi, 48/192 ve `favicon.ico` yuvarlak köşeli (%22, köşe dışı şeffaf; apple-touch-icon kare
  çünkü iOS kendi yuvarlar); `logo.png`'den Pillow ile üretildi (2026-09-30).
  İkonu değiştirince **dosya adını da değiştir** (HTML'deki 3 sayfada: index, 404, makale): Google
  ikonu adrese göre önbellekliyor; 2026-10-10'da eski `favicon.ico`/`icon-192.png` adreslerinde
  Google hâlâ eski (şeffaf zeminli, beyaz harfli) ikonu gösteriyordu, bu yüzden `site-icon-*` adlarına
  geçildi. Cloudflare'de de Purge Cache > Custom Purge ile eski adresleri temizlet.
- Deploy önce diğer dosyaları, `index.html`'i **en son** yükler (ayrı adım, curl ile). Yayın
  sırasında yeni `?v=` adresli CSS/PDF'e istek atma: yarım dosya Cloudflare'de 7 gün kalır
  (2026-09-30'da oldu). Canlı kontrolü `index.html` yeni `?v=` kodunu gösterdikten sonra yap.

## SEO

- Head'de og/twitter etiketleri (görsel `images/og-image.jpg`, 1200×630), canonical ve
  schema.org Person JSON-LD var. İş/eğitim değişince **JSON-LD'yi de güncelle**.
- Site Google Search Console'a eklendi, `sitemap.xml` gönderildi (2026-09-30).
  Google dizininde (`site:salihacikgoz.com` ile çıkıyor, kullanıcı doğruladı 2026-09-30).
  Windows'taki hafızada dizin hatırlatma notu varsa artık gereksiz, silinebilir.
- GA4 kurulu (`G-B23FWT14V4`, head'de gtag). `script.js` e-posta/telefon/LinkedIn tıklamalarını
  `contact_click` olayı (`method` parametresi) olarak gönderir.
- İçerik değişince `sitemap.xml` içindeki `<lastmod>` tarihini güncelle.

## Alt alan adı projeleri (2026-10-31)

Kullanıcı kendi kullanacağı projeleri `*.salihacikgoz.com` altında, **indekslenmeden ve ayrı depolarda** yayınlıyor.
Ana siteye bağlantı verilmez, `sitemap.xml`'e eklenmez.
- Barındırma: **Cloudflare Pages** (Natro değil; Natro paketi 1 site, Node yok). DNS zaten Cloudflare'de;
  Pages > Custom domains ile bağlanır. Natro'da alt alan adı açınca Cloudflare'e A kaydı düşüyor, Pages'le çakışır → silinmeli.
- Cloudflare hesabı: `salihacikgoz.kurumsal@gmail.com` (wrangler bu bilgisayarda giriş yapmış).
- Giriş gereken projelerde Cloudflare Access **kullanılmıyor** (Zero Trust kart istedi, kullanıcı istemedi).
- **Skyler** (`skyler.salihacikgoz.com`, klasör `Desktop\Skyler White`): kişisel muhasebe paneli (kart ekstreleri,
  borç/alacak). Kendi `CLAUDE.md` ve `README.md`'si var; orada çalışırken onları oku.

## Kaldığımız yer (2026-11-26, Mac)

Hepsi yayında. Bu oturumda "Çalıştığım markalar" baştan ele alındı (ayrıntı: sayfa yapısı 6b, Markalar):
- Liste 20 → 50 (cpasturkiye.com `/api/settings`) → **89** (Jale'deki ACTIVE + PAUSED müşteriler eklendi).
- Takipçiye göre sıra, Hiccup 1., Diversey 2. (kullanıcı: Diversey istisnası kalsın).
- Tasarım: yuvarlak logolar, açılışta 20 (telefonda 15) + "Tümünü gör" çizgili ayraç, masaüstünde kayan sektör seçici,
  telefonda alt çizgili sekmeler. Hepsi yerel deneme sayfasında (`marka-denemeleri.html`, `.git/info/exclude`'da) seçenek
  seçenek, **her biri ayrı sekmede** gösterilerek seçildi — kullanıcı bu çalışma şeklini seviyor, tasarım işlerinde böyle devam et.
  Telefondan bakması için sadece deneme dosyalarını ayrı klasörden `--bind 0.0.0.0` ile sun (repo kökünü ağa açma, `.env` var).
- Sektörler her firmanın Trendyol'da sattığı ürünlere bakılarak verildi; "Diğer" yok (Evcil Hayvan, Otomotiv ayrı sekme).
**Açık kalanlar (markalar):** mağazası bulunamayan 8 firmadan 7'si ve Rachel Corrie 2026-12-25'te cpasturkiye.com listesinden eklendi; sadece Emir Koleksiyon yok. Gen Farma (cinsel sağlık) eklenmedi, kullanıcı karar verecek.
cpasturkiye.com'da SEPETTENEVAR bağlantısı Ruxene mağazasına gidiyor (kullanıcı orada düzeltecek; bizde doğru: `-m-108928`).
**Sıradaki öneri listesi** (kullanıcıya sunuldu, seçim bekleniyor): 1) İletişim'e WhatsApp + LinkedIn referansları (önerilen),
2) projelere gerçek görsel (Hazume), 3) yeni vaka kartları (Meta toplamları bekleniyor).
**Dil:** kullanıcıya her yanıt **Türkçe** olmalı (tablolar, seçenekler dahil); bu oturumda birkaç kez İngilizceye kayıldı,
kullanıcı "İngilizce yazdığı için anlayamıyorum" dedi.

## Kaldığımız yer (2026-11-25 akşam, Mac → evde Windows'ta devam)

Hepsi yayında: Yazılar 2'li kompakt kartlar; vaka kartları Jale'ye bağlı (`sync/vakalar.py`); Markalar'da sektör filtresi +
küçük ⓘ bilgi notu ("Logoya tıklayarak…"). Önizleme artık Brave'de (Windows'ta da Brave varsa onu kullan).
**Uygulanan öneri listesi (kullanıcı "adım adım" dedi):**
1. CPAS vs Trendyol içi ROAS karşılaştırması → **yapılmadı**: 14,9x vs 14,5x (55 marka, 5 haftalık Jale), fark yok; sadece 17/55
   markada CPAS önde. Kullanıcıya "göstermeyelim" denildi. Vaka kartlarındaki marka bazlı karşılaştırma yeterli.
2. Yeni vakalar (ev aksesuarı ~25x, Elektronik ~37x) → kullanıcıdan Meta toplamları (harcama, ciro, satış, tarih) bekleniyor.
3. Markaları kategorize → **yapıldı** (filtre hapları).
4. **Sıradaki:** İletişim'e sade WhatsApp bağlantısı + LinkedIn tavsiyelerinden 2-3 referans (kullanıcıdan metinleri al).
5. Projelere gerçek görsel (ör. Hazume ekran görüntüsü).
Kullanıcı yapacak: Search Console'da `/yazilar/tv-reklamlari-kime-calisiyor/` için "Dizine eklenmesini iste".
Natro FTP bazen zaman aşımına düşüyor (2026-11-25 bir kez): `gh run rerun <id>` ya da yeni commit ile yeniden yayınla.
`help/` klasörü kullanıcının ekran görüntüleri için (commit etme).

## Kaldığımız yer (2026-10-17)

2026-10-17 oturumu (Windows, gece 01:20'ye kadar): hepsi yayında, son commit'ler temiz.
- Büyük görsel/hareket yenilemesi ("Hareketler ve görsel dil (2026-10-17)").
- Vaka çalışması "Rakamlarla Sonuçlar" (sayfa yapısı 6b) + CV'ye rakamlı CPAS maddesi (PDF tek sayfa).
- Logo bağlantıları `/` (adreste `#top` kalmıyor).
- Sonuçlar bölümü kullanıcının telefonunda kontrol edildi ve düzeltildi; sitenin geri kalanına da
  kullanıcı telefonda baktı, "her şey güzel" dedi (2026-10-21).
- Kullanıcı "sonra devam edelim" dedi; sıradaki iş belirlenmedi. Öneri olarak: vaka kartlarına kısa
  hikâye (neler yapıldı), kenara alınan fikirler, markaları kategorize etmek.

2026-10-11 oturumunda yapılanlar hepsi yayında (Windows'ta yapıldı, ertesi gün laptopta devam):
İletişim'e sosyal ikonlar (Instagram, X, Medium, LinkedIn), hero'da dolaşan ışık + ızgara, rakam
şeridinde hızlı sayaç, bölümlerin kayarak belirmesi, "Halen"de canlı nokta, deneyimde firma üstte
(CV dahil), zaman çizelgesinde firma/okul logoları, "Çalıştığım Markalar" bölümü (20 Trendyol
mağazası), görseller WebP'ye çevrildi. Ayrıntılar ilgili bölümlerde.
**Oturum başında:** kısa bir "nerede kalmıştık" özeti ver; aşağıdaki hatırlatmalardan uygun
olan 1-2 tanesini sor (hepsini birden değil).
Açık kalanlar:
- **Vaka çalışması yapıldı (2026-10-17):** "Rakamlarla Sonuçlar" (sayfa yapısı 6b). İleride
  istenirse: vaka başına ayrıntılı hikâye (neler yapıldı, ne kadar sürede) için kullanıcıdan bilgi al;
  şimdilik kartlarda sadece rakamlar var.
- **Ara ara hatırlat — Medium canonical (2026-10-11 kararı):** Kullanıcı artıları/eksileri dinledi,
  "şimdilik Medium'da kalsın" dedi; Medium canonical'ı Medium'da bırakıyor. Her oturumda **sorma**;
  ~ayda bir ya da yeni makale eklenirken tek cümleyle hatırlat ("Medium canonical'ı siteye çevirmeyi
  düşündün mü?"). Kullanıcı açıkça "artık hatırlatma" demeden bu maddeyi silme. Yol: yazıda ⋯ >
  Edit story > ⋯ > More settings > Advanced > Customize canonical link. Son hatırlatma: 2026-10-11.
- **Kullanıcı yapacak (Search Console):** makale adresi için "Dizine eklenmesini iste"
  (ana sayfa için 2026-10-10'da yapıldı).
- Kullanıcı yeni makale yazdıkça gönderecek; düzen için "Yazılar (makaleler)" bölümüne bak.
- **Google arama ikonu:** 2026-10-10'da sonuçta hâlâ eski ikon (beyaz dairede kaybolan beyaz "S")
  çıkıyordu; canlı ikonlar doğruydu, Google önbelleği eskiydi. İkonlar `site-icon-*` adlarına taşındı,
  kullanıcı ana sayfa için yeniden dizine ekleme istedi. **Çözüldü (2026-11-18):** kullanıcı Google'da
  yeni ikonun çıktığını doğruladı; tekrar sorma.
- **Kullanıcı yapacak (GA4):** `contact_click`'i önemli etkinlik olarak işaretlemek ve `method`
  için "İletişim yöntemi" özel boyutu oluşturmak (Yönetici > Etkinlikler / Özel tanımlar).
- **Windows'ta `gh` girişi yapılmadı:** `"/c/Program Files/GitHub CLI/gh.exe" auth login --web`
  (kullanıcı `!` ile çalıştırmalı). O zamana kadar yayını canlı siteyi yoklayarak doğrula.
- Mobil görünüm 2026-09-30'da kullanıcı tarafından telefonda kontrol edildi, sorun yok.
  2026-10-21'de kullanıcı tüm siteye (2026-10-17/18 değişiklikleri dahil) telefonda baktı, sorun yok.
- **Chrome DevTools MCP** (Windows'ta çalışıyor): gerçek tarayıcıda ölçüm/ekran görüntüsü için
  `new_page` / `evaluate_script` / `emulate` (mobil: `390x844x3,mobile,touch`). Headless
  `--virtual-time-budget` animasyon zamanlamasında güvenilmez, kullanma.
- E-postayı hiçbir dış servise (User-Agent dahil) gönderme; 2026-10-11'de Vikipedi sorgusunda
  yanlışlıkla gönderildi, kullanıcıya söylendi.
- Headless dar ekran ipucu: sayfayı 390/360px `iframe` içeren bir çerçeve HTML'inde çekince
  (`--allow-file-access-from-files`) mobil görüntü doğru çıkıyor.

## Yapılabilecekler

- **Hatırlat — kenara alınan fikirler (2026-10-11, kullanıcı "sonra dönelim" dedi):** hero'da dönen
  kelime (Meta → Google → TikTok → Yandex; gösterişli, sevmeyebilir), İletişim'e sade
  WhatsApp bağlantısı, LinkedIn tavsiyelerinden 2-3 referans. Uygun bir anda "kenara aldıklarımıza
  dönelim mi?" diye sor. (Kartlarda ışık ve ilerleme çubuğu 2026-10-17'de yapıldı.)

- **Hatırlat — markaları kategorize etmek (2026-10-11, kullanıcı ileride yapmak istiyor):**
  "Çalıştığım Markalar" iki katmanlı gruplansın: önce iş türü (CPAS reklamları, site reklamları
  vb.), altında sektör (kadın giyim, ev tekstili, kozmetik vb.). Kullanıcı yeni markalar da
  ekleyecek; hangi markanın hangi gruba girdiğini kullanıcıdan al. Ara ara (birkaç oturumda bir)
  "markaları kategorize etmeye başlayalım mı?" diye sor.
- Öne çıkan projelere gerçek görsel eklemek (şimdilik renkli ikon kapakları var).
- Referans/müşteri yorumları. (Marka logoları yapıldı → "Çalıştığım Markalar". Proje kartlarında
  marka adı yazmama kuralı hâlâ geçerli.)

## Denenip beğenilmeyenler

- Mobil hero'da fotoğrafı sağa almak (136px, butonlar alt alta tam genişlik): 2026-09-30'da
  denendi, kullanıcı "şu anki hali daha iyi" dedi → mevcut düzen (foto solda 120px) kalıyor,
  tekrar önerme.
- Zemini bir ton açmak (`#131a23`, "site çok mu dark" sorusu üzerine): 2026-10-11'de karşılaştırma
  gösterildi, kullanıcı "böyle kalsın" dedi → `#0b0f14` kalıyor, tekrar önerme.
- Bölüm başlıklarının üstüne sıra numarası (01, 02 …): 2026-09-30'da denendi, "sarmadı".
- Komple yeniden tasarım (2026-11-18, `frontend-design` skill'iyle; skill `~/.claude/skills/frontend-design/`'da
  kurulu): mürekkep laciverti zemin (#14123A), Bricolage Grotesque (dar genişlik, sıkı harf aralığı) + Instrument Sans,
  solda yapışkan bölüm başlıkları, dev ₺ ciro rakamı, sakin/canlı/yok hareket seçici. Kullanıcı: "çok dağınık,
  yazılar iç içe girmiş gibi" → tamamen geri alındı. Yama yedeği: `~/Documents/Projeler/tasarim-denemeleri/2026-11-18-lacivert-redesign.patch`.
  Kullanıcı tasarıma "sonra bakalım" dedi. Tekrar denenirse: sıkı harf aralığı/dar yazı genişliği ve yapışkan yan
  başlık sütunu kullanma; değişiklikleri parça parça (önce tek bölüm) göster. Mac'te Chrome yok, ekran görüntüsü alamıyorum.
- 2026-10-17'de denenip kaldırılanlar (tekrar önerme):
  - Sayfa genelinde fareyi takip eden büyük ışık (`cursor-aura`): "çok sevemedim".
  - Zaman çizelgesi çizgisinin kaydırmaya bağlı dolması (`animation-timeline: view()`): gri kalan
    kısım, özellikle alttaki eski firma "tamamlanmamış gibi" duruyordu → bir kez çizilip dolu kalıyor.
  - Özet'te ifadelerin altına fosforlu kalem çizgisi: "dikkat dağıtıyor".
  - Menü bağlantılarında hover'da harf karışması (scramble): "midemi bulandırdı, gözümü yordu".
    (Açılışta unvanın bir kez çözülmesi kaldı.)
  - Sayfa sonunda dev "SALİH AÇIKGÖZ" yazısı: "bir tık narsist" → yerine dev SA amblemi.
  - Altbilgide colophon ("El yapımı · HTML, CSS, JS · framework yok"): "çok sevmedim".
