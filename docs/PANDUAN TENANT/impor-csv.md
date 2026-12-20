---
title: Impor dan Ekspor CSV
deprecated: false
hidden: false
icon: fad fa-file-csv
metadata:
  title: Impor dan Ekspor CSV BilMan
  description: Memilih template CSV yang tepat untuk pelanggan PPPoE, profil router, pool, dan voucher.
  keywords:
    - CSV
    - impor
    - ekspor
    - PPPoE
    - IP Pool
    - Hotspot
---

BilMan memiliki alur CSV yang berbeda untuk pelanggan PPPoE dan data router. Unduh template dari menu terkait setiap kali akan melakukan impor; jangan memakai template dari halaman yang berbeda.

| Jenis data | Halaman/alur | Batas file | Catatan |
| --- | --- | ---: | --- |
| Pelanggan/layanan PPPoE | Menu CSV pada halaman PPPoE | 5 MB | Impor dapat diproses di latar belakang dan memerlukan router terhubung untuk mengubah akun router. |
| Profil PPPoE | Router Data CSV | 20 MB | Gunakan template profil PPPoE. |
| Profil Hotspot | Router Data CSV | 20 MB | Gunakan template profil Hotspot. |
| Akun/voucher Hotspot | Router Data CSV atau menu voucher yang tersedia | 20 MB untuk Router Data CSV | Cocokkan profil dan router tujuan. |
| IP Pool | Router Data CSV | 20 MB | Periksa nama pool dan router tujuan. |

Daftar jenis impor yang tampil dapat berbeda sesuai izin pengguna dan versi tenant. Batas ukuran mengikuti validasi aplikasi saat ini.

## Alur aman

```mermaid
flowchart TD
  A[Pilih menu data yang benar] --> B[Unduh template terkini]
  B --> C[Isi kolom tanpa mengubah header]
  C --> D[Periksa duplikat, profil, dan router]
  D --> E[Unggah CSV]
  E --> F[Tunggu proses selesai]
  F --> G{Ada baris gagal?}
  G -->|Tidak| H[Periksa hasil di halaman data]
  G -->|Ya| I[Unduh/catat error, perbaiki baris]
  I --> E
```

## Tips

- Simpan file sebagai CSV sesuai format yang diunduh dari BilMan.
- Jangan menghapus atau mengganti nama header kolom.
- Periksa encoding, koma pemisah, dan format angka/tanggal.
- Impor data dalam beberapa kelompok yang mudah diperiksa, terutama jika jumlahnya besar.
- Jangan unggah ulang saat proses sebelumnya masih berjalan.
- Simpan salinan file asli dengan aman agar dapat digunakan jika perlu memperbaiki hasil impor.

