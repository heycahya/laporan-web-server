# Template Pencatatan Bukti Teknis (`evidence-template.md`)

Gunakan format ini saat merekam atau melampirkan bukti teknis baru ke `evidence/` sebelum didaftarkan ke tabel utama pada `docs/03-inventaris-bukti.md`.

---

```markdown
## [EV-NNN] <Judul Deskriptif Singkat Bukti>

| Atribut | Nilai |
| :--- | :--- |
| **ID Bukti** | `EV-NNN` |
| **Jenis Bukti** | `Screenshot | Log/Output Terminal | Konfigurasi Tersanitasi` |
| **Lokasi File** | `evidence/<screenshots|logs|configs>/EV-NNN_babX-Y_deskripsi.<ext>` |
| **Tanggal Pengambilan** | `<YYYY-MM-DD>` |
| **Sumber / Lingkungan** | `Host (Linux Mint) | Guest VM (Ubuntu Server) | Browser/Klien` |
| **Perintah / Cara Perolehan** | `` `<perintah read-only atau langkah tangkapan layar>` `` |
| **Subbab Terkait** | `<mis. 1.6.2, 2.4 Konfigurasi UFW, 2.5 Pengujian Keamanan>` |
| **Item Konteks yang Diverifikasi** | `<Sebutkan item spesifik di docs/01-konteks-dan-verifikasi.md>` |
| **Status Sanitasi** | `Sudah disanitasi (bebas password/key/token/cookie)` |
| **Status Verifikasi** | `Terverifikasi | Perlu konfirmasi` |

### Ringkasan Fakta yang Terlihat pada Bukti

- `<Catat hanya fakta objektif yang benar-benar tampak pada screenshot/log/konfigurasi>`
- `<Jangan menambahkan interpretasi atau klaim di luar isi bukti>`

### Catatan Sanitasi (Jika Ada)

- `<Sebutkan bagian sensitif yang disamarkan dengan [REDACTED], atau tulis "Tidak ada data sensitif pada bukti ini">`
```
