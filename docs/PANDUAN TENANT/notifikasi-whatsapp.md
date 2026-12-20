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

Fitur WhatsApp tenant memakai penyedia yang dipilih pada **Pengaturan → WhatsApp Gateway**. Pastikan layanan penyedia aktif sebelum mengubah contoh pesan, jadwal, atau mengirim pesan ke pelanggan.

## Menyiapkan template

Buka **Pengaturan → Template WhatsApp**, pilih template yang sesuai, lalu periksa isi, placeholder, dan nomor tujuan sebelum menyimpan. Gunakan contoh/pratinjau bila tersedia. Placeholder yang tidak dikenali dapat menghasilkan pesan dengan data kosong; uji ke nomor internal tenant terlebih dahulu.

```mermaid
flowchart TD
  A[Pastikan penyedia WhatsApp aktif] --> B[Pilih contoh pesan]
  B --> C[Periksa isi dan placeholder]
  C --> D[Uji ke nomor internal tenant]
  D --> E{Pesan dan data sesuai?}
  E -->|Ya| F[Atur jadwal atau penerima]
  E -->|Tidak| G[Perbaiki isi pesan atau pengaturan penyedia lalu uji ulang]
  F --> H[Tinjau log pengiriman]
  A --> I[Untuk Blast: periksa isi dan daftar penerima]
  I --> D
```

## Notifikasi otomatis

Periksa isi pesan, penerima, jadwal, dan nomor WhatsApp pelanggan. Jadwal pengingat serta aturan jatuh tempo diatur pada pengaturan tagihan. Gangguan penyedia, nomor yang salah, atau penerima yang belum diatur dapat membuat pesan tidak terkirim meski waktu kirim sudah lewat.

## Mengirim Blast WhatsApp

1. Buka **Blast WhatsApp**.
2. Masukkan daftar nomor penerima sesuai format yang diminta halaman.
3. Tulis pesan yang sesuai dengan pelanggan dan tujuan pengiriman.
4. Periksa kembali seluruh nomor dan isi pesan.
5. Uji dengan nomor internal terlebih dahulu, lalu kirim hanya kepada penerima yang memang boleh menerima pesan tenant.
6. Tinjau hasil pengiriman/log bila tersedia.

Jangan menempelkan token penyedia, kata sandi, atau data pelanggan yang tidak diperlukan ke dalam pesan. Hindari mengirim pesan yang sama berulang kali dan ikuti batas pengiriman penyedia WhatsApp tenant.

