# Panduan Penulisan BAB I — PENDAHULUAN (`bab-1-pendahuluan.md`)

Panduan operasional ini mengatur penyusunan setiap subbab pada **BAB I PENDAHULUAN** sesuai struktur terkunci di `docs/02-struktur-laporan.md`. Kerjakan **satu subbab dalam satu siklus** mengikuti `.agent/workflows/chapter-writing.md`.

> **Pengingat:** Dokumen ini adalah panduan kerja, bukan draf isi laporan. Jangan menulis paragraf final sebelum pengguna menginstruksikan dimulainya penulisan.

---

## BAGIAN DEPAN (Cover, Kata Pengantar, Daftar Isi)

- **Cover (Halaman Sampul):** Memuat judul proyek (*Implementasi & Securing Web Server pada Lingkungan Virtual*), jenis laporan/mata kuliah (*Sistem Operasi*), nama dan NIM penyusun, kelas/program studi/fakultas/kampus, serta tahun penyusunan. **Seluruh identitas penyusun, NIM, nama dosen, dan kelas wajib dikonfirmasi pengguna (`Perlu konfirmasi`) dan dilarang dikarang.**
- **Kata Pengantar:** Singkat, formal, sopan, dan proporsional (ucapan syukur, tujuan penyusunan laporan mata kuliah Sistem Operasi, ucapan terima kasih kepada dosen pengampu dan pihak terkait, serta harapan masukan) tanpa mengulang uraian teknis BAB I–II.
- **Daftar Isi:** Sinkron 100% dengan seluruh judul bab dan subbab pada `docs/02-struktur-laporan.md` serta `drafts/laporan.md` (nomor halaman diselesaikan saat pemformatan akhir di `.docx`).

---

## 1.1 Latar Belakang Masalah

- **Tujuan:** Menjelaskan urgensi akademik dan teknis di balik implementasi sekaligus pengamanan (*securing*) web server pada lingkungan virtual, serta menjembatani permasalahan tersebut dengan proyek aplikasi manajemen pengguna yang dibangun.
- **Materi yang Perlu Dibahas:**
  - Peran layanan web server dalam infrastruktur modern dan risiko keamanan yang muncul bila server dijalankan dengan konfigurasi bawaan (*default*).
  - Alasan penggunaan lingkungan virtual (isolasi pengujian, reproduktibilitas, dan efisiensi sumber daya dalam konteks pembelajaran Sistem Operasi).
  - Konteks kebutuhan pengamanan berlapis (*defense in depth*) dari lapisan sistem operasi, jaringan, layanan web, hingga aplikasi/database.
  - Pengantar singkat mengenai proyek *Implementasi & Securing Web Server pada Lingkungan Virtual*.
- **Batasan Anti-Tumpang Tindih:** Jangan membahas definisi mendalam teori Linux, VirtualBox, Apache, atau mekanisme teknis hardening (cakupan `2.1` dan `2.4`), serta jangan mencantumkan angka hasil pengujian akhir (`2.5`). Hindari kalimat pembuka klise (rujuk `.agent/instructions/anti-slop.md`).
- **Data dan Bukti yang Dibutuhkan:** Konfirmasi ruang lingkup masalah proyek dari pengguna; tidak memerlukan log implementasi rinci, namun klaim statistik ancaman (jika ada) wajib berasal dari sumber terverifikasi.
- **Referensi yang Relevan:** Klaster `K-01` (Linux/Ubuntu Server) dan `K-04` (Keamanan Linux & Hardening Server) dari `journal/search-strategy.md` (terverifikasi di `journal/bibliography.md`).
- **Kriteria Penyelesaian:** Alur argumen mengerucut secara logis menuju `1.2 Rumusan Masalah`; bebas klise; seluruh kutipan berformat APA 7th dan terdaftar di `journal/bibliography.md`; disetujui pengguna.

---

## 1.2 Rumusan Masalah

- **Tujuan:** Merumuskan pertanyaan-pertanyaan teknis yang spesifik, terukur, dan akan dijawab langsung melalui implementasi dan evaluasi di BAB II serta disintesiskan pada `3.1 Kesimpulan`.
- **Materi yang Perlu Dibahas:**
  - Pertanyaan mengenai perancangan dan implementasi web server (stack web + aplikasi) di lingkungan virtual.
  - Pertanyaan mengenai penerapan pengamanan berlapis pada tingkat sistem operasi, layanan, jaringan, aplikasi, dan database.
  - Pertanyaan mengenai pengujian, verifikasi keamanan, serta evaluasi performa/kendala sistem.
