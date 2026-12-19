# MailTool — Aplikasi Desktop Kelola Email Hosting cPanel untuk Windows

**MailTool** adalah aplikasi desktop (Windows) untuk mengelola email hosting cPanel tanpa buka webmail: baca dan balas inbox, kirim email baru, buat mailbox baru otomatis, dan cek kesehatan DNS domain (MX, SPF, DKIM, DMARC) — semua dari satu jendela ringan di komputer kamu.

Cocok untuk pemilik bisnis, reseller hosting, admin IT, dan siapa pun yang mengelola banyak email `@namadomain.com` di cPanel dan ingin cara yang lebih cepat daripada login webmail satu per satu.

## Unduh MailTool.exe gratis

**[⬇️ Unduh versi terbaru di halaman Releases](../../releases/latest)** — file `MailTool.exe`, tidak perlu instalasi, langsung jalankan.

- Trial gratis **14 hari** (1 domain, 3 mailbox baru, 10 email/hari).
- Untuk lisensi penuh atau pertanyaan, kunjungi [akhmadfabiyan.com](https://akhmadfabiyan.com).

## Tampilan Aplikasi

| Kotak Masuk | Pengaturan Akun |
|---|---|
| ![Kotak masuk MailTool](assets/kotak-masuk.jpg) | ![Pengaturan akun cPanel MailTool](assets/pengaturan.jpg) |

## Fitur Utama

- **Kotak masuk multi-mailbox** — pantau beberapa mailbox dari satu atau beberapa domain cPanel sekaligus, cari email berdasarkan pengirim/subjek/lampiran.
- **Kirim & balas email** — tulis email baru atau balas langsung dari dalam aplikasi, lengkap dengan lampiran.
- **Buat mailbox baru otomatis** — isi nama depan email, domain, dan kuota, MailTool yang membuatkan mailbox-nya lewat API resmi cPanel (UAPI).
- **Cek kesehatan DNS domain** — verifikasi otomatis rekam MX, SPF, DKIM, dan DMARC domain, lengkap dengan peringatan kalau ada yang hilang atau salah (penting supaya email tidak masuk folder spam penerima).
- **Multi-akun & multi-domain** — kelola beberapa akun hosting cPanel dan beberapa domain dari satu aplikasi yang sama.
- **Trial 14 hari gratis**, tanpa kartu kredit, dengan opsi aktivasi lisensi penuh lewat kode lisensi.

## Cara Install MailTool

1. Buka halaman **[Releases](../../releases/latest)**, unduh `MailTool.exe`.
2. Jalankan `MailTool.exe` — tidak perlu proses instalasi apa pun.
   - Windows mungkin menampilkan peringatan **"Windows protected your PC"** (SmartScreen) karena aplikasi ini belum memakai sertifikat code-signing berbayar. Ini normal untuk aplikasi baru yang belum punya "reputasi" di Microsoft — bukan berarti aplikasinya berbahaya. Klik **"More info" / "Info lainnya"** lalu **"Run anyway" / "Jalankan saja"** untuk melanjutkan.
3. Di layar **Pengaturan**, tambahkan akun hosting cPanel kamu: host cPanel, username, dan API Token (buat di cPanel → *Security* → *Manage API Tokens*).
4. Klik **"Uji koneksi & deteksi domain"** — MailTool otomatis mendeteksi domain yang kamu kelola di akun itu.
5. Selesai — mailbox yang sudah ada langsung tampil di kotak masuk, dan kamu bisa langsung membuat mailbox baru, mengirim email, atau mengecek status DNS domain.

Trial 14 hari berjalan otomatis sejak pertama kali dipakai. Untuk lisensi penuh, buka menu **Lisensi & Trial** di dalam aplikasi.

## Keamanan & Privasi

MailTool terhubung langsung ke server hosting cPanel kamu sendiri (lewat API resmi cPanel dan IMAP/SMTP) — tidak ada data email yang melewati server pihak ketiga. Kredensial disimpan terenkripsi di komputer kamu sendiri.

## Pertanyaan Umum (FAQ)

**Apakah MailTool gratis?**
Ya, trial 14 hari gratis penuh (1 domain, 3 mailbox baru, 10 email/hari). Setelah itu bisa lanjut dengan lisensi penuh.

**Apakah MailTool perlu instalasi?**
Tidak. `MailTool.exe` adalah aplikasi portable — unduh dan langsung jalankan, tanpa installer.

**Kenapa Windows menampilkan peringatan saat membuka MailTool.exe?**
Itu peringatan SmartScreen standar Windows untuk aplikasi baru yang belum bersertifikat code-signing — bukan indikasi virus. Pilih "Info lainnya" → "Jalankan saja".

**Hosting apa saja yang didukung?**
Hosting apa pun yang memakai panel **cPanel** dengan akses API Token (Security → Manage API Tokens).

**Apakah source code MailTool tersedia di sini?**
Tidak. Repo ini hanya berisi berkas rilis (`MailTool.exe`) untuk diunduh; source code tidak dipublikasikan.

## Dukungan

Untuk lisensi penuh, bantuan instalasi, atau laporan bug, kunjungi [akhmadfabiyan.com](https://akhmadfabiyan.com).
