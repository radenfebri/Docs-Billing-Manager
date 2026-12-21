---
title: Pengguna, Izin, dan Sesi Perangkat
deprecated: false
hidden: false
icon: fad fa-user-shield
metadata:
  title: Pengguna, Role, Izin, dan Keamanan Akun BilMan
  description: >-
    Mengatur akun tenant, hak akses, QR login, login aplikasi, dan sesi
    perangkat.
  keywords:
    - manajemen pengguna
    - role dan permission
    - sesi perangkat
    - login mobile
    - QR login
    - keamanan akun
---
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

BilMan membedakan **pengguna**, **role/peran**, dan **permission/izin**. Pengguna adalah akun yang masuk ke BilMan. Peran mengelompokkan tugas dan akses pengguna, sedangkan izin menentukan tindakan yang boleh dilakukan, seperti membuka menu, mengubah pengaturan, atau mencabut sesi.

```mermaid
flowchart LR
  A[Pengguna] --> B[Memiliki satu role]
  B --> C[Role menyimpan permission]
  C --> D[Menu dan aksi tersedia sesuai izin]
  D --> E[Batas router pengguna tetap berlaku]
```

## Mengatur peran dan izin

Mulai dengan peran sesuai tanggung jawab pengguna. Berikan izin minimum yang dibutuhkan untuk pekerjaannya, lalu uji dengan akun yang memakai peran tersebut. Izin **View**, **Create**, **Update**, **Delete**, **Manage**, dan **Use** masing-masing mengatur tindakan yang berbeda.

| Peran bawaan | Makna dan pengaturan awal |
| --- | --- |
| Superadmin | Peran sistem tertinggi. Peran dengan `all_permissions` dapat memakai semua izin. Batasi jumlah akun yang memakai peran ini. |
| Admin | Pada pengaturan awal BilMan, Admin mendapat izin `auth_qr_login.use`, `auth_qr_login.manage`, `users.sessions.manage`, dan `users.mobile_login.manage`. Izin lainnya mengikuti pengaturan tenant. |
| Operator | Pada pengaturan awal BilMan, Operator mendapat izin `auth_qr_login.use` untuk menyetujui login QR jika pengaturan sistem dan akun mengizinkannya. Operator tidak otomatis mendapat izin mengelola pengguna, login aplikasi, atau sesi perangkat. |
| Peran khusus tenant | Buat sesuai kebutuhan kerja. Tinjau setiap izin sebelum memberikannya; jangan menyalin seluruh izin Admin tanpa alasan. |

Izin pada setiap tenant dapat berbeda setelah administrator mengubah peran. Tabel di atas menjelaskan pengaturan awal yang relevan; periksa **Manajemen User → Role & Permissions** pada tenant Anda sebelum memberi akses.

### Memperbarui role dengan aman

1. Catat pekerjaan yang harus dilakukan oleh role tersebut.
2. Buka halaman **Role & Permissions** dengan akun yang memiliki izin.
3. Ubah nama/deskripsi peran dan pilih izin yang diperlukan.
4. Simpan, lalu masuk menggunakan akun uji yang memakai peran tersebut.
5. Periksa menu dan uji satu tindakan yang memang dibutuhkan.
6. Jika menghapus peran, pindahkan semua penggunanya ke peran lain terlebih dahulu. Pastikan peran tersebut bukan peran sistem yang dilindungi.

Peran yang dinonaktifkan atau tidak memiliki izin yang diperlukan dapat membuat pengguna tidak dapat membuka menu, meskipun akunnya masih aktif.

## Membuat dan mengubah pengguna

Di **Manajemen User → Data Users**, admin dengan izin yang sesuai dapat menambah atau mengubah username, nama lengkap, email, nomor WhatsApp, peran, status akun, verifikasi email, kebijakan QR, izin login aplikasi, dan daftar router yang boleh diakses.

Saat mengubah akun:

- pastikan email dan username tidak dipakai akun lain;
- nonaktifkan akun yang tidak lagi digunakan;
- batasi daftar router untuk role operasional yang hanya menangani sebagian jaringan;
- berikan kata sandi awal melalui saluran yang aman dan minta pengguna menggantinya;
- perubahan email dapat meminta verifikasi email kembali;
- perubahan login aplikasi dapat mencabut token aplikasi yang tersimpan sehingga aplikasi perlu login ulang.

Jangan memakai satu akun bersama untuk beberapa petugas. Akun terpisah membuat log aktor dan tindakan lebih mudah ditelusuri.

## Login aplikasi mobile

**Login Aplikasi Mobile** mengatur apakah akun dapat masuk sebagai manager melalui aplikasi BilMan. Pengaturan ini terpisah dari QR login website.

| Kondisi | Hasil |
| --- | --- |
| Login aplikasi aktif pada akun | Pengguna dapat meminta login aplikasi jika akun aktif dan autentikasi berhasil. |
| Login aplikasi nonaktif pada akun | Pengguna tidak dapat menggunakan login manager di aplikasi. Token aplikasi yang sudah ada dicabut ketika pengaturan berubah melalui alur BilMan. |
| Pengelola tidak memiliki izin `users.mobile_login.manage` | Pengelola tidak dapat mengubah pengaturan login aplikasi untuk pengguna lain atau dirinya sendiri melalui profil. |

