---
title: Payment Gateway
deprecated: false
hidden: false
icon: fad fa-credit-card
metadata:
  title: Pengaturan Payment Gateway BilMan
  description: >-
    Menghubungkan penyedia pembayaran, menerima pemberitahuan transaksi, dan
    mencocokkan status pembayaran tenant.
  keywords:
    - payment gateway
    - iPaymu
    - Tripay
    - DOKU
    - PayHook
    - callback pembayaran
---
Menu **Pengaturan → Payment Gateway** menghubungkan BilMan dengan penyedia pembayaran online. BilMan memakai satu penyedia aktif pada pengaturan tenant. Penyedia dan kolom yang tampil dapat berbeda menurut versi aplikasi. Callback adalah pemberitahuan otomatis dari penyedia kepada BilMan setelah status pembayaran berubah.

## Persiapan dan konfigurasi

1. Pastikan tenant memiliki akun penyedia dan kunci API yang benar.
2. Buka **Pengaturan → Payment Gateway** dengan akun yang memiliki `settings_payment_gateway.update`.
3. Pilih penyedia pembayaran. Untuk iPaymu, Tripay, atau DOKU, pilih mode Sandbox (uji coba) selama pengujian jika pilihan itu tersedia.
4. Isi hanya kolom yang diminta penyedia. Kolom umum di BilMan:

| Penyedia | Kolom di BilMan |
| --- | --- |
| iPaymu | Virtual Account (VA) dan API Key. |
| Tripay | Merchant Code, API Key, dan Private Key. |
| DOKU | Client ID dan Secret Key. |
| PayHook | Bearer Token. Form PayHook tidak menyediakan pilihan mode uji/Production seperti penyedia lainnya. |

5. Jika diminta penyedia, salin nilai **Callback URL** yang ditampilkan di pengaturan tenant lalu daftarkan pada panel penyedia. Nilai ini dibuat khusus untuk tenant; jangan menyalin alamat dari dokumentasi atau tenant lain.
6. Tambahkan alamat IP ke daftar yang diizinkan penyedia hanya jika diminta oleh petunjuk resminya.
7. Simpan pengaturan, lalu buat transaksi uji yang aman.
8. Pastikan panel penyedia dan BilMan menunjukkan nomor rujukan, nominal, serta status yang sama.

```mermaid
flowchart TD
  A[Siapkan akun dan kunci akses penyedia] --> B[Pilih penyedia aktif di BilMan]
  B --> C[Isi kunci dan mode uji]
  C --> D[Daftarkan nilai callback dari pengaturan tenant]
  D --> E[Uji transaksi dengan nominal aman]
  E --> F{Pemberitahuan terverifikasi dan tagihan sesuai?}
  F -->|Ya| G[Tinjau konfigurasi sebelum production]
  F -->|Tidak| H[Periksa tanda tangan digital, nomor rujukan, nominal, dan catatan]
  H --> E
```

## Apa yang terjadi saat pelanggan membayar

1. Pelanggan membuka tautan tagihan dan memilih metode pembayaran yang tersedia.
2. BilMan meminta penyedia membuat transaksi pembayaran.
3. Penyedia menampilkan instruksi atau halaman pembayaran.
4. Setelah pembayaran diterima, penyedia memberi tahu BilMan tentang statusnya. Pemberitahuan ini disebut callback.
5. BilMan memeriksa pemberitahuan, mencocokkan nomor rujukan tagihan, lalu memperbarui status tagihan.
6. Status tagihan, status layanan yang relevan, pemberitahuan, dan pembukuan diperbarui oleh proses BilMan.

Penyedia dapat mengirim pemberitahuan yang sama lebih dari sekali. BilMan memeriksa status tagihan sebelum menyelesaikan pembayaran. Jangan mencatat pembayaran kedua hanya karena pemberitahuan dikirim ulang.

Untuk langkah yang dilihat pelanggan saat membayar tagihan PPPoE atau membeli voucher Hotspot, lihat [Pembayaran Publik PPPoE dan Hotspot](/docs/pembayaran-publik-pppoe-hotspot). Bagikan tautan tagihan dan nomor transaksi secara pribadi kepada pelanggan yang tepat.

## Rahasia dan hak akses

- Simpan API Key, Private Key, Secret Key, dan Bearer Token hanya pada form pengaturan yang berwenang.
- Jangan letakkan kredensial dalam screenshot, log yang dibagikan, pesan pelanggan, atau repository Git.
- Batasi `settings_payment_gateway.update` kepada role yang benar-benar mengelola pembayaran.
- Gunakan kredensial terpisah antara Sandbox dan Production.
- Setelah berpindah ke mode Production (transaksi nyata), lakukan satu transaksi uji yang terkontrol dan cocokkan status pada penyedia serta BilMan.
- Jika kunci akses tersebar, cabut atau ganti melalui panel penyedia lalu perbarui pengaturan BilMan.

## Transaksi tertunda atau status tidak cocok

Jangan langsung membuat pembayaran baru atau menandai tagihan lunas secara manual.

1. Cari tagihan menggunakan nomor transaksi BilMan.
2. Periksa percobaan pembayaran terbaru, nama penyedia, nominal, metode, tautan pembayaran, dan masa berlakunya.
3. Periksa panel penyedia pembayaran untuk status akhir transaksi dan nomor rujukannya.
4. Jika penyedia masih menunjukkan **Menunggu**, tunggu status akhir atau masa berlaku transaksi berakhir sebelum mencoba lagi.
5. Jika penyedia sudah menyatakan berhasil, periksa pemberitahuan pembayaran dan catatan aktivitas BilMan. Cocokkan nomor rujukan dan nominal.
6. Bila pemberitahuan belum diterima, cocokkan transaksi menggunakan cara yang disediakan penyedia dan prosedur tenant. Jangan mengubah database secara langsung.
7. Setelah status BilMan menjadi lunas, periksa status layanan dan pembukuan.

Transaksi pembayaran yang masih aktif dapat dipakai kembali saat pelanggan membuka tautan yang sama. BilMan membatasi jumlah percobaan per tagihan; batas bawaan tiga kali dan dapat berbeda menurut pengaturan aplikasi. Jangan membuat tagihan baru untuk menghindari batas saat transaksi lama masih berlangsung.

## Uji dan checklist sebelum Production

- [ ] Penyedia dan mode yang dipilih sesuai tujuan (uji atau Production).
- [ ] Kredensial cocok dan tersimpan tanpa menampilkan nilainya ke publik.
- [ ] Jika penyedia meminta Callback URL, nilai pada panel penyedia sama dengan nilai yang ditampilkan pada pengaturan tenant.
- [ ] Transaksi uji mengarah ke tagihan dan nominal yang benar.
- [ ] Pemberitahuan pembayaran terverifikasi, tagihan berubah satu kali menjadi lunas, dan pembukuan sesuai.
- [ ] Pengguna tenant tahu cara memeriksa transaksi tertunda tanpa mengulang pembayaran.