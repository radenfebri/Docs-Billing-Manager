---
title: Skenario Tagihan dan Pembayaran
deprecated: false
hidden: false
icon: fad fa-receipt
metadata:
  title: Skenario Tagihan dan Pembayaran BilMan
  description: Menangani dugaan tagihan ganda, tunggakan lintas bulan, callback terlambat, dan pembukuan.
  keywords:
    - tagihan ganda
    - tunggakan bulan sebelumnya
    - lunaskan tagihan lama
    - callback pembayaran
    - pembukuan tagihan
---

Gunakan panduan ini saat hasil tagihan tampak ganda, pembayaran lintas bulan perlu dicatat, atau status pembayaran di halaman berbeda belum sama. Lakukan pemeriksaan berdasarkan transaksi dan periode agar histori tidak rusak.

## Kasus: generate menghasilkan tagihan yang sudah ada

Saat generate, BilMan mencari tagihan aktif berdasarkan layanan PPPoE dan `period_key`. Jika ditemukan, proses melewati layanan tersebut dan tidak membuat transaksi kedua untuk kombinasi yang sama. Layanan tanpa tanggal jatuh tempo dan layanan gratis juga dilewati.

Jika halaman menampilkan lebih dari satu baris yang tampak serupa, lakukan pemeriksaan berikut:

1. Cocokkan pelanggan dan **kode billing**. Dua layanan dengan nama pelanggan sama bisa merupakan akun PPPoE yang berbeda.
2. Cocokkan `period_key`, tipe billing, rentang periode, dan jatuh tempo. Untuk pascabayar, periode pemakaian dapat berakhir sebulan sebelum tanggal jatuh tempo.
3. Buka masing-masing ID transaksi dan bandingkan nominal, status, waktu pembayaran, dan saluran pembayaran.
4. Periksa filter periode, pencarian, dan status. Baris yang terlihat bersamaan dapat mewakili periode berbeda.
5. Jika terdapat dua transaksi aktif dengan layanan dan periode yang benar-benar sama, jangan menghapus atau menandai salah satunya lunas secara coba-coba. Catat ID transaksi dan minta administrator tenant meninjau histori serta pembukuan terlebih dahulu.

Jalankan generate ulang hanya setelah memeriksa periode yang dimaksud. Generate tidak mengubah harga atau memperbaiki tagihan yang sudah dibuat.

## Kasus: pelanggan membayar beberapa bulan sekaligus

Pilih tagihan terbaru yang digunakan untuk membuka proses pelunasan. Jika ada tagihan terdahulu yang belum lunas, pilih **Lunaskan Semua** lalu pastikan daftar periode dan jumlah totalnya sesuai bukti pembayaran. BilMan melunaskan setiap transaksi tunggakan secara berurutan, sehingga tiap periode memiliki histori dan catatan pembukuan sendiri.

Jika pelanggan hanya membayar transaksi tertentu, pilih **Lunaskan Tagihan Ini Saja**. Periode lain tetap belum lunas. Jangan memilih opsi ini ketika pembayaran pelanggan sebenarnya mencakup semua tunggakan.

## Kasus: tenant menyetujui penghapusan tunggakan lama

Gunakan **Abaikan Tunggakan Lama & Lunaskan Ini** hanya setelah memperoleh keputusan tenant. Tunggakan lama berubah menjadi **Diabaikan**, bukan **Lunas**, dengan catatan siapa yang melakukan dan alasannya. Nilai yang diabaikan tidak menjadi pemasukan pembukuan. Transaksi yang dipilih tetap dicatat lunas jika pembayarannya diterima.

Jangan gunakan pilihan abaikan untuk mengatasi callback gateway yang belum datang, pembayaran yang belum terverifikasi, atau selisih nominal. Untuk itu, periksa transaksi provider terlebih dahulu.

## Kasus: dashboard masih menampilkan angka lama

Dashboard menghitung status berdasarkan periode yang dipilih. Sesudah pembayaran dicatat di perangkat atau browser lain:

