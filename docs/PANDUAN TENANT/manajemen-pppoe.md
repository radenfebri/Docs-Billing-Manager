---
title: Manajemen PPPoE
deprecated: false
hidden: false
icon: fad fa-network-wired
metadata:
  title: Manajemen PPPoE BilMan
  description: Mengelola akun PPPoE, profil layanan, status, dan isolir manual.
  keywords:
    - PPPoE
    - layanan pelanggan
    - isolir manual
    - MikroTik
---

Halaman PPPoE dipakai untuk melihat akun pelanggan dan mengelola layanan yang terhubung ke router. Sebelum melakukan perubahan router, pastikan router dan profil yang dipilih benar.

## Membuat atau mengubah pelanggan

1. Buka **Services → PPPoE** atau menu PPPoE tenant. Gunakan kolom pencarian dan filter router/wilayah bila perlu. Screenshot memakai kata pencarian contoh yang tidak cocok dengan pelanggan mana pun.

   ![Langkah 1: daftar PPPoE dan filter pencarian](https://raw.githubusercontent.com/radenfebri/Docs-Billing-Manager/v2.5.21/.github/docs-assets/steps/pppoe-list-example.jpg)

2. Untuk pelanggan baru, pilih **Tambah**. Form tambah dimulai dengan field kosong.

   ![Langkah 2: form tambah PPPoE](https://raw.githubusercontent.com/radenfebri/Docs-Billing-Manager/v2.5.21/.github/docs-assets/steps/pppoe-form-example.jpg)

3. Untuk mengubah pelanggan, cari baris yang sesuai lalu pilih ikon edit. Form edit memuat data tersimpan; password tetap tersamarkan. Screenshot berikut memakai data uji.

   ![Langkah 3: form edit PPPoE dengan data uji](https://raw.githubusercontent.com/radenfebri/Docs-Billing-Manager/v2.5.21/.github/docs-assets/steps/pppoe-edit-example.jpg)

4. Periksa username layanan, data pelanggan, router, profil PPPoE, wilayah, dan informasi lain yang tersedia. Simpan lalu pastikan hasilnya pada tabel BilMan dan router.

Nama menu dapat tampil berbeda berdasarkan ukuran layar dan izin role. Jika profil tidak tersedia, buat atau sinkronkan profil PPPoE terlebih dahulu.

## Aksi layanan

| Aksi | Dampak |
| --- | --- |
| Edit | Mengubah data pelanggan atau konfigurasi layanan. Periksa router/profil sebelum menyimpan. |
| Aktifkan/nonaktifkan | Mengubah status akun PPPoE sesuai dukungan integrasi. Status aktif akun berbeda dari status pembayaran. |
| Isolir/buka isolir | Meminta BilMan menerapkan atau menghapus pembatasan layanan manual pada router. Ikon aksi berubah mengikuti status. |
| Hapus | Menghapus data layanan sesuai konfirmasi di aplikasi. Periksa dampaknya pada tagihan dan router sebelum menyetujui. |

Isolir manual bukan pengganti pengaturan otomatis. Jika layanan dibuka dari isolir, pastikan status pembayaran dan konfigurasi router memang sudah sesuai. Gunakan konfirmasi BilMan untuk memeriksa pelanggan yang akan terdampak.

## Alur edit PPPoE

```mermaid
flowchart LR
  A[Buka Services PPPoE] --> B[Cari pelanggan dan cek router]
  B --> C[Pilih Edit]
  C --> D[Tinjau wilayah, username, profil, billing, jatuh tempo]
  D --> E[Periksa status, auto-isolir, diskon, WA, dan catatan]
  E --> F[Simpan perubahan]
  F --> G[Periksa hasil di tabel dan router]
```

Pada form edit, router layanan tidak dapat diganti dari form ini. Jika perlu memindahkan layanan ke router lain, gunakan alur yang disediakan administrator tenant; jangan mengubah data router secara manual untuk melewati validasi.

Perubahan **username**, **password**, **profil**, **status aktif**, dan **auto-isolir** dapat memengaruhi koneksi pelanggan. Pastikan data yang diketik benar sebelum menyimpan.

## Impor pelanggan PPPoE

Gunakan menu CSV PPPoE dan template yang disediakan pada halaman tersebut. Batas file untuk impor pelanggan PPPoE adalah **5 MB**. Router harus tersambung untuk operasi impor yang mengubah akun router. Impor dapat berjalan sebagai proses latar belakang; tunggu status selesai dan tinjau baris yang gagal sebelum mengulang.

