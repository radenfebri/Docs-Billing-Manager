---
title: Aplikasi BilMan untuk Manager
deprecated: false
hidden: false
icon: fad fa-mobile-screen-button
metadata:
  title: Aplikasi BilMan untuk Manager
  description: >-
    Cara menggunakan aplikasi manager, menyegarkan data, dan memindai QR login
    website.
  keywords:
    - aplikasi manager
    - BilMan mobile
    - QR website
    - sesi perangkat
---
Aplikasi manager memberi akses ke fitur tenant yang diizinkan untuk akun, seperti ringkasan, tagihan, layanan, dan menu operasional. Menu yang tampil mengikuti peran pengguna dan ukuran layar.

## Masuk dan akses fitur

Gunakan akun manager tenant. Administrator yang memiliki izin dapat menonaktifkan login aplikasi untuk pengguna tertentu. Jika tidak bisa masuk, minta administrator memeriksa status akun, peran, izin login aplikasi, dan sesi perangkat.

## Memuat data terbaru

Pada daftar yang mendukungnya, tarik layar ke bawah untuk memuat ulang. Setelah mencatat pembayaran atau perubahan di web, buka kembali halaman atau lakukan tarik-untuk-refresh agar ringkasan ikut diperbarui.

## Scan Login QR Website

1. Pastikan manager sudah login di aplikasi.
2. Buka menu **Profil** lalu pilih **Scan Login QR Website**.
3. Izinkan kamera melalui dialog Android jika diminta. Izin kamera diperlukan untuk memindai QR.
4. Arahkan kamera ke QR pada halaman login website tenant.
5. Periksa domain/tujuan permintaan dan akun yang aktif, lalu setujui hanya jika Anda yang memulai login.

```mermaid
flowchart LR
  A[Manager login di aplikasi] --> B[Buka Profil dan Scan Login QR Website]
  B --> C[Izinkan kamera Android]
  C --> D[Pindai QR sementara di website]
  D --> E[Periksa tujuan dan akun]
  E --> F[Setujui login]
```

Jika QR telah kedaluwarsa, minta website menampilkan QR baru. Jika kamera tidak terbuka, periksa izin aplikasi pada Pengaturan Android. Jika sesi perangkat dicabut administrator, login ulang diperlukan.