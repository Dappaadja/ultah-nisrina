# Selamat Ulang Tahun, Nisrina! 🎂

Web interaktif kartu ucapan ulang tahun dengan animasi tiup lilin, pesan doa, efek konfeti, dan musik lembut (*music box*).

## Musik

File musik ada di `public/music/romansa-masa-depan.mp3` dan diakses lewat URL `/music/romansa-masa-depan.mp3` (Vite otomatis menyalin folder `public/` ke `dist/` saat build). File ini tidak pernah kedaluwarsa dan tidak butuh layanan eksternal.

Kalau mau memakai link eksternal (misalnya Vercel Blob **public**), ganti konstanta `MUSIC_URL` di bagian script `index.html`:

```js
const MUSIC_URL = "https://<nama-store>.public.blob.vercel-storage.com/music/romansa-masa-depan.mp3";
```

Jika `MUSIC_URL` gagal dimuat, script otomatis kembali memakai file lokal sebagai cadangan.

## Cara Menggunakan

1. **Buka Langsung di Browser:**
   Cukup buka file `index.html` di browser mana pun (Chrome, Safari, Edge, Firefox) tanpa perlu instalasi apa pun.

2. **Deploy Gratis ke GitHub Pages:**
   - Buka menu **Settings** di repository GitHub Anda.
   - Masuk ke menu **Pages** di bilah kiri.
   - Di bagian **Branch**, pilih `main` dan folder `/(root)`.
   - Klik **Save**. Halaman ucapan Anda langsung aktif dan bisa dibagikan!

3. **Mode Pengembangan (Opsional):**
   ```bash
   npm install
   npm run dev
   ```
