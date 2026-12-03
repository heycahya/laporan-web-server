# Template Ulasan Artikel & Sumber Ilmiah (`source-review-template.md`)

Gunakan format berikut saat mendokumentasikan setiap artikel jurnal atau sumber primer ke dalam `journal/literature-review.md`.

---

```markdown
## [REF-NNN] <Nama Belakang Penulis Utama> (<Tahun>) — <Judul Singkat Topik>

### 1. Identitas & Verifikasi Metadata

| Atribut | Nilai |
| :--- | :--- |
| **ID Referensi** | `REF-NNN` |
| **Penulis** | `<Nama Lengkap Penulis 1; Penulis 2; ...>` |
| **Tahun Terbit** | `<YYYY>` |
| **Judul Artikel / Dokumen** | `<Judul persis sesuai publikasi>` |
| **Nama Jurnal / Prosiding / Penerbit** | `<Nama publikasi>` |
| **Volume / Nomor / Halaman** | `Vol. X, No. Y, hlm. A–B` |
| **DOI** | `<https://doi.org/... atau "Tidak tersedia" (wajib diperiksa)>` |
| **URL Resmi** | `<Tautan legal resmi>` |
| **Tanggal Pencarian / Akses** | `<YYYY-MM-DD>` |
| **Status Peer-Reviewed** | `Terverifikasi Peer-Reviewed | Dokumentasi Resmi | Belum diverifikasi` |
| **Status Metadata** | `Terverifikasi | Perlu cek` |
| **File PDF (Legal)** | `journal/pdf/REF-NNN_Nama_Tahun.pdf` *(atau "Tidak diunduh")* |
| **File Metadata Mendeley** | `journal/metadata/REF-NNN_Nama_Tahun.bib` |

### 2. Sitasi APA 7th Edition

- **Sitasi dalam teks:** `(<Penulis>, <Tahun>)`
- **Entri Daftar Pustaka:**
  > `<Tuliskan format APA 7th Edition lengkap setelah metadata diverifikasi>`

### 3. Ringkasan Substansi

- **Latar Belakang & Masalah:** `<Ringkasan masalah yang diangkat artikel>`
- **Metodologi:** `<Metode penelitian, lingkungan eksperimen, atau pendekatan evaluasi>`
- **Temuan Utama:** `<Hasil utama yang dapat dipertanggungjawabkan secara faktual>`
- **Keterbatasan Penelitian:** `<Batasan lingkup, asumsi, atau kelemahan yang disebutkan atau teridentifikasi>`

### 4. Relevansi terhadap Laporan Proyek

- **Subbab Target:** `<mis. 1.1, 2.1 Konsep Keamanan Server, 2.4 Pengamanan SSH>`
- **Rencana Pemanfaatan (Parafrase):** `<Gagasan spesifik yang akan disintesiskan dan bagaimana kaitannya dengan proyek implementasi web server>`
```
