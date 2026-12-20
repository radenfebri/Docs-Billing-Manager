---
title: Integrasi Telegram
deprecated: false
hidden: false
icon: fab fa-telegram
metadata:
  title: Integrasi Telegram BilMan
  description: >-
    Menyiapkan bot group, bot pemberitahuan pelanggan, alamat webhook, dan
    backup Telegram.
  keywords:
    - Telegram Bot
    - webhook Telegram
    - bot group
    - notifikasi Telegram
    - backup Telegram
---
BilMan menyediakan dua kegunaan bot Telegram yang dikonfigurasi pada **Pengaturan → Telegram**:

| Bot | Tujuan | Pengaturan utama |
| --- | --- | --- |
| **Group Bot** | Menerima perintah operasional dalam satu group yang diizinkan. Digunakan juga untuk mengirim cadangan database jika fitur Telegram diaktifkan. | Bot Token (Group), ID Group. |
| **Sender Bot** | Menghubungkan chat Telegram pribadi pelanggan ke layanan agar BilMan dapat mengirim notifikasi langsung. | Aktifkan Sender Bot dan isi token bot sender. |

Gunakan token berbeda untuk Group Bot dan Sender Bot. Keduanya memakai alamat website tenant yang sama, tetapi alamat webhook masing-masing bot harus didaftarkan secara terpisah dari halaman Telegram.

## Sebelum mulai

1. Buat bot melalui akun Telegram resmi **BotFather**.
2. Salin token bot yang benar dan simpan di pengelola kata sandi tenant.
3. Untuk Group Bot, buat group operasional privat. Masukkan hanya admin yang memang berwenang menjalankan command BilMan.
4. Pastikan website tenant dapat diakses melalui HTTPS dari server Telegram.
5. Pastikan peran Anda memiliki izin `settings_telegram.view` untuk melihat dan `settings_telegram.update` untuk mengubah pengaturan Telegram.

Jangan menaruh token bot di chat group atau membagikan alamat webhook yang dibuat BilMan. Alamat tersebut dapat memuat token bot atau kunci rahasia.

## Mengatur Group Bot

1. Buka **Pengaturan → Telegram**.
2. Isi **Bot Token (Group)** dan **ID Group**. Untuk group/supergroup, ID sering berupa angka negatif; gunakan ID yang tepat, bukan username group.
3. Simpan.
4. Gunakan URL **Webhook Group** yang ditampilkan BilMan untuk mendaftarkan webhook ke Telegram. Gunakan alamat itu apa adanya dan rahasiakan.
5. Buka tautan **Command** dari halaman yang sama untuk memasang daftar perintah pada BotFather.
6. Kirim `/help` dari group yang diizinkan dan pastikan bot membalas.

BilMan hanya menerima perintah dari group/supergroup yang ID-nya sama persis dengan **ID Group** yang disimpan. Pesan dari group lain diabaikan. Daftar perintah dapat meliputi pemeriksaan PPPoE/perangkat/voucher, pembayaran, pembuatan tagihan, isolir manual, memulai ulang sesi, dan laporan status. Perintah yang mengubah layanan atau pembayaran hanya boleh digunakan oleh anggota group yang berwenang.

Notifikasi sesi PPPoE up/down dan Hotspot login/logout berasal dari script RouterOS, bukan dari Sender Bot pelanggan. Cara memasang event script dan memeriksanya dijelaskan pada [Script Event PPPoE, Hotspot, dan Telegram](/docs/script-event-pppoe-hotspot).

## Mengatur Sender Bot untuk pelanggan

1. Buat bot kedua melalui BotFather agar token dan pemberitahuan pelanggan terpisah dari Group Bot.
2. Aktifkan **Sender Bot** dan isi tokennya di halaman Telegram BilMan.
3. Simpan, lalu daftarkan **Webhook Sender** yang ditampilkan BilMan.
4. Pelanggan membuka chat pribadi dengan bot sender dan mengirim `/start KODE_BILLING` atau `/link KODE_BILLING`. Username PPPoE dapat digunakan jika kode billing tidak ada.
5. Cocokkan nama pelanggan, username, dan kode billing pada balasan bot sebelum menganggap akun berhasil terhubung.
6. Pelanggan dapat menerima notifikasi tagihan/pembayaran melalui chat yang sudah terhubung.

