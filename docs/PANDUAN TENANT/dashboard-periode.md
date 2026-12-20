---
title: Dashboard dan Periode
deprecated: false
hidden: false
icon: fad fa-chart-line
metadata:
  title: Dashboard dan Periode Tagihan BilMan
  description: Membaca ringkasan dashboard dan berpindah ke data tagihan per periode.
  keywords:
    - dashboard
    - periode tagihan
    - lunas
    - belum bayar
    - isolir
---

Dashboard merangkum informasi tenant untuk periode yang dipilih. Pilih **Periode Tagihan** untuk berpindah ke bulan lain yang tersedia. Daftar periode mengikuti data tagihan yang ada pada tenant.

## Membuka daftar tagihan dari kartu ringkasan

Kartu **Lunas**, **Belum Bayar**, dan **Isolir** dapat dibuka untuk menuju halaman tagihan dengan status terkait dan periode yang sedang dipilih. Di halaman tagihan, cek kembali filter periode dan status sebelum menjalankan aksi.

```mermaid
flowchart LR
  A[Pilih periode di Dashboard] --> B[Lihat jumlah Lunas, Belum Bayar, Isolir]
  B --> C[Pilih salah satu kartu]
  C --> D[Halaman Tagihan dengan filter]
  D --> E[Periksa transaksi sebelum bertindak]
```

## Hal yang perlu diketahui

- Angka ringkasan berubah mengikuti periode dan data yang berhasil dimuat.
- Jika pembayaran baru dicatat pada perangkat lain, muat ulang halaman (tarik ke bawah di aplikasi mobile) atau buka kembali dashboard agar ringkasan dimuat ulang.
- Jumlah **Isolir** adalah ringkasan status layanan/tagihan sesuai data tenant; periksa detail pelanggan sebelum mengubah isolir.

