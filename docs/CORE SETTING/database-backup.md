---
title: Backup dan Pemulihan Data
deprecated: false
hidden: false
icon: fad fa-database
metadata:
  title: Backup dan Pemulihan Database BilMan
  description: Mengunduh backup tenant, mengirim backup ke Telegram, dan menyiapkan pemulihan dengan aman.
  keywords:
    - backup database
    - pemulihan data
    - export SQL
    - backup Telegram
    - backup MikroTik
---

Menu **Backup Database** menyediakan export SQL, pengiriman backup otomatis ke Telegram, dan pengaturan backup MikroTik. Backup berisi data penting tenant dan perlu diperlakukan sebagai data rahasia.

## Export manual

1. Pastikan Anda memiliki permission `settings_database_backup.download`.
2. Buka **Pengaturan → Backup Database** dan pilih export database.
3. Simpan file `.sql` pada lokasi aman yang aksesnya dibatasi.
4. Catat tanggal, nama tenant/database, dan versi aplikasi yang membuat backup.
5. Simpan salinan kedua di lokasi terpisah dari server produksi.

Export database BilMan saat ini mendukung MySQL/MariaDB. Simpan file backup sebagai data sensitif: file dapat berisi data pelanggan, transaksi, akun, dan konfigurasi tenant.

## Backup otomatis ke Telegram

1. Siapkan Group Bot dan ID group privat pada [Pengaturan Telegram](/docs/telegram).
2. Buka pengaturan Backup Database.
3. Aktifkan frekuensi yang diinginkan: harian (03.00), mingguan (Senin 03.00), bulanan (hari terakhir bulan, 03.00), atau tahunan (hari terakhir Desember, 03.00).
4. Simpan dan gunakan **Test Telegram** untuk memastikan file sampai ke group.
5. Pastikan file dapat diunduh, lalu simpan salinan penting di lokasi lain yang terpisah.

Pengaturan jadwal memerlukan `settings_database_backup.auto`. Pengujian memerlukan `settings_database_backup.test`. Pastikan group backup privat dan anggotanya memang boleh mengakses data tenant.

## Backup MikroTik

Backup router diatur per router dari halaman yang sama dan hanya dapat disiapkan saat router tersambung. Pengaturan memakai host, port, dan path SFTP serta frekuensi. Validasi BilMan menolak path yang berisi `..`. Gunakan akun dan direktori SFTP khusus, batasi akses folder, dan uji transfer pada router yang dipilih.

## Pemulihan database

Import database bersifat sensitif dan hanya dapat dilakukan oleh Superadmin. Endpoint menerima file `.sql` sampai 100 MB. Sebelum mengimpor:

1. Buat export terbaru dari database target jika database masih dapat dibaca.
2. Pastikan file berasal dari tenant dan database yang benar, serta cocok dengan rencana pemulihan.
3. Pastikan file lengkap dan dapat dibaca. Jangan menjalankan file SQL yang tidak diketahui sumbernya.
4. Jadwalkan pemulihan saat aplikasi berada dalam maintenance agar transaksi baru tidak masuk di tengah proses.
5. Pastikan ada rencana pemulihan/rollback dan petugas yang memahami dampak terhadap data setelah tanggal backup.
6. Setelah import, periksa tabel penting, jumlah data, login, permission, tagihan, pembayaran, pembukuan, router, dan integrasi.

Import backup mengubah data aktif dan dapat mengganti atau menimpa data yang dibuat setelah waktu backup. Jangan mengimpor hanya karena tampilan kosong sebelum memastikan database, koneksi, dan file backup yang dipilih.

## Jika database menampilkan error InnoDB/tablespace

Pesan seperti **Tablespace is missing** menunjukkan masalah penyimpanan InnoDB. Ini berbeda dari tabel yang sekadar belum dibuat oleh migration. Sebelum tindakan pemulihan:

- jangan salin file `.ibd` atau `.frm` dari tenant lain;
- jangan mengubah engine tabel atau menjalankan `DROP TABLE` tanpa backup yang sudah diverifikasi;
- jangan menandai migration selesai atau menganggap `migrate` memperbaiki tablespace yang rusak;
- minta administrator server memeriksa error log database dan kondisi storage;
- pulihkan dari backup konsisten yang benar untuk tenant/database tersebut jika diperlukan.

Pastikan kembali bahwa aplikasi menunjuk database yang sama dengan database yang sedang diperiksa pada panel/database client.

```mermaid
flowchart TD
  A[Data database bermasalah] --> B[Hentikan perubahan tulis yang berisiko]
  B --> C{Database masih bisa dibaca?}
  C -->|Ya| D[Export keadaan saat ini]
  C -->|Tidak| E[Salin backup terakhir tanpa mengubah file asal]
  D --> F[Verifikasi tenant, database, waktu backup, dan kelengkapan]
  E --> F
  F --> G[Administrator server menilai error storage]
  G --> H[Pulihkan backup yang cocok jika diperlukan]
  H --> I[Verifikasi login, transaksi, pembukuan, dan integrasi]
```
