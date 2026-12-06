---
judul: "Implementasi & Securing Web Server pada Lingkungan Virtual"
mata_kuliah: "Sistem Operasi"
standar_sitasi: "APA 7th Edition"
status_dokumen: "Draf Lengkap (Selesai Diaudit - Menunggu Tinjauan Akhir Pengguna)"
terakhir_diperbarui: "2026-12-06"
---

# Implementasi & Securing Web Server pada Lingkungan Virtual

<!-- Catatan: Kerangka heading di bawah ini sinkron dengan docs/02-struktur-laporan.md
     (DEC-002 dan DEC-008). Penulisan dilakukan satu subbab dalam satu waktu
     mengikuti DEC-007, DEC-009, dan DEC-010 (bebas simbol Markdown inline/em-dash/en-dash/titik koma,
     tanpa rujukan nomor bab/subbab dalam narasi, dan memakai placeholder Gambar X.Y). -->

## BAGIAN DEPAN

### Cover

LAPORAN PROYEK MATA KULIAH SISTEM OPERASI

IMPLEMENTASI & SECURING WEB SERVER PADA LINGKUNGAN VIRTUAL

![Logo Universitas Bina Sarana Informatika](../evidence/assets/logo-ubsi.png)

Disusun Oleh:

| Nama Lengkap | NIM |
| :--- | :--- |
| Farid Muhammad Firdaus | 19240207 |
| Muhamad Zuhri Cahya S | 19240332 |
| Mega Puspitasari | 19240705 |
| Yiesha Zauharoh Qolbi S | 19242300 |
| Najmi Daffa Rizky | 19230184 |

Kelas: 19.5B.15
Dosen Pengampu: Diah Wijayanti, M.Kom

PROGRAM STUDI SISTEM INFORMASI
FAKULTAS TEKNIK & INFORMATIKA
UNIVERSITAS BINA SARANA INFORMATIKA
KAMPUS KABUPATEN KARAWANG CABANG CIKAMPEK
2026

### Kata Pengantar

Puji syukur penulis panjatkan ke hadirat Tuhan Yang Maha Esa karena atas rahmat dan karunia-Nya, laporan proyek mata kuliah Sistem Operasi berjudul "Implementasi & Securing Web Server pada Lingkungan Virtual" dapat diselesaikan tepat waktu. Laporan ini disusun untuk mendokumentasikan perancangan, implementasi layanan web server pada sistem operasi Linux di lingkungan virtual, penerapan pengamanan berlapis, serta hasil verifikasi dan evaluasi konfigurasi sistem.

Penyusunan laporan ini tidak terlepas dari bimbingan, dukungan, dan kerja sama berbagai pihak. Oleh karena itu, penulis menyampaikan terima kasih kepada:

1. Ibu Diah Wijayanti, M.Kom selaku dosen pengampu mata kuliah Sistem Operasi atas arahan dan ilmu yang diberikan selama perkuliahan.
2. Seluruh anggota kelompok pada kelas 19.5B.15 atas kontribusi dan kerja sama selama pelaksanaan proyek serta penyusunan laporan.
3. Pihak Program Studi Sistem Informasi, Fakultas Teknik & Informatika, Universitas Bina Sarana Informatika Kampus Kabupaten Karawang Cabang Cikampek beserta seluruh pihak yang telah membantu kelancaran kegiatan ini.

Penulis menyadari bahwa laporan ini masih memiliki keterbatasan dalam cakupan pengujian maupun penyusunan teknis. Oleh karena itu, kritik dan saran yang membangun sangat diharapkan demi penyempurnaan di masa mendatang. Semoga laporan ini dapat memberikan manfaat sebagai bahan pembelajaran mengenai administrasi dan pengamanan web server berbasis Linux.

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

BAGIAN AKHIR
Daftar Pustaka
Lampiran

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
Gambar 2.12 Ringkasan Output Verifikasi Layanan dan Keamanan pada Mesin Virtual

## BAB I PENDAHULUAN

### 1.1 Latar Belakang Masalah

Layanan aplikasi berbasis web, mulai dari situs informasi hingga sistem pengelolaan data internal, memerlukan web server yang stabil untuk melayani permintaan HTTP (Hypertext Transfer Protocol) dan HTTPS (Hypertext Transfer Protocol Secure). Dalam model client-server, web server berada di garda depan untuk menerima permintaan klien, meneruskannya ke lapisan aplikasi dan basis data, lalu mengirimkan kembali hasilnya. Posisi ini membuat pengelolaan web server tidak berhenti pada tahap instalasi hingga halaman web dapat dibuka. Administrator tetap perlu menata sistem operasi, akses jaringan, konfigurasi layanan, serta keamanan aplikasi dan basis data agar server tetap aman saat dioperasikan.

Menguji konfigurasi server secara langsung pada mesin utama atau lingkungan produksi berisiko merusak pengaturan sistem yang sudah berjalan. Untuk menghindari risiko tersebut, implementasi dan pengujian sering dilakukan pada lingkungan virtual. Melalui virtualisasi berbasis Type-2 hypervisor, mesin virtual menjalankan spesifikasi perangkat keras virtual dan sistem operasi guest tersendiri yang terpisah dari sistem operasi host (Tarasiuk et al., 2024). Pengujian sintetis Tarasiuk et al. (2024) mencatat bahwa kinerja prosesor pada hypervisor tipe-2 tetap bersaing dengan kontainer, meskipun pada VirtualBox tercatat overhead throughput memori RAM yang lebih tinggi dibandingkan kontainer maupun hypervisor lain yang diuji. Pemisahan lingkungan sistem operasi ini memudahkan percobaan konfigurasi jaringan dan pengamanan server dalam pembelajaran Sistem Operasi tanpa mengganggu sistem utama.

Meskipun berjalan di dalam mesin virtual, sistem operasi guest tetap menghadapi ancaman apabila dibiarkan memakai konfigurasi bawaan. Hartanto et al. (2026) menjelaskan bahwa server Linux dengan pengaturan default umumnya masih membuka beberapa port yang tidak diperlukan, mengizinkan login root secara langsung, belum membatasi percobaan autentikasi, serta belum dilengkapi pemantauan dan respons pemblokiran aktif berbasis log. Celah tersebut memudahkan serangan pemindaian port, brute force pada layanan SSH (Secure Shell), hingga eskalasi hak akses. Melalui eksperimen pada server Linux di lingkungan virtual, Hartanto et al. (2026) menunjukkan bahwa langkah hardening pada sistem operasi, pembatasan hak akses pengguna, pengaturan SSH, firewall, dan sistem pencegahan intrusi mampu mengurangi jumlah port terbuka serta menghentikan percobaan brute force dengan tambahan waktu respons koneksi SSH yang masih wajar.

Di atas lapisan sistem operasi, celah keamanan juga kerap muncul pada konfigurasi protokol web dan aplikasi. Penelitian Triyason (2026) terhadap 126 situs perguruan tinggi di Thailand menemukan bahwa kekuatan pada lapisan transportasi TLS (Transport Layer Security) sering menutupi kelemahan signifikan pada konfigurasi header respons HTTP. Seluruh situs yang diteliti sudah mendukung versi TLS yang layak, tetapi mayoritas masih gagal menerapkan Content Security Policy atau CSP (92,1%), HTTP Strict Transport Security atau HSTS (75,4%), dan header X-Content-Type-Options (74,6%), sementara kegagalan atribut Secure dan HttpOnly pada cookie sesi ditemukan pada 40,5% situs. Temuan tersebut mengindikasikan bahwa postur keamanan web cenderung lebih bergantung pada praktik konfigurasi yang disengaja daripada besarnya sumber daya institusi (Triyason, 2026). Pada sisi aplikasi web yang digunakan oleh beberapa jenis pengguna, proses autentikasi login saja juga belum cukup melindungi data. Romadhan dan Mansur (2026) menekankan pentingnya penerapan RBAC (Role-Based Access Control) langsung di sisi server agar setiap permintaan diverifikasi sesuai perannya sebelum mencapai logika bisnis dan basis data, serta merekomendasikan penambahan pencatatan audit log untuk memperkuat deteksi anomali keamanan.

Berbagai celah dari tingkat sistem operasi hingga aplikasi memperlihatkan bahwa pengamanan web server tidak memadai apabila hanya diterapkan pada satu lapisan. Atas dasar tersebut, proyek mata kuliah Sistem Operasi berjudul "Implementasi & Securing Web Server pada Lingkungan Virtual" dilaksanakan untuk membangun web server dan aplikasi manajemen pengguna di dalam mesin virtual, menerapkan pengamanan berlapis pada sistem operasi, jaringan, layanan HTTPS, PHP, dan basis data, kemudian memverifikasi serta mengevaluasi kondisi konfigurasi dan layanan secara ringkas dan objektif.

### 1.2 Rumusan Masalah

Berdasarkan latar belakang yang telah diuraikan, rumusan masalah dalam proyek ini disusun sebagai berikut:

1. Bagaimana merancang dan mengimplementasikan layanan web server beserta aplikasi manajemen pengguna pada lingkungan virtual agar dapat diakses melalui jaringan lokal?
2. Bagaimana menerapkan pengamanan berlapis pada server virtual tersebut dari tingkat sistem operasi, akses jaringan, protokol HTTPS, hingga konfigurasi PHP dan basis data?
3. Bagaimana hasil verifikasi fungsional, keamanan konfigurasi, serta evaluasi ringkas terhadap kondisi dan kendala pada web server yang diimplementasikan?

### 1.3 Tujuan

Berdasarkan rumusan masalah yang ditetapkan, tujuan dari pelaksanaan proyek ini adalah:

1. Merancang dan mengimplementasikan layanan web server beserta aplikasi manajemen pengguna pada lingkungan virtual sehingga dapat berjalan dan diakses melalui jaringan lokal.
2. Menerapkan pengamanan berlapis pada server virtual yang mencakup sistem operasi, akses jaringan, protokol HTTPS beserta security headers, serta penguatan konfigurasi PHP dan basis data.
3. Memverifikasi aspek fungsional dan keamanan inti secara ringkas serta mengevaluasi kondisi sumber daya dan kendala teknis pada web server yang dibangun.

### 1.4 Metode

Pelaksanaan proyek ini menggabungkan studi literatur, praktik langsung pada lingkungan virtual, serta observasi terhadap keluaran terminal mengenai status layanan, konfigurasi aktif, dan respons sistem. Pendekatan tersebut dijalankan secara bertahap agar perancangan, implementasi, pengamanan, dan evaluasi saling terhubung, sejalan dengan tahapan pengembangan sistem web terstruktur yang meliputi analisis kebutuhan, perancangan, implementasi, pengujian, dan pemeliharaan (Romadhan & Mansur, 2026).

Tahapan kerja yang ditempuh dalam proyek ini meliputi:

1. Studi literatur dan pengumpulan acuan. Tahap ini difokuskan pada penelusuran artikel jurnal ilmiah dan dokumentasi teknis resmi mengenai sistem operasi Linux, virtualisasi, layanan web server, keamanan server, serta pengendalian akses aplikasi. Hasil kajian tersebut menjadi landasan teori sekaligus rujukan praktik pengamanan sistem.
2. Analisis kebutuhan dan perancangan sistem. Pada tahap ini ditetapkan kebutuhan fungsional dan nonfungsional sistem, rancangan arsitektur jaringan pada mesin virtual, serta alur kerja antarkomponen layanan sebelum tahap instalasi dijalankan.
3. Penyiapan lingkungan virtual dan implementasi web server. Pelaksanaan teknis diawali dengan menyiapkan mesin virtual Ubuntu Server pada hypervisor, lalu dilanjutkan dengan instalasi dan konfigurasi web server Apache, lingkungan eksekusi PHP, basis data MariaDB, serta penempatan aplikasi web agar dapat diakses melalui jaringan lokal.
4. Penerapan pengamanan berlapis. Setelah layanan dasar berjalan, konfigurasi keamanan diterapkan bertahap pada akun dan hak akses sistem, konfigurasi SSH, UFW (Uncomplicated Firewall), layanan Fail2ban, enkripsi HTTPS beserta HTTP security headers, serta penguatan konfigurasi PHP dan hak akses basis data.
5. Verifikasi konfigurasi dan evaluasi ringkas. Lingkungan server yang telah diamankan diperiksa melalui keluaran terminal secara langsung pada mesin host dan guest untuk memverifikasi status layanan, respons HTTP dan HTTPS, validasi sertifikat, aturan firewall, konfigurasi efektif SSH, status jail Fail2ban, berkas penguatan PHP dan MariaDB, serta hak akses akun basis data. Tahap ini juga mencakup evaluasi ringkas kondisi sumber daya sistem dan pencatatan kendala nyata beserta penanganannya.
6. Dokumentasi dan pelaporan. Seluruh catatan hasil pemeriksaan keluaran terminal yang telah disanitasi dari data sensitif seperti kata sandi, hash kredensial, token, maupun nilai cookie sesi dihimpun sebagai dasar penyusunan laporan, dengan menyampaikan secara jujur cakupan yang telah diperiksa serta batasan pengujian yang belum dilakukan.

### 1.5 Analisis Sistem

Sebelum masuk ke tahap perancangan dan instalasi layanan, kondisi lingkungan kerja proyek dipetakan berdasarkan catatan verifikasi keluaran terminal pada mesin host dan mesin virtual. Bagian ini merinci spesifikasi perangkat keras, daftar perangkat lunak beserta versinya, serta gambaran lingkungan jaringan yang digunakan.

#### 1.5.1 Spesifikasi Perangkat Keras

Lingkungan implementasi dijalankan di atas satu mesin fisik sebagai host yang menampung mesin virtual bernama Ubuntu-Server-Web melalui Oracle VirtualBox. Spesifikasi perangkat keras mesin host yang diperoleh dari pemeriksaan terminal dirangkum pada Tabel 1.1 dan ditampilkan pada Gambar 1.1.

Tabel 1.1 Spesifikasi Perangkat Keras Mesin Host

| Komponen | Spesifikasi Berdasarkan Pemeriksaan |
| :--- | :--- |
| Prosesor (CPU) | AMD Ryzen 3 3250U with Radeon Graphics (2 core, 4 thread, total 4 logical CPU) |
| Memori (RAM) | Total 3,3 GiB (tersedia sekitar 356 MiB saat pemeriksaan awal, 225 MiB pada tangkapan layar) |
| Ruang Swap | 6 GiB (terpakai 878 MiB hingga 910 MiB saat pemeriksaan, plus perangkat zram0 1,6G, dicatat terpisah dari RAM) |
| Perangkat Disk dan Partisi (lsblk) | SSD WDC PC SN530 SDBPNPZ-256G-1002 berkapasitas 238,5 GiB (setara SSD kelas 256 GB), partisi EFI 512 MB (/boot/efi), dan partisi root sekitar 238 GB (/) |
| Penggunaan Root Filesystem (df -h) | Partisi /dev/nvme0n1p2 berkapasitas 234G (terpakai 39G, tersedia 183G, penggunaan 18%) |

