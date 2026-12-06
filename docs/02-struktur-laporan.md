# Struktur Laporan Terkunci (`02-struktur-laporan.md`)

> **STATUS: TERKUNCI (LOCKED)**
> Struktur bab, subbab, dan sub-topik di bawah ini merupakan ketentuan eksplisit pengguna. **Dilarang mengubah, menambah, mengurangi, atau mengganti struktur ini tanpa persetujuan eksplisit pengguna yang dicatat di `docs/04-log-keputusan.md`.**

---

## 1. Kerangka Resmi Laporan

### BAGIAN DEPAN

- Cover (Halaman Sampul)
- Kata Pengantar
- Daftar Isi
- Daftar Gambar

### BAB I PENDAHULUAN

- **1.1** Latar Belakang Masalah
- **1.2** Rumusan Masalah
- **1.3** Tujuan
- **1.4** Metode
- **1.5** Analisis Sistem
  - **1.5.1** Spesifikasi Perangkat Keras
  - **1.5.2** Perangkat Lunak yang Digunakan
  - **1.5.3** Gambaran Lingkungan Implementasi

### BAB II PEMBAHASAN

- **2.1** Landasan Teori
  - Sistem Operasi Linux dan Ubuntu Server
  - Virtualisasi dan VirtualBox
  - Konsep Client-Server dan Web Server
  - Apache, PHP, dan MariaDB
  - Konsep Keamanan Server
- **2.2** Analisis dan Perancangan Sistem
  - Kebutuhan Sistem
  - Arsitektur Sistem
  - Alur Kerja dan Komponen Layanan
- **2.3** Implementasi Web Server
  - Persiapan Ubuntu Server
  - Instalasi dan Konfigurasi Apache
  - Integrasi PHP dan MariaDB
  - Deployment Aplikasi Web
- **2.4** Implementasi Keamanan Server
  - Pengamanan Akun dan Hak Akses
  - Pengamanan SSH
  - Konfigurasi UFW
  - Implementasi Fail2ban
  - Pengamanan HTTPS dan Security Headers
  - Pengamanan Aplikasi dan Database
- **2.5** Pengujian dan Evaluasi *(ringkas dan terfokus)*
  - Pengujian Fungsional dan Keamanan
  - Evaluasi dan Troubleshooting

### BAB III PENUTUP

- **3.1** Kesimpulan
- **3.2** Saran

### BAGIAN AKHIR

- Daftar Pustaka
- Lampiran

---

## 2. Matriks Batas Cakupan Antarsubbab (Anti-Pengulangan)

Untuk mencegah pengulangan pembahasan pada topik yang sama (seperti Apache, Linux, VirtualBox, jaringan, atau keamanan) di beberapa bab, gunakan batas peran berikut:

| Bagian | Fokus Utama (Wajib Dibahas) | Yang Dilarang Diulang di Bagian Ini |
| :--- | :--- | :--- |
| **Bagian Depan** | Halaman sampul (`Cover`), `Kata Pengantar`, dan `Daftar Isi` (identitas penulis/kampus/dosen mengikuti data pengguna). | Pembahasan teknis isi BAB I–III atau mengarang identitas/NIM/tanggal tanpa konfirmasi. |
| **1.1 – 1.4** | Konteks urgensi masalah, pertanyaan riset/proyek, tujuan, dan alur metode kerja proyek. | Penjelasan teori mendalam, detail perintah instalasi, atau hasil uji akhir. |
| **1.5 (1.5.1–1.5.3)** | Inventaris faktual perangkat keras (host & VM), daftar + versi perangkat lunak, dan gambaran ringkas lingkungan implementasi. | Definisi teoretis perangkat lunak (`2.1`), rancangan arsitektur detail (`2.2`), atau langkah konfigurasi (`2.3`–`2.4`). |
| **2.1 Landasan Teori** | Konsep ilmiah, prinsip kerja, dan literatur akademik (*peer-reviewed*/sumber primer) terkait Linux, virtualisasi, client-server, LAMP, dan keamanan server. | Spesifikasi VM proyek (`1.5`), langkah instalasi (`2.3`), atau nilai konfigurasi aktual (`2.4`). |
| **2.2 Analisis & Perancangan** | Kebutuhan fungsional/non-fungsional, desain arsitektur menyeluruh, skema jaringan NAT/port forwarding, dan alur kerja antarkomponen layanan. | Pengulangan definisi teori (`2.1`) atau rincian perintah CLI implementasi (`2.3`–`2.4`). |
| **2.3 Implementasi Web Server** | Realisasi teknis pembangunan layanan web dasar: persiapan Ubuntu Server, Apache, PHP, MariaDB, dan deployment aplikasi. | Detail hardening keamanan lanjutan yang menjadi cakupan `2.4`. |
| **2.4 Implementasi Keamanan Server** | Realisasi teknis kontrol keamanan berlapis: akun/hak akses, SSH, UFW, Fail2ban, HTTPS/security headers, serta keamanan aplikasi & database. | Mengulang proses instalasi dasar LAMP (`2.3`) atau hasil pengujian ringkas (`2.5`). |
| **2.5 Pengujian & Evaluasi** | **Ringkas dan langsung ke inti:** verifikasi pokok fungsi web/HTTP-HTTPS dan kontrol keamanan utama, ditambah evaluasi singkat sumber daya serta catatan kendala nyata seperlunya. | Rincian skenario pengujian yang terlalu panjang/berlapis atau mengulang langkah konfigurasi dari `2.3`–`2.4`. |
| **3.1 – 3.2 Penutup** | Sintesis jawaban atas Rumusan Masalah (`1.2`) berbasis temuan terverifikasi di BAB II, serta saran pengembangan yang berpijak pada keterbatasan nyata di `2.5`. | Mengulang paragraf latar belakang atau menyalin ulang daftar isi BAB II. |
| **Daftar Pustaka & Lampiran** | Daftar sumber tersitasi (APA 7th, sinkron `journal/bibliography.md`) dan bukti penunjang non-inti (konfigurasi lengkap tersanitasi, log uji penuh, tangkapan layar tambahan). | Sumber yang tidak disitasi di teks, atau data sensitif yang belum disanitasi. |
