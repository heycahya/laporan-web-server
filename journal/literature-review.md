# Ulasan Literatur Ilmiah (`literature-review.md`)

Dokumen ini menyimpan catatan ulasan terstruktur untuk setiap artikel jurnal dan sumber primer yang terdaftar pada `journal/bibliography.md`.

---

## Ketentuan Pengisian

1. Setiap sumber yang akan disitasi pada laporan **wajib** memiliki entri ulasan lengkap di dokumen ini sebelum digunakan dalam draf.
2. Gunakan format baku dari `.agent/templates/source-review-template.md`.
3. Setiap ulasan wajib memuat:
   - Identitas & hasil verifikasi metadata (penulis, tahun, judul, jurnal, volume, nomor, halaman, DOI, URL, dan status *peer-reviewed*).
   - Ringkasan substansi dan masalah yang diangkat.
   - Metodologi penelitian.
   - Temuan utama yang faktual.
   - Relevansi langsung terhadap subbab tertentu pada `docs/02-struktur-laporan.md`.
   - Keterbatasan penelitian.
4. Parafrase pada draf laporan disusun berdasarkan pemahaman dari ulasan ini, bukan dengan menyalin teks mentah.

---

## Indeks Ulasan Literatur per Klaster

| Klaster (`search-strategy.md`) | Daftar ID Referensi (`REF-xxx`) | Status Kelengkapan |
| :--- | :--- | :---: |
| **K-01** Sistem Operasi Linux & Ubuntu Server | `REF-001`, `REF-002` | Selesai (Terverifikasi) |
| **K-02** Virtualisasi & VirtualBox | `REF-002`, `REF-001` | Selesai (Terverifikasi) |
| **K-03** Client-Server, Web Server & Apache | `REF-003`, `REF-004` | Selesai (Terverifikasi) |
| **K-04** Keamanan Linux & Hardening Server | `REF-001` | Selesai (Terverifikasi) |
| **K-05** Pengamanan SSH, UFW, dan Fail2ban | `REF-001` | Selesai (Terverifikasi) |
| **K-06** HTTPS/TLS & Security Headers | `REF-003` | Selesai (Terverifikasi) |
| **K-07** Keamanan Aplikasi Web (RBAC, Session, CSRF, Rate Limiting, Audit) | `REF-004`, `REF-003`, `REF-001` | Selesai (Terverifikasi) |
| **K-08** Keamanan Database (MariaDB / SQL) | `REF-004` | Selesai (Terverifikasi) |
| **K-09** Pengujian, Monitoring & Evaluasi Performa | `REF-001`, `REF-002`, `REF-003`, `REF-004` | Selesai (Terverifikasi) |

---

## Catatan Ulasan Sumber

## [REF-001] Hartanto et al. (2026) — Hardening Berlapis Ubuntu Server di Lingkungan Virtual

### 1. Identitas & Verifikasi Metadata

| Atribut | Nilai |
| :--- | :--- |
| **ID Referensi** | `REF-001` |
| **Penulis** | Agus Hartanto; Lenny Margaretta Huizen; April Firman Daru; Surono |
| **Tahun Terbit** | `2026` (Januari 2026; *Received* 15 Jan 2026, *Revised* 20 Jan 2026, *Accepted* 22 Jan 2026) |
| **Judul Artikel / Dokumen** | Penerapan Hardening Server Linux untuk Meningkatkan Keamanan Sistem Messaging IoT |
| **Nama Jurnal / Prosiding / Penerbit** | *Jurnal Transformatika* (Universitas Semarang; P-ISSN: 1693-3656, E-ISSN: 2460-6731) |
| **Volume / Nomor / Halaman** | Vol. 23, No. 2, hlm. 220–237 *(header resmi & Crossref: 220–237; halaman naskah PDF: 220–234)* |
| **DOI** | https://doi.org/10.26623/transformatika.v23i2.13776 |
| **URL Resmi** | https://journals.usm.ac.id/index.php/transformatika/article/view/13776 |
| **Tanggal Pencarian / Akses** | `2026-12-02` |
| **Status Peer-Reviewed** | `Terverifikasi Peer-Reviewed` (Terakreditasi SINTA 3, riwayat *peer-review* tercantum pada naskah, Lisensi CC BY 4.0) |
| **Status Metadata** | `Terverifikasi` |
| **File PDF (Legal)** | `journal/pdf/REF-001_Hartanto_2026.pdf` |
| **File Metadata Mendeley** | `journal/metadata/REF-001_Hartanto_2026.bib` |