![Gambar 1.1 Spesifikasi Perangkat Keras Mesin Host pada Terminal Linux Mint](../evidence/screenshots/EV-018_bab1-5_gambar-1-1-host-specs.png)

Gambar 1.1 Spesifikasi Perangkat Keras Mesin Host pada Terminal Linux Mint

Berdasarkan Tabel 1.1, pemeriksaan perangkat blok melalui perintah lsblk pada terminal zsh host mengidentifikasi perangkat penyimpanan SSD WDC PC SN530 SDBPNPZ-256G-1002 berkapasitas 238,5 GiB (setara SSD kelas 256 GB) dengan partisi EFI 512 MB dan partisi root sekitar 238 GB. Perlu dibedakan bahwa keluaran lsblk hanya memperlihatkan struktur perangkat dan partisi, bukan tingkat pemakaian ruang filesystem, sedangkan angka penggunaan ruang partisi root /dev/nvme0n1p2 (terpakai 39G dari 234G atau 18%) diperoleh terpisah dari pemeriksaan df -h. Di sisi memori, kapasitas RAM host yang terbaca sistem operasi tergolong terbatas sebesar 3,3 GiB dengan ruang tersedia sekitar 356 MiB saat pemeriksaan awal (225 MiB pada tangkapan layar) serta pemakaian swap sebesar 878 MiB hingga 910 MiB, sehingga alokasi memori untuk mesin virtual dibatasi secara proporsional. Rincian alokasi sumber daya dan struktur penyimpanan mesin virtual Ubuntu-Server-Web disajikan pada Tabel 1.2 serta ditampilkan pada Gambar 1.2.

Tabel 1.2 Alokasi Sumber Daya Mesin Virtual Ubuntu-Server-Web

| Parameter Mesin Virtual | Alokasi Berdasarkan Pemeriksaan |
| :--- | :--- |
| Nama Mesin Virtual | Ubuntu-Server-Web (hostname guest ubuntu-web-server, status running) |
| Profil Sistem Operasi | Ubuntu Server 24.04.5 LTS (kernel Linux 6.8.0-151-generic, arsitektur x86-64, virtualisasi Oracle VirtualBox) |
| Jumlah Prosesor Virtual | 2 vCPU |
| Memori (Base Memory) | 1536 MB (terbaca sekitar 1,4 GiB pada guest) |
| Ruang Swap Guest | 2 GiB (tidak terpakai saat pemeriksaan) |
| Disk Virtual VirtualBox (VDI) | Format Normal (VDI), kapasitas virtual 25.600 MB atau 25,00 GB (ukuran aktual 6,56 GB, dynamically allocated differencing storage), status enkripsi disabled (1 disk utama dan 3 berkas differencing VDI rantai snapshot, tidak dijumlahkan sebagai kapasitas VM) |
| Struktur Disk Guest (sda 25 GB) | Partisi sda1 (1 MB), sda2 (2 GB, ext4, mount point /boot), sda3 (23 GB, LVM2_member), dan logical volume root sekitar 11,5 GB |
| Root Filesystem Guest | 12 GB (terpakai 6,1 GB, tersedia 4,6 GB, penggunaan 58% pada saat pemeriksaan) |
| Adapter Jaringan | NAT (status cable connected) |

![Gambar 1.2a Pengaturan Memori Motherboard VirtualBox](../evidence/screenshots/EV-019_bab1-5_gambar-1-2a-vbox-motherboard.png)

![Gambar 1.2b Pengaturan Prosesor VirtualBox](../evidence/screenshots/EV-020_bab1-5_gambar-1-2b-vbox-processor.png)

![Gambar 1.2c Pengaturan Penyimpanan VDI VirtualBox](../evidence/screenshots/EV-021_bab1-5_gambar-1-2c-vbox-storage.png)

Gambar 1.2 Konfigurasi Sumber Daya Mesin Virtual Ubuntu-Server-Web pada Oracle VirtualBox (Memori, Prosesor, dan Penyimpanan VDI)

Alokasi memori sebesar 1536 MB (terbaca sekitar 1,4 GiB pada sistem guest) dengan ruang swap guest 2 GiB tidak memicu pemakaian swap guest pada saat pemeriksaan. Pada sisi penyimpanan, Tabel 1.2 membedakan secara tegas empat lapisan kapasitas agar tidak terjadi kesalahan pembacaan. Disk virtual utama pada VirtualBox berformat VDI (Virtual Disk Image) memiliki kapasitas virtual 25.600 MB atau 25,00 GB (ukuran berkas aktual 6,56 GB dengan metode alokasi dinamis) dan status enkripsi disabled. Hasil pemeriksaan VBoxManage list hdds turut menampilkan tiga berkas differencing VDI yang termasuk dalam rantai snapshot dengan kapasitas virtual masing-masing 25.600 MB, tetapi keempat berkas tersebut tidak dijumlahkan sebagai kapasitas penyimpanan mesin virtual. Di dalam sistem operasi guest, disk virtual itu terbaca sebagai perangkat sda berkapasitas 25 GB yang terbagi menjadi partisi sda1 (1 MB), partisi sda2 (2 GB berformat ext4 untuk /boot), serta partisi sda3 (23 GB berstatus LVM2_member) yang menampung logical volume root sekitar 11,5 GB dengan kapasitas root filesystem 12 GB (terpakai 6,1 GB, tersedia 4,6 GB, atau 58%).

#### 1.5.2 Perangkat Lunak yang Digunakan

Implementasi web server dan pengamanan sistem pada lingkungan virtual memanfaatkan tumpukan perangkat lunak open-source di atas sistem operasi host Linux Mint. Daftar perangkat lunak beserta versi aktual hasil pemeriksaan dan peran ringkas masing-masing komponen tercantum pada Tabel 1.3.

Tabel 1.3 Daftar Perangkat Lunak yang Digunakan

| Kategori | Perangkat Lunak | Versi Pemeriksaan | Fungsi Ringkas |
| :--- | :--- | :--- | :--- |
| Sistem Operasi Host | Linux Mint (Zena) | 22.3 | Sistem operasi utama pada mesin fisik yang menjalankan VirtualBox dan klien pengujian (terminal zsh) |
| Hypervisor | Oracle VirtualBox | 7.1.18r173720 | Platform virtualisasi untuk menjalankan dan mengelola mesin virtual guest |
| Sistem Operasi Guest | Ubuntu Server (Linux 6.8.0-151-generic, x86-64) | 24.04.5 LTS | Sistem operasi server di dalam mesin virtual tempat seluruh layanan berjalan |
| Web Server | Apache | 2.4.58 Ubuntu | Melayani permintaan HTTP dan HTTPS serta mengelola konfigurasi VirtualHost |
| Runtime PHP | PHP (versi dari PHP CLI, integrasi Apache via mod_php) | 8.3.6 | Menjalankan skrip aplikasi web pada sisi server |
| Basis Data | MariaDB | 10.11.14 | Menyimpan dan mengelola basis data relasional aplikasi |
| Firewall | UFW | 0.36.2 | Mengatur kebijakan penyaringan lalu lintas jaringan pada sistem operasi guest |
| Intrusion Prevention | Fail2ban | 1.0.2 | Memantau log dan mengonfigurasi pemblokiran percobaan akses berulang |
| Administrasi Jarak Jauh | OpenSSH | 9.6p1 Ubuntu-3ubuntu13.20 | Menyediakan akses terminal terenkripsi untuk administrasi server |
| Pustaka Kriptografi | OpenSSL | 3.0.13 | Mendukung implementasi protokol TLS dan pengujian negosiasi sertifikat HTTPS |
| Klien Pengujian CLI Host | curl | 8.5.0 | Menguji respons HTTP dan pengalihan menuju HTTPS dari mesin host |
| Peramban Web Host | Brave | Terpasang pada host | Membuka tampilan antarmuka halaman login aplikasi web pada mesin host |

Seluruh perangkat lunak pada Tabel 1.3 merupakan daftar yang tercatat dari hasil pemeriksaan terminal dan tangkapan layar pada mesin host serta mesin virtual Ubuntu-Server-Web. Integrasi PHP pada Apache dijalankan menggunakan mod_php, bukan PHP-FPM, sementara nomor versi PHP 8.3.6 dicatat dari keluaran PHP CLI sehingga nilai konfigurasi PHP CLI tidak dapat diasumsikan identik dengan runtime Apache. Di sisi klien host, curl 8.5.0 dan peramban Brave digunakan untuk pengujian respons HTTP/HTTPS serta akses awal halaman login.

#### 1.5.3 Gambaran Lingkungan Implementasi

Lingkungan implementasi memisahkan mesin host Linux Mint 22.3 Zena dari sistem operasi guest Ubuntu Server 24.04.5 LTS berarsitektur x86-64 dan ber-hostname ubuntu-web-server melalui Oracle VirtualBox sebagai Type-2 hypervisor yang menyediakan spesifikasi perangkat keras virtual dan sistem operasi guest tersendiri (Tarasiuk et al., 2024). Pemisahan lingkungan tersebut memungkinkan pengujian layanan server dijalankan tanpa mengubah konfigurasi antarmuka jaringan fisik maupun layanan sistem utama pada mesin host, selain entri pemetaan domain lokal pada berkas /etc/hosts host dan penerusan port pada VirtualBox.

Komunikasi jaringan pada mesin virtual menggunakan mode adapter NAT dengan status cable connected dan memperoleh alamat IPv4 10.0.2.15/24. Agar layanan di dalam mesin virtual dapat dijangkau dari mesin host, VirtualBox menerapkan tiga aturan NAT port forwarding sesuai rincian pada Tabel 1.4 dan tampilan pada Gambar 1.3.

Tabel 1.4 Aturan NAT Port Forwarding pada Mesin Virtual Ubuntu-Server-Web

| Layanan | Alamat dan Port Host | Port Guest | Keterangan Akses |
| :--- | :--- | :--- | :--- |
| HTTP | 127.0.0.1:8080 | 80 | Akses HTTP dari loopback host menuju Apache pada guest |
| HTTPS | 127.0.0.1:8443 | 443 | Akses HTTPS dari loopback host menuju Apache pada guest |
| SSH | Port 2222 (host IP binding kosong) | 22 | Akses administrasi OpenSSH menuju guest (tidak dibatasi eksplisit ke 127.0.0.1) |

![Gambar 1.3 Pengaturan Adapter NAT dan Aturan Port Forwarding pada Oracle VirtualBox](../evidence/screenshots/EV-022_bab1-5_gambar-1-3-vbox-nat-portfwd.png)

Gambar 1.3 Pengaturan Adapter NAT dan Aturan Port Forwarding pada Oracle VirtualBox

Aturan port forwarding untuk layanan HTTP dan HTTPS pada Tabel 1.4 secara eksplisit diikat pada alamat loopback host 127.0.0.1. Berbeda dengan kedua layanan web tersebut, aturan SSH pada port host 2222 memiliki kolom host IP binding yang kosong. Dalam konfigurasi VirtualBox, binding host yang kosong berarti port 2222 tidak dibatasi secara eksplisit hanya ke alamat loopback 127.0.0.1, sehingga secara teknis akses menuju port SSH tersebut tidak dapat diklaim hanya berasal dari loopback host. Di sisi lain, seluruh pemeriksaan akses sejauh ini baru dijalankan dari mesin host sehingga pengujian akses dari perangkat atau jaringan eksternal belum dilakukan.

Untuk kebutuhan akses menggunakan nama domain lokal webserver-project.test, berkas /etc/hosts pada mesin host memuat entri 127.0.0.1 webserver-project.test, sedangkan berkas /etc/hosts pada mesin virtual guest tidak memuat entri domain tersebut. Selama pemeriksaan respons HTTP dan HTTPS dari mesin host, nama host webserver-project.test diarahkan secara eksplisit melalui pemetaan host atau opsi curl --resolve menuju layanan VirtualHost Apache dengan DocumentRoot /var/www/webserver-project/public.

## BAB II PEMBAHASAN

### 2.1 Landasan Teori

#### Sistem Operasi Linux dan Ubuntu Server

Linux merupakan sistem operasi open-source berbasis kernel modular yang banyak dipilih pada lingkungan server karena kestabilan, dukungan multi-user, kontrol izin berkas dan proses yang ketat, serta pengelolaan layanan latar belakang melalui systemd. Pemisahan kewenangan antara pengguna biasa dan akun administratif root, ditambah kemudahan pembaruan perangkat lunak secara terpusat melalui manajer paket, membantu administrator menjaga keandalan dan integritas sistem.

Ubuntu Server hadir sebagai salah satu distribusi Linux yang umum diterapkan pada kebutuhan server melalui siklus rilis LTS (Long-Term Support) dengan dukungan pembaruan keamanan jangka panjang. Pada lingkungan virtual, Ubuntu Server digunakan sebagai sistem operasi guest untuk menguji layanan jaringan dan konfigurasi pengamanan (Hartanto et al., 2026), sementara distribusi Ubuntu 22.04.4 LTS juga dijadikan acuan sistem operasi guest dalam evaluasi kinerja sintetis mesin virtual (Tarasiuk et al., 2024). Meskipun demikian, sistem operasi Linux yang dijalankan dengan pengaturan bawaan tetap rentan terhadap ancaman keamanan apabila tidak disertai pembaruan paket rutin, penonaktifan akses login root langsung, pengelolaan hak akses pengguna berbasis least privilege, serta pemantauan log sistem secara berkala (Hartanto et al., 2026).

#### Virtualisasi dan VirtualBox

Virtualisasi perangkat keras memungkinkan satu komputer fisik menjalankan beberapa mesin virtual secara bersamaan dengan membagi sumber daya prosesor, memori, penyimpanan, dan antarmuka jaringan melalui lapisan hypervisor. Secara arsitektural, hypervisor dibedakan menjadi Type-1 yang berjalan langsung di atas perangkat keras fisik dan Type-2 yang berjalan di atas sistem operasi host. Oracle VirtualBox termasuk dalam kategori Type-2 hypervisor yang menyediakan spesifikasi perangkat keras virtual serta sistem operasi guest tersendiri sehingga memberikan tingkat isolasi lingkungan yang lebih kuat dibandingkan kontainer yang berbagi pustaka dan struktur sistem operasi host (Tarasiuk et al., 2024).

Pada studi komparatif menggunakan tolok ukur sintetis terhadap hypervisor tipe-2, kontainer, dan microVM, Tarasiuk et al. (2024) menemukan bahwa VirtualBox mempertahankan kinerja komputasi CPU yang sebanding dengan kontainer dan kecepatan baca tulis disk yang kompetitif, meskipun memiliki overhead yang lebih tinggi pada throughput memori RAM. Dari sisi konektivitas, platform virtualisasi menyediakan sejumlah mode jaringan virtual, termasuk mode NAT (Network Address Translation) yang memisahkan jaringan internal mesin virtual dari jaringan luar. Akses layanan tertentu dari mesin host ke mesin virtual pada mode NAT dapat dibuka secara selektif melalui mekanisme port forwarding tanpa mengekspos seluruh antarmuka guest secara langsung.

