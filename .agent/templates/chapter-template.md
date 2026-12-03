# Template Draf Tunggal & Audit Penyerahan Subbab (`chapter-template.md`)

Gunakan template ini sebagai acuan saat menginisialisasi file draf tunggal `drafts/laporan.md` setelah kerangka bab final disetujui pengguna, serta sebagai format laporan audit setiap kali menyerahkan 1 subbab untuk ditinjau.

---

## 1. Kerangka File Draf Tunggal (`drafts/laporan.md`)

```markdown
---
judul: "Implementasi & Securing Web Server pada Lingkungan Virtual"
mata_kuliah: "Sistem Operasi"
standar_sitasi: "APA 7th Edition"
status_dokumen: "Draf Bertahap"
terakhir_diperbarui: "YYYY-MM-DD"
---

# Implementasi & Securing Web Server pada Lingkungan Virtual

<!-- Catatan: Kerangka heading di bawah ini harus selalu sinkron 100% dengan
     docs/02-struktur-laporan.md yang berlaku. Penulisan dilakukan satu subbab
     dalam satu waktu; jangan mengubah subbab yang sudah disetujui pengguna. -->

## BAB I PENDAHULUAN

### <Subbab BAB I sesuai docs/02-struktur-laporan.md>
<!-- [BELUM DITULIS] -->

## BAB II PEMBAHASAN

### <Subbab BAB II sesuai docs/02-struktur-laporan.md>
<!-- [BELUM DITULIS] -->

## BAB III PENUTUP

### <Subbab BAB III sesuai docs/02-struktur-laporan.md>
<!-- [BELUM DITULIS] -->

## BAGIAN AKHIR

### Daftar Pustaka
<!-- [BELUM DITULIS] -->

### Lampiran
<!-- [BELUM DITULIS] -->
```

---

## 2. Format Ringkasan Audit Penyerahan Subbab (Disampaikan di Chat)

Setiap kali selesai menyusun satu subbab pada `drafts/laporan.md`, sampaikan ringkasan berikut kepada pengguna agar naskah di `drafts/laporan.md` tetap bersih dari catatan kerja:

```markdown
### Ringkasan Audit Subbab: <Nomor & Judul Subbab>

- **Status Draf:** Draf Awal | Revisi | Disetujui Pengguna
- **Kepatuhan Struktur & Batas Cakupan:** [Sudah sesuai docs/02-struktur-laporan.md & bebas overlap]
- **Daftar Bukti (`EV-xxx`) yang Dirujuk:** [Daftar ID & keterangannya]
- **Daftar Referensi (`REF-xxx`) yang Dikutip:** [Daftar ID & sitasi APA 7th]
- **Poin Menunggu Konfirmasi Pengguna:** [Tidak ada / Daftar spesifik]
```
