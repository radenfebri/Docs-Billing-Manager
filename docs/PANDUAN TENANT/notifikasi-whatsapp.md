---
title: Notifikasi dan Blast WhatsApp
deprecated: false
hidden: false
icon: fad fa-bullhorn
metadata:
  title: Notifikasi dan Blast WhatsApp BilMan
  description: Menguji notifikasi tenant dan mengirim pesan WhatsApp secara terkontrol.
  keywords:
    - notifikasi WhatsApp
    - blast WhatsApp
    - template WhatsApp
---

Fitur WhatsApp tenant menggunakan provider yang dipilih pada **Pengaturan → WhatsApp Gateway**. Pastikan provider aktif sebelum mengubah template, jadwal, atau mengirim pesan ke pelanggan.

## Menyiapkan template

Buka **Pengaturan → Template WhatsApp**, pilih template yang sesuai, lalu periksa isi, placeholder, dan nomor tujuan sebelum menyimpan. Gunakan contoh/pratinjau bila tersedia. Placeholder yang tidak dikenali dapat menghasilkan pesan dengan data kosong; uji ke nomor internal tenant terlebih dahulu.

```mermaid
flowchart TD
  A[Pastikan provider WhatsApp aktif] --> B[Pilih template]
  B --> C[Periksa isi dan placeholder]
  C --> D[Uji ke nomor internal tenant]
  D --> E{Pesan dan data sesuai?}
  E -->|Ya| F[Atur jadwal atau penerima]
  E -->|Tidak| G[Perbaiki template/provider lalu uji ulang]
  F --> H[Tinjau log pengiriman]
  A --> I[Untuk Blast: periksa isi dan daftar penerima]
  I --> D
```

## Notifikasi otomatis

Periksa template pesan, penerima, jadwal, dan nomor WhatsApp pelanggan. Jadwal pengingat serta aturan jatuh tempo ditentukan pada pengaturan billing. Kegagalan provider, nomor yang tidak valid, atau pengaturan penerima dapat membuat pesan tidak terkirim meski jadwal sudah lewat.

## Mengirim Blast WhatsApp

1. Buka **Blast WhatsApp**.
2. Masukkan daftar nomor penerima sesuai format yang diminta halaman.
3. Tulis pesan yang sesuai dengan pelanggan dan tujuan pengiriman.
4. Periksa kembali seluruh nomor dan isi pesan.
5. Uji dengan nomor internal terlebih dahulu, lalu kirim hanya kepada penerima yang memang boleh menerima pesan tenant.
6. Tinjau hasil pengiriman/log bila tersedia.

Jangan menempelkan token provider, password, atau data pelanggan yang tidak diperlukan ke dalam pesan. Hindari pengiriman berulang untuk pesan yang sama dan ikuti batas serta kebijakan provider WhatsApp tenant.

