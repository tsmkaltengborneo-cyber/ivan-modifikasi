# Ivan Modifikasi — Versi Netlify (3 tingkat akses)

Netlify tidak menjalankan PHP/MySQL, jadi proyek ini ditulis ulang:

| Bagian | Teknologi | Lokasi |
|---|---|---|
| Tampilan toko | HTML + JavaScript | `public/index.html` |
| Dashboard admin | HTML + JavaScript | `public/admin/` |
| Back end (API) | Netlify Functions (Node.js) | `netlify/functions/api.js` |
| Database | PostgreSQL gratis (Neon) | `db/schema.sql` |

## Cara deploy (sekitar 10 menit)

### 1. Buat database
1. Daftar gratis di https://neon.tech lalu buat project baru.
2. Buka **SQL Editor**, tempel seluruh isi `db/schema.sql`, klik **Run**.
3. Salin **connection string** (bentuknya `postgresql://user:pass@host/db?sslmode=require`).

### 2. Upload ke GitHub
Buat repository baru, unggah seluruh isi folder ini (file `.env` jangan diunggah).

### 3. Hubungkan ke Netlify
1. https://app.netlify.com → **Add new site → Import an existing project** → pilih repository.
2. Pengaturan build sudah ada di `netlify.toml`, biarkan default lalu **Deploy**.
3. Buka **Site configuration → Environment variables**, tambahkan:
   - `DATABASE_URL` = connection string dari Neon
   - `JWT_SECRET` = teks acak panjang (minimal 32 karakter)
4. Buka **Deploys → Trigger deploy → Deploy site** agar variabel terbaca.

### 4. Pakai
- Toko: `https://NAMA-SITUS.netlify.app/`
- Admin: `https://NAMA-SITUS.netlify.app/admin/`

| Tingkat | Login | Hak |
|---|---|---|
| User/Pelanggan | tidak perlu | katalog, keranjang, checkout |
| Admin | `staf` / `admin123` | produk, kategori, pelanggan, pesanan, nota, laporan |
| Superadmin | `admin` / `admin123` | semua akses Admin + hapus pelanggan/pesanan, kelola akun admin, hak akses |

**Wajib:** ganti password `admin123` lewat menu Akun Admin setelah login pertama.

## Tes di komputer sendiri (opsional)
```
npm install
npm install -g netlify-cli
copy .env.example .env      (isi DATABASE_URL dan JWT_SECRET)
netlify dev
```

## Perbedaan dari versi PHP
- Gambar produk diunggah lewat form, otomatis dikecilkan (maks 480px) dan disimpan di database, karena Netlify tidak punya penyimpanan file permanen.
- Produk yang sudah pernah dipesan tidak bisa dihapus (menjaga riwayat penjualan).
- Pesanan yang sudah dibatalkan tidak bisa diaktifkan kembali (menjaga stok tetap benar).
- Hak akses dicek di server pada setiap request, bukan hanya menyembunyikan menu.
