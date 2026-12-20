---
title: GenieACS dan Nilai Redaman
deprecated: false
hidden: false
icon: fad fa-signal
metadata:
  title: GenieACS dan Nilai Redaman BilMan
  description: Memahami status perangkat GenieACS dan indikator RX pada tabel perangkat.
  keywords:
    - GenieACS
    - ONT
    - modem
    - redaman
    - RX dBm
---

Halaman GenieACS menampilkan data perangkat yang diterima dari server GenieACS dan salinan terakhir yang disimpan BilMan. Gunakan **Sync** untuk meminta pembaruan. Jika server GenieACS atau perangkat belum mengirim data, sebagian nilai dapat kosong atau belum terbaru.

## Membuka dan mencari perangkat

1. Buka **GenieACS → Devices** dan periksa ringkasan status serta waktu sinkronisasi terakhir.
2. Tekan **Sync** untuk meminta data terbaru, lalu gunakan pencarian atau filter server, status, dan PON.
3. Pilih perangkat yang benar berdasarkan server, serial number, dan akun PPP sebelum membuka detail atau menjalankan aksi.

## Membaca nilai RX

BilMan menampilkan RX dalam dBm dan memberi warna sebagai petunjuk pemeriksaan. Ambang berikut adalah label yang digunakan tabel BilMan saat ini:

| RX | Indikator | Arti pada BilMan |
| ---: | --- | --- |
| `-18` sampai `-7 dBm` (termasuk batas) | Hijau | Redaman normal. |
| `-24 dBm` sampai kurang dari `-18 dBm`, atau di atas `-7` sampai kurang dari `-3 dBm` | Kuning | Perlu diperiksa: sinyal mulai lemah atau terlalu kuat. |
| Di bawah `-24 dBm` | Merah | Sinyal sangat lemah; perlu pemeriksaan jalur optik/perangkat. |
| `-3 dBm` atau lebih tinggi, termasuk nilai positif | Abu-abu | Sinyal sangat kuat; perlu pemeriksaan segera. |
| Tidak ada angka RX yang valid | Netral | Redaman belum terbaca. |

Tooltip pada indikator menjelaskan kategori. Contohnya, `+1 dBm` masuk kategori sinyal sangat kuat, bukan kategori hijau. Nilai warna adalah alat bantu triase, bukan pengganti batas teknis ONT/OLT dan standar jaringan yang digunakan tenant. Konfirmasikan hasil dengan perangkat dan desain optik setempat.

```mermaid
flowchart LR
  A[Data GenieACS dan RX] --> B{RX terbaca?}
  B -->|Tidak| C[Belum terbaca]
  B -->|Ya| D{Bandingkan dengan ambang BilMan}
  D --> E[Hijau: normal]
  D --> F[Kuning: periksa]
  D --> G[Merah: sangat lemah]
  D --> H[Abu-abu: terlalu kuat]
```

## Saat data tidak sesuai

Periksa waktu sinkronisasi, serial number, akun PPP, status perangkat, dan server GenieACS yang dipilih. Jika nilai RX meragukan, cocokkan dengan data ONT/OLT atau pengukuran teknisi sebelum melakukan tindakan jaringan.

Jika PPPoE pelanggan belum terhubung dengan perangkat, cocokkan username PPP dan kode billing, lalu gunakan pemilihan layanan PPPoE pada form edit perangkat. Panduan rinci tersedia pada [Menghubungkan PPPoE dengan GenieACS](/docs/menghubungkan-pppoe-genieacs).

## Alur server dan perangkat

Pada **Server GenieACS**, pengguna dengan izin dapat menambah atau mengubah nama server, router, alamat dasar NBI API, jenis login, dan kredensial. Gunakan alamat yang diberikan administrator GenieACS. Simpan lalu pilih **Refresh** untuk memeriksa koneksi. Jangan menaruh kredensial GenieACS dalam catatan umum.

```mermaid
flowchart TD
  A[Pastikan server GenieACS terdaftar] --> B[Sync daftar perangkat]
  B --> C[Cari serial, akun PPP, PON, atau RX]
  C --> D{Tindakan yang diperlukan}
  D -->|Periksa detail| E[Buka detail perangkat]
  D -->|Perbarui data perangkat| F[Edit data/tag atau relasi PPPoE]
  D -->|Minta kontak ulang| G[Summon perangkat]
  D -->|Mulai ulang ONT| H[Reboot perangkat]
  E --> I[Periksa hasil dan waktu update]
  F --> I
  G --> I
  H --> I
```

**Summon** meminta perangkat berkomunikasi kembali dengan GenieACS; tindakan ini bukan pengganti pemeriksaan koneksi fisik. **Reboot** memulai ulang ONT dan dapat memutus layanan sementara. Gunakan hanya setelah memastikan serial/perangkat yang dipilih benar.

Jika server menjawab **429**, permintaan sedang dibatasi. Tunggu sebentar, periksa status/waktu sinkronisasi, lalu coba sekali lagi bila diperlukan. Hindari klik berulang karena dapat memperpanjang pembatasan.

