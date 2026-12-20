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

1. Siapkan alamat server Wablas yang diberikan untuk akun tenant, Secret Key, dan Token. Alamat ini berasal dari penyedia Wablas, bukan alamat website tenant.
2. Di BilMan, buka **Pengaturan → WhatsApp Gateway** dan pilih **Wablas**.
3. Masukkan Base URL, Secret Key, dan Token pada kolom masing-masing. Gunakan alamat HTTPS resmi dari Wablas. Jangan menyalin alamat server Wablas milik akun lain.
4. Simpan lalu gunakan aksi uji koneksi/pesan jika tersedia.
5. Uji ke nomor internal tenant. Pastikan perangkat Wablas terhubung dan catatan pengiriman BilMan menunjukkan hasil yang sesuai.

```mermaid
flowchart LR
  A[Siapkan akun dan perangkat Wablas] --> B[Catat alamat server dan kunci akses]
  B --> C[Pilih Wablas di BilMan]
  C --> D[Isi Base URL, Secret Key, Token]
  D --> E[Simpan dan uji pesan]
  E --> F{Terkirim?}
  F -->|Ya| G[Atur template dan penerima]
  F -->|Tidak| H[Periksa catatan Wablas dan BilMan]
```

## Keamanan dan kendala

Jangan gunakan alamat server atau kunci akses milik tenant lain. Hindari menaruh Secret Key/Token pada screenshot. Jika kunci akses tersebar, buat kunci baru dari panel Wablas lalu perbarui pengaturan BilMan. Jika pesan tidak terkirim, periksa alamat server Wablas, koneksi perangkat, format nomor, kuota, dan catatan pengiriman dari penyedia.