#### Konsep Client-Server dan Web Server

Arsitektur client-server membagi peran komputasi antara klien yang mengirimkan permintaan layanan dan server yang memproses permintaan serta mengembalikan respons melalui jaringan. Dalam ekosistem web, pertukaran informasi tersebut mengikuti siklus request-response pada protokol HTTP maupun versi terenkripsinya, yaitu HTTPS yang memanfaatkan lapisan TLS untuk menjaga kerahasiaan dan keutuhan data selama transmisi.

Web server berperan menerima koneksi jaringan, memetakan nama domain atau alamat tujuan ke direktori berkas yang sesuai melalui mekanisme Virtual Host, lalu menyajikan konten statis atau meneruskan pemrosesan konten dinamis ke lapisan aplikasi. Pada arsitektur aplikasi web berlapis, lapisan layanan web meneruskan permintaan ke lapisan pemrosesan aplikasi, validasi otorisasi, dan basis data sebelum mengembalikan hasil ke klien (Romadhan & Mansur, 2026). Selain mengirimkan badan halaman web, respons HTTP turut menyertakan baris header keamanan dan pengaturan atribut cookie sesi untuk mengarahkan perilaku pengamanan pada peramban klien (Triyason, 2026), di samping pengaturan pengendalian tembolok bagi halaman dinamis.

#### Apache, PHP, dan MariaDB

Apache HTTP Server adalah perangkat lunak web server open-source berarsitektur modular yang memungkinkan administrator mengaktifkan fitur sesuai kebutuhan, seperti dukungan enkripsi SSL/TLS, pengaturan header respons HTTP, dan penulisan ulang alamat URL. Untuk menangani konten web dinamis, Apache dapat diintegrasikan dengan PHP sebagai bahasa pemrograman sisi server yang mengelola logika bisnis, validasi masukan pengguna, siklus sesi, dan penyajian antarmuka aplikasi.

Pada lapisan penyimpanan data, MariaDB berperan sebagai RDBMS (Relational Database Management System) open-source yang kompatibel dengan ekosistem MySQL untuk menyimpan data terstruktur secara persisten dan menjaga integritas relasi antarentitas. Gabungan Linux, Apache, MariaDB atau MySQL, dan PHP membentuk tumpukan layanan LAMP. Dalam pengembangan aplikasi web berbasis ekosistem PHP dan MySQL, pemisahan antara lapisan layanan web, lapisan autentikasi dan otorisasi, logika bisnis, serta penyimpanan basis data relasional mendukung konsistensi integritas data dan keteraturan alur pemrosesan (Romadhan & Mansur, 2026).

#### Konsep Keamanan Server

Pengamanan server berlandaskan pada pemeliharaan kerahasiaan, integritas, dan ketersediaan informasi atau prinsip CIA Triad yang diwujudkan melalui pertahanan berlapis, pembatasan hak akses minimum (least privilege), serta pengurangan permukaan serangan. Pada lapisan sistem operasi dan jaringan, hardening diterapkan dengan menutup layanan yang tidak diperlukan, menonaktifkan login root langsung pada SSH, membatasi lalu lintas masuk secara ketat melalui firewall berbasis host, dan memasang sistem pencegahan intrusi untuk memblokir alamat IP yang melakukan percobaan autentikasi gagal secara berulang (Hartanto et al., 2026). Eksperimen Hartanto et al. (2026) memperlihatkan bahwa kombinasi penguatan SSH, kebijakan default deny pada firewall, serta pemblokiran otomatis berbasis log mampu menurunkan jumlah port terbuka dan menghentikan serangan brute force dengan tambahan waktu respons koneksi SSH yang masih berada dalam batas wajar.

Pada lapisan transportasi dan respons web, enkripsi TLS modern perlu dilengkapi konfigurasi HTTP security headers agar kekuatan di tingkat transportasi tidak menutupi kelemahan pada lapisan aplikasi (Triyason, 2026). Kebijakan HTTP Strict Transport Security mencegah penurunan protokol ke koneksi tidak terenkripsi, Content Security Policy membatasi sumber konten dan eksekusi skrip guna meredam Cross-Site Scripting (XSS) serta membatasi penyematan bingkai melalui direktif frame-ancestors untuk mencegah clickjacking, sedangkan header X-Content-Type-Options mencegah peramban menafsirkan tipe konten secara keliru. Pada manajemen sesi, atribut Secure dan HttpOnly pada cookie diperlukan agar pengenal sesi hanya dikirimkan melalui kanal terenkripsi dan tidak dapat diakses oleh skrip sisi klien (Triyason, 2026).

Lapisan aplikasi dan basis data tetap membutuhkan kontrol pengamanan tersendiri karena celah logika bisnis dapat dieksploitasi meskipun kanal komunikasi sudah terenkripsi. Validasi token CSRF (Cross-Site Request Forgery) melindungi proses perubahan data dari permintaan lintas situs yang dipalsukan, sedangkan rate limiting membatasi frekuensi permintaan per akun atau alamat IP untuk meredam percobaan akses berulang. Pada sistem web multi-pengguna, Romadhan dan Mansur (2026) menunjukkan bahwa penegakan RBAC di lapisan pemrosesan server sebelum permintaan mencapai logika bisnis dan basis data relasional efektif menolak akses lintas peran. Selain itu, pembatasan hak akses akun basis data sesuai prinsip hak akses minimum memperkecil dampak apabila lapisan aplikasi disusupi, sedangkan pencatatan audit log direkomendasikan untuk memperkuat pemantauan keamanan dan deteksi anomali aktivitas pengguna (Romadhan & Mansur, 2026).

### 2.2 Analisis dan Perancangan Sistem

#### Kebutuhan Sistem

Perancangan sistem diawali dengan memetakan kebutuhan fungsional dan nonfungsional agar layanan web server serta lapisan pengamanan saling melengkapi. Dari sisi fungsional, sistem membutuhkan layanan web berbasis HTTP dan HTTPS pada domain lokal webserver-project.test dengan pengalihan otomatis dari HTTP menuju HTTPS. Layanan tersebut digunakan untuk menjalankan aplikasi web manajemen pengguna yang pada inventaris direktori public melalui perintah find ditemukan memuat tujuh berkas PHP, yaitu create.php, delete.php, edit.php, index.php, login.php, logout.php, dan profile.php, didukung penyimpanan basis data relasional webserver_db dengan tiga tabel (users, audit_logs, dan rate_limits). Selain layanan web, sistem juga membutuhkan jalur administrasi jarak jauh melalui OpenSSH agar pengelolaan server dapat dijalankan dari mesin host tanpa bergantung pada konsol grafis mesin virtual.

Pada tingkat logika aplikasi multiperan, rancangan keamanan web menuntut autentikasi sebelum mengakses halaman terproteksi, penegakan pemisahan kewenangan berbasis peran (RBAC) di sisi server, serta pencatatan aktivitas keamanan (audit logging) untuk memperkuat pemantauan anomali (Romadhan & Mansur, 2026). Di samping kedua mekanisme tersebut, rancangan aplikasi juga mempertimbangkan perlindungan terhadap manipulasi permintaan lintas situs (CSRF) dan pembatasan frekuensi permintaan (rate limiting) guna menekan penyalahgunaan formulir serta percobaan akses berulang. Apabila antarmuka manajemen menyediakan informasi kelengkapan kata sandi akun, prinsip kerahasiaan kredensial mensyaratkan tampilan tersebut terbatas pada indikator biner apakah kata sandi sudah terpasang atau belum, tanpa pernah menampilkan kata sandi teks biasa maupun nilai hash kriptografisnya. Secara transparan, pemeriksaan teknis pada tahap proyek ini baru memverifikasi tujuh berkas PHP yang ditemukan di direktori public, respons pengalihan 303 ke login.php bagi akses tanpa sesi, metadata skema tiga tabel pada INFORMATION_SCHEMA, serta hak akses akun basis data, sedangkan audit kode sumber, uji akses negatif RBAC, uji aktif CSRF, uji rate limiting melalui percobaan login gagal berulang, dan pengujian audit logging end-to-end belum dilakukan sehingga tetap dicatat sebagai keterbatasan verifikasi.

Dari sisi nonfungsional, sistem harus berjalan dalam lingkungan mesin virtual yang terisolasi secara sistem operasi dengan konsumsi memori terkendali, mengingat kapasitas RAM host yang terbatas sebesar 3,3 GiB serta karakteristik overhead throughput memori pada VirtualBox (Tarasiuk et al., 2024). Keamanan dirancang secara berlapis mulai dari penguatan sistem operasi guest, pembatasan akun non-root, konfigurasi SSH tanpa kata sandi, penyaringan lalu lintas melalui firewall berbasis host, dan pemantauan intrusi otomatis dengan Fail2ban (Hartanto et al., 2026). Pada lapisan protokol dan respons web, rancangan mewajibkan enkripsi HTTPS dengan validasi sertifikat dari sisi host, penerapan HTTP security headers, perlindungan atribut cookie sesi (Triyason, 2026), serta penguatan konfigurasi PHP Apache dan pembatasan hak akses akun basis data MariaDB sesuai prinsip hak akses minimum.

#### Arsitektur Sistem

Sistem dirancang memakai arsitektur berlapis yang memisahkan mesin host Linux Mint 22.3 Zena dari sistem operasi guest Ubuntu Server 24.04.5 LTS melalui Oracle VirtualBox, lalu membagi komponen jaringan, sistem operasi, web server, aplikasi, dan basis data ke dalam batas tanggung jawab yang tegas. Pemetaan kelima lapisan arsitektur beserta peran dan kontrol keamanannya disajikan pada Tabel 2.1 serta divisualisasikan pada Gambar 2.1.

Tabel 2.1 Pemetaan Lapisan Arsitektur dan Komponen Layanan Sistem

| Lapisan | Komponen Utama | Peran dan Kontrol Keamanan |
| :--- | :--- | :--- |
| Klien dan Host | Peramban web, klien CLI curl 8.5.0, OpenSSL host, dan berkas /etc/hosts host | Berkas /etc/hosts host memetakan webserver-project.test ke 127.0.0.1. Klien web mengakses 127.0.0.1:8080 (HTTP) dan 127.0.0.1:8443 (HTTPS), sedangkan klien SSH terhubung melalui port host 2222 secara terpisah |
| Virtualisasi dan Jaringan | Oracle VirtualBox 7.1.18r173720, adapter NAT (10.0.2.15/24), NAT port forwarding | Memisahkan lingkungan sistem operasi guest dari host serta meneruskan 127.0.0.1:8080 ke guest 80, 127.0.0.1:8443 ke guest 443, dan port host 2222 (host IP binding kosong) ke guest 22 |
| Sistem Operasi dan Perimeter Guest | Ubuntu Server 24.04.5 LTS (x86-64), akun cahya, OpenSSH, UFW, Fail2ban | Menyaring lalu lintas masuk lewat UFW (default incoming deny), membatasi SSH ke kunci publik bagi akun cahya, memisahkan izin berkas web, dan mengaktifkan jail sshd serta apache-auth pada Fail2ban |
| Web Server dan Aplikasi | Apache 2.4.58 Ubuntu (mpm_prefork, mod_php), VirtualHost webserver-project.test, PHP 8.3.6 | Menetapkan DocumentRoot aplikasi khusus ke /var/www/webserver-project/public, menegakkan redirect HTTPS 301, sertifikat TLS, HTTP security headers, cookie sesi aman, dan berkas 99-hardening.ini |
| Basis Data Relasional | MariaDB 10.11.14 (127.0.0.1:3306), basis data webserver_db, akun webapp@localhost | Membatasi binding koneksi basis data hanya ke loopback guest, menerapkan berkas 60-hardening.cnf, dan membatasi hak akses akun webapp@localhost per tabel (audit_logs hanya SELECT dan INSERT) |

![Gambar 2.1 Diagram Arsitektur Berlapis dan Topologi Jaringan Virtual Web Server](../evidence/diagrams/gambar-2-1-arsitektur-topologi.png)

Gambar 2.1 Diagram Arsitektur Berlapis dan Topologi Jaringan Virtual Web Server

Pada lapisan web server, rancangan memisahkan DocumentRoot VirtualHost aplikasi (/var/www/webserver-project/public) dari DocumentRoot bawaan Apache (/var/www/html) maupun dari subdirektori internal proyek seperti config, src, database, tests, docs, deploy, dan scripts. Pemisahan ini dimaksudkan agar berkas konfigurasi seperti config/database.php tidak dapat diminta langsung melalui URL. Pada lapisan basis data, MariaDB hanya diikat ke alamat loopback guest 127.0.0.1:3306 sehingga tidak menerima koneksi melalui alamat jaringan guest dari binding tersebut.

#### Alur Kerja dan Komponen Layanan

Interaksi antarkomponen layanan terbagi menjadi dua alur operasional, yaitu alur permintaan layanan web dan alur administrasi jarak jauh. Alur pemrosesan permintaan web dari klien pada mesin host hingga respons diterima kembali berlangsung melalui tahapan berikut sebagaimana diilustrasikan pada Gambar 2.2:

1. Klien pada mesin host mengirimkan permintaan HTTP ke webserver-project.test melalui 127.0.0.1:8080, lalu VirtualBox meneruskannya ke port 80 guest. Lalu lintas melewati izin HTTP 80/tcp pada UFW menuju VirtualHost HTTP Apache yang mengembalikan status 301 Moved Permanently ke alamat https://webserver-project.test:8443/.
2. Klien membuka koneksi terenkripsi HTTPS ke 127.0.0.1:8443 yang diteruskan melalui NAT port forwarding ke port 443 guest dan diterima VirtualHost HTTPS Apache setelah melewati aturan HTTPS 443/tcp pada UFW. Pada pengujian koneksi terbaru dengan OpenSSL, negosiasi menggunakan protokol TLS 1.3 dan sertifikat server diverifikasi berhasil terhadap trust store host.
3. Apache memproses skrip PHP pada subdirektori public menggunakan modul mod_php dengan pengaturan keamanan SAPI (Server Application Programming Interface) Apache. Apabila klien belum memiliki sesi terautentikasi, layanan mengembalikan respons 303 See Other menuju login.php?next=index.php disertai pengiriman cookie sesi beratribut Secure, HttpOnly, dan SameSite=Lax.
4. Untuk operasi data aplikasi yang melibatkan pengguna, batas percobaan, maupun pencatatan audit, komunikasi ke MariaDB diarahkan secara lokal melalui 127.0.0.1:3306 menggunakan akun aplikasi webapp@localhost dengan hak akses terbatas per tabel. Pemisahan antara lapisan web, verifikasi kewenangan di sisi server, dan penyimpanan basis data relasional tersebut selaras dengan pola arsitektur aplikasi web berlapis berbasis RBAC yang dikaji oleh Romadhan dan Mansur (2026).
5. Respons HTTP dikirim kembali ke klien disertai penguatan header keamanan pada lapisan aplikasi guna melengkapi enkripsi TLS (Triyason, 2026), meliputi Content-Security-Policy, X-Content-Type-Options, Strict-Transport-Security tahap laboratorium, X-Frame-Options, Referrer-Policy, dan Permissions-Policy, ditambah pengaturan Cache-Control dan Pragma untuk halaman dinamis serta header Server tanpa nomor versi.

