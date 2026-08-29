# Product Requirements Document (PRD)

**Produk:** Sistem Inventaris & Pencatatan Kasir Internal Toko Telur  
**Versi:** 1.0 (MVP)  
**Status:** Draft siap implementasi  
**Target penggunaan:** Usaha mikro/kecil, satu admin/pemilik, aplikasi web lokal/offline pada satu perangkat

## 1. Executive Summary

### Problem Statement

Pencatatan stok telur, perubahan harga, transaksi kasir, dan arus kas yang dilakukan secara manual rentan salah hitung, terlambat diperbarui, serta menyulitkan pemilik mengetahui stok dan keuntungan usaha. Fluktuasi harga telur juga membuat harga jual perlu diubah cepat tanpa mengganggu riwayat transaksi sebelumnya.

### Proposed Solution

Bangun aplikasi web lokal yang memungkinkan admin mengelola variasi produk dan harga aktif, mencatat penjualan dan stok masuk, otomatis memperbarui persediaan serta kas, dan melihat rekap omzet maupun estimasi laba bersih. Aplikasi hanya digunakan internal oleh satu admin dan tidak menyediakan akun atau checkout pembeli.

### Success Criteria

- Setiap transaksi penjualan yang disimpan mengurangi stok produk terkait dan menambah kas masuk dalam satu proses atomik.
- Harga aktif dapat diubah dan digunakan pada transaksi baru tanpa mengubah harga pada transaksi historis.
- Rekap omzet harian dan bulanan dapat ditampilkan berdasarkan transaksi tersimpan, dengan total yang cocok 100% terhadap data transaksi pada pengujian penerimaan.
- Admin dapat mencatat stok masuk, penyesuaian susut/pecah, dan pengeluaran kas tanpa spreadsheet tambahan.
- Peringatan stok muncul untuk seluruh produk yang stok tersedianya berada di bawah atau sama dengan batas minimum yang ditentukan.

## 2. User Experience & Functionality

### User Personas

| Persona | Kebutuhan utama |
|---|---|
| Pemilik/Admin toko | Mencatat penjualan dan pengeluaran dengan cepat, menetapkan harga, dan memantau stok serta keuntungan. |
| Petugas toko (opsional, tetap menggunakan satu profil admin pada MVP) | Mencatat transaksi dan stok masuk sesuai arahan pemilik. |

### Ruang Lingkup Modul

1. **Produk dan harga dinamis:** variasi telur, satuan jual, harga aktif, dan riwayat harga, termasuk produk **Telur Pecah** dengan harga jual Rp1.000 per butir.
2. **Kasir internal:** transaksi penjualan eceran per kilogram maupun partai per peti/rak, dengan harga tersimpan pada saat transaksi.
3. **Inventaris:** stok masuk dari kulakan, pengurangan stok dari penjualan, serta penyesuaian susut/pecah.
4. **Kas dan laporan:** kas masuk otomatis dari penjualan, kas keluar untuk kulakan/operasional, rekap omzet, dan estimasi laba bersih.

### User Stories & Acceptance Criteria

#### US-01 — Kelola produk

**Story:** Sebagai admin, saya ingin menambahkan dan mengubah variasi produk telur beserta satuan dan batas stoknya agar inventaris sesuai barang yang dijual.

**Acceptance criteria:**

- Admin dapat membuat produk dengan minimal kode produk, nama, satuan dasar stok, dan batas stok minimum.
- Produk mendukung contoh variasi: telur negeri normal, telur puyuh, atau telur grade tertentu.
- Produk nonaktif tidak dapat dipilih untuk transaksi baru, tetapi tetap muncul pada riwayat lama.
- Sistem menolak kode produk duplikat dan nilai batas stok negatif.

#### US-02 — Ubah harga jual aktif

**Story:** Sebagai admin, saya ingin menetapkan harga jual per unit (kg, peti, atau rak) agar harga transaksi mengikuti harga pasar terbaru.

