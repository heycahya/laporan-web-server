# Strategi Pencarian Literatur (`search-strategy.md`)

Dokumen ini menjadi pedoman pencarian jurnal ilmiah *peer-reviewed*, sumber primer, dan dokumentasi resmi agar riset literatur terfokus pada kebutuhan tiap bab laporan.

---

## 1. Kriteria Inklusi dan Eksklusi

### Kriteria Inklusi

- **Rentang Waktu:** Prioritas utama **5 tahun terakhir**, dihitung dari tanggal pencarian dilakukan (sumber klasik/RFC fundamental yang lebih tua hanya dipakai jika sangat diperlukan dan diberi catatan alasan).
- **Jenis Publikasi:** Artikel jurnal ilmiah *peer-reviewed*, prosiding konferensi bereputasi, standar/pedoman keamanan resmi (mis. NIST, OWASP, RFC IETF), dan dokumentasi resmi perangkat lunak.
- **Bahasa:** Bahasa Inggris dan/atau Bahasa Indonesia dari jurnal terakreditasi/bereputasi.
- **Keterlacakan:** Memiliki metadata lengkap yang dapat diverifikasi (penulis, tahun, judul, nama jurnal/penerbit, volume/nomor/halaman, serta DOI atau URL resmi yang valid).

### Kriteria Eksklusi

- Artikel dari sumber ilegal atau repositori tidak resmi.
- Blog anonim, materi kuliah tanpa identitas terbitan, atau situs sekunder yang tidak merujuk sumber primer.
- Artikel yang status *peer-reviewed*-nya tidak dapat diverifikasi (jika tetap dicatat sebagai bahan bacaan awal, wajib dilabeli `Belum diverifikasi` dan tidak boleh diklaim *peer-reviewed*).

---

## 2. Basis Data Legal yang Digunakan

- **Internasional:** Crossref, Google Scholar (verifikasi ke laman penerbit resmi), IEEE Xplore, ACM Digital Library, ScienceDirect, SpringerLink, DOAJ (Directory of Open Access Journals), arXiv *(catatan: preprint tidak otomatis peer-reviewed; periksa versi terbitnya)*.
- **Nasional (Indonesia):** SINTA (Kemendikbudristek), Portal Garuda, dan jurnal perguruan tinggi terakreditasi yang dapat diakses secara resmi.
- **Standar & Dokumentasi Resmi:** Apache HTTP Server Documentation, Canonical Ubuntu Server Docs, Oracle VirtualBox Manual, PHP Manual, MariaDB Documentation, OpenSSH Manual, OWASP Cheat Sheet Series, NIST SP 800-series.

---

## 3. Klaster Topik dan Kata Kunci Pencarian

| Kode Klaster | Topik Riset | Contoh Kata Kunci (ID / EN) | Target Subbab |
| :---: | :--- | :--- | :--- |
| **K-01** | Sistem Operasi Linux & Ubuntu Server | `"Ubuntu Server" "operating system" server administration`, `"Linux server" architecture reliability` | `1.1`, `2.1` |
| **K-02** | Virtualisasi & VirtualBox | `"type-2 hypervisor" VirtualBox server implementation`, `"virtualization" "NAT" "port forwarding" network isolation` | `2.1`, `2.2` |
| **K-03** | Client-Server, Web Server & Apache | `"Apache HTTP Server" architecture client-server`, `"LAMP stack" Apache PHP MariaDB deployment` | `2.1`, `2.2`, `2.3` |
| **K-04** | Keamanan Linux & Hardening Server | `"Linux server hardening" security best practices`, `"defense in depth" web server security` | `1.1`, `2.1`, `2.4` |
| **K-05** | Pengamanan SSH, UFW, dan Fail2ban | `"OpenSSH" hardening brute force mitigation`, `"UFW" firewall Linux server`, `"Fail2ban" intrusion prevention SSH Apache` | `2.4`, `2.5` |
| **K-06** | HTTPS/TLS & Security Headers | `"HTTPS" "TLS" web server security configuration`, `"HTTP security headers" CSP HSTS X-Frame-Options` | `2.4`, `2.5` |
| **K-07** | Keamanan Aplikasi Web (RBAC, Session, CSRF, Rate Limiting, Audit) | `"Role-Based Access Control" RBAC web application`, `"CSRF" "session security" PHP web hardening`, `"rate limiting" "audit logging" web security` | `2.2`, `2.4`, `2.5` |
| **K-08** | Keamanan Database (MariaDB / SQL) | `"MariaDB" OR "MySQL" "least privilege" database security`, `"SQL injection" database access control web application` | `2.3`, `2.4` |
| **K-09** | Pengujian, Monitoring & Evaluasi Performa Web Server | `"web server performance evaluation" Apache benchmarking`, `"security testing" "end-to-end testing" HTTPS web server` | `1.5`, `2.5` |

---

## 4. Log Eksekusi Pencarian

Catat setiap sesi pencarian pada tabel berikut saat fase riset dimulai agar proses riset transparan dan dapat diulang:

| Tanggal Pencarian | Rentang 5 Tahun Acuan | Klaster | Basis Data | Kata Kunci Digunakan | Jumlah Kandidat Lolos | Catatan |
| :---: | :---: | :---: | :--- | :--- | :---: | :--- |
| 2026-12-02 | 2022–2026 *(realisasi: 2024–2026)* | `K-01`, `K-04`, `K-05`, `K-09` | OpenAlex, Crossref, Portal OJS Resmi (SINTA) | `"Ubuntu Server" hardening SSH UFW Fail2ban Linux server security` | 1 (`REF-001`) | Dipilih *Hartanto et al. (2026)* (*Jurnal Transformatika*, SINTA 3); mencakup Ubuntu Server di VM, akun *least privilege*, SSH, UFW, Fail2ban, & uji Nmap/Hydra. |
| 2026-12-02 | 2022–2026 *(realisasi: 2024–2026)* | `K-02`, `K-09` | OpenAlex, Crossref, DOAJ | `"VirtualBox" "type-2 hypervisor" virtualization performance evaluation` | 1 (`REF-002`) | Dipilih *Tarasiuk et al. (2024)* (*JCSI*, DOAJ); menguji langsung *Type-2 hypervisor* VirtualBox pada Ubuntu LTS (CPU, RAM, Disk I/O). |
| 2026-12-02 | 2022–2026 *(realisasi: 2024–2026)* | `K-03`, `K-06`, `K-09` | OpenAlex, Crossref, DOAJ (ThaiJO / ECTI) | `"HTTP security headers" "Content-Security-Policy" "HSTS" TLS web security` | 1 (`REF-003`) | Dipilih *Triyason (2026)* (*ECTI-CIT*, DOAJ & Scopus Q3); mengevaluasi 7 dimensi: TLS 1.2/1.3, validasi sertifikat, HSTS, CSP, `X-Content-Type-Options`, & atribut cookie `Secure`/`HttpOnly`. |
| 2026-12-02 | 2022–2026 *(realisasi: 2024–2026)* | `K-03`, `K-07`, `K-08`, `K-09` | OpenAlex, Crossref, DOAJ (SINTA) | `"Role-Based Access Control" RBAC PHP MySQL web application security` | 1 (`REF-004`) | Dipilih *Romadhan & Mansur (2026)* (*Sistemasi*, DOAJ & SINTA 3); mencakup arsitektur aplikasi web PHP/MySQL, *middleware* RBAC multi-peran, autentikasi, & pengujian *Black-Box*. |
