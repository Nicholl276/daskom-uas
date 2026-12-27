# Web Kelompok — UAS Dasar Komputasi

Website statis 4 halaman bertema **Universitas Dian Nuswantoro (Udinus)** untuk tugas UAS mata kuliah Dasar Komputasi. Dibuat sederhana menggunakan HTML dan CSS tanpa framework maupun build tool.

## Fitur

- **Header** dengan background awan biru (`awanbiru.jpg`) dan judul "Web Kelompok" di semua halaman.
- **Navbar** yang sama di keempat halaman: Home, Riwayat Hidup, Buku Tamu, Jadwal Kuliah.
- **Halaman Home** berisi profil singkat Udinus: apa itu Udinus, sejarah, lokasi kampus, fakultas, dan kontak.
- **Halaman Riwayat Hidup** berisi biodata, makanan kesukaan, dan hobby dari 3 anggota kelompok.
- **Halaman Buku Tamu** berisi form isian tamu yang sudah dirapikan.
- **Halaman Jadwal Kuliah** berisi jadwal kuliah Semester 1 dalam satu tabel memanjang (Senin–Jumat).

## Struktur Folder

```text
daskom-uas/
├── home.html
├── riwayat-hidup.html
├── buku-tamu.html
├── jadwal-kuliah.html
├── awanbiru.jpg
├── fotoudinus.jpg
├── kampus-udinus.webp
├── img/
│   └── A11.2026.16943.jpg
└── README.md
```

## Penjelasan File

### `home.html`

Halaman utama website. Menampilkan judul "Universitas Dian Nuswantoro" dan kartu konten yang berisi:

- Galeri 2 foto kampus (`fotoudinus.jpg` dan `kampus-udinus.webp`).
- **Apa itu Udinus?** — penjelasan singkat tentang Udinus, akreditasi, dan jumlah program studi.
- **Sejarah Singkat** — asal-usul Udinus dari IMKA (1986) sampai menjadi universitas (2001).
- **Lokasi Kampus** — Kampus Utama Semarang, Kampus Kediri, dan Kampus Lombok.
- **Fakultas** — daftar 6 fakultas di Udinus.
- **Kontak & Informasi** — nomor telepon, email, dan link ke situs resmi `www.dinus.ac.id`.

### `riwayat-hidup.html`

Halaman biodata ketiga anggota kelompok. Setiap anggota ditampilkan dalam blok `.riwayat` berisi:

- Foto anggota (`width="100" height="150"`).
- Biodata dalam `<pre>` + `<font size=5>`: Nama, Alamat, RT/RW, Kelurahan, Kecamatan, Kota, Tempat & Tanggal Lahir, dan No. HP.
- **Makanan Kesukaan** (list `<ul>`).
- **Hobby** (list bertingkat `<ol type="A">` dan `<ol type="I">`).

Antar anggota dipisahkan oleh baris tanda `=` penuh selebar halaman (`<p class="garis-pemisah">`). Di dalam tiap anggota, biodata dan bagian makanan/hobby dipisahkan oleh `<hr color=black>`.

Data anggota saat ini:

1. **Anggota 1** — Raka Ramadhanu Suryansyah (lengkap).
2. **Anggota 2** — Nicho Kurnia Adi Nugroho (lengkap).
3. **Anggota 3** — masih placeholder (`......................`) untuk diisi.

### `buku-tamu.html`

Halaman form buku tamu. Form dibungkus kartu di tengah halaman (`.form-container`) dengan judul "Buku Tamu". Isian form:

- Nama Lengkap (`mnama`, teks)
- Jenis Kelamin (`mjk`, radio: Laki-laki / Perempuan)
- Alamat (`malmt`, teks)
- E-mail (`memail`, teks)
- Aktif Pada Sosial Media (checkbox: Facebook, Twitter, Whatsapp, Instagram, Path)
- Mengetahui Web Ini Dari (`info`, dropdown)
- Pesan (`pesan`, textarea)
- Tombol **Kirim** (`type="submit"`) dan **Batal** (`type="reset"`)

Catatan: form ini hanya tampilan, belum terhubung ke server atau database.

### `jadwal-kuliah.html`

Halaman jadwal kuliah Semester 1. Judul "Jadwal Kuliah" rata tengah, lalu satu tabel memanjang ke bawah di tengah halaman dengan kolom:

| Hari | Jam | Matkul | Ruang |
|------|-----|--------|-------|

- Header "Semester 1" muncul sekali di bagian atas tabel.
- Tiap hari (Senin–Jumat) dipisahkan baris kosong kecil (`.pemisah`).
- Kolom Hari memakai `rowspan` sesuai jumlah mata kuliah per hari.
- Data jadwal:

| Hari | Jam | Matkul | Ruang |
|------|-----|--------|-------|
| Senin | 07.00–08.40 | Dasar Pemrograman | D.3.N |
| Senin | 10.20–12.00 | Bahasa Indonesia | Kulino |
| Selasa | 10.20–12.00 | Dasar-Dasar Komputasi | D.3.N |
| Selasa | 14.10–15.50 | Pengantar Teknologi Informasi | Kulino |
| Rabu | 08.40–10.20 | Fisika | H.5.9 |
| Rabu | 12.30–15.00 | Kalkulus | H.5.10 |
| Kamis | 08.40–10.20 | Dasar Pemrograman | H.5.10 |
| Kamis | 10.20–12.00 | Fisika | H.5.3 |
| Jumat | 12.30–14.10 | Pendidikan Agama Islam | Kulino |

### `awanbiru.jpg`

Gambar background awan biru yang dipakai sebagai `background-image` pada bagian header (`.header`) di keempat halaman. Diatur dengan `background-size: 100% 100%` supaya melebar penuh mengikuti lebar header.

### `fotoudinus.jpg`

Foto gedung Kampus Udinus Semarang yang ditampilkan di galeri halaman `home.html`.

### `kampus-udinus.webp`

Foto halaman/kawasan Kampus Udinus Semarang yang ditampilkan di galeri halaman `home.html` (diambil dari situs resmi Udinus).

### `img/A11.2026.16943.jpg`

Foto anggota 2 (Nicho Kurnia Adi Nugroho) yang dipakai di `riwayat-hidup.html`.

### `README.md`

Dokumentasi proyek ini.

## Cara Menjalankan

1. Clone atau download repository ini.
2. Buka file `home.html` di browser (klik dua kali), atau jalankan lewat ekstensi Live Server.
3. Navigasi ke halaman lain lewat navbar.

## Catatan

- Foto Anggota 1 (`A11.2026.16944.jpg`) dan foto Anggota 3 (`foto-anggota-3.jpg`) belum ada di folder, sehingga gambarnya masih tampil sebagai gambar rusak.
- Data Anggota 3 di `riwayat-hidup.html` masih berupa placeholder dan perlu diisi.
