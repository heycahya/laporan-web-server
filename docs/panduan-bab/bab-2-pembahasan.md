# Panduan Penulisan BAB II — PEMBAHASAN (`bab-2-pembahasan.md`)

Panduan operasional ini mengatur penyusunan seluruh subbab dan sub-topik pada **BAB II PEMBAHASAN** sesuai struktur terkunci di `docs/02-struktur-laporan.md`. Kerjakan secara bertahap **satu subbab/sub-topik per siklus** mengikuti `.agent/workflows/chapter-writing.md`.

> **Pengingat:** Dokumen ini adalah panduan kerja, bukan draf isi laporan. Seluruh klaim implementasi, konfigurasi, pengujian, dan kendala wajib berstatus **`Terverifikasi`** (`EV-xxx`) sebelum ditulis sebagai fakta final.

---

## 2.1 Landasan Teori

- **Tujuan Umum Subbab:** Membangun fondasi konseptual dan ilmiah berbasis literatur *peer-reviewed* serta dokumentasi teknis resmi untuk seluruh komponen teknologi yang digunakan dalam proyek.
- **Batasan Anti-Tumpang Tindih Umum:** Fokus murni pada **konsep, prinsip kerja, dan arsitektur umum**. Dilarang menuliskan spesifikasi VM proyek (`1.5`), rancangan spesifik proyek (`2.2`), maupun perintah/konfigurasi aktual (`2.3`–`2.4`).
- **Kebutuhan Bukti Teknis:** Tidak memerlukan bukti `EV-xxx` dari server proyek; fokus pada bukti literatur (`REF-xxx`).
- **Kriteria Penyelesaian Umum `2.1`:** Seluruh 5 topik terbahas proporsional; seluruh gagasan sumber diparafrase berdasarkan pemahaman utuh dengan sitasi APA 7th terverifikasi di `journal/bibliography.md` & `journal/literature-review.md`; bebas definisi klise/generik; disetujui pengguna.

### Topik-Topik Wajib pada 2.1

1. **Sistem Operasi Linux dan Ubuntu Server**
   - *Materi:* Karakteristik kernel Linux untuk kebutuhan server (stabilitas, manajemen proses/izin berkas multi-user, manajemen paket, layanan `systemd`) serta posisi Ubuntu Server (rilis LTS) sebagai sistem operasi server.
   - *Referensi Relevan:* Klaster `K-01`.
2. **Virtualisasi dan VirtualBox**
   - *Materi:* Konsep virtualisasi perangkat keras, perbedaan *Type-1* dan *Type-2 hypervisor*, isolasi *host*–*guest*, serta konsep jaringan virtual (khususnya mode NAT dan *port forwarding*).
   - *Referensi Relevan:* Klaster `K-02`.
3. **Konsep Client-Server dan Web Server**
   - *Materi:* Model komunikasi *client-server*, siklus *request-response* protokol HTTP/HTTPS, peran *web server* dalam melayani konten statis dan dinamis, serta konsep *Virtual Host*.
   - *Referensi Relevan:* Klaster `K-03`.
4. **Apache, PHP, dan MariaDB**
   - *Materi:* Arsitektur modular Apache HTTP Server, peran PHP sebagai bahasa pemrograman sisi server (*server-side scripting*), peran MariaDB sebagai RDBMS, dan pola integrasi tumpukan LAMP.
   - *Referensi Relevan:* Klaster `K-03` dan `K-08`.
5. **Konsep Keamanan Server**
   - *Materi:* Prinsip keamanan informasi (CIA Triad, *least privilege*, *defense in depth*, *attack surface reduction*), konsep *hardening* sistem operasi, *firewall* berbasis host, *intrusion prevention*, enkripsi TLS/HTTPS, *security headers*, autentikasi, RBAC, pencegahan CSRF, *rate limiting*, dan *audit logging*.
   - *Referensi Relevan:* Klaster `K-04`, `K-05`, `K-06`, `K-07`, dan `K-08`.

---

## 2.2 Analisis dan Perancangan Sistem

- **Tujuan Umum Subbab:** Menjabarkan kebutuhan sistem, rancangan arsitektur menyeluruh, serta alur interaksi antarkomponen layanan sebelum tahap implementasi dijalankan.
- **Batasan Anti-Tumpang Tindih Umum:** Fokus pada **rancangan dan alasan desain** (*apa dan mengapa dirancang demikian*). Jangan mengulang teori umum (`2.1`), daftar spesifikasi mentah (`1.5`), atau perintah konfigurasi CLI (`2.3`–`2.4`).
- **Kriteria Penyelesaian Umum `2.2`:** Kebutuhan terpetakan jelas ke arsitektur; diagram arsitektur & alur kerja konsisten dengan data aktual proyek yang telah dikonfirmasi; disetujui pengguna.