- **Batasan Anti-Tumpang Tindih:** Fokus hanya pada rumusan pertanyaan (bukan jawaban, langkah teknis, atau klaim keberhasilan). Jumlah dan ruang lingkup pertanyaan harus selaras 1-ke-1 dengan `1.3 Tujuan` dan `3.1 Kesimpulan`.
- **Data dan Bukti yang Dibutuhkan:** Persetujuan pengguna atas daftar rumusan masalah agar sesuai dengan cakupan nyata proyek.
- **Referensi yang Relevan:** Tidak wajib mengutip referensi baru (turunan langsung dari `1.1`).
- **Kriteria Penyelesaian:** Setiap poin rumusan masalah spesifik, dapat dibuktikan melalui BAB II, dan disetujui pengguna.

---

## 1.3 Tujuan

- **Tujuan:** Menyatakan target konkret yang ingin dicapai oleh proyek sebagai jawaban langsung atas setiap poin di `1.2 Rumusan Masalah`.
- **Materi yang Perlu Dibahas:**
  - Daftar tujuan teknis yang sejajar dengan setiap butir rumusan masalah (implementasi web server virtual, penerapan kontrol keamanan berlapis, dan pengujian/evaluasi sistem).
- **Batasan Anti-Tumpang Tindih:** Jangan menuliskan dampak jangka panjang/kegunaan normatif yang keluar dari target teknis, dan jangan menulis seolah-olah hasil akhir sudah tercapai (`3.1 Kesimpulan`).
- **Data dan Bukti yang Dibutuhkan:** Konsistensi langsung dengan `1.2` dan ruang lingkup proyek di `docs/01-konteks-dan-verifikasi.md`.
- **Referensi yang Relevan:** Tidak wajib.
- **Kriteria Penyelesaian:** Terdapat pemetaan korespondensi 1-ke-1 antara poin `1.2` dan `1.3`; bahasa jelas dan terukur; disetujui pengguna.

---

## 1.4 Metode

- **Tujuan:** Menjelaskan tahapan kerja sistematis dari awal perencanaan hingga evaluasi yang ditempuh dalam proyek ini.
- **Materi yang Perlu Dibahas:**
  - Alur tahapan pelaksanaan proyek (studi literatur, analisis kebutuhan & perancangan, persiapan lingkungan virtual, implementasi web server & deployment aplikasi, implementasi keamanan berlapis, pengujian & evaluasi, serta dokumentasi).
  - Diagram alir (*flowchart*) tahapan pelaksanaan (opsional jika membantu visualisasi) disertai penjelasan ringkas tiap tahap.
- **Batasan Anti-Tumpang Tindih:** Jelaskan **alur metode kerja** pada tingkat tahapan, bukan detail perintah instalasi (`2.3`–`2.4`) maupun rincian skenario kasus uji (`2.5`).
- **Data dan Bukti yang Dibutuhkan:** Konfirmasi pengguna bahwa urutan tahapan sesuai dengan proses aktual yang dijalankan pada proyek.
- **Referensi yang Relevan:** Klaster `K-09` (jika merujuk metodologi pengujian/evaluasi standar).
- **Kriteria Penyelesaian:** Seluruh tahapan mencerminkan struktur pembahasan BAB II (`2.1`–`2.5`) secara runtut tanpa tumpang tindih; disetujui pengguna.

---

## 1.5 Analisis Sistem

Subbab ini menyajikan pengantar singkat mengenai kondisi faktual lingkungan implementasi sebelum dirinci ke dalam tiga sub-subbab berikut.

### 1.5.1 Spesifikasi Perangkat Keras

- **Tujuan:** Mendokumentasikan spesifikasi perangkat keras mesin host serta alokasi sumber daya untuk mesin virtual (VM).
- **Materi yang Perlu Dibahas:**
  - Tabel spesifikasi host fisik (prosesor, RAM, penyimpanan, arsitektur).
  - Tabel alokasi sumber daya VM di VirtualBox (jumlah vCPU, alokasi RAM, kapasitas disk virtual, mode jaringan virtual).
