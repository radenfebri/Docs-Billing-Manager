---
title: Pengguna, Izin, dan Sesi Perangkat
deprecated: false
hidden: false
icon: fad fa-user-shield
metadata:
  title: Pengguna, Role, Izin, dan Keamanan Akun BilMan
  description: Mengatur akun tenant, hak akses, QR login, login aplikasi, dan sesi perangkat.
  keywords:
    - manajemen pengguna
    - role dan permission
    - sesi perangkat
    - login mobile
    - QR login
    - keamanan akun
---

BilMan membedakan **pengguna**, **role**, dan **permission**. Pengguna adalah akun yang masuk. Role mengelompokkan hak akses. Permission menentukan tindakan tertentu, seperti membuka menu, mengubah konfigurasi, atau mencabut sesi.

```mermaid
flowchart LR
  A[Pengguna] --> B[Memiliki satu role]
  B --> C[Role menyimpan permission]
  C --> D[Menu dan aksi tersedia sesuai izin]
  D --> E[Batas router pengguna tetap berlaku]
```

## Merancang role dan permission

Mulai dengan role sesuai tanggung jawab nyata. Berikan akses minimum yang cukup untuk pekerjaan, lalu uji dengan akun role tersebut. Izin seperti **View**, **Create**, **Update**, **Delete**, **Manage**, dan **Use** dapat mengontrol tindakan yang berbeda.

| Role bawaan | Makna dan kebijakan awal |
| --- | --- |
| Superadmin | Role sistem tertinggi; role dengan `all_permissions` dapat mengakses semua permission. Lindungi penugasannya dan batasi jumlah akun. |
| Admin | Seeder BilMan memberi permission `auth_qr_login.use`, `auth_qr_login.manage`, `users.sessions.manage`, dan `users.mobile_login.manage`. Permission lain mengikuti konfigurasi role tenant. |
| Operator | Seeder BilMan memberi `auth_qr_login.use` untuk menyetujui login QR jika kebijakan sistem dan akun mengizinkan. Izin pengelolaan pengguna, login mobile, atau sesi tidak ikut diberikan oleh seeder QR ini. |
| Role khusus tenant | Dapat dibuat sesuai pekerjaan. Jangan menyalin semua permission admin tanpa peninjauan. |

Permission setiap tenant dapat berbeda setelah administrator menyesuaikan role. Tabel di atas menjelaskan default relevan, bukan jaminan bahwa seluruh instalasi memiliki konfigurasi sama. Periksa **Manajemen User → Role & Permissions** sebelum memberi akses.

### Memperbarui role dengan aman

1. Catat pekerjaan yang harus dilakukan oleh role tersebut.
2. Buka halaman **Role & Permissions** dengan akun yang berizin.
3. Ubah deskripsi dan pilih permission yang diperlukan.
4. Simpan, lalu masuk menggunakan akun uji yang memakai role tersebut.
5. Periksa menu dan uji satu tindakan yang memang dibutuhkan.
6. Jika menghapus role, pindahkan seluruh pengguna ke role yang tepat terlebih dahulu dan pastikan role bukan role sistem yang dilindungi.

Role yang dinonaktifkan atau tidak memiliki permission yang diperlukan dapat membuat pengguna tidak dapat mengakses menu walaupun akunnya masih aktif.

## Membuat dan mengubah pengguna

Di **Manajemen User → Data Users**, admin dengan permission yang sesuai dapat menambah atau mengubah nama pengguna, nama lengkap, email, nomor WhatsApp, role, status aktif, verifikasi email, kebijakan QR, login aplikasi, dan router yang boleh diakses.

Saat mengubah akun:

- pastikan email dan username tidak dipakai akun lain;
- nonaktifkan akun yang tidak lagi digunakan;
- batasi daftar router untuk role operasional yang hanya menangani sebagian jaringan;
- berikan password awal melalui kanal yang aman dan minta pengguna menggantinya;
- perubahan email dapat meminta verifikasi email kembali;
- perubahan login aplikasi dapat mencabut token aplikasi yang tersimpan sehingga aplikasi perlu login ulang.

Jangan memakai satu akun bersama untuk beberapa petugas. Akun terpisah membuat log aktor dan tindakan lebih mudah ditelusuri.

## Login aplikasi mobile

**Login Aplikasi Mobile** adalah izin masuk manager melalui aplikasi BilMan. Pengaturan ini terpisah dari QR login website.

