---
title: Cadangan dan Pemulihan Data
deprecated: false
hidden: false
icon: fad fa-database
metadata:
  title: Backup dan Pemulihan Database BilMan
  description: >-
    Mengunduh backup tenant, mengirim backup ke Telegram, dan menyiapkan
    pemulihan dengan aman.
  keywords:
    - backup database
    - pemulihan data
    - unduh cadangan SQL
    - backup Telegram
    - backup MikroTik
---
Menu **Backup Database** menyediakan unduhan cadangan SQL, pengiriman cadangan otomatis ke Telegram, dan pengaturan cadangan MikroTik. File cadangan berisi data penting tenant dan harus dijaga kerahasiaannya.

## Mengunduh cadangan secara manual

1. Pastikan akun Anda memiliki izin `settings_database_backup.download` untuk mengunduh cadangan.
2. Buka **Pengaturan → Backup Database** dan pilih ekspor database untuk mengunduh salinannya.
3. Simpan file `.sql` pada lokasi aman yang aksesnya dibatasi.
4. Catat tanggal, nama tenant/database, dan versi aplikasi yang membuat backup.
5. Simpan salinan kedua di lokasi terpisah dari server produksi.

Fitur ekspor database BilMan saat ini mendukung MySQL/MariaDB. Jaga file hasil unduhan sebagai data rahasia karena dapat memuat data pelanggan, transaksi, akun, dan pengaturan tenant.

## Backup otomatis ke Telegram

1. Siapkan Group Bot dan ID group privat pada [Pengaturan Telegram](/docs/telegram).
2. Buka pengaturan Backup Database.
3. Aktifkan frekuensi yang diinginkan: harian (03.00), mingguan (Senin 03.00), bulanan (hari terakhir bulan, 03.00), atau tahunan (hari terakhir Desember, 03.00).
4. Simpan dan gunakan **Test Telegram** untuk memastikan file sampai ke group.
5. Pastikan file dapat diunduh, lalu simpan salinan penting di lokasi lain yang terpisah.

Pengaturan jadwal memerlukan `settings_database_backup.auto`. Pengujian memerlukan `settings_database_backup.test`. Pastikan group backup privat dan anggotanya memang boleh mengakses data tenant.

## Backup MikroTik

Cadangan router diatur untuk setiap router dari halaman yang sama dan hanya dapat disiapkan saat router tersambung. Pengaturan memakai alamat router, port, lokasi folder, dan frekuensi SFTP. SFTP adalah cara mengirim file melalui koneksi terenkripsi. BilMan menolak lokasi folder yang berisi `..`. Gunakan akun dan folder khusus, batasi aksesnya, lalu uji pengiriman pada router yang dipilih.

## Pemulihan database

Pemulihan database dapat mengganti data aktif dan hanya boleh dilakukan oleh Superadmin. Form pemulihan menerima file `.sql` sampai 100 MB. Sebelum menjalankan pemulihan:

1. Unduh cadangan terbaru dari database tujuan jika database masih dapat dibaca.
2. Pastikan file berasal dari tenant dan database yang benar, serta cocok dengan rencana pemulihan.
3. Pastikan file lengkap dan dapat dibaca. Jangan menjalankan file SQL yang tidak diketahui sumbernya.
4. Jalankan pemulihan saat aplikasi berada dalam mode pemeliharaan (maintenance) agar transaksi baru tidak masuk di tengah proses.
5. Siapkan cara untuk mengembalikan keadaan sebelumnya jika pemulihan gagal, dan pastikan petugas memahami dampaknya terhadap data setelah tanggal cadangan.
6. Setelah pemulihan, periksa tabel penting, jumlah data, login, izin, tagihan, pembayaran, pembukuan, router, dan integrasi.

Pemulihan dari cadangan mengubah data aktif dan dapat mengganti data yang dibuat setelah tanggal cadangan. Jangan memulihkan hanya karena halaman tampak kosong. Pastikan dahulu database yang dipakai aplikasi, koneksi, serta file cadangan yang dipilih.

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
  C -->|Ya| D[Unduh salinan keadaan saat ini]
  C -->|Tidak| E[Salin backup terakhir tanpa mengubah file asal]
  D --> F[Verifikasi tenant, database, waktu backup, dan kelengkapan]
  E --> F
  F --> G[Administrator server menilai error storage]
  G --> H[Pulihkan backup yang cocok jika diperlukan]
  H --> I[Verifikasi login, transaksi, pembukuan, dan integrasi]
```