---
judul: "Implementasi & Securing Web Server pada Lingkungan Virtual"
mata_kuliah: "Sistem Operasi"
standar_sitasi: "APA 7th Edition"
status_dokumen: "Draf Lengkap (Selesai Diaudit - Menunggu Tinjauan Akhir Pengguna)"
terakhir_diperbarui: "2026-12-05"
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

[PLACEHOLDER LOGO KAMPUS: Sisipkan logo resmi Universitas Bina Sarana Informatika saat pemformatan akhir di dokumen Word]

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

Karawang, 2026

Penulis

### Daftar Isi

Nomor halaman disesuaikan secara otomatis pada saat pemformatan akhir dokumen.

Cover
Kata Pengantar
Daftar Isi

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

Lingkungan implementasi dijalankan di atas satu mesin fisik sebagai host yang menampung mesin virtual bernama Ubuntu-Server-Web melalui Oracle VirtualBox. Spesifikasi perangkat keras mesin host yang diperoleh dari pemeriksaan terminal dirangkum pada Tabel 1.1 dan direncanakan dilengkapi bukti visual pada Gambar 1.1.

Tabel 1.1 Spesifikasi Perangkat Keras Mesin Host

| Komponen | Spesifikasi Berdasarkan Pemeriksaan |
| :--- | :--- |
| Prosesor (CPU) | AMD Ryzen 3 3250U with Radeon Graphics (2 core, 4 thread, total 4 logical CPU) |
| Memori (RAM) | Total 3,3 GiB (tersedia sekitar 356 MiB saat pemeriksaan) |
| Ruang Swap | 6 GiB (terpakai 878 MiB saat pemeriksaan, dicatat terpisah dari RAM) |
| Penyimpanan Root | Partisi /dev/nvme0n1p2 berkapasitas 234G (terpakai 39G, tersedia 183G, penggunaan 18%) |
| Model Disk dan Partisi Lain | Perlu konfirmasi (belum diperoleh pada pemeriksaan terminal) |

