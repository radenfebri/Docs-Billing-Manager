---
title: Masuk dan Keamanan Akun
deprecated: false
hidden: false
icon: fad fa-shield-halved
metadata:
  title: Masuk dan Keamanan Akun BilMan
  description: Cara masuk, memulihkan kata sandi, dan menggunakan login QR BilMan.
  keywords:
    - login BilMan
    - lupa password
    - login QR
    - sesi perangkat
---
---
title: Masuk dan Keamanan Akun
deprecated: false
hidden: false
icon: fad fa-shield-halved
metadata:
  title: Masuk dan Keamanan Akun BilMan
  description: Cara masuk, memulihkan kata sandi, dan menggunakan login QR BilMan.
  keywords:
    - login BilMan
    - lupa password
    - login QR
    - sesi perangkat
---

## Masuk dengan kata sandi

Masukkan username atau email dan kata sandi akun tenant. Jika tidak bisa masuk, periksa ejaan, status akun, dan peran yang diberikan administrator tenant. Jangan mengirim kata sandi atau kode verifikasi kepada orang lain.

## Lupa kata sandi

Gunakan tautan pemulihan kata sandi pada halaman masuk jika tersedia. Ikuti petunjuk yang dikirim ke email terdaftar. Jika email tidak diterima, periksa folder spam dan pastikan email akun masih dapat dibuka. Hubungi administrator tenant untuk bantuan; jangan meminta atau membagikan kata sandi lama.

## Login QR melalui aplikasi

Login QR hanya muncul jika fitur diaktifkan pada pengaturan sistem tenant, akun memiliki izin untuk memakainya, dan pengaturan pengguna tidak menonaktifkannya. Administrator dapat mengatur pilihan untuk setiap pengguna. Untuk masuk, buka menu Profil pada aplikasi BilMan yang sudah login, pilih **Scan Login QR Website**, lalu pindai QR yang tampil di halaman website.

```mermaid
sequenceDiagram
  participant W as Website tenant
  participant A as Aplikasi BilMan
  participant U as Pengguna
  W->>W: Tampilkan QR sekali pakai
  A->>U: Buka menu Scan Login QR Website
  U->>A: Pindai QR website
  A->>U: Tampilkan konfirmasi akun dan tujuan login
  U->>A: Setujui permintaan
  A->>W: Kirim persetujuan terverifikasi
  W->>U: Selesaikan login atau minta kode verifikasi dua langkah jika diwajibkan
```

QR hanya berlaku sebentar dan hanya dapat dipakai satu kali. Jika QR kedaluwarsa, tunggu sampai website menampilkan QR baru lalu pindai kembali. Pastikan alamat website tenant yang tampil di browser benar dan jangan menyetujui permintaan masuk yang tidak Anda mulai. Login QR tetap meminta kode verifikasi dua langkah (2FA) jika akun mewajibkannya.

## Sesi perangkat aplikasi

Jika izin akun tersedia, halaman pengguna dapat menampilkan sesi aplikasi yang masih aktif. Periksa nama perangkat dan waktu aktivitas. Cabut sesi yang tidak dikenal atau gunakan **Logout semua perangkat** bila perlu; perangkat yang dicabut harus login kembali.

### Tips keamanan

- Gunakan kata sandi unik dan aktifkan verifikasi dua langkah (2FA) jika tersedia.
- Keluar dari akun pada perangkat bersama.
- Jangan menyetujui permintaan QR jika Anda tidak sedang login ke website.
- Jika perangkat hilang, minta administrator tenant mencabut sesinya dan meninjau akses pengguna.

