# Modul Magento: AMRE Arcade (Eckohaus Indonesia)

Antarmuka terjemahan frontend utama bagi matriks komersial Eckohaus. Modul Magento 2 ini mengintegrasikan perhitungan CGI Fortran *high-gain* dari inti **Angular Momentum Reaction Engine (AMRE)** ke dalam kanvas interaktif WebGL/Three.js (Kupu Terminal/Spatial) yang disesuaikan untuk pengiriman CDN regional.

**Live URL:** https://arcade.kupu-home.com/fortran-calculation-motor

## Fungsionalitas Inti
* **Buku Besar Visual:** Bertindak sebagai skema interaktif yang menunjukkan transkripsi anak sungai cahaya menjadi materi, memetakan vektor toroidal yang digerakkan oleh Riccati ke titik akhir fisik.
* **Integrasi Frontend:** Menyebarkan lingkungan kanvas yang ditargetkan, dipetakan ke domain yang berbeda, dan dikompilasi dalam parameter `_extend.less` khusus.
* **Jembatan Pembayaran & Kredit:** Mengelola saldo dompet pelanggan (*wallet*), *checkout*, serta *webhook* pembayaran sebelum mengotorisasi eksekusi komputasi di sisi server.

## Logika Build & Integrasi Fortran
Modul ini tidak menjalankan komputasi berat di sisi peramban maupun di dalam PHP secara langsung. Alur eksekusi berjalan sebagai berikut:
1. **Otorisasi & Kredit (`Observer/CreditWalletOnInvoice.php` & `Model/Wallet.php`):** Saat faktur dibuat, saldo kredit ditambahkan ke dompet pelanggan melalui skema basis data deklaratif (`etc/db_schema.xml`).
2. **Panggilan Kalkulasi (`Controller/Amre/Calculate.php`):** Antarmuka `arcade_cabinet.phtml` mengirimkan permintaan parameter ke controller Magento, yang kemudian meneruskannya ke mesin kalkulasi Fortran di sisi server (`https://arcade.kupu-home.com/fortran-calculation-motor`).
3. **Output & Visualisasi:** Hasil keluaran Fortran dikembalikan ke antarmuka terminal pelanggan (`amre_terminal.phtml`) untuk dirender secara interaktif.

## Struktur Direktori
```text
magento-module-amre-arcade/
├── Block/
│   ├── Arcade.php
│   └── Terminal.php
├── Controller/
│   ├── Amre/
│   │   └── Calculate.php               # Jembatan ke motor kalkulasi Fortran
│   └── Payment/
│       ├── Checkout.php
│       └── Webhook.php
├── Model/
│   ├── ResourceModel/
│   │   └── Wallet/
│   │       └── Collection.php
│   ├── ResourceModel/Wallet.php
│   └── Wallet.php
├── Observer/
│   └── CreditWalletOnInvoice.php
├── etc/
│   ├── adminhtml/
│   │   └── system.xml
│   ├── frontend/
│   │   └── routes.xml
│   ├── acl.xml
│   ├── db_schema.xml
│   ├── events.xml
│   └── module.xml
├── view/frontend/
│   ├── layout/
│   │   └── downloadable_customer_products.xml
│   └── templates/
│       ├── account/
│       │   └── amre_terminal.phtml
│       └── arcade_cabinet.phtml
├── LICENSE
├── README.md
└── registration.php
```

## Lisensi & Status Hukum
Modul ini beroperasi di bawah **Lisensi Perangkat Lunak Eksklusif Eckohaus**.

> **Pemberitahuan Hukum:** Pengaturan struktural dan skema arsitektur untuk repositori ini terkait dengan pengajuan pendaftaran kode perangkat lunak formal di **Kantor Hak Cipta Amerika Serikat (USCO)**. Visibilitas publik dipertahankan demi transparansi ekosistem. Distribusi ulang, replikasi, atau penerapan komersial yang tidak sah dilarang; lihat `LICENSE` untuk ketentuan lengkap.
