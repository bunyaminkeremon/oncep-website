# oncep-website
ONCEP pre-launch landing page

## Ana sayfa

`index.html` elle düzenlenmez; üretilir:

```
node tool/ana-sayfa/uret.js
```

- `tool/ana-sayfa/uret.js` — sayfa düzeni, metinler, stil, hesaplayıcı betiği
- `tool/ana-sayfa/ekranlar.js` — telefon ekranı çizimleri (uygulama ekranlarının örnekleri)
- `tool/ana-sayfa/fiyatlar.json` — değer hesabının GEÇİCİ fiyat tablosu; `node tool/ana-sayfa/fiyat-tablosu-uret.js` ile yeniden üretilir (mobil depo `../oncep_mobile` gerekir, model adları oradaki katalogdan doğrulanır)

Değer hesabı şimdilik bu tahmini tabloyla çalışıyor; uygulama yayına girip yeterli teklif birikince `GET api/PhoneValue/estimate` ucuna bağlanacak.

`tool/` klasörü ve bu README `.assetsignore` ile yayına gitmez.

## Yayın (Cloudflare Workers)

`main`e push = canlı. Ayar `wrangler.jsonc`, adresler `_redirects`, başlıklar `_headers`. Yeni sayfa ekleyince `_redirects`e iki satırını (eğik çizgili ve çizgisiz) ekle; yoksa 404 döner. Yerelde denemek için: `npx wrangler dev`.

`vercel.json` ve `.vercelignore` taşıma tamamlanana kadar geri dönüş için duruyor.

## Güvenlik başlıkları

Başlıklar (CSP dahil) `_headers`'ta. CSP satır içi betiklere yalnız özetle izin verir: bir sayfadaki `<script>` değişince `node tool/csp/uret.js` çalıştır (özetleri yazar; `--kontrol` yalnız denetler). Ana sayfa üreteci bunu kendisi çağırır; `onclick=` gibi satır içi işleyici ve `javascript:` bağlantısı kullanma, CSP engeller.

## Paylaşım görseli

`/paylasim.png` (1200×630) bütün sayfaların `og:image`i. Kaynağı `tool/paylasim-gorseli/kaynak.html`; değiştirince `node tool/paylasim-gorseli/uret.js` ile yeniden üretilir (Windows'ta Edge gerekir). WhatsApp önizlemeyi önbelleğe alır; eski görsel bir süre görünebilir.