**Acceptance criteria:**

- Admin dapat menambah harga baru untuk kombinasi produk dan satuan jual dengan tanggal/waktu mulai berlaku.
- Hanya satu harga aktif per kombinasi produk–satuan pada satu waktu.
- Kasir menampilkan harga aktif saat item dipilih, namun admin dapat memberi diskon/override harga per baris dengan alasan opsional.
- Harga pada detail transaksi disalin dan tidak berubah ketika master harga diperbarui.
- Riwayat harga dapat ditampilkan menurut produk dan periode.

#### US-03 — Catat transaksi penjualan

**Story:** Sebagai admin, saya ingin mencatat penjualan eceran atau partai secara cepat agar stok dan kas selalu akurat.

**Acceptance criteria:**

- Kasir dapat menambahkan satu atau lebih produk dengan satuan jual dan kuantitas positif; kuantitas pecahan diizinkan untuk kg.
- Sistem menghitung subtotal per baris, total transaksi, diskon transaksi, dan total akhir sebelum penyimpanan.
- Sistem menolak penyimpanan jika stok tidak cukup, kecuali admin sengaja melakukan penyesuaian stok terlebih dahulu.
- Ketika transaksi berhasil disimpan, sistem membuat nomor transaksi unik, mencatat detail, mengurangi stok, dan membuat kas masuk dalam satu operasi database.
- Pembatalan transaksi yang sudah tersimpan hanya dilakukan melalui aksi void dengan alasan; stok dan kas dibalik secara tercatat, tanpa menghapus riwayat.

#### US-04 — Catat stok masuk (kulakan)

**Story:** Sebagai admin, saya ingin mencatat barang kulakan dari supplier beserta nilainya agar stok dan biaya persediaan tercatat.

**Acceptance criteria:**

- Admin dapat memasukkan tanggal, supplier opsional, produk, kuantitas, satuan dasar, biaya per unit, dan biaya tambahan opsional.
- Penyimpanan stok masuk menambah stok tersedia dan membuat mutasi stok bertipe `IN_PURCHASE`.
- Jika status pembayaran kulakan adalah dibayar, sistem otomatis mencatat kas keluar dengan referensi transaksi stok masuk.
- Nilai biaya persediaan yang digunakan dalam laporan laba merupakan biaya produk yang tersimpan pada stok masuk (metode rata-rata tertimbang untuk MVP).

#### US-05 — Catat susut atau pecah

**Story:** Sebagai admin, saya ingin mencatat telur rusak, pecah, atau susut agar stok fisik dan sistem tetap selaras.

**Acceptance criteria:**

- Admin memilih produk asal, kuantitas, tanggal, alasan, serta hasil penyesuaian: `susut/limbah` atau `telur pecah layak jual`.
- Kuantitas susut harus positif dan tidak boleh melebihi stok tersedia.
- Untuk susut/limbah, sistem membuat mutasi `OUT_ADJUSTMENT` pada produk asal.
- Untuk telur pecah layak jual, sistem mengurangi stok produk asal dan menambah stok produk **Telur Pecah** dalam jumlah butir yang sama; kedua mutasi harus tersimpan atomik dan saling terhubung oleh referensi penyesuaian yang sama.
- Produk **Telur Pecah** hanya dijual dengan satuan `butir` dan harga aktif MVP sebesar **Rp1.000 per butir**. Harga tersebut tersimpan sebagai snapshot dalam transaksi penjualan seperti produk lain.
- Data penyesuaian tidak dapat dihapus, hanya dapat dibatalkan oleh entri pembalik beralasan.
- Ringkasan stok menampilkan stok tersedia setelah penyesuaian.

#### US-06 — Kelola arus kas

**Story:** Sebagai admin, saya ingin mencatat kas masuk dan keluar non-penjualan agar saldo kas serta laba dapat dipantau.

**Acceptance criteria:**