![Gambar 2.2 Diagram Alur Pemrosesan Permintaan Layanan Web dan Administrasi Jarak Jauh](../evidence/diagrams/gambar-2-2-alur-kerja-layanan.png)

Gambar 2.2 Diagram Alur Pemrosesan Permintaan Layanan Web dan Administrasi Jarak Jauh

Untuk kebutuhan pemeliharaan sistem, alur administrasi jarak jauh dipisahkan dari jalur layanan web. Administrator mengakses layanan OpenSSH melalui port host 2222 yang diteruskan NAT port forwarding VirtualBox ke port 22 guest tanpa bergantung pada pemetaan /etc/hosts. Di dalam guest, lalu lintas SSH disaring oleh UFW yang hanya mengizinkan sumber IPv4 dari alamat gateway NAT 10.0.2.2, dipantau oleh jail sshd pada Fail2ban, serta dibatasi pada autentikasi kunci publik bagi akun non-root cahya sesuai prinsip pengurangan permukaan serangan (Hartanto et al., 2026).

### 2.3 Implementasi Web Server

#### Persiapan Ubuntu Server

Tahap implementasi dimulai dengan menyiapkan mesin virtual Ubuntu-Server-Web pada Oracle VirtualBox 7.1.18r173720 menggunakan sistem operasi Ubuntu Server 24.04.5 LTS berkernel Linux 6.8.0-151-generic, arsitektur x86-64, dan hostname ubuntu-web-server. Alokasi sumber daya guest ditetapkan sebesar 2 vCPU dan memori 1536 MB (terbaca sekitar 1,4 GiB pada sistem guest) disertai ruang swap guest sebesar 2 GiB yang tidak terpakai saat pemeriksaan. Pada sisi penyimpanan, mesin virtual memakai disk virtual utama VDI berkapasitas virtual 25.600 MB atau 25 GB (status enkripsi disabled, disertai tiga berkas differencing VDI rantai snapshot yang tidak dijumlahkan sebagai kapasitas VM). Di dalam guest, disk sda 25 GB dipartisi menjadi sda1 (1 MB), sda2 (2 GB berformat ext4 pada /boot), dan sda3 (23 GB berstatus LVM2_member) yang memuat logical volume root sekitar 11,5 GB serta root filesystem 12 GB dengan pemakaian 6,1 GB dan ruang tersedia 4,6 GB (58%).

Antarmuka jaringan mesin virtual dikonfigurasi dalam mode NAT dengan status cable connected dan memperoleh alamat IPv4 10.0.2.15/24. Konektivitas dari mesin host menuju layanan di dalam guest dibuka melalui tiga aturan NAT port forwarding, yaitu 127.0.0.1:8080 ke port 80 guest untuk HTTP, 127.0.0.1:8443 ke port 443 guest untuk HTTPS, serta port 2222 host dengan host IP binding kosong menuju port 22 guest untuk SSH. Agar layanan web dapat diakses memakai domain lokal webserver-project.test dari mesin host, berkas /etc/hosts pada host memuat entri 127.0.0.1 webserver-project.test, sementara /etc/hosts pada guest dibiarkan tanpa entri domain tersebut. Hasil verifikasi alamat IP guest dan pemetaan domain lokal pada host ditampilkan pada Gambar 2.3.

![Gambar 2.3 Verifikasi Alamat IP Mesin Virtual Guest dan Pemetaan Domain Lokal pada Host](../evidence/screenshots/EV-023_bab2-3_gambar-2-3-guest-ip-hosts.png)

Gambar 2.3 Verifikasi Alamat IP Mesin Virtual Guest dan Pemetaan Domain Lokal pada Host

#### Instalasi dan Konfigurasi Apache

Layanan web server dibangun menggunakan Apache 2.4.58 Ubuntu pada sistem operasi Ubuntu Server. Hasil pemeriksaan layanan menunjukkan bahwa apache2 berstatus active pada saat pemeriksaan, mendengarkan koneksi pada seluruh antarmuka guest di port 80 dan port 443, serta menjalankan proses kerja menggunakan user dan group www-data. Mekanisme pemrosesan koneksi memakai MPM (Multi-Processing Module) mpm_prefork yang berpasangan dengan integrasi mod_php untuk mengeksekusi skrip PHP, bukan PHP-FPM.

Untuk mendukung layanan aplikasi dinamis dan kebutuhan keamanan dasar, empat modul Apache teramati aktif pada pemeriksaan, yaitu headers, php, rewrite, dan ssl. Validasi sintaks konfigurasi melalui perintah apache2ctl configtest menghasilkan status Syntax OK. Perlu dicatat bahwa hasil Syntax OK hanya memastikan ketiadaan galat sintaks konfigurasi dan tidak berarti seluruh konfigurasi Apache telah diaudit. Pemeriksaan status layanan, modul aktif, dan validasi sintaks Apache ditampilkan pada Gambar 2.4.

![Gambar 2.4 Status Layanan Apache2, Modul Aktif, dan Validasi Konfigurasi pada Ubuntu Server](../evidence/screenshots/EV-024_bab2-3_gambar-2-4-apache-status.png)

Gambar 2.4 Status Layanan Apache2, Modul Aktif, dan Validasi Konfigurasi pada Ubuntu Server

Pada tingkat konfigurasi situs, Main DocumentRoot bawaan Apache tetap berada pada /var/www/html, sedangkan VirtualHost untuk domain webserver-project.test didefinisikan secara terpisah pada berkas /etc/apache2/sites-enabled/webserver-project.conf (port 80) dan /etc/apache2/sites-enabled/webserver-project-ssl.conf (port 443) dengan DocumentRoot aplikasi mengarah ke direktori /var/www/webserver-project/public. Penempatan DocumentRoot aplikasi pada subdirektori public bertujuan memisahkan berkas publik aplikasi dari Main DocumentRoot bawaan maupun dari berkas konfigurasi dan kode internal di luar direktori tersebut. Ringkasan konfigurasi dan hasil pemeriksaan layanan Apache disajikan pada Tabel 2.2.

Tabel 2.2 Ringkasan Hasil Pemeriksaan Layanan dan VirtualHost Apache

| Parameter Pemeriksaan | Kondisi Hasil Pemeriksaan | Keterangan |
| :--- | :--- | :--- |
| Versi dan Status Layanan | Apache 2.4.58 Ubuntu (active pada saat pemeriksaan) | Layanan web mendengarkan seluruh antarmuka guest pada port 80 dan port 443 |
| User dan Group Proses | www-data | Proses kerja Apache berjalan dengan akun non-root terbatas |
| MPM dan Integrasi PHP | mpm_prefork dan mod_php | Eksekusi PHP terintegrasi langsung pada Apache, bukan PHP-FPM |
| Modul Aktif Teramati | headers, php, rewrite, ssl | Mendukung PHP, penulisan ulang URL, enkripsi TLS, dan header keamanan |
| Main DocumentRoot Apache | /var/www/html | Direktori bawaan Apache tetap terpisah dari aplikasi proyek |
| VirtualHost HTTP Port 80 | webserver-project.test (/etc/apache2/sites-enabled/webserver-project.conf) | Melayani permintaan awal HTTP untuk pengalihan 301 menuju HTTPS |
| VirtualHost HTTPS Port 443 | webserver-project.test (/etc/apache2/sites-enabled/webserver-project-ssl.conf) | DocumentRoot aplikasi ditetapkan ke /var/www/webserver-project/public |
| Validasi Sintaks Konfigurasi | apache2ctl configtest (Syntax OK) | Validasi sintaks lulus tanpa galat (bukan audit penuh seluruh konfigurasi Apache) |
| Respons Pengalihan HTTP Port 8080 | HTTP=301 menuju https://webserver-project.test:8443/ | Permintaan HTTP dialihkan permanen ke kanal terenkripsi pada port 8443 |

Pemeriksaan respons awal dari mesin host menggunakan curl 8.5.0 terhadap permintaan HTTP melalui port 8080 mengonfirmasi bahwa Apache mengembalikan kode status aktual 301 Moved Permanently menuju alamat https://webserver-project.test:8443/ sebagaimana ditampilkan pada Gambar 2.5. Selain itu, header respons Server hanya menampilkan Apache tanpa menyertakan informasi nomor versi.

![Gambar 2.5 Verifikasi Pengalihan Permanen HTTP ke HTTPS pada Layanan Apache](../evidence/screenshots/EV-025_bab2-3_gambar-2-5-http-redirect-301.png)

Gambar 2.5 Verifikasi Pengalihan Permanen HTTP ke HTTPS pada Layanan Apache

#### Integrasi PHP dan MariaDB

Pemrosesan skrip aplikasi dinamis memakai PHP versi 8.3.6 (versi teramati pada PHP CLI) yang terintegrasi ke Apache 2.4.58 Ubuntu melalui modul mod_php bersama mpm_prefork. Pada pemeriksaan lingkungan menggunakan perintah php -m di sisi CLI, modul PHP yang terdeteksi antara lain Core, PDO, pdo_mysql, mysqli, mysqlnd, session, openssl, mbstring, hash, json, sodium, Zend OPcache, serta modul standar lainnya (seperti calendar, ctype, date, exif, FFI, fileinfo, filter, ftp, gettext, iconv, libxml, pcntl, pcre, Phar, posix, random, readline, Reflection, shmop, sockets, SPL, standard, sysvmsg, sysvsem, sysvshm, tokenizer, dan zlib). Perlu dicatat bahwa nomor versi dan daftar modul tersebut berasal dari SAPI PHP CLI sehingga nilai konfigurasi maupun daftar modul PHP CLI tidak boleh disamakan secara otomatis dengan runtime SAPI Apache tanpa pemeriksaan runtime Apache tambahan.

Sebagai lapisan penyimpanan data, mesin virtual menjalankan MariaDB versi 10.11.14 yang berstatus active pada saat pemeriksaan dan hanya listening pada alamat loopback guest 127.0.0.1:3306, sehingga dari binding tersebut layanan basis data tidak menerima koneksi melalui alamat jaringan guest. Tampilan pemeriksaan versi PHP serta status layanan MariaDB diperlihatkan pada Gambar 2.6.

![Gambar 2.6 Status Layanan MariaDB dan Pemeriksaan Lingkungan PHP pada Ubuntu Server](../evidence/screenshots/EV-026_bab2-3_gambar-2-6-php-mariadb-status.png)

Gambar 2.6 Status Layanan MariaDB dan Pemeriksaan Lingkungan PHP pada Ubuntu Server

Pada sisi skema penyimpanan, pemeriksaan metadata INFORMATION_SCHEMA untuk basis data webserver_db dan konfirmasi akun aplikasi webapp@localhost mengonfirmasi struktur kolom tiga tabel utama, yakni users (8 kolom), audit_logs (10 kolom), dan rate_limits (5 kolom). Rincian struktur metadata skema basis data tersanitasi (tanpa menampilkan isi tabel users, nilai password_hash, data akun, maupun catatan audit sensitif) dirangkum pada Tabel 2.3.

Tabel 2.3 Struktur Metadata Skema Tabel Basis Data webserver_db Berdasarkan INFORMATION_SCHEMA

| Nama Tabel | Daftar Kolom, Tipe Data, dan Keterangan Batasan | Peran Fungsional pada Skema |
| :--- | :--- | :--- |
| users | id (int(11), primary key, auto_increment), nama (varchar(100), NOT NULL), email (varchar(150), NOT NULL, unique), password_hash (varchar(255), nullable), role (enum('admin','editor','user'), NOT NULL), status (enum('active','inactive'), NOT NULL), created_at (timestamp, nullable), updated_at (timestamp, nullable, on update current_timestamp()) | Menyimpan identitas pengguna, peran (admin, editor, user), status akun (active, inactive), serta kolom hash kata sandi tanpa menyimpan teks biasa |
| audit_logs | id (bigint(20) unsigned, primary key, auto_increment), occurred_at (timestamp, NOT NULL, indexed), event_type (varchar(64), NOT NULL, indexed), actor_user_id (int(11), nullable), actor_role (varchar(16), nullable), target_user_id (int(11), nullable), ip_address (varchar(45), NOT NULL), request_id (char(16), NOT NULL), outcome (enum('success','denied','failure'), NOT NULL), details_json (text, nullable) | Menyimpan jejak aktivitas keamanan (jenis kejadian, aktor, target, alamat IP, ID permintaan, status hasil, dan detail JSON) |
| rate_limits | rate_key (char(64), primary key), attempts (smallint(5) unsigned, NOT NULL), window_start (datetime, NOT NULL, indexed), locked_until (datetime, nullable), updated_at (timestamp, NOT NULL, on update current_timestamp()) | Menyimpan penghitung percobaan akses per kunci, jendela waktu, dan batas penguncian sementara |

Metadata pada Tabel 2.3 memperlihatkan kesiapan struktur relasional untuk mendukung autentikasi pengguna, pemisahan tiga peran (admin, editor, user), pencatatan audit, serta pelacakan batas percobaan. Meskipun demikian, pemeriksaan ini hanya mengonfirmasi definisi skema tabel dan belum membuktikan perilaku logika aplikasi pada saat runtime.

#### Deployment Aplikasi Web

Berkas aplikasi ditempatkan pada direktori /var/www/webserver-project dengan DocumentRoot VirtualHost diarahkan khusus ke subdirektori /var/www/webserver-project/public. Tata letak tersebut memisahkan titik masuk berkas web publik dari subdirektori internal proyek seperti config (yang menyimpan /var/www/webserver-project/config/database.php), src, database, tests, docs, deploy, dan scripts sehingga berkas konfigurasi serta kode pendukung berada di luar jangkauan permintaan HTTP langsung.

Melalui perintah find pada direktori /var/www/webserver-project/public saat pemeriksaan, terinventarisasi tujuh berkas PHP, yaitu create.php, delete.php, edit.php, index.php, login.php, logout.php, dan profile.php. Daftar tersebut merupakan hasil inventaris berkas PHP yang ditemukan di direktori public pada waktu pemeriksaan dan tidak diklaim sebagai bukti bahwa seluruh kode sumber aplikasi telah diaudit, seluruh endpoint telah diuji, maupun seluruh endpoint aplikasi telah diinventarisasi secara lengkap.

