---
title: Manajemen Hotspot
deprecated: false
hidden: false
icon: fad fa-wifi
metadata:
  title: Manajemen Hotspot BilMan
  description: Menyiapkan profil, pool, dan voucher Hotspot tenant.
  keywords:
    - Hotspot
    - voucher
    - profil Hotspot
    - MikroTik
---

BilMan menyediakan pengelolaan profil Hotspot dan voucher pada router yang terhubung. Ketersediaan aksi bergantung pada koneksi router dan izin akun.

## Urutan penyiapan

```mermaid
flowchart LR
  A[Pilih router] --> B[Siapkan profil Hotspot]
  B --> C[Periksa pool dan batas sesi]
  C --> D[Buat atau tambahkan voucher]
  D --> E[Periksa username, profil, harga, dan masa berlaku]
  E --> F[Distribusikan voucher]
```

1. Pastikan router yang dituju online.
2. Buat atau sinkronkan profil Hotspot dengan batas waktu, kuota, atau konfigurasi yang diperlukan tenant.
3. Pada menu voucher, pilih router dan profil yang benar.
4. Untuk membuat banyak voucher sekaligus, tinjau jumlah, pola username/kata sandi, harga, dan hasil sebelum menyimpan.
5. Uji satu voucher di jaringan yang sesuai sebelum mendistribusikan satu batch besar.

## Setelah voucher digunakan

Periksa status, waktu mulai/berakhir, dan data sesi pada halaman voucher. Jika tenant mengaktifkan integrasi pembukuan atau pencatatan penjualan, cek entri yang tercatat pada **Pembukuan**. Jangan menghapus atau membuat ulang voucher hanya untuk mengatasi tampilan status; periksa dulu router dan catatan transaksinya.

## Jika pembuatan gagal

Pastikan router online, profil tersedia, data CSV sesuai template, dan akun memiliki izin. Untuk perubahan router, hasil UI dapat bergantung pada koneksi dan respons router; cek status proses sebelum mencoba ulang.

Untuk mengatur harga tiap profil Hotspot dan memahami penggunaan harga pada voucher, lihat panduan [Harga Paket](/docs/harga-paket).
