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

Hubungkan router sebelum mengelola layanan PPPoE atau Hotspot yang perlu mengubah konfigurasi MikroTik. API adalah jalur komunikasi yang dipakai BilMan untuk membaca atau mengubah pengaturan router. Nama kolom dapat sedikit berbeda antarversi; ikuti label pada halaman **Router**.

## Persiapan router

1. Pastikan router aktif dan jaringan router dapat dijangkau dari server tenant BilMan.
2. Aktifkan layanan API yang memang akan digunakan dan tentukan portnya. BilMan tidak dapat menjangkau router yang hanya dapat diakses dari jaringan lokal tenant tanpa VPN/rute yang sesuai.
3. Buat akun khusus untuk BilMan. Berikan izin minimum yang diperlukan untuk operasi tenant.
4. Batasi akses API di firewall/router hanya untuk koneksi dari server tenant atau jaringan privat yang digunakan. Jangan membuka API ke seluruh internet.
5. Siapkan alamat IP atau nama host (nama perangkat pada jaringan), port, nama pengguna, dan kata sandi khusus untuk BilMan.

> Jangan menaruh kata sandi router, token, atau kunci API di screenshot, tiket publik, atau repositori dokumentasi.

## Tambahkan di BilMan

1. Buka **Router** lalu pilih tambah router.
2. Isi nama router, alamat IP atau nama host, port API, nama pengguna, dan kata sandi.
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

Periksa alamat IP atau nama host, port, nama pengguna, kata sandi, waktu server/router, firewall, VPN, dan status API. Pastikan koneksi dari server tenant diizinkan. Jika data terlihat lama meskipun router tersambung, lihat waktu sinkronisasi dan minta BilMan mengambil data terbaru setelah koneksi pulih.

Saat router terputus, sejumlah halaman masih dapat menampilkan salinan data terakhir yang tersimpan sementara (cache). Data itu belum tentu menunjukkan keadaan router saat ini. Tunda tindakan yang mengubah router sampai koneksi pulih.

