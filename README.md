# Implementasi & Securing Web Server pada Lingkungan Virtual

Kerangka dokumentasi, riset literatur ilmiah, inventaris bukti teknis, dan penyusunan laporan untuk proyek mata kuliah **Sistem Operasi**.

---

## Status Proyek Saat Ini

- **Tahap Aktif:** **Final Sederhana, Bebas Redundansi, & Tanpa Lampiran (`DEC-021`) — 6 Tabel Inti + 14 Gambar/Diagram, Bahasa Mudah Dipahami, Cover Tanpa Tabel (`Opsi C1`), Berakhir Bersih di Daftar Pustaka, dan Tersinkron ke Google Doc (`LAPORAN SISTEM OPERASI`)**
- **Standar Sitasi:** APA 7th Edition *(kompatibel Mendeley; 4/4 referensi tersinkron 100% dan diverifikasi langsung terhadap PDF asli)*
- **Status Konteks Teknis:** **`15` berkas *screenshot* primer tersanitasi tersimpan pada `evidence/screenshots/` (`EV-018`–`EV-032`, status `Terverifikasi`)**, **`2` diagram rancangan (`evidence/diagrams/` untuk `Gambar 2.1`–`2.2`)**, serta **logo resmi transparan UBSI (`evidence/assets/logo-ubsi.png`)**, melengkapi catatan pemeriksaan terminal `EV-001`–`EV-017` (`Catatan verifikasi melalui percakapan`); seluruh pengujian aktif yang belum dijalankan tetap ditandai eksplisit sebagai belum dibuktikan
- **Riset Jurnal (`journal/`):** **4 jurnal *peer-reviewed* *Open Access* (`REF-001` s.d. `REF-004`)** telah diunduh (`journal/pdf/`), dibuatkan metadata `.bib` (`journal/metadata/`), dan diulas (`journal/literature-review.md`)
- **Penulisan Draf Laporan (`drafts/laporan.md`):** **Final Sederhana Tanpa Lampiran (`DEC-021`, `0` *placeholder*, `0` referensi internal `EV-xxx`)** — mencakup seluruh struktur terkunci (`Bagian Depan` Cover tanpa tabel + `Daftar Gambar`, `1.1`–`1.5.3`, `2.1`–`2.5`, `3.1`–`3.2`, dan `Daftar Pustaka`), dilengkapi tepat **6 tabel inti** (`Tabel 1.1` & `2.1`–`2.5`), **14 gambar tertaut** (`Gambar 1.1`–`1.3` & `2.1`–`2.11`), serta lolos audit `DEC-009` dan `DEC-010`

---

## Arsitektur 4 Pilar Proyek

| Pilar | Direktori | Fungsi Utama |
| :---: | :--- | :--- |
| **1** | `.agent/` | Instruksi induk (`AGENT.md`), pedoman penulisan/integritas/sitasi/verifikasi/anti-slop (`instructions/`), SOP kerja (`workflows/`), dan template (`templates/`). |
| **2** | `journal/` | Pusat riset jurnal *peer-reviewed*, strategi pencarian (`search-strategy.md`), daftar pustaka (`bibliography.md`), ulasan literatur (`literature-review.md`), PDF legal (`pdf/`), dan metadata Mendeley (`metadata/`). |
| **3** | `docs/` | Konteks teknis & status verifikasi (`01`), struktur laporan terkunci (`02`), inventaris bukti (`03`), log keputusan (`04`), dan panduan penulisan per bab (`panduan-bab/`). |
| **4** | `evidence/` & `drafts/` | Repositori bukti implementasi tersanitasi (`screenshots/`, `logs/`, `configs/`) serta ruang penyusunan draf laporan tunggal (`drafts/laporan.md`) yang ditulis bertahap per subbab. |

---

## Indeks Cepat Dokumen

