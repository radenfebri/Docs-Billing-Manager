---
title: Manajemen PPPoE
deprecated: false
hidden: false
icon: fad fa-network-wired
metadata:
  title: Manajemen PPPoE BilMan
  description: Membuat, mengubah, mengisolir, dan merawat layanan PPPoE tenant.
  keywords:
    - PPPoE
    - layanan pelanggan
    - isolir manual
    - MikroTik
    - profil PPPoE
---

Halaman PPPoE mengelola data layanan pelanggan BilMan dan operasi terkait pada router MikroTik. Keberhasilan penyimpanan lokal dan keberhasilan perubahan router adalah dua hal yang perlu diperiksa terpisah.

## Sebelum membuat layanan

Pastikan router tersambung, profil PPPoE tersedia pada router, dan wilayah pelanggan sudah disiapkan. Siapkan username unik, kata sandi, nama pelanggan, nomor WhatsApp, kode billing, profil, router, tanggal jatuh tempo, jenis tagihan, dan pengaturan isolir yang diperlukan.

Nama menu dapat berbeda menurut ukuran layar dan izin akun. Formulir yang tersedia juga bergantung pada versi aplikasi dan peran pengguna.

## Membuat pelanggan

1. Buka **Services → PPPoE** lalu pilih **Tambah**.
2. Pilih router dan profil yang benar.
3. Isi username serta informasi pelanggan. Pastikan username tidak salah ketik karena dipakai untuk masuk ke PPPoE dan dapat membantu mencocokkan perangkat GenieACS.
4. Isi kode billing, wilayah, harga/profil, tanggal jatuh tempo, jenis tagihan, dan pilihan notifikasi/isolir yang diperlukan.
5. Tinjau kembali data, simpan, lalu periksa status layanan di tabel dan akun pada router.

Jika profil tidak tersedia, minta BilMan memperbarui daftar profil router atau buat profil melalui menu yang sesuai. Hindari menyimpan kata sandi pelanggan dalam catatan yang dapat dilihat banyak pengguna.

## Mengubah layanan

1. Cari pelanggan berdasarkan nama, username, kode billing, router, atau wilayah.
2. Buka aksi **Edit** pada baris yang cocok.
3. Periksa username, profil, router, harga, tanggal jatuh tempo, jenis tagihan, status akun, isolir, diskon, kontak, dan catatan.
4. Simpan dan periksa kembali tabel layanan serta router.

Perubahan username, kata sandi, profil, status aktif, dan Auto Isolir dapat mengubah layanan pelanggan pada router. Router yang sudah terhubung mungkin tidak dapat diganti dari formulir edit. Gunakan fitur pemindahan layanan yang tersedia di aplikasi; jangan mengubah database secara langsung.

## Aksi layanan

| Aksi | Dampak dan pemeriksaan |
| --- | --- |
| Edit | Mengubah informasi layanan. Periksa nilai tersimpan dan sinkronisasi router. |
| Aktifkan/nonaktifkan | Mengubah status akun PPPoE. Ini berbeda dari status tagihan lunas/belum bayar. |
| Isolir/buka isolir | Meminta BilMan menerapkan atau menghapus pembatasan manual pada router. Ikon aksi menunjukkan tindakan yang tersedia. Periksa status aktual router setelahnya. |
| Hapus | Menghapus layanan setelah konfirmasi. Sebelum menyetujui, tinjau histori tagihan, peta, tiket, dan relasi lain yang menggunakan pelanggan tersebut. |

Isolir manual dan Auto Isolir adalah kontrol yang berbeda. Saat membuka isolir, pastikan keputusan sudah sesuai kebijakan tenant dan periksa apakah masih ada tunggakan yang seharusnya tetap membatasi layanan.

```mermaid
flowchart TD
  A[Pilih pelanggan PPPoE] --> B{Aksi}
  B -->|Edit| C[Periksa data dan router]
  B -->|Aktif/nonaktif| D[Periksa status layanan]
  B -->|Isolir/buka| E[Pastikan pelanggan dan alasan]
  B -->|Hapus| F[Periksa histori dan relasi]
  C --> G[Simpan dan verifikasi router]
  D --> G
  E --> G
  F --> H[Konfirmasi hanya setelah dampak ditinjau]
```

## Impor CSV

Unduh template dari menu impor PPPoE agar nama kolom sesuai versi BilMan. Batas berkas adalah **5 MB**. Periksa username, router, profil, wilayah, tanggal, dan format setiap baris. Perubahan yang dikirim ke router memerlukan koneksi aktif dan dapat diproses di latar belakang. Tunggu sampai status selesai dan periksa baris yang gagal sebelum mengulang impor.

## Hubungkan PPPoE dengan perangkat GenieACS

BilMan dapat mencocokkan PPPoE ke perangkat GenieACS dari kode billing/tag atau username PPP. Untuk langkah lengkap dan pemecahan masalah, lihat [Menghubungkan PPPoE dengan GenieACS](/docs/menghubungkan-pppoe-genieacs).

Untuk menetapkan nominal setiap profil PPPoE dan memahami dampaknya pada tagihan belum lunas, lihat panduan [Harga Paket](/docs/harga-paket).
