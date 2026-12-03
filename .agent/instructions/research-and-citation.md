# Panduan Riset dan Sitasi (`research-and-citation.md`)

Dokumen ini mengatur standar pencarian literatur, verifikasi metadata, pencatatan referensi, dan format sitasi proyek.

---

## 1. Standar Sitasi

- **Gaya Sitasi Sementara:** **APA 7th Edition** (kecuali pengguna menetapkan pedoman dosen/kampus yang berbeda dan mencatatnya di `docs/04-log-keputusan.md`).
- **Sitasi dalam Teks (In-Text Citation):**
  - 1 penulis: `(NamaBelakang, Tahun)` atau `NamaBelakang (Tahun)`
  - 2 penulis: `(PenulisA & PenulisB, Tahun)` atau `PenulisA dan PenulisB (Tahun)`
  - 3 penulis atau lebih: `(PenulisPertama et al., Tahun)`
  - Institusi/dokumentasi resmi: `(Apache Software Foundation, Tahun)` atau `(Canonical Ltd., Tahun)`
- **Sinkronisasi 100%:** Setiap referensi yang disitasi dalam draf wajib tercantum di `journal/bibliography.md`, dan sebaliknya, daftar pustaka akhir hanya memuat sumber yang benar-benar disitasi di laporan.

---

## 2. Kriteria Pemilihan Sumber

1. **Kebaruan:** Prioritaskan publikasi **5 tahun terakhir**, dihitung mundur dari tanggal pencarian dilakukan. Sumber klasik/seminal atau RFC/standar teknis yang lebih lama hanya digunakan apabila fundamental dan alasannya dicatat.
2. **Kualitas Sumber:**
   - **Prioritas Utama:** Artikel jurnal ilmiah *peer-reviewed*, prosiding konferensi bereputasi, dan sumber primer penelitian.
   - **Sumber Pendukung Teknis:** Dokumentasi resmi vendor/proyek (Apache HTTP Server, Ubuntu/Canonical, Oracle VirtualBox, PHP, MariaDB, OpenSSH, UFW, Fail2ban, OWASP, NIST, CIS Benchmarks) untuk mendukung spesifikasi dan praktik keamanan teknis.
   - **Hindari:** Blog pribadi tidak terverifikasi, forum tanya-jawab anonim, atau ringkasan sekunder yang tidak dapat ditelusuri ke sumber primer.
3. **Verifikasi Status Peer-Reviewed:** Jangan pernah melabeli suatu artikel sebagai *peer-reviewed* sebelum memeriksa identitas jurnal/penerbitnya. Jika belum diperiksa, tandai sebagai `Belum diverifikasi`.

---

## 3. Verifikasi Metadata Wajib

Sebelum suatu sumber diberi status siap kutip di `journal/bibliography.md`, periksa dan catat kelengkapan metadata berikut:

- Nama lengkap seluruh penulis (atau institusi)
- Tahun terbit
- Judul artikel/dokumen secara persis
- Nama jurnal / konferensi / penerbit
- Volume dan nomor edisi (*issue*)
- Nomor halaman (atau nomor artikel)
- DOI (hanya dicantumkan jika telah diverifikasi langsung melalui Crossref atau laman penerbit; **jangan pernah menebak DOI**)
- URL resmi dan tanggal akses (khusus sumber web/dokumentasi)

---

## 4. Kompatibilitas Mendeley

- Simpan file metadata terstruktur (format `.bib` / BibTeX atau `.ris`) di direktori `journal/metadata/` agar dapat langsung diimpor ke Mendeley Reference Manager.
- Gunakan penamaan file konsisten antara PDF (jika tersedia secara legal di `journal/pdf/`) dan file metadata menggunakan ID referensi: `REF-NNN_NamaBelakang_Tahun.pdf` dan `REF-NNN_NamaBelakang_Tahun.bib`.
- Detail strategi pencarian dan klaster topik diatur pada `journal/search-strategy.md`.

---

## 5. Verifikasi Substansi Sitasi Terhadap Sumber Asli

- **Jangan menilai ketepatan sitasi hanya dari nama penulis dan tahun:** Setiap kalimat yang diberi sitasi wajib diverifikasi langsung terhadap naskah primer (`journal/pdf/` atau dokumen resmi asli), bukan hanya dari ringkasan sekunder.
- **Jangan memperluas cakupan klaim sumber:** Pastikan setiap konsep, angka, atau komponen teknologi yang disitasi benar-benar dibahas oleh penulis asli. Catatan batas cakupan untuk 4 jurnal inti (`REF-001` s.d. `REF-004`):
  - **`REF-001` (Hartanto et al., 2026):** Fokus pada *hardening* Ubuntu Server di lingkungan virtual (update paket, penonaktifan login root, *least privilege*, SSH, UFW, Fail2ban, pemantauan & respons blokir aktif berbasis log, serta RTT koneksi SSH saat serangan *brute force*). Objek layanan aplikasinya adalah MQTT/Mosquitto IoT, bukan web server Apache/PHP.
  - **`REF-002` (Tarasiuk et al., 2024):** Fokus pada benchmark sintetis SysBench (CPU, RAM, disk I/O) atas *Type-2 hypervisor* (VirtualBox, VMware, QEMU), kontainer, dan microVM pada guest `Ubuntu 22.04.4 LTS` (bukan edisi Ubuntu Server dan tidak menguji layanan jaringan). *Overhead* RAM yang menonjol bersifat spesifik pada VirtualBox, dan sumber ini **tidak** mengklaim isolasi mutlak/penuh.
  - **`REF-003` (Triyason, 2026):** Fokus pada evaluasi 7 dimensi keamanan web (TLS Version, Certificate Validation, Certificate Expiration, HSTS, CSP termasuk `frame-ancestors`, `X-Content-Type-Options`, dan atribut `Secure`/`HttpOnly` pada cookie) terhadap 126 perguruan tinggi di Thailand. **Tidak membahas `Cache-Control`**, memberi skor parsial untuk HSTS `max-age < 1 tahun`, dan menyimpulkan hubungan sumber daya institusi secara tentatif (*mengindikasikan*).
  - **`REF-004` (Romadhan & Mansur, 2026):** Fokus pada arsitektur web berlapis dengan Laravel dan MySQL, tahapan Waterfall, serta penegakan RBAC pada *middleware* sisi server (dan merekomendasikan *audit log* sebagai pengembangan lanjutan di kesimpulan). **Tidak membahas** Apache, MariaDB, LAMP, Virtual Host, *password hashing*, CSRF, *rate limiting*, maupun pembatasan hak akses akun basis data (`GRANT`).
- **Pisahkan klaim desain proyek dari sitasi literatur:** Jangan meletakkan sitasi jurnal di ujung kalimat yang menyebut nama kelas, kebijakan khusus proyek, atau konfigurasi spesifik proyek seolah-olah berasal dari jurnal tersebut.