- Kas masuk dari penjualan dibuat otomatis dan tidak dapat diedit langsung.
- Admin dapat menambah kas keluar kategori operasional (misalnya transport, listrik, plastik) dan kas masuk lain dengan nominal positif, tanggal, kategori, dan catatan.
- Setiap entri kas memiliki sumber/referensi bila berasal dari transaksi sistem.
- Sistem menampilkan saldo kas berdasarkan seluruh entri kas yang tidak divoid pada rentang yang dipilih.

#### US-07 — Lihat dashboard dan laporan

**Story:** Sebagai pemilik, saya ingin melihat stok kritis, omzet, arus kas, dan estimasi laba agar dapat mengambil keputusan harian.

**Acceptance criteria:**

- Dashboard menampilkan total omzet hari ini, kas masuk, kas keluar, estimasi laba bersih, dan daftar produk stok rendah.
- Laporan omzet harian dan bulanan dapat difilter menurut rentang tanggal dan diekspor ke CSV.
- Estimasi laba bersih periode = pendapatan penjualan − harga pokok penjualan (HPP) − pengeluaran operasional; kulakan tidak dikurangkan lagi sebagai beban laba ketika sudah diperhitungkan sebagai HPP.
- Laporan mencantumkan catatan bahwa laba adalah estimasi apabila stok awal atau biaya historis belum lengkap.

### Alur Kerja Utama

```text
Pengaturan awal
Admin -> buat Produk -> tetapkan Harga Aktif -> tentukan Batas Stok

Kulakan
Admin -> input Stok Masuk + biaya -> tambah stok & mutasi IN_PURCHASE
      -> (jika dibayar) buat kas OUT_PURCHASE

Penjualan
Admin -> pilih produk/satuan/kuantitas -> sistem ambil harga aktif
      -> validasi stok -> simpan transaksi
      -> buat mutasi OUT_SALE + kurangi stok + buat kas IN_SALE

Susut/Pecah
Admin -> input penyesuaian -> validasi stok
      -> susut/limbah: mutasi OUT_ADJUSTMENT + kurangi stok produk asal
      -> pecah layak jual: mutasi OUT_ADJUSTMENT produk asal + IN_ADJUSTMENT Telur Pecah
      -> Telur Pecah dijual melalui kasir seharga Rp1.000/butir

Pelaporan
Admin -> pilih periode -> sistem agregasi transaksi, HPP, dan kas -> dashboard/laporan/CSV
```

### Aturan Bisnis Utama

- Satuan dasar stok dipilih per produk (misalnya `kg`, `butir`, atau `rak`). Satuan jual dapat dikonversi ke satuan dasar melalui faktor konversi yang tersimpan.
- Stok tersedia dihitung dari mutasi stok yang valid; nilai `current_stock` pada produk dapat disimpan sebagai cache dan harus selalu diperbarui dalam transaksi database yang sama.
- Harga ditentukan per produk dan satuan jual. Bila tidak ada harga aktif, produk tidak boleh diselesaikan di kasir.
- HPP pada penjualan menggunakan biaya rata-rata tertimbang produk yang berlaku saat transaksi dicatat: `total nilai persediaan / total kuantitas tersedia`.
- Saat telur utuh dikonversi menjadi telur pecah layak jual, biaya rata-rata produk asal dipindahkan sebagai biaya Telur Pecah. Harga jual Telur Pecah pada MVP wajib Rp1.000 per butir.
- Semua nominal disimpan sebagai `DECIMAL`, tidak menggunakan bilangan pecahan biner/float.
- Semua pembatalan dilakukan sebagai void atau transaksi pembalik untuk menjaga jejak audit.

### Non-Goals (MVP)

- Login multi-pengguna, peran/otorisasi, akun pembeli, dan pemesanan online.
- Integrasi payment gateway, printer fiskal, marketplace, akuntansi eksternal, atau sinkronisasi cloud.
- Manajemen utang-piutang supplier/pelanggan yang lengkap.
- Multi-cabang, multi-gudang, dan mode kerja serentak pada beberapa perangkat.
- Perhitungan pajak, laporan akuntansi formal, dan rekonsiliasi bank otomatis.

