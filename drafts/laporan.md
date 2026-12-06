---
judul: "Implementasi & Securing Web Server pada Lingkungan Virtual"
mata_kuliah: "Sistem Operasi"
standar_sitasi: "APA 7th Edition"
status_dokumen: "Final Sederhana & Bebas Redundansi (DEC-021)"
terakhir_diperbarui: "2026-12-06"
---

# Implementasi & Securing Web Server pada Lingkungan Virtual

## BAGIAN DEPAN

### Cover

LAPORAN PROYEK MATA KULIAH SISTEM OPERASI

IMPLEMENTASI & SECURING WEB SERVER PADA LINGKUNGAN VIRTUAL

![Logo Universitas Bina Sarana Informatika](../evidence/assets/logo-ubsi.png)

Disusun Oleh:

Farid Muhammad Firdaus (19240207)
Muhamad Zuhri Cahya S (19240332)
Mega Puspitasari (19240705)
Yiesha Zauharoh Qolbi S (19242300)
Najmi Daffa Rizky (19230184)

Kelas: 19.5B.15
Dosen Pengampu: Diah Wijayanti, M.Kom

PROGRAM STUDI SISTEM INFORMASI
FAKULTAS TEKNIK & INFORMATIKA
UNIVERSITAS BINA SARANA INFORMATIKA
KAMPUS KABUPATEN KARAWANG CABANG CIKAMPEK
2026

### Kata Pengantar

Puji syukur penulis panjatkan ke hadirat Tuhan Yang Maha Esa karena laporan proyek mata kuliah Sistem Operasi berjudul "Implementasi & Securing Web Server pada Lingkungan Virtual" dapat diselesaikan tepat waktu. Laporan ini mendokumentasikan perancangan, pemasangan web server pada Linux di lingkungan virtual, penerapan pengamanan berlapis, serta hasil pemeriksaan dan evaluasi sistem.

Penyusunan laporan ini tidak terlepas dari bimbingan dan dukungan berbagai pihak. Oleh karena itu, penulis menyampaikan terima kasih kepada:

1. Ibu Diah Wijayanti, M.Kom selaku dosen pengampu mata kuliah Sistem Operasi atas arahan dan ilmu yang diberikan selama perkuliahan.
2. Seluruh anggota kelompok pada kelas 19.5B.15 atas kerja sama selama pelaksanaan proyek dan penyusunan laporan.
3. Program Studi Sistem Informasi, Fakultas Teknik & Informatika, Universitas Bina Sarana Informatika Kampus Kabupaten Karawang Cabang Cikampek beserta seluruh pihak yang telah membantu kelancaran kegiatan ini.

Penulis menyadari laporan ini masih memiliki keterbatasan dalam cakupan pengujian maupun penyusunan teknis. Kritik dan saran yang membangun sangat diharapkan demi penyempurnaan di masa mendatang. Semoga laporan ini bermanfaat sebagai bahan belajar mengenai pengelolaan dan pengamanan web server berbasis Linux.

Karawang, Desember 2026

Penulis

### Daftar Isi

Nomor halaman disesuaikan secara otomatis pada saat pemformatan akhir dokumen.

Cover
Kata Pengantar
Daftar Isi
Daftar Gambar

BAB I PENDAHULUAN
1.1 Latar Belakang Masalah
1.2 Rumusan Masalah
1.3 Tujuan
1.4 Metode
1.5 Analisis Sistem
    1.5.1 Spesifikasi Perangkat Keras
    1.5.2 Perangkat Lunak yang Digunakan
    1.5.3 Gambaran Lingkungan Implementasi

BAB II PEMBAHASAN
2.1 Landasan Teori
    Sistem Operasi Linux dan Ubuntu Server
    Virtualisasi dan VirtualBox
    Konsep Client-Server dan Web Server
    Apache, PHP, dan MariaDB
    Konsep Keamanan Server
2.2 Analisis dan Perancangan Sistem
    Kebutuhan Sistem
    Arsitektur Sistem
    Alur Kerja dan Komponen Layanan
2.3 Implementasi Web Server
    Persiapan Ubuntu Server
    Instalasi dan Konfigurasi Apache
    Integrasi PHP dan MariaDB
    Deployment Aplikasi Web
2.4 Implementasi Keamanan Server
    Pengamanan Akun dan Hak Akses
    Pengamanan SSH
    Konfigurasi UFW
    Implementasi Fail2ban
    Pengamanan HTTPS dan Security Headers
    Pengamanan Aplikasi dan Database
2.5 Pengujian dan Evaluasi
    Pengujian Fungsional dan Keamanan
    Evaluasi dan Troubleshooting

BAB III PENUTUP
3.1 Kesimpulan
3.2 Saran

DAFTAR PUSTAKA

### Daftar Gambar

Nomor halaman disesuaikan secara otomatis pada saat pemformatan akhir dokumen.

Gambar 1.1 Spesifikasi Perangkat Keras Mesin Host pada Terminal Linux Mint
Gambar 1.2 Konfigurasi Sumber Daya Mesin Virtual Ubuntu-Server-Web pada Oracle VirtualBox (Memori, Prosesor, dan Penyimpanan VDI)
Gambar 1.3 Pengaturan Adapter NAT dan Aturan Port Forwarding pada Oracle VirtualBox
Gambar 2.1 Diagram Arsitektur Berlapis dan Topologi Jaringan Virtual Web Server
Gambar 2.2 Diagram Alur Pemrosesan Permintaan Layanan Web dan Administrasi Jarak Jauh
Gambar 2.3 Verifikasi Alamat IP Mesin Virtual Guest dan Pemetaan Domain Lokal pada Host
Gambar 2.4 Status Layanan Apache2, Modul Aktif, dan Validasi Konfigurasi pada Ubuntu Server
Gambar 2.5 Verifikasi Pengalihan Permanen HTTP ke HTTPS pada Layanan Apache
Gambar 2.6 Status Layanan MariaDB dan Pemeriksaan Lingkungan PHP pada Ubuntu Server
Gambar 2.7 Tampilan Antarmuka Halaman Login Aplikasi Web pada Peramban Brave
Gambar 2.8 Hasil Pemeriksaan Konfigurasi Efektif OpenSSH pada Ubuntu Server
Gambar 2.9 Status Firewall UFW dan Daftar Port Listening pada Ubuntu Server
Gambar 2.10 Status Jail sshd dan apache-auth pada Layanan Fail2ban
Gambar 2.11 Hasil Verifikasi Negosiasi TLS, Sertifikat, dan HTTP Security Headers

