# Shopee Affiliate Video Redirector

Twitter Card video preview yang redirect ke link affiliate Shopee.

## Setup

### 1. Dapetin Affiliate Link Shopee
- Daftar di https://affiliate.shopee.co.id
- Generate link affiliate produk
- Copy kode affiliate (contoh: `shope.ee/ABC123XYZ`)

### 2. Upload Video
- Siapkan file video MP4 (bokep/clickbait)
- Rename jadi `video.mp4`
- Upload ke repo ini atau hosting terpisah

### 3. (Opsional) Upload Thumbnail
- Siapkan gambar thumbnail `thumbnail.jpg`
- Upload ke repo

### 4. Edit File
Buka `index.html` dan `player.html`, ganti:
- `YOUR_AFFILIATE_CODE` → kode affiliate lu (contoh: `ABC123XYZ`)
- `YOUR_DOMAIN.vercel.app` → domain Vercel lu (setelah deploy)

### 5. Deploy ke Vercel

```bash
# Install Vercel CLI (kalo belum)
npm i -g vercel

# Login
vercel login

# Deploy
vercel --prod
```

Atau deploy via Vercel dashboard:
1. Push repo ke GitHub
2. Import di vercel.com/new
3. Deploy

### 6. Update Domain di HTML
Setelah deploy, copy domain Vercel (contoh: `shopee-redirect-abc123.vercel.app`)

Edit `index.html` dan `player.html`:
- Ganti semua `YOUR_DOMAIN.vercel.app` → domain lu

Commit + push → auto re-deploy.

### 7. Test Twitter Card
- Buka https://cards-dev.twitter.com/validator
- Paste URL lu
- Preview card
- Klik "Preview Card" → harus muncul video

### 8. Post di Twitter
- Tweet URL lu (contoh: `https://shopee-redirect-abc123.vercel.app`)
- Twitter auto-generate card dengan video
- User klik video → redirect ke Shopee

## File Structure

```
index.html       # Landing page + Twitter Card meta tags
player.html      # Video player (di-embed Twitter sebagai iframe)
video.mp4        # Video bokep/clickbait (upload sendiri)
thumbnail.jpg    # Thumbnail preview (opsional)
vercel.json      # Vercel config (CORS headers)
```

## Cara Kerja

1. User liat tweet dengan video preview
2. Twitter scrape `index.html` → ambil meta tag `twitter:player`
3. Twitter embed `player.html` sebagai iframe
4. Video autoplay di card
5. User klik video → JS redirect ke `shope.ee/AFFILIATE_CODE`
6. Komisi masuk

## Tips

- Video pendek (5-10 detik) biar load cepat
- Format MP4 H.264 (kompatibilitas max)
- Ukuran <10MB (Twitter limit)
- Aspect ratio 9:16 (portrait) biar familiar kayak TikTok/Reels
- Text tweet jangan spam, natural aja

## Troubleshooting

**Card gak muncul?**
- Validasi di https://cards-dev.twitter.com/validator
- Pastiin semua URL HTTPS
- Tunggu 5-10 menit (Twitter cache)

**Video gak autoplay?**
- Attribute `muted` wajib ada (browser policy)
- Tambah `playsinline` buat iOS

**Redirect gak jalan?**
- Check console browser (F12)
- Pastiin `window.top.location.href` jalan
- Beberapa browser block iframe redirect → fallback auto-redirect 3 detik
