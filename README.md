# REKAPKU

Fondasi aplikasi rekap keuangan offline-first berbasis React, TypeScript, Vite, dan PWA. Fokus implementasi pertama adalah impor WhatsApp.

## Jalankan lokal
Node.js 20+

```bash
npm install
npm run dev
npm run build
```

## Alur saat ini
1. Tambahkan master unit dan alias.
2. Tempel chat laporan WhatsApp.
3. Parser lokal mengekstrak tanggal, unit, nominal, jenis, dan status khusus.
4. Periksa antrean hasil dan sumber pesan.
5. Kandidat belum otomatis menjadi transaksi final.

## Batasan penting
Ini adalah fondasi pengembangan, bukan sistem produksi. Penyimpanan saat ini menggunakan localStorage browser, bukan database terenkripsi. Belum ada autentikasi, audit ledger lengkap, backup/restore, sinkronisasi cloud, RLS, laporan, ekspor, maupun AI. Jangan masukkan data keuangan sensitif/produksi sebelum kontrol tersebut tersedia dan diuji. Parser harus divalidasi menggunakan contoh chat yang telah disamarkan.