Verifikasi akses HTTPS dari mesin host menuju port 8443 dengan nama host webserver-project.test menunjukkan bahwa aplikasi telah merespons permintaan tanpa sesi melalui status 303 See Other menuju login.php?next=index.php, disertai pengiriman cookie sesi HTTPS bernama __Host-PHPSESSID dengan atribut Secure, HttpOnly, dan SameSite=Lax (nilai cookie disanitasi). Pada akses awal menggunakan peramban Brave, halaman login Manajemen Pengguna (formulir Masuk dengan kolom Email dan Password) tampil sebagaimana diperlihatkan pada Gambar 2.7, dengan indikator Not secure pada bilah alamat karena peramban Brave belum memercayai sertifikat self-issued secara bawaan (berbeda dari trust store sistem /etc/ssl/certs yang memvalidasi sertifikat pada pengujian OpenSSL dan curl). Pemeriksaan ini baru mengonfirmasi tampilan awal halaman login dan belum mencakup pengujian proses login, logout, CRUD, maupun aksesibilitas secara lengkap di peramban web.

![Gambar 2.7 Tampilan Antarmuka Halaman Login Aplikasi Web pada Peramban Brave](../evidence/screenshots/EV-027_bab2-3_gambar-2-7-browser-login.png)

Gambar 2.7 Tampilan Antarmuka Halaman Login Aplikasi Web pada Peramban Brave

### 2.4 Implementasi Keamanan Server

#### Pengamanan Akun dan Hak Akses

Pengelolaan akun pada sistem operasi guest memisahkan aktivitas administrasi harian dari akun superuser root. Akses masuk jarak jauh melalui SSH dibatasi hanya untuk akun non-root cahya sambil menonaktifkan login root langsung agar setiap tindakan administratif diawali melalui akun pengguna biasa sesuai praktik penguatan server Linux (Hartanto et al., 2026). Hasil pemeriksaan hak eskalasi menunjukkan akun cahya memiliki kewenangan sudo (ALL : ALL) ALL untuk menjalankan perintah administratif pada lingkungan laboratorium ini, yang pada skenario produksi idealnya diperketat ke perintah spesifik sesuai prinsip hak akses minimum.

Pada lapisan sistem berkas, isolasi kewenangan diterapkan antara pemilik kode (cahya) dan proses web server (www-data). Direktori utama proyek /var/www/webserver-project beserta subdirektori config, public, dan src menggunakan kepemilikan cahya:www-data dengan mode drwxr-x--- (750). Berkas konfigurasi basis data /var/www/webserver-project/config/database.php serta berkas endpoint PHP yang terlihat pada public memiliki kepemilikan cahya:www-data dan mode -rw-r----- (640), sehingga proses Apache hanya dapat membaca berkas tanpa hak tulis dan pengguna lain tidak memperoleh akses. Direktori pendukung seperti tests, docs, deploy, dan database sebagian besar dimiliki cahya:cahya, sementara direktori scripts dimiliki cahya:cahya dengan mode drwxrwxr-x (775).

#### Pengamanan SSH

Layanan OpenSSH versi 9.6p1 Ubuntu-3ubuntu13.20 tercatat berstatus active pada saat pemeriksaan dan mendengarkan koneksi pada port 22 di seluruh alamat IPv4 dan IPv6 guest (0.0.0.0:22 dan [::]:22). Karena binding mendengarkan pada seluruh antarmuka guest tersebut, layanan SSH tidak dapat dinyatakan hanya dapat diakses secara lokal semata dari hasil pemeriksaan port listening. Penguatan layanan difokuskan pada penutupan akses login root langsung, penghapusan autentikasi berbasis kata sandi, dan pembatasan akun yang diizinkan masuk agar memperkecil risiko serangan brute force (Hartanto et al., 2026). Parameter konfigurasi efektif hasil pemeriksaan perintah sshd -T dirangkum pada Tabel 2.4 dan ditampilkan pada Gambar 2.8.

Tabel 2.4 Konfigurasi Efektif Pengamanan OpenSSH Berdasarkan Pemeriksaan sshd -T

| Parameter sshd -T | Nilai Efektif | Tujuan Pengamanan |
| :--- | :--- | :--- |
| PermitRootLogin | no | Menonaktifkan akses login langsung menggunakan akun root |
| PubkeyAuthentication | yes | Mengaktifkan autentikasi berbasis pasangan kunci kriptografis |
| PasswordAuthentication | no | Menonaktifkan login berbasis kata sandi untuk menekan risiko brute force |
| KbdInteractiveAuthentication | no | Menutup metode autentikasi interaktif berbasis kata sandi atau tantangan teks |
| PermitEmptyPasswords | no | Mencegah akses menggunakan akun dengan kata sandi kosong |
| AllowTcpForwarding | no | Menonaktifkan penerusan saluran TCP melalui sesi SSH |
| AllowUsers | cahya | Membatasi akses login SSH hanya kepada akun non-root cahya |

![Gambar 2.8 Hasil Pemeriksaan Konfigurasi Efektif OpenSSH pada Ubuntu Server](../evidence/screenshots/EV-028_bab2-4_gambar-2-8-sshd-hardening.png)

Gambar 2.8 Hasil Pemeriksaan Konfigurasi Efektif OpenSSH pada Ubuntu Server

Pemeriksaan terhadap sshd -T pada Tabel 2.4 memverifikasi konfigurasi efektif yang berlaku pada daemon OpenSSH, tetapi belum berupa uji login negatif aktif dari klien penguji. Pada tingkat jaringan host, perlu dicatat bahwa aturan NAT port forwarding VirtualBox untuk SSH port 2222 memiliki host IP binding kosong sehingga tidak dibatasi secara eksplisit ke 127.0.0.1, meskipun pada sisi guest lalu lintas sumber IPv4 menuju port 22 disaring lebih lanjut oleh UFW.

#### Konfigurasi UFW

Pengamanan perimeter jaringan pada guest dijalankan menggunakan UFW versi 0.36.2 yang berstatus active pada saat pemeriksaan. Kebijakan bawaan ditetapkan pada default incoming deny, default outgoing allow, dan routed disabled agar seluruh koneksi masuk yang tidak diizinkan secara eksplisit tidak dibuka, sejalan dengan strategi pengurangan permukaan serangan jaringan pada server Linux (Hartanto et al., 2026).

Aturan yang teramati pada UFW mengizinkan lalu lintas masuk secara spesifik untuk tiga layanan, yakni SSH 22/tcp dari alamat IPv4 10.0.2.2 (gateway jaringan NAT VirtualBox), HTTP 80/tcp dari Anywhere IPv4 dan Anywhere IPv6, serta HTTPS 443/tcp dari Anywhere IPv4 dan Anywhere IPv6. Pemetaan seluruh port listening guest yang teramati beserta aturan UFW terkait disajikan pada Tabel 2.5 dan ditampilkan pada Gambar 2.9.

Tabel 2.5 Ringkasan Port Listening dan Aturan Firewall UFW pada Guest

| Layanan | Port Listening Guest | Aturan UFW Teramati | Keterangan Keamanan |
| :--- | :--- | :--- | :--- |
| OpenSSH | 0.0.0.0:22 dan [::]:22 | Diizinkan 22/tcp dari 10.0.2.2 | Listening pada seluruh alamat guest, sementara aturan UFW membatasi sumber IPv4 ke gateway NAT 10.0.2.2 |
| Apache HTTP | Seluruh antarmuka port 80 | Diizinkan 80/tcp dari Anywhere IPv4 dan Anywhere IPv6 | Melayani permintaan awal untuk pengalihan 301 menuju HTTPS |
| Apache HTTPS | Seluruh antarmuka port 443 | Diizinkan 443/tcp dari Anywhere IPv4 dan Anywhere IPv6 | Melayani trafik terenkripsi TLS menuju aplikasi web |
| MariaDB | 127.0.0.1:3306 | Tidak terdapat aturan allow UFW untuk port 3306 | Hanya listening pada loopback guest 127.0.0.1:3306 sehingga tidak menerima koneksi melalui alamat jaringan guest dari binding tersebut |
| DNS Resolver Lokal | 127.0.0.53 dan 127.0.0.54 | Tidak terdapat aturan allow UFW | Layanan resolusi nama internal guest terbatas pada alamat loopback lokal |

![Gambar 2.9 Status Firewall UFW dan Daftar Port Listening pada Ubuntu Server](../evidence/screenshots/EV-029_bab2-4_gambar-2-9-ufw-listening-ports.png)

Gambar 2.9 Status Firewall UFW dan Daftar Port Listening pada Ubuntu Server

Secara faktual, isolasi akses basis data pada Tabel 2.5 didasarkan pada kombinasi binding MariaDB yang terbatas di loopback guest 127.0.0.1:3306 dan ketiadaan aturan allow UFW untuk port 3306, bukan dengan menyatakan port 3306 tertolak oleh UFW semata berdasarkan kebijakan default deny. Selain itu, pemeriksaan ini baru memverifikasi konfigurasi daftar aturan UFW yang aktif dan belum mencakup negative firewall test maupun pengujian akses dari perangkat atau jaringan eksternal.

#### Implementasi Fail2ban

Untuk melengkapi pembatasan firewall dan konfigurasi SSH, server menjalankan Fail2ban versi 1.0.2 yang berstatus active pada saat pemeriksaan sebagai mekanisme pemantauan log dan pemblokiran otomatis terhadap percobaan akses gagal berulang (Hartanto et al., 2026). Hasil pemeriksaan menunjukkan dua jail aktif yang terkonfigurasi, yaitu sshd untuk melindungi layanan OpenSSH dan apache-auth untuk memantau kegagalan autentikasi pada layanan Apache.

Kedua jail tersebut menggunakan parameter ambang batas yang seragam, yakni maxretry sebanyak 5 kali percobaan gagal, jendela waktu pengamatan findtime selama 600 detik (10 menit), serta durasi pemblokiran bantime selama 900 detik (15 menit). Pada saat pemeriksaan dilakukan, seluruh penghitung pada kedua jail bernilai nol, yaitu current failed 0, total failed 0, current banned 0, dan total banned 0 untuk jail sshd maupun jail apache-auth. Karena tidak dilakukan simulasi serangan atau uji pemblokiran aktif, Fail2ban belum dapat dinyatakan telah terbukti memblokir serangan aktif sehingga verifikasi terbatas pada status layanan, keaktifan jail, dan nilai penghitung saat pemeriksaan sebagaimana ditampilkan pada Gambar 2.10.

![Gambar 2.10 Status Jail sshd dan apache-auth pada Layanan Fail2ban](../evidence/screenshots/EV-030_bab2-4_gambar-2-10-fail2ban-status.png)

Gambar 2.10 Status Jail sshd dan apache-auth pada Layanan Fail2ban

#### Pengamanan HTTPS dan Security Headers

Seluruh akses web diarahkan ke jalur terenkripsi melalui pengalihan aktual HTTP 301 Moved Permanently dari port host 8080 menuju https://webserver-project.test:8443/. Hasil pemeriksaan sertifikat TLS menunjukkan nilai subject dan issuer yang identik, yaitu CN=webserver-project.test dengan organisasi WebServer Project Lab, sehingga sertifikat teridentifikasi sebagai sertifikat self-issued atau self-signed. Sertifikat tersebut memuat Subject Alternative Name (SAN) berupa DNS:webserver-project.test dan IP Address:127.0.0.1 dengan masa berlaku mulai 28 November 2026 sampai 2 Maret 2029. Selain pengujian curl tanpa opsi -k pada nama host webserver-project.test, pemeriksaan terbaru menggunakan OpenSSL s_client dari mesin host ke 127.0.0.1:8443 dengan verifikasi hostname webserver-project.test terhadap trust store host /etc/ssl/certs menghasilkan Verification: OK dan Verify return code: 0 (ok), dengan protokol yang dinegosiasikan TLS 1.3 (TLSv1.3) serta cipher suite TLS_AES_256_GCM_SHA384. Hasil tersebut membuktikan protokol, cipher suite, verifikasi hostname, dan validasi sertifikat pada koneksi yang diuji saat pemeriksaan, bukan audit atas seluruh konfigurasi TLS maupun daftar seluruh protokol dan cipher yang diizinkan Apache, serta tidak mengklaim jenis alat atau otoritas sertifikat lokal tertentu.

Agar keamanan komunikasi web tidak berhenti pada enkripsi lapisan transportasi sebagaimana disoroti oleh Triyason (2026), respons HTTPS dilengkapi serangkaian HTTP security headers, pengaturan pengendalian tembolok untuk halaman dinamis, penyembunyian nomor versi pada header Server, serta atribut keamanan pada cookie sesi. Rincian negosiasi TLS, header keamanan, dan atribut cookie hasil pemeriksaan tercantum pada Tabel 2.6 dan ditampilkan pada Gambar 2.11.

Tabel 2.6 Ringkasan Negosiasi TLS, HTTP Security Headers, Pengendalian Tembolok, dan Cookie Sesi pada Respons HTTPS

| Header atau Komponen | Nilai Hasil Pemeriksaan | Fungsi Pengamanan |
| :--- | :--- | :--- |
| Negosiasi TLS (OpenSSL s_client) | TLS 1.3 (TLSv1.3), cipher TLS_AES_256_GCM_SHA384, Verification: OK, Verify return code: 0 (ok) | Membuktikan enkripsi TLS 1.3 serta validasi hostname dan sertifikat pada koneksi uji terhadap trust store host |
| X-Frame-Options | DENY | Mencegah penyematan halaman web di dalam bingkai untuk meredam clickjacking |
| X-Content-Type-Options | nosniff | Mencegah peramban menafsirkan tipe MIME konten di luar deklarasi server |
| Referrer-Policy | strict-origin-when-cross-origin | Membatasi pengiriman informasi URL perujuk saat berpindah lintas asal |
| Content-Security-Policy | default-src 'self', style-src 'self', script-src 'none', img-src 'self', form-action 'self', base-uri 'self', frame-ancestors 'none', object-src 'none' (dipisahkan titik koma pada header HTTP aktual) | Membatasi sumber konten, memblokir eksekusi skrip sisi klien guna meredam XSS, serta mencegah framing lewat frame-ancestors |
| Permissions-Policy | geolocation=(), microphone=(), camera=() | Menonaktifkan izin akses fitur peramban sensitif yang tidak diperlukan aplikasi |
| Strict-Transport-Security | max-age=300 | Menerapkan HSTS tahap laboratorium lokal selama 300 detik |
| Cache-Control dan Pragma | no-store, private dan no-cache | Mencegah penyimpanan salinan tembolok halaman dinamis sensitif |
| Server | Apache (tanpa nomor versi) | Mengurangi kebocoran informasi versi perangkat lunak web server |
| Cookie Sesi HTTPS | __Host-PHPSESSID (nilai disanitasi [REDACTED]) dengan atribut path=/, Secure, HttpOnly, dan SameSite=Lax | Memastikan pengenal sesi hanya melintas di HTTPS, terlindung dari akses skrip, dan dibatasi pada permintaan lintas situs |

![Gambar 2.11 Hasil Verifikasi Negosiasi TLS, Sertifikat, dan HTTP Security Headers](../evidence/screenshots/EV-031_bab2-4_gambar-2-11-tls-headers.png)

