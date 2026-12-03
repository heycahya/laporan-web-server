# Workflow: Parafrase dan Penyuntingan Akademik (`paraphrasing-and-editing.md`)

Workflow ini memastikan setiap draf subbab yang mengutip sumber ilmiah atau menjelaskan konsep teknis memiliki kualitas bahasa akademik yang autentik, akurat, dan konsisten.

---

## Prasyarat

- Draf awal subbab tersedia di `drafts/`.
- Ringkasan dan ulasan sumber asli tersedia di `journal/literature-review.md`.

---

## Langkah Kerja

1. **Verifikasi Ketepatan Makna dan Atribusi**
   - Bandingkan setiap pernyataan berbasis literatur pada draf dengan catatan di `journal/literature-review.md`.
   - Pastikan tidak ada perubahan makna, generalisasi berlebihan, atau klaim yang tidak didukung oleh penulis sumber.
   - Pastikan setiap gagasan yang diambil dari sumber luar memiliki sitasi dalam teks format APA 7th Edition.
2. **Evaluasi Kualitas Parafrase**
   - Periksa agar tidak ada salinan kalimat langsung tanpa tanda kutip atau pola *patchwriting* (sekadar mengganti kata dengan sinonim sambil mempertahankan struktur kalimat asli).
   - Susun ulang penjelasan berdasarkan alur argumen subbab laporan sehingga relevan langsung dengan konteks proyek web server.
3. **Penyuntingan Gaya & Anti-Slop**
   - Terapkan `.agent/instructions/writing-style.md` dan `.agent/instructions/anti-slop.md`:
     - Hapus kalimat pembuka klise dan pengulangan gagasan dalam satu paragraf.
     - Periksa konsistensi istilah teknis, cetak miring istilah asing, dan kepanjangan singkatan pada kemunculan pertama.
     - Pastikan variasi struktur kalimat alami tanpa memaksakan kata-kata yang tidak lazim.
4. **Pemeriksaan Keterbacaan & Alur**
   - Pastikan transisi antarparagraf dan antarbagian logis serta langsung mengarah pada tujuan subbab.
   - Pastikan seluruh rujukan gambar, tabel, dan cuplikan konfigurasi sesuai dengan isi visual atau blok kode yang ditampilkan.
5. **Prinsip Etika Penyuntingan**
   - Fokuskan penyuntingan semata-mata pada **kejernihan, ketepatan ilmiah, dan orisinalitas**. Jangan menerapkan rekayasa teks demi memanipulasi *AI detector*.
