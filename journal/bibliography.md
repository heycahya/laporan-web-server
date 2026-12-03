# Inventaris Referensi & Daftar Pustaka (`bibliography.md`)

Dokumen ini merupakan daftar induk seluruh sumber ilmiah dan dokumentasi teknis yang telah diteliti dan diverifikasi metadatanya.

- **Standar Sitasi Sementara:** APA 7th Edition *(dapat diubah berdasarkan pedoman dosen melalui `docs/04-log-keputusan.md`)*.
- **Aturan Wajib:** Jangan menambahkan sumber sebelum seluruh metadata (penulis, tahun, judul, nama jurnal/penerbit, volume, nomor, halaman, DOI/URL resmi) diperiksa langsung. Dilarang mencantumkan DOI atau publikasi fiktif.

---

## 1. Tabel Registrasi Referensi

| ID | Jenis Sumber | Penulis & Tahun | Judul Singkat | Jurnal / Penerbit (Vol/No/Hlm) | DOI / URL Resmi | Status Peer-Reviewed | Status Metadata | File Metadata Mendeley | Subbab Target |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: | :---: | :--- | :--- |
| `REF-001` | Artikel Jurnal (*Open Access*) | Hartanto, Huizen, Daru, & Surono (2026) | Penerapan Hardening Server Linux untuk Meningkatkan Keamanan Sistem Messaging IoT | *Jurnal Transformatika* / Univ. Semarang (Vol. 23, No. 2, hlm. 220–237) | https://doi.org/10.26623/transformatika.v23i2.13776 | Terverifikasi Peer-Reviewed (SINTA 3) | Terverifikasi | `journal/metadata/REF-001_Hartanto_2026.bib` | `1.1`, `2.1`, `2.2`, `2.4`, `2.5` |
| `REF-002` | Artikel Jurnal (*Open Access*) | Tarasiuk, Traczuk, Szczepaniuk, Stoń, & Smołka (2024) | Performance Evaluation of Designated Containerization and Virtualization Solutions Using a Synthetic Benchmark | *Journal of Computer Sciences Institute* / Politechnika Lubelska (Vol. 32, hlm. 157–162) | https://doi.org/10.35784/jcsi.6231 | Terverifikasi Peer-Reviewed (DOAJ) | Terverifikasi | `journal/metadata/REF-002_Tarasiuk_2024.bib` | `1.5.3`, `2.1`, `2.2`, `2.5` |
| `REF-003` | Artikel Jurnal (*Open Access*) | Triyason (2026) | THAISE: A Web Security Assessment Framework and Empirical Study of 126 Thai Higher Education Institutions | *ECTI Transactions on Computer and Information Technology* / ECTI Assoc. (Vol. 20, No. 3, hlm. 539–549) | https://doi.org/10.37936/ecti-cit.2026203.267289 | Terverifikasi Peer-Reviewed (DOAJ, Scopus Q3) | Terverifikasi | `journal/metadata/REF-003_Triyason_2026.bib` | `1.1`, `2.1`, `2.4`, `2.5` |
| `REF-004` | Artikel Jurnal (*Open Access*) | Romadhan & Mansur (2026) | Sistem Informasi Pembayaran Pendidikan berbasis Web menggunakan Keamanan Role-based Access Control | *Sistemasi: Jurnal Sistem Informasi* / Univ. Islam Indragiri (Vol. 15, No. 2, hlm. 614–627) | https://doi.org/10.32520/stmsi.v15i2.5920 | Terverifikasi Peer-Reviewed (DOAJ, SINTA 3) | Terverifikasi | `journal/metadata/REF-004_Romadhan_2026.bib` | `1.4`, `2.1`, `2.2`, `2.3`, `2.4`, `2.5` |

---

## 2. Daftar Pustaka Format APA 7th Edition (Siap Kutip)

*(Entri di bawah ini telah berstatus **Metadata Terverifikasi** langsung dari naskah PDF dan Crossref, disusun alfabetis berdasarkan nama belakang penulis pertama. Saat penyusunan Daftar Pustaka akhir laporan, pastikan sinkronisasi 100% dengan sumber yang benar-benar dikutip pada draf BAB I–III.)*

Hartanto, A., Huizen, L. M., Daru, A. F., & Surono. (2026). Penerapan hardening server Linux untuk meningkatkan keamanan sistem messaging IoT. *Jurnal Transformatika*, *23*(2), 220–237. https://doi.org/10.26623/transformatika.v23i2.13776

Romadhan, H., & Mansur. (2026). Sistem informasi pembayaran pendidikan berbasis web menggunakan keamanan role-based access control. *Sistemasi: Jurnal Sistem Informasi*, *15*(2), 614–627. https://doi.org/10.32520/stmsi.v15i2.5920

Tarasiuk, S., Traczuk, D., Szczepaniuk, K., Stoń, P., & Smołka, J. (2024). Performance evaluation of designated containerization and virtualization solutions using a synthetic benchmark. *Journal of Computer Sciences Institute*, *32*, 157–162. https://doi.org/10.35784/jcsi.6231

Triyason, T. (2026). THAISE: A web security assessment framework and empirical study of 126 Thai higher education institutions. *ECTI Transactions on Computer and Information Technology*, *20*(3), 539–549. https://doi.org/10.37936/ecti-cit.2026203.267289

---

## 3. Panduan Format Berkas Metadata Mendeley (`journal/metadata/`)

Setiap sumber yang terdaftar pada tabel di atas dibuatkan berkas `.bib` di `journal/metadata/REF-NNN_NamaBelakang_Tahun.bib` agar dapat langsung diimpor ke Mendeley Reference Manager.

```bibtex
@article{REF-NNN_NamaBelakang_Tahun,
  author  = {NamaBelakang, Inisial and PenulisKedua, Inisial},
  title   = {Judul Artikel Persis Sesuai Publikasi},
  journal = {Nama Jurnal Resmi},
  year    = {YYYY},
  volume  = {X},
  number  = {Y},
  pages   = {A--B},
  doi     = {10.xxxx/xxxxxxxx},
  url     = {https://...}
}
```

*Catatan: Gunakan `@inproceedings` untuk prosiding konferensi, `@book` untuk buku, dan `@misc` untuk dokumentasi resmi/standar teknis.*