## BAB I PENDAHULUAN

### 1.1 Latar Belakang Masalah

Aplikasi berbasis web membutuhkan web server yang stabil untuk menerima permintaan dari peramban, memproses data melalui aplikasi dan basis data, lalu mengirimkan halaman web kembali ke pengguna. Agar aman digunakan, pengelolaan server tidak cukup berhenti sampai halaman web terbuka. Pengelola server perlu mengatur sistem operasi, akses jaringan, layanan web, hingga perlindungan aplikasi dan basis data secara menyeluruh.

Mencoba pengaturan server secara langsung pada laptop utama berisiko mengganggu sistem yang sedang dipakai, sehingga praktikum ini dilakukan di lingkungan virtual. Dengan aplikasi virtualisasi Oracle VirtualBox, sistem operasi server (Ubuntu) dijalankan secara terpisah di dalam sistem operasi utama (Linux Mint). Penelitian Tarasiuk et al. (2024) menunjukkan kecepatan prosesor dan disk pada VirtualBox tetap bersaing dengan kontainer, meskipun pemakaian memori RAM sedikit lebih berat.

Walaupun berjalan di mesin virtual, server Linux dengan pengaturan bawaan tetap rawan diserang karena masih membuka port tidak perlu, mengizinkan login akun root langsung, dan belum membatasi percobaan login gagal (Hartanto et al., 2026). Eksperimen Hartanto et al. (2026) membuktikan bahwa penguatan sistem operasi, pembatasan SSH, pemasangan firewall, dan pemblokiran otomatis efektif menutup celah tersebut serta menghentikan serangan tebak kata sandi (brute force).

Di lapisan web dan aplikasi, enkripsi HTTPS saja belum cukup. Studi Triyason (2026) terhadap 126 situs universitas di Thailand menemukan banyak situs sudah memakai HTTPS, tetapi belum memasang header pengaman web seperti CSP (92,1%), HSTS (75,4%), X-Content-Type-Options (74,6%), serta perlindungan cookie sesi (40,5%). Pada aplikasi yang memiliki beberapa peran pengguna, Romadhan dan Mansur (2026) juga menekankan pentingnya pembatasan hak akses sesuai peran (RBAC) di sisi server dan pencatatan aktivitas (audit log). Berdasarkan hal tersebut, proyek ini membangun web server di lingkungan virtual, menerapkan pengamanan berlapis, lalu memeriksa hasil konfigurasinya secara objektif.

### 1.2 Rumusan Masalah

Berdasarkan latar belakang di atas, rumusan masalah dalam proyek ini adalah:

1. Bagaimana merancang dan membangun layanan web server beserta aplikasi manajemen pengguna di lingkungan virtual agar dapat diakses dari jaringan lokal?
2. Bagaimana menerapkan pengamanan berlapis mulai dari sistem operasi, akses jaringan, HTTPS, hingga pengaturan PHP dan basis data?
3. Bagaimana hasil pemeriksaan fungsi, konfigurasi keamanan, serta evaluasi kondisi dan kendala teknis pada web server tersebut?

### 1.3 Tujuan

Tujuan pelaksanaan proyek ini adalah:

1. Merancang dan membangun web server beserta aplikasi manajemen pengguna di dalam mesin virtual agar dapat diakses secara lokal.
2. Menerapkan pengamanan berlapis pada akun sistem, SSH, firewall UFW, Fail2ban, HTTPS beserta header keamanan web, serta pengaturan PHP dan MariaDB.
3. Memeriksa kesiapan layanan dan konfigurasi keamanan inti sekaligus mengevaluasi penggunaan sumber daya dan kendala teknis yang ditemui.

### 1.4 Metode

Proyek ini dilaksanakan secara bertahap dengan menggabungkan kajian literatur, praktik langsung di lingkungan virtual, serta pemeriksaan hasil melalui terminal. Tahapan terstruktur ini selaras dengan alur pengembangan sistem web yang mencakup analisis, perancangan, implementasi, pengujian, dan pemeliharaan (Romadhan & Mansur, 2026):

1. Studi literatur. Membaca jurnal ilmiah dan dokumentasi resmi mengenai Linux, virtualisasi, web server, pengamanan server, dan kontrol akses aplikasi.
2. Analisis dan perancangan. Memetakan spesifikasi perangkat keras dan lunak, kebutuhan sistem, arsitektur lima lapisan, serta alur kerja layanan.
3. Pembangunan web server. Menyiapkan mesin virtual Ubuntu Server, memasang Apache, PHP, dan MariaDB, lalu menempatkan berkas aplikasi web.
4. Pengamanan berlapis. Mengatur hak akses berkas, pengamanan SSH, firewall UFW, Fail2ban, HTTPS beserta header keamanan, serta pembatasan PHP dan database.
5. Pemeriksaan dan evaluasi. Mengecek status layanan, respons HTTP/HTTPS, sertifikat, aturan firewall, konfigurasi keamanan, kondisi memori, dan penyelesaian kendala.
6. Penyusunan laporan. Mendokumentasikan seluruh hasil pemeriksaan yang telah dibersihkan dari data sensitif beserta batasan pengujiannya secara jujur.

### 1.5 Analisis Sistem

Sebelum melakukan instalasi, perangkat keras, perangkat lunak, dan pengaturan jaringan pada komputer utama (host) maupun mesin virtual (guest) dipetakan terlebih dahulu.

#### 1.5.1 Spesifikasi Perangkat Keras

Sistem dijalankan di atas satu komputer fisik Linux Mint sebagai host yang menampung mesin virtual bernama Ubuntu-Server-Web melalui Oracle VirtualBox. Rincian spesifikasi perangkat keras mesin host terlihat langsung pada Gambar 1.1.

![Gambar 1.1 Spesifikasi Perangkat Keras Mesin Host pada Terminal Linux Mint](../evidence/screenshots/EV-018_bab1-5_gambar-1-1-host-specs.png)

Gambar 1.1 Spesifikasi Perangkat Keras Mesin Host pada Terminal Linux Mint

Berdasarkan Gambar 1.1, mesin host memakai prosesor AMD Ryzen 3 3250U (2 core, 4 thread), SSD WDC PC SN530 kelas 256 GB (terbaca 238,5 GiB pada lsblk, terdiri dari partisi EFI 512 MB dan partisi utama sekitar 238 GB), serta kapasitas RAM total 3,3 GiB dengan ruang swap 6 GiB (ditambah zram0 1,6G terpisah dari RAM). Pemakaian ruang partisi utama host yang dicek terpisah melalui df -h tercatat 39G dari 234G (18%). Karena RAM host terbatas dengan sisa memori bebas sekitar 225 MiB hingga 356 MiB saat mesin virtual aktif, alokasi sumber daya untuk mesin virtual diatur secara hemat seperti diperlihatkan pada Gambar 1.2.

