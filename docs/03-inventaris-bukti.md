# Inventaris Bukti Teknis & Screenshot (`03-inventaris-bukti.md`)

Dokumen ini merupakan registrasi pusat seluruh bukti teknis (screenshot, output terminal/log, dan cuplikan konfigurasi tersanitasi) yang tersimpan di direktori `evidence/`.

- **Status Saat Ini:** **Belum ada berkas bukti tersimpan di `evidence/` (`0` file).** Pengumpulan bukti teknis diregistrasikan berurutan mulai `EV-001` dst. sesuai kebutuhan subbab.
- **Pedoman Verifikasi:** Rujuk `.agent/instructions/evidence-verification.md`.
- **Template Detail Bukti:** Rujuk `.agent/templates/evidence-template.md`.
- **Konvensi Penamaan File:** `EV-NNN_babX-Y_deskripsi-singkat.<ext>`
  - Screenshot → `evidence/screenshots/`
  - Output terminal / log pengujian → `evidence/logs/`
  - Cuplikan konfigurasi tersanitasi → `evidence/configs/`
- **Aturan Keamanan:** Seluruh file bukti wajib bebas dari *password*, *private key*, *token*, *session cookie*, atau kredensial lainnya (`[REDACTED]` bila perlu disamarkan).

---

## 1. Tabel Registrasi Bukti Terkumpul

| ID Bukti | Jenis | Lokasi File (`evidence/...`) | Tanggal Ambil | Sumber / Perintah Perolehan | Subbab Terkait | Kode Konteks (`01-...`) | Sanitasi | Status |
| :---: | :--- | :--- | :---: | :--- | :--- | :---: | :---: | :---: |
| — | — | *(Belum ada bukti teknis yang dikumpulkan atau diregistrasikan)* | — | — | — | — | — | `Belum ada` |

---

## 2. Daftar Kebutuhan Bukti Minimum per Subbab (Checklist Pengumpulan)

Gunakan daftar ini untuk melacak kelengkapan bukti saat pengguna mulai mengumpulkan aset teknis ke `evidence/`:

| Target Subbab | Jenis Bukti yang Diperlukan | Status Pengumpulan |
| :--- | :--- | :---: |
| **Bagian Depan** (`Cover`, `Kata Pengantar`, `Daftar Isi`) | Konfirmasi identitas penyusun (nama, NIM, kelas, prodi, dosen pengampu, tahun) — bukan bukti server | `Belum dimulai` |
| **1.5.1** Spesifikasi Perangkat Keras | Output `lscpu`, `free -h`, `df -h` host, konfigurasi VM VirtualBox (`VBoxManage showvminfo`, kapasitas disk VDI pasti), dan tangkapan layar spesifikasi host & VM | `Belum dimulai` |
| **1.5.2** Perangkat Lunak yang Digunakan | Output versi aktual OS host, VirtualBox, OS guest, Apache, PHP (CLI & `mod_php`/SAPI), MariaDB, UFW, Fail2ban, OpenSSH, OpenSSL, serta klien pengujian (`curl`, peramban web, klien SSH) | `Belum dimulai` |
| **1.5.3** Gambaran Lingkungan Implementasi | Konfigurasi NAT & *port forwarding* VirtualBox (termasuk kepastian *Host IP* seluruh aturan port), alamat IP guest (`ip a`), pemetaan `/etc/hosts` host & guest, serta tangkapan layar pengaturan jaringan VirtualBox | `Belum dimulai` |
| **2.2 & 2.3** Perancangan & Implementasi Web Server | Status layanan (`systemctl status apache2 mariadb`), modul Apache (`apache2ctl -M`) & PHP (`php -m`), cuplikan VirtualHost HTTP/HTTPS tersanitasi, `SHOW TABLES`/`SHOW CREATE TABLE` MariaDB, struktur direktori & izin berkas web, respons HTTP/HTTPS awal, dan tangkapan layar aplikasi berjalan | `Belum dimulai` |
| **2.4** Implementasi Keamanan Server | Bukti akun non-root & `sudo`, izin direktori web, `sshd -T`/`sshd_config` tersanitasi, `ufw status verbose`, `fail2ban-client status` & `jail.local` tersanitasi, konfigurasi HTTPS/TLS + detail sertifikat X.509 + `curl -Ik` tersanitasi, `SHOW GRANTS` DB tersanitasi, direktif `php.ini` hardening, bukti kontrol aplikasi (sesi, CSRF, RBAC, *rate limiting*), dan sampel `audit_logs` tersanitasi | `Belum dimulai` |
| **2.5** Pengujian dan Evaluasi *(Ringkas)* | Bukti pengujian inti secukupnya (verifikasi akses HTTP/HTTPS, fungsi pokok aplikasi, dan kontrol keamanan utama), pemeriksaan singkat sumber daya VM (`GAP-07`), serta catatan 1–3 kendala nyata bila ada (`GAP-08`) | `Belum dimulai` |
