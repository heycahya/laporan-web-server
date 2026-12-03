# Direktori Referensi Laporan Proyek (`referensi/`)

> **PERINGATAN PENGGUNAAN**
> 1. Berkas di dalam direktori ini hanyalah **contoh pembanding format dan struktur laporan** mata kuliah Sistem Operasi (UBSI, 2025) yang diberikan pengguna.
> 2. **Bukan sumber sitasi ilmiah** — dilarang mengutip dokumen-dokumen ini ke dalam Daftar Pustaka maupun menyalin teks/daftar pustakanya tanpa verifikasi sumber primer di `journal/`.
> 3. **Dilarang plagiasi** — jangan menyalin kalimat, struktur paragraf, ataupun klaim dari contoh laporan ini ke dalam `drafts/laporan.md`.
> 4. **Tidak menggantikan struktur terkunci** — kerangka resmi laporan proyek tetap mengacu pada `docs/02-struktur-laporan.md` kecuali pengguna menyetujui perubahan melalui `docs/04-log-keputusan.md`.

---

## 1. Indeks Dokumen Referensi

| Kode | File Markdown | Judul Laporan Asli | Konteks / Tahun |
| :---: | :--- | :--- | :--- |
| **Ref-01** | `referensi/ref-01-ubsi-ubuntu-server-2025.md` | *Implementasi Web Server Menggunakan Ubuntu Server* | Tugas Projek Sistem Operasi — Kelompok 2, SI PSDKU Karawang, UBSI (Desember 2025) |
| **Ref-02** | `referensi/ref-02-ubsi-cbl-apache-debian-2025.md` | *Implementasi Web Server Menggunakan Apache pada VirtualBox Berbasis Debian* | Laporan *Case Base Learning* (CBL) — Prodi SI, FTI UBSI (2025) |
| **Ref-03** | `referensi/ref-03-ubsi-ubuntu-nginx-2025.md` | *Implementasi Web Server Menggunakan Ubuntu Server dengan Nginx* | Tugas Projek Sistem Operasi — Kelompok 5, Prodi SI, FTI UBSI (November 2025) |

---

## 2. Perbandingan Struktur Antarreferensi vs Kerangka Proyek

| Komponen Laporan | Ref-01 (Ubuntu Server) | Ref-02 (CBL Debian + Apache) | Ref-03 (Ubuntu + Nginx) | Kerangka Proyek Saat Ini (`docs/02-struktur-laporan.md`) |
| :--- | :--- | :--- | :--- | :--- |
| **Bagian Depan** | Kata Pengantar, Daftar Isi, Daftar Gambar | Cover, Daftar Isi | Kata Pengantar, Daftar Isi, Daftar Gambar | Akan disesuaikan saat kompilasi akhir |
| **Struktur BAB I** | `1.1 Latar Belakang Masalah`<br>`1.2 Tujuan`<br>`1.3 Metode`<br>`1.4 Analisis Sistem` (`1.4.1`–`1.4.2`) | Format CBL 2 Bab: `BAB I Instalasi dan Konfigurasi Web Server` (`1.1` Spesifikasi, `1.2` Instalasi, `1.3` Konfigurasi) | `1.1 Latar Belakang Masalah`<br>`1.2 Tujuan`<br>`1.3 Metode`<br>`1.4 Analisis Sistem` (`1.4.1`–`1.4.2`) | `1.1 Latar Belakang Masalah`<br>`1.2 Rumusan Masalah`<br>`1.3 Tujuan`<br>`1.4 Manfaat` *(kandidat eliminasi)*<br>`1.5 Metode Pelaksanaan`<br>`1.6 Analisis Sistem dan Lingkungan Implementasi` (`1.6.1`–`1.6.3`) |
| **Struktur BAB II** | `2.1` Sejarah Linux, `2.2` Kelebihan/Kekurangan Linux, `2.3` Instalasi Kali Linux via VirtualBox | `BAB II Penutup` (`2.1 Kesimpulan`) | `2.1` Sejarah Linux & Web Server, `2.2` Kelebihan/Kekurangan Ubuntu, `2.3` Software, `2.4` Implementasi Nginx (`2.4.1`–`2.4.3`) | `2.1` Landasan Teori, `2.2` Analisis & Perancangan, `2.3` Implementasi Web Server, `2.4` Implementasi Keamanan Server, `2.5` Pengujian & Evaluasi |
| **Struktur BAB III** | `3.1 Kesimpulan`, `3.2 Saran` | *(Sudah masuk BAB II)* | `3.1 Kesimpulan`, `3.2 Saran` | `3.1 Kesimpulan`, `3.2 Saran` |
| **Daftar Pustaka & Lampiran** | Daftar Pustaka (6 entri, metadata bermasalah) | Tidak ada | Daftar Pustaka (4 entri, metadata bermasalah) | Daftar Pustaka (APA 7th via Mendeley) + Lampiran |

---

## 3. Pelajaran Penting (*Dos & Don'ts*) untuk Proyek Ini

### A. Temuan Pola BAB I Kampus (UBSI)
- Baik **Ref-01** maupun **Ref-03** (keduanya laporan tugas projek Sistem Operasi UBSI 2025 dengan format 3 bab) sama-sama memakai pola **4 subbab utama**:
  1. `Latar Belakang Masalah`
  2. `Tujuan`
  3. `Metode`
  4. `Analisis Sistem` (Hardware & Sistem Operasi)
- **Tidak ada satu pun dari ketiga contoh laporan yang memakai subbab `Manfaat`.** Temuan ini memperkuat opsi untuk **mengeliminasi `1.4 Manfaat`** dan **mempertahankan `Metode Pelaksanaan`**, sementara `1.2 Rumusan Masalah` tetap layak dipertahankan agar keterkaitan ke `3.1 Kesimpulan` lebih terstruktur daripada contoh referensi.

### B. Hal yang Layak Ditiru
- Kerapian kelengkapan bagian depan pada **Ref-01** dan **Ref-03** (Kata Pengantar, Daftar Isi, Daftar Gambar).
- Alur pembuktian visual yang runtut pada **Ref-02** dan **Ref-03**: menampilkan status layanan (`systemctl status`), status firewall (`ufw status`), alamat IP / port forwarding, hingga hasil akses aktual di browser.

### C. Kesalahan Kritis yang Wajib Dihindari
1. **Ketidaksinkronan Judul vs Isi (Ref-01):** Judul laporan *Implementasi Web Server Menggunakan Ubuntu Server*, tetapi isi BAB II malah instalasi Kali Linux 2025.4 tanpa instalasi web server, lalu kesimpulan menyebut *"proses remasting"*.
2. **Metadata Daftar Pustaka Rusak (Ref-01 & Ref-03):** Muncul sitasi tak valid seperti `Dasar, K. (n.d.). Sistem Operasi.`, nama program studi masuk menjadi nama penulis, atau entri tanpa judul jurnal/DOI.
3. **Pembukaan Klise (*Slop*) (Ref-01 & Ref-03):** Diawali frasa generik seperti *"Dalam era digital saat ini..."* dan *"Perkembangan teknologi informasi yang pesat..."*.
4. **Celah Keamanan pada Implementasi Contoh (Ref-02):** Menampilkan `phpinfo()` dan *directory listing* (`Index of /`) yang dalam proyek *securing web server* justru harus dinonaktifkan dan diuji penutupannya.