### Topik-Topik Wajib pada 2.2

1. **Kebutuhan Sistem**
   - *Materi:* Kebutuhan fungsional (layanan web HTTP/HTTPS, aplikasi manajemen pengguna dengan autentikasi dan RBAC, akses administrasi jarak jauh) dan kebutuhan non-fungsional (keamanan berlapis, isolasi lingkungan virtual, keandalan layanan, keterlacakan audit).
   - *Data/Bukti Dibutuhkan:* Konfirmasi `CTX-12` dan `GAP-05` (daftar fitur & peran RBAC aktual aplikasi).
   - *Referensi Relevan:* Klaster `K-04`, `K-07`.
2. **Arsitektur Sistem**
   - *Materi:* Rancangan arsitektur menyeluruh mulai dari klien/host → NAT & *port forwarding* VirtualBox → Guest Ubuntu Server (UFW, Fail2ban, OpenSSH) → Apache2 + PHP → MariaDB, beserta pemetaan lapisan keamanan (*defense in depth*).
   - *Data/Bukti Dibutuhkan:* Verifikasi `CTX-10`, `CTX-11`, `GAP-04` (rincian port forwarding & topologi), dan `GAP-05`.
   - *Referensi Relevan:* Klaster `K-02`, `K-03`, `K-04`.
3. **Alur Kerja dan Komponen Layanan**
   - *Materi:* Alur pemrosesan permintaan pengguna (akses domain `webserver-project.test` → redirect/enkripsi HTTPS → pemeriksaan firewall/Apache → eksekusi PHP & validasi autentikasi/RBAC/CSRF/rate limit → kueri MariaDB → pencatatan audit log → respons ke klien) serta alur administrasi via OpenSSH.
   - *Data/Bukti Dibutuhkan:* Konfirmasi alur aktual dari `GAP-04`, `GAP-05`, dan keterkaitan `SEC-01` s.d. `SEC-12`.
   - *Referensi Relevan:* Klaster `K-03`, `K-07`.

---

## 2.3 Implementasi Web Server

- **Tujuan Umum Subbab:** Mendokumentasikan realisasi teknis pembangunan fondasi web server dan deployment aplikasi pada lingkungan Ubuntu Server virtual.
- **Batasan Anti-Tumpang Tindih Umum:** Fokus pada **langkah dan hasil implementasi layanan dasar** hingga aplikasi berjalan. Pengamanan lanjutan (SSH hardening, UFW, Fail2ban, HTTPS/headers, hardening PHP/DB/aplikasi) cukup dirujuk ke `2.4` tanpa dibahas dua kali.
- **Kriteria Penyelesaian Umum `2.3`:** Setiap langkah teknis dan cuplikan konfigurasi tertaut bukti `EV-xxx` berstatus `Terverifikasi`; bebas kredensial; disetujui pengguna.

### Topik-Topik Wajib pada 2.3

1. **Persiapan Ubuntu Server**
   - *Materi:* Penyiapan VM Ubuntu Server di VirtualBox, pembaruan sistem/paket dasar, pengaturan jaringan NAT + *port forwarding*, konfigurasi dasar hostname/domain lokal (`webserver-project.test`), dan verifikasi konektivitas dasar.
   - *Data/Bukti Dibutuhkan:* Verifikasi `CTX-02`, `CTX-03`, `CTX-10`, `CTX-11` (`EV-xxx`: info OS, status jaringan, pemetaan host).
   - *Referensi Relevan:* Dokumentasi resmi Ubuntu Server & VirtualBox (`K-01`, `K-02`).
2. **Instalasi dan Konfigurasi Apache**
   - *Materi:* Instalasi Apache2, pengaktifan modul relevan, struktur *VirtualHost* untuk `webserver-project.test`, pengaturan *DocumentRoot* dan hak akses direktori web, serta verifikasi status layanan `apache2`.
   - *Data/Bukti Dibutuhkan:* Verifikasi `CTX-04`, `CTX-11` (`EV-xxx`: versi Apache, konfigurasi VirtualHost tersanitasi, status layanan).
   - *Referensi Relevan:* Dokumentasi resmi Apache HTTP Server (`K-03`).