### Pedoman AI Agent (`.agent/`)
- Instruksi Induk: `.agent/AGENT.md`
- Instruksi Spesifik:
  - `.agent/instructions/writing-style.md`
  - `.agent/instructions/academic-integrity.md`
  - `.agent/instructions/research-and-citation.md`
  - `.agent/instructions/evidence-verification.md`
  - `.agent/instructions/anti-slop.md`
- Workflow Operasional:
  - `.agent/workflows/project-setup.md`
  - `.agent/workflows/journal-research.md`
  - `.agent/workflows/chapter-writing.md`
  - `.agent/workflows/paraphrasing-and-editing.md`
  - `.agent/workflows/quality-review.md`
- Template:
  - `.agent/templates/chapter-template.md`
  - `.agent/templates/source-review-template.md`
  - `.agent/templates/evidence-template.md`

### Riset Literatur (`journal/`)
- Panduan & Mendeley: `journal/README.md`
- Strategi Pencarian: `journal/search-strategy.md`
- Daftar Pustaka (APA 7th): `journal/bibliography.md`
- Ulasan Literatur: `journal/literature-review.md`

### Dokumentasi Proyek (`docs/`)
- Konteks Teknis & Status Verifikasi: `docs/01-konteks-dan-verifikasi.md`
- Struktur Laporan Terkunci: `docs/02-struktur-laporan.md`
- Inventaris Bukti & Screenshot: `docs/03-inventaris-bukti.md`
- Log Keputusan & Perubahan: `docs/04-log-keputusan.md`
- Panduan Penulisan per Bab:
  - `docs/panduan-bab/bab-1-pendahuluan.md`
  - `docs/panduan-bab/bab-2-pembahasan.md`
  - `docs/panduan-bab/bab-3-penutup-dan-akhir.md`

### Referensi Contoh Laporan (`referensi/`)
- Indeks & Perbandingan Format Kampus (UBSI 2025): `referensi/README.md` *(hanya pembanding format, bukan sumber sitasi & tidak menggantikan struktur terkunci)*
  - `referensi/ref-01-ubsi-ubuntu-server-2025.md`
  - `referensi/ref-02-ubsi-cbl-apache-debian-2025.md`
  - `referensi/ref-03-ubsi-ubuntu-nginx-2025.md`

---

## Pelacak Progres Penyusunan Laporan

| Bagian | Cakupan | Status |
| :--- | :--- | :---: |
| Persiapan Kerangka & Aturan `.md` | 4 pilar direktori, pedoman `.agent/` (`DEC-001`–`DEC-021`) | Selesai |
| Inventarisasi Bukti Teknis | `docs/03-inventaris-bukti.md` (`EV-001`–`EV-017` percakapan + `15` screenshot `EV-018`–`EV-032` di `evidence/screenshots/` + `2` diagram + logo UBSI) | Selesai (`Terverifikasi` visual) |
| Riset Jurnal & Metadata Mendeley | `journal/` (`REF-001` s.d. `REF-004`: PDF, `.bib`, APA 7th, & ulasan) | Selesai |
| **BAGIAN DEPAN** | Cover (Logo UBSI, tanpa tabel nama), Kata Pengantar (Desember 2026), Daftar Isi, Daftar Gambar (`14` gambar) | Selesai (Diperbarui `DEC-021`) |
| **BAB I PENDAHULUAN** | `1.1` – `1.5.3` (`1` tabel + `3` gambar) | Selesai (Disederhanakan `DEC-020`) |
| **BAB II PEMBAHASAN** | `2.1` – `2.5` (`5` tabel + `11` gambar/diagram) | Selesai (Diperbarui `DEC-021`) |
| **BAB III PENUTUP** | `3.1` – `3.2` | Selesai (Disederhanakan `DEC-020`) |
| **BAGIAN AKHIR** | Daftar Pustaka (APA 7th; Lampiran dihapus sesuai `DEC-021`) | Selesai (Diperbarui `DEC-021`) |