![Gambar 1.2a Pengaturan Memori Motherboard VirtualBox](../evidence/screenshots/EV-019_bab1-5_gambar-1-2a-vbox-motherboard.png)

![Gambar 1.2b Pengaturan Prosesor VirtualBox](../evidence/screenshots/EV-020_bab1-5_gambar-1-2b-vbox-processor.png)

![Gambar 1.2c Pengaturan Penyimpanan VDI VirtualBox](../evidence/screenshots/EV-021_bab1-5_gambar-1-2c-vbox-storage.png)

Gambar 1.2 Konfigurasi Sumber Daya Mesin Virtual Ubuntu-Server-Web pada Oracle VirtualBox (Memori, Prosesor, dan Penyimpanan VDI)

Mesin virtual Ubuntu-Server-Web (nama host ubuntu-web-server) menjalankan Ubuntu Server 24.04.5 LTS 64-bit dengan alokasi 2 prosesor virtual (2 vCPU), RAM 1536 MB (terbaca sekitar 1,4 GiB di dalam server), serta swap 2 GiB yang tidak terpakai saat pemeriksaan. Pada bagian penyimpanan, disk virtual VDI berkapasitas 25 GB (ukuran file aktual 6,56 GB tanpa enkripsi, disertai 3 file snapshot yang tidak dijumlahkan sebagai tambahan kapasitas). Di dalam Ubuntu Server, disk 25 GB tersebut terbagi atas partisi boot 2 GB dan partisi LVM 23 GB, sedangkan ruang sistem utama (root) yang aktif dipakai berukuran 12 GB dengan pemakaian 6,1 GB (58%).

#### 1.5.2 Perangkat Lunak yang Digunakan

Daftar perangkat lunak open-source beserta versi yang digunakan pada komputer host dan mesin virtual dirangkum pada Tabel 1.1.

Tabel 1.1 Daftar Perangkat Lunak yang Digunakan

| Kategori | Perangkat Lunak | Versi | Fungsi Utama |
| :--- | :--- | :--- | :--- |
| Sistem Operasi Host | Linux Mint (Zena) | 22.3 | Sistem utama host penampung VirtualBox dan alat uji |
| Aplikasi Virtualisasi | Oracle VirtualBox | 7.1.18r173720 | Menjalankan dan mengatur mesin virtual |
| Sistem Operasi Guest | Ubuntu Server (64-bit) | 24.04.5 LTS | Sistem operasi server (kernel Linux 6.8.0-151-generic) |
| Web Server | Apache | 2.4.58 Ubuntu | Melayani akses web HTTP/HTTPS dan VirtualHost |
| Bahasa Server | PHP (via mod_php) | 8.3.6 (CLI) | Menjalankan kode aplikasi web di sisi server |
| Basis Data | MariaDB | 10.11.14 | Menyimpan data pengguna, audit, dan batas login |
| Firewall | UFW | 0.36.2 | Menyaring lalu lintas jaringan masuk pada server |
| Pencegahan Intrusi | Fail2ban | 1.0.2 | Memantau log dan menyiapkan pemblokiran akses gagal |
| Akses Jarak Jauh | OpenSSH | 9.6p1 Ubuntu-3ubuntu13.20 | Akses terminal terenkripsi untuk administrasi server |
| Enkripsi TLS | OpenSSL | 3.0.13 | Mendukung koneksi HTTPS dan pengujian sertifikat |
| Alat Uji Terminal | curl | 8.5.0 | Menguji respons HTTP dan pengalihan HTTPS dari host |
| Peramban Web | Brave | Terpasang pada host | Membuka tampilan halaman login aplikasi web |

Integrasi PHP pada Apache memakai modul mod_php (bukan PHP-FPM). Nomor versi PHP 8.3.6 dicatat dari terminal (PHP CLI), yang pengaturannya terpisah dari PHP yang dijalankan Apache.

#### 1.5.3 Gambaran Lingkungan Implementasi

Mesin virtual menggunakan mode jaringan NAT pada Oracle VirtualBox sehingga terpisah dari jaringan luar dan mendapat alamat IP internal 10.0.2.15/24 (Tarasiuk et al., 2024). Agar layanan web dan SSH dapat diakses dari laptop host, dipasang tiga aturan penerusan port (NAT port forwarding) seperti terlihat pada Gambar 1.3.

![Gambar 1.3 Pengaturan Adapter NAT dan Aturan Port Forwarding pada Oracle VirtualBox](../evidence/screenshots/EV-022_bab1-5_gambar-1-3-vbox-nat-portfwd.png)

Gambar 1.3 Pengaturan Adapter NAT dan Aturan Port Forwarding pada Oracle VirtualBox

Pada Gambar 1.3, akses HTTP (127.0.0.1:8080 ke port 80) dan HTTPS (127.0.0.1:8443 ke port 443) dibatasi khusus ke alamat lokal laptop host (127.0.0.1). Sementara itu, aturan SSH port 2222 ke port 22 belum diisi kolom Host IP-nya sehingga belum dibatasi khusus ke lokal dari sisi VirtualBox. Agar alamat web dapat dibuka dengan nama domain webserver-project.test, ditambahkan entri 127.0.0.1 webserver-project.test pada berkas /etc/hosts milik host saja. Seluruh pemeriksaan akses dijalankan dari mesin host sehingga akses dari perangkat lain di luar laptop belum diuji.

## BAB II PEMBAHASAN

### 2.1 Landasan Teori

#### Sistem Operasi Linux dan Ubuntu Server

Linux adalah sistem operasi open-source yang banyak digunakan pada server karena stabil, memiliki pembagian hak akses berkas yang ketat, manajemen paket terpusat, dan pengelolaan layanan melalui systemd. Ubuntu Server hadir dalam versi dukungan jangka panjang (LTS) sehingga cocok dipakai untuk praktikum pengamanan server (Hartanto et al., 2026) maupun pengujian lingkungan virtual (Tarasiuk et al., 2024). Meski demikian, pengaturan bawaan Linux tetap perlu diperkuat agar tidak rentan terhadap pemindaian port dan serangan login (Hartanto et al., 2026).

#### Virtualisasi dan VirtualBox

