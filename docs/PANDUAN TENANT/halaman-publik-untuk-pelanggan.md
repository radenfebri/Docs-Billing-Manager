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

## Menyiapkan tautan dan informasi publik

1. Pastikan domain tenant dan halaman yang dibagikan adalah domain resmi.
2. Periksa FAQ, kontak bantuan, metode pembayaran, dan instruksi Hotspot sebelum pelanggan diarahkan ke portal.
3. Jelaskan data verifikasi apa yang harus disiapkan. Jangan meminta password PPPoE pada kanal publik.
4. Cek Status hanya akan menemukan layanan jika data yang dimasukkan cocok dengan identitas pelanggan yang tersimpan.
5. Jika pembelian Hotspot publik dinonaktifkan, arahkan pelanggan ke admin tenant untuk pembelian manual.

Pelanggan sebaiknya menerima link pembayaran melalui kanal privat. Jika ada keraguan, cocokkan kode transaksi pada BilMan dan dashboard provider sebelum melakukan pembayaran ulang.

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

Langkah checkout pelanggan dijelaskan pada [Pembayaran Publik PPPoE dan Hotspot](/docs/pembayaran-publik-pppoe-hotspot). Untuk mengatur provider dan callback tenant, lihat [Payment Gateway](/docs/payment-gateway).

