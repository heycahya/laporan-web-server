# Workflow: Inisialisasi & Persiapan Proyek (`project-setup.md`)

Workflow ini digunakan untuk menyiapkan fondasi dokumentasi dan inventarisasi awal sebelum masuk ke riset literatur maupun penulisan laporan.

---

## Prasyarat

- Workspace `laporan-web-server/` dapat diakses.
- Struktur laporan terkunci pada `docs/02-struktur-laporan.md` telah disepakati pengguna.

---

## Langkah Kerja

1. **Verifikasi Akses & Kondisi Awal Workspace**
   - Periksa direktori dan file yang sudah ada di `laporan-web-server/`.
   - Pastikan tidak menimpa atau menghapus berkas yang sudah ada; laporkan terlebih dahulu jika ditemukan konflik nama atau isi.
2. **Inisialisasi Struktur Direktori & Kerangka File**
   - Pastikan empat pilar direktori tersedia: `.agent/`, `journal/`, `docs/`, serta `evidence/` dan `drafts/`.
   - Isi dokumen panduan dan template sesuai tanggung jawab masing-masing tanpa menulis paragraf laporan final.
3. **Inventarisasi Aset dan Bukti Awal**
   - Kumpulkan daftar catatan, tangkapan layar, output terminal, atau berkas konfigurasi tersanitasi yang telah dimiliki pengguna.
   - Daftarkan setiap bukti ke `docs/03-inventaris-bukti.md` dengan ID `EV-xxx`.
4. **Pemutakhiran Status Verifikasi**
   - Tandai konteks awal tanpa bukti sebagai `Catatan proyek` dan informasi yang belum tersedia sebagai `Perlu konfirmasi` pada `docs/01-konteks-dan-verifikasi.md`.
   - Hanya ubah ke `Terverifikasi` apabila bukti primer di `evidence/` telah diperiksa.
5. **Validasi Konsistensi Dokumen**
   - Periksa kesesuaian rujukan silang antarfile, keutuhan struktur bab/subbab, dan ketiadaan data sensitif.
6. **Persetujuan Pengguna**
   - Laporkan hasil persiapan, catat keputusan penting pada `docs/04-log-keputusan.md`, lalu **berhenti dan tunggu instruksi pengguna** sebelum beralih ke `journal-research.md` atau `chapter-writing.md`.
