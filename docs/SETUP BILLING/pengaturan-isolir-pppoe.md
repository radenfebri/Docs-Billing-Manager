---
title: Pengaturan Isolir PPPoE
deprecated: false
hidden: false
icon: fad fa-user-lock
metadata:
  title: Pengaturan dan Alur Isolir PPPoE BilMan
  description: Menyiapkan profil isolir MikroTik, membatasi layanan pelanggan, dan memulihkannya setelah pembayaran.
  keywords:
    - isolir PPPoE
    - unisolir
    - profil isolir MikroTik
    - auto isolir
    - isolir manual
---

Isolir membatasi layanan PPPoE ketika tagihan belum dibayar. Ada dua bagian yang perlu disiapkan: aturan isolir pada router dan pengaturan kapan BilMan menerapkannya. Menyiapkan profil router saja tidak otomatis mengisolir pelanggan.

```mermaid
flowchart LR
  A[Atur profil dan portal isolir per router] --> B[BilMan memeriksa status tagihan]
  B --> C{Jadwal otomatis atau aksi manual?}
  C --> D[Ubah profil akun PPP di MikroTik]
  D --> E[Pelanggan melihat portal isolir]
  E --> F[Pembayaran terkonfirmasi]
  F --> G[Kembalikan profil normal]
```

## Persiapan

1. Tambahkan router di BilMan dan pastikan koneksi ke router berhasil.
2. Pastikan router memiliki profil PPPoE normal yang dipakai pelanggan.
3. Tentukan rentang alamat IP khusus pelanggan terisolir yang belum dipakai jaringan lain. Periksa subnet, gateway, DHCP, dan jalur jaringan agar tidak bertabrakan.
4. Pastikan halaman isolir tenant dapat dibuka oleh pelanggan melalui router.
5. Simpan cadangan konfigurasi router sebelum mengubah firewall, DNS, NAT, atau proxy.

## Atur konfigurasi router

1. Buka **Pengaturan → Isolir**.
2. Pilih router yang akan diatur. Konfigurasi berlaku per router.
3. Isi nama kumpulan alamat IP, rentang awal/akhir, serta nama daftar alamat isolir dan daftar alamat yang tetap diizinkan. Gunakan nama yang sesuai dengan jaringan router.
4. Pilih alamat halaman isolir bawaan BilMan atau masukkan alamat halaman milik tenant. Tambahkan hanya situs yang memang perlu tetap dapat dibuka pelanggan selama isolir.
5. Tinjau pratinjau aturan yang dibuat dari nilai tersebut.
6. Tekan **Simpan & Kirim ke Router** dan tunggu hasilnya.
7. Pastikan halaman menampilkan status berhasil dan waktu penerapan terakhir. Jika pengaturan tersimpan tetapi pengiriman gagal, router belum tentu menerapkan perubahan tersebut.

BilMan menyiapkan pengaturan MikroTik yang mencakup kumpulan alamat IP dan profil isolir, daftar alamat yang diizinkan, DNS, firewall, proxy, serta pengalihan halaman web ke portal. Pengaturan baru dapat berpengaruh pada aturan firewall/NAT yang sudah ada. Periksa urutan aturan dan pastikan namanya tidak bertabrakan sebelum menerapkannya.

## Isolir otomatis dan manual

**Isolir otomatis** mengikuti jumlah hari dan jam yang dipilih pada **Pengaturan → Sistem**. Proses jadwal di server tenant juga harus berjalan agar tindakan otomatis dieksekusi. Lihat [Jadwal Tagihan, Notifikasi, dan Isolir](/docs/jadwal-tagihan-notifikasi-isolir).

**Isolir manual** dilakukan dari baris layanan PPPoE dengan tombol isolir. **Buka isolir** mengembalikan profil normal. Tindakan ini memerlukan izin pada halaman PPPoE dan router harus dapat dijangkau. Jika layanan pernah diubah, pastikan profil paket normal yang tercatat masih benar sebelum mengisolir pelanggan.

Saat isolir berhasil, BilMan mengganti profil akun PPP pelanggan pada MikroTik ke profil isolir dan menyimpan nama profil sebelumnya agar dapat dipulihkan. Setelah pembayaran dikonfirmasi, BilMan mencoba mengembalikan profil sebelumnya. Jika admin mencatat pembayaran manual, pastikan perubahan status layanan juga berhasil diterapkan pada router.

## Uji sebelum digunakan luas

1. Pilih satu pelanggan uji yang dapat dipulihkan dengan cepat.
2. Catat profil normal dan status awalnya di BilMan/MikroTik.
3. Lakukan isolir manual dan periksa profil PPP Secret pelanggan pada router.
4. Pastikan pelanggan hanya dapat membuka portal/tujuan whitelist yang diharapkan.
5. Buka isolir, kemudian pastikan profil dan koneksi kembali normal.
6. Uji jadwal otomatis pada lingkungan yang sesuai sebelum mengaktifkannya untuk banyak pelanggan.

## Jika isolir tidak bekerja

| Gejala | Pemeriksaan |
| --- | --- |
| BilMan menunjukkan isolir, tetapi pelanggan masih mendapat koneksi normal | Periksa koneksi router dan profil akun PPP pelanggan. Jika perlu, putuskan sesi aktif agar profil baru berlaku saat pelanggan tersambung kembali. |
| Portal isolir tidak terbuka | Periksa rentang IP, DNS, proxy, NAT, firewall, alamat portal, dan daftar alamat yang diizinkan. Pastikan aturan isolir tidak terhalang aturan router lain. |
| Setelah bayar layanan belum pulih | Pastikan tagihan berstatus lunas, router tersambung, dan profil normal sebelumnya masih tersedia. Periksa catatan tindakan sebelum mencoba lagi. |
| Tombol aksi tidak tersedia | Periksa apakah peran akun memiliki izin untuk melihat dan mengelola layanan PPPoE. |
| Status berubah, tetapi router belum berubah | Periksa koneksi router, username/kata sandi API, izin API, dan catatan error. Setelah masalah diperbaiki, ulangi tindakan dari BilMan. |

## Catatan operasional

- Jangan menerapkan pengaturan ke semua router sekaligus sebelum meninjau jaringan dan aturan yang sudah ada pada masing-masing router.
- Jangan memakai pool isolir yang tumpang tindih dengan pool pelanggan normal atau jaringan manajemen.
- Jangan menghapus profil isolir atau profil normal selama pelanggan masih menggunakannya.
- Daftar alamat yang diizinkan dapat membuka akses ke situs tertentu. Masukkan hanya situs yang diperlukan.
- Untuk notifikasi Telegram saat PPPoE up/down, lihat [Script Event PPPoE, Hotspot, dan Telegram](/docs/script-event-pppoe-hotspot).
