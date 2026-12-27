# liaslabs.me

Lias Labs'ın stüdyo sitesi (GitHub Pages, özel alan adı `liaslabs.me`). 16 Ara 2026'da Blackhole Storm'un Google OAuth
marka doğrulaması için açıldı: Google ana sayfanın ve gizlilik politikasının sahibi olunan, doğrulanmış bir alan adında
olmasını istedi (`*.github.io` kabul edilmedi).

## Yapı

- `index.html`: Lias Labs ana sayfası, oyunların listesi.
- `blackhole-storm/`: Blackhole Storm sayfası ve gizlilik politikası (`blackhole-storm/privacy.html`). Google Cloud
  projesi `blackhole-storm-play` › Branding'deki ana sayfa ve gizlilik adresleri bunlardır; adresleri değiştirme.
- `eat-up-sweetie/`: Eat Up, Sweetie! (Ye Evladım!) sayfası ve gizlilik politikası. Google Cloud projesi `eat-up-sweetie-play` ›
  Branding'de kullanılır; adresleri değiştirme. `privacy.html`'in kaynağı `liaslabs/grandma-says-eat` › `site/privacy.html`;
  `liaslabs.github.io/eat-up-sweetie/privacy.html` ile üç kopya aynı kalmalı.
- `hopobi/`: Hopobi: Jump & Flip (eski çalışma adı Cloudflip) sayfası ve gizlilik politikası. `hopobi/privacy.html` Play Console'a ve
  oyuna (1.0.3'ten itibaren) yazılan adrestir; değiştirme. `liaslabs.github.io/hopobi/privacy.html` ile iki kopya aynı kalmalı (1.0.2 ve
  öncesi eski adresi açar). Kaynak depo: `liaslabs/hopobi`. Ad hep bitişik yazılır: "Hopobi".
- `app-ads.txt`: `liaslabs.github.io/app-ads.txt`'nin kopyası. AdMob bu dosyayı mağaza girişindeki geliştirici sitesinde
  arar; iki kopya aynı kalmalı.
- `fonts/`: IBM Plex Sans ve IBM Plex Sans Condensed (latin, SIL OFL 1.1, `fonts/OFL.txt`).
  Hopobi sayfası için Lilita One (latin, SIL OFL 1.1, `fonts/LilitaOne-OFL.txt`).
- `games/`: ana sayfadaki oyun simgeleri.
- `CNAME`: özel alan adı. **Silme** (silinirse site `liaslabs.me`'den düşer).

## Kurallar

- `blackhole-storm/privacy.html`, `liaslabs/blackhole-storm` deposundaki `privacy.html`'in kopyasıdır; o dosya
  değişince buraya da aynısı konur. Play Store'daki gizlilik bağlantısı hâlâ
  `https://liaslabs.github.io/blackhole-storm/privacy.html`; iki kopya aynı kalmalı.
- Başka bir oyun kendi klasörünü (ör. `unzombie/`) kendi sohbetinden ekler; ana sayfadaki satırı da günceller
  (durum: "On Google Play" / "Coming soon to Google Play" / "In development").
- Kişisel, mali ya da gizli bilgi yazılmaz.
- `liaslabs/liaslabs.github.io` deposuna CNAME konmaz (bütün siteyi yönlendirir, `app-ads.txt` yeri değişir).
- Alan adı Namecheap'te (öğrenci paketi, 1 yıl ücretsiz, bitiş 16 Ara 2027, otomatik yenileme kapalı). DNS:
  Namecheap › Domain List › liaslabs.me › MANAGE › Advanced DNS.