### 2. Sitasi APA 7th Edition

- **Sitasi dalam teks:** `(Hartanto et al., 2026)` atau `Hartanto et al. (2026)`
- **Entri Daftar Pustaka:**
  > Hartanto, A., Huizen, L. M., Daru, A. F., & Surono. (2026). Penerapan hardening server Linux untuk meningkatkan keamanan sistem messaging IoT. *Jurnal Transformatika*, *23*(2), 220–237. https://doi.org/10.26623/transformatika.v23i2.13776

### 3. Ringkasan Substansi

- **Latar Belakang & Masalah:** Server berbasis Linux sering dijalankan menggunakan konfigurasi bawaan (*default*) yang membiarkan berbagai port layanan terbuka, mengizinkan login `root` secara langsung, serta tidak memiliki pembatasan percobaan autentikasi maupun pemantauan aktif, sehingga rentan terhadap pemindaian port (*port scanning*), *brute force* pada protokol SSH, dan eskalasi hak akses.
- **Metodologi:** Penelitian eksperimental pra/pasca-*hardening* pada **Ubuntu Server 22.04 LTS** di dalam mesin virtual (**VirtualBox/VMware**, minimal 2 vCPU, RAM 2 GB, penyimpanan 40 GB) dengan metode *limited penetration testing* dari mesin penyerang terpisah di jaringan lokal tertutup. Tahapan *hardening* mencakup: (1) pembaruan paket sistem (`apt update && apt upgrade`), (2) manajemen akun non-root berprinsip *least privilege* melalui `sudo`, (3) penguatan `sshd_config` (`Port 2222`, `PermitRootLogin no`, `PasswordAuthentication no`, `PubkeyAuthentication yes`, `AllowUsers`), (4) kebijakan *default deny incoming* pada **UFW** beserta aturan *rate limit*, (5) konfigurasi *jail* **Fail2ban** (`maxretry = 3`, `bantime = 3600`, `findtime = 600`), pengamanan autentikasi/ACL layanan aplikasi, serta (6) pemantauan `/var/log/auth.log` dan log Fail2ban.
- **Temuan Utama:** Pemindaian TCP SYN menggunakan Nmap menunjukkan jumlah port terbuka berkurang 75% (dari 4 port layanan *default* menjadi 1 port terkelola). Simulasi serangan *brute force* SSH menggunakan THC-Hydra yang sebelumnya berjalan tanpa batas berhasil dihentikan otomatis setelah maksimal 3 percobaan gagal dengan pemblokiran IP selama 3.600 detik. Pengukuran *round-trip time* (RTT) koneksi SSH selama serangan meningkat dari rata-rata 42 ms menjadi 68 ms (+26 ms) akibat inspeksi *firewall*, pencatatan log, dan pemantauan Fail2ban, namun tetap di bawah ambang 100 ms sehingga mencerminkan *trade-off* keamanan dan kinerja yang seimbang.
- **Keterbatasan Penelitian:** Pengujian dibatasi pada simulasi serangan jaringan dasar di laboratorium virtual tertutup (tanpa mencakup eksploitasi level kernel, kerentanan *zero-day*, serangan DoS skala besar, maupun profil penggunaan CPU/RAM/disk secara rinci pada beban produksi tinggi), dan objek layanan utamanya adalah *broker* MQTT, bukan tumpukan aplikasi web HTTP/HTTPS.

### 4. Relevansi terhadap Laporan Proyek

- **Subbab Target:** `1.1 Latar Belakang Masalah`, `2.1 Landasan Teori` (*Sistem Operasi Linux dan Ubuntu Server*; *Konsep Keamanan Server*), `2.2 Analisis dan Perancangan Sistem`, `2.4 Implementasi Keamanan Server` (*Pengamanan Akun dan Hak Akses*, *Pengamanan SSH*, *Konfigurasi UFW*, *Implementasi Fail2ban*), dan `2.5 Pengujian dan Evaluasi`.
- **Rencana Pemanfaatan (Parafrase):** Digunakan untuk membangun argumen urgensi *hardening* konfigurasi *default* Ubuntu Server di lingkungan virtual (`1.1`), menjelaskan prinsip *least privilege*, *attack surface reduction*, pertahanan berlapis pada SSH, UFW, dan Fail2ban (`2.1` & `2.4`), serta membahas konsep *trade-off* antara penambahan lapisan inspeksi keamanan dan waktu respons layanan (`2.5`).

---

