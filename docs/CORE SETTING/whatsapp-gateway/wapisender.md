---
title: Hubungkan Wapisender
deprecated: false
hidden: false
icon: fad fa-paper-plane
metadata:
  title: Hubungkan Wapisender dengan BilMan
  description: Mengonfigurasi API Key dan Device Key Wapisender tenant.
  keywords:
    - Wapisender
    - WhatsApp Gateway
    - API Key
    - Device Key
---

Gunakan panduan ini jika tenant memilih Wapisender. Pastikan akun dan device pengirim berada di bawah kendali tenant.

## Langkah koneksi

1. Siapkan API Key dan Device Key dari dashboard Wapisender tenant.
2. Di BilMan, buka **Pengaturan → WhatsApp Gateway** dan pilih **Wapisender**.
3. Periksa Base URL yang ditampilkan BilMan. Field ini hanya untuk dilihat; jangan mencoba menggantinya. Masukkan API Key dan Device Key pada field masing-masing.
4. Simpan lalu gunakan aksi uji koneksi/pesan jika tersedia.
5. Uji pengiriman ke nomor internal tenant sebelum mengirim notifikasi atau blast ke pelanggan.

![Form Wapisender di BilMan dengan API Key dan Device Key belum diisi](https://raw.githubusercontent.com/radenfebri/Docs-Billing-Manager/v2.5.21/.github/docs-assets/steps/whatsapp-wapisender-config.jpg)

```mermaid
flowchart LR
  A[Siapkan device di Wapisender] --> B[Salin API Key dan Device Key]
  B --> C[Pilih Wapisender di BilMan]
  C --> D[Periksa Base URL dan isi dua key]
  D --> E[Simpan pengaturan]
  E --> F[Uji kirim ke nomor tenant]
  F --> G{Berhasil?}
  G -->|Ya| H[Atur template dan notifikasi]
  G -->|Tidak| I[Periksa kredensial, device, kuota, dan log]
```

## Keamanan dan kendala

Jangan menaruh API Key atau Device Key di repository, tiket publik, atau screenshot. Jika terpapar, rotasi melalui provider. Jika koneksi gagal, periksa Base URL, kedua key, status device, format nomor, kuota, dan log pengiriman.