- **Batasan Anti-Tumpang Tindih:** Hanya menyajikan inventaris faktual perangkat keras. Jangan membahas teori virtualisasi (`2.1`) atau analisis kebutuhan minimum (`2.2`).
- **Data dan Bukti yang Dibutuhkan:** **`GAP-02` (`Perlu konfirmasi`)** — output/tangkapan layar info hardware host dan konfigurasi sistem VM VirtualBox (`EV-xxx`). **Dilarang mengarang spesifikasi.**
- **Referensi yang Relevan:** Tidak wajib.
- **Kriteria Penyelesaian:** Seluruh angka spesifikasi tertaut bukti `EV-xxx` berstatus `Terverifikasi`; tabel rapi dan dirujuk dalam teks; disetujui pengguna.

### 1.5.2 Perangkat Lunak yang Digunakan

- **Tujuan:** Mendaftar seluruh perangkat lunak sistem, layanan server, alat keamanan, dan utilitas pengujian beserta versi aktual dan perannya secara ringkas.
- **Materi yang Perlu Dibutuhkan / Dibahas:**
  - Tabel daftar perangkat lunak: Host OS, Hypervisor (VirtualBox), Guest OS (Ubuntu Server), Web Server (Apache2), PHP, Database (MariaDB), Firewall (UFW), Intrusion Prevention (Fail2ban), Remote Administration (OpenSSH), serta alat pengujian/browser pendukung.
  - Kolom versi aktual dan fungsi ringkas (1 baris per komponen).
- **Batasan Anti-Tumpang Tindih:** Fungsi perangkat lunak cukup 1 kalimat ringkas pada tabel. Penjelasan konsep/arsitektur perangkat lunak masuk `2.1`, dan instalasi/konfigurasinya masuk `2.3`–`2.4`.
- **Data dan Bukti yang Dibutuhkan:** Verifikasi `CTX-01` s.d. `CTX-09` (saat ini `Catatan proyek`) dan `GAP-03` (`Perlu konfirmasi`) melalui output versi aktual (`EV-xxx`).
- **Referensi yang Relevan:** Dokumentasi resmi perangkat lunak terkait (opsional jika merujuk versi rilis/LTS).
- **Kriteria Penyelesaian:** Seluruh nama dan versi perangkat lunak berstatus `Terverifikasi` (`EV-xxx`) dan konsisten dengan `docs/01-konteks-dan-verifikasi.md`; disetujui pengguna.

### 1.5.3 Gambaran Lingkungan Implementasi

- **Tujuan:** Memberikan gambaran menyeluruh mengenai bagaimana mesin host, mesin virtual guest, jaringan NAT dengan *port forwarding*, domain lokal (`webserver-project.test`), dan klien penguji saling terhubung pada tingkat lingkungan kerja.
- **Materi yang Perlu Dibahas:**
  - Hubungan Host ↔ VirtualBox ↔ Guest Ubuntu Server.
  - Ringkasan konfigurasi jaringan VM (NAT + *port forwarding*) dan akses melalui domain lokal `webserver-project.test`.
  - Ilustrasi/diagram ringkas lingkungan implementasi (jika data topologi sudah terverifikasi).
- **Batasan Anti-Tumpang Tindih:** Fokus pada **gambaran fisik/virtual lingkungan kerja**; rancangan arsitektur layanan secara mendalam dan alur pemrosesan permintaan (*request-response*) dibahas pada `2.2`, sedangkan konfigurasi VirtualHost/UFW dibahas pada `2.3`–`2.4`.
- **Data dan Bukti yang Dibutuhkan:** Verifikasi `CTX-10`, `CTX-11` (`Catatan proyek`) dan `GAP-04` (`Perlu konfirmasi` — daftar port host → guest dan pemetaan domain) dalam `EV-xxx`.
- **Referensi yang Relevan:** Tidak wajib (dapat merujuk dokumentasi jaringan VirtualBox dari `K-02` bila perlu).
- **Kriteria Penyelesaian:** Gambaran jaringan dan domain lokal sesuai 100% dengan bukti terverifikasi; tidak bocor ke ranah konfigurasi CLI `2.3`/`2.4`; disetujui pengguna.
