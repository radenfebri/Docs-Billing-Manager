---
title: Hubungkan Wablas
deprecated: false
hidden: false
icon: fad fa-comments
metadata:
  title: Hubungkan Wablas dengan BilMan
  description: Mengonfigurasi URL server, Secret Key, dan Token Wablas tenant.
  keywords:
    - Wablas
    - WhatsApp Gateway
    - Secret Key
    - Token
---

Gunakan panduan ini jika tenant memilih Wablas. Kredensial harus diambil dari akun Wablas tenant yang berwenang.

## Langkah koneksi

1. Siapkan Base URL/server Wablas sesuai akun tenant, Secret Key, dan Token.
2. Di BilMan, buka **Pengaturan → WhatsApp Gateway** dan pilih **Wablas**.
3. Masukkan Base URL, Secret Key, dan Token pada field masing-masing. Gunakan URL HTTPS resmi yang diberikan provider.
4. Simpan lalu gunakan aksi uji koneksi/pesan jika tersedia.
5. Uji ke nomor internal tenant. Pastikan perangkat/provider terhubung dan log BilMan menunjukkan hasil yang sesuai.

```mermaid
flowchart LR
  A[Siapkan akun dan device Wablas] --> B[Salin URL server dan kredensial]
  B --> C[Pilih Wablas di BilMan]
  C --> D[Isi Base URL, Secret Key, Token]
  D --> E[Simpan dan uji pesan]
  E --> F{Terkirim?}
  F -->|Ya| G[Atur template dan penerima]
  F -->|Tidak| H[Periksa log provider dan BilMan]
```

## Keamanan dan kendala

Jangan gunakan URL atau kredensial tenant lain. Hindari menaruh Secret Key/Token pada screenshot. Jika kredensial terekspos, rotasi dari dashboard Wablas dan perbarui BilMan. Jika pesan tidak terkirim, periksa URL server, koneksi perangkat, format nomor, kuota, dan log provider.