## 3. Technical Specifications

### Architecture Overview

Arsitektur yang ditetapkan adalah aplikasi web monolitik lokal berbasis **Laravel**: browser admin berkomunikasi dengan aplikasi Laravel yang berjalan pada perangkat lokal, lalu Laravel mengakses satu database relasional lokal. Aplikasi harus dapat berjalan tanpa koneksi internet setelah pemasangan.

```text
Browser Admin
  |-- Dashboard | Produk & Harga | Kasir | Stok | Kas | Laporan
  v
Backend aplikasi (validasi, aturan bisnis, ekspor CSV)
  v
Database relasional lokal (SQLite untuk MVP)
```

Implementasi menggunakan **Laravel** (versi stabil yang didukung saat pengembangan) dengan Blade untuk antarmuka server-rendered, Laravel Eloquent untuk pemetaan data, migrations untuk skema, Form Requests untuk validasi, dan database SQLite untuk MVP offline. Logika transaksi penjualan, stok, dan kas ditempatkan dalam service layer Laravel dan dibungkus `DB::transaction()`.

### Komponen dan Tanggung Jawab

| Komponen | Tanggung jawab |
|---|---|
| Modul Produk & Harga | Master produk, satuan jual, harga terjadwal, dan riwayat harga. |
| Modul Kasir | Keranjang transaksi, validasi harga/stok, penyimpanan penjualan dan void. |
| Modul Inventaris | Stok masuk, penyesuaian, mutasi stok, stok minimum, dan nilai biaya rata-rata. |
| Modul Kas | Entri kas otomatis/manual, kategori, saldo, dan audit referensi. |
| Modul Laporan | Agregasi omzet/HPP/pengeluaran/laba dan ekspor CSV. |
| Database | Konsistensi relasional, transaksi atomik, indeks, dan backup lokal. |

### Rancangan Database Relasional

#### Entitas inti

| Tabel | Kolom penting | Keterangan |
|---|---|---|
| `products` | `id` PK, `sku` UNIQUE, `name`, `base_unit`, `min_stock`, `current_stock`, `avg_cost`, `is_active`, timestamps | Master variasi produk. `current_stock` dan `avg_cost` adalah cache terkelola sistem. |
| `product_units` | `id` PK, `product_id` FK, `unit_name`, `conversion_to_base`, `is_sellable`, UNIQUE(product_id, unit_name) | Satuan stok/jual dan faktor konversi. Contoh 1 peti = x kg. |
| `price_history` | `id` PK, `product_unit_id` FK, `price`, `effective_from`, `effective_to` nullable, `created_at` | Riwayat harga per satuan jual. |
| `suppliers` | `id` PK, `name`, `phone`, `address`, `is_active` | Supplier opsional. |
| `stock_receipts` | `id` PK, `receipt_no` UNIQUE, `supplier_id` FK nullable, `received_at`, `total_cost`, `payment_status`, `notes`, `voided_at` | Header stok masuk/kulakan. |
| `stock_receipt_items` | `id` PK, `stock_receipt_id` FK, `product_id` FK, `quantity_base`, `unit_cost`, `additional_cost`, `line_cost` | Item kulakan dalam satuan dasar. |
| `sales` | `id` PK, `sale_no` UNIQUE, `sold_at`, `gross_total`, `discount_total`, `net_total`, `payment_method`, `status`, `void_reason`, `voided_at` | Header transaksi kasir. |
| `sale_items` | `id` PK, `sale_id` FK, `product_id` FK, `product_unit_id` FK, `quantity_sale`, `quantity_base`, `unit_price`, `unit_cost_snapshot`, `discount`, `line_total` | Snapshot harga dan HPP per item penjualan. |
| `stock_adjustments` | `id` PK, `adjusted_at`, `adjustment_kind`, `source_product_id` FK, `quantity_base`, `result_product_id` FK nullable, `notes`, `voided_at` | Header penyesuaian. Untuk telur pecah layak jual, sumber adalah telur utuh dan hasil adalah produk Telur Pecah. |
| `stock_movements` | `id` PK, `product_id` FK, `occurred_at`, `movement_type`, `quantity_delta`, `unit_cost_snapshot`, `reference_type`, `reference_id`, `notes` | Buku besar stok yang tidak dihapus; satu penyesuaian pecah membuat mutasi keluar produk asal dan masuk Telur Pecah. |
| `cash_categories` | `id` PK, `name` UNIQUE, `flow_type`, `is_system` | Kategori misalnya Penjualan, Kulakan, Operasional. |
| `cash_transactions` | `id` PK, `occurred_at`, `flow_type`, `category_id` FK, `amount`, `reference_type`, `reference_id`, `notes`, `status` | Buku besar arus kas. |

