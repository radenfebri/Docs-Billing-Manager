---
title: Skenario Tagihan dan Pembayaran
deprecated: false
hidden: false
icon: fad fa-receipt
metadata:
  title: Skenario Tagihan dan Pembayaran BilMan
  description: Memeriksa tagihan yang tampak ganda, tunggakan bulan sebelumnya, pembayaran terlambat diperbarui, dan catatan pembukuan.
  keywords:
    - tagihan ganda
    - tunggakan bulan sebelumnya
    - lunaskan tagihan lama
    - pemberitahuan pembayaran
    - pembukuan tagihan
---

Gunakan panduan ini saat hasil tagihan tampak ganda, pembayaran lintas bulan perlu dicatat, atau status pembayaran di halaman berbeda belum sama. Lakukan pemeriksaan berdasarkan transaksi dan periode agar histori tidak rusak.

## Kasus: pembuatan tagihan menemukan tagihan yang sudah ada

Saat membuat tagihan, BilMan mencari tagihan aktif berdasarkan layanan PPPoE dan bulan yang ditagih. Jika tagihan untuk layanan dan periode itu sudah ada, BilMan melewatinya agar tidak membuat tagihan kedua. Layanan tanpa tanggal jatuh tempo dan layanan gratis juga dilewati.

Jika halaman menampilkan lebih dari satu baris yang tampak serupa, lakukan pemeriksaan berikut:

1. Cocokkan pelanggan dan **kode billing**. Dua layanan dengan nama pelanggan sama bisa merupakan akun PPPoE yang berbeda.
2. Cocokkan bulan/periode, jenis tagihan (prabayar atau pascabayar), rentang layanan, dan tanggal jatuh tempo. Untuk pascabayar, periode pemakaian dapat berakhir sebulan sebelum tanggal jatuh tempo.
3. Buka masing-masing ID transaksi dan bandingkan nominal, status, waktu pembayaran, dan saluran pembayaran.
4. Periksa filter periode, pencarian, dan status. Baris yang terlihat bersamaan dapat mewakili periode berbeda.
5. Jika terdapat dua transaksi aktif dengan layanan dan periode yang benar-benar sama, jangan menghapus atau menandai salah satunya lunas secara coba-coba. Catat ID transaksi dan minta administrator tenant meninjau histori serta pembukuan terlebih dahulu.

Pilih **Generate** lagi hanya setelah memeriksa periode yang dimaksud. Tindakan ini tidak mengubah harga atau memperbaiki tagihan yang sudah dibuat.

## Kasus: pelanggan membayar beberapa bulan sekaligus

Pilih tagihan terbaru yang digunakan untuk membuka proses pelunasan. Jika ada tagihan terdahulu yang belum lunas, pilih **Lunaskan Semua** lalu pastikan daftar periode dan jumlah totalnya sesuai bukti pembayaran. BilMan melunaskan setiap transaksi tunggakan secara berurutan, sehingga tiap periode memiliki histori dan catatan pembukuan sendiri.

Jika pelanggan hanya membayar transaksi tertentu, pilih **Lunaskan Tagihan Ini Saja**. Periode lain tetap belum lunas. Jangan memilih opsi ini ketika pembayaran pelanggan sebenarnya mencakup semua tunggakan.

## Kasus: tenant menyetujui tunggakan lama tidak lagi ditagih

Gunakan **Abaikan Tunggakan Lama & Lunaskan Ini** hanya jika tenant menyetujui bahwa tagihan lama tidak lagi dihitung sebagai tunggakan aktif. Statusnya berubah menjadi **Diabaikan**, bukan **Lunas**; catatan tagihan tetap tersimpan bersama nama pengguna dan alasan tindakan. Nilainya tidak menjadi pemasukan pembukuan. Tagihan yang dipilih tetap dicatat lunas jika pembayarannya diterima.

Jangan abaikan tunggakan hanya karena pemberitahuan pembayaran belum diterima, pembayaran belum terverifikasi, atau nominalnya berbeda. Periksa transaksi pada penyedia pembayaran terlebih dahulu.

## Kasus: dashboard masih menampilkan angka lama

Dashboard menghitung status berdasarkan periode yang dipilih. Sesudah pembayaran dicatat di perangkat atau browser lain:

1. Muat ulang daftar tagihan atau dashboard.
2. Pastikan periode dan status filter sesuai.
3. Buka transaksi untuk melihat status yang tersimpan.
4. Jika transaksi sudah lunas tetapi ringkasan belum berubah setelah memuat ulang, periksa log dan koneksi aplikasi sebelum mengulang pembayaran.

## Kasus: gateway menyatakan sukses, tetapi BilMan masih Belum Bayar

Jangan menandai tagihan lunas berulang kali atau membuat pembayaran baru sebelum memeriksa status pada penyedia.

1. Cari nomor transaksi BilMan pada panel penyedia pembayaran.
2. Pastikan status akhir transaksi pada penyedia adalah berhasil, nominal yang diterima sesuai, dan nomor rujukan mengarah ke tagihan yang benar.
3. Periksa apakah pemberitahuan penyedia sudah dikirim dan diterima BilMan. BilMan hanya memproses pemberitahuan yang lolos pemeriksaan keaslian.
4. Periksa riwayat transaksi penyedia dan catatan aktivitas BilMan. Jika penyedia menyatakan berhasil tetapi pemberitahuan belum diproses, minta administrator tenant mencocokkan transaksi dengan bukti dari penyedia.
5. Setelah BilMan memperbarui status, periksa tagihan, status PPPoE, dan pembukuan.

Penyedia dapat mengirim pemberitahuan yang sama lebih dari sekali. BilMan memeriksa status pembayaran sebelum menyelesaikan transaksi agar pemberitahuan berulang tidak mencatat pembayaran kedua pada tagihan yang sudah lunas. Tetap cocokkan nomor rujukan, status, dan nominal pada panel penyedia.

## Kasus: tagihan lunas tetapi PPPoE masih terisolir

Pelunasan memperbarui catatan pembayaran terlebih dahulu. Pemulihan layanan pada MikroTik berjalan sesudahnya dan dapat gagal jika router tidak dapat dijangkau atau proses antrean di server berhenti.

1. Pastikan tagihan berstatus **Lunas** dan tidak ada tunggakan yang lebih lama.
2. Periksa router, profil sebelum isolir, dan status pemulihan pada detail PPPoE.
3. Jika pemulihan tertunda atau gagal, tunggu proses antrean di server. Setelah memeriksa layanan dan router, gunakan tombol buka isolir secara manual bila diperlukan.
4. Catat hasil tindakan dan jangan membuat pembayaran baru untuk memicu pemulihan.

## Pembukuan dan masa simpan

Catatan pemasukan PPPoE dibuat dari tagihan berstatus lunas dan menyimpan nomor rujukan transaksi, periode, metode pembayaran, penerima, pelanggan, dan nominal. Tunggakan yang diabaikan tidak dicatat sebagai pemasukan. Secara bawaan, catatan pembukuan disimpan untuk 12 bulan terakhir; proses pembersihan dapat menghapus catatan yang lebih lama.

Jangan menghapus catatan pembukuan untuk memperbaiki status tagihan. Jika menemukan transaksi ganda, minta administrator mencocokkan asal dan kode unik transaksi di sistem, lalu mencatat koreksi agar dapat diperiksa kembali.

```mermaid
flowchart TD
  A[Periksa pelanggan dan periode] --> B{Dugaan tagihan ganda?}
  B -->|Ya| C[Cocokkan kode billing, jenis tagihan, periode, jatuh tempo, transaksi]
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
