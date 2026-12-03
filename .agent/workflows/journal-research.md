# Workflow: Riset Jurnal Ilmiah & Literatur (`journal-research.md`)

Workflow ini mengatur pencarian, penyaringan, verifikasi metadata, pengulasan artikel ilmiah, dan penyiapan metadata Mendeley di direktori `journal/`.

---

## Prasyarat

- Rencana klaster topik dan kata kunci tersedia di `journal/search-strategy.md`.
- Pengguna telah memberikan instruksi eksplisit untuk memulai tahap riset literatur.
- Mematuhi `.agent/instructions/research-and-citation.md` dan `.agent/instructions/academic-integrity.md`.

---

## Langkah Kerja

1. **Tetapkan Target Klaster Topik**
   - Pilih klaster topik dari `journal/search-strategy.md` yang dibutuhkan untuk subbab target (terutama `1.1`, `2.1`, `2.2`, `2.4`, dan `2.5`).
   - Catat tanggal pencarian sebagai acuan rentang prioritas **5 tahun terakhir**.
2. **Pencarian pada Basis Data Legal**
   - Telusuri sumber melalui basis data akademik resmi (Google Scholar, Crossref, IEEE Xplore, ACM Digital Library, ScienceDirect, SpringerLink, DOAJ, SINTA/Garuda) serta dokumentasi teknis resmi.
   - Jangan pernah mengakses atau mengunduh dari situs ilegal.
3. **Verifikasi Metadata & Status Peer-Reviewed**
   - Periksa seluruh atribut wajib: penulis, tahun, judul, nama jurnal/prosiding, volume, nomor, halaman, DOI (diperiksa langsung), dan URL resmi.
   - Pastikan status *peer-reviewed* hanya dicantumkan jika telah diverifikasi dari laman resmi jurnal.
4. **Registrasi di `journal/bibliography.md` & `journal/metadata/`**
   - Beri ID unik (`REF-001`, `REF-002`, dst.).
   - Susun entri sitasi format **APA 7th Edition** di `journal/bibliography.md`.
   - Buat berkas metadata `.bib` atau `.ris` di `journal/metadata/` untuk impor ke Mendeley; simpan PDF legal (jika diunduh pengguna) di `journal/pdf/`.
5. **Pengulasan Literatur di `journal/literature-review.md`**
   - Gunakan `.agent/templates/source-review-template.md` untuk mencatat ringkasan, metodologi, temuan utama, relevansi terhadap subbab, serta keterbatasan penelitian.
6. **Validasi & Persetujuan Pengguna**
   - Tampilkan rekap referensi baru beserta pemetaan subbabnya untuk disetujui pengguna sebelum digunakan pada tahap penulisan.