Di profil akun, pengguna dengan izin `users.mobile_login.manage` dapat mengatur login aplikasinya sendiri. Admin dengan izin yang sama dapat mengubah pengaturan dari form edit pengguna. Sebelum menonaktifkan login aplikasi, pastikan pengguna memiliki cara lain untuk bekerja atau admin dapat mengaktifkannya kembali.

## OTP login pelanggan di aplikasi mobile

Pengaturan **OTP login aplikasi mobile** berada di **Pengaturan Sistem** dan mengatur verifikasi login pelanggan:

| Pilihan  | Hasil                                                                                                                         |
| -------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Aktif    | Pelanggan memasukkan kode WhatsApp setiap kali login di aplikasi mobile. Kode berlaku 5 menit dan hanya dapat dipakai sekali. |
| Nonaktif | Pelanggan masuk memakai nomor WhatsApp terdaftar dan kode billing, tanpa langkah OTP.                                         |

Pengaturan ini dapat diubah oleh pengguna yang memiliki izin auth_client_otp.manage. Perubahan berlaku untuk login berikutnya dan tidak mencabut sesi aplikasi pelanggan yang sudah aktif. Sebaiknya OTP tetap aktif untuk menambah perlindungan akun.

## Login QR dari aplikasi ke website

Login QR memungkinkan pengguna menyetujui login website dari aplikasi manager yang sudah masuk. Fitur ini hanya tersedia jika tiga hal mengizinkan: **pengaturan global**, **pengaturan pengguna**, dan **izin penggunaan QR**.

| Pengaturan | Siapa yang dapat mengubahnya | Pengaruh |
| --- | --- | --- |
| QR Login global | Admin dengan `auth_qr_login.manage` | Sakelar utama tenant. Jika dinonaktifkan, pilihan akun tidak dapat mengaktifkan QR. |
| QR Login per pengguna | Admin dengan `auth_qr_login.manage`; pengguna dapat mengubah pengaturannya sendiri jika memiliki izin itu | Pilih mengikuti sistem, aktif, atau nonaktif. Pilihan mengikuti sistem memakai pengaturan global tenant. |
| Menyetujui QR | Pengguna dengan `auth_qr_login.use` | Mengizinkan aplikasi manager menyetujui login website. Pada pengaturan awal, Operator mendapat izin ini; izin role/peran lain bergantung pada pengaturan tenant. |

Alur login yang aman:

1. Pengguna memilih **Login QR** pada halaman login website.
2. Website menampilkan QR sementara.
3. Manager yang sudah login membuka **Profil → Scan Login QR Website** di aplikasi.
4. Pastikan alamat website dan akun tujuan yang tampil benar, serta login memang Anda minta.
5. Setujui hanya permintaan yang dikenal. Jika QR kedaluwarsa, tunggu website membuat QR baru.
6. Jika akun memakai 2FA (verifikasi dua langkah), masukkan kode tambahan yang diminta website.

Jangan mengirim QR login ke orang lain. QR tersebut merupakan permintaan autentikasi sementara, bukan sekadar kode tautan biasa.

## Sesi perangkat dan “perangkat tepercaya”

Halaman **Sesi Perangkat** menampilkan perangkat yang masih masuk ke aplikasi, waktu login, aktivitas terakhir, dan waktu berakhir jika tersedia. Admin dapat memutus sesi dari halaman ini. Daftar tersebut bukan daftar perangkat tepercaya untuk melewati kata sandi atau 2FA.

Pengelolaan memerlukan izin `users.sessions.manage`. Pada pengaturan awal BilMan, Admin mendapat izin ini. Superadmin dengan seluruh izin juga dapat mengelola sesi. Peran lain harus diberi izin ini secara khusus.

1. Buka data pengguna lalu **Sesi Perangkat**.
2. Cocokkan perangkat dan waktu aktivitas dengan pengguna.
3. Tekan **Cabut** untuk satu sesi yang tidak dikenal.
4. Gunakan **Logout semua perangkat** hanya jika semua sesi aplikasi pengguna perlu diputus.
5. Minta pengguna membuat sesi baru dengan login ulang pada perangkatnya.

Pencabutan sesi tidak menghapus akun pengguna dan tidak mengubah pembayaran atau tagihan.

## Audit dan penanganan akun mencurigakan

Jika ada login dari perangkat yang tidak dikenal:

1. Cabut sesi yang mencurigakan.
2. Ubah kata sandi akun dan aktifkan 2FA jika tersedia.
3. Tinjau status akun, peran, izin, router yang dapat diakses, serta perubahan terbaru di **Logs**.
4. Nonaktifkan akun sementara bila kepemilikan belum dapat diverifikasi.
5. Periksa log login dan tindakan bisnis untuk menentukan tindakan lanjutan.

Jangan menempelkan kata sandi, token API, kunci rahasia gateway, QR login, atau informasi sesi ke tiket publik atau dokumentasi.