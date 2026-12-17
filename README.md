# belanjaIN

Aplikasi web storefront e-commerce berbasis React dan Vite dengan navigasi *mobile-first*, flash sale, voucher promo, dan tema gelap/terang.

**Live Demo:** https://lynxx39.github.io/belanjaIN/

## Fitur Utama

- **Flash Sale** — Countdown timer real-time (`HH:MM:SS`), progress bar stok terjual, dan label diskon.
- **Pencarian & Filter Kategori** — Live search dengan debounce, saran pencarian, dan filter kategori produk.
- **Keranjang & Promo Voucher** — Pengelolaan item keranjang serta kode kupon (`HEMAT50`, `GRATISONGKIR`, `BELANJABARU`, `CASHBACK20`) dengan kalkulasi otomatis.
- **Simulasi Checkout** — Pilihan opsi pengiriman, metode pembayaran (e-wallet, QRIS, transfer VA, COD), dan ringkasan status pesanan.
- **Tema Gelap & Terang** — Toggle dark/light mode dengan penyimpanan preferensi di browser.
- **Navigasi Mobile-First** — Grid produk responsif dan bottom navigation bar untuk layar mobile.

## Tech Stack

- React 19
- Vite
- CSS (Custom Properties, Flexbox, Grid)
- Lucide React & Canvas Confetti

## Menjalankan Lokal

```bash
npm install
npm run dev
```

## Build Produksi

```bash
npm run build
npm run preview
```
