---
title: Jadwal Tagihan, Pengingat, dan Isolir
deprecated: false
hidden: false
icon: fad fa-calendar-check
metadata:
  title: Jadwal Tagihan, Pengingat, dan Isolir BilMan
  description: >-
    Memahami pengaturan H- dan H+ untuk pembuatan tagihan, notifikasi, dan
    isolir tenant.
  keywords:
    - H- tagihan
    - H+ notifikasi
    - auto isolir
    - jatuh tempo
---
Pengaturan jadwal berada pada pengaturan tagihan tenant. **H** berarti tanggal jatuh tempo; **H-** berarti beberapa hari sebelum tanggal tersebut; **H+** berarti beberapa hari sesudahnya. Jadwal pengingat dan isolir dapat diatur terpisah.

| Pengaturan | Pilihan saat ini | Arti |
| --- | --- | --- |
| Auto Reset Tagih | H-1, H-3, H-5, H-7, H-10, H-15 | Mengatur kapan status layanan lunas disiapkan kembali sebagai belum bayar untuk siklus berikutnya. Sesuaikan waktunya dengan cara tenant menagih. |
| Peringatan jatuh tempo | H-30 sampai H-1, H, atau H+1 sampai H+30 | Mengatur hari pengingat dikirim relatif terhadap jatuh tempo. Nilai H+ mengirim pengingat sesudah jatuh tempo. |
| Hari Auto Isolir | H atau H+1 sampai H+30 | Mengatur jatuh tempo isolir otomatis untuk tagihan belum lunas, jika auto-isolir aktif pada layanan. |
| Jam jadwal | Opsi jam yang tampil di pengaturan | Menentukan waktu proses terkait berjalan. Pengingat dan isolir dapat memiliki jam berbeda. |

### Contoh

Jika jatuh tempo pada tanggal 15 dan pengingat diatur ke **H+3**, pengingat dijadwalkan tiga hari setelah tanggal 15. Jika auto-isolir diatur ke **H+3**, layanan yang masih memenuhi syarat masuk jadwal isolir tiga hari setelah jatuh tempo, sesuai jam proses tenant. Atur kedua pilihan secara terpisah.

```mermaid
flowchart LR
  A[H-3: sebelum jatuh tempo] --> B[H: jatuh tempo]
  B --> C[H+1: satu hari sesudah]
  C --> D[H+3: tiga hari sesudah]
```

## Sebelum mengaktifkan

- Pastikan zona waktu dan jam proses sesuai lokasi tenant.
- Konfirmasi hari pengingat kepada pelanggan dan sesuaikan dengan kebijakan tenant.
- Pastikan nomor pelanggan benar dan layanan WhatsApp siap jika pengingat dikirim lewat WhatsApp.
- Uji pada sejumlah kecil layanan terlebih dahulu dan tinjau log/status tagihan.
- Perhatikan bahwa layanan dapat memiliki opsi **Auto Isolir** sendiri; pengaturan global jadwal bukan berarti semua layanan otomatis ikut.
- Periksa pengecualian tagihan, pembayaran lunas, serta status router sebelum mengandalkan otomatisasi.