---
title: Pembayaran Publik PPPoE dan Hotspot
deprecated: false
hidden: false
icon: fad fa-basket-shopping
metadata:
  title: Alur Pembayaran Publik PPPoE dan Pembelian Hotspot
  description: Panduan tenant untuk pelanggan membayar tagihan PPPoE atau membeli voucher Hotspot dari website publik BilMan.
  keywords:
    - pembayaran PPPoE online
    - bayar tagihan website
    - beli voucher Hotspot
    - payment gateway pelanggan
    - checkout publik
---

Halaman publik menyediakan dua alur yang berbeda: melunasi tagihan PPPoE melalui link invoice, dan membeli voucher Hotspot pada portal. Keduanya memakai provider aktif di **Pengaturan → Payment Gateway**, tetapi menghasilkan transaksi yang berbeda.

## Alur pembayaran PPPoE

1. Pelanggan membuka link tagihan yang dikirim tenant melalui kanal resmi. Link biasanya memuat nomor transaksi BilMan.
2. Pelanggan memeriksa nama layanan, periode, jatuh tempo, dan nominal. Jika halaman meminta verifikasi, masukkan empat digit terakhir nomor WhatsApp yang terdaftar untuk menampilkan data pelanggan lengkap.
3. Pelanggan memilih **Bayar Online** dan kanal yang tersedia. Provider aktif tenant menentukan halaman checkout yang dibuka.
4. Pelanggan menyelesaikan instruksi di provider. Gunakan nominal akhir yang ditampilkan provider; jangan mengedit nominal atau membuat transfer lain untuk transaksi yang sama.
5. Tunggu callback provider diproses BilMan. Setelah status berubah menjadi **Lunas**, simpan struk/halaman bukti yang ditampilkan.
6. Tenant memeriksa layanan PPPoE dan pembukuan jika proses pembayaran seharusnya memulihkan isolir atau mencatat penerimaan.

```mermaid
sequenceDiagram
  participant C as Pelanggan
  participant B as BilMan
  participant P as Payment Gateway
  C->>B: Buka link invoice dan tinjau periode/nominal
  C->>B: Pilih kanal Bayar Online
  B->>P: Buat checkout untuk referensi invoice
  P-->>C: Instruksi pembayaran
  C->>P: Bayar
  P->>B: Callback status transaksi
  B->>B: Validasi referensi dan jumlah, proses lunas satu kali
  B-->>C: Tampilkan status/struk lunas
```

Link tagihan adalah link publik yang perlu dibagikan secara privat kepada pelanggan terkait. Jangan memposting URL invoice ke group publik. Halaman **Cek Status** membantu menemukan status layanan sesuai identitas yang diminta, tetapi tidak menggantikan konfirmasi transaksi dari provider.

## Alur membeli voucher Hotspot

1. Pelanggan membuka **Hotspot** pada website tenant lalu memilih tab **Beli**.
2. Pilih paket yang ditawarkan, isi nama dan nomor WhatsApp, lalu selesaikan captcha/Turnstile yang ditampilkan.
3. BilMan menyiapkan satu order voucher berstatus menunggu pembayaran dan mengarahkan pelanggan ke provider aktif.
4. Pelanggan membayar dengan mengikuti checkout provider. Untuk instruksi transfer PayHook, bayar nominal persis yang ditampilkan, termasuk kode unik bila ada. Jangan membulatkan atau mengubah nominal.
5. Setelah callback valid, BilMan menandai order terbayar dan menyiapkan voucher pada MikroTik. Detail login dikirim ke nomor WhatsApp yang diberikan saat order bila pengiriman tersedia.
6. Pelanggan menggunakan username/password atau kode voucher tersebut pada portal Hotspot tenant.

```mermaid
flowchart TD
  A[Pilih paket Hotspot] --> B[Isi nama dan WhatsApp]
  B --> C[Selesaikan captcha]
  C --> D[BilMan menahan voucher dan membuat order pending]
  D --> E[Bayar pada provider aktif]
  E --> F{Callback valid dan pembayaran cukup?}
  F -->|Ya| G[Order dibayar dan voucher diprovisikan]
  G --> H[Kirim detail voucher melalui WhatsApp]
  F -->|Belum| I[Tetap periksa status provider/BilMan]
```

Jika order atau payment masih pending, halaman dapat meneruskan checkout yang sama. Selesaikan transaksi yang sudah dibuat atau tunggu sampai masa berlaku berakhir sebelum membuat order baru. Nomor WhatsApp yang memiliki pesanan pending dapat dibatasi dari membuat order tambahan. Hindari mencoba berulang kali karena dapat membuat pelanggan tidak tahu transaksi mana yang harus dibayar.

## Setelah pelanggan membayar

| Kondisi | Tindakan pelanggan | Tindakan tenant |
| --- | --- | --- |
| Provider menyatakan sukses, BilMan masih menunggu | Jangan membayar ulang. Simpan reference/struk provider. | Cocokkan reference, nominal, dan callback pada dashboard provider serta log BilMan. Tunggu beberapa saat untuk callback. |
| Tagihan PPPoE masih belum lunas | Jangan buat tagihan lain untuk pembayaran yang sama. | Pastikan callback provider final dan referensi invoice tepat; lakukan rekonsiliasi sesuai prosedur provider. |
| Voucher belum dapat dipakai setelah pembayaran sukses | Jangan memesan voucher kedua. | Periksa order pada Manajemen Hotspot, status pembayaran, dan status provisioning/router. Pulihkan sinkronisasi router setelah koneksi tersedia. |
| Provider menunjukkan gagal/kedaluwarsa | Ikuti status akhir provider sebelum memulai checkout baru. | Pastikan attempt lama tidak masih aktif dan gunakan reference transaksi yang benar. |
| Pelanggan mengirim transfer manual | Simpan bukti melalui kanal tenant. | Cocokkan rekening, nominal, dan referensi sebelum mencatat pembayaran manual di BilMan. |

Pembayaran sukses dapat memicu tindakan berbeda: invoice PPPoE menjadi lunas dan dapat memulihkan profile layanan; pembelian Hotspot mengaktifkan/provision voucher. Jika router offline atau provisioning gagal, pembayaran dapat tetap sukses sementara layanan menunggu sinkronisasi. Jangan mengubah database langsung untuk menyelesaikan kasus tersebut.

## Checklist tenant sebelum membagikan halaman

- [ ] Provider aktif, mode, kredensial, callback URL, dan rekening instruksi pembayaran sudah benar.
- [ ] Uji satu tagihan PPPoE dan satu order voucher dengan nominal aman sebelum dibagikan ke pelanggan.
- [ ] Pastikan nama, nomor WhatsApp, paket, harga, periode, dan nominal yang terlihat di checkout benar.
- [ ] Pastikan pesan pelanggan menjelaskan agar tidak melakukan pembayaran kedua ketika status masih pending.
- [ ] Pastikan router Hotspot online dan user profile/paket tersedia untuk provisioning voucher.
- [ ] Pastikan tim tenant tahu cara mengecek transaksi pending dan callback tanpa mengubah database.

Untuk pengaturan provider dan callback, lihat [Payment Gateway](/docs/payment-gateway). Untuk mengelola paket, voucher, dan sinkronisasi router, lihat [Manajemen Hotspot](/docs/manajemen-hotspot). Informasi halaman publik tenant tersedia pada [Halaman Publik untuk Pelanggan](/docs/halaman-publik-untuk-pelanggan).
