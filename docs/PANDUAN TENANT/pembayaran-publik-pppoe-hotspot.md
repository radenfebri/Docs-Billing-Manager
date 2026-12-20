---
title: Pembayaran Publik PPPoE dan Hotspot
deprecated: false
hidden: false
icon: fad fa-basket-shopping
metadata:
  title: Alur Pembayaran Publik PPPoE dan Pembelian Hotspot
  description: >-
    Panduan tenant untuk membantu pelanggan membayar tagihan PPPoE atau membeli
    voucher Hotspot melalui halaman publik.
  keywords:
    - pembayaran PPPoE online
    - bayar tagihan website
    - beli voucher Hotspot
    - payment gateway pelanggan
    - halaman pembayaran pelanggan
---
Halaman publik menyediakan dua layanan: membayar tagihan PPPoE melalui tautan tagihan dan membeli voucher Hotspot melalui portal. Keduanya memakai penyedia pembayaran yang dipilih pada **Pengaturan → Payment Gateway**, tetapi membuat transaksi yang berbeda. Callback adalah pemberitahuan otomatis dari penyedia kepada BilMan setelah status pembayaran berubah.

## Alur pembayaran PPPoE

1. Pelanggan membuka tautan tagihan yang dikirim tenant melalui saluran resmi. Tautan tersebut mengarah ke satu transaksi tertentu.
2. Pelanggan memeriksa nama layanan, periode, jatuh tempo, dan nominal. Jika halaman meminta verifikasi, masukkan empat digit terakhir nomor WhatsApp yang terdaftar untuk menampilkan data pelanggan lengkap.
3. Pelanggan memilih **Bayar Online** dan metode pembayaran yang tersedia. Penyedia aktif tenant menentukan halaman pembayaran yang dibuka.
4. Pelanggan mengikuti instruksi penyedia. Gunakan nominal akhir yang ditampilkan; jangan mengubah nominal atau membuat pembayaran lain untuk transaksi yang sama.
5. Tunggu pemberitahuan pembayaran dari penyedia diproses BilMan. Setelah status berubah menjadi **Lunas**, simpan struk atau halaman bukti pembayaran.
6. Tenant memeriksa layanan PPPoE dan pembukuan jika proses pembayaran seharusnya memulihkan isolir atau mencatat penerimaan.

```mermaid
sequenceDiagram
  participant C as Pelanggan
  participant B as BilMan
  participant P as Payment Gateway
  C->>B: Buka tautan tagihan dan periksa periode/nominal
  C->>B: Pilih metode Bayar Online
  B->>P: Buat transaksi untuk tagihan
  P-->>C: Instruksi pembayaran
  C->>P: Bayar
  P->>B: Kirim pemberitahuan status pembayaran
  B->>B: Validasi referensi dan jumlah, proses lunas satu kali
  B-->>C: Tampilkan status/struk lunas
```

Tautan tagihan dapat dibuka tanpa login, jadi kirimkan hanya secara pribadi kepada pelanggan terkait. Jangan memposting tautan atau nomor transaksi di group publik. Halaman **Cek Status** membantu pelanggan melihat status layanan, tetapi bukan bukti bahwa penyedia sudah menerima pembayaran.

## Alur membeli voucher Hotspot

1. Pelanggan membuka **Hotspot** pada website tenant lalu memilih tab **Beli**.
2. Pilih paket yang ditawarkan, isi nama dan nomor WhatsApp, lalu selesaikan captcha/Turnstile yang ditampilkan.
3. BilMan membuat satu pesanan voucher dengan status **Menunggu Pembayaran**, lalu membuka halaman penyedia pembayaran.
4. Pelanggan mengikuti instruksi penyedia. Untuk transfer PayHook, bayar nominal persis yang ditampilkan, termasuk kode unik bila ada. Jangan membulatkan atau mengubah nominal.
5. Setelah pemberitahuan pembayaran dinyatakan valid, BilMan menandai pesanan sudah dibayar dan mengirim voucher ke MikroTik. Jika tersedia, detail login dikirim ke nomor WhatsApp yang diberikan saat memesan.
6. Pelanggan memakai username dan kata sandi atau kode voucher pada portal Hotspot tenant.

