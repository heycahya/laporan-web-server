# Konteks Teknis Proyek & Status Verifikasi Informasi (`01-konteks-dan-verifikasi.md`)

Dokumen ini menjadi *Single Source of Truth* untuk seluruh konteks teknis proyek beserta status verifikasi faktualnya.

- **Judul Proyek:** Implementasi & Securing Web Server pada Lingkungan Virtual
- **Mata Kuliah:** Sistem Operasi
- **Status Bukti Saat Ini:** **Belum ada bukti teknis (`0` file pada `evidence/`).** Seluruh spesifikasi perangkat keras, versi perangkat lunak, konfigurasi jaringan, fitur keamanan, hasil pengujian, metrik performa, dan kendala *troubleshooting* wajib dikumpulkan serta diverifikasi dari bukti primer (`EV-xxx`) sebelum ditulis sebagai fakta laporan.
- **Aturan Status** (merujuk `.agent/instructions/evidence-verification.md`):
  - **`Terverifikasi`**: Didukung bukti primer pada `docs/03-inventaris-bukti.md` (`EV-xxx`).
  - **`Catatan proyek`**: Berasal dari catatan lingkup proyek, **belum diverifikasi** dengan bukti aktual.
  - **`Perlu konfirmasi`**: Informasi belum tersedia dan wajib dilengkapi/dikonfirmasi pengguna dari lingkungan aktual.

> **Penting:** Tidak ada item pada dokumen ini yang boleh ditulis sebagai fakta final di draf laporan sebelum statusnya berubah menjadi **`Terverifikasi`** (atau diputuskan lain secara eksplisit oleh pengguna di `docs/04-log-keputusan.md`).

---

## 1. Lingkungan Sistem & Perangkat Lunak

| Kode | Komponen | Nilai / Deskripsi Saat Ini | Status | ID Bukti (`EV-xxx`) | Catatan / Bukti yang Dibutuhkan |
| :---: | :--- | :--- | :---: | :---: | :--- |
| `CTX-01` | Host OS | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Output info OS & *desktop environment* mesin host |
| `CTX-02` | Virtualisasi | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Versi *hypervisor*, nama VM, alokasi vCPU, RAM, & kapasitas pasti disk virtual (`VBoxManage showvminfo` / `showmediuminfo`) |
| `CTX-03` | Guest OS | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Output `lsb_release -a` / `/etc/os-release` dan `uname -a` pada VM |
| `CTX-04` | Web Server | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Versi web server, status `systemd`, akun proses, modul aktif, & VirtualHost tersanitasi |
| `CTX-05` | Runtime PHP | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Versi PHP CLI & SAPI web server (`mod_php` / PHP-FPM) beserta daftar modul aktif |
| `CTX-06` | Database Server | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Versi & status layanan DB, `SHOW TABLES`, & skema tabel runtime |
| `CTX-07` | Firewall | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Versi firewall (UFW) dan output `ufw status verbose` |
| `CTX-08` | Intrusion Prevention | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Versi Fail2ban, status *jail* (`fail2ban-client status`), & konfigurasi `jail.local` tersanitasi |
| `CTX-09` | Remote Administration & TLS | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Versi OpenSSH & OpenSSL beserta konfigurasi aktifnya |
| `CTX-10` | Jaringan VM | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Mode adapter, IP guest (`ip a`), dan seluruh aturan NAT *port forwarding* termasuk *Host IP* |
| `CTX-11` | Domain Lokal | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Nama domain lokal, isi pemetaan `/etc/hosts` host & guest, serta `DocumentRoot` |
| `CTX-12` | Aplikasi Web | *(Belum diverifikasi)* | `Perlu konfirmasi` | — | Arsitektur aplikasi, daftar endpoint, struktur direktori & izin berkas runtime, peran RBAC, serta tangkapan layar aplikasi berjalan |

---

## 2. Daftar Fitur Keamanan (Menunggu Verifikasi Bukti Primer)