Gambar 2.11 Hasil Verifikasi Negosiasi TLS, Sertifikat, dan HTTP Security Headers

Sebagaimana terlihat pada Tabel 2.6, kebijakan Strict-Transport-Security masih menggunakan nilai max-age=300 (lima menit) yang wajar untuk lingkungan uji laboratorium lokal agar memudahkan penyesuaian konfigurasi, berbeda dari standar lingkungan produksi yang mensyaratkan durasi minimal satu tahun (Triyason, 2026).

#### Pengamanan Aplikasi dan Database

Pengamanan lapisan eksekusi PHP untuk Apache diterapkan melalui berkas konfigurasi /etc/php/8.3/apache2/conf.d/99-hardening.ini yang pada pemeriksaan tambahan terkonfirmasi memiliki pemilik root:root dan izin berkas 644. Berkas ini mengatur penyembunyian versi PHP, penonaktifan tampilan galat ke klien, penguatan sesi, pembatasan unggahan dan alokasi sumber daya, penonaktifan fungsi eksekusi perintah sistem operasi, serta penyetelan OPcache sebagaimana dirangkum pada Tabel 2.7.

Tabel 2.7 Ringkasan Direktif pada Berkas Hardening PHP Apache (99-hardening.ini)

| Kelompok Pengaturan | Direktif dan Nilai pada Berkas Konfigurasi | Tujuan Pengamanan |
| :--- | :--- | :--- |
| Metadata Berkas Konfigurasi | /etc/php/8.3/apache2/conf.d/99-hardening.ini (pemilik root:root, izin 644) | Memastikan berkas konfigurasi hardening hanya dapat diubah oleh akun root dan terbaca oleh proses layanan |
| Kebocoran Informasi dan Log | expose_php Off, display_errors Off, display_startup_errors Off, log_errors On, zend.exception_ignore_args On | Menyembunyikan tanda tangan PHP dan rincian galat dari klien sambil tetap mencatat log di server |
| Pengamanan Sesi PHP | session.gc_maxlifetime 1800, session.use_strict_mode 1, session.use_only_cookies 1, session.use_trans_sid 0, session.cookie_httponly 1, session.cookie_samesite Lax | Membatasi masa aktif sesi 30 menit, menolak ID sesi tidak sah, dan mengamankan cookie sesi |
| Pembatasan Sumber Daya dan Akses | file_uploads Off, post_max_size 1M, memory_limit 64M, max_input_vars 100, allow_url_fopen Off | Menutup unggahan berkas, membatasi beban memori dan masukan, serta mencegah pembacaan berkas jarak jauh |
| Penonaktifan Fungsi Proses | disable_functions meliputi exec, shell_exec, system, passthru, proc_open, popen, pcntl_exec | Memperkecil dampak eksekusi perintah shell apabila terjadi celah pada skrip aplikasi |
| Optimasi OPcache | OPcache aktif dengan memory 32M, interned strings buffer 8, max accelerated files 2000, validate timestamps 1, revalidate frequency 2 | Menjaga efisiensi eksekusi skrip PHP di dalam batas memori VM yang terbatas |

Berbeda dari rincian pada Tabel 2.7, pemeriksaan melalui SAPI PHP CLI menampilkan nilai yang tidak sama, antara lain expose_php On, file_uploads On, memory_limit -1, serta flag cookie sesi bernilai Off. Perbedaan tersebut wajar karena PHP CLI dan modul Apache mod_php menggunakan konfigurasi SAPI yang terpisah, sehingga kondisi hardening web server tidak boleh disimpulkan dari hasil CLI. Selain itu, pemeriksaan terhadap berkas /etc/php/8.3/apache2/conf.d/99-hardening.ini hanya mengonfirmasi keberadaan berkas, metadata pemilik dan izin (root:root, 644), serta isi direktifnya, sedangkan perilaku runtime seluruh direktif tersebut belum diuji melalui permintaan HTTP ke Apache.

Pada lapisan basis data, penguatan MariaDB 10.11.14 dikonfigurasi melalui /etc/mysql/mariadb.conf.d/60-hardening.cnf dengan empat variabel efektif yang telah diverifikasi bersama isolasi port listening pada 127.0.0.1:3306. Di sisi otorisasi pengguna basis data, pemeriksaan metadata terbaru kembali mengonfirmasi bahwa akun aplikasi aktual pada MariaDB adalah webapp@localhost, bukan webserver_app@localhost sebagaimana tercatat pada dokumentasi lama. Akun webapp@localhost hanya diberi hak global USAGE dan hak akses tabel secara selektif sesuai prinsip hak akses minimum, khususnya membatasi tabel audit_logs hanya pada SELECT dan INSERT agar akun aplikasi tidak memiliki hak ubah maupun hapus terhadap catatan audit. Rincian konfigurasi MariaDB dan hak akses tersanitasi (tanpa menyalin hash kata sandi maupun keluaran SHOW GRANTS mentah) disajikan pada Tabel 2.8.

Tabel 2.8 Ringkasan Hardening MariaDB (60-hardening.cnf) dan Hak Akses Akun webapp@localhost

| Komponen Database | Konfigurasi atau Hak Akses Tersanitasi | Status Pemeriksaan dan Tujuan |
| :--- | :--- | :--- |
| Pengikatan Jaringan | bind-address 127.0.0.1 (efektif 127.0.0.1, listening 127.0.0.1:3306) | Membatasi binding koneksi basis data hanya ke loopback guest |
| Pembatasan Berkas Lokal | local_infile 0 (efektif OFF) | Mencegah pemuatan berkas lokal arbitrer melalui perintah SQL |
| Batas Koneksi dan Memori | max_connections 40 (efektif 40), innodb_buffer_pool_size 128M (pada berkas) | Menyesuaikan batas koneksi dan penyangga InnoDB dengan kapasitas RAM VM 1536 MB |
| Pencatatan Kueri Lambat | slow_query_log 1 (efektif ON), long_query_time 1 (pada berkas) | Mendukung pemantauan kueri lambat melebihi 1 detik |
| Hak Global webapp@localhost | USAGE | Tidak memberi kewenangan administratif global kepada akun aplikasi |
| Hak Tabel users dan rate_limits | SELECT, INSERT, UPDATE, DELETE pada webserver_db.users dan webserver_db.rate_limits | Mendukung operasi aplikasi sesuai kebutuhan fungsional pada kedua tabel tersebut |
| Hak Tabel audit_logs | SELECT dan INSERT pada webserver_db.audit_logs | Mencegah operasi UPDATE dan DELETE terhadap catatan audit melalui akun aplikasi |

Pemeriksaan pada Tabel 2.8 memverifikasi susunan hak akses (grants) secara konfigurasi, tetapi belum mencakup negative database grant test terhadap akun webapp@localhost. Demikian pula pada tingkat kode aplikasi, pengalihan anonim 303 ke login.php, cookie sesi aman, daftar tujuh berkas PHP di direktori public, struktur metadata INFORMATION_SCHEMA, dan pembatasan hak akses tabel audit_logs baru menunjukkan kesiapan infrastruktur pendukung, belum membuktikan penegakan RBAC di sisi server maupun pencatatan audit log sebagaimana ditekankan oleh Romadhan dan Mansur (2026). Oleh karena audit kode sumber, negative access test RBAC, uji aktif CSRF, uji rate limiting melalui percobaan login gagal berulang, dan pengujian audit logging secara end-to-end belum dilakukan, aspek keamanan aplikasi tersebut tidak diklaim telah terverifikasi penuh.

### 2.5 Pengujian dan Evaluasi

#### Pengujian Fungsional dan Keamanan

Verifikasi sistem dilaksanakan secara ringkas melalui pemeriksaan keluaran terminal langsung dari mesin host dan mesin virtual guest (tercatat dalam percakapan) yang dilengkapi 15 berkas tangkapan layar primer tersanitasi pada direktori bukti proyek. Pengujian difokuskan pada ketersediaan layanan utama pada saat pemeriksaan, alur pengalihan HTTP ke HTTPS, negosiasi protokol TLS dan validasi sertifikat dari host, keberadaan HTTP security headers serta atribut cookie sesi, inventaris berkas PHP dan skema basis data, serta verifikasi konfigurasi efektif pada UFW, OpenSSH, Fail2ban, PHP Apache, dan MariaDB. Ringkasan hasil pemeriksaan disajikan pada Tabel 2.9 dan ditampilkan pada Gambar 2.12.

Tabel 2.9 Ringkasan Hasil Verifikasi Fungsional dan Keamanan Inti

| Aspek yang Diperiksa | Metode dan Indikator Pemeriksaan | Hasil Pengamatan |
| :--- | :--- | :--- |
| Ketersediaan Layanan dan Konfigurasi Apache | Status layanan sistem (snapshot satu waktu), berkas VirtualHost, modul aktif, dan apache2ctl configtest | Layanan apache2, mariadb, ssh, dan fail2ban berstatus active pada saat pemeriksaan, empat modul inti Apache teramati aktif, berkas VHost HTTP dan HTTPS terdaftar terpisah dari /var/www/html, dan configtest menghasilkan Syntax OK (bukan audit penuh seluruh konfigurasi Apache) |
| Pengalihan HTTP ke HTTPS | Permintaan curl 8.5.0 dari host menuju 127.0.0.1:8080 | Mengembalikan kode status aktual HTTP=301 dengan tujuan REDIRECT=https://webserver-project.test:8443/ |
| Negosiasi TLS, Sertifikat, dan Respons Awal HTTPS | Pengujian openssl s_client dari host ke 127.0.0.1:8443 (-servername dan -verify_hostname webserver-project.test, -CApath /etc/ssl/certs), curl tanpa opsi -k, serta akses awal halaman login pada peramban Brave | OpenSSL menghasilkan Verification: OK, Verify return code: 0 (ok), protokol TLS 1.3 (TLSv1.3), dan cipher TLS_AES_256_GCM_SHA384 (membuktikan koneksi uji, bukan audit seluruh konfigurasi TLS Apache), curl tanpa opsi -k mengembalikan 303 See Other ke login.php?next=index.php, dan peramban Brave menampilkan halaman login Manajemen Pengguna dengan indikator Not secure untuk sertifikat self-issued |
| HTTP Security Headers dan Cookie Sesi | Inspeksi header respons HTTPS dan flag cookie tersanitasi | X-Frame-Options, X-Content-Type-Options, Referrer-Policy, CSP, Permissions-Policy, HSTS max-age=300, Cache-Control, Pragma, Server Apache tanpa versi, serta cookie __Host-PHPSESSID ([REDACTED]) beratribut Secure, HttpOnly, dan SameSite=Lax terlihat aktif |
| Firewall UFW dan Port Listening | Pemeriksaan status UFW dan soket listening layanan guest | UFW active (default incoming deny, default outgoing allow, routed disabled), SSH 22/tcp dari 10.0.2.2 (listening 0.0.0.0:22 dan [::]:22), HTTP 80/tcp dan HTTPS 443/tcp dari Anywhere IPv4 dan IPv6, DNS resolver lokal pada 127.0.0.53 dan 127.0.0.54, serta MariaDB hanya pada 127.0.0.1:3306 tanpa aturan allow UFW untuk port 3306 |
| Konfigurasi Efektif SSH dan Fail2ban | Pemeriksaan sshd -T dan status jail Fail2ban | Tujuh parameter hardening SSH efektif (PermitRootLogin no, PasswordAuthentication no, PubkeyAuthentication yes, AllowUsers cahya) dan dua jail Fail2ban (sshd, apache-auth) aktif dengan maxretry 5, findtime 600 detik, bantime 900 detik, current failed 0, total failed 0, current banned 0, serta total banned 0 |
| Hardening PHP, Inventaris Aplikasi, Skema, dan Hak Akses DB | Pemeriksaan 99-hardening.ini, find pada public, INFORMATION_SCHEMA webserver_db, 60-hardening.cnf, dan TABLE_PRIVILEGES tersanitasi | Berkas 99-hardening.ini berpemilik root:root (izin 644), find menemukan 7 berkas PHP pada public, metadata INFORMATION_SCHEMA 3 tabel (users, audit_logs, rate_limits) terverifikasi tanpa data sensitif, variabel efektif utama MariaDB aktif, dan akun aplikasi webapp@localhost dikonfirmasi ulang dengan global USAGE serta SELECT dan INSERT khusus untuk audit_logs |

![Gambar 2.12 Ringkasan Output Verifikasi Layanan dan Keamanan pada Mesin Virtual](../evidence/screenshots/EV-032_bab2-5_gambar-2-12-verification-summary.png)

Gambar 2.12 Ringkasan Output Verifikasi Layanan dan Keamanan pada Mesin Virtual

Secara objektif, hasil pada Tabel 2.9 membuktikan status layanan pada saat pemeriksaan, respons pengalihan HTTP 301, negosiasi TLS 1.3 pada koneksi uji, struktur metadata skema basis data, serta konfigurasi efektif berbagai kontrol keamanan, tetapi belum mencakup seluruh pengujian operasional dan negatif secara penuh. Keterbatasan yang tetap dipertahankan meliputi belum lengkapnya pengujian browser untuk login, logout, CRUD, dan aksesibilitas antarmuka, belum adanya negative access test untuk RBAC, belum dilakukannya uji aktif CSRF, uji rate limiting melalui percobaan login gagal berulang, simulasi ban aktif pada Fail2ban, negative SSH login, negative database grant test, maupun negative firewall test. Selain itu, konfigurasi TLS Apache secara keseluruhan belum diaudit, perilaku runtime seluruh direktif PHP melalui permintaan Apache belum diuji, pengujian akses dari perangkat atau jaringan eksternal belum dilakukan, serta tidak ada bukti bahwa seluruh kode sumber aplikasi telah diaudit atau seluruh endpoint aplikasi telah diinventarisasi lengkap.

#### Evaluasi dan Troubleshooting

Pemantauan kondisi sumber daya pada saat pemeriksaan menunjukkan bahwa dengan alokasi 2 vCPU dan memori 1536 MB (terbaca sekitar 1,4 GiB pada guest), keempat layanan utama (apache2, mariadb, ssh, dan fail2ban) tercatat berstatus active pada saat pemeriksaan tanpa menggunakan ruang swap guest sebesar 2 GiB (catatan ini merupakan potret satu waktu dan tidak diklaim sebagai bukti kestabilan jangka panjang). Pada sisi penyimpanan guest, disk virtual VDI berkapasitas 25 GB (dengan tiga berkas differencing snapshot yang tidak dijumlahkan) terbaca sebagai disk sda 25 GB yang berisi partisi LVM sda3 sebesar 23 GB, logical volume root sekitar 11,5 GB, dan root filesystem 12 GB dengan penggunaan 6,1 GB atau 58% (ruang tersedia 4,6 GB). Sebaliknya, pada mesin host Linux Mint 22.3 Zena dengan SSD WDC PC SN530 SDBPNPZ-256G-1002 berkapasitas 238,5 GiB (partisi EFI 512 MB dan partisi root sekitar 238 GB pada lsblk, serta pemakaian root filesystem /dev/nvme0n1p2 39G dari 234G atau 18% pada df -h), kapasitas RAM total 3,3 GiB hanya menyisakan sekitar 356 MiB dengan pemakaian swap host 878 MiB dari 6 GiB. Kondisi keterbatasan memori host tersebut sejalan dengan kebutuhan pembatasan alokasi RAM mesin virtual mengingat overhead throughput memori pada VirtualBox (Tarasiuk et al., 2024).

