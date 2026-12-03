# Ref-02: Laporan CBL Implementasi Web Server Apache pada VirtualBox Berbasis Debian (UBSI, 2025)

> **Catatan:** Dokumen ini adalah ringkasan terstruktur dari contoh *Laporan Case Base Learning* (CBL) kampus untuk analisis format dan pelajaran teknis. **Bukan sumber sitasi ilmiah dan dilarang disalin.**

---

## 1. Metadata Dokumen Asli

| Atribut | Keterangan |
| :--- | :--- |
| **Judul** | *Laporan Case Base Learning: Implementasi Web Server Menggunakan Apache pada VirtualBox Berbasis Debian* |
| **Jenis Tugas** | Laporan *Case Base Learning* (CBL) |
| **Dosen Pengampu** | Diah Wijayanti, M.Kom |
| **Penyusun** | 5 mahasiswa (Dzulfikar Fauzan A, Ebi Vandhoven G, Fajar Syauqi, Nayama Daffa, Noval Iftikhar) |
| **Program Studi / Kampus** | Program Studi Sistem Informasi, Fakultas Teknik dan Informatika, Universitas Bina Sarana Informatika |
| **Tahun** | 2025 |

---

## 2. Daftar Isi Asli (Format 2 Bab Ringkas)

- **BAB I INSTALASI DAN KONFIGURASI WEB SERVER** (`3`)
  - `1.1 Spesifikasi Server` (`3`)
  - `1.2 Langkah Instalasi` (`3`)
  - `1.3 Konfigurasi yang Dilakukan` (`17`)
- **BAB II PENUTUP** (`23`)
  - `2.1 Kesimpulan` (`23`)

*(Tidak memuat Kata Pengantar, Daftar Gambar, BAB Pendahuluan/Teori, subbab Keamanan, maupun Daftar Pustaka karena memakai format CBL praktikum.)*

---

## 3. Ringkasan Terstruktur Isi Laporan

### BAB I INSTALASI DAN KONFIGURASI WEB SERVER
- **1.1 Spesifikasi Server:**
  - Virtualisasi: Oracle VM VirtualBox 7.0
  - Guest OS: Debian Server 13.2.0 (*Trixie*, 64-bit, kernel `6.12.57+deb13-amd64`)
  - Host Machine: AMD Ryzen 3 3250U (2.60 GHz), RAM 8 GB, Storage 512 GB, 64-bit x64.
  - Alokasi VM (tampak di screenshot): 4096 MB RAM, 1 vCPU, Disk 10,85 GB, Adapter 1 NAT (`Intel PRO/1000 MT Desktop`).
- **1.2 Langkah Instalasi:**
  - Pengunduhan `debian-13.2.0-amd64-DVD-1.iso` (3,71 GB), pembuatan VM `debian1` di VirtualBox, instalasi berbasis teks (*Install*), konfigurasi bahasa/lokasi/keyboard, *hostname* & *domain name*, akun root & user, partisi disk (*Guided - use entire disk*, `/dev/sda`), pemilihan paket (*standard system utilities*), GRUB, hingga login TTY1.
- **1.3 Konfigurasi yang Dilakukan:**
  - `apt update` dan instalasi `apache2` (`2.4.65-2` pada screenshot).
  - Verifikasi layanan melalui `systemctl status apache2` (*active (running)*).
  - Uji sajian HTML statis: membuat `/var/www/html/perkenalan.html` dan mengakses `http://localhost:8080/perkenalan.html` (menandakan adanya *port forwarding* NAT host `8080` → guest `80`, meski pengaturannya tidak ditampilkan).
  - Pemindahan `index.html` menjadi `index2.html` sehingga browser menampilkan daftar direktori `Index of /` saat mengakses `http://localhost:8080`.
  - Integrasi PHP: membuat `info.php` (`phpinfo()`), memasang `php` dan `libapache2-mod-php` (`PHP 8.4.11`), lalu memverifikasi tampilan `phpinfo()` melalui `http://localhost:8080/info.php`.

### BAB II PENUTUP
- **2.1 Kesimpulan:** Merangkum keberhasilan instalasi Debian pada VirtualBox, layanan Apache2 untuk HTML statis, serta integrasi PHP (`libapache2-mod-php`) yang diverifikasi melalui `info.php`.

---

## 4. Catatan Audit Kualitas (Untuk Pembelajaran Proyek Ini)

| Aspek | Temuan pada Ref-02 | Implikasi bagi Proyek Kita |
| :--- | :--- | :--- |
| **Alur Praktis & Screenshot** | Runtut dari pengunduhan ISO, konfigurasi VM, instalasi OS, status layanan `systemd`, hingga hasil render aktual di browser (`localhost:8080`). | Pola pembuktian bertahap ini baik untuk direplikasi pada `evidence/` (ditambah bukti aturan *port forwarding* VirtualBox yang di Ref-02 terlewat). |
| **Batas Format CBL** | Langsung ke langkah instalasi tanpa `Pendahuluan`, `Landasan Teori`, `Perancangan`, `Keamanan`, `Evaluasi`, maupun `Daftar Pustaka`. | Format CBL 2 bab tidak cocok untuk struktur proyek 3 bab yang menuntut landasan ilmiah dan pengujian terstruktur. |
| **Celah Keamanan Nyata** | Menguji di root tanpa `sudo`, tidak memakai HTTPS/UFW/Fail2ban, membiarkan *directory listing* (`Index of /`) aktif, dan mengekspos `phpinfo()` + versi server (`Apache/2.4.65 (Debian)`) secara terbuka. | Menjadi **kontras positif** untuk BAB II (`2.4`) kita: jelaskan mengapa *directory indexing*, eksposur versi server (`ServerTokens`/`ServerSignature`), dan `phpinfo()` harus dimatikan/dibatasi. |
| **Kerapian Teknis** | Terdapat perintah tidak tepat di teks seperti menulis `Install apache2` (tanpa `apt`) dan typo minor (*sisrem*, *satndard*). | Seluruh perintah CLI di `2.3`–`2.4` wajib diverifikasi persis sesuai log terminal asli. |