Virtualisasi memungkinkan satu komputer menjalankan sistem operasi lain secara terpisah dengan pembagian prosesor, memori, penyimpanan, dan jaringan sendiri. Oracle VirtualBox adalah aplikasi virtualisasi yang berjalan di atas sistem operasi utama (Type-2 hypervisor) dan memberi pemisahan sistem lebih kuat dibanding kontainer. Studi Tarasiuk et al. (2024) mencatat kecepatan prosesor dan disk VirtualBox tetap kompetitif, meski pemakaian memori RAM memiliki beban lebih tinggi. Mode jaringan NAT dengan port forwarding memungkinkan akses layanan tertentu dari laptop host tanpa membuka seluruh jaringan mesin virtual.

#### Konsep Client-Server dan Web Server

Pada model client-server, peramban (klien) mengirim permintaan dan web server memproses lalu mengembalikan halaman web melalui protokol HTTP atau HTTPS yang terenkripsi. Web server memetakan nama domain ke folder aplikasi lewat fitur Virtual Host, meneruskan pengolahan data ke aplikasi dan basis data (Romadhan & Mansur, 2026), serta mengirimkan header keamanan dan cookie sesi yang aman ke peramban pengguna (Triyason, 2026).

#### Apache, PHP, dan MariaDB

Apache adalah perangkat lunak web server bersifat modular yang mendukung enkripsi HTTPS, pengalihan alamat web, dan penambahan header keamanan. Gabungan sistem operasi Linux, Apache, basis data relasional MariaDB (kompatibel MySQL), serta bahasa skrip PHP dikenal sebagai tumpukan LAMP. Pemisahan peran antara layanan web, verifikasi hak akses, logika aplikasi, dan penyimpanan data membantu menjaga kerapian dan keamanan data (Romadhan & Mansur, 2026).

#### Konsep Keamanan Server

Pengamanan server bertujuan menjaga kerahasiaan, keutuhan, dan ketersediaan data melalui pertahanan berlapis serta prinsip hak akses seminimal mungkin. Di tingkat sistem operasi dan jaringan, penguatan SSH, firewall dengan aturan tolak bawaan (default deny), dan Fail2ban efektif menutup port berlebih serta meredam serangan tebak sandi (Hartanto et al., 2026). Di lapisan web, enkripsi HTTPS perlu dilengkapi header keamanan seperti HSTS, CSP, X-Content-Type-Options, dan cookie sesi yang aman (Triyason, 2026). Di lapisan aplikasi dan database, pembatasan peran pengguna (RBAC), perlindungan formulir (CSRF), pembatasan percobaan login (rate limiting), hak akses database minimal, dan pencatatan aktivitas (audit log) mencegah penyalahgunaan data (Romadhan & Mansur, 2026).

### 2.2 Analisis dan Perancangan Sistem

#### Kebutuhan Sistem

Secara fungsional, server harus melayani akses web pada domain lokal webserver-project.test dengan pengalihan otomatis dari HTTP ke HTTPS untuk menjalankan aplikasi manajemen pengguna (tujuh berkas PHP di folder public) yang terhubung ke basis data webserver_db (tabel users, audit_logs, dan rate_limits), serta menyediakan jalur administrasi terpisah lewat SSH. Pada rancangan aplikasi multiperan, sistem dirancang mendukung login, pemisahan peran (RBAC), perlindungan CSRF, pembatasan percobaan login, pencatatan audit, serta menjaga kerahasiaan sandi tanpa menampilkan sandi asli maupun nilai hash-nya (Romadhan & Mansur, 2026).

Secara nonfungsional, mesin virtual dirancang hemat memori menyesuaikan RAM host 3,3 GiB (Tarasiuk et al., 2024) dan menerapkan pengamanan berlapis mulai dari sistem operasi dan jaringan (Hartanto et al., 2026) hingga layanan web dan basis data (Triyason, 2026). Sebagai batas cakupan proyek, verifikasi aplikasi difokuskan pada ketersediaan berkas, pengalihan halaman login, struktur tabel, dan hak akses basis data, sedangkan audit kode sumber maupun uji serangan langsung berada di luar tahap ini.

#### Arsitektur Sistem

Sistem dibagi menjadi lima lapisan agar setiap komponen memiliki batas tugas dan keamanan yang jelas, mulai dari klien di mesin host, lapisan jaringan NAT VirtualBox, perimeter keamanan Ubuntu Server (UFW, OpenSSH, Fail2ban), layanan web dan PHP (Apache dan mod_php), hingga basis data MariaDB yang hanya aktif secara lokal. Pemetaan menyeluruh kelima lapisan beserta jalur port-nya divisualisasikan pada Gambar 2.1.

![Gambar 2.1 Diagram Arsitektur Berlapis dan Topologi Jaringan Virtual Web Server](../evidence/diagrams/gambar-2-1-arsitektur-topologi.png)

Gambar 2.1 Diagram Arsitektur Berlapis dan Topologi Jaringan Virtual Web Server

Pada lapisan web, folder publik aplikasi (/var/www/webserver-project/public) dipisahkan dari folder bawaan Apache (/var/www/html) maupun folder internal proyek (seperti config/database.php) agar berkas pengaturan tidak bisa dibuka lewat peramban. Sementara pada lapisan data, MariaDB hanya diikat ke alamat lokal server (127.0.0.1:3306) sehingga tidak bisa dihubungi dari luar server.

#### Alur Kerja dan Komponen Layanan

Alur kerja permintaan web dari laptop host hingga respons kembali ke peramban berjalan dalam lima langkah ringkas seperti terlihat pada Gambar 2.2:

1. Permintaan HTTP ke webserver-project.test:8080 diteruskan VirtualBox ke port 80 guest, lalu dialihkan permanen (status 301) oleh Apache ke alamat HTTPS port 8443.
2. Permintaan HTTPS ke 127.0.0.1:8443 diteruskan ke port 443 guest menggunakan koneksi terenkripsi TLS 1.3 yang sertifikatnya tervalidasi oleh sistem host.
3. Apache menjalankan skrip PHP di folder public lewat mod_php. Pengguna yang belum login otomatis diarahkan (status 303) ke halaman login.php disertai cookie sesi aman.
4. Untuk pengolahan data, aplikasi terhubung lokal ke MariaDB di 127.0.0.1:3306 menggunakan akun khusus webapp@localhost dengan hak akses terbatas per tabel (Romadhan & Mansur, 2026).
5. Server mengembalikan halaman HTTPS bersama header keamanan web, aturan larangan simpan tembolok untuk halaman sensitif, dan tanpa menampilkan versi Apache (Triyason, 2026).

