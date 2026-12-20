---
title: Pengguna, Izin, dan Sesi Perangkat
deprecated: false
hidden: false
icon: fad fa-user-shield
metadata:
  title: Pengguna, Izin, dan Sesi Perangkat BilMan
  description: Mengatur akses pengguna tenant, login aplikasi, QR, dan sesi perangkat.
  keywords:
    - manajemen pengguna
    - role
    - permission
    - sesi perangkat
    - login mobile
---

Role menentukan izin yang dapat digunakan pengguna. Berikan izin seperlunya agar menu dan tindakan sesuai dengan tanggung jawab masing-masing. Fitur tertentu, seperti pengelolaan role, login aplikasi, QR, dan pencabutan sesi, hanya tersedia untuk akun dengan izin terkait.

## Mengatur pengguna

Di menu **Manajemen User**, administrator dengan izin yang sesuai dapat menambahkan/mengubah akun, memilih role, mengatur status aktif, dan mengatur akses router jika opsi tersedia. Setelah perubahan disimpan, minta pengguna masuk kembali jika perubahan akses belum terlihat.

## Login QR dan login aplikasi

- **Login QR melalui aplikasi**: administrator dapat memilih mengikuti pengaturan sistem, mengaktifkan, atau menonaktifkan per pengguna. Login tetap bergantung pada pengaturan global dan izin role.
- **Login Aplikasi Mobile**: dapat diatur untuk mengizinkan atau menolak login aplikasi pada pengguna tertentu, sesuai izin pengelola user. Jika dinonaktifkan, pengguna tersebut tidak dapat menggunakan login aplikasi meskipun fitur tenant global aktif.
- Gunakan kebijakan tenant dan role yang konsisten. Jangan memberi akses device management kepada role yang tidak bertugas menjaga keamanan akun.

## Melihat dan mencabut sesi

1. Buka detail pengguna yang ingin diperiksa.
2. Buka **Sesi Perangkat** jika menu tersedia.
3. Periksa nama perangkat, status, waktu dibuat, aktivitas terakhir, dan masa berlaku.
4. Cabut sesi yang tidak dikenal. Gunakan **Logout semua perangkat** hanya setelah memahami bahwa semua aplikasi pada pengguna tersebut akan diminta login kembali.

```mermaid
flowchart TD
  A[Atur role dan akses user] --> B{Login aplikasi diizinkan?}
  B -->|Tidak| C[User tidak dapat login dari aplikasi]
  B -->|Ya| D[User dapat login sesuai izin]
  D --> E[Tinjau daftar sesi perangkat]
  E --> F{Ada perangkat tidak dikenal?}
  F -->|Ya| G[Cabut sesi dan tinjau keamanan akun]
  F -->|Tidak| H[Biarkan sesi yang dikenal]
```

## Praktik aman

- Nonaktifkan akun saat akses tidak lagi diperlukan.
- Tinjau daftar sesi setelah perangkat hilang atau digunakan bersama.
- Terapkan 2FA jika tersedia untuk role dengan akses penting.
- Jangan menyalin token sesi atau kredensial ke dokumen tenant.

