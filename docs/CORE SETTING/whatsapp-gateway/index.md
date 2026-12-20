---
title: WhatsApp Gateway
deprecated: false
hidden: false
icon: fab fa-whatsapp
metadata:
  robots: index
---
WhatsApp Gateway menghubungkan BilMan dengan satu penyedia WhatsApp yang dipakai tenant. Setelah mengisi kunci akses, kirim satu pesan uji terlebih dahulu. Pengiriman otomatis hanya berjalan jika fitur, jadwal, nomor penerima, dan kondisi tagihan sudah diatur dengan benar.

Pilih panduan sesuai penyedia WhatsApp yang digunakan tenant.

<Grid columns="3" gapX="30px" gapY="30px" paddingY="1.5em" style={{ gridTemplateColumns: 'repeat(auto-fit, minmax(200px, 1fr))' }}>

  <CoolTile header="Wapisender" href="/docs/wapisender" icon="fa-duotone fa-solid fa-paper-plane" text="API Key dan Device Key. Situs penyedia: wapisender.id" />

  <CoolTile header="Wablas" href="/docs/wablas" icon="fa-duotone fa-solid fa-comments" text="Alamat server, Secret Key, dan Token. Situs penyedia: wablas.com" />

  <CoolTile header="Fonnte" href="/docs/fonnte" icon="fa-duotone fa-solid fa-message" text="Token pengirim. Situs penyedia: fonnte.com" />

</Grid>

<br />

```mermaid
flowchart LR
  A[Atur layanan penyedia] --> B[Uji satu pesan]
  B --> C{Pesan diterima?}
  C -->|Ya| D[Atur template dan penerima]
  C -->|Tidak| E[Periksa kredensial, koneksi, dan log]
  E --> B
  D --> F[Aktifkan notifikasi sesuai jadwal tenant]
```

Rahasiakan token, Secret Key, API Key, dan Device Key. Jangan masukkan kredensial ke screenshot atau repository.