## [REF-002] Tarasiuk et al. (2024) — Evaluasi Kinerja Hypervisor Tipe-2 VirtualBox dan Lingkungan Virtual

### 1. Identitas & Verifikasi Metadata

| Atribut | Nilai |
| :--- | :--- |
| **ID Referensi** | `REF-002` |
| **Penulis** | Sebastian Tarasiuk; Damian Traczuk; Kacper Szczepaniuk; Patryk Stoń; Jakub Smołka |
| **Tahun Terbit** | `2024` (September 2024; *Received* 17 May 2024, *Accepted* 10 June 2024) |
| **Judul Artikel / Dokumen** | Performance evaluation of designated containerization and virtualization solutions using a synthetic benchmark |
| **Nama Jurnal / Prosiding / Penerbit** | *Journal of Computer Sciences Institute* (Lublin University of Technology / Politechnika Lubelska; E-ISSN: 2544-0764) |
| **Volume / Nomor / Halaman** | Vol. 32, hlm. 157–162 *(jurnal menggunakan penomoran volume berkelanjutan tanpa nomor issue)* |
| **DOI** | https://doi.org/10.35784/jcsi.6231 |
| **URL Resmi** | https://ph.pollub.pl/index.php/jcsi/article/view/6231 |
| **Tanggal Pencarian / Akses** | `2026-12-02` |
| **Status Peer-Reviewed** | `Terverifikasi Peer-Reviewed` (Terindeks DOAJ, riwayat *peer-review* tercantum pada naskah, Lisensi CC BY 4.0 Int.) |
| **Status Metadata** | `Terverifikasi` |
| **File PDF (Legal)** | `journal/pdf/REF-002_Tarasiuk_2024.pdf` |
| **File Metadata Mendeley** | `journal/metadata/REF-002_Tarasiuk_2024.bib` |

### 2. Sitasi APA 7th Edition

- **Sitasi dalam teks:** `(Tarasiuk et al., 2024)` atau `Tarasiuk et al. (2024)`
- **Entri Daftar Pustaka:**
  > Tarasiuk, S., Traczuk, D., Szczepaniuk, K., Stoń, P., & Smołka, J. (2024). Performance evaluation of designated containerization and virtualization solutions using a synthetic benchmark. *Journal of Computer Sciences Institute*, *32*, 157–162. https://doi.org/10.35784/jcsi.6231

### 3. Ringkasan Substansi

