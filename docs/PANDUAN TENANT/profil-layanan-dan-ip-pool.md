---
title: Profil Layanan dan IP Pool
deprecated: false
hidden: false
icon: fad fa-layer-group
metadata:
  title: Profil PPPoE, Hotspot, dan IP Pool BilMan
  description: Menyiapkan profil router dan IP Pool sebelum mengaitkannya dengan pelanggan.
  keywords:
    - profil PPPoE
    - profil Hotspot
    - IP Pool
    - router
---

Profil layanan dan IP Pool menjadi pilihan saat membuat layanan pada router. Pastikan data di BilMan cocok dengan konfigurasi router tujuan.

## Profil PPPoE

1. Pilih router yang benar.
2. Buka **Services → PPPoE Profile**.
3. Sinkronkan profil router jika daftar belum terbaru.
4. Tambah atau edit profil sesuai opsi yang tersedia, lalu periksa daftar kembali.
5. Pilih profil tersebut pada layanan PPPoE yang sesuai.

## Profil Hotspot

1. Buka menu **Hotspot Profile** dan pilih router.
2. Sinkronkan profil yang tersedia di router atau buat profil sesuai kebijakan tenant.
3. Periksa batas waktu, kuota, dan parameter lain pada router sebelum membuat voucher.
4. Gunakan profil yang sama saat membuat atau mengimpor voucher.

## IP Pool

Pada menu **IP Pool**, buat atau sinkronkan pool pada router yang benar. Periksa nama, rentang IP, router, dan apakah rentang tersebut sudah dipakai sebelum menyimpan.

```mermaid
flowchart TD
  A[Pilih router] --> B[Sinkronkan data router]
  B --> C{Data yang perlu disiapkan?}
  C -->|PPPoE| D[Kelola profil PPPoE]
  C -->|Hotspot| E[Kelola profil Hotspot]
  C -->|Alamat IP| F[Kelola IP Pool]
  D --> G[Hubungkan ke layanan]
  E --> H[Hubungkan ke voucher]
  F --> I[Pilih pool sesuai desain jaringan]
```

Jangan menghapus profil atau pool yang masih digunakan sebelum memeriksa layanan terkait. Perubahan router memerlukan koneksi yang sehat.