#### Relasi dan kardinalitas

```text
products 1---* product_units 1---* price_history
products 1---* stock_receipt_items *---1 stock_receipts *---0..1 suppliers
products 1---* sale_items *---1 sales
products 1---* stock_movements
products 1---* stock_adjustments (sebagai sumber/hasil)
cash_categories 1---* cash_transactions
stock_receipts / sales --- referensi opsional ---> cash_transactions
stock_receipts / sales / adjustment --- referensi ---> stock_movements
```

#### Konvensi dan constraint database

- PK memakai UUID atau integer autoincrement; seluruh FK wajib memiliki indeks.
- `quantity_base`, `quantity_sale`, `price`, `amount`, `unit_cost`, dan total memakai `DECIMAL(14,2)`; skala dapat ditingkatkan menjadi 3 untuk kebutuhan kg yang lebih presisi.
- `movement_type` dibatasi pada `IN_PURCHASE`, `OUT_SALE`, `OUT_ADJUSTMENT`, `IN_ADJUSTMENT`, `IN_REVERSAL`, `OUT_REVERSAL`.
- `stock_adjustments.adjustment_kind` dibatasi pada `WASTE` dan `BREAKAGE_FOR_SALE`; `BREAKAGE_FOR_SALE` wajib memiliki `result_product_id` yang merujuk ke produk Telur Pecah.
- `flow_type` dibatasi pada `IN` dan `OUT`; `sales.status` minimal `COMPLETED` atau `VOID`.
- Buat unique partial constraint/validasi aplikasi agar rentang `price_history` aktif untuk satu `product_unit_id` tidak tumpang tindih.
- Penyimpanan penjualan, mutasi stok, pembaruan `products.current_stock`, dan `cash_transactions` wajib berada dalam satu transaksi DB. Jika satu langkah gagal, semua langkah dibatalkan.
- Hindari hard delete untuk transaksi, mutasi, harga yang telah digunakan, dan kas; gunakan status void/audit timestamps.

### Integrasi Points

- **Database:** SQLite lokal pada MVP; sediakan prosedur backup dan restore file database.
- **API internal:** endpoint/modul untuk produk, harga, transaksi penjualan, stok masuk, penyesuaian, kas, dan laporan. Tidak ada integrasi pihak ketiga pada MVP.
- **Ekspor:** CSV untuk laporan yang difilter berdasarkan periode.
- **Autentikasi:** tidak diperlukan pada MVP karena aplikasi hanya digunakan lokal oleh admin yang menguasai perangkat; akses perangkat dan backup menjadi tanggung jawab pemilik.

### Security & Privacy

