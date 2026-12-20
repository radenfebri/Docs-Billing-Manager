---
title: Tagihan dan Pembayaran
deprecated: false
hidden: false
icon: fad fa-file-invoice-dollar
metadata:
  title: Tagihan dan Pembayaran BilMan
  description: Membuat, memeriksa, membayar, dan menelusuri tagihan PPPoE tenant.
  keywords:
    - tagihan PPPoE
    - pembayaran manual
    - periode tagihan
    - jatuh tempo
    - bukti pembayaran
---

Halaman **Tagihan** menampilkan transaksi layanan PPPoE berdasarkan periode dan filter. Pastikan router, pelanggan, periode layanan, nominal, dan tanggal jatuh tempo cocok sebelum mencatat pembayaran atau menjalankan aksi massal.

## Memahami periode dan jatuh tempo

BilMan menyimpan periode layanan dan tanggal jatuh tempo sebagai informasi yang berbeda. Filter bulan menampilkan tagihan sesuai jenis tagihan pelanggan:

| Jenis tagihan | Periode yang ditagih | Jatuh tempo |
| --- | --- | --- |
| Prabayar | Bulan yang dipilih. Rentang layanan dimulai pada tanggal jatuh tempo dan berakhir pada siklus berikutnya. | Tanggal jatuh tempo pada bulan periode yang dipilih. |
| Pascabayar | Pemakaian dari awal sampai akhir bulan periode yang dipilih. | Tanggal yang sama pada bulan berikutnya, mengikuti tanggal layanan. |

Karena aturan itu, tagihan berlabel **Periode November** dapat memiliki jatuh tempo pada Desember. Saat mencari tagihan lama, cocokkan periode layanan dan jatuh tempo, bukan hanya bulan yang terlihat pada tanggal pembayaran.

## Meninjau dan mencari tagihan

1. Pilih **Periode** yang ingin ditinjau. Jika periode tidak dipilih, daftar biasanya menggunakan bulan berjalan.
2. Gunakan pencarian untuk nama pelanggan, kode billing, atau ID transaksi.
3. Sempitkan hasil dengan jenis tagihan, status, kondisi jatuh tempo, wilayah, atau penerima pembayaran.
4. Buka detail tagihan dan cocokkan pelanggan, username, kode billing, periode, paket, nominal, jatuh tempo, dan status.
5. Periksa riwayat pembayaran sebelum mengirim pengingat, menghapus data, atau menjalankan pembayaran massal.

Status **Belum Bayar** menunjukkan tagihan yang masih menunggu pembayaran. **Lunas** menunjukkan pembayaran tercatat. **Diabaikan** adalah status khusus untuk tunggakan yang ditutup melalui pilihan abaikan; status ini tidak berarti uang sudah diterima.

## Membuat tagihan

Pengguna dengan izin `billing.create` dapat membuat tagihan untuk satu layanan atau secara massal. Periode yang dipilih dibatasi BilMan hingga 12 bulan ke belakang atau 12 bulan ke depan dari bulan berjalan.

Sebelum membuat tagihan, pastikan:

- layanan yang dimaksud benar dan terdaftar pada router;
- tanggal jatuh tempo dan jenis tagihan layanan sudah benar;
- profil/harga serta diskon sudah ditinjau;
- periode yang akan dibuat memang belum memiliki tagihan;
- jika ada tagihan lama yang menunggak, pahami apakah tagihan baru akan memengaruhi isolir layanan.

BilMan melewati layanan tanpa tanggal jatuh tempo, layanan berstatus gratis, serta kombinasi layanan dan periode yang sudah memiliki tagihan. Jika hasil menyebut tagihan sudah ada, buka daftar periode itu dan periksa status tagihannya. Membuat tagihan ulang tidak memperbaiki nominal tagihan yang sudah tersimpan.

Untuk layanan pascabayar, bulan periode pemakaian dan bulan jatuh tempo dapat berbeda. Pastikan nilai pada pilihan periode sesuai dengan periode konsumsi yang ingin dibuat.