![Gambar 2.2 Diagram Alur Pemrosesan Permintaan Layanan Web dan Administrasi Jarak Jauh](../evidence/diagrams/gambar-2-2-alur-kerja-layanan.png)

Gambar 2.2 Diagram Alur Pemrosesan Permintaan Layanan Web dan Administrasi Jarak Jauh

Secara terpisah, administrasi server memakai jalur OpenSSH lewat port host 2222 menuju port 22 guest. Di dalam Ubuntu Server, koneksi SSH disaring firewall UFW khusus dari gateway NAT 10.0.2.2, dipantau Fail2ban, dan hanya menerima kunci publik milik akun cahya (Hartanto et al., 2026).

### 2.3 Implementasi Web Server

#### Persiapan Ubuntu Server

Mesin virtual Ubuntu-Server-Web dipasang Ubuntu Server 24.04.5 LTS dengan IP jaringan NAT 10.0.2.15/24, sementara nama domain lokal webserver-project.test dipetakan ke 127.0.0.1 pada berkas /etc/hosts host. Hasil pengecekan alamat IP server dan pemetaan domain pada host ditampilkan pada Gambar 2.3.

![Gambar 2.3 Verifikasi Alamat IP Mesin Virtual Guest dan Pemetaan Domain Lokal pada Host](../evidence/screenshots/EV-023_bab2-3_gambar-2-3-guest-ip-hosts.png)

Gambar 2.3 Verifikasi Alamat IP Mesin Virtual Guest dan Pemetaan Domain Lokal pada Host

#### Instalasi dan Konfigurasi Apache

Web server Apache 2.4.58 Ubuntu dijalankan menggunakan akun non-root www-data dengan integrasi PHP lewat modul mod_php (bukan PHP-FPM). Pada saat pemeriksaan (Gambar 2.4), layanan apache2 berstatus active, terbuka di port 80 dan 443, mengaktifkan empat modul utama (headers, php, rewrite, ssl), serta lulus cek sintaks konfigurasi dengan hasil Syntax OK (validasi sintaks dasar, bukan pemeriksaan penuh seluruh berkas Apache).

![Gambar 2.4 Status Layanan Apache2, Modul Aktif, dan Validasi Konfigurasi pada Ubuntu Server](../evidence/screenshots/EV-024_bab2-3_gambar-2-4-apache-status.png)

Gambar 2.4 Status Layanan Apache2, Modul Aktif, dan Validasi Konfigurasi pada Ubuntu Server

Folder utama bawaan Apache tetap dibiarkan di /var/www/html, sedangkan domain webserver-project.test dipisahkan pada dua berkas VirtualHost di /etc/apache2/sites-enabled/, yaitu webserver-project.conf (port 80 untuk pengalihan) dan webserver-project-ssl.conf (port 443 menuju folder /var/www/webserver-project/public). Pengujian dengan curl 8.5.0 ke port 8080 (Gambar 2.5) memastikan permintaan HTTP langsung dialihkan permanen (301 Moved Permanently) menuju https://webserver-project.test:8443/ tanpa menampilkan nomor versi Apache pada header Server.

![Gambar 2.5 Verifikasi Pengalihan Permanen HTTP ke HTTPS pada Layanan Apache](../evidence/screenshots/EV-025_bab2-3_gambar-2-5-http-redirect-301.png)

Gambar 2.5 Verifikasi Pengalihan Permanen HTTP ke HTTPS pada Layanan Apache

#### Integrasi PHP dan MariaDB

Aplikasi dijalankan dengan PHP 8.3.6 (versi teramati di PHP CLI, dilengkapi ekstensi inti seperti PDO, pdo_mysql, mysqli, session, openssl, mbstring, hash, json, sodium, dan OPcache). Karena dicek lewat CLI, konfigurasinya tidak disamakan otomatis dengan pengaturan PHP pada Apache. Untuk penyimpanan data, MariaDB 10.11.14 berstatus active saat pemeriksaan dan hanya membuka koneksi di alamat lokal 127.0.0.1:3306 seperti tampak pada Gambar 2.6.

![Gambar 2.6 Status Layanan MariaDB dan Pemeriksaan Lingkungan PHP pada Ubuntu Server](../evidence/screenshots/EV-026_bab2-3_gambar-2-6-php-mariadb-status.png)

Gambar 2.6 Status Layanan MariaDB dan Pemeriksaan Lingkungan PHP pada Ubuntu Server

Pemeriksaan struktur metadata basis data webserver_db mengonfirmasi tiga tabel utama (tanpa menampilkan isi akun atau nilai hash sandi) yang diringkas secara sederhana pada Tabel 2.1.

Tabel 2.1 Struktur Tabel Basis Data webserver_db

| Nama Tabel | Data Utama yang Disimpan | Fungsi pada Aplikasi |
| :--- | :--- | :--- |
| users | ID, nama, email unik, hash kata sandi, peran (admin/editor/user), status akun, waktu buat/ubah | Menyimpan akun pengguna, peran RBAC, dan sandi terenkripsi hash |
| audit_logs | ID, waktu kejadian, jenis aktivitas, aktor, target, alamat IP, ID permintaan, status hasil, detail JSON | Mencatat riwayat aktivitas penting untuk pemantauan keamanan |
| rate_limits | Kunci identitas akses, jumlah percobaan, awal jendela waktu, batas waktu kunci sementara | Melacak percobaan akses berulang untuk pembatasan login |

Struktur tabel pada Tabel 2.1 memastikan kesiapan skema database, meski pemeriksaan struktur ini belum menguji jalannya logika aplikasi secara langsung.

#### Deployment Aplikasi Web

Berkas aplikasi diletakkan di /var/www/webserver-project dengan folder publik khusus di subdirektori public agar folder internal seperti config, src, database, tests, docs, deploy, dan scripts aman dari akses URL langsung. Di dalam folder public terdeteksi tujuh berkas PHP: create.php, delete.php, edit.php, index.php, login.php, logout.php, dan profile.php.

Ketika diakses lewat HTTPS port 8443 tanpa login, aplikasi otomatis mengarahkan pengguna (status 303 See Other) ke login.php disertai cookie sesi __Host-PHPSESSID (nilai disanitasi) yang bersifat Secure, HttpOnly, dan SameSite=Lax. Pada peramban Brave (Gambar 2.7), halaman Masuk tampil baik dengan label Not secure karena peramban belum mengenal sertifikat buatan sendiri secara bawaan, berbeda dari sistem host (/etc/ssl/certs) yang sudah memercayainya. Pengecekan ini baru memastikan halaman login tampil dan belum menguji proses login, logout, maupun olah data lengkap di browser.

