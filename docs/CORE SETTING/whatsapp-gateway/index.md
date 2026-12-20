---
title: WhatsApp Gateway
deprecated: false
hidden: false
icon: fab fa-whatsapp
metadata:
  robots: index
---
WhatsApp Gateway menghubungkan BilMan dengan satu provider WhatsApp tenant. Setelah mengisi kredensial, uji pesan terlebih dahulu. Pengiriman otomatis hanya berjalan jika fitur, jadwal, nomor penerima, dan kondisi tagihan yang sesuai telah diatur.

Pilih panduan sesuai provider yang Anda gunakan.

<Grid columns="3" gapX="30px" gapY="30px" paddingY="1.5em" style={{ gridTemplateColumns: 'repeat(auto-fit, minmax(200px, 1fr))' }}>

  <CoolTile header="Wapisender" href="/main/docs/whatsapp-gateway-wapisender" icon="fa-duotone fa-solid fa-paper-plane" text="Base URL, API Key, dan Device Key. Website: wapisender.id" />

  <CoolTile header="Wablas" href="/main/docs/whatsapp-gateway-wablas" icon="fa-duotone fa-solid fa-comments" text="Base URL server, Secret Key, dan Token. Website: wablas.com" />

  <CoolTile header="Fonnte" href="/main/docs/whatsapp-gateway-fonnte" icon="fa-duotone fa-solid fa-message" text="Endpoint API dan satu atau beberapa token. Website: fonnte.com" />

</Grid>

<br />

```mermaid
flowchart LR
  A[Konfigurasi provider] --> B[Uji satu pesan]
  B --> C{Pesan diterima?}
  C -->|Ya| D[Atur template dan penerima]
  C -->|Tidak| E[Periksa kredensial, koneksi, dan log]
  E --> B
  D --> F[Aktifkan notifikasi sesuai jadwal tenant]
```

Rahasiakan token, Secret Key, API Key, dan Device Key. Jangan masukkan kredensial ke screenshot atau repository.
