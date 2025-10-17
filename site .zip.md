# AYT Vintage — Statik Site
Bu klasör, vintage/ikinci el ürün ticareti için **tek tık deploy** edilebilir bir statik sitedir.

## Dosyalar
- `index.html`: Ana sayfa + katalog + SSS
- `styles.css`: Minimal, mobil uyumlu stil
- `app.js`: Ürünleri `products.json` dosyasından çeker, filtreler ve kartlara basar
- `products.json`: Ürün verisi (örnekler mevcut)

## Hızlı Başlangıç
1. Bu klasörü **Vercel** ya da **Netlify** ile yayımla (statik site).
2. `products.json` içeriğini kendi stoğuna göre düzenle.
3. `index.html` ve `app.js` içindeki WhatsApp numarasını `905555555555` yerine kendi numaranla değiştir.
4. Özel alan adını bağla, HTTPS otomatik gelecek.

## Ürün Alanları
```json
{
  "kod": "CJ-001",
  "marka": "Leathers",
  "model": "Vintage Deri Ceket",
  "kategori": "Ceket",
  "beden": "L",
  "omuz": "48cm",
  "gogus": "56cm",
  "boy": "68cm",
  "fiyat": 450,
  "durum": "temiz", // "defolu" da olabilir
  "gorsel": "https://.../foto.jpg", // boşsa temsili görsel kullanılır
  "not": "Kısa not"
}
```

## Notlar
- Defolu ürünler için `durum` alanını `defolu` yapın; kartta otomatik rozet görünür.
- Fiyat, `₺` ile formatlanır.
- SEO için `<title>`, `<meta name="description">` ve JSON-LD şema eklendi.
- Daha ileri: Mail formu, stok yönetimi (Airtable/Google Sheets), ödeme (Shopier/Iyzico) entegrasyonu eklenebilir.
