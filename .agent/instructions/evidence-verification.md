# Panduan Verifikasi Bukti Teknis (`evidence-verification.md`)

Dokumen ini mendefinisikan mekanisme pengendalian kebenaran teknis agar tidak ada klaim implementasi, konfigurasi, atau hasil uji yang dikarang.

---

## 1. Tiga Status Klasifikasi Informasi

Seluruh fakta, spesifikasi, konfigurasi, dan hasil pengujian di `docs/01-konteks-dan-verifikasi.md` wajib diklasifikasikan ke dalam salah satu dari tiga status berikut:

| Status | Definisi | Boleh Ditulis sebagai Fakta Final di Laporan? |
| :--- | :--- | :--- |
| **`Terverifikasi`** | Didukung oleh bukti primer yang telah diperiksa (screenshot, output terminal, cuplikan konfigurasi tersanitasi, atau log pengujian) dengan ID `EV-xxx` di `docs/03-inventaris-bukti.md`. | **Ya**, dengan merujuk ID bukti terkait. |
| **`Catatan proyek`** | Berasal dari catatan atau informasi awal yang diberikan pengguna, tetapi bukti aktualnya belum diperiksa/dikumpulkan. | **Belum.** Harus diverifikasi terlebih dahulu sebelum masuk ke draf final. |
| **`Perlu konfirmasi`** | Informasi belum tersedia atau masih ambigu (misalnya spesifikasi hardware host, rincian port forwarding, hasil monitoring, atau kendala aktual). | **Tidak.** Wajib ditandai dan dikonfirmasi kepada pengguna. |

---

## 2. Jenis Bukti Teknis yang Sah

Setiap klaim implementasi dan pengujian harus dapat ditelusuri ke minimal satu jenis bukti di direktori `evidence/`:

1. **Screenshot (`evidence/screenshots/`):** Tangkapan layar tampilan VirtualBox, terminal SSH, status layanan, hasil pengujian browser/HTTPS, atau antarmuka aplikasi.
2. **Log & Output Terminal (`evidence/logs/`):** Hasil eksekusi perintah verifikasi (`uname -a`, `lsb_release -a`, `apache2 -v`, `php -v`, `mariadb --version`, `ufw status verbose`, `fail2ban-client status`, `curl -I`, output *test suite*, dan hasil monitoring performa).
3. **Konfigurasi Tersanitasi (`evidence/configs/`):** Salinan parsial berkas konfigurasi relevan (VirtualHost Apache, `sshd_config`, jail Fail2ban, direktif keamanan `php.ini`, aturan header) yang telah dibersihkan dari data sensitif.

---

## 3. Aturan Penamaan dan Registrasi Bukti

- Setiap bukti yang masuk ke `evidence/` wajib didaftarkan pada `docs/03-inventaris-bukti.md` menggunakan format ID berurutan: `EV-001`, `EV-002`, dan seterusnya.
- **Konvensi nama file:** `EV-NNN_babX-Y_deskripsi-singkat.ext`
  - Contoh: `EV-001_bab1-6_ubuntu-version.txt`
  - Contoh: `EV-008_bab2-4_ufw-status.png`
- Gunakan template `.agent/templates/evidence-template.md` saat mendokumentasikan paket bukti baru.

---

## 4. Protokol Sanitasi dan Keamanan Data

- **Dilarang keras** meminta, mencatat, atau menyimpan *password*, *private key*, *API token*, *session cookie*, *secret key*, *hash* kredensial, atau informasi pribadi sensitif di dalam file bukti maupun dokumen Markdown.
- Sebelum menyimpan log atau cuplikan konfigurasi ke `evidence/`, pastikan nilai sensitif telah diganti dengan placeholder netral seperti `[REDACTED]` atau `<redacted-credential>`.
- AI Agent **tidak boleh** mengubah konfigurasi server, sistem operasi, maupun database proyek secara langsung; pengambilan bukti dilakukan oleh pengguna atau atas arahan eksplisit pengguna tanpa memodifikasi sistem target.

---

## 5. Penanganan Bukti yang Belum Lengkap

Apabila suatu subbab membutuhkan data yang masih berstatus `Catatan proyek` atau `Perlu konfirmasi`:

1. Hentikan penyusunan klaim teknis untuk bagian tersebut.
2. Cantumkan secara eksplisit daftar bukti spesifik yang dibutuhkan (beserta saran perintah read-only yang aman jika relevan).
3. Tunggu pengguna menyediakan bukti atau memberikan keputusan tertulis sebelum melanjutkan.