```mermaid
flowchart TD
  A[Pilih paket Hotspot] --> B[Isi nama dan WhatsApp]
  B --> C[Selesaikan captcha]
  C --> D[BilMan menyiapkan voucher dan pesanan Menunggu Pembayaran]
  D --> E[Bayar melalui penyedia aktif]
  E --> F{Pemberitahuan valid dan nominal sesuai?}
  F -->|Ya| G[Pesanan dibayar dan voucher dikirim ke router]
  G --> H[Kirim detail voucher melalui WhatsApp]
  F -->|Belum| I[Periksa status penyedia dan BilMan]
```

Jika pesanan atau pembayaran masih berstatus **Menunggu**, halaman dapat membuka kembali transaksi yang sama. Selesaikan transaksi tersebut atau tunggu sampai masa berlakunya berakhir sebelum membuat pesanan baru. Nomor WhatsApp dengan pesanan yang masih menunggu dapat dibatasi dari membuat pesanan tambahan. Hindari mencoba berulang kali agar pelanggan tidak bingung menentukan transaksi yang harus dibayar.

## Setelah pelanggan membayar

| Kondisi | Tindakan pelanggan | Tindakan tenant |
| --- | --- | --- |
| Penyedia menyatakan berhasil, BilMan masih menunggu | Jangan membayar ulang. Simpan bukti dan nomor rujukan dari penyedia. | Cocokkan nomor rujukan, nominal, dan pemberitahuan pada panel penyedia serta catatan aktivitas BilMan. Tunggu pemberitahuan diproses. |
| Tagihan PPPoE masih belum lunas | Jangan membuat tagihan lain untuk pembayaran yang sama. | Pastikan status akhir penyedia dan nomor rujukan tagihan tepat. Cocokkan transaksi menggunakan prosedur penyedia. |
| Voucher belum dapat dipakai setelah pembayaran berhasil | Jangan memesan voucher kedua. | Periksa pesanan di Manajemen Hotspot, status pembayaran, dan koneksi router. Minta BilMan memperbarui data router setelah koneksi pulih. |
| Penyedia menyatakan gagal atau kedaluwarsa | Tunggu status akhir sebelum memulai pembayaran baru. | Pastikan transaksi sebelumnya sudah berakhir dan gunakan nomor rujukan yang benar. |
| Pelanggan mengirim transfer manual | Simpan bukti melalui kanal tenant. | Cocokkan rekening, nominal, dan referensi sebelum mencatat pembayaran manual di BilMan. |

Pembayaran berhasil dapat memicu tindakan berbeda: tagihan PPPoE menjadi lunas dan layanan dapat dipulihkan; pembelian Hotspot mengaktifkan voucher. Jika router terputus atau voucher gagal dikirim, pembayaran dapat tetap berhasil sementara layanan menunggu pembaruan ke router. Jangan mengubah database langsung untuk menyelesaikan kasus tersebut.

## Checklist tenant sebelum membagikan halaman

- [ ] Penyedia aktif, mode, kunci akses, Callback URL jika diperlukan, dan rekening tujuan sudah benar.
- [ ] Uji satu tagihan PPPoE dan satu pesanan voucher dengan nominal aman sebelum membagikan halaman kepada pelanggan.
- [ ] Pastikan nama, nomor WhatsApp, paket, harga, periode, dan nominal yang terlihat pada halaman pembayaran benar.
- [ ] Ingatkan pelanggan agar tidak membayar lagi saat status masih **Menunggu**.
- [ ] Pastikan router Hotspot tersambung dan profil pengguna/paket tersedia untuk mengirim voucher.
- [ ] Pastikan tim tenant tahu cara memeriksa pembayaran yang menunggu dan pemberitahuan penyedia tanpa mengubah database.

Untuk pengaturan penyedia dan pemberitahuan pembayaran, lihat [Payment Gateway](/docs/payment-gateway). Untuk mengelola paket, voucher, dan memperbarui data router, lihat [Manajemen Hotspot](/docs/manajemen-hotspot). Informasi halaman publik tenant tersedia pada [Halaman Publik untuk Pelanggan](/docs/halaman-publik-untuk-pelanggan).