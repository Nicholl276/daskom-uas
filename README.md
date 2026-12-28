# Web Kelompok — UAS Dasar Komputasi

Website statis 5 halaman bertema **Universitas Dian Nuswantoro (Udinus)** untuk tugas UAS mata kuliah Dasar Komputasi. Dibuat sederhana menggunakan HTML dan CSS tanpa framework, build tool, maupun JavaScript.

- **Repo:** [Nicholl276/daskom-uas](https://github.com/Nicholl276/daskom-uas)
- **Live Demo:** <https://nicholl276.github.io/daskom-uas/>
- **Anggota Kelompok:**
  1. Raka Ramadhanu Suryansyah
  2. Nicho Kurnia Adi Nugroho
  3. Pandhutanaya Sultanul Atsiil

## Fitur

- **Font** halaman Home, Profil Anggota, Jadwal Kuliah, dan Gallery memakai Google Font **Poppins** (dengan fallback `Segoe UI`, Arial, sans-serif); halaman Buku Tamu memakai font sistem (`Segoe UI`, Arial, Helvetica, sans-serif) tanpa font eksternal.
- **Header** dengan background awan biru (`awanbiru.jpg`) dan judul "Web Kelompok" di semua halaman.
- **Navbar** yang sama di kelima halaman: Home, Profil Anggota, Buku Tamu, Jadwal Kuliah, Gallery.
- **Halaman Home** berisi profil singkat Udinus: apa itu Udinus, sejarah, lokasi kampus, fakultas, dan kontak.
- **Halaman Profil Anggota** (`riwayat-hidup.html`) berisi biodata, makanan kesukaan, dan hobby lengkap dari 3 anggota kelompok.
- **Halaman Buku Tamu** berisi form isian tamu yang sudah dirapikan.
- **Halaman Jadwal Kuliah** berisi jadwal kuliah Semester 1 dalam satu tabel memanjang (Senin–Jumat).
- **Halaman Gallery** (`gallery.html`) berisi 10 foto kampus Udinus dalam grid kartu bergambar.

## Struktur Folder

```text
daskom-uas/
├── index.html
├── home.html
├── riwayat-hidup.html
├── buku-tamu.html
├── jadwal-kuliah.html
├── gallery.html
├── awanbiru.jpg
├── fotoudinus.jpg
├── kampus-udinus.webp
├── img/
│   ├── A11.2026.16942.jpeg
│   ├── A11.2026.16943.jpg
│   ├── A11.2026.16944.jpg
│   └── galeri/
│       ├── bengkel-koding.webp
│       ├── kampus-kediri.webp
│       ├── kampus-lombok.webp
│       ├── kampus-semarang.webp
│       ├── gedung-f.webp
│       ├── laboratorium.webp
│       ├── perpustakaan.webp
│       └── studio-animasi.webp
└── README.md
```

## Penjelasan File

### `index.html`

Halaman pembuka untuk root URL GitHub Pages. Berisi redirect otomatis (`meta refresh`) ke `home.html`, sehingga pengunjung yang membuka <https://nicholl276.github.io/daskom-uas/> langsung diarahkan ke halaman Home.

### `home.html`

Halaman utama website. Menampilkan judul "Universitas Dian Nuswantoro" dan kartu konten yang berisi:

- Galeri 2 foto kampus (`fotoudinus.jpg` dan `kampus-udinus.webp`).
- **Apa itu Udinus?** — penjelasan singkat tentang Udinus, akreditasi, dan jumlah program studi.
- **Sejarah Singkat** — asal-usul Udinus dari IMKA (1986) sampai menjadi universitas (2001).
- **Lokasi Kampus** — Kampus Utama Semarang, Kampus Kediri, dan Kampus Lombok.
- **Fakultas** — daftar 6 fakultas di Udinus.
- **Kontak & Informasi** — nomor telepon, email, dan link ke situs resmi `www.dinus.ac.id`.

### `riwayat-hidup.html`

Halaman **Profil Anggota** berisi biodata ketiga anggota kelompok. Ketiga kartu anggota ditampilkan **sejajar (side by side)** dalam container `.daftar-profil` (flexbox dengan `flex-wrap`) dan otomatis turun ke bawah jika layar sempit. Setiap kartu `.riwayat` berisi:

- Foto profil bulat (`border-radius: 50%`, 140×140) di tengah kartu.
- Biodata dalam tabel `.biodata`: Nama, Alamat, RT/RW, Kelurahan, Kecamatan, Kota, Tempat & Tanggal Lahir, dan No. HP.
- **Makanan Kesukaan** (list `<ul>`).
- **Hobby** (list bertingkat `<ol type="A">` dan `<ol type="I">`).

Di dalam tiap kartu, biodata dan bagian makanan/hobby dipisahkan oleh `<hr color=black>`.

Data anggota saat ini:

| Anggota | Nama | Foto |
|---------|------|------|
| Anggota 1 | Raka Ramadhanu Suryansyah | `img/A11.2026.16944.jpg` |
| Anggota 2 | Nicho Kurnia Adi Nugroho | `img/A11.2026.16943.jpg` |
| Anggota 3 | Pandhutanaya Sultanul Atsiil | `img/A11.2026.16942.jpeg` |

Semua data ketiga anggota sudah terisi lengkap (biodata, makanan kesukaan, dan hobby).

### `buku-tamu.html`

Halaman form buku tamu. Form dibungkus kartu di tengah halaman (`.form-container`) dengan judul "Buku Tamu". Isian form:

- Nama Lengkap (`mnama`, teks)
- Jenis Kelamin (`mjk`, radio: Laki-laki / Perempuan)
- Alamat (`malmt`, teks)
- E-mail (`memail`, email)
- Aktif Pada Sosial Media (checkbox: Facebook, Twitter, Whatsapp, Instagram, Path)
- Mengetahui Web Ini Dari (`info`, dropdown)
- Pesan (`pesan`, textarea)
- Tombol **Kirim** (`type="submit"`) dan **Batal** (`type="reset"`)
- Validasi bawaan browser: field wajib (`required`), format e-mail divalidasi, dan form responsif di layar HP.

Catatan: form ini hanya tampilan, belum terhubung ke server atau database (data yang dikirim hanya muncul sebagai query string di URL).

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

### `gallery.html`

Halaman **Gallery Udinus** menampilkan 10 foto kampus dalam grid responsif (`.galeri-grid` dengan CSS Grid `auto-fit minmax(240px, 1fr)`). Setiap foto dibungkus kartu `<figure class="galeri-item">` dengan caption. Jika foto diklik, muncul **lightbox** untuk melihat foto ukuran besar beserta captionnya. Lightbox ini dibuat **tanpa JavaScript**, hanya memakai CSS `:target`, dan bisa ditutup lewat tombol × atau klik area gelap. Daftar foto:

1. Gedung Utama Udinus (`fotoudinus.jpg`)
2. Halaman Kampus Udinus Semarang (`kampus-udinus.webp`)
3. Gedung Kampus Udinus Semarang (`img/galeri/kampus-semarang.webp`)
4. Kampus Udinus Kediri (`img/galeri/kampus-kediri.webp`)
5. Kampus Udinus Lombok (`img/galeri/kampus-lombok.webp`)
6. Perpustakaan Digital Udinus (`img/galeri/perpustakaan.webp`)
7. Laboratorium Komputer Udinus (`img/galeri/laboratorium.webp`)
8. Studio Animasi & Broadcasting Udinus (`img/galeri/studio-animasi.webp`)
9. Gedung F (`img/galeri/gedung-f.webp`)
10. Coding Workshop (Bengkel Koding) (`img/galeri/bengkel-koding.webp`)

### `awanbiru.jpg`

Gambar background awan biru yang dipakai sebagai `background-image` pada bagian header (`.header`) di kelima halaman. Diatur dengan `background-size: 100% 100%` supaya melebar penuh mengikuti lebar header.

### `fotoudinus.jpg`

Foto gedung Kampus Udinus Semarang yang ditampilkan di galeri halaman `home.html`.

### `kampus-udinus.webp`

Foto halaman/kawasan Kampus Udinus Semarang yang ditampilkan di galeri halaman `home.html` (diambil dari situs resmi Udinus).

### `img/A11.2026.16944.jpg`

Foto anggota 1 (Raka Ramadhanu Suryansyah) yang dipakai di `riwayat-hidup.html`.

### `img/A11.2026.16943.jpg`

Foto anggota 2 (Nicho Kurnia Adi Nugroho) yang dipakai di `riwayat-hidup.html`.

### `img/A11.2026.16942.jpeg`

Foto anggota 3 (Pandhutanaya Sultanul Atsiil) yang dipakai di `riwayat-hidup.html`.

### `img/galeri/`

Kumpulan 8 foto kampus Udinus (format `.webp`) yang dipakai di halaman `gallery.html`.

### `README.md`

Dokumentasi proyek ini.

## Hosting

Website ini di-hosting secara gratis menggunakan **GitHub Pages**:

- **URL:** <https://nicholl276.github.io/daskom-uas/>
- **Sumber deploy:** branch `main`, folder root (`/`)
- **Update otomatis:** setiap `git push` ke branch `main` akan otomatis memperbarui tampilan website dalam beberapa menit.

## Cara Menjalankan

### Lewat internet (hosting)

1. Buka <https://nicholl276.github.io/daskom-uas/> di browser.
2. Navigasi ke halaman lain lewat navbar.

### Secara lokal

1. Clone atau download repository ini.
2. Buka file `home.html` (atau `index.html`) di browser (klik dua kali), atau jalankan lewat ekstensi Live Server.
3. Navigasi ke halaman lain lewat navbar.

## Catatan

- Foto seluruh anggota sudah tersedia: Anggota 1 (`img/A11.2026.16944.jpg`), Anggota 2 (`img/A11.2026.16943.jpg`), dan Anggota 3 (`img/A11.2026.16942.jpeg`).
- Data ketiga anggota sudah terisi lengkap.
- Seluruh halaman memakai HTML dan CSS murni (tanpa JavaScript); lightbox gallery memanfaatkan CSS `:target`.
