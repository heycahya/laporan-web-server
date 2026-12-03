# Workflow: Tinjauan Mutu dan Audit Kelengkapan (`quality-review.md`)

Workflow ini berfungsi sebagai gerbang kendali mutu sebelum suatu subbab diserahkan untuk persetujuan pengguna dan sebelum keseluruhan laporan difinalisasi.

---

## A. Audit Per Subbab (Wajib sebelum Persetujuan Subbab)

Periksa seluruh poin berikut pada draf subbab yang selesai disusun:

- [ ] **Kepatuhan Struktur:** Judul dan hierarki subbab sama persis dengan `docs/02-struktur-laporan.md`.
- [ ] **Batas Cakupan (Anti-Overlap):** Tidak mengulang materi yang menjadi tanggung jawab subbab lain sesuai `docs/panduan-bab/`.
- [ ] **Keterlacakan Bukti (`EV-xxx`):** Seluruh klaim teknis, versi, konfigurasi, dan angka uji berstatus `Terverifikasi` di `docs/01-konteks-dan-verifikasi.md` dan tertaut bukti primer di `docs/03-inventaris-bukti.md`.
- [ ] **Nol Fabrikasi:** Tidak ada angka, tanggal, kendala, spesifikasi, atau tangkapan layar yang dikarang; data yang belum tersedia ditandai `Perlu konfirmasi`.
- [ ] **Keterlacakan & Substansi Referensi (`REF-xxx`):** Seluruh sitasi dalam teks format APA 7th cocok 100% dengan `journal/bibliography.md` **dan** substansinya diverifikasi langsung terhadap sumber asli (`journal/pdf/`) sesuai `.agent/instructions/research-and-citation.md` Bagian 5.
- [ ] **Ketepatan Teknis & Anti-Ambiguitas:** Satuan angka (biner `GiB`/`MiB` vs desimal `GB`/`MB`), *Host IP* pada NAT *port forwarding*, tidak ada klaim isolasi mutlak pada *Type-2 hypervisor* (jangan tulis *"isolasi penuh/utuh"*), serta tidak ada ambiguitas pada matriks RBAC (jangan mengesankan admin dapat melihat kata sandi asli atau hash).
- [ ] **Format Ramah Salin `.docx` (`DEC-009`) & Gaya Profesional (`DEC-010`):** Nol *em-dash* (`—`), nol *en-dash* (`–`), nol simbol Markdown inline (`*`, `**`, `` ` ``) di paragraf maupun sel tabel, nol `;`, bebas pembukaan `pe-...-an` beruntun, **nol rujukan nomor bab/subbab** (seperti `"pada Subbab 2.X"`) di dalam narasi/tabel, serta placeholder `[PLACEHOLDER GAMBAR X.Y: ...]` dan `Gambar X.Y` terpasang berurutan dan dirujuk alami.
- [ ] **Mutu Bahasa & Anti-Slop:** Bahasa Indonesia akademik natural, bebas klise pembuka, bebas pengulangan, dan istilah teknis konsisten.
- [ ] **Keamanan & Sanitasi:** Tidak memuat password, private key, token, cookie, atau data sensitif lainnya (`[REDACTED]`).

---

## B. Audit Pra-Finalisasi Keseluruhan Laporan (Setelah Seluruh Bab Disetujui)

Jalankan pemeriksaan menyeluruh lintas bab sebelum kompilasi akhir:

- [ ] **Keselarasan BAB I ↔ BAB II ↔ BAB III:** Setiap poin pada `1.2 Rumusan Masalah` dan `1.3 Tujuan` terjawab secara eksplisit pada `2.2`–`2.5` dan disintesiskan pada `3.1 Kesimpulan`.
- [ ] **Konsistensi Data Lintas Bab:** Versi perangkat lunak, domain (`webserver-project.test`), spesifikasi perangkat, dan angka pengujian seragam di seluruh bab dan lampiran.
- [ ] **Penomoran Visual:** Nomor urut dan judul seluruh Gambar, Tabel, dan Lampiran konsisten serta semuanya dirujuk dalam teks.
- [ ] **Sinkronisasi Daftar Pustaka:** 100% sitasi dalam teks muncul di Daftar Pustaka, dan tidak ada entri Daftar Pustaka yang tidak dikutip. Metadata siap ekspor/impor ke Mendeley.
- [ ] **Status Verifikasi Akhir:** Tidak ada lagi klaim berstatus `Catatan proyek` atau `Perlu konfirmasi` yang lolos ke naskah final tanpa konfirmasi pengguna.
- [ ] **Persetujuan Akhir Pengguna:** Seluruh hasil audit dan keputusan final dicatat di `docs/04-log-keputusan.md`.
