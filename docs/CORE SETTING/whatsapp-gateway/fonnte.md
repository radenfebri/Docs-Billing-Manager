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

Gunakan panduan ini jika tenant memilih Fonnte sebagai penyedia WhatsApp. Susunan menu Fonnte dapat berubah; ambil token dari panel resmi akun tenant.

## Langkah koneksi

1. Pastikan tenant memiliki akun Fonnte dan nomor pengirim WhatsApp yang aktif.
2. Salin token dari dashboard Fonnte. Jangan kirim token melalui screenshot atau chat umum.
3. Di BilMan, buka **Pengaturan → WhatsApp Gateway** dan pilih **Fonnte**.
4. Isi kolom token sesuai label. Alamat layanan Fonnte sudah disiapkan BilMan.
5. Simpan lalu gunakan aksi uji koneksi/pesan jika tersedia.
6. Kirim uji ke nomor yang dikelola tenant. Pastikan pesan diterima dan catatan statusnya terbaca sebelum menyalakan pesan otomatis atau blast.

```mermaid
flowchart LR
  A[Siapkan perangkat Fonnte] --> B[Salin token dari panel Fonnte]
  B --> C[Pilih Fonnte di BilMan]
  C --> D[Isi token]
  D --> E[Simpan dan uji pesan]
  E --> F{Terkirim?}
  F -->|Ya| G[Atur template dan jadwal]
  F -->|Tidak| H[Periksa token, perangkat, nomor, dan catatan pengiriman]
```

Jika form tenant menerima beberapa token, ikuti format pemisah yang diterima form. Jangan mencampur token dari akun Fonnte yang berbeda.

## Jika pengiriman gagal

Periksa token, status layanan Fonnte, format nomor penerima, sisa kuota, dan catatan pengiriman BilMan. Perbarui token hanya dari panel resmi Fonnte. Ganti token yang pernah tersebar.