| Kondisi | Hasil |
| --- | --- |
| Login aplikasi aktif pada akun | Pengguna dapat meminta login aplikasi jika akun aktif dan autentikasi berhasil. |
| Login aplikasi nonaktif pada akun | Pengguna tidak dapat menggunakan login manager di aplikasi. Token aplikasi yang sudah ada dicabut ketika pengaturan berubah melalui alur BilMan. |
| Permission `users.mobile_login.manage` tidak dimiliki pengelola | Pengelola tidak dapat mengubah sakelar login aplikasi untuk pengguna lain atau dirinya melalui profil. |

Di profil akun, pengguna dengan permission tersebut dapat mengatur login aplikasinya sendiri. Admin dengan permission tersebut juga dapat mengubah pengaturan dari form edit pengguna. Jangan matikan akses perangkat sebelum memastikan pengguna punya cara alternatif untuk bekerja atau meminta admin mengaktifkannya kembali.

## Login QR dari aplikasi ke website

QR login merupakan metode untuk menyetujui login website menggunakan aplikasi manager yang sudah masuk. Ada tiga lapis yang harus mengizinkan: **pengaturan global**, **pengaturan pengguna**, dan **permission penggunaan QR**.

| Pengaturan | Siapa yang dapat mengubahnya | Pengaruh |
| --- | --- | --- |
| QR Login global | Admin dengan `auth_qr_login.manage` | Sakelar utama untuk tenant. Jika global nonaktif, override akun tidak dapat mengaktifkan fitur. |
| QR Login per pengguna | Admin dengan `auth_qr_login.manage`; pengguna mengatur diri sendiri jika punya permission itu | Bisa mengikuti sistem, aktif, atau nonaktif. Mode mengikuti sistem memakai nilai global. |
| Menyetujui QR | Pengguna dengan `auth_qr_login.use` | Mengizinkan aplikasi manager menyetujui QR website. Role operator bawaan mendapat permission ini; role lain mengikuti konfigurasi permission tenant. |

Alur login yang aman:

1. Pengguna memilih **Login QR** pada halaman login website.
2. Website menampilkan QR sementara.
3. Manager yang sudah login membuka **Profil → Scan Login QR Website** di aplikasi.
4. Pastikan domain/tujuan yang ditampilkan benar dan login memang diminta oleh pengguna tersebut.
5. Setujui hanya permintaan yang dikenal. QR yang kedaluwarsa perlu diperbarui dari halaman website.
6. Jika akun memakai 2FA, proses tetap mengikuti aturan verifikasi 2FA yang dikonfigurasi.

Jangan mengirim QR login ke orang lain. QR tersebut merupakan permintaan autentikasi sementara, bukan sekadar kode tautan biasa.

## Sesi perangkat dan “perangkat tepercaya”

Halaman **Sesi Perangkat** menampilkan token login aplikasi yang masih tersimpan, informasi perangkat, waktu dibuat, aktivitas terakhir, dan waktu berakhir bila tersedia. Ini adalah daftar sesi aplikasi yang dapat dicabut; daftar ini bukan whitelist perangkat yang dipercaya untuk melewati password atau 2FA.

Pengelolaan memerlukan permission `users.sessions.manage`. Admin bawaan mendapat permission itu melalui seeder BilMan; Superadmin dengan seluruh permission juga dapat menggunakannya. Role lain perlu diberi permission secara sengaja.

1. Buka data pengguna lalu **Sesi Perangkat**.
2. Cocokkan perangkat dan waktu aktivitas dengan pengguna.
3. Tekan **Cabut** untuk satu sesi yang tidak dikenal.
4. Gunakan **Logout semua perangkat** hanya jika semua sesi aplikasi pengguna perlu diputus.
5. Minta pengguna membuat sesi baru dengan login ulang pada perangkatnya.

Pencabutan sesi tidak menghapus akun pengguna dan tidak mengubah pembayaran atau tagihan.

## Audit dan penanganan akun mencurigakan

Jika ada login dari perangkat yang tidak dikenal:

1. Cabut sesi yang mencurigakan.
2. Ubah password akun dan aktifkan 2FA jika tersedia.
3. Tinjau status akun, role, permission, router yang dapat diakses, serta perubahan terbaru di **Logs**.
4. Nonaktifkan akun sementara bila kepemilikan belum dapat diverifikasi.
5. Periksa log login dan tindakan bisnis untuk menentukan tindakan lanjutan.

Jangan menempelkan password, token API, secret gateway, QR autentikasi, atau data sesi ke tiket publik atau dokumentasi.