3. **Integrasi PHP dan MariaDB**
   - *Materi:* Instalasi PHP dan ekstensi yang diperlukan, cara integrasi PHP dengan Apache (`mod_php` atau `PHP-FPM` sesuai fakta), instalasi dan inisialisasi layanan MariaDB, serta pembuatan skema/basis data aplikasi.
   - *Data/Bukti Dibutuhkan:* Verifikasi `CTX-05`, `CTX-06`, `GAP-05` (`EV-xxx`: versi PHP & ekstensi, versi & status MariaDB, bukti integrasi tersanitasi tanpa kredensial).
   - *Referensi Relevan:* Dokumentasi resmi PHP & MariaDB (`K-03`, `K-08`).
4. **Deployment Aplikasi Web**
   - *Materi:* Penempatan berkas aplikasi *user management* pada direktori web server, konfigurasi koneksi aplikasi ke database (tersanitasi), verifikasi kepemilikan/izin berkas, dan pembuktian awal bahwa aplikasi dapat diakses melalui `webserver-project.test`.
   - *Data/Bukti Dibutuhkan:* Verifikasi `CTX-12`, `GAP-05` (`EV-xxx`: struktur direktori tersanitasi, tangkapan layar aplikasi berjalan).
   - *Referensi Relevan:* Klaster `K-03`.

---

## 2.4 Implementasi Keamanan Server

- **Tujuan Umum Subbab:** Mendokumentasikan penerapan pengamanan berlapis (*hardening*) pada sistem operasi, akses jarak jauh, jaringan, protokol HTTP/HTTPS, aplikasi, dan basis data, lengkap dengan rasional keamanan setiap konfigurasi.
- **Batasan Anti-Tumpang Tindih Umum:** Fokus pada **konfigurasi pengamanan yang diterapkan dan alasan teknisnya**. Jangan mengulang instalasi dasar LAMP (`2.3`), dan tempatkan bukti uji serangan/suite pengujian menyeluruh di `2.5` (di `2.4` cukup verifikasi status konfigurasi aktif).
- **Kriteria Penyelesaian Umum `2.4`:** Seluruh kontrol keamanan yang dibahas berstatus `Terverifikasi` (`EV-xxx`), cuplikan konfigurasi bersih dari data sensitif (`[REDACTED]`), dan setiap mekanisme dikaitkan dengan risiko yang dimitigasi; disetujui pengguna.

### Topik-Topik Wajib pada 2.4

1. **Pengamanan Akun dan Hak Akses**
   - *Materi:* Pengelolaan akun non-root, prinsip *least privilege* pada `sudo`, izin berkas/direktori sistem dan aplikasi web, serta pembatasan akses akun sistem.
   - *Data/Bukti Dibutuhkan:* **`GAP-06` (`Perlu konfirmasi`)** — bukti konfigurasi grup/hak akses/izin berkas tersanitasi (`EV-xxx`).
   - *Referensi Relevan:* Klaster `K-04`.
2. **Pengamanan SSH**
   - *Materi:* Parameter *hardening* OpenSSH aktual (misalnya pembatasan login root, metode autentikasi, batas percobaan, port/akses sesuai bukti aktual).
   - *Data/Bukti Dibutuhkan:* Verifikasi `CTX-09` dan `SEC-03` (`EV-xxx`: cuplikan `sshd_config` / `sshd -T` tersanitasi).
   - *Referensi Relevan:* Klaster `K-05`.
3. **Konfigurasi UFW**
   - *Materi:* Kebijakan bawaan (*default policy* incoming/outgoing) dan daftar aturan port yang diizinkan secara spesifik sesuai kebutuhan layanan web dan administrasi.
   - *Data/Bukti Dibutuhkan:* Verifikasi `CTX-07` dan `SEC-04` (`EV-xxx`: output `ufw status verbose`).
   - *Referensi Relevan:* Klaster `K-05`.
4. **Implementasi Fail2ban**
   - *Materi:* Konfigurasi *jail* aktif (SSH dan/atau layanan web sesuai bukti aktual), parameter ambang batas (`maxretry`, `findtime`, `bantime`), dan mekanisme pemblokiran otomatis terhadap upaya *brute force*.
   - *Data/Bukti Dibutuhkan:* Verifikasi `CTX-08` dan `SEC-05` (`EV-xxx`: cuplikan `jail.local` tersanitasi & output `fail2ban-client status`).
   - *Referensi Relevan:* Klaster `K-05`.