Dari sisi keamanan konfigurasi, evaluasi mencatat tiga hal yang perlu diperhatikan untuk penyempurnaan lanjutan. Pertama, aturan NAT port forwarding SSH pada VirtualBox (port host 2222) memiliki host IP binding kosong sehingga tidak dibatasi eksplisit ke 127.0.0.1 pada sisi host, berbeda dengan aturan HTTP dan HTTPS. Kedua, nilai HSTS max-age=300 masih berada pada tahap laboratorium dan belum memenuhi ambang produksi minimal satu tahun (Triyason, 2026). Ketiga, hak sudo pada akun cahya masih bersifat penuh ((ALL : ALL) ALL), dan seluruh pengujian negatif, audit konfigurasi TLS maupun kode sumber, serta pengujian akses dari jaringan eksternal masih perlu dijalankan.

Selama rangkaian pemeriksaan teknis, muncul empat kendala nyata yang berhasil diidentifikasi dan diselesaikan sebagaimana dirangkum pada Tabel 2.10.

Tabel 2.10 Catatan Troubleshooting Nyata Selama Pemeriksaan Sistem

| Kendala yang Ditemukan | Akar Masalah | Penanganan dan Hasil Verifikasi |
| :--- | :--- | :--- |
| Kueri pemeriksaan hak akses basis data untuk akun webserver_app@localhost gagal | Akun webserver_app@localhost yang tercantum pada catatan lama tidak tersedia pada instansi MariaDB aktual | Daftar akun MariaDB diperiksa sehingga teridentifikasi akun aplikasi aktual adalah webapp@localhost (dikonfirmasi kembali lewat metadata terbaru), lalu pemeriksaan grants diarahkan ke akun tersebut tanpa menyalin hash kata sandi |
| Hasil pemeriksaan konfigurasi PHP melalui CLI tidak mencerminkan pengaturan hardening web server | PHP CLI menampilkan nilai berbeda (seperti expose_php On, file_uploads On, memory_limit -1, dan flag cookie sesi Off) karena menggunakan SAPI terpisah dari Apache | Pemeriksaan diarahkan ke berkas /etc/php/8.3/apache2/conf.d/99-hardening.ini (terkonfirmasi pemilik root:root, izin 644) dengan catatan bahwa pengujian runtime seluruh direktif melalui permintaan Apache masih diperlukan |
| Beberapa catatan pada dokumentasi implementasi lama tidak cocok dengan kondisi runtime terbaru | Perubahan konfigurasi selama proses implementasi menyebabkan perbedaan dengan dokumentasi awal (seperti redirect HTTP ke HTTPS, berkas hardening PHP dan MariaDB, serta nama akun DB) | Seluruh uraian laporan diselaraskan dengan hasil pemeriksaan terbaru dan perbedaan dicatat secara transparan sebagai pembaruan verifikasi, bukan kegagalan layanan |
| Perintah curl pada mesin host gagal menampilkan variabel ssl_version dan ssl_cipher saat memeriksa HTTPS | Versi curl 8.5.0 pada mesin host tidak mengenali variabel write-out ssl_version dan ssl_cipher (bukan kegagalan koneksi HTTPS maupun validasi sertifikat) | Pemeriksaan protokol dan cipher TLS dilakukan menggunakan openssl s_client ke 127.0.0.1:8443 dengan verifikasi hostname webserver-project.test, yang menghasilkan Verification: OK, TLS 1.3 (TLSv1.3), dan cipher TLS_AES_256_GCM_SHA384 |

## BAB III PENUTUP

### 3.1 Kesimpulan

Berdasarkan perancangan, implementasi, pengamanan, dan hasil verifikasi keluaran terminal yang telah dilakukan pada proyek "Implementasi & Securing Web Server pada Lingkungan Virtual", dapat ditarik tiga kesimpulan utama berikut:

1. Layanan web server berbasis tumpukan LAMP berhasil dirancang dan diimplementasikan di atas sistem operasi Ubuntu Server 24.04.5 LTS (kernel Linux 6.8.0-151-generic, arsitektur x86-64, hostname ubuntu-web-server) pada mesin virtual Ubuntu-Server-Web melalui Oracle VirtualBox 7.1.18r173720 dengan alokasi 2 vCPU, memori 1536 MB, disk virtual VDI berkapasitas 25 GB (25.600 MB, enkripsi disabled, disertai tiga berkas differencing snapshot yang tidak dijumlahkan), struktur disk guest sda 25 GB dengan partisi LVM 23 GB dan root filesystem 12 GB, serta jaringan NAT (IPv4 10.0.2.15/24). Layanan Apache 2.4.58 Ubuntu (mpm_prefork dan mod_php untuk PHP 8.3.6) serta MariaDB 10.11.14 berstatus active pada saat pemeriksaan, melayani VirtualHost webserver-project.test (berkas webserver-project.conf dan webserver-project-ssl.conf) ber-DocumentRoot /var/www/webserver-project/public yang terpisah dari /var/www/html, dilengkapi inventaris tujuh berkas PHP pada direktori public serta metadata tiga tabel basis data webserver_db (users, audit_logs, rate_limits), dan diakses dari mesin host melalui pemetaan /etc/hosts serta NAT port forwarding (127.0.0.1:8080 ke port 80 dan 127.0.0.1:8443 ke port 443).
2. Pengamanan berlapis telah diterapkan pada sistem operasi, jaringan, layanan web, PHP, dan basis data. Lapisan sistem dan jaringan mencakup pemisahan akun non-root cahya dengan pembatasan izin berkas cahya:www-data, konfigurasi efektif OpenSSH 9.6p1 tanpa login root dan tanpa autentikasi kata sandi (PermitRootLogin no, PasswordAuthentication no, PubkeyAuthentication yes, AllowUsers cahya), firewall UFW 0.36.2 (default incoming deny, SSH 22/tcp dari 10.0.2.2, HTTP/HTTPS dari Anywhere IPv4 dan IPv6, tanpa aturan allow UFW untuk port 3306), dan Fail2ban 1.0.2 dengan dua jail aktif (sshd dan apache-auth, seluruh penghitung failed dan banned bernilai 0). Lapisan web dan basis data menerapkan pengalihan aktual HTTP 301 ke HTTPS dengan negosiasi TLS 1.3 dan cipher TLS_AES_256_GCM_SHA384 yang terverifikasi oleh trust store host (Verification: OK pada openssl s_client dan curl tanpa opsi -k), enam HTTP security headers utama (CSP, HSTS max-age=300 tahap laboratorium, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, dan Permissions-Policy), pengaturan Cache-Control dan Pragma, header Server tanpa versi, cookie sesi beratribut Secure, HttpOnly, dan SameSite=Lax, berkas hardening PHP Apache 99-hardening.ini (root:root, izin 644), pengikatan MariaDB 60-hardening.cnf khusus 127.0.0.1:3306, serta pembatasan hak akses akun aplikasi aktual webapp@localhost (global USAGE dan khusus SELECT serta INSERT pada tabel audit_logs).
3. Verifikasi keluaran terminal mengonfirmasi bahwa keempat layanan inti (apache2, mariadb, ssh, fail2ban) berstatus active pada saat pemeriksaan (validasi sintaks apache2ctl configtest menghasilkan Syntax OK, respons HTTP 301 menuju HTTPS 303 ke login.php?next=index.php berhasil, swap guest 2 GiB tidak terpakai, dan root filesystem guest 12 GB terpakai 6,1 GB atau 58%), sementara ruang memori host Linux Mint yang tersisa sekitar 356 MiB dari total 3,3 GiB dengan pemakaian swap 878 MiB menuntut pembatasan alokasi RAM mesin virtual secara proporsional. Empat kendala pemeriksaan nyata telah ditangani, meliputi identifikasi akun basis data aktual webapp@localhost, pemisahan pemeriksaan PHP CLI dari SAPI Apache, penyelarasan dokumentasi lama dengan kondisi terbaru, serta peralihan ke openssl s_client karena curl 8.5.0 host tidak mengenali variabel write-out ssl_version dan ssl_cipher. Secara objektif, status layanan tersebut merupakan potret satu waktu sehingga kestabilan jangka panjang, pengujian browser penuh (login, logout, CRUD), negative access test RBAC, uji aktif CSRF, rate limiting, ban aktif Fail2ban, negative SSH/DB/firewall test, audit penuh konfigurasi TLS dan kode sumber, runtime seluruh direktif PHP Apache, serta pengujian akses dari jaringan eksternal tetap tercatat belum dibuktikan pada tahap ini.

### 3.2 Saran

Berdasarkan evaluasi konfigurasi serta batasan pengujian yang ditemukan selama pelaksanaan proyek, beberapa langkah penyempurnaan teknis yang disarankan untuk pengembangan selanjutnya meliputi:

1. Menetapkan host IP binding pada aturan NAT port forwarding SSH VirtualBox (port host 2222) secara eksplisit ke 127.0.0.1 agar pembatasan akses dari sisi mesin host setara dengan aturan HTTP dan HTTPS, bukan hanya mengandalkan penyaringan sumber IPv4 10.0.2.2 pada UFW di dalam guest.
2. Melaksanakan pengujian aktif dan audit lanjutan untuk melengkapi verifikasi konfigurasi yang sudah ada, meliputi uji login, logout, CRUD, dan aksesibilitas melalui peramban web, negative access test RBAC tiap peran, uji aktif CSRF dan rate limiting melalui percobaan login gagal berulang, simulasi ban aktif Fail2ban, negative SSH login, negative firewall test, negative database grant test terhadap webapp@localhost (termasuk penolakan UPDATE dan DELETE pada audit_logs), audit menyeluruh konfigurasi TLS Apache dan kode sumber aplikasi, pengujian runtime SAPI Apache untuk seluruh direktif 99-hardening.ini, serta pengujian akses dari perangkat atau jaringan eksternal.
3. Menyesuaikan konfigurasi ke standar produksi apabila layanan dipublikasikan di luar lingkungan laboratorium, antara lain memperpanjang durasi Strict-Transport-Security menjadi minimal satu tahun, mengganti sertifikat self-issued dengan sertifikat dari otoritas sertifikat terpercaya, serta mempersempit hak sudo akun cahya dari (ALL : ALL) ALL ke daftar perintah administratif yang diperlukan saja.
4. Mempertahankan sinkronisasi dokumentasi teknis dan bukti tangkapan layar apabila dilakukan pembaruan konfigurasi server, penambahan pengujian aktif, maupun pembaruan lingkungan perangkat keras di masa mendatang.

## BAGIAN AKHIR

### Daftar Pustaka

Penulisan judul jurnal dan nomor volume dicetak miring pada tahap pemformatan akhir dokumen sesuai gaya APA 7th Edition.

Hartanto, A., Huizen, L. M., Daru, A. F., & Surono. (2026). Penerapan hardening server Linux untuk meningkatkan keamanan sistem messaging IoT. Jurnal Transformatika, 23(2), 220-237. https://doi.org/10.26623/transformatika.v23i2.13776

Romadhan, H., & Mansur. (2026). Sistem informasi pembayaran pendidikan berbasis web menggunakan keamanan role-based access control. Sistemasi: Jurnal Sistem Informasi, 15(2), 614-627. https://doi.org/10.32520/stmsi.v15i2.5920

Tarasiuk, S., Traczuk, D., Szczepaniuk, K., Stoń, P., & Smołka, J. (2024). Performance evaluation of designated containerization and virtualization solutions using a synthetic benchmark. Journal of Computer Sciences Institute, 32, 157-162. https://doi.org/10.35784/jcsi.6231

Triyason, T. (2026). THAISE: A web security assessment framework and empirical study of 126 Thai higher education institutions. ECTI Transactions on Computer and Information Technology, 20(3), 539-549. https://doi.org/10.37936/ecti-cit.2026203.267289

### Lampiran

#### Lampiran A Ringkasan Bukti Pemeriksaan Teknis (EV-001 sampai EV-032)

Data teknis pada laporan ini bersumber dari gabungan catatan pemeriksaan keluaran terminal melalui percakapan (EV-001 sampai EV-017 berstatus Catatan verifikasi melalui percakapan, tanpa berkas log atau konfigurasi mentah pada repositori) serta 15 berkas tangkapan layar primer tersanitasi yang disimpan pada direktori evidence/screenshots/ (EV-018 sampai EV-032 berstatus Terverifikasi). Seluruh catatan dan tangkapan layar telah diperiksa agar bebas dari nilai sensitif (kata sandi, hash kredensial, token, nilai cookie sesi mentah, machine ID, path personal host lengkap dalam narasi, maupun data baris tabel).

