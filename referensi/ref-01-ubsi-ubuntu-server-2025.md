# Ref-01: Implementasi Web Server Menggunakan Ubuntu Server (UBSI, 2025)

> **Catatan:** Dokumen ini adalah ringkasan terstruktur dari PDF contoh laporan kampus (23 halaman) untuk analisis format dan pelajaran mutu. **Bukan sumber sitasi ilmiah dan dilarang disalin.**

---

## 1. Metadata Dokumen Asli

| Atribut | Keterangan |
| :--- | :--- |
| **Judul** | *Implementasi Web Server Menggunakan Ubuntu Server* |
| **Jenis Tugas** | Tugas Projek Mata Kuliah Sistem Operasi |
| **Penyusun** | Kelompok 2 (5 mahasiswa: Alvinavia Khoerunnisa, Firdha Pramesti, Ika Maida, Khalista Naura Sustih Yudha, Nazwa Aulia Fadira) |
| **Program Studi / Kampus** | Sistem Informasi Kampus Kabupaten Karawang (PSDKU Kab. Karawang), Universitas Bina Sarana Informatika |
| **Tanggal / Tahun** | Desember 2025 |
| **Tebal Dokumen** | 23 halaman (hlm. romawi `i–iii` + isi `1–19`) |

---

## 2. Daftar Isi & Daftar Gambar Asli

### Daftar Isi
- Kata Pengantar (`i`), Daftar Isi (`ii`), Daftar Gambar (`iii`)
- **BAB I PENDAHULUAN** (`1`)
  - `1.1 Latar Belakang Masalah` (`1`)
  - `1.2 Tujuan` (`2`)
  - `1.3 Metode` (`2`)
  - `1.4 Analisis Sistem` (`3`)
    - `1.4.1 Hardware Yang Digunakan` (`3`)
    - `1.4.2 Sistem Operasi Linux` (`6`)
- **BAB II PEMBAHASAN** (`7`)
  - `2.1 Sejarah Linux dan Penciptanya` (`7`)
  - `2.2 Kelebihan dan kekurangan Sistem Operasi Linux` (`8`)
    - `2.2.1 Kelebihan Sistem Operasi Linux` (`8`)
    - `2.2.2 Kekurangan Sistem Operasi Linux` (`8`)
  - `2.3 Installl Linux melalui VirtualBox` (`9`)
    - `2.3.1 Installl melalui VirtualBox` (`9`)
    - `2.3.2 Installl Linux ISO` (`12`)
- **BAB III PENUTUP** (`18`)
  - `3.1 Kesimpulan` (`18`)
  - `3.2 Saran` (`18`)
- **DAFTAR PUSTAKA** (`19`)

### Daftar Gambar (17 Gambar)
- `Gambar 1.1` Prosesor yang Digunakan, `Gambar 1.2` Kapasitas RAM, `Gambar 1.3` Kapasitas Storage, `Gambar 1.4` Konfigurasi Jaringan (`ipconfig /all`).
- `Gambar 2.1–2.5` Pengunduhan dan instalasi Oracle VirtualBox 7.2.4 di Windows.
- `Gambar 2.6–2.13` Pengunduhan ISO Kali Linux 2025.4 hingga login dan tampilan desktop Kali Linux.

---

## 3. Ringkasan Terstruktur Isi Laporan

### BAB I PENDAHULUAN
- **1.1 Latar Belakang Masalah:** Membuka dengan peran sistem operasi (*"Dalam era digital saat ini..."*), lalu membahas Ubuntu Linux untuk server dan Kali Linux (Offensive Security) beserta alat keamanan bawaannya.
- **1.2 Tujuan:** 4 poin bernomor (mengetahui konsep & tahapan implementasi web server Ubuntu Server, memahami fungsi Ubuntu Server, menjelaskan instalasi/konfigurasi web server Linux, dan menambah wawasan). **Tidak ada subbab Rumusan Masalah maupun Manfaat.**
- **1.3 Metode:** 3 metode (Observasi, Studi Literatur, dan Praktik Langsung / *Hands-on Practice*).
- **1.4 Analisis Sistem:**
  - **1.4.1 Hardware Yang Digunakan:** Membandingkan syarat minimal (CPU dual-core >2 GHz, RAM 2 GB, storage 20 GB, jaringan stabil) dengan spesifikasi host aktual pada screenshot (Intel Core i3-10105F @ 3.70 GHz, RAM 16,0 GB 2400 MHz, Storage 1.51 TB, IP Wi-Fi `192.168.1.8` / gateway `192.168.1.1`).
  - **1.4.2 Sistem Operasi Linux:** Alasan singkat pemilihan Ubuntu Server (kinerja, kompatibilitas, manajemen paket, pembaruan keamanan, komunitas).