5. **Pengamanan HTTPS dan Security Headers**
   - *Materi:* Konfigurasi SSL/TLS pada VirtualHost Apache (termasuk jenis sertifikat yang dipakai pada lingkungan lokal dan pengalihan HTTP ke HTTPS) serta penerapan *HTTP Security Headers* (seperti HSTS, CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`, dsb. — hanya mencantumkan header yang benar-benar terbukti aktif).
   - *Data/Bukti Dibutuhkan:* Verifikasi `SEC-01` dan `SEC-02` (`EV-xxx`: konfigurasi VirtualHost SSL tersanitasi & output `curl -I`).
   - *Referensi Relevan:* Klaster `K-06`.
6. **Pengamanan Aplikasi dan Database**
   - *Materi:*
     - *Database:* Pembatasan hak akses user MariaDB (*least privilege*, isolasi akun aplikasi dari akun administratif) (`SEC-06`).
     - *PHP Hardening:* Direktif keamanan `php.ini` aktual (`SEC-07`).
     - *Keamanan Aplikasi:* *Session security* (`SEC-08`), *CSRF protection* (`SEC-09`), RBAC (`SEC-10`), *rate limiting* (`SEC-11`), dan *audit logging* (`SEC-12`).
   - *Data/Bukti Dibutuhkan:* Verifikasi `SEC-06` s.d. `SEC-12` (`EV-xxx`, seluruhnya tersanitasi tanpa kredensial/token/cookie).
   - *Referensi Relevan:* Klaster `K-07` dan `K-08`.

---

## 2.5 Pengujian dan Evaluasi

- **Tujuan Umum Subbab:** Membuktikan secara **ringkas, objektif, dan langsung ke inti** bahwa layanan web server, fungsi utama aplikasi, dan kontrol keamanan pokok berjalan sesuai rancangan, disertai evaluasi singkat sistem serta catatan kendala nyata seperlunya.
- **Prinsip Keringkasan:** **Bagian pengujian dibuat ringkas dan tidak perlu terlalu banyak skenario.** Cukup sajikan pengujian inti yang benar-benar mewakili fungsi layanan (akses HTTP/HTTPS dan fitur pokok aplikasi) serta kontrol keamanan utama dalam tabel ringkas yang padat; detail log panjang bila ada dapat ditaruh di Lampiran.
- **Batasan Anti-Tumpang Tindih Umum:** Fokus pada **ringkasan hasil pengujian inti, evaluasi singkat, dan penanganan kendala nyata**. Jangan mengulang penjelasan konfigurasi dari `2.3`–`2.4`.
- **Kriteria Penyelesaian Umum `2.5`:** Tidak ada angka pengujian, metrik performa, maupun cerita kendala yang dikarang; seluruh klaim hasil uji tertaut bukti `EV-xxx` berstatus `Terverifikasi`; disetujui pengguna.

### Topik-Topik Wajib pada 2.5

1. **Pengujian Fungsional dan Keamanan**
   - *Materi:* Ringkasan pengujian pokok yang mencakup verifikasi akses HTTP/HTTPS (pengalihan & respons header dasar), fungsi utama aplikasi manajemen pengguna, serta efektivitas kontrol keamanan inti (misalnya pembatasan akses RBAC, firewall/UFW, atau proteksi login) secara padat dalam satu tabel ringkas dan penjelasan singkat.
   - *Data/Bukti Dibutuhkan:* Bukti hasil uji aktual yang telah diverifikasi (`TST-01`, `TST-02`) berupa log/tangkapan layar tersanitasi (`EV-xxx`).
   - *Referensi Relevan:* Klaster `K-06`, `K-07`, `K-09` (seperlunya).
2. **Evaluasi dan Troubleshooting**
   - *Materi:* Evaluasi singkat kondisi sumber daya/ketersediaan layanan VM berdasarkan pemeriksaan aktual (`GAP-07`) serta dokumentasi ringkas kendala teknis nyata (misalnya 1–3 kendala aktual yang benar-benar terjadi beserta akar masalah dan solusinya, `GAP-08`).
   - *Data/Bukti Dibutuhkan:* **`GAP-07` & `GAP-08` (`Perlu konfirmasi`)** — bukti pemeriksaan singkat kondisi server dan catatan kendala nyata yang dikonfirmasi pengguna (`EV-xxx`). **Dilarang mengarang angka metrik maupun kendala fiktif.**
   - *Referensi Relevan:* Tidak wajib.