| Kode | Aspek Keamanan | Status | ID Bukti (`EV-xxx`) | Bukti yang Dibutuhkan |
| :---: | :--- | :---: | :---: | :--- |
| `SEC-01` | HTTPS / TLS | `Perlu konfirmasi` | — | VirtualHost SSL tersanitasi, protokol/konfigurasi TLS, detail sertifikat X.509 lokal (`openssl x509 -noout ...`), dan respons HTTP/HTTPS |
| `SEC-02` | HTTP Security Headers | `Perlu konfirmasi` | — | Raw output tersanitasi `curl -I` / `curl -Ik` yang menampilkan seluruh *security headers* dan `Cache-Control` |
| `SEC-03` | SSH Hardening | `Perlu konfirmasi` | — | Output `sshd -T` / cuplikan `sshd_config` tersanitasi |
| `SEC-04` | Firewall (UFW) | `Perlu konfirmasi` | — | Output `ufw status verbose` |
| `SEC-05` | Fail2ban | `Perlu konfirmasi` | — | Konfigurasi `jail.local` tersanitasi & output `fail2ban-client status` |
| `SEC-06` | Pembatasan Hak Akses Database | `Perlu konfirmasi` | — | Output `SHOW GRANTS` akun aplikasi DB tersanitasi (tanpa password/hash) |
| `SEC-07` | PHP Hardening | `Perlu konfirmasi` | — | Direktif keamanan aktual pada `php.ini` / `conf.d` SAPI web server |
| `SEC-08` | Session Security | `Perlu konfirmasi` | — | Header `Set-Cookie` tersanitasi (`[REDACTED]`) & konfigurasi sesi aplikasi/PHP |
| `SEC-09` | CSRF Protection | `Perlu konfirmasi` | — | Bukti implementasi & pengujian penolakan permintaan tanpa/dengan token CSRF tidak valid |
| `SEC-10` | RBAC (*Role-Based Access Control*) | `Perlu konfirmasi` | — | Matriks peran, kebijakan otorisasi, bukti pengujian penolakan akses lintas peran, & screenshot antarperan |
| `SEC-11` | Rate Limiting | `Perlu konfirmasi` | — | Bukti mekanisme pembatasan frekuensi permintaan & pengujian aktivasi batas |
| `SEC-12` | Audit Logging | `Perlu konfirmasi` | — | Bukti pencatatan peristiwa keamanan & sampel baris log/tabel audit tersanitasi |

---

## 3. Pengujian Sistem (Ringkas — Menunggu Bukti Aktual)

| Kode | Jenis Pengujian | Hasil | Status | ID Bukti (`EV-xxx`) | Bukti yang Dibutuhkan |
| :---: | :--- | :--- | :---: | :---: | :--- |
| `TST-01` | Pengujian Fungsional dan Akses HTTP/HTTPS | *(Belum ada bukti)* | `Perlu konfirmasi` | — | Ringkasan bukti uji akses HTTP/HTTPS (redirect & respons dasar) serta fungsi inti aplikasi (`log` / tangkapan layar tersanitasi) |
| `TST-02` | Pengujian Keamanan Inti | *(Belum ada bukti)* | `Perlu konfirmasi` | — | Ringkasan bukti uji kontrol keamanan pokok (firewall/UFW, *security headers*, autentikasi/RBAC) secukupnya tanpa skenario berlebih |

---

## 4. Informasi Tambahan & Standar Proyek

| Kode | Subbab Terkait | Informasi yang Dibutuhkan / Ketetapan | Status |
| :---: | :--- | :--- | :---: |
| `GAP-00` | Bagian Depan (`Cover`, `Kata Pengantar`) | Identitas penyusun (nama lengkap, NIM, kelas, program studi, nama dosen pengampu, dan tanggal/tahun penyusunan) | `Perlu konfirmasi` |
| `GAP-01` | Umum / Daftar Pustaka | Standar sitasi **APA 7th Edition** (kompatibel Mendeley), 1 file draf tunggal `drafts/laporan.md`, format ramah `.docx` (`DEC-009`), larangan rujukan nomor bab/subbab & placeholder `Gambar X.Y` (`DEC-010`) | `Terverifikasi` (`DEC-003`–`DEC-010`) |
| `GAP-02` | `1.5.1` | Spesifikasi perangkat keras mesin host (CPU, RAM terdeteksi OS, swap terpisah, penyimpanan) & alokasi sumber daya VM dari bukti primer | `Perlu konfirmasi` |
| `GAP-03` | `1.5.2` | Daftar & versi lengkap seluruh perangkat lunak host, guest, dan klien pengujian (`curl`, peramban web, klien SSH, utilitas terkait) | `Perlu konfirmasi` |
| `GAP-04` | `1.5.3` & `2.2` | Topologi jaringan NAT, IP guest, seluruh aturan *port forwarding* (termasuk *Host IP* pasti), dan pemetaan `/etc/hosts` | `Perlu konfirmasi` |
| `GAP-05` | `2.2` & `2.3` | Bukti struktur aplikasi, skema basis data runtime (`SHOW TABLES`/`SHOW CREATE TABLE`), dan screenshot aplikasi berjalan | `Perlu konfirmasi` |
| `GAP-06` | `2.4` | Bukti konfigurasi akun non-root, hak `sudo`, status akun root, dan kepemilikan/izin direktori web | `Perlu konfirmasi` |
| `GAP-07` | `2.5` | Pemeriksaan singkat kondisi layanan/sumber daya VM untuk evaluasi ringkas | `Perlu konfirmasi` |
| `GAP-08` | `2.5` | Catatan singkat 1–3 kendala teknis nyata beserta solusi untuk **Troubleshooting** (seperlunya, dilarang mengarang) | `Perlu konfirmasi` |