![Gambar 2.7 Tampilan Antarmuka Halaman Login Aplikasi Web pada Peramban Brave](../evidence/screenshots/EV-027_bab2-3_gambar-2-7-browser-login.png)

Gambar 2.7 Tampilan Antarmuka Halaman Login Aplikasi Web pada Peramban Brave

### 2.4 Implementasi Keamanan Server

#### Pengamanan Akun dan Hak Akses

Pengelolaan server harian tidak memakai akun root, melainkan akun biasa bernama cahya agar sesuai praktik pengamanan Linux (Hartanto et al., 2026). Saat ini akun cahya memiliki izin sudo penuh ((ALL : ALL) ALL) untuk memudahkan tahap praktikum, yang idealnya dibatasi ke perintah tertentu jika dipakai di server produksi.

Pada sisi berkas aplikasi, folder /var/www/webserver-project beserta config, public, dan src dimiliki oleh cahya:www-data dengan izin folder 750 dan izin berkas 640 (termasuk config/database.php dan file PHP). Artinya, proses web Apache hanya bisa membaca berkas tanpa boleh mengubahnya, sedangkan pengguna lain tidak diberi akses. Folder pendukung lainnya dimiliki cahya:cahya (khusus folder scripts bermode 775).

#### Pengamanan SSH

Layanan OpenSSH 9.6p1 berstatus active saat pemeriksaan dan terbuka pada port 22 di semua alamat IP server (0.0.0.0:22 dan [::]:22). Pengaturan keamanan aktifnya diperiksa melalui perintah sshd -T sebagaimana ditampilkan pada Gambar 2.8.

![Gambar 2.8 Hasil Pemeriksaan Konfigurasi Efektif OpenSSH pada Ubuntu Server](../evidence/screenshots/EV-028_bab2-4_gambar-2-8-sshd-hardening.png)

Gambar 2.8 Hasil Pemeriksaan Konfigurasi Efektif OpenSSH pada Ubuntu Server

Berdasarkan Gambar 2.8, ada tiga pengamanan inti yang aktif pada SSH untuk mencegah serangan tebak kata sandi (Hartanto et al., 2026):

1. Akses login langsung memakai akun root dan akun tanpa kata sandi dimatikan (PermitRootLogin no, PermitEmptyPasswords no).
2. Login memakai kata sandi biasa maupun interaktif dinonaktifkan (PasswordAuthentication no, KbdInteractiveAuthentication no) dan wajib memakai pasangan kunci SSH (PubkeyAuthentication yes).
3. Login hanya diizinkan untuk akun cahya (AllowUsers cahya) dan penerusan saluran TCP dimatikan (AllowTcpForwarding no).

Pemeriksaan ini memastikan pengaturan aktif SSH, tetapi belum berupa percobaan login gagal dari klien. Di sisi VirtualBox, aturan port forwarding SSH 2222 masih belum dibatasi ke alamat lokal 127.0.0.1 meski aksesnya sudah disaring firewall di dalam guest.

#### Konfigurasi UFW

Firewall UFW 0.36.2 berstatus active dengan aturan bawaan menolak semua koneksi masuk (default deny incoming) dan mengizinkan koneksi keluar (Hartanto et al., 2026). Daftar aturan firewall beserta port aktif server terlihat pada Gambar 2.9.

![Gambar 2.9 Status Firewall UFW dan Daftar Port Listening pada Ubuntu Server](../evidence/screenshots/EV-029_bab2-4_gambar-2-9-ufw-listening-ports.png)

Gambar 2.9 Status Firewall UFW dan Daftar Port Listening pada Ubuntu Server

Pada Gambar 2.9, UFW hanya membuka tiga jalur masuk: SSH port 22 khusus dari alamat gateway VirtualBox (10.0.2.2), serta HTTP port 80 dan HTTPS port 443 untuk akses web (IPv4 dan IPv6). Sementara itu, MariaDB hanya terbuka secara lokal di 127.0.0.1:3306 dan tidak ada aturan UFW yang membuka port 3306 (resolver DNS internal 127.0.0.53 dan 127.0.0.54 juga hanya aktif lokal). Pemeriksaan ini baru mengecek daftar aturan aktif dan belum menguji penolakan koneksi secara langsung.

#### Implementasi Fail2ban

Server menjalankan Fail2ban 1.0.2 berstatus active dengan dua profil pantauan (jail), yaitu sshd untuk SSH dan apache-auth untuk login web Apache (Hartanto et al., 2026). Keduanya memakai batas 5 kali percobaan gagal dalam 10 menit (600 detik) dengan durasi blokir 15 menit (900 detik). Saat diperiksa (Gambar 2.10), seluruh angka percobaan gagal dan IP terblokir bernilai 0. Karena belum dilakukan simulasi serangan langsung, efektivitas pemblokiran aktifnya belum dibuktikan.

![Gambar 2.10 Status Jail sshd dan apache-auth pada Layanan Fail2ban](../evidence/screenshots/EV-030_bab2-4_gambar-2-10-fail2ban-status.png)

Gambar 2.10 Status Jail sshd dan apache-auth pada Layanan Fail2ban

#### Pengamanan HTTPS dan Security Headers

Seluruh trafik web dialihkan ke HTTPS menggunakan sertifikat buatan sendiri (self-issued) atas nama domain webserver-project.test (organisasi WebServer Project Lab, berlaku 28 November 2026 sampai 2 Maret 2029). Uji koneksi dari host memakai OpenSSL s_client terhadap daftar sertifikat tepercaya sistem (/etc/ssl/certs) menghasilkan Verification: OK dengan enkripsi TLS 1.3 (cipher TLS_AES_256_GCM_SHA384). Hasil ini memastikan koneksi uji aman, meski bukan audit menyeluruh atas semua pengaturan enkripsi Apache.

Agar perlindungan web tidak hanya mengandalkan HTTPS (Triyason, 2026), Apache juga mengirim serangkaian header keamanan dan cookie sesi yang terbukti aktif pada Gambar 2.11 dan dijelaskan fungsinya pada Tabel 2.2.

![Gambar 2.11 Hasil Verifikasi Negosiasi TLS, Sertifikat, dan HTTP Security Headers](../evidence/screenshots/EV-031_bab2-4_gambar-2-11-tls-headers.png)

Gambar 2.11 Hasil Verifikasi Negosiasi TLS, Sertifikat, dan HTTP Security Headers

Tabel 2.2 Ringkasan Pengamanan HTTPS dan Header Keamanan Web

