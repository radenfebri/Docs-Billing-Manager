---
title: Logs dan Audit Aktivitas
deprecated: false
hidden: false
icon: fad fa-clipboard-list
metadata:
  title: Logs dan Audit Aktivitas BilMan
  description: Mencari log login dan aktivitas bisnis serta membaca konteks aktor, target, dan perangkat.
  keywords:
    - logs BilMan
    - audit aktivitas
    - log login
    - pencarian log
    - keamanan akun
---

Menu **Logs** membantu administrator menelusuri login dan aktivitas bisnis. Entri dapat memuat waktu, aktivitas, akun/target, alamat IP, user-agent/perangkat, serta aktor yang menjalankan tindakan.

## Mencari aktivitas

1. Pilih rentang **Dari Tanggal** dan **Sampai Tanggal** jika periode audit diketahui.
2. Pilih **Layanan/Kategori** untuk mempersempit jenis aktivitas jika filter tersedia pada role Anda.
3. Isi **Cari Logs** dengan nama/username/email akun, nama aktor, kata aktivitas, IP, atau informasi perangkat.
4. Cocokkan tanggal, aktor, target, ringkasan, alamat IP, dan perangkat.
5. Reset filter bila hasil yang diharapkan tidak ditemukan.

Pencarian teks mencakup informasi aktivitas dan identitas akun/aktor. Hasil memakai pagination; pastikan nomor halaman dan rentang tanggal tidak menutupi aktivitas yang dicari.

## Tingkat akses

Role yang memiliki `logs.view` dapat membuka log yang tersedia bagi pengguna tersebut. Permission `logs.full` memberi akses ke log penuh. Akun tanpa akses penuh dibatasi ke aktivitas login miliknya; pengaturan role tenant menentukan permission yang diperoleh setiap pengguna.

Batasi `logs.full` kepada personel yang melakukan audit. Log dapat menampilkan alamat IP, informasi perangkat, serta metadata tindakan.

## Membaca dan menindaklanjuti log

- **Waktu** menunjukkan waktu kejadian yang tersimpan di BilMan.
- **Aktivitas** menjelaskan tipe tindakan dan biasanya memuat ringkasan atau target.
- **Akun** adalah pengguna yang terkait dengan aktivitas; **Aktor** menunjukkan pengguna yang menjalankan tindakan jika berbeda.
- **IP publik** dan **Perangkat** memberi konteks, bukan bukti tunggal identitas.
- Perubahan pembayaran, role, akun, gateway, router, atau sesi perlu dicocokkan dengan status aktual pada modul terkait.

Jika ada aktivitas yang tidak dikenal, cabut sesi yang tidak dikenal, ganti password, periksa role/permission, dan tinjau rentang waktu yang lebih luas. Simpan ID transaksi atau target yang relevan, tetapi jangan menyalin token, password, secret, atau QR login ke laporan.

Data log dibersihkan otomatis setelah **2 bulan** secara default. Rentang retensi dapat berbeda jika konfigurasi tenant diubah. Ekspor/catat hasil audit yang diperlukan sebelum melewati masa simpan, dengan tetap melindungi data pribadi.