## Mencatat pembayaran manual

Gunakan aksi **Lunaskan** hanya setelah tenant memastikan pembayaran benar-benar diterima atau dikonfirmasi. Isi penerima sesuai petugas yang menerima pembayaran dan periksa saluran pembayaran.

Saat tagihan dilunaskan, BilMan mencatat status, waktu pembayaran, saluran, dan penerima. Catatan pemasukan pembukuan disinkronkan dari tagihan lunas. Jika layanan sedang diisolir dan tidak ada tunggakan yang lebih lama, proses pemulihan PPPoE ke router dapat dijadwalkan. Periksa status pemulihan pada layanan jika koneksi pelanggan belum kembali.

Setelah transaksi berhasil, muat ulang daftar tagihan atau dashboard. Jika pembukuan belum muncul, periksa kembali tagihan dan log sebelum mencatat pemasukan yang sama secara manual.

## Tagihan bulan sebelumnya dan tunggakan

Tagihan periode sebelumnya yang masih **Belum Bayar** dapat dilunaskan. Ketika tagihan yang dipilih memiliki tunggakan lebih lama untuk pelanggan yang sama, BilMan menampilkan pilihan berikut:

| Pilihan | Hasil |
| --- | --- |
| **Lunaskan Semua** | Melunaskan tunggakan sebelumnya dan tagihan yang dipilih secara berurutan, dari periode lebih lama. Setiap tagihan tercatat sebagai pembayaran. |
| **Lunaskan Tagihan Ini Saja** | Melunaskan transaksi yang dipilih. Tunggakan lama tetap belum lunas dan dapat tetap membuat layanan berstatus isolir. |
| **Abaikan Tunggakan Lama & Lunaskan Ini** | Mengubah tunggakan yang lebih lama menjadi **Diabaikan**, menambahkan catatan alasan dan penerima, lalu melunaskan transaksi yang dipilih. Tagihan lama tidak dicatat sebagai pemasukan. |

Pilih **Abaikan** hanya jika tenant menyetujui agar tagihan lama tidak lagi dihitung sebagai tunggakan aktif. Tagihan tetap tersimpan dengan status **Diabaikan**, bukan **Lunas**, dan tidak dicatat sebagai uang masuk. Isi alasan yang dapat diperiksa kembali. Untuk pembayaran beberapa bulan, gunakan **Lunaskan Semua** agar setiap periode tercatat sebagai pembayaran lunas.

```mermaid
flowchart TD
  A[Pilih tagihan yang akan dilunaskan] --> B{Ada tunggakan lebih lama?}
  B -->|Tidak| C[Konfirmasi pembayaran tagihan terpilih]
  B -->|Ya| D{Pilih hasil yang benar}
  D -->|Bayar semua| E[Lunaskan tunggakan dan tagihan terpilih]
  D -->|Bayar ini saja| F[Lunaskan tagihan terpilih, tunggakan tetap ada]
  D -->|Abaikan tunggakan| G[Catat alasan dan tandai lama Diabaikan]
  G --> H[Lunaskan tagihan terpilih]
  C --> I[Periksa status, layanan, dan pembukuan]
  E --> I
  F --> I
  H --> I
```

## Bukti pembayaran

Gunakan tombol cetak/unduh pada detail transaksi jika tersedia. Sebelum membagikan bukti, cocokkan nama usaha, pelanggan, nomor transaksi, periode, rincian harga/pajak, nominal total, waktu, dan status.

## Bila muncul tagihan ganda atau hasil tidak sesuai

Jangan langsung menghapus salah satu transaksi. Bandingkan **kode billing**, bulan/periode, jenis tagihan, rentang layanan, jatuh tempo, ID transaksi, dan status pembayaran. Untuk langkah pemeriksaan terperinci, lihat [Skenario Tagihan dan Pembayaran](/docs/skenario-tagihan-dan-pembayaran).