| Pengamanan | Pengaturan Aktif | Manfaat Sederhana |
| :--- | :--- | :--- |
| Enkripsi TLS 1.3 | Protokol TLS 1.3, validasi sertifikat OK | Mengenkripsi data yang dikirim antara browser dan server |
| Content-Security-Policy (CSP) | Sumber hanya dari domain sendiri, skrip dan bingkai luar diblokir | Mencegah sisipan skrip jahat (XSS) dan pembajakan tampilan |
| X-Frame-Options & X-Content-Type-Options | DENY dan nosniff | Mencegah halaman dibingkai situs lain dan mencegah browser salah baca jenis file |
| Strict-Transport-Security (HSTS) | max-age=300 (5 menit) | Memaksa browser tetap memakai HTTPS (durasi pendek khusus uji lokal) |
| Referrer-Policy, Permissions-Policy, Cache & Server | Batasi perujuk, matikan kamera/mikrofon/lokasi, larang tembolok, sembunyikan versi Apache | Mengurangi kebocoran data halaman, fitur browser sensitif, dan versi server |
| Cookie Sesi Aman | __Host-PHPSESSID (Secure, HttpOnly, SameSite=Lax) | Menjaga kode sesi hanya melintas di HTTPS dan tidak bisa dibaca skrip |

Durasi HSTS 5 menit (300 detik) wajar dipakai di tahap praktikum lokal agar mudah diubah, sedangkan untuk server produksi disarankan minimal satu tahun (Triyason, 2026).

#### Pengamanan Aplikasi dan Database

Pengamanan PHP pada Apache diatur di berkas /etc/php/8.3/apache2/conf.d/99-hardening.ini (pemilik root:root, izin 644), sedangkan pengamanan MariaDB diatur di /etc/mysql/mariadb.conf.d/60-hardening.cnf beserta pembatasan hak akun aplikasi aktual webapp@localhost. Inti kedua pengaturan tersebut dirangkum bersama pada Tabel 2.3.

Tabel 2.3 Ringkasan Pengamanan PHP Apache dan Basis Data MariaDB

| Komponen | Pengaturan Pengamanan Utama | Tujuan |
| :--- | :--- | :--- |
| PHP (Info & Galat) | Versi PHP disembunyikan, pesan galat tidak tampil ke pengguna dan dialihkan ke log server | Mencegah informasi teknis server bocor saat terjadi eror |
| PHP (Sesi & Unggahan) | Masa sesi 30 menit, cookie sesi aman, unggahan file dimatikan, batas memori 64M | Melindungi sesi login dan mencegah unggahan file berbahaya |
| PHP (Fungsi Sistem & OPcache) | 7 fungsi eksekusi perintah shell (seperti exec dan system) dimatikan, OPcache aktif 32M | Mencegah skrip menjalankan perintah server sekaligus menjaga kinerja |
| MariaDB (Jaringan & Batas) | Hanya aktif lokal di 127.0.0.1:3306, local_infile dimatikan, batas 40 koneksi, slow query log aktif | Mencegah akses database dari luar dan menjaga beban RAM tetap aman |
| Hak Akses Akun Database | Akun webapp@localhost tanpa hak admin global, akses penuh hanya pada users dan rate_limits, serta khusus baca dan tambah (SELECT/INSERT) pada audit_logs | Mematuhi prinsip hak akses minimal agar catatan audit tidak bisa diubah atau dihapus lewat aplikasi |

Pengaturan PHP di terminal (PHP CLI) berbeda dari Tabel 2.3 karena memakai konfigurasi terpisah dari Apache. Selain itu, pemeriksaan ini baru mengecek isi berkas konfigurasi dan susunan hak akses database, belum menguji seluruh pengaturan saat aplikasi dijalankan secara penuh maupun penegakan peran RBAC dan audit log secara langsung (Romadhan & Mansur, 2026).

### 2.5 Pengujian dan Evaluasi

#### Pengujian Fungsional dan Keamanan

Pemeriksaan dilakukan melalui terminal dan peramban untuk memastikan layanan utama berjalan serta seluruh pengaturan pengamanan inti sudah aktif. Rekap hasil pemeriksaan dirangkum pada Tabel 2.4.

Tabel 2.4 Ringkasan Hasil Pengujian Utama

| Aspek yang Diuji | Cara Pemeriksaan | Hasil Pengamatan |
| :--- | :--- | :--- |
| Layanan Inti & Apache | Cek status systemd, modul, VirtualHost, dan cek sintaks | apache2, mariadb, ssh, dan fail2ban berstatus active saat dicek, 4 modul aktif, VirtualHost terpisah, sintaks OK |
| Pengalihan HTTP | Akses port 8080 memakai curl dari host | Berhasil dialihkan permanen (301) ke HTTPS port 8443 |
| Koneksi HTTPS & Web | Uji OpenSSL s_client, curl tanpa -k, dan buka di Brave | Koneksi TLS 1.3 valid (Verification: OK), akses tanpa login diarahkan (303) ke halaman login yang tampil di Brave |
| Header & Cookie Web | Periksa header respons HTTPS | Seluruh header keamanan (CSP, HSTS, X-Frame-Options, dll.), Server tanpa versi, dan cookie sesi aman aktif |
| Firewall & Port | Cek status UFW dan daftar port terbuka | UFW aktif (tolak masuk bawaan), SSH khusus dari 10.0.2.2, web 80/443 terbuka, MariaDB khusus lokal 127.0.0.1:3306 |
| SSH & Fail2ban | Cek konfigurasi aktif sshd -T dan status jail Fail2ban | Login root dan sandi mati, khusus kunci publik akun cahya, 2 jail Fail2ban aktif (angka gagal dan blokir 0) |
| PHP, Aplikasi & DB | Cek berkas 99-hardening.ini, folder public, struktur DB, dan hak akses DB | Berkas PHP hardening izin 644, 7 file PHP di public, 3 tabel database siap, akun webapp@localhost khusus baca/tambah pada audit_logs |

Secara jujur, hasil di atas adalah potret kondisi pada saat pemeriksaan untuk membuktikan kesiapan konfigurasi dasar, bukan kestabilan jangka panjang. Pengujian lanjutan seperti simulasi login dan olah data lengkap di browser, percobaan serangan login gagal berulang untuk menguji pemblokiran Fail2ban, pengujian penolakan akses antarperan pengguna (RBAC), uji aktif CSRF, uji penolakan firewall/SSH/database, audit kode sumber, uji seluruh aturan PHP lewat request web, serta akses dari perangkat lain di luar laptop belum dilakukan pada tahap ini.

#### Evaluasi dan Troubleshooting

