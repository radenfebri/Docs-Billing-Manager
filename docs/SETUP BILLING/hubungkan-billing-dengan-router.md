---
title: Hubungkan BilMan dengan Router
deprecated: false
hidden: false
icon: fad fa-router
metadata:
  title: Hubungkan BilMan dengan Router
  description: Checklist tenant untuk menghubungkan router MikroTik ke BilMan dengan aman.
  keywords:
    - MikroTik
    - router
    - API
    - koneksi router BilMan
---

Hubungkan router sebelum mengelola layanan PPPoE atau Hotspot yang perlu mengubah konfigurasi MikroTik. Nama field dapat berbeda sedikit antarversi; ikuti label yang tampil pada halaman **Router**.

## Persiapan router

1. Pastikan router aktif dan memiliki rute jaringan yang dapat dijangkau oleh server BilMan.
2. Aktifkan layanan API yang memang akan digunakan dan tentukan portnya. BilMan tidak dapat menjangkau router yang hanya dapat diakses dari jaringan lokal tenant tanpa VPN/rute yang sesuai.
3. Buat akun khusus untuk BilMan. Berikan izin minimum yang diperlukan untuk operasi tenant.
4. Batasi akses API pada firewall/router hanya dari alamat sumber BilMan atau jaringan privat yang digunakan. Jangan membuka API ke seluruh internet.
5. Siapkan host/IP, port, username, dan password.

> Jangan menaruh password router, token, atau kunci API di screenshot, tiket publik, atau repository dokumentasi.

## Tambahkan di BilMan

1. Buka **Router** lalu pilih tambah router.
2. Isi identitas router, host/IP, port API, username, dan password.
3. Simpan lalu gunakan aksi **Test Koneksi** atau sinkronisasi yang tersedia pada halaman tersebut.
4. Pastikan status berhasil sebelum membuat atau mengubah profil layanan.
5. Jika tenant memiliki lebih dari satu router, beri nama yang mudah dibedakan dan tetapkan router yang benar saat membuat pelanggan.

```mermaid
flowchart LR
  A[Server BilMan] -->|Jaringan dan port yang diizinkan| B[Firewall router]
  B --> C[Layanan API MikroTik]
  C --> D[Akun khusus BilMan]
  D --> E[Uji koneksi di halaman Router]
  E -->|Berhasil| F[Kelola profil dan layanan]
```

## Jika koneksi gagal

Periksa host/IP, port, username, password, waktu server/router, firewall, VPN, dan apakah API aktif. Pastikan alamat sumber server BilMan memang diizinkan. Jika router tersambung tetapi data terlihat lama, periksa waktu sinkronisasi/cache dan jalankan sinkronisasi ulang saat router dapat dijangkau.

Saat router offline, sejumlah halaman masih dapat menampilkan data cache terakhir. Hindari menganggap data cache sebagai status real-time, dan tunda aksi yang mengubah konfigurasi router sampai koneksi pulih.

