---
title: Payment Gateway
deprecated: false
hidden: false
icon: fad fa-credit-card
metadata:
  title: Pengaturan Payment Gateway BilMan
  description: Menghubungkan provider pembayaran dan memeriksa callback pembayaran tenant.
  keywords:
    - payment gateway
    - iPaymu
    - Tripay
    - DOKU
    - PayHook
---

Menu **Pengaturan → Payment Gateway** menyimpan satu provider aktif tenant. Provider yang tampil di form antara lain iPaymu, Tripay, DOKU, dan PayHook. Ketersediaan dan field mengikuti versi aplikasi serta akun provider.

## Alur konfigurasi

1. Siapkan akun provider pembayaran tenant.
2. Buka **Pengaturan → Payment Gateway**, lalu pilih provider yang akan digunakan.
3. Pilih **Sandbox** saat menguji jika tersedia, lalu isi field kredensial di BilMan. Screenshot contoh menunjukkan DOKU Sandbox dengan Client ID dummy; Secret Key sengaja tidak diisi.

   ![Langkah 3: pengaturan DOKU Sandbox dengan ID contoh dan tanpa secret](https://raw.githubusercontent.com/radenfebri/Docs-Billing-Manager/v2.5.21/.github/docs-assets/steps/payment-gateway-config-example.jpg)

4. Salin callback URL dari BilMan dan atur callback serta whitelist di dashboard provider bila diminta.
5. Simpan pengaturan, lalu uji transaksi kecil pada Sandbox jika tersedia.
6. Periksa callback dan status tagihan sebelum mengaktifkan kredensial Production.

Jangan membagikan screenshot yang menampilkan key atau token.

```mermaid
flowchart TD
  A[Siapkan akun provider tenant] --> B[Buka Pengaturan Payment Gateway]
  B --> C[Pilih provider aktif]
  C --> D{Pilih mode jika tersedia}
  D --> E[Isi kredensial provider]
  E --> F[Salin callback URL dari BilMan]
  F --> G[Atur callback dan whitelist di provider bila diminta]
  G --> H[Simpan pengaturan]
  H --> I[Uji transaksi kecil pada sandbox jika tersedia]
  I --> J[Periksa callback dan status tagihan]
```

## Field provider

| Provider | Field umum di BilMan |
| --- | --- |
| iPaymu | Virtual Account (VA) dan API Key. |
| Tripay | Merchant Code, API Key, dan Private Key. |
| DOKU | Client ID dan Secret Key. |
| PayHook | Token Bearer yang dikelola BilMan dan opsi kode unik bila tersedia; PayHook tidak memakai pilihan mode sandbox/production pada form ini. |

Untuk iPaymu, Tripay, dan DOKU, pilih **Sandbox** saat menguji bila tersedia. Ganti ke **Production** hanya setelah kredensial dan alur callback sudah dikonfirmasi dengan provider. Salin callback URL yang tampil pada form; jangan menebak atau mengetik URL sendiri. Salin IP ke whitelist provider hanya bila provider memintanya.

## Rahasia dan verifikasi

- Simpan API Key, Private Key, Secret Key, dan token hanya di BilMan/provider yang berwenang.
- Setelah disimpan, lakukan uji pada transaksi tenant yang aman dan pastikan callback mengubah status tagihan dengan benar.
- Jangan membagikan tautan pembayaran atau token uji ke publik.
- Jika transaksi tertahan, periksa log provider dan BilMan sebelum membuat transaksi baru atau menandai tagihan lunas secara manual.

