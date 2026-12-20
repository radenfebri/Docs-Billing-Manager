---
title: Script Event PPPoE dan Hotspot
deprecated: false
hidden: false
icon: fad fa-code
metadata:
  title: Script Event PPPoE, Hotspot, dan Telegram BilMan
  description: Menghubungkan event login/logout MikroTik dengan pencatatan voucher dan notifikasi Telegram BilMan.
  keywords:
    - script PPPoE MikroTik
    - on-up on-down
    - script Hotspot
    - on-login on-logout
    - notifikasi Telegram PPPoE
---

Script event membuat MikroTik mengirim pemberitahuan ke BilMan saat sesi PPPoE atau Hotspot berubah. Script ini berbeda dari script isolir: event hanya melaporkan status/sesi, sedangkan isolir mengubah profile layanan. Lihat [Pengaturan Isolir PPPoE](/docs/pengaturan-isolir-pppoe) untuk isolir.

```mermaid
flowchart LR
  A[RouterOS mendeteksi event sesi] --> B[Script mengirim event ke BilMan]
  B --> C{Secret dan payload valid?}
  C -->|PPPoE| D[Cocokkan username dan layanan]
  C -->|Hotspot| E[Sinkronkan pemakaian voucher]
  D --> F[Kirim notifikasi ke Group Bot Telegram]
  E --> F
```

## Persiapan umum

1. Di **Pengaturan Sistem**, isi **Base URL** tenant dengan alamat HTTPS yang benar dan pastikan **Access Secret** sudah tersedia.
2. Pastikan router dapat melakukan DNS lookup dan membuat koneksi keluar ke domain BilMan melalui HTTPS.
3. Siapkan Group Bot Telegram, token, dan ID group di **Pengaturan → Telegram** bila event ingin dikirim ke group.
4. Buka halaman script sesuai layanan. Halaman hanya menampilkan script siap salin jika Base URL HTTPS dan Access Secret tersedia.
5. Salin script dari halaman tenant sendiri. Jangan mengganti URL/secret dengan contoh dari tenant lain.

## Event PPPoE: up dan down

1. Buka **Pengaturan → Script PPPoE**.
2. Jalankan perintah **Buat pppEventUP** dan **Buat pppEventDown** yang ditampilkan halaman pada terminal RouterOS. Perintah ini membuat tempat untuk source script.
3. Buka **System → Scripts** pada MikroTik. Isi source untuk `pppEventUP` dan `pppEventDown` menggunakan source yang sesuai dari halaman BilMan.
4. Buka **PPP → Profiles** dan edit profile yang benar-benar digunakan pelanggan BilMan.
5. Isi **On Up** dan **On Down** dengan command pemanggil yang disediakan halaman Script PPPoE. Jangan tempel seluruh source ke kolom profile tersebut.
6. Simpan profile dan uji satu akun PPPoE: putus/sambungkan sesi, lalu periksa event di group Telegram dan log BilMan.

Saat up, event dapat membawa username, jumlah sesi aktif, serta local/remote IP. Saat down, event membawa username dan jumlah sesi aktif. BilMan mencari record layanan berdasarkan username PPPoE untuk menyertakan informasi pelanggan. Comment pada PPP Secret bukan pengganti username dan tidak perlu diubah untuk event ini.

### Jangan menimpa script profile yang sudah ada