### BAB II PEMBAHASAN
- **2.1 Sejarah Linux dan Penciptanya:** Linus Torvalds (1991), lisensi GNU GPL, Free Software Foundation, dan manajemen patch.
- **2.2 Kelebihan dan Kekurangan Sistem Operasi Linux:** Sifat *open-source*, pembaruan keamanan gratis, dan kustomisasi vs keterbatasan driver *hardware* serta dukungan *gaming*.
- **2.3 Installl Linux melalui VirtualBox:**
  - **2.3.1:** Langkah instalasi Oracle VirtualBox 7.2.4 pada host Windows.
  - **2.3.2:** Langkah instalasi **Kali Linux 2025.4** (`x86_64` ISO, VM 4405 MB RAM, 2 CPU, 20 GB disk, *Graphical install*, akun `ubsicikampek`, GRUB, hingga desktop Kali Linux). *Tidak ada bagian instalasi/konfigurasi Apache, Nginx, ataupun pengujian web server.*

### BAB III PENUTUP & DAFTAR PUSTAKA
- **3.1 Kesimpulan:** Menyatakan implementasi web server menggunakan Ubuntu Server berjalan baik, dan menyebut *"Proses remasting yang dilakukan..."* padahal tidak dibahas di BAB II.
- **3.2 Saran:** 3 poin umum (pembaruan sistem berkala, pengujian jaringan lebih luas, penambahan layanan pendukung).
- **Daftar Pustaka (6 entri asli):** `Dasar, K. (n.d.)`, `Encep et al. (2024)`, `Manik et al. (2021)`, `Sanjaya et al. (2024)`, `Suhendi & Wardana (2022)`, `Syaifuddin & Amrulloh (2025)`.

---

## 4. Catatan Audit Kualitas (Untuk Pembelajaran Proyek Ini)

| Aspek | Temuan pada Ref-01 | Implikasi bagi Proyek Kita |
| :--- | :--- | :--- |
| **Struktur BAB I** | Mengikuti pola 4 poin (`Latar Belakang`, `Tujuan`, `Metode`, `Analisis Sistem`), tanpa `Manfaat`. | Menunjukkan `Manfaat` memang lazim ditiadakan pada laporan tugas projek Sistem Operasi UBSI. |
| **Konsistensi Topik** | **Inkonsisten berat:** Judul & BAB I membahas *Web Server Ubuntu Server*, BAB II menginstal *Kali Linux* tanpa web server, BAB III menyebut *remasting*. | Wajib memastikan judul, BAB I, bukti di `evidence/`, isi BAB II, dan kesimpulan BAB III 100% sinkron. |
| **Ketepatan Teknis** | Menyebut Core i3-10105F sebagai *dual core* (padahal 4-core), memakai perintah Windows `ipconfig /all` untuk jaringan server, serta salah ketik berulang (*Installl*, *instalansi*, *menenga*, *kompenen*). | Seluruh spesifikasi perangkat di `1.6.1` wajib diverifikasi dari bukti aktual dan ditinjau ulang ejaannya. |
| **Kualitas Daftar Pustaka** | Sitasi rusak: `Dasar, K. (n.d.)`, entri `Manik et al.` mencampurkan nama prodi/institusi sebagai penulis, serta judul jurnal & DOI banyak yang hilang. | Menegaskan pentingnya sistem verifikasi metadata di `journal/bibliography.md` sebelum penulisan. |
| **Gaya Penulisan** | Membuka 1.1 dengan klise (*"Dalam era digital saat ini..."*) dan mencampur banyak *typo* spasi tanda baca. | Hindari klise dan jalankan audit `.agent/instructions/anti-slop.md`. |