Berikan kode billing hanya kepada pelanggan yang tepat. Bila pelanggan mengirim identifier yang salah, verifikasi nomor/chat pelanggan dan hubungkan ulang dengan kode yang benar.

```mermaid
flowchart TD
  A[Isi token bot di BilMan] --> B{Jenis bot}
  B -->|Group| C[Isi ID group privat]
  C --> D[Daftarkan alamat Webhook Group dan perintah bot]
  D --> E[Uji /help dari group yang diizinkan]
  B -->|Sender| F[Aktifkan Sender Bot dan daftarkan alamat webhook]
  F --> G[Pelanggan kirim /start kode_billing ke chat pribadi]
  G --> H[Verifikasi identitas layanan]
  H --> I[Gunakan chat untuk notifikasi pelanggan]
```

## Backup database ke Telegram

Cadangan database dikirim menggunakan **Group Bot Token** dan **ID Group** dari pengaturan Telegram. Pengaturan jadwal memerlukan izin `settings_database_backup.auto`, sedangkan pengiriman uji memerlukan `settings_database_backup.test`. Kode izin ini hanya dapat diberikan oleh administrator melalui pengaturan peran.

1. Pastikan Group Bot dan ID Group sudah diuji.
2. Buka **Backup Database** dan atur backup otomatis sesuai jadwal tenant.
3. Kirim backup uji ke group privat yang benar.
4. Pastikan file diterima, ukurannya masuk akal, dan dapat diunduh.
5. Simpan salinan penting di lokasi lain yang terpisah dari server produksi. Backup di Telegram saja bukan salinan pemulihan yang cukup.

Jangan pernah mengimpor backup produksi sebelum memastikan database tujuan, tanggal backup, dan rencana pemulihan. Hindari mengirim dump yang berisi rahasia ke group yang anggota atau kebijakannya belum ditinjau.

## Keamanan bot

- Gunakan group privat dengan anggota terbatas. Group Bot dapat menjalankan perintah untuk mengubah data tenant.
- Jangan berikan token bot kepada semua operator. Batasi perubahan Telegram kepada pengguna yang memang bertugas mengelolanya.
- Kunci rahasia untuk menerima pemberitahuan dikelola melalui **Pengaturan Sistem** BilMan. Jaga kunci dan alamat webhook tetap privat.
- Jika token tersebar, cabut atau ganti melalui BotFather, perbarui di BilMan, lalu daftarkan ulang alamat webhook.
- Jika group berubah, perbarui ID Group dan uji bahwa group lama tidak lagi dapat menjalankan command.
- Tinjau log BilMan setelah tindakan pembayaran, isolir, restart, atau perubahan konfigurasi.

## Jika bot tidak membalas

1. Pastikan token yang tersimpan benar. Jika token lama sudah tersimpan, membiarkan kolom token kosong berarti tetap memakai token tersebut. Isi kolom hanya jika ingin menggantinya.
2. Pastikan website tenant memakai HTTPS dan alamat webhook serta kunci rahasia yang ditampilkan di pengaturannya sudah benar.
3. Untuk perintah group, cocokkan jenis chat dan ID Group dengan tepat.
4. Untuk notifikasi pelanggan, pastikan Sender Bot aktif, chat pribadi sudah dihubungkan dengan kode billing/username yang benar, dan layanan memiliki chat ID.
5. Untuk backup, periksa bahwa Group Bot Token dan ID Group terisi serta fitur auto backup diaktifkan.
6. Periksa log aplikasi dan respons Telegram sebelum mendaftarkan ulang webhook. Jangan menekan konfigurasi berulang tanpa perubahan.