| ID Referensi | Lingkup Pemeriksaan | Ringkasan Hasil Tersanitasi | Status Bukti |
| :--- | :--- | :--- | :--- |
| EV-001 | Baseline host dan guest | Host Linux Mint 22.3 Zena (Ryzen 3 3250U 2C/4T, RAM 3,3 GiB available sekitar 356 MiB, swap 6 GiB terpakai 878 MiB, root df -h /dev/nvme0n1p2 234G terpakai 18%) dan guest Ubuntu Server 24.04.5 LTS (kernel Linux 6.8.0-151-generic, hostname ubuntu-web-server, 2 vCPU, RAM 1536 MB terbaca 1,4 GiB, swap 2 GiB tidak terpakai, root filesystem 12 GB terpakai 58%, IP 10.0.2.15/24, layanan active saat pemeriksaan, versi Apache 2.4.58, PHP 8.3.6, MariaDB 10.11.14, UFW 0.36.2, Fail2ban 1.0.2, OpenSSH 9.6p1, OpenSSL 3.0.13) | Catatan verifikasi melalui percakapan |
| EV-002 | Konfigurasi VirtualBox dan jaringan NAT | VirtualBox 7.1.18r173720, VM Ubuntu-Server-Web running, adapter NAT cable connected, HTTP 127.0.0.1:8080 ke 80, HTTPS 127.0.0.1:8443 ke 443, SSH port 2222 ke 22 dengan host IP binding kosong, entri /etc/hosts webserver-project.test hanya ada pada host | Catatan verifikasi melalui percakapan |
| EV-003 | Respons HTTP/HTTPS dan header keamanan | HTTP 8080 mengembalikan 301 ke https://webserver-project.test:8443/, HTTPS 8443 mengembalikan 303 ke login.php?next=index.php, seluruh header keamanan utama aktif, HSTS max-age=300, Cache-Control no-store, private, Pragma no-cache, Server Apache tanpa versi, cookie sesi HTTPS berflag Secure, HttpOnly, dan SameSite=Lax | Catatan verifikasi melalui percakapan |
| EV-004 | Validasi sertifikat TLS | Pengujian curl tanpa opsi -k memakai hostname webserver-project.test berhasil tanpa galat sertifikat, sertifikat self-issued CN=webserver-project.test organisasi WebServer Project Lab, SAN DNS:webserver-project.test dan IP Address:127.0.0.1, berlaku 28 November 2026 sampai 2 Maret 2029 | Catatan verifikasi melalui percakapan |
| EV-005 | Port listening dan UFW | SSH listening 0.0.0.0:22 dan [::]:22, Apache pada seluruh antarmuka port 80 dan 443, MariaDB hanya 127.0.0.1:3306, UFW active (default incoming deny, default outgoing allow, routed disabled, SSH 22/tcp dari 10.0.2.2, HTTP/HTTPS Anywhere IPv4 dan IPv6) | Catatan verifikasi melalui percakapan |
| EV-006 | Konfigurasi efektif OpenSSH dan hak sudo | Parameter sshd -T (PermitRootLogin no, PubkeyAuthentication yes, PasswordAuthentication no, KbdInteractiveAuthentication no, PermitEmptyPasswords no, AllowTcpForwarding no, AllowUsers cahya) dan hak sudo cahya (ALL : ALL) ALL (bukan uji login negatif aktif) | Catatan verifikasi melalui percakapan |
| EV-007 | Status dan parameter Fail2ban | Dua jail aktif (sshd dan apache-auth) dengan maxretry 5, findtime 600 detik, bantime 900 detik, total failed 0 dan total banned 0 (tidak dilakukan uji pemblokiran aktif) | Catatan verifikasi melalui percakapan |
| EV-008 | Apache, DocumentRoot, dan izin direktori web | Main DocumentRoot /var/www/html, VirtualHost HTTP/HTTPS webserver-project.test pada /var/www/webserver-project/public, www-data, mpm_prefork, mod_php, modul headers/php/rewrite/ssl aktif, apache2ctl configtest Syntax OK, izin direktori cahya:www-data mode 750 dan berkas 640 | Catatan verifikasi melalui percakapan |
| EV-009 | Konfigurasi hardening PHP Apache | Berkas /etc/php/8.3/apache2/conf.d/99-hardening.ini mencakup expose_php Off, display_errors Off, log_errors On, penguatan sesi, pembatasan unggahan dan memori 64M, penonaktifan 7 fungsi proses, dan OPcache 32M (SAPI CLI berbeda, runtime seluruh direktif via Apache belum diuji) | Catatan verifikasi melalui percakapan |
| EV-010 | Konfigurasi hardening MariaDB | Berkas /etc/mysql/mariadb.conf.d/60-hardening.cnf dan nilai efektif bind_address 127.0.0.1, local_infile OFF, max_connections 40, slow_query_log ON, serta long_query_time 1 dan innodb_buffer_pool_size 128M pada berkas | Catatan verifikasi melalui percakapan |
| EV-011 | Hak akses akun aplikasi MariaDB | Akun aktual webapp@localhost (bukan webserver_app@localhost) dengan global USAGE, SELECT/INSERT/UPDATE/DELETE pada users dan rate_limits, serta SELECT/INSERT pada audit_logs (tanpa password hash dan bukan uji penolakan akses aktif) | Catatan verifikasi melalui percakapan |
| EV-012 | Pemeriksaan disk dan klien host (tambahan) | Terminal zsh Linux Mint: SSD WDC PC SN530 SDBPNPZ-256G-1002 kapasitas lsblk 238,5 GiB (setara kelas 256 GB), partisi EFI 512 MB, partisi root sekitar 238 GB (lsblk bukan penggunaan filesystem), curl host 8.5.0, VirtualBox 7.1.18r173720 | Catatan verifikasi melalui percakapan |
| EV-013 | Disk virtual VirtualBox dan struktur disk guest (tambahan) | VBoxManage list hdds VM Ubuntu-Server-Web: VDI utama 25.600 MB atau 25 GB, enkripsi disabled, ditambah 3 berkas differencing VDI rantai snapshot (tidak dijumlahkan, tanpa path personal host). Guest ubuntu-web-server (Ubuntu 24.04.5 LTS, Linux 6.8.0-151-generic, x86-64, Oracle VirtualBox): disk sda 25 GB, sda1 1 MB, sda2 2 GB ext4 /boot, sda3 23 GB LVM2_member, LV root sekitar 11,5 GB, root filesystem 12 GB (6,1 GB terpakai, 4,6 GB tersedia, 58%) | Catatan verifikasi melalui percakapan |
| EV-014 | Layanan guest, listening ports, VHost Apache, dan metadata PHP (tambahan) | Versi Apache 2.4.58 Ubuntu, PHP CLI 8.3.6, MariaDB 10.11.14, Fail2ban 1.0.2, UFW 0.36.2, OpenSSL 3.0.13, status apache2/mariadb/ssh/fail2ban active saat pemeriksaan, listening SSH 0.0.0.0:22 dan [::]:22, resolver lokal 127.0.0.53 dan 127.0.0.54, MariaDB 127.0.0.1:3306, Apache port 80 dan 443 semua antarmuka, jalur VHost /etc/apache2/sites-enabled/webserver-project.conf dan webserver-project-ssl.conf, apache2ctl configtest Syntax OK (bukan audit penuh), berkas 99-hardening.ini pemilik root:root izin 644 | Catatan verifikasi melalui percakapan |
| EV-015 | Inventaris PHP dan skema INFORMATION_SCHEMA (tambahan) | Perintah find menemukan 7 berkas PHP di public (create.php, delete.php, edit.php, index.php, login.php, logout.php, profile.php), konfirmasi ulang user DB webapp@localhost, metadata INFORMATION_SCHEMA webserver_db untuk users (8 kolom), audit_logs (10 kolom), dan rate_limits (5 kolom) tanpa isi tabel/hash/data sensitif | Catatan verifikasi melalui percakapan |
| EV-016 | Pemeriksaan ulang UFW dan Fail2ban (tambahan) | UFW active (default incoming deny, default outgoing allow, routed disabled, 22/tcp dari 10.0.2.2, 80/tcp dan 443/tcp dari Anywhere IPv4 dan IPv6, tanpa aturan allow 3306, bukan negative firewall test) serta status Fail2ban kedua jail (sshd dan apache-auth dengan current failed 0, total failed 0, current banned 0, total banned 0, tanpa uji ban aktif) | Catatan verifikasi melalui percakapan |
| EV-017 | Pengujian TLS OpenSSL dan redirect HTTP (tambahan) | OpenSSL s_client host ke 127.0.0.1:8443 (-servername dan -verify_hostname webserver-project.test, -CApath /etc/ssl/certs) menghasilkan Verification: OK, TLSv1.3 (TLS 1.3), cipher TLS_AES_256_GCM_SHA384, Verify return code: 0 (ok) (membuktikan koneksi uji, bukan audit seluruh TLS Apache, curl 8.5.0 sebelumnya tidak mengenali write-out ssl_version/ssl_cipher), uji curl HTTP=301 REDIRECT=https://webserver-project.test:8443/ | Catatan verifikasi melalui percakapan |
| EV-018 sampai EV-022 | Bukti visual spesifikasi host, VirtualBox, dan NAT port forwarding | Lima berkas PNG tersanitasi pada evidence/screenshots/ (Gambar 1.1, Gambar 1.2a-c termasuk VDI 25,00 GB dan Actual size 6,56 GB, serta Gambar 1.3 NAT port forwarding) | Terverifikasi |
| EV-023 sampai EV-027 | Bukti visual jaringan guest, Apache, redirect 301, PHP/MariaDB, dan login Brave | Lima berkas PNG tersanitasi pada evidence/screenshots/ (Gambar 2.3 sampai Gambar 2.7 termasuk halaman login Manajemen Pengguna pada Brave dengan indikator Not secure) | Terverifikasi |
| EV-028 sampai EV-032 | Bukti visual SSH, UFW, Fail2ban, TLS 1.3, header keamanan, dan ringkasan verifikasi | Lima berkas PNG tersanitasi pada evidence/screenshots/ (Gambar 2.8 sampai Gambar 2.12 termasuk __Host-PHPSESSID=[REDACTED] dan TABLE_PRIVILEGES tanpa password hash) | Terverifikasi |

#### Lampiran B Matriks Cakupan Pemeriksaan dan Batasan yang Belum Dibuktikan

| Kategori | Cakupan yang Sudah Didukung Output Pemeriksaan dan Screenshot | Cakupan yang Belum Dibuktikan atau Perlu Konfirmasi |
| :--- | :--- | :--- |
| Lingkungan Host dan VM | OS host dan guest (x86-64), CPU host, RAM/swap host dan guest, SSD host WDC PC SN530 (lsblk 238,5 GiB, EFI 512 MB, root sekitar 238 GB) dan root df -h host (EV-018), VDI VirtualBox 25,00 GB (Actual size 6,56 GB, enkripsi disabled, 3 differencing snapshot, EV-019 sampai EV-021), disk guest sda 25 GB / LVM 23 GB / LV root 11,5 GB / root filesystem 12 GB, curl host 8.5.0, peramban Brave (EV-027), IPv4 guest, adapter NAT, serta aturan port forwarding (EV-022, EV-023) | Pemakaian ruang partisi EFI host (tidak ada df -h khusus EFI) serta pengujian akses dari perangkat atau jaringan eksternal |
| Layanan Web dan Aplikasi | Status apache2/mariadb/ssh/fail2ban active pada saat pemeriksaan (snapshot satu waktu, EV-024, EV-026, EV-030, EV-032), diagram arsitektur dan alur kerja (Gambar 2.1 dan Gambar 2.2), mpm_prefork, mod_php, jalur VHost HTTP/HTTPS, Main DocumentRoot vs DocumentRoot aplikasi, apache2ctl configtest Syntax OK, izin direktori web, 7 berkas PHP ditemukan oleh find di public (EV-032), tampilan halaman login pada Brave (EV-027), serta metadata INFORMATION_SCHEMA 3 tabel webserver_db | Kestabilan layanan jangka panjang, pengujian browser lengkap (login, logout, CRUD, aksesibilitas), audit seluruh konfigurasi Apache dan kode sumber aplikasi, serta bukti bahwa seluruh endpoint aplikasi telah diinventarisasi lengkap |
| Keamanan dan Pengujian Aktif | Pengalihan HTTP=301 (EV-025) dan HTTPS 303, negosiasi openssl s_client (TLS 1.3, TLS_AES_256_GCM_SHA384, Verification: OK, EV-031), curl tanpa -k, seluruh header keamanan HTTP dan cookie __Host-PHPSESSID=[REDACTED] (EV-031), UFW IPv4/IPv6 dan listening ports (EV-029), sshd -T (EV-028), Fail2ban current/total failed dan banned 0 (EV-030), 99-hardening.ini (root:root, 644, EV-032), 60-hardening.cnf, dan TABLE_PRIVILEGES webapp@localhost (EV-032) | Audit seluruh konfigurasi TLS Apache, negative access test RBAC, uji aktif CSRF, uji rate limiting melalui percobaan login gagal berulang, simulasi ban aktif Fail2ban, negative SSH login, negative database grant test, negative firewall test, pengujian runtime seluruh direktif PHP melalui permintaan Apache, serta pengujian audit logging end-to-end |

#### Lampiran C Indeks Gambar dan Diagram Laporan

| Nomor Gambar | Judul Gambar | Berkas Bukti atau Status Visual |
| :--- | :--- | :--- |
| Gambar 1.1 | Spesifikasi Perangkat Keras Mesin Host pada Terminal Linux Mint | evidence/screenshots/EV-018_bab1-5_gambar-1-1-host-specs.png |
| Gambar 1.2 | Konfigurasi Sumber Daya Mesin Virtual Ubuntu-Server-Web pada Oracle VirtualBox (Memori, Prosesor, dan Penyimpanan VDI) | evidence/screenshots/EV-019_bab1-5_gambar-1-2a-vbox-motherboard.png, EV-020_bab1-5_gambar-1-2b-vbox-processor.png, dan EV-021_bab1-5_gambar-1-2c-vbox-storage.png |
| Gambar 1.3 | Pengaturan Adapter NAT dan Aturan Port Forwarding pada Oracle VirtualBox | evidence/screenshots/EV-022_bab1-5_gambar-1-3-vbox-nat-portfwd.png |
| Gambar 2.1 | Diagram Arsitektur Berlapis dan Topologi Jaringan Virtual Web Server | evidence/diagrams/gambar-2-1-arsitektur-topologi.png |
| Gambar 2.2 | Diagram Alur Pemrosesan Permintaan Layanan Web dan Administrasi Jarak Jauh | evidence/diagrams/gambar-2-2-alur-kerja-layanan.png |
| Gambar 2.3 | Verifikasi Alamat IP Mesin Virtual Guest dan Pemetaan Domain Lokal pada Host | evidence/screenshots/EV-023_bab2-3_gambar-2-3-guest-ip-hosts.png |
| Gambar 2.4 | Status Layanan Apache2, Modul Aktif, dan Validasi Konfigurasi pada Ubuntu Server | evidence/screenshots/EV-024_bab2-3_gambar-2-4-apache-status.png |
| Gambar 2.5 | Verifikasi Pengalihan Permanen HTTP ke HTTPS pada Layanan Apache | evidence/screenshots/EV-025_bab2-3_gambar-2-5-http-redirect-301.png |
| Gambar 2.6 | Status Layanan MariaDB dan Pemeriksaan Lingkungan PHP pada Ubuntu Server | evidence/screenshots/EV-026_bab2-3_gambar-2-6-php-mariadb-status.png |
| Gambar 2.7 | Tampilan Antarmuka Halaman Login Aplikasi Web pada Peramban Brave | evidence/screenshots/EV-027_bab2-3_gambar-2-7-browser-login.png |
| Gambar 2.8 | Hasil Pemeriksaan Konfigurasi Efektif OpenSSH pada Ubuntu Server | evidence/screenshots/EV-028_bab2-4_gambar-2-8-sshd-hardening.png |
| Gambar 2.9 | Status Firewall UFW dan Daftar Port Listening pada Ubuntu Server | evidence/screenshots/EV-029_bab2-4_gambar-2-9-ufw-listening-ports.png |
| Gambar 2.10 | Status Jail sshd dan apache-auth pada Layanan Fail2ban | evidence/screenshots/EV-030_bab2-4_gambar-2-10-fail2ban-status.png |
| Gambar 2.11 | Hasil Verifikasi Negosiasi TLS, Sertifikat, dan HTTP Security Headers | evidence/screenshots/EV-031_bab2-4_gambar-2-11-tls-headers.png |
| Gambar 2.12 | Ringkasan Output Verifikasi Layanan dan Keamanan pada Mesin Virtual | evidence/screenshots/EV-032_bab2-5_gambar-2-12-verification-summary.png |
