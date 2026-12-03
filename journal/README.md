# Pusat Riset Jurnal Ilmiah & Referensi (`journal/`)

Direktori ini berfungsi sebagai pusat pengelolaan literatur ilmiah, verifikasi metadata, ulasan artikel, serta berkas metadata yang kompatibel dengan **Mendeley Reference Manager** untuk proyek *Implementasi & Securing Web Server pada Lingkungan Virtual*.

---

## 1. Struktur Direktori `journal/`

| File / Folder | Fungsi |
| :--- | :--- |
| `README.md` | Panduan singkat struktur dan tata kelola direktori `journal/`. |
| `search-strategy.md` | Strategi pencarian literatur, klaster topik, kata kunci, basis data legal, dan kriteria inklusi/eksklusi. |
| `bibliography.md` | Daftar induk referensi terverifikasi (ID `REF-xxx`) dalam format **APA 7th Edition** beserta status pengecekan metadata. |
| `literature-review.md` | Ulasan mendalam setiap sumber ilmiah (ringkasan, metodologi, temuan, relevansi subbab, dan keterbatasan). |
| `pdf/` | Penyimpanan naskah PDF artikel ilmiah yang diperoleh secara **legal** (`REF-NNN_Nama_Tahun.pdf`). |
| `metadata/` | Penyimpanan berkas metadata terstruktur (`.bib` / `.ris`) untuk impor langsung ke Mendeley (`REF-NNN_Nama_Tahun.bib`). |

---

## 2. Ketentuan Utama Riset Literatur

- **Rentang Kebaruan:** Prioritaskan publikasi **5 tahun terakhir**, dihitung mundur dari tanggal pencarian dilakukan.
- **Prioritas Sumber:** Utamakan jurnal *peer-reviewed* dan sumber primer; dokumentasi resmi vendor/proyek digunakan sebagai pendukung teknis.
- **Standar Sitasi Sementara:** **APA 7th Edition** (dapat disesuaikan apabila pengguna menetapkan pedoman dosen yang berbeda di `docs/04-log-keputusan.md`).
- **Verifikasi Metadata:** Seluruh atribut (penulis, tahun, judul, jurnal, volume, nomor, halaman, DOI, URL) wajib diperiksa sebelum disitasi.
- **Legalitas & Kejujuran:** Dilarang mengunduh artikel dari situs ilegal, dilarang membuat DOI/referensi fiktif, dan dilarang melabeli artikel *peer-reviewed* sebelum diperiksa.

---

## 3. Alur Penggunaan dengan Mendeley

1. Jalankan pencarian sesuai `.agent/workflows/journal-research.md` dan `journal/search-strategy.md`.
2. Simpan metadata terverifikasi dalam format `.bib` (BibTeX) atau `.ris` di `journal/metadata/` menggunakan penamaan `REF-NNN_NamaBelakang_Tahun.bib`.
3. Impor file `.bib`/`.ris` (dan PDF legal di `journal/pdf/` jika tersedia) ke **Mendeley Reference Manager**.
4. Pastikan entri APA 7th pada `journal/bibliography.md` sinkron 100% dengan koleksi di Mendeley dan kutipan pada draf laporan.

---

## 4. Status Tahap Saat Ini

- **Status:** **Selesai (Tahap Riset Inti Terverifikasi).** Sebanyak **4 artikel jurnal *peer-reviewed* *Open Access* (`REF-001` s.d. `REF-004`, terbitan 2024–2026)** telah diunduh secara legal ke `journal/pdf/`, dibuatkan berkas BibTeX individual serta bundel `mendeley-all.bib` di `journal/metadata/`, didaftarkan dalam format APA 7th di `journal/bibliography.md`, dan diulas penuh di `journal/literature-review.md`.
