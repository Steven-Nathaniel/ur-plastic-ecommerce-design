# Perancangan Platform E-Commerce UR-Plastic

Perancangan platform e-commerce B2B berbasis website untuk produk kemasan kosmetik dan medis, seperti pot urine dan pot cream.

Proyek kelompok (5 orang), mata kuliah **E-Business**, Universitas Multimedia Nusantara, 2026.

## Latar belakang

Pembelian kemasan kosmetik dan medis masih banyak dilakukan secara manual atau lewat platform umum yang kurang fokus pada kebutuhan bisnis. UR-Plastic dirancang sebagai satu platform terpusat untuk kebutuhan kemasan tersebut, baik pembelian skala kecil maupun besar.

## Fitur utama

- Katalog dan detail produk, serta pencarian produk
- Keranjang belanja dan checkout
- Request produk dan bulk order untuk pembelian skala besar
- Review pembeli, notifikasi transaksi, dan pemantauan pesanan
- Dashboard admin untuk mengelola produk dan pesanan

## Pendekatan

Perancangan mengikuti tahapan **System Development Life Cycle (SDLC)**: perencanaan, desain, pembangunan, pengujian, dan pemeliharaan. Proyek juga mencakup model bisnis, analisis SWOT, serta strategi pemasaran dan CRM.

## Diagram

### Use Case Diagram

Dua aktor utama: Customer (registrasi, katalog, keranjang, checkout, riwayat pesanan, bulk order) dan Admin (mengelola produk, pesanan, dan data transaksi).

![Use Case Diagram](images/use-case-diagram.png)

### Activity Diagram

| Alur | Diagram |
|---|---|
| Sign up | [activity-sign-up.png](images/activity-sign-up.png) |
| Login | [activity-login.png](images/activity-login.png) |
| Pesan produk | [activity-pesan-produk.png](images/activity-pesan-produk.png) |
| Bulk order | [activity-bulk-order.png](images/activity-bulk-order.png) |
| Mengelola pesanan | [activity-mengelola-pesanan.png](images/activity-mengelola-pesanan.png) |
| Tambah produk | [activity-tambah-produk.png](images/activity-tambah-produk.png) |
| Edit produk | [activity-edit-produk.png](images/activity-edit-produk.png) |
| Hapus produk | [activity-hapus-produk.png](images/activity-hapus-produk.png) |

![Activity Diagram Pesan Produk](images/activity-pesan-produk.png)

### Class Diagram

Kelas utama: User, Login, ShoppingCart, Produk, Order, dan Payment.

![Class Diagram](images/class-diagram.png)

## Tools

UML · Use Case Diagram · Activity Diagram · Class Diagram · SDLC

> Data pribadi anggota tim (nama, NIM) tidak disertakan di repositori ini.
