# ARCHITECTURE - Jejak Sampah

## 1. Gambaran Umum
Jejak Sampah adalah aplikasi mobile web sederhana.
Untuk tahap awal, aplikasi dibuat dengan HTML, CSS, dan JavaScript, menggunakan data contoh (dummy) tanpa database dulu.

## 2. Struktur Folder
laporan-sampah/
- AGENTS.md
- README.md
- docs/
    - PRD.md
    - ARCHITECTURE.md
    - PLAN.md
    - PROGRESS.md
- index.html (akan dibuat nanti)
- style.css (akan dibuat nanti)
- script.js (akan dibuat nanti)

## 3. Halaman / Layar
### Beranda
Menampilkan sapaan pengguna, poin, search, tombol LAPOR SAMPAH, menu, dan daftar laporan sekitar.

### Lapor Sampah
Menampilkan form foto sampah wajib, pilihan jenis sampah, lokasi otomatis, dan tombol KIRIM LAPORAN.

### Tukar Poin
Menampilkan total poin, daftar hadiah, dan tombol TUKAR.

### Bottom Navigation
Menu bawah yang selalu muncul: Beranda, Peta Sampah, Tukar Poin.

## 4. Komponen Utama
- Header
- Kartu Poin
- Search Bar
- Tombol LAPOR SAMPAH
- Kartu Laporan (foto, judul, jarak, status)
- Form Upload Foto
- Pilihan Kategori Sampah
- Kartu Hadiah
- Bottom Navigation

## 5. Data Contoh
Pengguna:
- Nama: Tiara
- Poin: 120

Laporan:
- Sampah menumpuk di Jl. Pandanaran, 200m, Belum Dibersihkan
- Sampah plastik di tepi jalan, 450m, Sedang Dibersihkan

Hadiah:
- Pulsa 10K, 100 Poin
- Es Teh Kantin, 50 Poin
- Voucher Jajan, 150 Poin

## 6. Alur Pengguna
Beranda -> klik LAPOR SAMPAH -> isi foto, jenis, lokasi -> KIRIM LAPORAN -> laporan muncul di Beranda -> pengguna dapat poin -> poin ditukar di halaman Tukar Poin.

## 7. Teknologi
- HTML untuk struktur halaman
- CSS untuk warna hijau, kuning-oranye, kartu membulat, dan tampilan mobile
- JavaScript untuk pindah halaman, memilih kategori, dan interaksi tombol
