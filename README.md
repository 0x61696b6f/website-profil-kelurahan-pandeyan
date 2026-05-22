# Profil Kelurahan Pandeyan

Website profil Kelurahan Pandeyan yang dibangun dengan Astro dan siap di-deploy ke Vercel.

## Teknologi

- Astro
- Tailwind CSS v4
- Motion
- Astro Icon

## Menjalankan Proyek Secara Lokal

1. Pastikan Node.js versi 22.12.0 atau lebih baru sudah terpasang.
2. Install dependensi:

```sh
npm install
```

3. Jalankan mode pengembangan:

```sh
npm run dev
```

4. Buka `http://localhost:4321` di browser.

## Build Produksi

Untuk memastikan proyek siap di-upload ke Vercel, jalankan:

```sh
npm run build
```

Hasil build akan berada di folder `dist/`.

## Tutorial Upload ke Vercel

### Opsi 1: Upload dari GitHub

1. Push project ini ke repository GitHub.
2. Login ke Vercel.
3. Klik **Add New > Project**.
4. Import repository GitHub yang berisi proyek ini.
5. Vercel akan mendeteksi Astro secara otomatis.
6. Pastikan pengaturan build berikut:
	- **Build Command**: `npm run build`
	- **Output Directory**: `dist`
	- **Install Command**: `npm install`
7. Klik **Deploy**.

### Opsi 2: Deploy manual dari CLI Vercel

1. Install Vercel CLI secara global jika belum ada.
2. Login ke akun Vercel.
3. Jalankan deploy dari root project.

```sh
vercel
```

4. Ikuti langkah yang diminta CLI sampai proyek berhasil dipublikasikan.

## Catatan Penting

- Beberapa gambar dan video menggunakan sumber eksternal, jadi pastikan koneksi internet aktif saat situs dibuka.
- Jika Anda mengubah data atau konten halaman, jalankan kembali `npm run build` sebelum deploy.
- File konfigurasi Vercel ada di [vercel.json](vercel.json).

## Struktur Singkat Proyek

```text
/
├── public/
├── src/
│   ├── components/
│   ├── data/
│   ├── layouts/
│   ├── pages/
│   └── styles/
├── astro.config.mjs
├── package.json
└── vercel.json
```
