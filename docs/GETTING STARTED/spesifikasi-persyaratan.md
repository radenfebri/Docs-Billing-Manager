---
title: Persiapan Tenant
deprecated: false
hidden: false
icon: fad fa-clipboard-check
metadata:
  title: Persiapan Tenant BilMan
  description: Hal yang perlu disiapkan tenant sebelum mengoperasikan BilMan.
  keywords:
    - persiapan tenant
    - router MikroTik
    - akun BilMan
---

Gunakan daftar ini sebelum mulai memasukkan pelanggan atau membuat tagihan. Detail menu dapat berbeda sesuai paket dan izin akun.

## Yang perlu disiapkan

1. **Akun tenant aktif.** Pastikan administrator tenant sudah memberi peran dan izin yang diperlukan. Peran menentukan kelompok tugas; izin menentukan halaman atau tindakan yang dapat digunakan.
2. **Akses internet dan browser terbaru.** Gunakan koneksi tepercaya, terutama saat mengelola data pelanggan atau pengaturan pembayaran.
3. **Informasi usaha.** Siapkan nama usaha, kontak, alamat, logo (jika digunakan), mata uang, zona waktu, serta pengaturan pajak yang berlaku.
4. **Akses router.** Siapkan alamat IP atau nama host, port API, nama pengguna, dan kata sandi khusus untuk BilMan. Server tempat BilMan berjalan harus dapat terhubung ke router.
5. **Data layanan.** Siapkan nama paket, harga, profil PPPoE/Hotspot, kode billing, tanggal mulai layanan, dan data pelanggan.
6. **Penyedia pesan atau pembayaran.** Siapkan kunci akses dari penyedia jika fitur WhatsApp atau pembayaran online akan digunakan. Jangan menaruh kunci tersebut di dokumen atau mengirimkannya lewat group umum.

## Keamanan koneksi router

Layanan API router tidak boleh dibuka bebas ke internet. Minta administrator jaringan membatasi koneksi hanya dari server tenant atau gunakan jaringan privat/VPN. Buat akun router khusus dengan izin minimum, simpan rahasianya di pengaturan BilMan, dan ganti nama pengguna/kata sandi jika pernah dibagikan.

BilMan dapat memakai port API yang dikonfigurasi tenant. Pastikan port, firewall, rute jaringan, dan kredensial sama-sama benar; port terbuka saja tidak menjamin router bisa tersambung.

## Sebelum impor atau membuat tagihan

- Cocokkan kolom dan format CSV dengan template yang diunduh dari halaman BilMan.
- Hindari menjalankan impor berulang sebelum status proses sebelumnya selesai diperiksa.
- Pastikan profil dan router yang dipilih benar.
- Periksa periode, nominal, pajak, dan tanggal jatuh tempo pada beberapa data terlebih dahulu.
- Buat backup tenant sesuai prosedur yang tersedia sebelum perubahan massal.

## Pemeriksaan singkat

| Pemeriksaan | Hasil yang diharapkan |
| --- | --- |
| Masuk ke BilMan | Dashboard terbuka dan akun memiliki menu yang diperlukan. |
| Status router | Router terhubung sebelum operasi yang mengubah konfigurasi router. |
| Profil layanan | Profil pada BilMan sesuai dengan profil yang tersedia pada router. |
| Periode tagihan | Bulan dan zona waktu sesuai dengan proses penagihan tenant. |
| Notifikasi | Uji satu pesan ke nomor yang dikelola tenant sebelum mengirim massal. |

