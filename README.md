# PAPERBLOX - Sistem Login User & Admin + Manajemen Produk

Paket ini menambahkan sistem **login/register untuk User** dan **login untuk Admin**
ke website PAPERBLOX yang sudah ada, menggunakan **PHP + MySQL (PDO)**.

- **User**: bisa daftar akun, login, lalu membeli produk (checkout via WhatsApp).
  Checkout kini **wajib login**.
- **Admin**: login lalu bisa **menambah, mengedit, dan menghapus** produk lewat dashboard.

---

## 1. Struktur File

```
paperblox/
├── index.php              → Halaman utama (produk kini diambil dari database)
├── login.php               → Halaman login (user & admin, redirect otomatis sesuai role)
├── register.php             → Halaman daftar akun user baru
├── logout.php               → Proses logout
├── simpan_pesanan.php       → Endpoint simpan riwayat pesanan (dipanggil otomatis saat checkout)
├── config/
│   └── database.php         → Konfigurasi koneksi database (PDO)
├── admin/
│   ├── dashboard.php        → Dashboard admin: lihat & tambah produk
│   ├── tambah_produk.php    → Proses tambah produk (upload gambar)
│   ├── edit_produk.php      → Halaman & proses edit produk
│   └── hapus_produk.php     → Proses hapus produk
├── database/
│   └── paperblox.sql        → Script SQL: buat database, tabel, dan data awal
├── img/                     → Folder gambar produk (isi dengan gambar Anda yang lama + upload baru)
└── js/                      → (kosong, disediakan untuk pengembangan lanjutan)
```

> **Catatan penting:** Folder `img/` pada paket ini masih kosong. Salin ulang semua
> file gambar (naruto.png, sasuke.png, dst.) dari project lama Anda ke folder `img/` ini,
> termasuk `p.png` (favicon) dan foto tim (`yuda.jpeg`, dll).

---

## 2. Instalasi (menggunakan Laragon / XAMPP)

### Langkah 1 - Import Database
1. Buka **phpMyAdmin** (atau HeidiSQL bila pakai Laragon).
2. Buat database baru bernama `paperblox` (atau langsung import, karena file SQL
   sudah membuat database secara otomatis).
3. Import file `database/paperblox.sql`.

Ini akan membuat 3 tabel:
- `users` → akun user & admin
- `products` → data produk
- `orders` → riwayat pesanan user yang login

### Langkah 2 - Salin Project
1. Salin seluruh folder `paperblox/` ke folder web server Anda:
   - Laragon: `C:\laragon\www\paperblox`
   - XAMPP: `C:\xampp\htdocs\paperblox`
2. Salin ulang semua file gambar lama ke folder `paperblox/img/`.
3. Pastikan folder `img/` **bisa ditulis (writable)** agar admin bisa upload gambar produk baru.

### Langkah 3 - Atur Koneksi Database
Buka `config/database.php`, sesuaikan bila perlu (default sudah cocok untuk
Laragon/XAMPP default: user `root`, password kosong).

### Langkah 4 - Jalankan
Buka browser, akses:
```
http://localhost/paperblox/index.php
```

---

## 3. Akun Default (dari database/paperblox.sql)

| Role  | Username | Password  |
|-------|----------|-----------|
| Admin | admin    | admin123  |
| User  | rifki    | user123   |

**Segera ganti password ini** setelah instalasi, terutama jika project akan dipakai
untuk keperluan produksi/publik (Anda bisa membuat halaman ganti password bila diperlukan).

---

## 4. Alur Sistem

### User (Pembeli)
1. Bisa langsung menambahkan produk ke keranjang dan checkout **tanpa perlu login/daftar akun**.
2. Jika ingin, user tetap bisa **Login/Daftar** lewat navbar (opsional) — gunanya supaya riwayat
   pesanan tersimpan di tabel `orders` setiap kali checkout.
3. Saat klik **"Pesan via WhatsApp"**, pesanan akan dikirim ke WhatsApp admin. Jika user sedang
   login, pesanan juga otomatis tersimpan ke database; jika tidak login, pesanan tetap terkirim
   ke WhatsApp seperti biasa, hanya tidak tercatat di riwayat.

### Admin
1. Login dengan akun `admin` → otomatis diarahkan ke `admin/dashboard.php`.
2. Di dashboard admin, bisa:
   - **Tambah produk** (nama, harga, deskripsi, upload gambar).
   - **Edit produk** (termasuk ganti gambar).
   - **Hapus produk**.
3. Produk yang diubah admin akan langsung muncul di halaman utama (`index.php`)
   karena data diambil langsung dari database.

---

## 5. Keamanan yang Sudah Diterapkan
- Password disimpan dengan **hash bcrypt** (`password_hash` / `password_verify`), bukan teks polos.
- Semua query database menggunakan **prepared statement (PDO)** agar aman dari SQL Injection.
- Semua output ke HTML melewati **`htmlspecialchars()`** agar aman dari XSS.
- Halaman admin (`admin/*.php`) memeriksa **session role** — hanya admin yang bisa akses.
- Upload gambar produk divalidasi ekstensinya (jpg, jpeg, png, webp saja).

---

## 6. Pengembangan Lanjutan (opsional)
- Tambah halaman "Riwayat Pesanan Saya" untuk user (data sudah tersimpan di tabel `orders`).
- Tambah fitur ganti password / lupa password.
- Tambah kategori produk.
- Ubah dari checkout WhatsApp murni menjadi sistem pembayaran online.
