# GudangFlow — House Bar

## Isi paket
- `index.html`: aplikasi GudangFlow dengan data awal dari workbook yang diberikan.
- `manifest.webmanifest`, `sw.js`, `icon.svg`: dukungan PWA/offline.
- Data awal: 1.178 master barang dan 255 transaksi keluar yang terbaca dari workbook Desember 2026.

## Cara menjalankan
Untuk uji cepat, buka `index.html` di browser desktop. Untuk pemasangan sebagai PWA di Android, unggah seluruh isi folder ini ke hosting HTTPS (misalnya hosting statis milik sendiri), lalu buka URL-nya di Chrome Android dan pilih "Tambahkan ke layar utama/Install app".

## Penyimpanan dan backup
Data transaksi baru disimpan di IndexedDB pada perangkat/browser. Gunakan menu Laporan & backup untuk mengunduh backup JSON. CSV dapat dibuka dengan Excel; ekspor XLSX memuat pustaka Excel dari CDN dan membutuhkan koneksi saat pustaka belum tersedia.

## Catatan integrasi
Paket ini adalah modul awal mandiri, belum disatukan ke navigasi House Bar karena file sumber House Bar belum disertakan. Data awal mengikuti saldo `STOCK` di sheet REKAP lalu menerapkan transaksi keluar dari sheet MONITORING; saldo berjalan dihitung sebagai saldo awal dikurangi transaksi keluar.