[PLACEHOLDER GAMBAR 1.1: Tangkapan layar terminal Linux Mint menampilkan lscpu, free -h, dan df -h pada mesin host (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 1.1 Spesifikasi Perangkat Keras Mesin Host pada Terminal Linux Mint

Berdasarkan Tabel 1.1, mesin host memiliki kapasitas penyimpanan partisi root yang masih longgar (penggunaan 18%), tetapi kapasitas memori RAM yang terbaca sistem operasi tergolong terbatas sebesar 3,3 GiB dengan ruang tersedia sekitar 356 MiB dan pemakaian swap sebesar 878 MiB pada saat pemeriksaan. Oleh karena itu, alokasi memori untuk mesin virtual dibatasi secara proporsional agar mesin host tetap stabil saat menjalankan layanan virtualisasi. Rincian alokasi sumber daya mesin virtual Ubuntu-Server-Web disajikan pada Tabel 1.2 dan rencananya ditampilkan pada Gambar 1.2.

Tabel 1.2 Alokasi Sumber Daya Mesin Virtual Ubuntu-Server-Web

| Parameter Mesin Virtual | Alokasi Berdasarkan Pemeriksaan |
| :--- | :--- |
| Nama Mesin Virtual | Ubuntu-Server-Web (hostname guest ubuntu-web-server, status running) |
| Profil Sistem Operasi | Ubuntu Server 24.04.5 LTS (kernel 6.8.0-151-generic) |
| Jumlah Prosesor Virtual | 2 vCPU |
| Memori (Base Memory) | 1536 MB (terbaca sekitar 1,4 GiB pada guest) |
| Ruang Swap Guest | 2 GiB (tidak terpakai saat pemeriksaan) |
| Root Filesystem Guest | LVM 12G (terpakai 6,1G, tersedia 4,6G, penggunaan 58% pada output awal) |
| Kapasitas Disk Virtual (VDI) | Perlu konfirmasi (belum diperoleh, tidak disamakan dengan root filesystem 12G) |
| Adapter Jaringan | NAT (status cable connected) |

[PLACEHOLDER GAMBAR 1.2: Tangkapan layar pengaturan System dan Storage mesin virtual Ubuntu-Server-Web pada Oracle VirtualBox (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 1.2 Konfigurasi Sumber Daya Mesin Virtual Ubuntu-Server-Web pada Oracle VirtualBox

Alokasi memori sebesar 1536 MB (terbaca sekitar 1,4 GiB pada sistem guest) dengan ruang swap guest 2 GiB memungkinkan seluruh layanan web, basis data, dan pengamanan berjalan tanpa memakai swap guest pada saat pemeriksaan. Perlu dicatat bahwa ukuran 12G pada Tabel 1.2 merupakan kapasitas root filesystem LVM (Logical Volume Manager) di dalam guest, bukan ukuran kapasitas berkas disk virtual VDI (Virtual Disk Image) pada VirtualBox yang belum diperoleh dan tetap dicatat sebagai Perlu konfirmasi bersama model disk serta partisi lain pada mesin host.

#### 1.5.2 Perangkat Lunak yang Digunakan

Implementasi web server dan pengamanan sistem pada lingkungan virtual memanfaatkan tumpukan perangkat lunak open-source di atas sistem operasi host Linux Mint. Daftar perangkat lunak beserta versi aktual hasil pemeriksaan dan peran ringkas masing-masing komponen tercantum pada Tabel 1.3.

Tabel 1.3 Daftar Perangkat Lunak yang Digunakan

| Kategori | Perangkat Lunak | Versi Pemeriksaan | Fungsi Ringkas |
| :--- | :--- | :--- | :--- |
| Sistem Operasi Host | Linux Mint (Zena) | 22.3 | Sistem operasi utama pada mesin fisik yang menjalankan VirtualBox dan klien pengujian |
| Hypervisor | Oracle VirtualBox | 7.1.18r173720 | Platform virtualisasi untuk menjalankan dan mengelola mesin virtual guest |
| Sistem Operasi Guest | Ubuntu Server (kernel 6.8.0-151-generic) | 24.04.5 LTS | Sistem operasi server di dalam mesin virtual tempat seluruh layanan berjalan |
| Web Server | Apache | 2.4.58 | Melayani permintaan HTTP dan HTTPS serta mengelola konfigurasi VirtualHost |
| Runtime PHP | PHP (integrasi Apache via mod_php) | 8.3.6 | Menjalankan skrip aplikasi web pada sisi server |
| Basis Data | MariaDB | 10.11.14 | Menyimpan dan mengelola basis data relasional aplikasi |
| Firewall | UFW | 0.36.2 | Mengatur kebijakan penyaringan lalu lintas jaringan pada sistem operasi guest |
| Intrusion Prevention | Fail2ban | 1.0.2 | Memantau log dan mengonfigurasi pemblokiran percobaan akses berulang |
| Administrasi Jarak Jauh | OpenSSH | 9.6p1 Ubuntu-3ubuntu13.20 | Menyediakan akses terminal terenkripsi untuk administrasi server |
| Pustaka Kriptografi | OpenSSL | 3.0.13 | Mendukung implementasi protokol TLS dan pemeriksaan sertifikat HTTPS |
| Klien Pengujian Host | curl dan peramban web | Perlu konfirmasi | Menguji respons HTTP/HTTPS dari mesin host dan akses antarmuka aplikasi |

Seluruh perangkat lunak server pada Tabel 1.3 merupakan versi yang tercatat dari hasil pemeriksaan terminal pada mesin host dan mesin virtual Ubuntu-Server-Web. Integrasi PHP pada Apache dijalankan menggunakan mod_php, bukan PHP-FPM. Untuk sisi klien pengujian pada mesin host, versi curl serta nama dan versi peramban web belum diperoleh pada pemeriksaan yang dilakukan sehingga tetap ditandai sebagai Perlu konfirmasi.

#### 1.5.3 Gambaran Lingkungan Implementasi

Lingkungan implementasi memisahkan mesin host Linux Mint 22.3 Zena dari sistem operasi guest Ubuntu Server 24.04.5 LTS ber-hostname ubuntu-web-server melalui Oracle VirtualBox sebagai Type-2 hypervisor yang menyediakan spesifikasi perangkat keras virtual dan sistem operasi guest tersendiri (Tarasiuk et al., 2024). Pemisahan lingkungan tersebut memungkinkan pengujian layanan server dijalankan tanpa mengubah konfigurasi antarmuka jaringan fisik maupun layanan sistem utama pada mesin host, selain entri pemetaan domain lokal pada berkas /etc/hosts host dan penerusan port pada VirtualBox.

Komunikasi jaringan pada mesin virtual menggunakan mode adapter NAT dengan status cable connected dan memperoleh alamat IPv4 10.0.2.15/24. Agar layanan di dalam mesin virtual dapat dijangkau dari mesin host, VirtualBox menerapkan tiga aturan NAT port forwarding sesuai rincian pada Tabel 1.4 dan rencana tampilan visual pada Gambar 1.3.

Tabel 1.4 Aturan NAT Port Forwarding pada Mesin Virtual Ubuntu-Server-Web

| Layanan | Alamat dan Port Host | Port Guest | Keterangan Akses |
| :--- | :--- | :--- | :--- |
| HTTP | 127.0.0.1:8080 | 80 | Akses HTTP dari loopback host menuju Apache pada guest |
| HTTPS | 127.0.0.1:8443 | 443 | Akses HTTPS dari loopback host menuju Apache pada guest |
| SSH | Port 2222 (host IP binding kosong) | 22 | Akses administrasi OpenSSH menuju guest (tidak dibatasi eksplisit ke 127.0.0.1) |

[PLACEHOLDER GAMBAR 1.3: Tangkapan layar pengaturan Adapter NAT dan daftar aturan Port Forwarding pada Oracle VirtualBox (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 1.3 Pengaturan Adapter NAT dan Aturan Port Forwarding pada Oracle VirtualBox

Aturan port forwarding untuk layanan HTTP dan HTTPS pada Tabel 1.4 secara eksplisit diikat pada alamat loopback host 127.0.0.1. Berbeda dengan kedua layanan web tersebut, aturan SSH pada port host 2222 memiliki kolom host IP binding yang kosong. Dalam konfigurasi VirtualBox, binding host yang kosong berarti port 2222 tidak dibatasi secara eksplisit hanya ke alamat loopback 127.0.0.1, sehingga secara teknis akses menuju port SSH tersebut tidak dapat diklaim hanya berasal dari loopback host.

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

Perancangan sistem diawali dengan memetakan kebutuhan fungsional dan nonfungsional agar layanan web server serta lapisan pengamanan saling melengkapi. Dari sisi fungsional, sistem membutuhkan layanan web berbasis HTTP dan HTTPS pada domain lokal webserver-project.test dengan pengalihan otomatis dari HTTP menuju HTTPS. Layanan tersebut digunakan untuk menjalankan aplikasi web manajemen pengguna yang pada pemeriksaan direktori public menampakkan tujuh berkas PHP, yaitu login.php, logout.php, index.php, create.php, edit.php, delete.php, dan profile.php, didukung penyimpanan basis data relasional webserver_db yang mencakup tabel users, rate_limits, dan audit_logs. Selain layanan web, sistem juga membutuhkan jalur administrasi jarak jauh melalui OpenSSH agar pengelolaan server dapat dijalankan dari mesin host tanpa bergantung pada konsol grafis mesin virtual.

Pada tingkat logika aplikasi multiperan, rancangan keamanan web menuntut autentikasi sebelum mengakses halaman terproteksi, penegakan pemisahan kewenangan berbasis peran (RBAC) di sisi server, serta pencatatan aktivitas keamanan (audit logging) untuk memperkuat pemantauan anomali (Romadhan & Mansur, 2026). Di samping kedua mekanisme tersebut, rancangan aplikasi juga mempertimbangkan perlindungan terhadap manipulasi permintaan lintas situs (CSRF) dan pembatasan frekuensi permintaan (rate limiting) guna menekan penyalahgunaan formulir serta percobaan akses berulang. Apabila antarmuka manajemen menyediakan informasi kelengkapan kata sandi akun, prinsip kerahasiaan kredensial mensyaratkan tampilan tersebut terbatas pada indikator biner apakah kata sandi sudah terpasang atau belum, tanpa pernah menampilkan kata sandi teks biasa maupun nilai hash kriptografisnya. Secara transparan, pemeriksaan teknis pada tahap proyek ini baru memverifikasi keberadaan berkas endpoint yang terlihat, respons pengalihan ke login.php bagi akses tanpa sesi, serta tiga tabel terkait pada hak akses basis data, sedangkan pemeriksaan lengkap seluruh kode sumber aplikasi dan pengujian aktif untuk RBAC, proteksi akun admin, indikator status kata sandi, CSRF, rate limiting, serta audit logging belum dibuktikan sehingga tetap dicatat sebagai kebutuhan verifikasi lanjutan.

Dari sisi nonfungsional, sistem harus berjalan dalam lingkungan mesin virtual yang terisolasi secara sistem operasi dengan konsumsi memori terkendali, mengingat kapasitas RAM host yang terbatas sebesar 3,3 GiB serta karakteristik overhead throughput memori pada VirtualBox (Tarasiuk et al., 2024). Keamanan dirancang secara berlapis mulai dari penguatan sistem operasi guest, pembatasan akun non-root, konfigurasi SSH tanpa kata sandi, penyaringan lalu lintas melalui firewall berbasis host, dan pemantauan intrusi otomatis dengan Fail2ban (Hartanto et al., 2026). Pada lapisan protokol dan respons web, rancangan mewajibkan enkripsi HTTPS dengan validasi sertifikat dari sisi host, penerapan HTTP security headers, perlindungan atribut cookie sesi (Triyason, 2026), serta penguatan konfigurasi PHP Apache dan pembatasan hak akses akun basis data MariaDB sesuai prinsip hak akses minimum.

#### Arsitektur Sistem

Sistem dirancang memakai arsitektur berlapis yang memisahkan mesin host Linux Mint 22.3 Zena dari sistem operasi guest Ubuntu Server 24.04.5 LTS melalui Oracle VirtualBox, lalu membagi komponen jaringan, sistem operasi, web server, aplikasi, dan basis data ke dalam batas tanggung jawab yang tegas. Pemetaan kelima lapisan arsitektur beserta peran dan kontrol keamanannya disajikan pada Tabel 2.1 serta divisualisasikan pada Gambar 2.1.

Tabel 2.1 Pemetaan Lapisan Arsitektur dan Komponen Layanan Sistem

| Lapisan | Komponen Utama | Peran dan Kontrol Keamanan |
| :--- | :--- | :--- |
| Klien dan Host | Peramban web, klien CLI curl, dan berkas /etc/hosts host | Berkas /etc/hosts host memetakan webserver-project.test ke 127.0.0.1. Klien web mengakses 127.0.0.1:8080 (HTTP) dan 127.0.0.1:8443 (HTTPS), sedangkan klien SSH terhubung melalui port host 2222 secara terpisah |
| Virtualisasi dan Jaringan | Oracle VirtualBox 7.1.18r173720, adapter NAT (10.0.2.15/24), NAT port forwarding | Memisahkan lingkungan sistem operasi guest dari host serta meneruskan 127.0.0.1:8080 ke guest 80, 127.0.0.1:8443 ke guest 443, dan port host 2222 (host IP binding kosong) ke guest 22 |
| Sistem Operasi dan Perimeter Guest | Ubuntu Server 24.04.5 LTS, akun cahya, OpenSSH, UFW, Fail2ban | Menyaring lalu lintas masuk lewat UFW (default deny), membatasi SSH ke kunci publik bagi akun cahya, memisahkan izin berkas web, dan mengaktifkan jail sshd serta apache-auth pada Fail2ban |
| Web Server dan Aplikasi | Apache 2.4.58 (mpm_prefork, mod_php), VirtualHost webserver-project.test, PHP 8.3.6 | Menetapkan DocumentRoot aplikasi khusus ke /var/www/webserver-project/public, menegakkan redirect HTTPS, sertifikat TLS, HTTP security headers, cookie sesi aman, dan berkas 99-hardening.ini |
| Basis Data Relasional | MariaDB 10.11.14 (127.0.0.1:3306), basis data webserver_db, akun webapp@localhost | Membatasi koneksi basis data hanya ke loopback lokal, menerapkan berkas 60-hardening.cnf, dan membatasi hak akses akun webapp@localhost per tabel (audit_logs hanya SELECT dan INSERT) |

[PLACEHOLDER GAMBAR 2.1: Diagram arsitektur berlapis dan topologi jaringan virtual dari mesin host melalui VirtualBox NAT port forwarding menuju Ubuntu Server, UFW, Apache mod_php, dan MariaDB 127.0.0.1:3306 (sumber: diagram rancangan sistem proyek)]

Gambar 2.1 Diagram Arsitektur Berlapis dan Topologi Jaringan Virtual Web Server

Pada lapisan web server, rancangan memisahkan DocumentRoot VirtualHost aplikasi (/var/www/webserver-project/public) dari DocumentRoot bawaan Apache (/var/www/html) maupun dari subdirektori internal proyek seperti config, src, database, tests, docs, deploy, dan scripts. Pemisahan ini dimaksudkan agar berkas konfigurasi seperti config/database.php tidak dapat diminta langsung melalui URL. Pada lapisan basis data, MariaDB hanya diikat ke alamat loopback 127.0.0.1:3306 sehingga seluruh permintaan kueri hanya dapat berasal dari proses lokal di dalam mesin virtual.

#### Alur Kerja dan Komponen Layanan

Interaksi antarkomponen layanan terbagi menjadi dua alur operasional, yaitu alur permintaan layanan web dan alur administrasi jarak jauh. Alur pemrosesan permintaan web dari klien pada mesin host hingga respons diterima kembali berlangsung melalui tahapan berikut sebagaimana diilustrasikan pada Gambar 2.2:

1. Klien pada mesin host mengirimkan permintaan HTTP ke webserver-project.test melalui 127.0.0.1:8080, lalu VirtualBox meneruskannya ke port 80 guest. Lalu lintas melewati izin HTTP 80/tcp pada UFW menuju VirtualHost HTTP Apache yang mengembalikan status 301 Moved Permanently ke alamat https://webserver-project.test:8443/.
2. Klien membuka koneksi terenkripsi HTTPS ke 127.0.0.1:8443 yang diteruskan melalui NAT port forwarding ke port 443 guest dan diterima VirtualHost HTTPS Apache setelah melewati aturan HTTPS 443/tcp pada UFW. Sertifikat TLS server diverifikasi oleh trust store host pada koneksi yang diuji.
3. Apache memproses skrip PHP pada subdirektori public menggunakan modul mod_php dengan pengaturan keamanan SAPI (Server Application Programming Interface) Apache. Apabila klien belum memiliki sesi terautentikasi, layanan mengembalikan respons 303 See Other menuju login.php?next=index.php disertai pengiriman cookie sesi beratribut Secure, HttpOnly, dan SameSite=Lax.
4. Untuk operasi data aplikasi yang melibatkan pengguna, batas percobaan, maupun pencatatan audit, komunikasi ke MariaDB diarahkan secara lokal melalui 127.0.0.1:3306 menggunakan akun aplikasi webapp@localhost dengan hak akses terbatas per tabel. Pemisahan antara lapisan web, verifikasi kewenangan di sisi server, dan penyimpanan basis data relasional tersebut selaras dengan pola arsitektur aplikasi web berlapis berbasis RBAC yang dikaji oleh Romadhan dan Mansur (2026).
5. Respons HTTP dikirim kembali ke klien disertai penguatan header keamanan pada lapisan aplikasi guna melengkapi enkripsi TLS (Triyason, 2026), meliputi Content-Security-Policy, X-Content-Type-Options, Strict-Transport-Security tahap laboratorium, X-Frame-Options, Referrer-Policy, dan Permissions-Policy, ditambah pengaturan Cache-Control dan Pragma untuk halaman dinamis serta header Server tanpa nomor versi.

[PLACEHOLDER GAMBAR 2.2: Diagram alur pemrosesan permintaan HTTP dan HTTPS menuju Apache mod_php dan MariaDB 127.0.0.1:3306 serta alur terpisah administrasi OpenSSH melalui port 2222 (sumber: diagram alur kerja proyek)]

Gambar 2.2 Diagram Alur Pemrosesan Permintaan Layanan Web dan Administrasi Jarak Jauh

Untuk kebutuhan pemeliharaan sistem, alur administrasi jarak jauh dipisahkan dari jalur layanan web. Administrator mengakses layanan OpenSSH melalui port host 2222 yang diteruskan NAT port forwarding VirtualBox ke port 22 guest tanpa bergantung pada pemetaan /etc/hosts. Di dalam guest, lalu lintas SSH disaring oleh UFW yang hanya mengizinkan sumber IPv4 dari alamat gateway NAT 10.0.2.2, dipantau oleh jail sshd pada Fail2ban, serta dibatasi pada autentikasi kunci publik bagi akun non-root cahya sesuai prinsip pengurangan permukaan serangan (Hartanto et al., 2026).

### 2.3 Implementasi Web Server

#### Persiapan Ubuntu Server

Tahap implementasi dimulai dengan menyiapkan mesin virtual Ubuntu-Server-Web pada Oracle VirtualBox 7.1.18r173720 menggunakan sistem operasi Ubuntu Server 24.04.5 LTS berkernel 6.8.0-151-generic dan hostname ubuntu-web-server. Alokasi sumber daya guest ditetapkan sebesar 2 vCPU dan memori 1536 MB (terbaca sekitar 1,4 GiB pada sistem guest) disertai ruang swap guest sebesar 2 GiB yang tidak terpakai saat pemeriksaan. Sistem operasi guest beroperasi pada root filesystem LVM berkapasitas 12G dengan penggunaan 6,1G dan ruang tersedia 4,6G (58% pada output awal), sedangkan kapasitas berkas disk virtual VDI tetap dicatat sebagai Perlu konfirmasi.

Antarmuka jaringan mesin virtual dikonfigurasi dalam mode NAT dengan status cable connected dan memperoleh alamat IPv4 10.0.2.15/24. Konektivitas dari mesin host menuju layanan di dalam guest dibuka melalui tiga aturan NAT port forwarding, yaitu 127.0.0.1:8080 ke port 80 guest untuk HTTP, 127.0.0.1:8443 ke port 443 guest untuk HTTPS, serta port 2222 host dengan host IP binding kosong menuju port 22 guest untuk SSH. Agar layanan web dapat diakses memakai domain lokal webserver-project.test dari mesin host, berkas /etc/hosts pada host memuat entri 127.0.0.1 webserver-project.test, sementara /etc/hosts pada guest dibiarkan tanpa entri domain tersebut. Hasil verifikasi alamat IP guest dan pemetaan domain lokal pada host direncanakan ditampilkan pada Gambar 2.3.

[PLACEHOLDER GAMBAR 2.3: Tangkapan layar output terminal alamat IPv4 10.0.2.15/24 pada ubuntu-web-server dan isi entri webserver-project.test pada /etc/hosts mesin host (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 2.3 Verifikasi Alamat IP Mesin Virtual Guest dan Pemetaan Domain Lokal pada Host

#### Instalasi dan Konfigurasi Apache

Layanan web server dibangun menggunakan Apache 2.4.58 pada sistem operasi Ubuntu Server. Hasil pemeriksaan layanan menunjukkan bahwa Apache berstatus active, mendengarkan koneksi pada seluruh antarmuka di port 80 dan port 443, serta menjalankan proses kerja menggunakan user dan group www-data. Mekanisme pemrosesan koneksi memakai MPM (Multi-Processing Module) mpm_prefork yang berpasangan dengan integrasi mod_php untuk mengeksekusi skrip PHP, bukan PHP-FPM.

Untuk mendukung layanan aplikasi dinamis dan kebutuhan keamanan dasar, empat modul Apache terkonfirmasi aktif pada pemeriksaan, yaitu headers, php, rewrite, dan ssl. Validasi sintaks konfigurasi melalui perintah apache2ctl configtest menghasilkan status Syntax OK. Pemeriksaan status layanan, modul aktif, dan validasi sintaks Apache direncanakan ditampilkan pada Gambar 2.4.

[PLACEHOLDER GAMBAR 2.4: Tangkapan layar output terminal status layanan apache2, modul aktif Apache, dan hasil apache2ctl configtest Syntax OK (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 2.4 Status Layanan Apache2, Modul Aktif, dan Validasi Konfigurasi pada Ubuntu Server

Pada tingkat konfigurasi situs, DocumentRoot utama bawaan Apache tetap berada pada /var/www/html, sedangkan VirtualHost HTTP dan HTTPS untuk domain webserver-project.test secara khusus mengarahkan DocumentRoot ke direktori /var/www/webserver-project/public. Penempatan DocumentRoot aplikasi pada subdirektori public bertujuan memisahkan berkas publik aplikasi dari berkas konfigurasi dan kode internal di luar direktori tersebut. Ringkasan konfigurasi dan hasil pemeriksaan layanan Apache disajikan pada Tabel 2.2.

Tabel 2.2 Ringkasan Hasil Pemeriksaan Layanan dan VirtualHost Apache

| Parameter Pemeriksaan | Kondisi Hasil Pemeriksaan | Keterangan |
| :--- | :--- | :--- |
| Versi dan Status Layanan | Apache 2.4.58 (active) | Layanan web aktif dan berjalan pada port 80 dan 443 |
| User dan Group Proses | www-data | Proses kerja Apache berjalan dengan akun non-root terbatas |
| MPM dan Integrasi PHP | mpm_prefork dan mod_php | Eksekusi PHP terintegrasi langsung pada Apache, bukan PHP-FPM |
| Modul Terkonfirmasi Aktif | headers, php, rewrite, ssl | Mendukung PHP, penulisan ulang URL, enkripsi TLS, dan header keamanan |
| DocumentRoot Utama Apache | /var/www/html | Direktori bawaan Apache tetap terpisah dari aplikasi proyek |
| VirtualHost Aplikasi | webserver-project.test (HTTP dan HTTPS) | DocumentRoot ditetapkan ke /var/www/webserver-project/public |
| Validasi Sintaks Konfigurasi | apache2ctl configtest (Syntax OK) | Tidak ditemukan galat sintaks pada berkas konfigurasi Apache |
| Respons Awal HTTP Port 8080 | 301 Moved Permanently ke https://webserver-project.test:8443/ | Seluruh permintaan HTTP dialihkan ke kanal terenkripsi pada port 8443 |

Pemeriksaan respons awal dari mesin host terhadap permintaan HTTP melalui port 8080 mengonfirmasi bahwa Apache mengembalikan kode status 301 Moved Permanently menuju alamat https://webserver-project.test:8443/ sebagaimana direncanakan pada Gambar 2.5. Selain itu, header respons Server hanya menampilkan Apache tanpa menyertakan informasi nomor versi.

[PLACEHOLDER GAMBAR 2.5: Tangkapan layar output terminal pengujian curl dari host ke port 8080 menampilkan status 301 Moved Permanently menuju https://webserver-project.test:8443/ (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 2.5 Verifikasi Pengalihan Permanen HTTP ke HTTPS pada Layanan Apache

#### Integrasi PHP dan MariaDB

Pemrosesan skrip aplikasi dinamis dijalankan memakai PHP versi 8.3.6 yang terintegrasi ke Apache 2.4.58 melalui modul mod_php bersama mpm_prefork. Pada pemeriksaan lingkungan menggunakan perintah php -m di sisi CLI, modul PHP yang terdeteksi antara lain Core, PDO, pdo_mysql, mysqli, mysqlnd, session, openssl, mbstring, hash, json, sodium, Zend OPcache, serta modul standar lainnya (seperti calendar, ctype, date, exif, FFI, fileinfo, filter, ftp, gettext, iconv, libxml, pcntl, pcre, Phar, posix, random, readline, Reflection, shmop, sockets, SPL, standard, sysvmsg, sysvsem, sysvshm, tokenizer, dan zlib). Perlu ditegaskan bahwa daftar modul tersebut berasal dari SAPI PHP CLI sehingga tidak dapat otomatis diklaim identik dengan daftar modul runtime SAPI Apache tanpa pemeriksaan runtime Apache tambahan.

Sebagai lapisan penyimpanan data, mesin virtual menjalankan MariaDB versi 10.11.14 dengan status layanan active dan listening terbatas hanya pada alamat loopback 127.0.0.1:3306. Tampilan pemeriksaan versi PHP serta status layanan MariaDB direncanakan ditampilkan pada Gambar 2.6.

[PLACEHOLDER GAMBAR 2.6: Tangkapan layar output terminal pemeriksaan versi PHP 8.3.6, status layanan mariadb active, dan port listening 127.0.0.1:3306 (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 2.6 Status Layanan MariaDB dan Pemeriksaan Lingkungan PHP pada Ubuntu Server

Pada sisi basis data, hasil pemeriksaan hak akses akun aplikasi webapp@localhost mengonfirmasi keberadaan basis data webserver_db dengan tiga tabel yang tercakup pada kebijakan hak akses, yaitu users, audit_logs, dan rate_limits. Rincian definisi kolom setiap tabel melalui perintah inspeksi skema belum diperoleh pada pemeriksaan terminal kali ini sehingga struktur kolom rinci tetap dicatat sebagai Perlu konfirmasi.

#### Deployment Aplikasi Web

Berkas aplikasi ditempatkan pada direktori /var/www/webserver-project dengan DocumentRoot VirtualHost diarahkan khusus ke subdirektori /var/www/webserver-project/public. Tata letak tersebut memisahkan titik masuk berkas web publik dari subdirektori internal proyek seperti config (yang menyimpan /var/www/webserver-project/config/database.php), src, database, tests, docs, deploy, dan scripts sehingga berkas konfigurasi serta kode pendukung berada di luar jangkauan permintaan HTTP langsung.

Di dalam direktori /var/www/webserver-project/public, tujuh berkas PHP yang teramati pada pemeriksaan adalah login.php, logout.php, index.php, create.php, edit.php, delete.php, dan profile.php. Ketujuh berkas tersebut tidak diklaim sebagai daftar lengkap seluruh berkas PHP di dalam DocumentRoot karena perintah pencarian sebelumnya memakai path placeholder yang gagal, sehingga inventarisasi lengkap seluruh berkas aplikasi tetap memerlukan pemeriksaan lanjutan.

Verifikasi akses HTTPS dari mesin host menuju port 8443 dengan nama host webserver-project.test menunjukkan bahwa aplikasi telah aktif merespons permintaan tanpa sesi melalui status 303 See Other menuju login.php?next=index.php, disertai pengiriman cookie sesi HTTPS dengan atribut Secure, HttpOnly, dan SameSite=Lax (tanpa mencantumkan nilai cookie). Pemeriksaan ini baru mengonfirmasi respons awal layanan HTTPS melalui klien terminal dan belum mencakup verifikasi antarmuka aplikasi secara penuh di peramban web, sebagaimana dicatat pada Gambar 2.7.

[PLACEHOLDER GAMBAR 2.7: Tangkapan layar peramban web menampilkan halaman login aplikasi pada https://webserver-project.test:8443/ (sumber: belum dilakukan verifikasi peramban web, tangkapan layar belum disimpan pada repositori)]

Gambar 2.7 Tampilan Antarmuka Halaman Login Aplikasi Web pada Peramban

### 2.4 Implementasi Keamanan Server

#### Pengamanan Akun dan Hak Akses

Pengelolaan akun pada sistem operasi guest memisahkan aktivitas administrasi harian dari akun superuser root. Akses masuk jarak jauh melalui SSH dibatasi hanya untuk akun non-root cahya sambil menonaktifkan login root langsung agar setiap tindakan administratif diawali melalui akun pengguna biasa sesuai praktik penguatan server Linux (Hartanto et al., 2026). Hasil pemeriksaan hak eskalasi menunjukkan akun cahya memiliki kewenangan sudo (ALL : ALL) ALL untuk menjalankan perintah administratif pada lingkungan laboratorium ini, yang pada skenario produksi idealnya diperketat ke perintah spesifik sesuai prinsip hak akses minimum.

Pada lapisan sistem berkas, isolasi kewenangan diterapkan antara pemilik kode (cahya) dan proses web server (www-data). Direktori utama proyek /var/www/webserver-project beserta subdirektori config, public, dan src menggunakan kepemilikan cahya:www-data dengan mode drwxr-x--- (750). Berkas konfigurasi basis data /var/www/webserver-project/config/database.php serta berkas endpoint PHP yang terlihat pada public memiliki kepemilikan cahya:www-data dan mode -rw-r----- (640), sehingga proses Apache hanya dapat membaca berkas tanpa hak tulis dan pengguna lain tidak memperoleh akses. Direktori pendukung seperti tests, docs, deploy, dan database sebagian besar dimiliki cahya:cahya, sementara direktori scripts dimiliki cahya:cahya dengan mode drwxrwxr-x (775).

#### Pengamanan SSH

Layanan OpenSSH versi 9.6p1 Ubuntu-3ubuntu13.20 berstatus active dan mendengarkan koneksi pada port 22 di seluruh antarmuka guest (0.0.0.0:22 dan [::]:22). Penguatan layanan difokuskan pada penutupan akses login root langsung, penghapusan autentikasi berbasis kata sandi, dan pembatasan akun yang diizinkan masuk agar memperkecil risiko serangan brute force (Hartanto et al., 2026). Parameter konfigurasi efektif hasil pemeriksaan perintah sshd -T dirangkum pada Tabel 2.3 dan direncanakan dilengkapi bukti visual pada Gambar 2.8.

Tabel 2.3 Konfigurasi Efektif Pengamanan OpenSSH Berdasarkan Pemeriksaan sshd -T

| Parameter sshd -T | Nilai Efektif | Tujuan Pengamanan |
| :--- | :--- | :--- |
| PermitRootLogin | no | Menonaktifkan akses login langsung menggunakan akun root |
| PubkeyAuthentication | yes | Mengaktifkan autentikasi berbasis pasangan kunci kriptografis |
| PasswordAuthentication | no | Menonaktifkan login berbasis kata sandi untuk menekan risiko brute force |
| KbdInteractiveAuthentication | no | Menutup metode autentikasi interaktif berbasis kata sandi atau tantangan teks |
| PermitEmptyPasswords | no | Mencegah akses menggunakan akun dengan kata sandi kosong |
| AllowTcpForwarding | no | Menonaktifkan penerusan saluran TCP melalui sesi SSH |
| AllowUsers | cahya | Membatasi akses login SSH hanya kepada akun non-root cahya |

[PLACEHOLDER GAMBAR 2.8: Tangkapan layar output terminal pemeriksaan konfigurasi efektif sshd -T pada OpenSSH Ubuntu Server (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 2.8 Hasil Pemeriksaan Konfigurasi Efektif OpenSSH pada Ubuntu Server

Pemeriksaan terhadap sshd -T pada Tabel 2.3 memverifikasi konfigurasi efektif yang berlaku pada daemon OpenSSH, tetapi belum berupa uji login negatif aktif dari klien penguji. Pada tingkat jaringan host, perlu dicatat bahwa aturan NAT port forwarding VirtualBox untuk SSH port 2222 memiliki host IP binding kosong sehingga tidak dibatasi secara eksplisit ke 127.0.0.1, meskipun pada sisi guest lalu lintas sumber IPv4 menuju port 22 disaring lebih lanjut oleh UFW.

#### Konfigurasi UFW

Pengamanan perimeter jaringan pada guest dijalankan menggunakan UFW versi 0.36.2 yang berstatus active. Kebijakan bawaan ditetapkan pada default incoming deny, default outgoing allow, dan routed disabled agar seluruh koneksi masuk yang tidak diizinkan secara eksplisit ditolak, sejalan dengan strategi pengurangan permukaan serangan jaringan pada server Linux (Hartanto et al., 2026).

Lalu lintas masuk hanya dibuka untuk tiga layanan utama, yaitu SSH 22/tcp khusus dari alamat IPv4 10.0.2.2 (gateway jaringan NAT VirtualBox), serta HTTP 80/tcp dan HTTPS 443/tcp dari Anywhere untuk IPv4 maupun IPv6. Keterkaitan antara status port listening setiap layanan dan kebijakan penyaringan UFW disajikan pada Tabel 2.4 serta direncanakan ditampilkan pada Gambar 2.9.

Tabel 2.4 Ringkasan Port Listening dan Aturan Firewall UFW pada Guest

| Layanan | Port Listening Guest | Aturan UFW | Keterangan Keamanan |
| :--- | :--- | :--- | :--- |
| OpenSSH | 0.0.0.0:22 dan [::]:22 | Diizinkan 22/tcp dari 10.0.2.2 | Sumber IPv4 SSH dibatasi ke gateway NAT VirtualBox |
| Apache HTTP | Seluruh antarmuka port 80 | Diizinkan 80/tcp dari Anywhere (IPv4 dan IPv6) | Melayani permintaan awal untuk pengalihan 301 ke HTTPS |
| Apache HTTPS | Seluruh antarmuka port 443 | Diizinkan 443/tcp dari Anywhere (IPv4 dan IPv6) | Melayani trafik terenkripsi TLS menuju aplikasi web |
| MariaDB | 127.0.0.1:3306 | Tidak dibuka pada UFW (tertolak default deny) | Hanya menerima koneksi lokal dari dalam mesin virtual |

[PLACEHOLDER GAMBAR 2.9: Tangkapan layar output terminal ufw status verbose dan pemeriksaan port listening pada Ubuntu Server (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 2.9 Status Firewall UFW dan Daftar Port Listening pada Ubuntu Server

#### Implementasi Fail2ban

Untuk melengkapi pembatasan firewall dan konfigurasi SSH, server menjalankan Fail2ban versi 1.0.2 dengan status active sebagai mekanisme pemantauan log dan pemblokiran otomatis terhadap percobaan akses gagal berulang (Hartanto et al., 2026). Hasil pemeriksaan menunjukkan dua jail aktif yang terkonfigurasi, yaitu sshd untuk melindungi layanan OpenSSH dan apache-auth untuk memantau kegagalan autentikasi pada layanan Apache.

Kedua jail tersebut menggunakan parameter ambang batas yang seragam, yakni maxretry sebanyak 5 kali percobaan gagal, jendela waktu pengamatan findtime selama 600 detik (10 menit), serta durasi pemblokiran bantime selama 900 detik (15 menit). Pada saat pemeriksaan dilakukan, penghitung total failed dan total banned pada kedua jail bernilai 0. Karena tidak dilakukan simulasi serangan atau uji pemblokiran aktif, verifikasi Fail2ban terbatas pada status layanan, keaktifan jail, dan parameter ambang batas yang terpasang. Rencana dokumentasi visual status Fail2ban dicatat pada Gambar 2.10.

[PLACEHOLDER GAMBAR 2.10: Tangkapan layar output terminal status jail sshd dan apache-auth beserta parameter ambang batas pada Fail2ban (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 2.10 Status Jail sshd dan apache-auth pada Layanan Fail2ban

#### Pengamanan HTTPS dan Security Headers

Seluruh akses web diarahkan ke jalur terenkripsi melalui pengalihan 301 Moved Permanently dari HTTP port 8080 menuju https://webserver-project.test:8443/. Hasil pemeriksaan sertifikat TLS menunjukkan nilai subject dan issuer yang identik, yaitu CN=webserver-project.test dengan organisasi WebServer Project Lab, sehingga sertifikat teridentifikasi sebagai sertifikat self-issued atau self-signed. Sertifikat tersebut memuat Subject Alternative Name (SAN) berupa DNS:webserver-project.test dan IP Address:127.0.0.1 dengan masa berlaku mulai 28 November 2026 sampai 2 Maret 2029. Pengujian dari mesin host menggunakan curl tanpa opsi -k pada nama host webserver-project.test berhasil memperoleh respons HTTPS tanpa galat validasi sertifikat, yang membuktikan sertifikat tersebut diterima oleh trust store host pada saat pemeriksaan (tanpa mengklaim jenis alat atau otoritas sertifikat lokal tertentu karena tidak terdapat bukti pendukung).

Agar keamanan komunikasi web tidak berhenti pada enkripsi lapisan transportasi sebagaimana disoroti oleh Triyason (2026), respons HTTPS dilengkapi serangkaian HTTP security headers, pengaturan pengendalian tembolok untuk halaman dinamis, penyembunyian nomor versi pada header Server, serta atribut keamanan pada cookie sesi. Rincian header dan atribut cookie hasil pemeriksaan tercantum pada Tabel 2.5 dan direncanakan ditampilkan pada Gambar 2.11.

Tabel 2.5 Ringkasan HTTP Security Headers, Pengendalian Tembolok, dan Cookie Sesi pada Respons HTTPS

| Header atau Komponen | Nilai Hasil Pemeriksaan | Fungsi Pengamanan |
| :--- | :--- | :--- |
| X-Frame-Options | DENY | Mencegah penyematan halaman web di dalam bingkai untuk meredam clickjacking |
| X-Content-Type-Options | nosniff | Mencegah peramban menafsirkan tipe MIME konten di luar deklarasi server |
| Referrer-Policy | strict-origin-when-cross-origin | Membatasi pengiriman informasi URL perujuk saat berpindah lintas asal |
| Content-Security-Policy | default-src 'self', style-src 'self', script-src 'none', img-src 'self', form-action 'self', base-uri 'self', frame-ancestors 'none', object-src 'none' (dipisahkan titik koma pada header HTTP aktual) | Membatasi sumber konten, memblokir eksekusi skrip sisi klien guna meredam XSS, serta mencegah framing lewat frame-ancestors |
| Permissions-Policy | geolocation=(), microphone=(), camera=() | Menonaktifkan izin akses fitur peramban sensitif yang tidak diperlukan aplikasi |
| Strict-Transport-Security | max-age=300 | Menerapkan HSTS tahap laboratorium lokal selama 300 detik |
| Cache-Control dan Pragma | no-store, private dan no-cache | Mencegah penyimpanan salinan tembolok halaman dinamis sensitif |
| Server | Apache (tanpa nomor versi) | Mengurangi kebocoran informasi versi perangkat lunak web server |
| Cookie Sesi HTTPS | Atribut Secure, HttpOnly, dan SameSite=Lax (nilai cookie tidak dicantumkan) | Memastikan pengenal sesi hanya melintas di HTTPS, terlindung dari akses skrip, dan dibatasi pada permintaan lintas situs |

[PLACEHOLDER GAMBAR 2.11: Tangkapan layar output terminal pengujian curl tanpa opsi -k menuju https://webserver-project.test:8443/ menampilkan validasi sertifikat dan HTTP security headers tersanitasi tanpa nilai cookie (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 2.11 Hasil Verifikasi Respons HTTPS, Sertifikat TLS, dan HTTP Security Headers

Sebagaimana terlihat pada Tabel 2.5, kebijakan Strict-Transport-Security masih menggunakan nilai max-age=300 (lima menit) yang wajar untuk lingkungan uji laboratorium lokal agar memudahkan penyesuaian konfigurasi, berbeda dari standar lingkungan produksi yang mensyaratkan durasi minimal satu tahun (Triyason, 2026).

#### Pengamanan Aplikasi dan Database

Pengamanan lapisan eksekusi PHP untuk Apache diterapkan melalui berkas konfigurasi /etc/php/8.3/apache2/conf.d/99-hardening.ini. Berkas ini mengatur penyembunyian versi PHP, penonaktifan tampilan galat ke klien, penguatan sesi, pembatasan unggahan dan alokasi sumber daya, penonaktifan fungsi eksekusi perintah sistem operasi, serta penyetelan OPcache sebagaimana dirangkum pada Tabel 2.6.

Tabel 2.6 Ringkasan Direktif pada Berkas Hardening PHP Apache (99-hardening.ini)

| Kelompok Pengaturan | Direktif dan Nilai pada Berkas Konfigurasi | Tujuan Pengamanan |
| :--- | :--- | :--- |
| Kebocoran Informasi dan Log | expose_php Off, display_errors Off, display_startup_errors Off, log_errors On, zend.exception_ignore_args On | Menyembunyikan tanda tangan PHP dan rincian galat dari klien sambil tetap mencatat log di server |
| Pengamanan Sesi PHP | session.gc_maxlifetime 1800, session.use_strict_mode 1, session.use_only_cookies 1, session.use_trans_sid 0, session.cookie_httponly 1, session.cookie_samesite Lax | Membatasi masa aktif sesi 30 menit, menolak ID sesi tidak sah, dan mengamankan cookie sesi |
| Pembatasan Sumber Daya dan Akses | file_uploads Off, post_max_size 1M, memory_limit 64M, max_input_vars 100, allow_url_fopen Off | Menutup unggahan berkas, membatasi beban memori dan masukan, serta mencegah pembacaan berkas jarak jauh |
| Penonaktifan Fungsi Proses | disable_functions meliputi exec, shell_exec, system, passthru, proc_open, popen, pcntl_exec | Memperkecil dampak eksekusi perintah shell apabila terjadi celah pada skrip aplikasi |
| Optimasi OPcache | OPcache aktif dengan memory 32M, interned strings buffer 8, max accelerated files 2000, validate timestamps 1, revalidate frequency 2 | Menjaga efisiensi eksekusi skrip PHP di dalam batas memori VM yang terbatas |

Berbeda dari rincian pada Tabel 2.6, pemeriksaan melalui SAPI PHP CLI menampilkan nilai yang tidak sama, antara lain expose_php On, file_uploads On, memory_limit -1, serta flag cookie sesi bernilai Off. Perbedaan tersebut wajar karena PHP CLI dan modul Apache mod_php menggunakan konfigurasi SAPI yang terpisah, sehingga kondisi hardening web server tidak boleh disimpulkan dari hasil CLI. Selain itu, walaupun berkas /etc/php/8.3/apache2/conf.d/99-hardening.ini telah diperiksa isinya, belum seluruh direktif pada berkas tersebut dikonfirmasi langsung melalui runtime PHP Apache.

Pada lapisan basis data, penguatan MariaDB 10.11.14 dikonfigurasi melalui /etc/mysql/mariadb.conf.d/60-hardening.cnf dengan empat variabel efektif yang telah diverifikasi bersama isolasi port listening pada 127.0.0.1:3306. Di sisi otorisasi pengguna basis data, pemeriksaan terbaru memperbarui catatan dokumentasi lama karena akun aplikasi aktual pada MariaDB adalah webapp@localhost, bukan webserver_app@localhost. Akun webapp@localhost hanya diberi hak global USAGE dan hak akses tabel secara selektif sesuai prinsip hak akses minimum, khususnya membatasi tabel audit_logs hanya pada SELECT dan INSERT agar akun aplikasi tidak memiliki hak ubah maupun hapus terhadap catatan audit. Rincian konfigurasi MariaDB dan hak akses tersanitasi (tanpa menyalin hash kata sandi dari keluaran SHOW GRANTS) disajikan pada Tabel 2.7.

Tabel 2.7 Ringkasan Hardening MariaDB (60-hardening.cnf) dan Hak Akses Akun webapp@localhost

| Komponen Database | Konfigurasi atau Hak Akses Tersanitasi | Status Pemeriksaan dan Tujuan |
| :--- | :--- | :--- |
| Pengikatan Jaringan | bind-address 127.0.0.1 (efektif 127.0.0.1, listening 127.0.0.1:3306) | Membatasi akses basis data hanya dari proses lokal di dalam mesin virtual |
| Pembatasan Berkas Lokal | local_infile 0 (efektif OFF) | Mencegah pemuatan berkas lokal arbitrer melalui perintah SQL |
| Batas Koneksi dan Memori | max_connections 40 (efektif 40), innodb_buffer_pool_size 128M (pada berkas) | Menyesuaikan batas koneksi dan penyangga InnoDB dengan kapasitas RAM VM 1536 MB |
| Pencatatan Kueri Lambat | slow_query_log 1 (efektif ON), long_query_time 1 (pada berkas) | Mendukung pemantauan kueri lambat melebihi 1 detik |
| Hak Global webapp@localhost | USAGE | Tidak memberi kewenangan administratif global kepada akun aplikasi |
| Hak Tabel users dan rate_limits | SELECT, INSERT, UPDATE, DELETE pada webserver_db.users dan webserver_db.rate_limits | Mendukung operasi aplikasi sesuai kebutuhan fungsional pada kedua tabel tersebut |
| Hak Tabel audit_logs | SELECT dan INSERT pada webserver_db.audit_logs | Mencegah operasi UPDATE dan DELETE terhadap catatan audit melalui akun aplikasi |

Pemeriksaan pada Tabel 2.7 memverifikasi susunan hak akses (grants) secara konfigurasi, tetapi belum mencakup uji penolakan akses tabel secara aktif terhadap akun webapp@localhost. Demikian pula pada tingkat kode aplikasi, pengalihan anonim ke login.php, cookie sesi aman, berkas endpoint yang teramati, dan pembatasan hak akses tabel audit_logs baru menunjukkan kesiapan infrastruktur pendukung, belum membuktikan penegakan RBAC di sisi server maupun pencatatan audit log sebagaimana ditekankan oleh Romadhan dan Mansur (2026). Oleh karena pemeriksaan lengkap atas kode sumber serta pengujian aktif untuk RBAC tiap peran, proteksi akun admin, indikator status kata sandi, CSRF, rate limiting, dan audit logging secara end-to-end belum dilakukan, aspek keamanan aplikasi tersebut tidak diklaim telah terverifikasi penuh.

### 2.5 Pengujian dan Evaluasi

#### Pengujian Fungsional dan Keamanan

Verifikasi sistem dilaksanakan secara ringkas melalui pemeriksaan keluaran terminal langsung dari mesin host dan mesin virtual guest, lalu dihimpun sebagai catatan verifikasi melalui percakapan tanpa mengklaim penyimpanan berkas log mentah di repositori. Pengujian difokuskan pada ketersediaan layanan utama, alur pengalihan HTTP ke HTTPS, validasi sertifikat TLS dari host, keberadaan HTTP security headers serta atribut cookie sesi, dan verifikasi konfigurasi efektif pada UFW, OpenSSH, Fail2ban, PHP Apache, serta MariaDB. Ringkasan hasil pemeriksaan disajikan pada Tabel 2.8 dan rencananya didokumentasikan secara visual pada Gambar 2.12.

Tabel 2.8 Ringkasan Hasil Verifikasi Fungsional dan Keamanan Inti

| Aspek yang Diperiksa | Metode dan Indikator Pemeriksaan | Hasil Pengamatan |
| :--- | :--- | :--- |
| Ketersediaan Layanan dan Konfigurasi Apache | Status layanan sistem, VirtualHost webserver-project.test, modul aktif, dan apache2ctl configtest | Apache, MariaDB, SSH, dan Fail2ban berstatus active, empat modul inti Apache aktif, dan configtest menghasilkan Syntax OK |
| Pengalihan HTTP ke HTTPS | Permintaan curl dari host menuju port 8080 | Mengembalikan status 301 Moved Permanently menuju https://webserver-project.test:8443/ |
| Respons Awal HTTPS dan Validasi Sertifikat | Permintaan curl dari host ke port 8443 tanpa opsi -k pada nama host webserver-project.test | Validasi sertifikat berhasil tanpa galat dan mengembalikan 303 See Other ke login.php?next=index.php |
| HTTP Security Headers dan Cookie Sesi | Inspeksi header respons HTTPS dan flag cookie tanpa mencantumkan nilai cookie | X-Frame-Options, X-Content-Type-Options, Referrer-Policy, CSP, Permissions-Policy, HSTS max-age=300, Cache-Control, Pragma, Server Apache tanpa versi, serta cookie Secure, HttpOnly, dan SameSite=Lax terlihat aktif |
| Firewall UFW dan Port Listening | Pemeriksaan status UFW dan soket listening layanan | UFW active (default deny incoming, allow outgoing, routed disabled), SSH 22/tcp hanya dari 10.0.2.2, HTTP/HTTPS Anywhere, dan MariaDB hanya pada 127.0.0.1:3306 |
| Konfigurasi Efektif SSH dan Fail2ban | Pemeriksaan sshd -T dan status jail Fail2ban | Tujuh parameter hardening SSH efektif (PermitRootLogin no, PasswordAuthentication no, PubkeyAuthentication yes, AllowUsers cahya) dan dua jail Fail2ban (sshd, apache-auth) aktif dengan maxretry 5, findtime 600 detik, bantime 900 detik, failed 0, banned 0 |
| Hardening PHP Apache, MariaDB, dan Hak Akses DB | Pemeriksaan 99-hardening.ini, 60-hardening.cnf, variabel efektif MariaDB, dan SHOW GRANTS tersanitasi | Berkas hardening PHP dan MariaDB terpasang, variabel efektif utama MariaDB aktif, dan akun webapp@localhost terbatas pada global USAGE serta SELECT dan INSERT khusus untuk audit_logs |

[PLACEHOLDER GAMBAR 2.12: Tangkapan layar ringkasan output terminal verifikasi curl HTTPS tanpa opsi -k, ufw status verbose, sshd -T, status Fail2ban, dan hak akses webapp@localhost tersanitasi (sumber: catatan verifikasi percakapan, tangkapan layar belum disimpan pada repositori)]

Gambar 2.12 Ringkasan Output Verifikasi Layanan dan Keamanan pada Mesin Virtual

Secara objektif, hasil pada Tabel 2.8 membuktikan kesesuaian konfigurasi efektif dan respons awal layanan web, tetapi belum mencakup seluruh pengujian operasional secara penuh. Aspek yang belum dibuktikan pada tahap ini meliputi login autentikasi lengkap melalui peramban web, pengujian aksesibilitas antarmuka peramban, pengujian RBAC aktif untuk setiap peran pengguna, uji penolakan akses negatif pada tabel basis data, uji login SSH negatif, uji pemblokiran aktif pada Fail2ban, verifikasi runtime Apache untuk seluruh direktif PHP, serta pengujian end-to-end atas kontrol CSRF, rate limiting, dan audit logging beserta pemeriksaan lengkap kode sumber aplikasi.

#### Evaluasi dan Troubleshooting

Pemantauan kondisi sumber daya saat pemeriksaan menunjukkan bahwa alokasi VM sebesar 2 vCPU dan 1536 MB (terbaca sekitar 1,4 GiB pada guest) mampu menjalankan keempat layanan utama (Apache, MariaDB, SSH, dan Fail2ban) secara stabil tanpa menggunakan ruang swap guest sebesar 2 GiB, sementara root filesystem LVM guest 12G terpakai 6,1G atau 58% (tersedia 4,6G). Sebaliknya, pada mesin host Linux Mint 22.3 Zena berkapasitas RAM total 3,3 GiB, ruang memori tersedia hanya sekitar 356 MiB dengan pemakaian swap host 878 MiB dari 6 GiB (meskipun partisi root host 234G baru terpakai 39G atau 18%). Kondisi keterbatasan memori host tersebut sejalan dengan kebutuhan pengendalian alokasi RAM mesin virtual mengingat overhead throughput memori pada VirtualBox (Tarasiuk et al., 2024).

Dari sisi keamanan konfigurasi, evaluasi mencatat tiga hal yang perlu diperhatikan untuk penyempurnaan lanjutan. Pertama, aturan NAT port forwarding SSH pada VirtualBox (port host 2222) memiliki host IP binding kosong sehingga tidak dibatasi eksplisit ke 127.0.0.1 pada sisi host, berbeda dengan aturan HTTP dan HTTPS. Kedua, nilai HSTS max-age=300 masih berada pada tahap laboratorium dan belum memenuhi ambang produksi minimal satu tahun (Triyason, 2026). Ketiga, hak sudo pada akun cahya masih bersifat penuh ((ALL : ALL) ALL) dan sejumlah pengujian negatif maupun fungsional lintas peran masih perlu dijalankan.

Selama proses pemeriksaan teknis, muncul tiga kendala nyata yang berhasil diidentifikasi dan diselesaikan sebagaimana dirangkum pada Tabel 2.9.

Tabel 2.9 Catatan Troubleshooting Nyata Selama Pemeriksaan Sistem

| Kendala yang Ditemukan | Akar Masalah | Penanganan dan Hasil Verifikasi |
| :--- | :--- | :--- |
| Kueri pemeriksaan hak akses basis data untuk akun webserver_app@localhost gagal | Akun webserver_app@localhost yang tercantum pada catatan lama tidak tersedia pada instansi MariaDB aktual | Daftar akun MariaDB diperiksa sehingga teridentifikasi akun aplikasi aktual adalah webapp@localhost, lalu pemeriksaan SHOW GRANTS diarahkan ke akun tersebut tanpa menyalin hash kata sandi |
| Hasil pemeriksaan konfigurasi PHP melalui CLI tidak mencerminkan pengaturan hardening web server | PHP CLI menampilkan nilai berbeda (seperti expose_php On, file_uploads On, memory_limit -1, dan flag cookie sesi Off) karena menggunakan SAPI terpisah dari Apache | Pemeriksaan diarahkan langsung ke berkas konfigurasi SAPI Apache pada /etc/php/8.3/apache2/conf.d/99-hardening.ini dengan catatan perlunya verifikasi runtime Apache lanjutan |
| Beberapa catatan pada dokumentasi implementasi lama tidak cocok dengan kondisi runtime terbaru | Perubahan konfigurasi selama proses implementasi menyebabkan perbedaan dengan dokumentasi awal (seperti redirect HTTP ke HTTPS, berkas hardening PHP dan MariaDB, serta nama akun DB) | Seluruh uraian laporan diselaraskan dengan hasil pemeriksaan runtime terbaru dan perbedaan dicatat secara transparan sebagai pembaruan verifikasi, bukan kegagalan layanan |

## BAB III PENUTUP

### 3.1 Kesimpulan

Berdasarkan perancangan, implementasi, pengamanan, dan hasil verifikasi keluaran terminal yang telah dilakukan pada proyek "Implementasi & Securing Web Server pada Lingkungan Virtual", dapat ditarik tiga kesimpulan utama berikut:

1. Layanan web server berbasis tumpukan LAMP berhasil dirancang dan diimplementasikan di atas sistem operasi Ubuntu Server 24.04.5 LTS (kernel 6.8.0-151-generic, hostname ubuntu-web-server) pada mesin virtual Ubuntu-Server-Web melalui Oracle VirtualBox 7.1.18r173720 dengan alokasi 2 vCPU, memori 1536 MB, serta jaringan NAT (IPv4 10.0.2.15/24). Layanan Apache 2.4.58 (mpm_prefork dan mod_php untuk PHP 8.3.6) serta MariaDB 10.11.14 beroperasi dengan status active, melayani VirtualHost webserver-project.test ber-DocumentRoot /var/www/webserver-project/public yang diakses dari mesin host melalui pemetaan /etc/hosts dan aturan NAT port forwarding (127.0.0.1:8080 ke port 80 serta 127.0.0.1:8443 ke port 443).
2. Pengamanan berlapis telah diterapkan pada sistem operasi, jaringan, layanan web, PHP, dan basis data. Lapisan sistem dan jaringan mencakup pemisahan akun non-root cahya dengan pembatasan izin berkas cahya:www-data, konfigurasi efektif OpenSSH 9.6p1 tanpa login root dan tanpa autentikasi kata sandi (PermitRootLogin no, PasswordAuthentication no, PubkeyAuthentication yes, AllowUsers cahya), firewall UFW 0.36.2 dengan kebijakan default deny incoming (SSH 22/tcp hanya dari 10.0.2.2 serta HTTP/HTTPS terbuka untuk akses web), dan Fail2ban 1.0.2 dengan dua jail aktif (sshd dan apache-auth). Lapisan web dan basis data menerapkan pengalihan permanen 301 ke HTTPS dengan sertifikat self-issued yang diterima trust store host tanpa opsi -k, enam HTTP security headers utama (CSP, HSTS max-age=300 tahap laboratorium, X-Frame-Options, X-Content-Type-Options, Referrer-Policy, dan Permissions-Policy), pengaturan Cache-Control dan Pragma, header Server tanpa versi, cookie sesi beratribut Secure, HttpOnly, dan SameSite=Lax, berkas hardening PHP Apache 99-hardening.ini, pengikatan MariaDB 60-hardening.cnf khusus 127.0.0.1:3306, serta pembatasan hak akses akun aplikasi aktual webapp@localhost (global USAGE dan khusus SELECT serta INSERT pada tabel audit_logs).
3. Verifikasi keluaran terminal mengonfirmasi bahwa layanan inti berjalan stabil (validasi apache2ctl configtest menghasilkan Syntax OK, respons HTTP 301 menuju HTTPS 303 ke login.php?next=index.php berhasil, swap guest 2 GiB tidak terpakai, dan root filesystem guest 12G terpakai 58%), sementara ruang memori host yang tersisa sekitar 356 MiB dari total 3,3 GiB dengan pemakaian swap 878 MiB menuntut pembatasan alokasi RAM mesin virtual secara proporsional. Tiga kendala pemeriksaan nyata telah ditangani, meliputi identifikasi akun basis data aktual webapp@localhost, pemisahan pemeriksaan PHP CLI dari SAPI Apache, serta penyelarasan dokumentasi lama dengan kondisi runtime terbaru. Secara objektif, verifikasi yang dilakukan baru mencakup konfigurasi efektif dan respons awal sehingga pengujian aktif seperti login peramban penuh, RBAC tiap peran, uji negatif SSH dan basis data, uji ban aktif Fail2ban, serta pengujian end-to-end aplikasi belum dibuktikan pada tahap ini.

### 3.2 Saran

Berdasarkan evaluasi konfigurasi serta batasan pengujian yang ditemukan selama pelaksanaan proyek, beberapa langkah penyempurnaan teknis yang disarankan untuk pengembangan selanjutnya meliputi:

1. Menetapkan host IP binding pada aturan NAT port forwarding SSH VirtualBox (port host 2222) secara eksplisit ke 127.0.0.1 agar pembatasan akses dari sisi mesin host setara dengan aturan HTTP dan HTTPS, bukan hanya mengandalkan penyaringan sumber IPv4 10.0.2.2 pada UFW di dalam guest.
2. Melaksanakan pengujian aktif secara lengkap untuk melengkapi verifikasi konfigurasi yang sudah ada, meliputi uji login dan aksesibilitas melalui peramban web, uji RBAC pada setiap peran pengguna, uji penolakan akses negatif pada OpenSSH serta tabel MariaDB (termasuk verifikasi penolakan UPDATE dan DELETE pada audit_logs oleh webapp@localhost), uji pemblokiran aktif Fail2ban, verifikasi runtime SAPI Apache untuk seluruh direktif 99-hardening.ini, serta pemeriksaan kode sumber dan pengujian end-to-end atas CSRF, rate limiting, dan audit logging.
3. Menyesuaikan konfigurasi ke standar produksi apabila layanan dipublikasikan di luar lingkungan laboratorium, antara lain memperpanjang durasi Strict-Transport-Security menjadi minimal satu tahun, mengganti sertifikat self-issued dengan sertifikat dari otoritas sertifikat terpercaya, serta mempersempit hak sudo akun cahya dari (ALL : ALL) ALL ke daftar perintah administratif yang diperlukan saja.
4. Melengkapi data inventaris yang masih berstatus Perlu konfirmasi (kapasitas virtual disk VDI, model disk host, partisi lain pada host, versi curl host, serta nama dan versi peramban web) beserta tangkapan layar aktual untuk menggantikan seluruh placeholder gambar pada dokumen akhir.

## BAGIAN AKHIR

### Daftar Pustaka

Penulisan judul jurnal dan nomor volume dicetak miring pada tahap pemformatan akhir dokumen sesuai gaya APA 7th Edition.

Hartanto, A., Huizen, L. M., Daru, A. F., & Surono. (2026). Penerapan hardening server Linux untuk meningkatkan keamanan sistem messaging IoT. Jurnal Transformatika, 23(2), 220-237. https://doi.org/10.26623/transformatika.v23i2.13776

Romadhan, H., & Mansur. (2026). Sistem informasi pembayaran pendidikan berbasis web menggunakan keamanan role-based access control. Sistemasi: Jurnal Sistem Informasi, 15(2), 614-627. https://doi.org/10.32520/stmsi.v15i2.5920

Tarasiuk, S., Traczuk, D., Szczepaniuk, K., Stoń, P., & Smołka, J. (2024). Performance evaluation of designated containerization and virtualization solutions using a synthetic benchmark. Journal of Computer Sciences Institute, 32, 157-162. https://doi.org/10.35784/jcsi.6231

Triyason, T. (2026). THAISE: A web security assessment framework and empirical study of 126 Thai higher education institutions. ECTI Transactions on Computer and Information Technology, 20(3), 539-549. https://doi.org/10.37936/ecti-cit.2026203.267289

### Lampiran

#### Lampiran A Ringkasan Catatan Verifikasi Melalui Percakapan (EV-001 sampai EV-011)

Seluruh data teknis pada laporan ini bersumber dari keluaran terminal yang diperiksa melalui percakapan dengan referensi internal EV-001 sampai EV-011 berstatus Catatan verifikasi melalui percakapan. Tidak ada berkas log mentah, konfigurasi mentah, maupun tangkapan layar yang diklaim tersimpan pada repositori, dan seluruh nilai sensitif (kata sandi, hash kredensial, token, maupun nilai cookie sesi) tidak dicantumkan.

| ID Referensi | Lingkup Pemeriksaan | Ringkasan Hasil Tersanitasi | Status Bukti |
| :--- | :--- | :--- | :--- |
| EV-001 | Baseline host dan guest | Host Linux Mint 22.3 Zena (Ryzen 3 3250U 2C/4T, RAM 3,3 GiB available sekitar 356 MiB, swap 6 GiB terpakai 878 MiB, root /dev/nvme0n1p2 234G terpakai 18%) dan guest Ubuntu Server 24.04.5 LTS (kernel 6.8.0-151-generic, hostname ubuntu-web-server, 2 vCPU, RAM 1536 MB terbaca 1,4 GiB, swap 2 GiB tidak terpakai, root LVM 12G terpakai 58%, IP 10.0.2.15/24, layanan Apache/MariaDB/SSH/Fail2ban active, versi Apache 2.4.58, PHP 8.3.6, MariaDB 10.11.14, UFW 0.36.2, Fail2ban 1.0.2, OpenSSH 9.6p1, OpenSSL 3.0.13) | Catatan verifikasi melalui percakapan |
| EV-002 | Konfigurasi VirtualBox dan jaringan NAT | VirtualBox 7.1.18r173720, VM Ubuntu-Server-Web running, adapter NAT cable connected, HTTP 127.0.0.1:8080 ke 80, HTTPS 127.0.0.1:8443 ke 443, SSH port 2222 ke 22 dengan host IP binding kosong, entri /etc/hosts webserver-project.test hanya ada pada host | Catatan verifikasi melalui percakapan |
| EV-003 | Respons HTTP/HTTPS dan header keamanan | HTTP 8080 mengembalikan 301 ke https://webserver-project.test:8443/, HTTPS 8443 mengembalikan 303 ke login.php?next=index.php, seluruh header keamanan utama aktif, HSTS max-age=300, Cache-Control no-store, private, Pragma no-cache, Server Apache tanpa versi, cookie sesi HTTPS berflag Secure, HttpOnly, dan SameSite=Lax | Catatan verifikasi melalui percakapan |
| EV-004 | Validasi sertifikat TLS | Pengujian curl tanpa opsi -k memakai hostname webserver-project.test berhasil tanpa galat sertifikat, sertifikat self-issued CN=webserver-project.test organisasi WebServer Project Lab, SAN DNS:webserver-project.test dan IP Address:127.0.0.1, berlaku 28 November 2026 sampai 2 Maret 2029 | Catatan verifikasi melalui percakapan |
| EV-005 | Port listening dan UFW | SSH listening 0.0.0.0:22 dan [::]:22, Apache pada port 80 dan 443, MariaDB hanya 127.0.0.1:3306, UFW active (default deny incoming, allow outgoing, routed disabled, SSH 22/tcp dari 10.0.2.2, HTTP/HTTPS Anywhere IPv4 dan IPv6) | Catatan verifikasi melalui percakapan |
| EV-006 | Konfigurasi efektif OpenSSH dan hak sudo | Parameter sshd -T (PermitRootLogin no, PubkeyAuthentication yes, PasswordAuthentication no, KbdInteractiveAuthentication no, PermitEmptyPasswords no, AllowTcpForwarding no, AllowUsers cahya) dan hak sudo cahya (ALL : ALL) ALL (bukan uji login negatif aktif) | Catatan verifikasi melalui percakapan |
| EV-007 | Status dan parameter Fail2ban | Dua jail aktif (sshd dan apache-auth) dengan maxretry 5, findtime 600 detik, bantime 900 detik, total failed 0 dan total banned 0 (tidak dilakukan uji pemblokiran aktif) | Catatan verifikasi melalui percakapan |
| EV-008 | Apache, DocumentRoot, dan izin direktori web | Main DocumentRoot /var/www/html, VirtualHost HTTP/HTTPS webserver-project.test pada /var/www/webserver-project/public, www-data, mpm_prefork, mod_php, modul headers/php/rewrite/ssl aktif, apache2ctl configtest Syntax OK, izin direktori cahya:www-data mode 750 dan berkas 640, tujuh berkas PHP terlihat di public | Catatan verifikasi melalui percakapan |
| EV-009 | Konfigurasi hardening PHP Apache | Berkas /etc/php/8.3/apache2/conf.d/99-hardening.ini mencakup expose_php Off, display_errors Off, log_errors On, penguatan sesi, pembatasan unggahan dan memori 64M, penonaktifan 7 fungsi proses, dan OPcache 32M (SAPI CLI berbeda, belum semua nilai dibuktikan via runtime Apache) | Catatan verifikasi melalui percakapan |
| EV-010 | Konfigurasi hardening MariaDB | Berkas /etc/mysql/mariadb.conf.d/60-hardening.cnf dan nilai efektif bind_address 127.0.0.1, local_infile OFF, max_connections 40, slow_query_log ON, serta long_query_time 1 dan innodb_buffer_pool_size 128M pada berkas | Catatan verifikasi melalui percakapan |
| EV-011 | Hak akses akun aplikasi MariaDB | Akun aktual webapp@localhost (bukan webserver_app@localhost) dengan global USAGE, SELECT/INSERT/UPDATE/DELETE pada users dan rate_limits, serta SELECT/INSERT pada audit_logs (tanpa password hash dan bukan uji penolakan akses aktif) | Catatan verifikasi melalui percakapan |

#### Lampiran B Matriks Cakupan Pemeriksaan dan Batasan yang Belum Dibuktikan

| Kategori | Cakupan yang Sudah Didukung Output Pemeriksaan | Cakupan yang Belum Dibuktikan atau Perlu Konfirmasi |
| :--- | :--- | :--- |
| Lingkungan Host dan VM | OS host dan guest, CPU host, RAM/swap host dan guest, root filesystem host dan guest, IPv4 guest, versi VirtualBox, adapter NAT, serta aturan port forwarding | Model disk host, partisi selain root pada host, kapasitas virtual disk VDI, versi curl host, serta nama dan versi peramban web |
| Layanan Web dan Aplikasi | Status Apache/MariaDB/SSH/Fail2ban active, mpm_prefork, mod_php, VirtualHost, apache2ctl configtest Syntax OK, izin direktori web, dan tujuh berkas PHP yang terlihat di public | Daftar lengkap seluruh berkas PHP pada DocumentRoot, pemeriksaan lengkap kode sumber aplikasi (RBAC, proteksi akun admin, indikator status kata sandi, CSRF, rate limiting, audit logging), serta uji aksesibilitas peramban web |
| Keamanan dan Pengujian Aktif | Respons HTTP 301 dan HTTPS 303, validasi sertifikat tanpa opsi -k, seluruh header keamanan HTTP, cookie sesi aman, UFW, sshd -T, status jail Fail2ban, 99-hardening.ini, 60-hardening.cnf, dan grants webapp@localhost | Login autentikasi lengkap via peramban, uji RBAC aktif tiap peran, uji negatif akses tabel DB, uji ban Fail2ban aktif, uji SSH login negatif, konfirmasi runtime Apache seluruh directive PHP, serta uji end-to-end CSRF, rate limiting, dan audit logging |

#### Lampiran C Indeks Placeholder Gambar untuk Pemformatan Dokumen Akhir

| Nomor Gambar | Judul Rencana Gambar | Sumber Kebutuhan Visual |
| :--- | :--- | :--- |
| Gambar 1.1 | Spesifikasi Perangkat Keras Mesin Host pada Terminal Linux Mint | Tangkapan layar lscpu, free -h, dan df -h host |
| Gambar 1.2 | Konfigurasi Sumber Daya Mesin Virtual Ubuntu-Server-Web pada Oracle VirtualBox | Tangkapan layar VirtualBox Settings System dan Storage |
| Gambar 1.3 | Pengaturan Adapter NAT dan Aturan Port Forwarding pada Oracle VirtualBox | Tangkapan layar VirtualBox Settings Network NAT dan Port Forwarding |
| Gambar 2.1 | Diagram Arsitektur Berlapis dan Topologi Jaringan Virtual Web Server | Diagram arsitektur rancangan proyek |
| Gambar 2.2 | Diagram Alur Pemrosesan Permintaan Layanan Web dan Administrasi Jarak Jauh | Diagram alur kerja rancangan proyek |
| Gambar 2.3 | Verifikasi Alamat IP Mesin Virtual Guest dan Pemetaan Domain Lokal pada Host | Tangkapan layar ip a guest dan /etc/hosts host |
| Gambar 2.4 | Status Layanan Apache2, Modul Aktif, dan Validasi Konfigurasi pada Ubuntu Server | Tangkapan layar status apache2, modul aktif, dan configtest |
| Gambar 2.5 | Verifikasi Pengalihan Permanen HTTP ke HTTPS pada Layanan Apache | Tangkapan layar curl host ke port 8080 (status 301) |
| Gambar 2.6 | Status Layanan MariaDB dan Pemeriksaan Lingkungan PHP pada Ubuntu Server | Tangkapan layar versi PHP, status mariadb, dan listening 127.0.0.1:3306 |
| Gambar 2.7 | Tampilan Antarmuka Halaman Login Aplikasi Web pada Peramban | Tangkapan layar peramban setelah pengujian browser dilakukan |
| Gambar 2.8 | Hasil Pemeriksaan Konfigurasi Efektif OpenSSH pada Ubuntu Server | Tangkapan layar parameter efektif sshd -T |
| Gambar 2.9 | Status Firewall UFW dan Daftar Port Listening pada Ubuntu Server | Tangkapan layar ufw status verbose dan port listening |
| Gambar 2.10 | Status Jail sshd dan apache-auth pada Layanan Fail2ban | Tangkapan layar status Fail2ban kedua jail |
| Gambar 2.11 | Hasil Verifikasi Respons HTTPS, Sertifikat TLS, dan HTTP Security Headers | Tangkapan layar curl tanpa -k dan header keamanan tersanitasi |
| Gambar 2.12 | Ringkasan Output Verifikasi Layanan dan Keamanan pada Mesin Virtual | Tangkapan layar ringkasan hasil pemeriksaan terminal tersanitasi |