1. Muat ulang daftar tagihan atau dashboard.
2. Pastikan periode dan status filter sesuai.
3. Buka transaksi untuk melihat status yang tersimpan.
4. Jika transaksi sudah lunas tetapi ringkasan belum berubah setelah memuat ulang, periksa log dan koneksi aplikasi sebelum mengulang pembayaran.

## Kasus: gateway menyatakan sukses, tetapi BilMan masih Belum Bayar

Jangan menandai tagihan lunas berulang kali dan jangan membuat transaksi checkout baru sebelum status provider diperiksa.

1. Cari nomor transaksi BilMan pada dashboard provider.
2. Pastikan transaksi benar-benar berstatus berhasil/settlement, jumlah yang diterima sesuai, dan referensi mengarah ke invoice yang benar.
3. Periksa apakah callback provider sudah dikirim dan diterima oleh BilMan. Callback hanya berlaku jika validasi provider berhasil.
4. Periksa histori transaksi gateway dan log aplikasi. Jika provider berhasil tetapi callback belum terproses, rekonsiliasi berdasarkan bukti provider melalui alur administrator tenant.
5. Setelah BilMan memperbarui status, periksa tagihan, status PPPoE, dan pembukuan.

Pengiriman callback ulang dapat terjadi. BilMan memeriksa status pembayaran sebelum menyelesaikan transaksi sehingga permintaan berulang tidak seharusnya membuat pembayaran kedua untuk invoice yang sudah lunas. Tetap cocokkan referensi, status, dan nominal pada provider.

## Kasus: tagihan lunas tetapi PPPoE masih terisolir

Pelunasan mengubah catatan pembayaran lebih dahulu. Pemulihan pada MikroTik dapat dijalankan sebagai proses lanjutan dan dapat gagal jika router tidak terjangkau atau queue worker berhenti.

1. Pastikan invoice berstatus **Lunas** dan tidak ada tunggakan yang lebih lama.
2. Periksa router, profil sebelum isolir, dan status pemulihan pada detail PPPoE.
3. Jika pemulihan tertunda/gagal, tunggu proses queue jika sedang berjalan, lalu gunakan aksi buka isolir manual setelah memeriksa kondisi layanan.
4. Catat hasil tindakan dan jangan membuat pembayaran baru untuk memicu pemulihan.

## Pembukuan dan masa simpan

Pembukuan pemasukan untuk layanan PPPoE disinkronkan dari tagihan berstatus lunas dan menyimpan referensi transaksi, periode, saluran pembayaran, penerima, pelanggan, dan nominal. Catatan tunggakan yang diabaikan tidak menjadi pemasukan. Kebijakan aplikasi menyimpan catatan pembukuan dalam rentang 12 bulan terakhir; transaksi yang lebih lama dapat dikeluarkan oleh proses retensi.

Jangan menghapus entri pembukuan untuk memperbaiki status tagihan. Jika ditemukan transaksi ganda, cocokkan sumber transaksi dan `source_key` melalui pemeriksaan administrator, lalu koreksi dengan pencatatan yang bisa diaudit.

```mermaid
flowchart TD
  A[Periksa pelanggan dan periode] --> B{Dugaan tagihan ganda?}
  B -->|Ya| C[Cocokkan kode billing, tipe, periode, due date, transaksi]
  C --> D{Layanan dan periode sama?}
  D -->|Tidak| E[Transaksi berbeda; tinjau filter/periode]
  D -->|Ya| F[Tahan perubahan dan tinjau histori/pembukuan]
  B -->|Pembayaran banyak bulan| G{Pilih cara pencatatan}
  G -->|Dibayar semua| H[Lunaskan semua periode]
  G -->|Hanya satu periode dibayar| I[Lunaskan pilihan; sisakan tunggakan lain]
  G -->|Tunggakan dihapus sesuai keputusan| J[Tandai lama Diabaikan dengan alasan]
  H --> K[Periksa status layanan dan pembukuan]
  I --> K
  J --> K
```
