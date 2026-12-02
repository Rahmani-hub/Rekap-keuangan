# Implementasi awal WhatsApp-first

Branch: `feat/whatsapp-first-pwa`

## Yang tersedia
- Scaffold React + TypeScript + Vite dan konfigurasi PWA.
- UI responsif dasar untuk desktop dan Android browser.
- Master unit usaha dan alias parser.
- Parser rule-based lokal untuk tanggal numerik, alias unit, nominal berlabel/Rp, pemasukan/pengeluaran, LIBUR/TUTUP/TIDAK LAPOR.
- Preview antrean kandidat dan bukti sumber.
- Kandidat tidak otomatis diposting sebagai transaksi.

## Keterbatasan dan blocker
- Penyimpanan sementara masih localStorage, belum Dexie/IndexedDB.
- Persetujuan UI masih placeholder; belum membuat ledger transaksi final atau audit trail yang memadai.
- Deteksi duplikat/konflik baru dalam satu batch, belum lintas impor atau database.
- Parser belum punya fixture dataset produksi; akurasi tidak boleh diasumsikan.
- PWA perlu diuji install/offline pada perangkat Android.
- Belum ada Supabase Auth/RLS/sync, backup/restore, XLSX, laporan, dan AI.

## Langkah berikutnya
1. Pemilik memberikan 5–10 contoh format chat yang telah disamarkan.
2. Tambahkan test fixtures dan perbaiki parser sampai disetujui pengguna.
3. Migrasikan localStorage ke Dexie/IndexedDB dan tambahkan transaksi + audit append-only.
4. Implementasikan backup/restore dan laporan lokal.
5. Baru lanjutkan Supabase Auth, RLS, outbox sync, dan multi-perangkat.
