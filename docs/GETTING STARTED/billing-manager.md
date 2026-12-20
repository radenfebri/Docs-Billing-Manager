---
title: Mengenal BilMan
excerpt: >-
  Gambaran umum BilMan untuk tenant dan langkah awal mengatur operasional
  billing.
hidden: false
icon: fad fa-house-chimney
metadata:
  title: Billing Manager
  keywords:
    - bilman
    - billman
    - billing
    - manager
    - mikroitk
    - api
    - billing mikroitk
next:
  pages:
    - slug: spesifikasi-persyaratan
      title: Spesifikasi & Persyaratan
      type: basic
---
BilMan membantu tenant mengelola pelanggan internet, router, tagihan, pembayaran, dan operasional layanan dari satu panel. Fitur yang terlihat bergantung pada paket layanan dan izin akun yang diberikan administrator tenant.

## Area utama

| Area | Kegunaan |
| --- | --- |
| Dashboard | Ringkasan periode tagihan dan kondisi operasional. Pilih periode untuk melihat data bulan lain yang tersedia. |
| Router dan layanan | Mengelola router, pelanggan PPPoE, profil, Hotspot, dan pool alamat IP. |
| Tagihan | Membuat serta memeriksa tagihan, status pembayaran, jatuh tempo, dan tindakan terkait. |
| Pembukuan | Melihat catatan pemasukan dan transaksi yang dicatat di BilMan. |
| GenieACS | Melihat informasi perangkat ONT/modem yang tersedia dari integrasi GenieACS. |
| Maps, tiket, inventaris | Mendukung pencatatan lokasi jaringan, pekerjaan layanan, dan aset. |
| Pengaturan | Menyimpan identitas usaha, jadwal billing, notifikasi, serta integrasi yang digunakan tenant. |

## Alur awal tenant

```mermaid
flowchart LR
  A[Masuk dan cek izin akun] --> B[Isi profil usaha dan zona waktu]
  B --> C[Hubungkan router]
  C --> D[Siapkan paket dan profil layanan]
  D --> E[Tambahkan pelanggan atau impor CSV]
  E --> F[Atur periode, notifikasi, dan jatuh tempo]
  F --> G[Periksa tagihan dan pembukuan]
```

Mulai dengan persiapan tenant, lalu ikuti panduan menghubungkan router sebelum membuat layanan yang terhubung ke MikroTik.

## Catatan penggunaan

- Pastikan periode yang dipilih benar sebelum melakukan tindakan massal pada tagihan.
- Beberapa halaman menampilkan cache terakhir saat router tidak tersedia. Periksa waktu sinkronisasi dan status router sebelum mengubah data jaringan.
- Tindakan pada router memerlukan router dapat dijangkau oleh BilMan dan akun pengguna mempunyai izin yang sesuai.
- Gunakan data contoh ketika mencoba impor CSV. Cadangkan data dan tinjau hasil pratinjau sebelum menjalankan perubahan massal.

## Contoh tampilan

**Cek Status** meminta username PPPoE/kode billing dan nomor WhatsApp terdaftar untuk verifikasi. Screenshot ini menampilkan formulir kosong, tanpa data pelanggan.

![Halaman publik Cek Status PPPoE](https://files.readme.io/5707edbedffca76394ba0fd671a5a4ae8d09d601d6563c09b222f1f6d0c7240b-cek-status-portal.jpg)

**Cara Bayar** menampilkan langkah pembayaran PPPoE dan pilihan panduan voucher Hotspot.

![Halaman publik Cara Bayar PPPoE](https://files.readme.io/1432b6e120123b6e503b3c3e4f2d1420db13c65de95a2e73504d4ed91414bdc9-cara-bayar-pppoe.jpg)
