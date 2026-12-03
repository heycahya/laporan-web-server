# Ref-03: Implementasi Web Server Menggunakan Ubuntu Server dengan Nginx (UBSI, 2025)

> **Catatan:** Dokumen ini adalah ringkasan terstruktur dari contoh laporan proyek Sistem Operasi kampus untuk analisis struktur dan pelajaran mutu. **Bukan sumber sitasi ilmiah dan dilarang disalin.**

---

## 1. Metadata Dokumen Asli

| Atribut | Keterangan |
| :--- | :--- |
| **Judul** | *Implementasi Web Server Menggunakan Ubuntu Server dengan Nginx* |
| **Jenis Tugas** | Tugas Projek Mata Kuliah Sistem Operasi |
| **Penyusun** | Kelompok 5 (6 mahasiswa: Arinni Septiani, Ayudhiaz Dwi Juniyanti, Eka Novi Kartika, Ina Siti Masduroh, Sarah Widiya, Syafa Alya Pradiva) |
| **Program Studi / Kampus** | Prodi Sistem Informasi, Fakultas Teknik dan Informatika, Universitas Bina Sarana Informatika (Karawang) |
| **Tanggal / Tahun** | November 2025 |

---

## 2. Daftar Isi & Daftar Gambar Asli

### Daftar Isi
- Kata Pengantar (`ii`), Daftar Isi (`iii`), Daftar Gambar (`iv`)
- **BAB I PENDAHULUAN** (`5` *— penomoran halaman pada Daftar Isi mereset ke `1` pada `1.2`*)
  - `1.1 Latar Belakang Masalah` (`5`)
  - `1.2 Tujuan` (`1`)
  - `1.3 Metode` (`1`)
  - `1.4 Analisis Sistem` (`2`)
    - `1.4.1 Hardware yang digunakan` (`2`)
    - `1.4.2 Sistem Operasi yang digunakan` (`2`)
- **BAB II PEMBAHASAN** (`3`)
  - `2.1 Sejarah` (`3`)
    - `2.1.1 Sejarah Linux dan Ubuntu Server` (`3`)
    - `2.1.2 Perkembangan Web Server di Linux` (`4`) *(di teks juga memuat subjudul Pengertian Nginx)*
  - `2.2 Kelebihan dan Kekurangan Ubuntu Server` (`5`)
    - `2.2.1 Kelebihan Ubuntu Server` (`5`)
    - `2.2.2 Kekurangan Ubuntu Server` (`6`)
  - `2.3 Software yang dibutuhkan untuk implementasi web server` (`6`)
  - `2.4 Implementasi Web Server di Ubuntu Server` (`7`)
    - `2.4.1 Instalasi nginx web server` (`7`)
    - `2.4.2 Konfigurasi Virtual Host untuk Nginx Pada Nginx` (`11`)
    - `2.4.3 Pengujian Web Server` (`13`)
- **BAB III PENUTUP** (`14`)
  - `3.1 Kesimpulan` (`14`)
  - `3.2 Saran` (`14`)
- **DAFTAR PUSTAKA** *(tercantum di akhir dokumen, tidak masuk ke Daftar Isi)*

### Daftar Gambar (11 Gambar)
- `Gambar 2.1–2.5` `apt update`/`upgrade`, instalasi Nginx, aktivasi layanan, pengecekan UFW (`ufw enable`), dan izin `Nginx Full`.
- `Gambar 2.6–2.11` Pengecekan IP (`ip a` → `192.168.16.243`), halaman default Nginx, pembuatan `/var/www/html/index.html`, dan hasil akses di browser.

---

## 3. Ringkasan Terstruktur Isi Laporan

### BAB I PENDAHULUAN
- **1.1 Latar Belakang Masalah:** Membahas kebutuhan layanan web (*"Perkembangan teknologi informasi yang pesat..."*), pemilihan Ubuntu Server (*open-source*, stabil, dukungan komunitas), serta manfaat implementasi pada lingkungan virtual untuk pembelajaran mahasiswa.
- **1.2 Tujuan:** Satu paragraf narasi mengenai pemahaman mekanisme HTTP, konfigurasi dasar server, manajemen paket, dan langkah keamanan dasar. **Tidak ada Rumusan Masalah maupun Manfaat.**
- **1.3 Metode:** 3 poin (Studi Literatur, Praktik Langsung / *Hands-on Practice*, Observasi).
- **1.4 Analisis Sistem:**
  - **1.4.1 Hardware yang digunakan:** Menyebutkan kebutuhan minimal (CPU Dual Core, RAM 2 GB disarankan 4 GB, Storage 20 GB, jaringan, fisik/VM) — *tidak mencantumkan spesifikasi host aktual*.
  - **1.4.2 Sistem Operasi yang digunakan:** Menulis `Ubuntu Server 20.04 LTS / 22.04 LTS` di teks, padahal pada screenshot terminal terlihat `ubuntu noble` (Ubuntu 24.04 LTS) dengan kernel `6.8.0-71-generic`.