Kolom **On Up**/**On Down** mungkin sudah dipakai untuk script tenant lain. Simpan salinannya dan gabungkan pemanggil BilMan dengan urutan yang sesuai; jangan menghapus otomasi jaringan yang sudah berjalan tanpa meninjau fungsinya. Pastikan variabel event tetap dipanggil dari profile PPP yang digunakan akun.

## Event Hotspot: login dan logout

1. Buka **Pengaturan → Script Hotspot**.
2. Pada MikroTik, buka **IP → Hotspot → User Profiles** dan pilih profile yang dipakai voucher BilMan.
3. Tempel script `on-login` ke field **On Login** dan `on-logout` ke **On Logout**.
4. Simpan, lalu uji login dan logout dengan voucher uji.
5. Periksa menu Manajemen Hotspot untuk melihat status pemakaian/masa aktif voucher dan periksa group Telegram.

Event membawa username voucher, jenis event, dan identity router. BilMan mencoba mencocokkan voucher, menyinkronkan data mulai/pemakaian/expiry yang tersedia, lalu mengirim notifikasi. Jika username voucher belum ada atau tidak cocok, notifikasi dapat menyebut data voucher tidak ditemukan; cek ejaan, router, dan hasil sinkronisasi terlebih dahulu.

## Peran Telegram

Notifikasi event PPPoE/Hotspot menggunakan **Group Bot** dan **ID Group** yang dikonfigurasi tenant. **Sender Bot** dipakai untuk chat pribadi pelanggan dan bukan tujuan notifikasi event router.

Group Bot juga menerima command operasional yang didukung versi BilMan, misalnya:

| Command | Fungsi |
| --- | --- |
| `/pppon` dan `/pppoff` | Laporan layanan PPPoE aktif dan nonaktif. |
| `/vcron` dan `/vcroff` | Laporan voucher Hotspot aktif dan nonaktif. |
| `/isolirmanual username`, `/isolirmanual kode_billing`, atau `/isolirmanual nama` | Meminta proses isolir manual untuk pelanggan yang cocok. Periksa hasil dan target sebelum mengandalkan perubahan router. |
| `/restart username`, `/restart kode_billing`, atau `/restart nama` | Memulai ulang sesi PPPoE target. Gunakan hanya dari group operasional yang dibatasi. |
| `/bayar ...` atau `/generatetagihan ...` | Aksi tagihan sesuai prompt bot dan hak operator. Tinjau target, periode, dan nominal sebelum konfirmasi. |

Daftar command aktual dapat berubah menurut versi. Gunakan `/help` dari group yang diizinkan. Detail konfigurasi bot, webhook, dan pembatasan group ada di [Integrasi Telegram](/docs/telegram).

## Keamanan dan batasan koneksi

- Access Secret dan token bot adalah rahasia tenant. Jangan kirim source yang sudah berisi nilai tersebut ke forum, tiket publik, atau repository.
- Script yang dibuat BilMan mengirim data event melalui POST ke URL HTTPS tenant. Gunakan script yang dihasilkan halaman konfigurasi.
- Script RouterOS yang saat ini dibuat BilMan menetapkan `check-certificate=no` untuk kompatibilitas koneksi MikroTik. HTTPS mengenkripsi lalu lintas, tetapi router tidak memvalidasi identitas sertifikat pada koneksi itu. Batasi akses jaringan dan jaga endpoint/secret; jangan menganggap opsi tersebut sebagai validasi sertifikat.
- Webhook event menerima secret yang sama dengan **Access Secret** sistem. Jika secret bocor, ganti melalui pengaturan sistem dan perbarui script di seluruh router terkait.
- Command Telegram dapat mengubah layanan/tagihan. Batasi ke group privat dan anggota yang memang berwenang.

## Troubleshooting

1. **Halaman script menyatakan belum siap:** periksa HTTPS Base URL dan Access Secret.
2. **Router tidak mengirim event:** periksa syntax/source script, field profile yang digunakan pelanggan, DNS, firewall keluar, dan log RouterOS.
3. **Telegram tidak menerima event:** uji Group Bot dengan `/help`; cek token, ID group, webhook, serta log aplikasi. Event router tetap dapat diterima BilMan walaupun pengiriman Telegram gagal.
4. **PPPoE muncul tanpa data pelanggan:** username RouterOS harus sama dengan username yang tersimpan pada layanan PPPoE BilMan.
5. **Voucher tidak berubah:** pastikan event menggunakan username voucher yang benar, account/voucher tersedia di BilMan, dan router identity dapat dikenali. Jalankan sinkronisasi Hotspot dari BilMan jika cache router belum terbaru.
6. **Event berulang:** sesi bisa benar-benar putus/sambung beberapa kali. Cocokkan waktu RouterOS dan log BilMan sebelum menganggapnya bug.
