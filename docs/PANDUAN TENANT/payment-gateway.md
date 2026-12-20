---
title: Payment Gateway
deprecated: false
hidden: false
icon: fad fa-credit-card
metadata:
  title: Pengaturan Payment Gateway BilMan
  description: Menghubungkan provider pembayaran, callback, dan rekonsiliasi transaksi tenant.
  keywords:
    - payment gateway
    - iPaymu
    - Tripay
    - DOKU
    - PayHook
    - callback pembayaran
---

Menu **Pengaturan → Payment Gateway** menghubungkan BilMan dengan provider pembayaran online. BilMan menyimpan satu provider aktif pada pengaturan tenant. Provider dan field yang tampil dapat berbeda menurut versi aplikasi.

## Persiapan dan konfigurasi

1. Pastikan tenant memiliki akun provider dan kredensial API yang benar.
2. Buka **Pengaturan → Payment Gateway** dengan akun yang memiliki `settings_payment_gateway.update`.
3. Pilih provider. Untuk iPaymu, Tripay, atau DOKU, pilih mode Sandbox selama pengujian jika mode tersebut tersedia.
4. Isi hanya field yang diminta oleh provider. Field umum BilMan:

| Provider | Field di BilMan |
| --- | --- |
| iPaymu | Virtual Account (VA) dan API Key. |
| Tripay | Merchant Code, API Key, dan Private Key. |
| DOKU | Client ID dan Secret Key. |
| PayHook | Bearer Token. Form PayHook tidak memakai selector sandbox/production seperti provider lainnya. |

5. Salin **Callback URL** yang ditampilkan BilMan dan daftarkan pada dashboard provider bila diwajibkan.
6. Tambahkan IP ke whitelist provider hanya bila diminta oleh dokumentasi provider.
7. Simpan pengaturan, lalu buat transaksi uji yang aman.
8. Pastikan halaman provider dan BilMan menunjukkan referensi, jumlah, serta status yang sama.

Jangan menyalin URL callback dari contoh lain. Gunakan nilai yang dibuat untuk tenant dan versi aplikasi Anda.

```mermaid
flowchart TD
  A[Siapkan akun dan kredensial provider] --> B[Pilih provider aktif di BilMan]
  B --> C[Isi kredensial dan mode uji]
  C --> D[Salin callback URL BilMan ke provider]
  D --> E[Uji transaksi dengan nominal aman]
  E --> F{Callback terverifikasi dan invoice sesuai?}
  F -->|Ya| G[Tinjau konfigurasi sebelum production]
  F -->|Tidak| H[Periksa signature, referensi, nominal, dan log]
  H --> E
```

## Apa yang terjadi saat pelanggan membayar

1. Pelanggan membuka link tagihan dan memilih kanal pembayaran yang tersedia.
2. BilMan membuat percobaan pembayaran dan mengirim permintaan ke provider.
3. Provider menampilkan instruksi pembayaran atau halaman checkout.
4. Setelah provider menerima pembayaran, provider mengirim callback ke BilMan.
5. BilMan memvalidasi callback sesuai provider, mencocokkan referensi invoice, lalu memproses tagihan.
6. Status tagihan, status layanan yang relevan, pemberitahuan, dan pembukuan diperbarui oleh proses BilMan.

Provider dapat mengirim callback ulang. BilMan mengecek ulang status invoice sebelum menyelesaikan pembayaran. Jangan membuat catatan lunas kedua hanya karena notifikasi callback dikirim lebih dari sekali.

Untuk langkah yang dilihat pelanggan pada website—membayar invoice PPPoE atau membeli voucher Hotspot—lihat [Pembayaran Publik PPPoE dan Hotspot](/docs/pembayaran-publik-pppoe-hotspot). Link publik dan nomor transaksi sebaiknya dikirim secara privat ke pelanggan yang tepat.

## Rahasia dan hak akses

- Simpan API Key, Private Key, Secret Key, dan Bearer Token hanya pada form pengaturan yang berwenang.
- Jangan letakkan kredensial dalam screenshot, log yang dibagikan, pesan pelanggan, atau repository Git.
- Batasi `settings_payment_gateway.update` kepada role yang benar-benar mengelola pembayaran.
- Gunakan kredensial terpisah antara Sandbox dan Production.
- Setelah berpindah ke Production, lakukan satu transaksi terkontrol dan cocokkan status pada provider serta BilMan.
- Jika kredensial bocor, cabut/ganti key dari dashboard provider lalu perbarui BilMan.

## Transaksi tertunda atau status tidak cocok

Jangan langsung mengulang checkout atau menandai lunas manual.

1. Cari invoice dengan nomor transaksi BilMan.
2. Periksa percobaan pembayaran terbaru, provider, jumlah, channel, URL pembayaran, dan masa berlaku.
3. Periksa dashboard provider untuk status final transaksi dan reference ID.
4. Jika provider masih pending, tunggu status final atau expiry percobaan sebelum mencoba lagi.
5. Jika provider sudah sukses, periksa callback dan log BilMan. Cocokkan reference dan jumlah secara tepat.
6. Bila callback belum diterima, lakukan rekonsiliasi melalui cara yang didukung provider dan prosedur tenant. Jangan mengubah database langsung.
7. Setelah status BilMan menjadi lunas, periksa status layanan dan pembukuan.

Percobaan pembayaran yang aktif dapat dipakai kembali pada saat pelanggan membuka link yang sama. BilMan membatasi jumlah percobaan per tagihan; batas bawaan adalah tiga percobaan dan dapat bergantung pada konfigurasi aplikasi. Jangan membuat invoice baru untuk mengakali percobaan yang masih berlangsung.

## Uji dan checklist sebelum Production

- [ ] Provider dan mode yang dipilih sesuai tujuan (uji atau Production).
- [ ] Kredensial cocok dan tersimpan tanpa menampilkan nilainya ke publik.
- [ ] Callback URL pada provider sama dengan yang disediakan BilMan.
- [ ] Transaksi uji mengarah ke invoice dan jumlah yang benar.
- [ ] Callback berstatus terverifikasi, tagihan berubah satu kali menjadi lunas, dan pembukuan sesuai.
- [ ] Pengguna tenant tahu cara memeriksa transaksi tertunda tanpa mengulang pembayaran.

