# Panduan Penulisan BAB III & BAGIAN AKHIR (`bab-3-penutup-dan-akhir.md`)

Panduan operasional ini mengatur penyusunan **BAB III PENUTUP** (`3.1 Kesimpulan`, `3.2 Saran`) serta **BAGIAN AKHIR** (`Daftar Pustaka`, `Lampiran`) sesuai struktur terkunci di `docs/02-struktur-laporan.md`.

> **Pengingat:** Dokumen ini adalah panduan kerja, bukan draf isi laporan. BAB III dan Bagian Akhir baru boleh disusun setelah seluruh subbab pada BAB I dan BAB II selesai serta disetujui pengguna.

---

## 3.1 Kesimpulan

- **Tujuan:** Menyajikan sintesis faktual dan padat yang menjawab secara langsung setiap butir pada `1.2 Rumusan Masalah` berdasarkan hasil implementasi dan evaluasi yang telah terverifikasi pada BAB II.
- **Materi yang Perlu Dibahas:**
  - Jawaban ringkas dan terukur untuk setiap pertanyaan pada `1.2 Rumusan Masalah`.
  - Ringkasan pencapaian implementasi web server virtual, lapisan keamanan yang benar-benar aktif (`2.4`), serta temuan utama dari pengujian dan evaluasi (`2.5`).
- **Batasan Anti-Tumpang Tindih:**
  - Dilarang menyalin ulang paragraf dari BAB I atau merangkum ulang daftar isi BAB II secara mekanis (rujuk `.agent/instructions/anti-slop.md`).
  - Dilarang memunculkan fakta, angka, atau klaim baru yang tidak pernah dibahas dan dibuktikan pada BAB II.
- **Data dan Bukti yang Dibutuhkan:** Seluruh draf final `1.2`, `1.3`, `2.3`, `2.4`, dan `2.5` yang telah berstatus **`Disetujui Pengguna`**, serta data terverifikasi di `docs/01-konteks-dan-verifikasi.md`.
- **Referensi yang Relevan:** Tidak mengutip referensi baru pada bagian kesimpulan.
- **Kriteria Penyelesaian:** Terdapat pemetaan jelas 1-ke-1 dengan `1.2 Rumusan Masalah`; setiap pernyataan merujuk temuan terverifikasi di BAB II; bahasa ringkas dan tidak klise; disetujui pengguna.

---

## 3.2 Saran

- **Tujuan:** Memberikan rekomendasi pengembangan dan penyempurnaan teknis yang konkret dan dapat ditindaklanjuti berdasarkan keterbatasan faktual yang ditemukan selama proyek.
- **Materi yang Perlu Dibahas:**
  - Rekomendasi peningkatan infrastruktur, otomasi, pemantauan (*monitoring*), manajemen sertifikat/keamanan, atau pengujian lanjutan yang langsung berangkat dari batasan lingkungan virtual dan hasil evaluasi di `2.5`.
- **Batasan Anti-Tumpang Tindih:**
  - Hindari saran klise dan terlalu umum (misalnya *"perlu dilakukan peningkatan keamanan secara berkala"* tanpa konteks teknis).
  - Jangan membahas ulang kendala yang sudah selesai diperbaiki di `2.5 Troubleshooting` seolah-olah belum ditangani.
- **Data dan Bukti yang Dibutuhkan:** Catatan keterbatasan implementasi dan evaluasi performa dari `2.5` serta masukan prioritas pengembangan dari pengguna.
- **Referensi yang Relevan:** Opsional (hanya jika menyebut standar atau praktik lanjutan tertentu yang telah terdaftar di `journal/bibliography.md`).
- **Kriteria Penyelesaian:** Setiap saran bersifat spesifik, realistis, berakar pada keterbatasan nyata proyek, dan disetujui pengguna.

---

## BAGIAN AKHIR — Daftar Pustaka

- **Tujuan:** Menyajikan daftar lengkap seluruh sumber ilmiah dan dokumentasi resmi yang dikutip di dalam laporan secara konsisten dan dapat ditelusuri.
- **Materi yang Perlu Dibahas:**
  - Seluruh entri referensi yang benar-benar disitasi di BAB I–III, disusun alfabetis sesuai **APA 7th Edition** (atau pedoman dosen yang tercatat di `docs/04-log-keputusan.md`).
- **Batasan Anti-Tumpang Tindih:** Tidak boleh mencantumkan sumber yang hanya dibaca tetapi tidak pernah disitasi dalam teks laporan, dan tidak boleh ada sitasi di teks yang absen dari Daftar Pustaka.
- **Data dan Bukti yang Dibutuhkan:** Sinkronisasi 100% dengan `journal/bibliography.md` (status metadata `Terverifikasi`) serta koleksi `.bib`/`.ris` di `journal/metadata/` yang kompatibel dengan Mendeley.
- **Referensi yang Relevan:** Seluruh entri `REF-xxx` yang digunakan di draf `drafts/`.
- **Kriteria Penyelesaian:** 100% cocok antara sitasi dalam teks dan Daftar Pustaka; tidak ada DOI/metadata belum diverifikasi; format APA 7th rapi; disetujui pengguna.

---

## BAGIAN AKHIR — Lampiran

- **Tujuan:** Menampung bukti pendukung teknis yang terlalu panjang jika dimasukkan penuh ke dalam tubuh BAB II, namun penting untuk keterlacakan dan pembuktian implementasi.
- **Materi yang Perlu Dibahas:**
  - Cuplikan berkas konfigurasi tersanitasi yang lebih lengkap (misalnya VirtualHost Apache, `sshd_config`, `jail.local`, konfigurasi keamanan PHP).
  - Log lengkap hasil pengujian (*test suite*, E2E HTTP/HTTPS, atau output monitoring) dan tangkapan layar pelengkap yang dirujuk pada BAB I–II.
  - Penomoran dan judul konsisten (*Lampiran A*, *Lampiran B*, dst.) disertai tautan ke ID bukti (`EV-xxx`).
- **Batasan Anti-Tumpang Tindih:** Jangan menaruh bukti utama yang esensial bagi pemahaman argumen BAB II hanya di Lampiran tanpa rujukan jelas di teks; sebaliknya, jangan mengulang tabel/log identik secara utuh di dua tempat.
- **Data dan Bukti yang Dibutuhkan:** Seluruh aset terverifikasi pada `evidence/` yang telah terdaftar di `docs/03-inventaris-bukti.md` dan lulus pemeriksaan sanitasi data sensitif.
- **Referensi yang Relevan:** Tidak wajib.
- **Kriteria Penyelesaian:** Seluruh lampiran dirujuk dalam teks laporan, penomoran konsisten, 100% bebas *password*/*private key*/*token*/*cookie* (`[REDACTED]`), dan lulus audit `.agent/workflows/quality-review.md`; disetujui pengguna.
