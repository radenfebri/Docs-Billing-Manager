---
title: Harga Paket
excerpt: >-
  Menetapkan harga profil PPPoE dan Hotspot per router serta memahami dampaknya
  pada tagihan dan voucher.
deprecated: false
hidden: false
icon: fad fa-wifi
metadata:
  robots: index
---
Gunakan menu **Pengaturan → Harga Paket** untuk menetapkan harga profil PPPoE dan Hotspot. Harga disimpan per router dan nama profil. Karena itu, profil bernama sama pada router berbeda dapat memiliki harga yang berbeda.

## Sebelum mengatur harga

- Pastikan router yang dipilih tersambung dan profil layanan tersedia.
- Tentukan harga yang akan ditagihkan atau ditampilkan kepada pelanggan.
- Untuk membuka menu, akun memerlukan izin **View Harga Paket**. Untuk menyimpan perubahan, akun juga memerlukan izin **Update Harga Paket**.

## Langkah mengatur harga

1. Buka **Pengaturan → Harga Paket**.
2. Pilih **Tipe Layanan**: PPPoE atau Hotspot.
3. Pilih router yang akan diatur, lalu tekan **Tampilkan** bila daftar profil belum muncul.
4. Periksa nama profil yang ditampilkan. BilMan mengambil daftar profil dari router; bila pembacaan gagal, daftar tersimpan mungkin digunakan.
5. Isi nominal Rupiah di setiap profil. Masukkan angka tanpa pemisah ribuan, misalnya `150000` untuk Rp 150.000. Isi `0` hanya jika profil memang gratis atau belum akan dijual.
6. Periksa kembali jenis layanan, router, nama profil, dan nominal, lalu tekan **Simpan**.
7. Setelah pesan berhasil muncul, periksa kembali harga yang tersimpan.

**Alur singkat:** pilih layanan → pilih router → tinjau profil → isi harga → simpan → periksa hasilnya.

## Dampak perubahan harga

### PPPoE

Saat harga profil PPPoE baru disimpan atau diubah, BilMan menyinkronkan **tagihan yang masih belum lunas** untuk layanan pada router dan profil tersebut. Nilai dasar, diskon, nominal tagihan, serta tanggal atau periode tertentu dapat ikut diperbarui mengikuti data layanan. Tagihan yang sudah lunas tidak ikut diubah.

Setelah menyimpan, periksa beberapa tagihan belum lunas. Pastikan nominal akhir dan diskonnya benar, lalu tinjau tanggal jatuh tempo dan periode layanan prabayar. Sampaikan perubahan kepada pelanggan bila nominal tagihannya terdampak.

### Hotspot

Harga profil Hotspot digunakan sebagai acuan untuk paket penjualan yang mengambil harga dari profil. Jika voucher sudah memiliki harga tersimpan sendiri, harga voucher tersebut dapat digunakan; jika belum, BilMan mengambil harga profil sesuai router. Profil dengan harga `0` tidak muncul sebagai paket berharga pada daftar pembelian publik.

Sebelum membagikan atau menjual voucher, periksa nominal pada halaman pembelian dan pastikan sesuai dengan harga yang disepakati.

## Jika profil tidak muncul atau harga tidak sesuai

- Pastikan router yang dipilih benar dan tersambung.
- Periksa apakah profil masih tersedia pada router, lalu sinkronkan daftar melalui menu profil layanan.
- Jangan menyimpan bila daftar profil kosong atau tidak lengkap. Jika router tidak dapat dibaca, BilMan mungkin menampilkan data tersimpan yang sudah lama.
- Cocokkan ejaan nama profil pada layanan atau voucher dengan nama profil di router. Harga berlaku untuk kombinasi router dan profil yang sama.
- Jika menu terbuka tetapi harga tidak dapat diubah, minta administrator memberikan izin **Update Harga Paket** pada role akun.

## Catatan penting

- Harga PPPoE dan Hotspot diatur secara terpisah.
- Harga berlaku per router dan profil, bukan otomatis untuk semua router.
- Jika profil sudah tidak ada di router, penyimpanan berikutnya dapat menghapus catatan harga profil tersebut. Tinjau daftar profil sebelum menekan **Simpan**.
- Perubahan harga PPPoE dapat mengubah tagihan yang belum lunas; periksa hasilnya setelah menyimpan.
- Sebelum mengganti atau menghapus profil router, periksa layanan dan voucher yang masih menggunakannya.
