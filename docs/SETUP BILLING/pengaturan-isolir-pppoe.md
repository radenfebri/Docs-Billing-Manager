---
title: Pengaturan Isolir PPPoE
deprecated: false
hidden: false
icon: fad fa-user-lock
metadata:
  title: Pengaturan dan Alur Isolir PPPoE BilMan
  description: Menyiapkan profile isolir MikroTik, mengisolir pelanggan, dan memulihkan layanan setelah pembayaran.
  keywords:
    - isolir PPPoE
    - unisolir
    - profile isolir MikroTik
    - auto isolir
    - isolir manual
---

Isolir membatasi layanan PPPoE ketika tagihan belum dibayar. Ada dua bagian yang perlu siap: konfigurasi isolir pada router dan keputusan BilMan kapan layanan diisolir. Menyiapkan profile router tidak otomatis mengisolir semua pelanggan.

```mermaid
flowchart LR
  A[Atur profile dan portal isolir per router] --> B[BilMan melihat status tagihan]
  B --> C{Jadwal otomatis atau aksi manual?}
  C --> D[Ubah profile PPP Secret ke profile isolir]
  D --> E[Pelanggan melihat portal isolir]
  E --> F[Pembayaran terkonfirmasi]
  F --> G[Kembalikan profile normal]
```

## Persiapan

1. Tambahkan router di BilMan dan pastikan koneksi API berhasil.
2. Pastikan router memiliki profile PPPoE normal yang dipakai layanan pelanggan.
3. Tentukan rentang alamat untuk pelanggan terisolir yang belum dipakai jaringan lain. Periksa subnet, gateway, DHCP, dan rute supaya tidak bentrok.
4. Pastikan URL halaman isolir tenant dapat dijangkau pelanggan melalui router.
5. Simpan backup/export router sebelum mengubah firewall, DNS, NAT, atau proxy.

## Atur konfigurasi router

1. Buka **Pengaturan → Isolir**.
2. Pilih router yang akan diatur. Konfigurasi berlaku per router.
3. Isi nama IP pool, alamat awal/akhir, nama address-list isolir, serta address-list whitelist. Gunakan nilai unik yang sesuai jaringan router.
4. Pilih URL isolir default BilMan atau URL custom. Tambahkan domain yang perlu tetap diakses pelanggan selama isolir, misalnya domain portal pembayaran dan layanan yang benar-benar diperlukan.
5. Tinjau preview konfigurasi yang dibuat dari nilai tersebut.
6. Tekan **Simpan & Kirim ke Router** dan tunggu hasilnya.
7. Pastikan halaman menampilkan sukses dan waktu terakhir diterapkan. Jika hanya tersimpan tetapi gagal dikirim, konfigurasi database belum berarti router sudah menerapkannya.

BilMan membentuk konfigurasi MikroTik yang mencakup pool dan profile isolir, daftar alamat yang diizinkan, DNS, aturan firewall, proxy, dan pengalihan HTTP ke portal. Perubahan ini dapat berinteraksi dengan firewall/NAT yang sudah ada. Periksa urutan rule dan konflik nama sebelum menerapkan di jaringan pelanggan.

## Isolir otomatis dan manual

**Isolir otomatis** mengikuti pengaturan hari dan jadwal pada **Pengaturan → Sistem** serta proses scheduler/cron tenant. Lihat [Jadwal Tagihan, Notifikasi, dan Isolir](/docs/jadwal-tagihan-notifikasi-isolir). Pengaturan hari saja tidak mengeksekusi pekerjaan tanpa scheduler.

**Isolir manual** dilakukan dari baris layanan PPPoE melalui aksi isolir. **Buka isolir** mengembalikan profile normal. Aksi ini memerlukan izin pada halaman PPPoE dan router harus dapat dijangkau. Jika layanan pernah diedit, pastikan profile paket normal yang tercatat pada layanan masih benar sebelum melakukan isolir.

Saat BilMan berhasil mengisolir, profile PPP Secret pada MikroTik dialihkan ke profile isolir, dan informasi profile normal disimpan agar dapat dipulihkan. Ketika pembayaran terkonfirmasi, proses pemulihan dapat mengembalikan profile normal. Jika pembayaran manual dicatat admin, pastikan status layanan juga telah disinkronkan ke router.

## Uji sebelum digunakan luas

1. Pilih satu pelanggan uji yang dapat dipulihkan dengan cepat.
2. Catat profile normal dan status awalnya di BilMan/MikroTik.
3. Lakukan isolir manual dan periksa profile PPP Secret pada router.
4. Pastikan pelanggan hanya dapat membuka portal/tujuan whitelist yang diharapkan.
5. Buka isolir, kemudian pastikan profile dan koneksi kembali normal.
6. Uji jadwal otomatis pada lingkungan yang sesuai sebelum mengaktifkannya untuk banyak pelanggan.

## Jika isolir tidak bekerja

| Gejala | Pemeriksaan |
| --- | --- |
| BilMan menunjukkan isolir, tetapi pelanggan tetap online normal | Periksa koneksi router, profile PPP Secret, dan apakah router menerima perubahan. Putuskan sesi aktif bila perlu agar profile baru berlaku pada sesi berikutnya. |
| Portal isolir tidak terbuka | Periksa IP pool/subnet, DNS, proxy/NAT/firewall, URL portal, dan address-list whitelist. Pastikan rule tidak tertutup rule lain. |
| Setelah bayar layanan belum pulih | Pastikan tagihan benar-benar berstatus lunas, router online, dan profile normal yang tersimpan masih ada. Periksa log aksi/sinkronisasi sebelum mengulang aksi. |
| Tombol aksi tidak tersedia | Periksa izin role untuk melihat/mengelola layanan PPPoE. |
| Status berubah tetapi MikroTik gagal diperbarui | Sambungkan router, periksa kredensial/izin API dan log, lalu ulangi aksi dari BilMan setelah penyebab koneksi diperbaiki. |

## Catatan operasional

- Jangan menerapkan konfigurasi ke semua router sekaligus tanpa meninjau tiap subnet dan rule yang sudah ada.
- Jangan memakai pool isolir yang tumpang tindih dengan pool pelanggan normal atau jaringan manajemen.
- Jangan menghapus profile isolir atau profile normal selama pelanggan masih memakai keduanya.
- Perubahan whitelist dapat membuka akses ke host yang tidak dimaksudkan. Masukkan hanya domain yang diperlukan.
- Untuk notifikasi Telegram saat PPPoE up/down, lihat [Script Event PPPoE, Hotspot, dan Telegram](/docs/script-event-pppoe-hotspot).