- **Latar Belakang & Masalah:** Pemilihan teknologi isolasi layanan menuntut pemahaman atas perbedaan arsitektural antara virtualisasi berbasis *Type-2 hypervisor* (yang menyediakan spesifikasi perangkat keras virtual dan kernel sistem operasi *guest* tersendiri di atas OS *host*) dengan kontainerisasi dan *microVM* yang berbagi sumber daya secara lebih ringan namun memiliki karakteristik isolasi berbeda.
- **Metodologi:** Eksperimen komparatif menggunakan tolok ukur sintetis **SysBench** (diulang 10 kali per skenario) pada satu *workstation* identik ber-OS *host* dan *guest* **Ubuntu 22.04.4 LTS**. Setiap mesin virtual dialokasikan 2 *virtual cores*, RAM 8.192 MB, dan penyimpanan 25 GB. Objek yang dibandingkan meliputi tiga *Type-2 hypervisor* (**Oracle VirtualBox**, VMware Workstation Pro, QEMU), tiga platform kontainer (Docker, Podman, LXD), dan dua *microVM* (Firecracker, QEMU microVM) pada aspek efisiensi CPU, throughput RAM, dan baca/tulis disk.
- **Temuan Utama:** Pada uji CPU, VirtualBox mencatat 534,18 *events/s*—sedikit melampaui Docker (533,47 *events/s*) dan VMware (528,69 *events/s*), dengan selisih rata-rata *hypervisor* hanya sekitar 2% di bawah kontainer. Sebaliknya, pada uji throughput memori RAM, VirtualBox mencatat *overhead* tertinggi (4.812,81 MiB/s dibandingkan VMware 7.083,28 MiB/s dan kontainer 6.579–7.301 MiB/s). Pada operasi I/O disk, VirtualBox menghasilkan kecepatan baca 203,81 MiB/s dan tulis 135,64 MiB/s yang berada jauh di atas kontainer pada skenario pengujian yang dijalankan, sembari menyediakan sistem operasi dan spesifikasi perangkat keras virtual tersendiri bagi *guest*.
- **Keterbatasan Penelitian:** Pengujian hanya menggunakan beban sintetis (`SysBench`) pada satu konfigurasi perangkat keras (host 24 GB RAM, guest `Ubuntu 22.04.4 LTS` tanpa spesifikasi edisi *Ubuntu Server*) dan belum mengukur *overhead* translasi jaringan virtual (seperti NAT/*port forwarding*) maupun beban aplikasi *web server*/*database* konkuren secara langsung.

### 4. Relevansi terhadap Laporan Proyek

- **Subbab Target:** `1.1 Latar Belakang Masalah`, `1.5.3 Gambaran Lingkungan Implementasi`, `2.1 Landasan Teori` (*Virtualisasi dan VirtualBox*), `2.2 Analisis dan Perancangan Sistem`, dan `2.5 Pengujian dan Evaluasi` (*Monitoring dan Evaluasi Performa*).
- **Rencana Pemanfaatan (Parafrase):** Menjadi rujukan ilmiah utama untuk menjelaskan karakteristik arsitektur *Type-2 hypervisor* pada VirtualBox (perangkat keras virtual dan sistem operasi *guest* tersendiri dibanding kontainer; **hindari klaim isolasi mutlak/penuh dan jangan menyitasi untuk layanan jaringan/Ubuntu Server**) di `2.1` dan `2.2`, serta memberikan landasan teoretis mengenai karakteristik *overhead* CPU, memori RAM (khususnya VirtualBox), dan I/O disk mesin virtual saat menganalisis pemantauan sumber daya VM pada `2.5`.

---

## [REF-003] Triyason (2026) — Kerangka Evaluasi Keamanan HTTPS/TLS, Security Headers (HSTS & CSP), dan Cookie Sesi

### 1. Identitas & Verifikasi Metadata

| Atribut | Nilai |
| :--- | :--- |
| **ID Referensi** | `REF-003` |
| **Penulis** | Tuul Triyason |
| **Tahun Terbit** | `2026` (Juli 2026; *Received* April 17, 2026, *Revised* June 10, 2026, *Accepted* July 6, 2026, *Published* July 18, 2026) |
| **Judul Artikel / Dokumen** | THAISE: A Web Security Assessment Framework and Empirical Study of 126 Thai Higher Education Institutions |
| **Nama Jurnal / Prosiding / Penerbit** | *ECTI Transactions on Computer and Information Technology* (ECTI Association, Thailand; ISSN: 2286-9131) |
| **Volume / Nomor / Halaman** | Vol. 20, No. 3, hlm. 539–549 |
| **DOI** | https://doi.org/10.37936/ecti-cit.2026203.267289 |
| **URL Resmi** | https://ph01.tci-thaijo.org/index.php/ecticit/article/view/267289 |
| **Tanggal Pencarian / Akses** | `2026-12-02` |
| **Status Peer-Reviewed** | `Terverifikasi Peer-Reviewed` (Terindeks DOAJ & Scopus Q3, riwayat *peer-review* tercantum pada naskah, Lisensi CC BY-NC-ND 4.0) |
| **Status Metadata** | `Terverifikasi` |
| **File PDF (Legal)** | `journal/pdf/REF-003_Triyason_2026.pdf` |
| **File Metadata Mendeley** | `journal/metadata/REF-003_Triyason_2026.bib` |

### 2. Sitasi APA 7th Edition

- **Sitasi dalam teks:** `(Triyason, 2026)` atau `Triyason (2026)`
- **Entri Daftar Pustaka:**
  > Triyason, T. (2026). THAISE: A web security assessment framework and empirical study of 126 Thai higher education institutions. *ECTI Transactions on Computer and Information Technology*, *20*(3), 539–549. https://doi.org/10.37936/ecti-cit.2026203.267289

### 3. Ringkasan Substansi

- **Latar Belakang & Masalah:** Keberhasilan mengaktifkan koneksi HTTPS dasar sering menimbulkan rasa aman semu (*false sense of security*) apabila lapisan respons HTTP dan manajemen sesi dibiarkan tanpa konfigurasi pengamanan eksplisit, sehingga aplikasi web tetap rentan terhadap *protocol downgrade*, *Cross-Site Scripting* (XSS), *clickjacking*, *MIME-sniffing*, dan pembajakan *cookie* sesi.
- **Metodologi:** Merancang kerangka penilaian otomatis berbasis standar RFC 8996, RFC 5280, NIST SP 800-44v2, dan OWASP (*THAISE*) yang menginspeksi tujuh dimensi keamanan web: (1) kepatuhan versi protokol TLS 1.2/1.3, (2) validasi rantai sertifikat X.509 (membedakan sertifikat *trusted CA* vs *self-signed*), (3) masa berlaku sertifikat, (4) *HTTP Strict Transport Security* (HSTS, termasuk direktif `max-age`), (5) *Content Security Policy* (CSP dalam mode *enforcement* vs *report-only*, serta kaitannya dengan mitigasi *clickjacking* melalui `frame-ancestors` / `X-Frame-Options`), (6) `X-Content-Type-Options: nosniff`, dan (7) atribut keamanan *cookie* sesi (`Secure` dan `HttpOnly`). Kerangka divalidasi silang dengan SecurityHeaders.com dan Qualys SSL Labs pada 126 situs institusi pendidikan tinggi.
- **Temuan Utama:** Meskipun 100% server yang diuji telah mendukung versi TLS minimal yang dapat diterima (0% kegagalan versi TLS), tingkat kegagalan konfigurasi pada lapisan aplikasi/header sangat tinggi: 92,1% gagal menerapkan CSP, 75,4% absen HSTS, 74,6% absen `X-Content-Type-Options`, dan 40,5% tidak mengamankan atribut `Secure`/`HttpOnly` pada *cookie*. Analisis regresi membuktikan bahwa postur keamanan web tidak berkorelasi signifikan dengan besarnya anggaran atau ukuran institusi, melainkan ditentukan oleh praktik konfigurasi keamanan yang disengaja dan terstandar (*deliberate configuration practices*).
- **Keterbatasan Penelitian:** Pemeriksaan dilakukan secara pasif pada satu titik waktu (*snapshot*) terhadap halaman utama (*homepage*) tanpa negosiasi aktif *cipher suite* TLS dan belum menguji sub-halaman terautentikasi secara mendalam.

### 4. Relevansi terhadap Laporan Proyek

- **Subbab Target:** `1.1 Latar Belakang Masalah`, `2.1 Landasan Teori` (*Konsep Client-Server dan Web Server*; *Konsep Keamanan Server*), `2.4 Implementasi Keamanan Server` (*Pengamanan HTTPS dan Security Headers*; *Pengamanan Aplikasi — Session Cookie*), dan `2.5 Pengujian dan Evaluasi` (*Pengujian HTTP/HTTPS dan End-to-End*).
- **Rencana Pemanfaatan (Parafrase):** Mendukung argumen bahwa aktivasi TLS pada *web server* wajib dipadukan dengan konfigurasi *HTTP Security Headers* (HSTS, CSP, `X-Content-Type-Options`, `X-Frame-Options`) dan atribut *cookie* sesi (`Secure`, `HttpOnly`), menjelaskan perbedaan teknis sertifikat *self-signed* pada lingkungan lokal vs CA publik (rubrik Tabel 3 artikel), serta melandasi metode verifikasi respons header HTTP/HTTPS pada `2.5`.

---

## [REF-004] Romadhan & Mansur (2026) — Arsitektur Aplikasi Web PHP/MySQL dan Kontrol Akses Berbasis Peran (RBAC)

### 1. Identitas & Verifikasi Metadata

| Atribut | Nilai |
| :--- | :--- |
| **ID Referensi** | `REF-004` |
| **Penulis** | Hidayatur Romadhan; Mansur |
| **Tahun Terbit** | `2026` (Februari 2026; *received* 8 Dec 2025, *revised* 21 Dec 2025, *accepted* 23 Dec 2025) |
| **Judul Artikel / Dokumen** | Sistem Informasi Pembayaran Pendidikan berbasis Web menggunakan Keamanan Role-based Access Control *(Judul paralel Inggris pada PDF & Crossref: Web-based Educational Payment Information System Using Role-based Access Control Security)* |
| **Nama Jurnal / Prosiding / Penerbit** | *Sistemasi: Jurnal Sistem Informasi* (Universitas Islam Indragiri; P-ISSN: 2302-8149, E-ISSN: 2540-9719) |
| **Volume / Nomor / Halaman** | Vol. 15, No. 2, hlm. 614–627 *(diverifikasi langsung dari halaman naskah PDF 614–627)* |
| **DOI** | https://doi.org/10.32520/stmsi.v15i2.5920 |
| **URL Resmi** | https://sistemasi.ftik.unisi.ac.id/index.php/stmsi/article/view/5920 |
| **Tanggal Pencarian / Akses** | `2026-12-02` |
| **Status Peer-Reviewed** | `Terverifikasi Peer-Reviewed` (Terindeks DOAJ & SINTA 3, riwayat *peer-review* tercantum pada naskah, Lisensi CC BY-SA) |
| **Status Metadata** | `Terverifikasi` |
| **File PDF (Legal)** | `journal/pdf/REF-004_Romadhan_2026.pdf` |
| **File Metadata Mendeley** | `journal/metadata/REF-004_Romadhan_2026.bib` |

### 2. Sitasi APA 7th Edition

- **Sitasi dalam teks:** `(Romadhan & Mansur, 2026)` atau `Romadhan dan Mansur (2026)`
- **Entri Daftar Pustaka:**
  > Romadhan, H., & Mansur. (2026). Sistem informasi pembayaran pendidikan berbasis web menggunakan keamanan role-based access control. *Sistemasi: Jurnal Sistem Informasi*, *15*(2), 614–627. https://doi.org/10.32520/stmsi.v15i2.5920

### 3. Ringkasan Substansi

- **Latar Belakang & Masalah:** Aplikasi berbasis web yang mengelola data pengguna dan transaksi multi-aktor rentan terhadap manipulasi data, tumpang tindih kewenangan, dan akses tidak sah apabila hanya mengandalkan autentikasi login dasar tanpa pemisahan otorisasi berbasis peran pada sisi server.
- **Metodologi:** Pengembangan sistem berbasis tahapan terstruktur (*analisis kebutuhan, desain sistem, implementasi, pengujian, dan pemeliharaan*) dengan arsitektur berlapis (*client layer* via HTTPS → *web server layer* berbasis PHP → *RBAC middleware layer* untuk pemeriksaan autentikasi, validasi peran, dan izin → *controller & business logic* → *database layer* MySQL yang menyimpan relasi `Users & Roles`). Pengujian dilakukan melalui 20 skenario *Black-Box Testing* yang mencakup login valid/invalid, manajemen pengguna/role/permission, validasi input kosong, pengakhiran sesi (*logout*), serta percobaan akses lintas peran (*forbidden access*).
- **Temuan Utama:** Penempatan validasi RBAC pada lapisan *middleware* di sisi server (bukan sekadar penyembunyian menu antarmuka) terbukti efektif memblokir permintaan akses lintas peran (*HTTP forbidden*) sebelum mencapai logika bisnis dan basis data relasional, sekaligus memudahkan pengelolaan izin dinamis serta keterlacakan riwayat aktivitas antarperan.
- **Keterbatasan Penelitian:** Pengujian masih terfokus pada fungsionalitas dan pembatasan akses (*Black-Box*), belum mencakup pengujian beban/performa kuantitatif pada trafik tinggi, dan penulis secara eksplisit mencatat perlunya penambahan mekanisme *audit log* terdedikasi untuk deteksi anomali keamanan pada pengembangan berikutnya.

### 4. Relevansi terhadap Laporan Proyek

- **Subbab Target:** `1.1 Latar Belakang Masalah`, `1.4 Metode`, `2.1 Landasan Teori` (*Konsep Client-Server dan Web Server* — khusus arsitektur berlapis aplikasi; *Apache, PHP, dan MariaDB* — khusus pemisahan lapisan aplikasi PHP/Laravel dan basis data relasional MySQL; *Konsep Keamanan Server — RBAC & Audit Log*), `2.2 Analisis dan Perancangan Sistem` (*Kebutuhan Sistem*; *Alur Kerja dan Komponen Layanan*), `2.4 Implementasi Keamanan Server` (*Pengamanan Aplikasi — RBAC & Audit*), dan `2.5 Pengujian dan Evaluasi` (*Pengujian Fungsional dan Integrasi*; *Pengujian Keamanan*).
- **Rencana Pemanfaatan (Parafrase):** Menjadi landasan ilmiah bagi arsitektur aplikasi web berlapis berbasis ekosistem PHP (Laravel) dan basis data relasional MySQL, menjelaskan mengapa otorisasi RBAC wajib ditegakkan pada lapisan pemrosesan server sesudah autentikasi berhasil (`2.1`, `2.2`, `2.4`), melandasi pengujian skenario penolakan akses lintas peran (`2.5`), serta memperkuat rasional rekomendasi penambahan *audit log* (`Romadhan & Mansur, 2026`, hlm. 626). **Batas sitasi:** jangan disitasi untuk Apache, MariaDB, LAMP, Virtual Host, *password hashing*, CSRF, *rate limiting*, maupun hak akses akun basis data (`GRANT`).
