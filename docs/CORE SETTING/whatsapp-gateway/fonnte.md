---
title: Hubungkan Fonnte
deprecated: false
hidden: false
icon: fad fa-message
metadata:
  title: Hubungkan Fonnte dengan BilMan
  description: Mengisi token Fonnte dan menguji pengiriman WhatsApp tenant.
  keywords:
    - Fonnte
    - WhatsApp Gateway
    - token
---

Gunakan panduan ini jika tenant memilih Fonnte sebagai provider WhatsApp. Susunan menu provider dapat berubah; ambil token dari dashboard resmi Fonnte tenant.

## Langkah koneksi

1. Pastikan tenant memiliki akun dan perangkat/pengirim WhatsApp yang aktif di Fonnte.
2. Salin token dari dashboard Fonnte. Jangan kirim token melalui screenshot atau chat umum.
3. Di BilMan, buka **Pengaturan → WhatsApp Gateway** dan pilih **Fonnte**.
4. Isi field token sesuai label. Endpoint Fonnte disiapkan BilMan.
5. Simpan lalu gunakan aksi uji koneksi/pesan jika tersedia.
6. Kirim uji ke nomor yang dikelola tenant. Pastikan pesan diterima dan catatan statusnya terbaca sebelum menyalakan pesan otomatis atau blast.

```mermaid
flowchart LR
  A[Siapkan device Fonnte] --> B[Salin token dari dashboard Fonnte]
  B --> C[Pilih Fonnte di BilMan]
  C --> D[Isi token]
  D --> E[Simpan dan uji pesan]
  E --> F{Terkirim?}
  F -->|Ya| G[Atur template dan jadwal]
  F -->|Tidak| H[Periksa token, device, nomor, dan log]
```

Jika form tenant menerima beberapa token, ikuti pemisah yang diterima form. Jangan menggabungkan token dari akun provider yang berbeda.

## Jika pengiriman gagal

Periksa token, status perangkat/provider, format nomor penerima, kuota provider, dan log pengiriman BilMan. Perbarui token hanya dari dashboard resmi. Token yang pernah terekspos harus diganti.