Dari sisi sumber daya, alokasi 2 vCPU dan 1536 MB RAM cukup untuk menjalankan keempat layanan utama tanpa memakai swap server (pemakaian ruang sistem root 58%). Sebaliknya, RAM laptop host (3,3 GiB) hanya menyisakan 225 MiB hingga 356 MiB dengan pemakaian swap sekitar 878 MiB hingga 910 MiB, sehingga pembatasan memori mesin virtual memang diperlukan mengingat beban memori pada VirtualBox (Tarasiuk et al., 2024).

Dari sisi keamanan, ada tiga hal yang masih bisa diperkuat di masa depan: (1) kolom Host IP pada port forwarding SSH 2222 sebaiknya diisi 127.0.0.1, (2) durasi HSTS 5 menit perlu diperpanjang minimal 1 tahun untuk server publik (Triyason, 2026), dan (3) hak sudo akun cahya sebaiknya dipersempit ke perintah tertentu. Selama pemeriksaan, tiga kendala teknis sempat ditemui dan berhasil diselesaikan seperti tercantum pada Tabel 2.5.

Tabel 2.5 Catatan Kendala dan Penanganan Selama Pemeriksaan

| Kendala yang Ditemui | Penyebab | Solusi dan Hasil |
| :--- | :--- | :--- |
| Pengecekan hak akses akun webserver_app@localhost gagal | Akun database yang benar-benar terpasang di MariaDB bernama webapp@localhost | Mengecek daftar akun aktif di MariaDB sehingga hak akses webapp@localhost berhasil diverifikasi |
| Hasil cek pengaturan PHP lewat terminal tidak sesuai aturan keamanan web | PHP terminal (CLI) dan PHP web (Apache mod_php) memakai berkas pengaturan terpisah | Pemeriksaan diarahkan ke berkas khusus Apache di /etc/php/8.3/apache2/conf.d/99-hardening.ini |
| Perintah curl 8.5.0 gagal menampilkan informasi versi TLS dan cipher | Versi curl 8.5.0 belum mendukung opsi tampilan variabel tersebut | Pengujian dialihkan memakai OpenSSL s_client hingga TLS 1.3 dan validasi sertifikat terkonfirmasi OK |

## BAB III PENUTUP

### 3.1 Kesimpulan

Berdasarkan perancangan, pembangunan, pengamanan, dan pemeriksaan yang telah dilakukan, dapat ditarik tiga kesimpulan utama:

1. Web server berbasis LAMP (Apache 2.4.58, PHP 8.3.6 via mod_php, dan MariaDB 10.11.14) berhasil dibangun pada Ubuntu Server 24.04.5 LTS di dalam Oracle VirtualBox (2 vCPU, RAM 1536 MB, disk virtual 25 GB dengan ruang sistem root 12 GB, jaringan NAT 10.0.2.15/24). Layanan berjalan melalui VirtualHost webserver-project.test yang memisahkan folder publik aplikasi (/var/www/webserver-project/public), memuat tujuh berkas PHP dan tiga tabel basis data, serta dapat diakses dari laptop host via /etc/hosts dan NAT port forwarding.
2. Pengamanan berlapis telah diterapkan meliputi pemisahan akun non-root cahya dan izin berkas ketat (750/640), SSH khusus kunci publik tanpa login root maupun sandi, firewall UFW (tolak masuk bawaan, SSH khusus 10.0.2.2, web 80/443 terbuka, tanpa pembukaan port 3306), Fail2ban dengan dua jail aktif, pengalihan HTTP ke HTTPS TLS 1.3 beserta header keamanan dan cookie sesi aman, pengaturan keamanan PHP Apache, serta pembatasan MariaDB khusus lokal dengan hak akses minimal bagi webapp@localhost.
3. Pemeriksaan memastikan seluruh layanan inti berstatus active saat dicek, pengalihan HTTP 301 dan HTTPS 303 berjalan baik, swap server tetap kosong, dan tiga kendala teknis berhasil diselesaikan. Keterbatasan RAM host (3,3 GiB) menuntut pembatasan memori VM, sementara pengujian lanjutan (simulasi serangan aktif, uji alur browser penuh, uji hak antarperan, audit kode, dan akses jaringan luar) dicatat belum dilakukan pada tahap ini.

### 3.2 Saran

Beberapa langkah penyempurnaan yang disarankan untuk pengembangan selanjutnya adalah:

1. Mengisi kolom Host IP pada aturan port forwarding SSH VirtualBox (port 2222) ke 127.0.0.1 agar pembatasan akses di laptop host setara dengan HTTP dan HTTPS.
2. Menjalankan pengujian aktif dan negatif lanjutan, termasuk uji login dan olah data lengkap di browser, uji pembatasan antarperan (RBAC), uji CSRF dan rate limiting, simulasi pemblokiran Fail2ban, uji penolakan SSH/firewall/database, serta audit kode sumber.
3. Menyesuaikan konfigurasi ke standar produksi jika layanan akan dibuka ke publik, yaitu memperpanjang HSTS minimal satu tahun, memakai sertifikat resmi dari otoritas tepercaya, serta mempersempit hak sudo akun cahya.
4. Memperbarui catatan konfigurasi setiap kali terjadi perubahan aturan server atau penambahan skenario pengujian.

## BAGIAN AKHIR

### Daftar Pustaka

Penulisan judul jurnal dan nomor volume dicetak miring pada tahap pemformatan akhir dokumen sesuai gaya APA 7th Edition.

Hartanto, A., Huizen, L. M., Daru, A. F., & Surono. (2026). Penerapan hardening server Linux untuk meningkatkan keamanan sistem messaging IoT. Jurnal Transformatika, 23(2), 220-237. https://doi.org/10.26623/transformatika.v23i2.13776

Romadhan, H., & Mansur. (2026). Sistem informasi pembayaran pendidikan berbasis web menggunakan keamanan role-based access control. Sistemasi: Jurnal Sistem Informasi, 15(2), 614-627. https://doi.org/10.32520/stmsi.v15i2.5920

Tarasiuk, S., Traczuk, D., Szczepaniuk, K., Stoń, P., & Smołka, J. (2024). Performance evaluation of designated containerization and virtualization solutions using a synthetic benchmark. Journal of Computer Sciences Institute, 32, 157-162. https://doi.org/10.35784/jcsi.6231

Triyason, T. (2026). THAISE: A web security assessment framework and empirical study of 126 Thai higher education institutions. ECTI Transactions on Computer and Information Technology, 20(3), 539-549. https://doi.org/10.37936/ecti-cit.2026203.267289
