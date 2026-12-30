# AGENTS.md

## Tentang Project
Project ini adalah aplikasi mobile web bernama Jejak Sampah.
Tujuannya membantu warga melaporkan tumpukan sampah di sekitar mereka, memantau status laporan, dan mendapatkan poin dari setiap laporan.

Pengguna contoh: Tiara, memiliki 120 Poin.

## Aturan untuk AI Agent
- Buat tampilan mobile-first, seperti aplikasi HP, bukan website desktop lebar.
- Gunakan bahasa Indonesia yang ramah dan sederhana.
- Ikuti desain, warna, dan urutan halaman di bawah ini, jangan diubah sendiri.
- Jelaskan setiap perubahan dengan bahasa sederhana untuk pemula.
- Fokus pada tampilan dulu, gunakan data contoh/dummy.

## Desain dan Warna
- Warna utama: hijau segar untuk header, tombol LAPOR SAMPAH, dan tombol KIRIM LAPORAN.
- Warna aksen: kuning-oranye untuk kartu poin.
- Background: putih / krem sangat muda.
- Kartu dan tombol: sudut membulat besar (rounded), bayangan lembut.
- Font: sans-serif modern, judul tebal besar.

## Halaman 1: Beranda
- Tulisan kecil di atas: JEJAK SAMPAH
- Judul: Halo, Tiara
- Di kanan atas ada badge: 120 Poin
- Search bar: Cari laporan di sekitar kamu...
- Tombol besar hijau: LAPOR SAMPAH
  Subtitle: Foto dan laporkan sampah di sekitarmu
- Menu 3 tombol: Laporanku, Peta Sampah, Tukar Poin
- Bagian: Laporan sekitar
  Subtitle: Pantau kondisi lingkungan terdekat, filter Terdekat
- Contoh kartu laporan:
    1. Sampah menumpuk di Jl. Pandanaran - 200m dari kamu - Belum Dibersihkan
    2. Sampah plastik di tepi jalan - 450m dari kamu - Sedang Dibersihkan
  Setiap kartu ada foto sampah di sebelah kiri.
- Bottom navigation: Beranda, Peta Sampah, Tukar Poin

## Halaman 2: Lapor Sampah
- Header hijau dengan tombol kembali dan judul: Lapor Sampah
- Foto sampah (WAJIB)
- Kotak upload putus-putus: Klik untuk Foto Sampah
  Subtitle: Ambil foto untuk melengkapi laporanmu
- Jenis Sampah: Pilih kategori yang paling sesuai
  Pilihan: Plastik, Organik, B3, Bangunan
  Plastik terpilih secara default.
- Lokasi: Jl. Pandanaran, Semarang
  Subtitle: Terdeteksi Otomatis
- Tombol besar hijau di bawah: KIRIM LAPORAN

## Halaman 3: Tukar Poin
- Header putih dengan tombol kembali dan judul: Tukar Poin
- Kartu kuning-oranye besar: Poin Kamu - 120 Poin
  Subtitle: Tukar poinmu dengan hadiah pilihan
- Bagian: Hadiah pilihan
  Subtitle: Pilih hadiah yang ingin kamu tukar
- Daftar hadiah:
    1. Pulsa 10K - 100 Poin - tombol TUKAR
    2. Es Teh Kantin - 50 Poin - tombol TUKAR
    3. Voucher Jajan - 150 Poin - Kurang 30 Poin (tidak bisa ditukar)
- Catatan: Poin dapat ditukar di mitra resmi Jejak Sampah
- Bottom navigation: Beranda, Peta Sampah, Tukar Poin

## Teknologi
- HTML, CSS, dan JavaScript
- Satu file untuk tampilan awal agar mudah dipelajari pemula
