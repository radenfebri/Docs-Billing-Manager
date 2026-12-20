---
title: Halaman Publik untuk Pelanggan
deprecated: false
hidden: false
icon: fad fa-globe
metadata:
  title: Halaman Publik BilMan untuk Pelanggan
  description: Ringkasan halaman publik tenant untuk cek status, Hotspot, pembayaran, speedtest, dan bantuan.
  keywords:
    - cek status
    - portal pelanggan
    - Hotspot
    - cara bayar
    - bantuan
---

Tenant dapat menyediakan halaman publik di domain BilMan untuk pelanggan. Halaman yang terlihat mengikuti fitur dan konfigurasi tenant.

| Halaman | Untuk pelanggan |
| --- | --- |
| Beranda | Informasi umum tenant dan tautan layanan. |
| Cek Status | Memeriksa status layanan/tagihan dengan data identifikasi yang diminta halaman. |
| Hotspot | Melihat atau membeli voucher jika pembelian publik tenant diaktifkan. |
| Speedtest | Membuka alat uji kecepatan yang disediakan tenant. |
| Cara Bayar | Melihat informasi metode pembayaran tenant. |
| Bantuan | Membaca FAQ atau cara meminta bantuan tenant. |

## Contoh tampilan

**Cek Status** meminta username PPPoE/kode billing dan nomor WhatsApp terdaftar untuk verifikasi. Screenshot ini menampilkan formulir kosong, tanpa data pelanggan.

![Halaman publik Cek Status PPPoE](https://raw.githubusercontent.com/radenfebri/Docs-Billing-Manager/v2.5.21/.github/docs-assets/cek-status-portal.jpg)

**Cara Bayar** menampilkan langkah pembayaran PPPoE dan pilihan panduan voucher Hotspot.

![Halaman publik Cara Bayar PPPoE](https://raw.githubusercontent.com/radenfebri/Docs-Billing-Manager/v2.5.21/.github/docs-assets/cara-bayar-pppoe.jpg)

```mermaid
flowchart LR
  A[Pelanggan membuka domain tenant] --> B{Pilih kebutuhan}
  B --> C[Cek status layanan/tagihan]
  B --> D[Lihat cara bayar]
  B --> E[Lihat bantuan]
  B --> F[Pilih Hotspot jika pembelian aktif]
  F --> G[Pilih paket dan ikuti pembayaran]
  G --> H[Periksa status transaksi dan voucher]
```

Pastikan tautan yang dibagikan memakai domain resmi tenant. Jangan meminta pelanggan mengirim password melalui halaman bantuan. Jika status pembayaran belum berubah, minta kode tagihan atau transaksi melalui kanal privat tenant; jangan minta data pelanggan lain.

