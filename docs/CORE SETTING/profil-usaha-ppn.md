---
title: Profil Usaha dan Pajak
deprecated: false
hidden: false
icon: fad fa-building
metadata:
  title: Profil Usaha dan Pajak BilMan
  description: Mengatur identitas usaha dan memeriksa perlakuan pajak pada tagihan.
  keywords:
    - profil usaha
    - pajak
    - PPN
    - invoice
---

Profil usaha digunakan untuk identitas tenant pada panel dan dokumen transaksi yang didukung. Isi data sesuai identitas usaha dan pastikan hanya administrator yang berwenang mengubahnya.

## Mengatur profil

1. Buka **Pengaturan** dan pilih bagian profil usaha.
2. Perbarui nama usaha, kontak, alamat, logo, dan informasi lain yang tersedia.
3. Simpan perubahan lalu periksa tampilan tagihan atau bukti pembayaran.

## Pengaturan pajak

Jika tenant menggunakan pengaturan pajak, administrator dapat menentukan status dan tarif sesuai konfigurasi yang tersedia di BilMan serta ketentuan yang berlaku bagi usahanya. Jangan menganggap seluruh paket otomatis dikenai tarif yang sama.

Periksa contoh tagihan setelah tarif atau metode harga diubah. Cocokkan:

  - apakah harga paket yang dimasukkan sudah termasuk pajak atau belum;
- nominal dasar, nominal pajak, dan total yang ditampilkan;
- hasil yang tercetak pada tagihan atau bukti pembayaran.

Jika total paket dianggap sudah termasuk pajak, komponen pajak merupakan bagian dari total tersebut. Pastikan cara hitung yang dipakai sesuai dengan opsi BilMan dan kebijakan tenant sebelum tagihan dibuat massal. Untuk keputusan perpajakan, konfirmasikan dengan pihak akuntansi tenant.

```mermaid
flowchart TD
  A[Atur identitas dan pajak] --> B[Buat atau buka contoh tagihan]
  B --> C{Rincian dan total sesuai?}
  C -->|Ya| D[Lanjutkan penggunaan]
  C -->|Tidak| E[Tinjau tarif dan harga paket]
  E --> B
```

