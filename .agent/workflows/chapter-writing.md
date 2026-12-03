# Workflow: Penulisan Laporan per Subbab (`chapter-writing.md`)

Workflow ini mewajibkan penyusunan laporan dilakukan **satu subbab dalam satu siklus** secara terkontrol dan berbasis bukti.

---

## Prasyarat

- Pengguna telah menyetujui dimulainya fase penulisan dan menentukan subbab yang akan dikerjakan.
- Subbab sebelumnya (jika ada) telah disetujui pengguna dan dicatat pada `docs/04-log-keputusan.md`.

---

## Langkah Kerja (Per Subbab)

1. **Baca Panduan Subbab & Batas Cakupan**
   - Buka dokumen terkait di `docs/panduan-bab/` dan `docs/02-struktur-laporan.md`.
   - Identifikasi tujuan subbab, poin wajib, dan materi yang **tidak boleh** diulang dari subbab lain.
2. **Audit Kesiapan Bukti & Referensi**
   - Periksa `docs/01-konteks-dan-verifikasi.md` dan `docs/03-inventaris-bukti.md` untuk memastikan seluruh data teknis yang dibutuhkan subbab tersebut berstatus **`Terverifikasi`** (`EV-xxx`).
   - Periksa `journal/bibliography.md` dan `journal/literature-review.md` untuk memastikan referensi yang akan disitasi (`REF-xxx`) telah diverifikasi metadatanya.
   - **Jika ada bukti atau data penting yang belum tersedia (`Catatan proyek` / `Perlu konfirmasi`), berhenti dan laporkan daftar kebutuhan data tersebut ke pengguna sebelum menulis klaim teknis.**
3. **Susun Draf Subbab**
   - Tulis langsung ke blok subbab aktif pada satu file draf tunggal `drafts/laporan.md` mengikuti struktur di `.agent/templates/chapter-template.md`.
   - **Jangan mengubah isi subbab lain yang sudah berstatus disetujui pengguna**, kecuali atas instruksi revisi eksplisit.
   - Terapkan standar bahasa (`.agent/instructions/writing-style.md`), anti-slop (`.agent/instructions/anti-slop.md`), dan sitasi APA 7th (`.agent/instructions/research-and-citation.md`).
   - Siapkan catatan audit subbab (jejak bukti `EV-xxx`, referensi `REF-xxx`, dan item perlu konfirmasi) untuk disampaikan bersama draf saat review agar isi `drafts/laporan.md` tetap bersih.
4. **Jalankan Penyuntingan & Tinjauan Mutu Awal**
   - Jalankan pemeriksaan sesuai `.agent/workflows/paraphrasing-and-editing.md` dan `.agent/workflows/quality-review.md`.
5. **Serahkan ke Pengguna & Tunggu Persetujuan**
   - Tampilkan draf subbab, daftar bukti/referensi yang digunakan, serta item yang masih perlu konfirmasi (jika ada).
   - **Jangan lanjut ke subbab berikutnya sebelum pengguna menyetujui draf atau memberikan instruksi revisi.**
   - Setelah disetujui, catat keputusan di `docs/04-log-keputusan.md` dan perbarui progres di `README.md`.