### BAB II PEMBAHASAN
- **2.1 Sejarah:** Sejarah kernel Linux (Linus Torvalds, 1991), GNU/FSF (Richard Stallman), perkembangan web server Linux, serta pengertian Nginx.
- **2.2 Kelebihan dan Kekurangan Ubuntu Server:** Stabilitas, manajemen paket, keamanan, komunitas vs keterbatasan aplikasi komersial, ketergantungan CLI, kebutuhan restart saat update inti.
- **2.3 Software yang dibutuhkan:** Ubuntu Server, VirtualBox, Nginx, Terminal/SSH Client, Browser, dan UFW.
- **2.4 Implementasi Web Server di Ubuntu Server:**
  - **2.4.1:** `sudo apt update -y`, `sudo apt upgrade -y`, `sudo apt install nginx -y`, `systemctl start/enable nginx`, `sudo ufw enable`, `sudo ufw allow 'Nginx Full'`.
  - **2.4.2:** Memeriksa IP (`ip a` → `192.168.16.243`), mengakses halaman default Nginx, lalu mengedit `/var/www/html/index.html` untuk menampilkan daftar anggota kelompok.
  - **2.4.3:** Menguji akses halaman HTML statis di browser melalui HTTP (`http://192.168.16.243` — status *Not secure*).

### BAB III PENUTUP & DAFTAR PUSTAKA
- **3.1 Kesimpulan:** Layanan Nginx pada Ubuntu Server berhasil berjalan dan diakses melalui alamat IP server.
- **3.2 Saran:** Pahami perintah dasar Linux, rujuk dokumentasi resmi, perhatikan keamanan server, dan kembangkan ke layanan web dinamis.
- **Daftar Pustaka (4 entri asli):** `Dwiyatno et al. (2020)`, `PARENRENG et al. (n.d.)`, `Rahmadani et al. (2025)`, `Rahman et al. (2024)`.

---

## 4. Catatan Audit Kualitas (Untuk Pembelajaran Proyek Ini)

| Aspek | Temuan pada Ref-03 | Implikasi bagi Proyek Kita |
| :--- | :--- | :--- |
| **Struktur BAB I** | Sama seperti Ref-01: memakai 4 subbab (`Latar Belakang`, `Tujuan`, `Metode`, `Analisis Sistem`) tanpa `Manfaat`. | Menguatkan bukti pola baku proyek Sistem Operasi UBSI bahwa subbab `Manfaat` boleh dieliminasi. |
| **Konsistensi Versi & Bukti** | Teks `1.4.2` menulis Ubuntu `20.04/22.04 LTS`, sedangkan screenshot aktual menunjukkan Ubuntu `noble` (`24.04`); menyisakan typo judul (`Konfigurasi Virtual Host untuk Nginx Pada Nginx`) dan catatan jujur soal template Apache yang diganti Nginx. | Pastikan versi OS/layanan di BAB I–II diverifikasi dari bukti aktual agar tidak bertentangan dengan screenshot. |
| **Kedalaman Teknis** | Lebih baik daripada Ref-01 karena benar-benar mengimplementasikan web server + UFW dasar, namun masih sebatas HTML statis HTTP (*Not secure*) tanpa HTTPS, SSH hardening, Fail2ban, PHP/DB, maupun uji keamanan. | Proyek kita jauh lebih komprehensif (Apache + PHP + MariaDB + aplikasi RBAC + 12 lapisan keamanan + test suite), sehingga struktur `2.2`–`2.5` kita harus dipertahankan. |
| **Kualitas Daftar Pustaka & Penomoran** | Nomor halaman Daftar Isi inkonsisten (`5` lalu `1`), Daftar Pustaka tidak tercantum di Daftar Isi, `Rahman et al. (2024)` memasukkan alamat kampus ke penulis, dan `Dwiyatno`/`Rahmadani` tanpa nama jurnal & DOI. | Jaga penomoran halaman & Daftar Pustaka lewat audit akhir `.agent/workflows/quality-review.md` dan `journal/bibliography.md`. |
