# Panduan Gaya Penulisan Akademik (`writing-style.md`)

Dokumen ini mengatur standar bahasa dan struktur penyampaian teks pada seluruh draf laporan di `drafts/`.

---

## 1. Prinsip Bahasa

- Gunakan **bahasa Indonesia akademik yang natural, lugas, dan efektif** sesuai kaidah EYD V dan KBBI.
- Utamakan kalimat aktif atau pasif yang tepat sasaran sesuai konteks teknis (misalnya, penjelasan langkah implementasi dan analisis sistem menggunakan gaya objektif/impersonal).
- Hindari kalimat yang terlalu panjang dan bertumpuk; pecah gagasan majemuk agar alur logika mudah diikuti pembaca.
- Variasikan panjang dan pola pembukaan kalimat secara wajar agar teks tidak terasa monoton atau mekanis.

---

## 2. Konsistensi Istilah Teknis

- Pertahankan istilah teknis baku yang lazim di bidang Sistem Operasi dan keamanan jaringan tanpa menerjemahkan secara janggal (contoh: web server, firewall, port forwarding, security headers, rate limiting, audit logging, role-based access control).
- Pada kemunculan pertama suatu singkatan, tuliskan kepanjangannya secara jelas, misalnya: RBAC (Role-Based Access Control), CSRF (Cross-Site Request Forgery), atau UFW (Uncomplicated Firewall).
- Pastikan penulisan versi perangkat lunak, nama domain (webserver-project.test), nama layanan, dan istilah komponen seragam di seluruh bab sesuai `docs/01-konteks-dan-verifikasi.md`.

---

## 3. Format Teks Ramah Salin ke `.docx` (Khusus Isi Paragraf `drafts/laporan.md`)

Karena naskah pada `drafts/laporan.md` akan disalin langsung ke dokumen Microsoft Word (`.docx`), terapkan aturan kebersihan simbol berikut pada seluruh paragraf narasi:

- **Bebas simbol Markdown inline di dalam paragraf maupun sel tabel:** Jangan gunakan tanda bintang cetak miring (`*...*`), cetak tebal (`**...**`), maupun *backtick* (`` `...` ``) di dalam paragraf prosa maupun isi sel tabel. Penandaan cetak miring istilah asing dilakukan langsung saat pemformatan akhir di `.docx`.
- **Bebas tanda pisah panjang (*em-dash* `—` dan *en-dash* `–`):** Jangan menggunakan `—` maupun `–` di dalam narasi atau sel tabel. Gunakan tanda koma, tanda titik, kata penghubung (`s.d.` / `hingga`), atau pecah menjadi kalimat terpisah yang lebih lugas.
- **Hindari tanda baca bertumpuk:** Jangan menggunakan titik koma (`;`) dan hindari tanda titik dua (`:`) bertumpuk di tengah kalimat narasi; pecah menjadi kalimat pendek atau sedang agar mudah dibaca.
- **Heading dan blok kode tetap rapi:** Gunakan `#` hanya untuk judul bab/subbab sesuai `docs/02-struktur-laporan.md`, dan gunakan blok kode terpisah hanya ketika menampilkan cuplikan perintah terminal atau konfigurasi pada BAB II.

---

## 4. Struktur Paragraf yang Efektif

- Setiap paragraf memuat **satu gagasan utama** yang dikembangkan secara runtut dan langsung ke inti pembahasan.
- Variasikan pembukaan paragraf secara alami; hindari mengawali beberapa paragraf berurutan dengan kata benda abstrak berimbuhan `pe-...-an` (misalnya *Penyediaan...*, *Pembangunan...*, *Pengamanan...*).
- Variasikan panjang kalimat secara wajar (padukan kalimat singkat 10–18 kata dengan kalimat sedang) agar ritme bacaan terasa alami.
- Gunakan kalimat transisi yang fungsional (menunjukkan sebab-akibat, perbandingan, atau kelanjutan teknis), bukan sekadar kata sambung hiasan.
- **Dilarang merujuk nomor bab atau subbab di dalam paragraf maupun sel tabel** (seperti "dibahas pada Subbab 2.4" atau "diuraikan pada Subbab 2.1") karena terkesan seperti kerangka catatan, bukan laporan profesional. Rujukan nomor di dalam teks hanya dipakai untuk elemen visual seperti `Gambar X.Y` dan `Tabel X.Y`.
- Sajikan data perbandingan, spesifikasi, konfigurasi ringkas, atau hasil pengujian dalam bentuk **tabel** atau **daftar terstruktur** apabila lebih mudah dipahami daripada paragraf panjang, lalu berikan penjelasan analitis singkat yang merujuk ke tabel/gambar tersebut.

---

## 5. Kerapian Rujukan Visual dan Kode

- Setiap gambar (screenshot/diagram) dan tabel wajib diberi nomor berurutan per bab (misalnya, Gambar 2.1, Tabel 1.1), judul deskriptif, dan dirujuk secara eksplisit di dalam paragraf sebelum atau sesudahnya.
- Apabila tangkapan layar atau diagram untuk suatu `Gambar X.Y` belum tersedia saat penyusunan draf, cantumkan placeholder eksplisit berbentuk `[PLACEHOLDER GAMBAR X.Y: deskripsi konten visual yang dibutuhkan (tautan bukti: evidence/screenshots/EV-xxx)]` tepat di atas keterangan `Gambar X.Y Judul Gambar` tanpa memakai simbol Markdown inline maupun tanda pisah panjang.
- Cuplikan perintah atau konfigurasi ditulis dalam blok kode terpisah yang bersih, ringkas (hanya bagian relevan), dan telah disanitasi dari informasi sensitif.

---

## 6. Keterkaitan dengan Panduan Lain

- Untuk menghindari pola bahasa generik dan klise, rujuk `.agent/instructions/anti-slop.md`.
- Untuk kaidah parafrase, atribusi, dan orisinalitas, rujuk `.agent/instructions/academic-integrity.md`.
