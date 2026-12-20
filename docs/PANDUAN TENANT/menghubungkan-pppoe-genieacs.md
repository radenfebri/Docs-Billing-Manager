---
title: Menghubungkan PPPoE dengan GenieACS
deprecated: false
hidden: false
icon: fad fa-link
metadata:
  title: Menghubungkan PPPoE dengan GenieACS BilMan
  description: Memasangkan layanan PPPoE tenant dengan perangkat ONT/ONU pada GenieACS.
  keywords:
    - PPPoE GenieACS
    - mapping ONT
    - akun PPP
    - kode billing
    - GenieACS device
---

BilMan mencocokkan layanan PPPoE dengan perangkat GenieACS menggunakan tag kode billing dan akun PPP yang terbaca dari perangkat. Pencocokan yang benar memudahkan teknisi membuka perangkat yang terkait dengan pelanggan dari halaman layanan.

## Prasyarat

- Router MikroTik sudah tersimpan dan bisa dijangkau dari BilMan.
- Server GenieACS memakai Base URL NBI API yang benar dan sudah diuji.
- Data router yang dipilih pada pengaturan server GenieACS mengacu ke router layanan pelanggan yang sama.
- Perangkat sudah mengirim data ke GenieACS dan pernah disinkronkan ke BilMan.
- Layanan PPPoE memiliki username dan kode billing yang benar.

GenieACS pada form BilMan harus memakai alamat NBI API, umumnya port **7557**, bukan alamat UI. Isi Base URL saja; jangan menambahkan `/devices`. Pilihan autentikasi yang tersedia adalah tanpa autentikasi, Basic Auth, atau Bearer Token sesuai konfigurasi GenieACS.

## Alur pemasangan

1. Buka **GenieACS → Server GenieACS** dan buat/ubah server.
2. Pilih router yang digunakan layanan PPPoE, isi Base URL dan tipe autentikasi, lalu simpan.
3. Jalankan **Refresh/Sync** dan pastikan daftar perangkat berhasil dimuat.
4. Buka **Devices**, cari perangkat dari serial number, nama modem, atau akun PPP.
5. Pastikan perangkat berada di server dan router yang benar. Buka **Edit**.
6. Pada pemilihan layanan PPPoE, cari berdasarkan kode billing, nama pelanggan, atau username; pilih layanan yang tepat.
7. Simpan. BilMan menggunakan kode billing layanan sebagai tag pada perangkat GenieACS. Bila data WAN PPP tersedia, akun PPP yang cocok juga dapat digunakan untuk pencocokan.
8. Kembali ke detail perangkat dan layanan PPPoE. Pastikan serial, akun PPP, dan pelanggan saling cocok.

```mermaid
flowchart LR
  A[Daftarkan router di BilMan] --> B[Tambahkan server GenieACS dan pilih router sama]
  B --> C[Uji dan sinkronkan perangkat]
  C --> D[Pilih perangkat berdasarkan serial]
  D --> E[Pilih layanan PPPoE yang benar]
  E --> F[BilMan menulis tag kode billing]
  F --> G[Verifikasi akun PPP dan pelanggan]
```

## Cara BilMan mencocokkan data

| Data perangkat | Data layanan | Kegunaan |
| --- | --- | --- |
| Tag kode billing, termasuk bentuk `billing:<kode>` | `billing_code` PPPoE | Dicoba lebih dahulu untuk pencocokan. Router yang sama diprioritaskan. |
| Akun PPP/username dari data GenieACS | `username` PPPoE | Digunakan sebagai pencocokan berikutnya; router yang sama harus cocok. |

Perangkat dapat menampilkan akun PPP kosong jika GenieACS belum mengirim parameter WAN PPP atau model ONT menaruh datanya di jalur parameter lain. Dalam kondisi itu, pilih layanan dari form edit agar BilMan menyimpan tag kode billing yang benar.

## Memeriksa perangkat yang salah terhubung

Jika halaman PPPoE membuka ONT yang bukan milik pelanggan:

1. Bandingkan username PPP, kode billing, serial number, router, dan wilayah.
2. Periksa tag perangkat GenieACS. Hapus tag kode billing lama yang salah dan pilih ulang layanan yang benar melalui form edit.
3. Pastikan username PPP pada data ONT sama dengan username layanan. Jangan mengganti username di MikroTik hanya untuk memaksa pencocokan.
4. Simpan dan sinkronkan perangkat, kemudian buka kembali detail PPPoE.
5. Jika tetap salah, hentikan aksi jaringan pada perangkat tersebut dan minta admin meninjau daftar layanan/router yang mempunyai username atau kode billing yang sama.

## Pemecahan masalah koneksi GenieACS

| Gejala | Pemeriksaan |
| --- | --- |
| HTTP 401/403 | Base URL harus menuju NBI API, bukan UI; periksa user/password atau Bearer Token. |
| HTTP 405 | Hapus akhiran `/devices` dan gunakan Base URL API. |
| HTTP 429 | Tunggu pembatasan mereda. Periksa waktu sinkronisasi dan hindari menekan Sync/Summon berulang. |
| Data lama | Lihat waktu **Sync Terakhir** dan **Last Inform**. Sync memperbarui cache BilMan; perangkat perlu menghubungi GenieACS agar nilai aktual masuk. |
| Device tidak ditemukan | Pastikan serial benar, server aktif, router mapping sesuai, dan perangkat sudah mengirim inform ke GenieACS. |
| Akun PPP tidak cocok | Periksa username WAN PPP dan pilih layanan manual melalui form edit agar tag kode billing dipasang. |

**Summon** meminta perangkat berkomunikasi kembali dengan GenieACS. **Reboot** memulai ulang ONT dan dapat memutus internet sementara. Pastikan serial dan pelanggan benar sebelum memakai kedua aksi.
