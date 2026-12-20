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

Gunakan panduan ini jika tenant memilih Wapisender. Pastikan akun dan perangkat pengirim berada di bawah kendali tenant.

## Langkah koneksi

1. Siapkan API Key dan Device Key dari panel Wapisender tenant. Keduanya adalah kunci akses rahasia.
2. Di BilMan, buka **Pengaturan → WhatsApp Gateway** dan pilih **Wapisender**.
3. Periksa Base URL yang ditampilkan BilMan. Alamat ini sudah ditentukan oleh pengaturan BilMan; jangan ubah atau menyalinnya ke dokumentasi. Masukkan API Key dan Device Key pada kolom masing-masing.
4. Simpan lalu gunakan aksi uji koneksi/pesan jika tersedia.
5. Uji pengiriman ke nomor internal tenant sebelum mengirim notifikasi atau blast ke pelanggan.

```mermaid
flowchart LR
  A[Siapkan perangkat di Wapisender] --> B[Salin API Key dan Device Key]
  B --> C[Pilih Wapisender di BilMan]
  C --> D[Periksa alamat yang disiapkan BilMan dan isi dua kunci]
  D --> E[Simpan pengaturan]
  E --> F[Uji kirim ke nomor tenant]
  F --> G{Berhasil?}
  G -->|Ya| H[Atur template dan notifikasi]
  G -->|Tidak| I[Periksa kunci akses, perangkat, kuota, dan catatan pengiriman]
```

## Keamanan dan kendala

Jangan menaruh API Key atau Device Key di repositori, tiket publik, atau screenshot. Jika tersebar, buat kunci pengganti melalui Wapisender. Jika koneksi gagal, periksa Base URL di panel tenant, kedua kunci, status perangkat, format nomor, kuota, dan catatan pengiriman.

