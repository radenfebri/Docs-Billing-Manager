---
title: Sesi PPPoE dan Hotspot Aktif
deprecated: false
hidden: false
icon: fad fa-users-viewfinder
metadata:
  title: Sesi PPPoE dan Hotspot Aktif BilMan
  description: Melihat sesi aktif pada router dan memahami aksi restart atau putus sesi.
  keywords:
    - sesi aktif
    - PPPoE aktif
    - Hotspot aktif
    - restart
---

Menu **Active** menampilkan sesi PPPoE dan Hotspot yang diketahui dari router. Jika router tidak tersambung, hasil bisa tidak tersedia atau tidak terbaru. Pastikan router dan filter yang dipilih benar.

## Memeriksa sesi

1. Buka **Active → PPPoE** atau **Active → Hotspot**.
2. Pilih router bila tenant memiliki beberapa router.
3. Cari username pelanggan dan periksa waktu/kondisi sesi.
4. Bandingkan dengan status layanan di halaman PPPoE atau voucher sebelum melakukan aksi.

## Aksi sesi

- **Restart PPPoE** meminta router memulai ulang sesi akun yang dipilih; pelanggan dapat mengalami koneksi ulang sesaat.
- **Disconnect Hotspot** memutus sesi Hotspot yang dipilih; pengguna dapat login kembali sesuai profil dan voucher.

Gunakan aksi ini hanya untuk sesi yang benar. Perintah dikirim ke router; periksa status setelah proses selesai dan jangan menekan berulang bila hasil belum kembali.

```mermaid
flowchart LR
  A[Pilih jenis sesi] --> B[Pilih router dan cari username]
  B --> C[Periksa pelanggan dan sesi]
  C --> D{Aksi diperlukan?}
  D -->|Tidak| E[Tutup tanpa perubahan]
  D -->|Restart PPPoE| F[Konfirmasi restart]
  D -->|Disconnect Hotspot| G[Konfirmasi putus sesi]
  F --> H[Periksa sesi setelah tindakan]
  G --> H
```

