---
title: Logs dan Audit Aktivitas
deprecated: false
hidden: false
icon: fad fa-clipboard-list
metadata:
  title: Logs dan Audit Aktivitas BilMan
  description: >-
    Mencari log login dan aktivitas bisnis serta membaca konteks aktor, target,
    dan perangkat.
  keywords:
    - logs BilMan
    - audit aktivitas
    - log login
    - pencarian log
    - keamanan akun
---
Menu \*\*Logs\*\* membantu administrator menelusuri login dan aktivitas bisnis. Entri dapat memuat waktu, aktivitas, akun atau sasaran, alamat IP, informasi browser/perangkat, serta nama pengguna yang menjalankan tindakan. Informasi browser/perangkat (user-agent) membantu mengenali jenis aplikasi yang dipakai, tetapi bukan bukti pasti identitas seseorang.<br /><br />## Mencari aktivitas<br /><br />1. Pilih rentang \*\*Dari Tanggal\*\* dan \*\*Sampai Tanggal\*\* jika periode audit diketahui.<br />2. Pilih \*\*Layanan/Kategori\*\* untuk mempersempit jenis aktivitas jika filter tersedia bagi peran akun Anda.<br />3. Isi \*\*Cari Logs\*\* dengan nama/username/email akun, nama aktor, kata aktivitas, IP, atau informasi perangkat.<br />4. Cocokkan tanggal, aktor, target, ringkasan, alamat IP, dan perangkat.<br />5. Reset filter bila hasil yang diharapkan tidak ditemukan.<br /><br />Pencarian teks mencakup informasi aktivitas dan identitas akun/pelaku. Hasil dibagi ke beberapa halaman. Periksa nomor halaman dan rentang tanggal agar aktivitas yang dicari tidak terlewat.<br /><br />## Tingkat akses<br /><br />Pengguna dengan izin \`logs.view\` dapat membuka log yang tersedia untuk akunnya. Izin \`logs.full\` memberi akses ke seluruh log. Akun tanpa izin penuh hanya dapat melihat aktivitas login miliknya. Administrator tenant mengatur izin melalui peran pengguna.<br /><br />Batasi \`logs.full\` kepada personel yang melakukan audit. Log dapat menampilkan alamat IP, informasi perangkat, serta metadata tindakan.<br /><br />## Membaca dan menindaklanjuti log<br /><br />- \*\*Waktu\*\* menunjukkan waktu kejadian yang tersimpan di BilMan.<br />- \*\*Aktivitas\*\* menjelaskan tipe tindakan dan biasanya memuat ringkasan atau target.<br />- \*\*Akun\*\* adalah pengguna yang terkait dengan aktivitas; \*\*Aktor\*\* menunjukkan pengguna yang menjalankan tindakan jika berbeda.<br />- \*\*IP publik\*\* dan \*\*Perangkat\*\* memberi konteks, bukan bukti tunggal identitas.<br />- Perubahan pembayaran, peran, akun, penyedia pembayaran, router, atau sesi perlu dicocokkan dengan status terbaru pada halaman terkait.<br /><br />Jika ada aktivitas yang tidak dikenal, cabut sesi yang tidak dikenal, ganti kata sandi, periksa peran dan izinnya, lalu tinjau rentang waktu yang lebih luas. Simpan ID transaksi atau sasaran yang relevan, tetapi jangan menyalin token, kata sandi, kunci rahasia, atau QR login ke laporan.<br /><br />Secara bawaan, data log dibersihkan otomatis setelah \*\*2 bulan\*\*. Masa penyimpanan dapat berbeda jika pengaturan tenant diubah. Unduh atau catat hasil pemeriksaan yang diperlukan sebelum data dibersihkan, dan tetap lindungi data pribadi.
