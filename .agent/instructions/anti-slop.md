# Panduan Pencegahan Teks Generik (`anti-slop.md`)

Dokumen ini mengatur standar penyuntingan agar laporan bebas dari pola penulisan generik, klise, repetitif, dan hampa substansi.

---

## 1. Pola Pembukaan dan Transisi yang Harus Dihindari

Hindari pembukaan paragraf atau subbab yang terlalu umum dan tidak memberi informasi konkret, antara lain:

- *"Di era digital saat ini..."* / *"Perkembangan teknologi informasi yang semakin pesat..."*
- *"Tidak dapat dipungkiri bahwa..."* / *"Seperti yang kita ketahui bersama..."*
- *"Keamanan merupakan aspek yang sangat penting..."* (tanpa konteks teknis spesifik)
- *"Dalam dunia modern yang serba terhubung..."*
- *"Secara keseluruhan, dapat disimpulkan bahwa..."* yang hanya mengulang kalimat sebelumnya tanpa sintesis baru.

**Alternatif yang diharapkan:** Langsung masuk ke inti persoalan teknis atau konteks implementasi proyek secara spesifik (misalnya, risiko paparan layanan HTTP tanpa enkripsi dan kontrol akses pada server produksi/virtual).

---

## 2. Simbol, Diksi, dan Pola Kalimat Mekanis yang Wajib Dihindari

Selain klise pembukaan, hindari ciri tulisan mekanis berikut pada seluruh draf `drafts/laporan.md`:

- **Simbol berlebihan dalam prosa:** Dilarang menggunakan *em-dash* (`—`) untuk menyisipkan anak kalimat, *backtick* (`` ` ``), tanda `*...*` atau `**...**` di dalam paragraf narasi, serta titik koma (`;`) yang bertumpuk.
- **Diksi klise bergaya terjemahan/AI:** Hindari pemakaian berulang kata/frasa seperti *"alih-alih"*, *"menawarkan solusi atas kendala tersebut"*, *"mengungkap fenomena"*, *"secara terpadu"*, *"secara menyeluruh"*, *"menegaskan bahwa"*, *"tetap terkendali"*, dan *"hal tersebut menunjukkan bahwa"*.
- **Pembukaan nominalisasi beruntun:** Jangan memulai beberapa paragraf berturut-turut dengan pola kata benda abstrak berimbuhan `pe-...-an` (*Penyediaan...*, *Pembangunan...*, *Pengamanan...*).
- **Pola enumerasi seragam di setiap akhir paragraf:** Hindari kebiasaan menutup hampir setiap paragraf dengan daftar 3–5 butir sejajar (*A, B, C, serta D*). Pecah kalimat panjang menjadi kalimat pendek-sedang yang langsung pada intinya.

---

## 3. Pengendalian Pengulangan (Anti-Redundansi)

- **Hindari pengulangan gagasan dalam satu paragraf:** Jangan menyatakan hal yang sama dua kali dengan susunan kata berbeda hanya untuk memperpanjang paragraf.
- **Hindari pengulangan antarsubbab:** Ikuti batas cakupan masing-masing subbab pada `docs/02-struktur-laporan.md` dan `docs/panduan-bab/`. Jika suatu komponen sudah dijelaskan teorinya di `2.1`, jangan ulangi definisinya di `2.3` atau `2.4`; langsung bahas konfigurasi dan dampaknya pada sistem proyek.
- **Hindari daftar poin seragam yang kaku:** Tidak semua penjelasan harus berbentuk daftar *bullet* dengan pola **"Judul Tebal: penjelasan satu kalimat"**. Padukan prosa analitis yang mengalir dengan tabel atau daftar hanya ketika struktur tersebut memang meningkatkan keterbacaan.

---

## 4. Spesifisitas Berbasis Proyek

- Ganti pernyataan kabur (*"performa sistem cukup baik"*, *"keamanan server telah ditingkatkan secara signifikan"*) dengan pernyataan yang terukur dan tertaut bukti (`EV-xxx`), misalnya menyebutkan kontrol keamanan spesifik yang aktif, perilaku respons HTTP/HTTPS, atau hasil pengujian yang terverifikasi.
- Hindari kata sifat berlebihan (*sangat krusial*, *sangat optimal*, *luar biasa efektif*, *komprehensif menyeluruh*) yang tidak didukung data.

---

## 5. Struktur Penutup yang Bernilai

- Penutup subbab atau BAB III tidak boleh sekadar menyalin ulang daftar isi atau meringkas setiap paragraf secara mekanis.
- Kesimpulan harus berupa sintesis langsung yang menjawab **Rumusan Masalah (1.2)** berdasarkan temuan nyata di **BAB II**, sedangkan Saran harus berangkat dari keterbatasan faktual yang diidentifikasi selama implementasi dan evaluasi (**2.5**).