- Aplikasi tidak menyimpan data pelanggan pada MVP; catatan transaksi hanya menyimpan data barang dan finansial internal.
- Validasi sisi server wajib diterapkan untuk semua nominal, kuantitas, FK, status, dan aturan stok—bukan hanya validasi antarmuka.
- Database dan file backup harus disimpan di lokasi perangkat yang terbatas aksesnya; backup disarankan dilakukan minimal mingguan dan sebelum pembaruan aplikasi.
- Sediakan audit minimal: waktu pembuatan, pembaruan, void, alasan penyesuaian, serta referensi entri terkait.
- Karena offline tanpa login, keamanan fisik perangkat merupakan batas keamanan utama. PIN aplikasi dapat dipertimbangkan pada versi lanjutan.

### Kebutuhan Nonfungsional & Pengujian

- Operasi simpan transaksi harus selesai dalam target kurang dari 2 detik pada basis data hingga 10.000 transaksi dan 500 produk di perangkat target.
- Sistem harus tetap berfungsi penuh tanpa internet setelah instalasi.
- Nilai uang dan stok harus konsisten setelah aplikasi ditutup paksa; gunakan transaksi database dan pengujian pemulihan.
- Uji penerimaan minimal mencakup: perubahan harga tidak mengubah transaksi lama; penjualan mengurangi stok dan mencatat kas; stok tidak dapat negatif; void membalik dampak; susut mengurangi stok; konversi telur pecah mengurangi stok asal dan menambah stok Telur Pecah; harga Telur Pecah pada kasir Rp1.000 per butir; laporan cocok dengan data buku besar.

## 4. Risks & Roadmap

### Phased Rollout

| Fase | Cakupan | Kriteria selesai |
|---|---|---|
| **MVP** | Laravel + SQLite lokal, produk/satuan, harga dinamis, Telur Pecah Rp1.000/butir, kasir, stok masuk, susut/pecah, kas dasar, dashboard, laporan harian/bulanan, CSV, backup lokal. | Semua user story US-01 s.d. US-07 lulus uji penerimaan. |
| **v1.1** | PIN admin, pencarian/penyaringan lebih lengkap, cetak nota sederhana, impor stok awal, dashboard tren, backup terjadwal/manual yang lebih mudah. | Operasional harian dapat dilakukan tanpa spreadsheet tambahan. |
| **v2.0** | Multi-user dengan peran, multi-perangkat/cloud sync, multi-cabang, utang supplier, barcode, integrasi printer/pembayaran. | Kebutuhan ekspansi bisnis tervalidasi dan arsitektur migrasi siap. |

### Technical Risks & Mitigations

| Risiko | Dampak | Mitigasi |
|---|---|---|
| Stok fisik berbeda dengan sistem | Laporan dan keputusan kulakan tidak akurat. | Wajibkan pencatatan susut/pecah, sediakan penyesuaian beralasan, dan lakukan stok opname berkala pada v1.1. |
| Harga berubah tetapi transaksi lama ikut berubah | Omzet dan audit historis salah. | Simpan `unit_price` sebagai snapshot di `sale_items`; harga master bersifat riwayat. |
| Stok atau kas tercatat sebagian saat proses gagal | Ketidakkonsistenan data. | Gunakan transaksi database atomik serta idempotensi/konfirmasi pada aksi simpan. |
| Kehilangan perangkat atau database lokal | Kehilangan data operasional. | Backup file database berkala, instruksi restore, dan uji pemulihan. |
| Metode rata-rata tertimbang tidak merepresentasikan laba persis per batch | Estimasi laba kurang presisi. | Jelaskan metode pada laporan; evaluasi FIFO per batch pada versi lanjutan bila diperlukan. |

### Keputusan Terbuka (TBD)

- Faktor konversi tiap peti/rak ke satuan dasar perlu ditentukan pemilik untuk setiap produk.
- Apakah stok awal akan dimasukkan sebagai transaksi pembukaan dengan nilai biaya, atau dihitung mulai dari kulakan pertama.
- Perangkat target (Windows/Linux) dan cara menjalankan Laravel lokal perlu dipilih sebelum pengembangan dimulai (misalnya Laravel Herd, Laragon, atau PHP built-in server).
