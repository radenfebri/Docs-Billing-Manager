---
title: Router dan Wilayah
deprecated: false
hidden: false
icon: fad fa-router
metadata:
  title: Manajemen Router dan Wilayah BilMan
  description: >-
    Menambah router, menjalankan sinkronisasi, dan mengelompokkan pelanggan
    berdasarkan wilayah.
  keywords:
    - router
    - sinkronisasi
    - wilayah
    - pelanggan
---
---
title: Router dan Wilayah
deprecated: false
hidden: false
icon: fad fa-router
metadata:
  title: Manajemen Router dan Wilayah BilMan
  description: Menambah router, menjalankan sinkronisasi, dan mengelompokkan pelanggan berdasarkan wilayah.
  keywords:
    - router
    - sinkronisasi
    - wilayah
    - pelanggan
---

Menu **Router** menyimpan koneksi perangkat jaringan tenant. Menu **Wilayah** mengelompokkan pelanggan untuk pencarian dan operasional. Tindakan yang dapat dilakukan pengguna mengikuti izin perannya.

## Menambah atau mengubah router

1. Buka **Router** dan pilih tambah atau edit.
2. Isi nama router, alamat IP atau nama host, port, nama pengguna, dan kata sandi khusus.
3. Simpan lalu jalankan **Sync/Test Koneksi** yang tersedia.
4. Pastikan status koneksi dan waktu sinkronisasi sudah sesuai sebelum menjalankan perubahan layanan.

Jangan mengubah alamat atau port sebelum memastikan jalur jaringan dan firewall sudah disesuaikan. Untuk petunjuk koneksi, lihat [panduan koneksi router](/docs/hubungkan-billing-dengan-router).

## Membuat wilayah

1. Buka **Wilayah** dan tambahkan nama wilayah sesuai struktur operasional tenant.
2. Isi keterangan/alamat jika tersedia.
3. Pilih wilayah pada data layanan PPPoE yang relevan.
4. Gunakan filter wilayah pada halaman tagihan atau daftar layanan untuk meninjau hasil.

Sebelum menghapus wilayah, pindahkan atau periksa layanan yang masih terhubung dengannya. Hindari membuat nama wilayah ganda dengan ejaan yang berbeda.

```mermaid
flowchart LR
  A[Tambahkan router] --> B[Uji koneksi]
  B --> C[Sinkronkan profil]
  C --> D[Buat wilayah tenant]
  D --> E[Hubungkan pelanggan ke wilayah]
  E --> F[Gunakan filter laporan dan tagihan]
```

