---
title: Script Event PPPoE dan Hotspot
deprecated: false
hidden: false
icon: fad fa-code
metadata:
  title: Script Event PPPoE, Hotspot, dan Telegram BilMan
  description: Menghubungkan perubahan sesi MikroTik dengan pencatatan voucher dan pemberitahuan Telegram BilMan.
  keywords:
    - script PPPoE MikroTik
    - on-up on-down
    - script Hotspot
    - on-login on-logout
    - notifikasi Telegram PPPoE
---

Script peristiwa (event) membuat MikroTik memberi tahu BilMan saat pelanggan mulai atau mengakhiri sesi PPPoE atau Hotspot. Script ini hanya melaporkan perubahan sesi. Script isolir memiliki tugas berbeda, yaitu mengganti profil layanan pelanggan. Lihat [Pengaturan Isolir PPPoE](/docs/pengaturan-isolir-pppoe) untuk pengaturan isolir.

```mermaid
flowchart LR
  A[RouterOS mendeteksi event sesi] --> B[Script mengirim event ke BilMan]
  B --> C{Kunci rahasia dan isi pesan valid?}
  C -->|PPPoE| D[Cocokkan username dan layanan]
  C -->|Hotspot| E[Sinkronkan pemakaian voucher]
  D --> F[Kirim notifikasi ke Group Bot Telegram]
  E --> F
```

## Persiapan umum

1. Di **Pengaturan Sistem**, pastikan **Base URL** berisi alamat website tenant yang benar dan diawali HTTPS. Pastikan **Access Secret** juga sudah tersedia. Salin nilainya dari pengaturan tenant sendiri; dokumentasi ini tidak memuat alamat website tenant.
2. Pastikan router dapat mencari alamat website tenant dan membuat koneksi HTTPS ke luar jaringan.
3. Siapkan Group Bot Telegram, token, dan ID group di **Pengaturan → Telegram** bila event ingin dikirim ke group.
4. Buka halaman script sesuai layanan. Script siap disalin jika Base URL HTTPS dan Access Secret tersedia.
5. Salin script dari halaman tenant sendiri. Jangan memakai alamat website atau kunci rahasia milik tenant lain.

## Event PPPoE: up dan down

1. Buka **Pengaturan → Script PPPoE**.
2. Jalankan perintah **Buat pppEventUP** dan **Buat pppEventDown** yang ditampilkan halaman pada terminal RouterOS. Perintah ini menyiapkan dua script dengan nama tersebut.
3. Buka **System → Scripts** pada MikroTik. Isi kolom **Source** untuk `pppEventUP` dan `pppEventDown` dengan teks script yang sesuai dari halaman BilMan.
4. Buka **PPP → Profiles** dan ubah profil yang benar-benar digunakan pelanggan BilMan.
5. Isi kolom **On Up** dan **On Down** dengan perintah pemanggil yang disediakan halaman Script PPPoE. Jangan tempel seluruh isi script ke kolom profil tersebut.
6. Simpan profil, lalu uji satu akun PPPoE dengan memutus dan menyambungkan kembali sesinya. Periksa pemberitahuan di group Telegram dan catatan aktivitas BilMan.

Saat sesi dimulai, pemberitahuan dapat memuat username, jumlah sesi aktif, serta alamat IP lokal dan pelanggan. Saat sesi berakhir, pemberitahuan memuat username dan jumlah sesi aktif. BilMan mencari layanan berdasarkan username PPPoE untuk menyertakan informasi pelanggan. Catatan pada PPP Secret tidak menggantikan username dan tidak perlu diubah untuk event ini.

### Jangan menimpa script profil yang sudah ada

