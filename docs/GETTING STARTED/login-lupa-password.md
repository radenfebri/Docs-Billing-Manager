---
title: Masuk dan Keamanan Akun
deprecated: false
hidden: false
icon: fad fa-shield-halved
metadata:
  title: Masuk dan Keamanan Akun BilMan
  description: Cara masuk, memulihkan password, dan menggunakan login QR BilMan.
  keywords:
    - login BilMan
    - lupa password
    - login QR
    - sesi perangkat
---

## Masuk dengan password

Masukkan username atau email dan password akun tenant. Jika login ditolak, periksa ejaan, status akun, dan role yang diberikan administrator tenant. Jangan mengirim password atau kode verifikasi kepada orang lain.

## Lupa password

Gunakan tautan pemulihan password pada halaman masuk jika tersedia. Ikuti instruksi yang dikirim ke email terdaftar. Jika email tidak diterima, periksa folder spam dan pastikan email akun masih dapat diakses. Hubungi administrator tenant untuk bantuan akun; jangan meminta atau membagikan password lama.

## Login QR melalui aplikasi

Login QR hanya muncul jika fitur diaktifkan pada pengaturan sistem tenant, izin akun mengizinkannya, dan pengaturan pengguna tidak menonaktifkan fitur tersebut. Administrator dapat mengatur pilihan per pengguna. Pengguna memulai persetujuan dari menu Profil aplikasi BilMan yang sudah login, lalu memindai QR yang tampil di halaman website.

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
  W->>U: Selesaikan login atau minta 2FA jika diwajibkan
```

QR bersifat sementara dan hanya dapat dipakai sekali. Jika kedaluwarsa, website dapat membuat QR baru; tunggu QR baru tampil, lalu pindai ulang. Pastikan nama domain pada layar website benar dan jangan menyetujui QR yang tidak Anda minta. Login QR tidak menggantikan 2FA bila verifikasi dua langkah diwajibkan oleh akun.

## Sesi perangkat aplikasi

Jika izin akun tersedia, halaman pengguna dapat menampilkan sesi aplikasi yang masih aktif. Periksa nama perangkat dan waktu aktivitas. Cabut sesi yang tidak dikenal atau gunakan **Logout semua perangkat** bila perlu; perangkat yang dicabut harus login kembali.

### Tips keamanan

- Gunakan password unik dan aktifkan 2FA jika tersedia.
- Keluar dari akun pada perangkat bersama.
- Jangan menyetujui permintaan QR jika Anda tidak sedang login ke website.
- Jika perangkat hilang, minta administrator tenant mencabut sesinya dan meninjau akses pengguna.