Kolom **On Up**/**On Down** mungkin sudah dipakai oleh script lain. Simpan salinannya dan gabungkan perintah pemanggil BilMan dengan urutan yang sesuai. Jangan menghapus otomatisasi jaringan yang sudah berjalan sebelum memahami fungsinya. Pastikan data sesi tetap diteruskan dari profil PPP yang dipakai akun.

## Event Hotspot: login dan logout

1. Buka **Pengaturan → Script Hotspot**.
2. Pada MikroTik, buka **IP → Hotspot → User Profiles** dan pilih profil pengguna yang dipakai voucher BilMan.
3. Tempel script `on-login` ke kolom **On Login** dan `on-logout` ke kolom **On Logout**.
4. Simpan, lalu uji login dan logout dengan voucher uji.
5. Periksa menu Manajemen Hotspot untuk melihat status pemakaian/masa aktif voucher dan periksa group Telegram.

Pemberitahuan memuat username voucher, jenis perubahan, dan identitas router. BilMan mencocokkan voucher, memperbarui waktu mulai/pemakaian/kedaluwarsa yang tersedia, lalu mengirim pemberitahuan. Jika username voucher belum ada atau tidak cocok, BilMan dapat menyatakan voucher tidak ditemukan. Periksa ejaan username, router, dan waktu pembaruan data terlebih dahulu.

## Peran Telegram

Notifikasi event PPPoE/Hotspot menggunakan **Group Bot** dan **ID Group** yang dikonfigurasi tenant. **Sender Bot** dipakai untuk chat pribadi pelanggan dan bukan tujuan notifikasi event router.

Group Bot juga menerima perintah operasional yang tersedia pada versi BilMan, misalnya:

| Command | Fungsi |
| --- | --- |
| `/pppon` dan `/pppoff` | Laporan layanan PPPoE aktif dan nonaktif. |
| `/vcron` dan `/vcroff` | Laporan voucher Hotspot aktif dan nonaktif. |
| `/isolirmanual username`, `/isolirmanual kode_billing`, atau `/isolirmanual nama` | Meminta proses isolir manual untuk pelanggan yang cocok. Periksa hasil dan target sebelum mengandalkan perubahan router. |
| `/restart username`, `/restart kode_billing`, atau `/restart nama` | Memulai ulang sesi PPPoE target. Gunakan hanya dari group operasional yang dibatasi. |
| `/bayar ...` atau `/generatetagihan ...` | Tindakan tagihan mengikuti pertanyaan bot dan izin operator. Periksa pelanggan, periode, dan nominal sebelum menyetujui. |

Daftar perintah dapat berubah menurut versi. Kirim `/help` dari group yang diizinkan untuk melihat perintah yang tersedia. Cara mengatur bot, alamat webhook (alamat pemberitahuan otomatis), dan batas akses group dijelaskan pada [Integrasi Telegram](/docs/telegram).

## Keamanan dan batasan koneksi

- Access Secret dan token bot adalah kunci rahasia tenant. Jangan kirim isi script yang sudah memuat kunci itu ke forum, tiket publik, atau repositori.
- Script yang dibuat BilMan mengirim data perubahan sesi dengan metode POST melalui HTTPS ke website tenant. Gunakan script yang disediakan halaman pengaturan.
- Script RouterOS yang saat ini dibuat BilMan menetapkan `check-certificate=no` agar kompatibel dengan koneksi MikroTik. HTTPS tetap mengenkripsi lalu lintas, tetapi router tidak memeriksa apakah sertifikat server benar-benar milik server tujuan. Batasi akses jaringan dan lindungi alamat webhook serta Access Secret.
- Alamat webhook menerima kunci rahasia yang sama dengan **Access Secret** sistem. Jika kunci itu bocor, ganti melalui pengaturan sistem dan perbarui script pada semua router terkait.
- Perintah Telegram dapat mengubah layanan/tagihan. Batasi penggunaannya ke group privat dan anggota yang memang berwenang.

## Troubleshooting

1. **Halaman script menyatakan belum siap:** periksa alamat Base URL HTTPS dan Access Secret pada pengaturan tenant.
2. **Router tidak mengirim pemberitahuan:** periksa penulisan script, kolom profil yang dipakai pelanggan, DNS, firewall koneksi keluar, dan catatan RouterOS.
3. **Telegram tidak menerima pemberitahuan:** uji Group Bot dengan `/help`; periksa token, ID group, alamat webhook, dan catatan aplikasi. BilMan tetap dapat menerima perubahan sesi dari router meskipun pengiriman Telegram gagal.
4. **PPPoE muncul tanpa data pelanggan:** username RouterOS harus sama dengan username yang tersimpan pada layanan PPPoE BilMan.
5. **Data voucher tidak berubah:** pastikan script mengirim username voucher yang benar, voucher tersedia di BilMan, dan identitas router dikenali. Minta BilMan memperbarui data Hotspot jika salinan data router yang tampil sudah lama.
6. **Event berulang:** sesi bisa benar-benar putus/sambung beberapa kali. Cocokkan waktu RouterOS dan log BilMan sebelum menganggapnya bug.
