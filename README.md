# Praktikum 8: PHP dan Database MySQL (`Lab8Web`)

Repository ini berisi hasil pengerjaan **Praktikum 8: PHP dan Database MySQL** (studi kasus CRUD Data Barang) menggunakan PHP dan MySQL melalui XAMPP.

## Struktur File Proyek

```text
lab8_php_database/  
├── Screenshot/    (folder untuk menyimpan gambar produk)
├── hapus.php    
├── index.php
├── koneksi.php    
├── tambah.php
└── style.css  
├── ubah.php
```

## Daftar Isi
1. [Persiapan & Menjalankan XAMPP](#1-persiapan--menjalankan-xampp)
2. [Membuat Database dan Tabel](#2-membuat-database-dan-tabel)
3. [Membuat File Koneksi (`koneksi.php`)](#3-membuat-file-koneksi-koneksiphp)
4. [Menampilkan Data / Read (`index.php`)](#4-menampilkan-data--read-indexphp)
5. [Menambah Data / Create (`tambah.php`)](#5-menambah-data--create-tambahphp)
6. [Mengubah Data / Update (`ubah.php`)](#6-mengubah-data--update-ubahphp)
7. [Menghapus Data / Delete (`hapus.php`)](#7-menghapus-data--delete-hapusphp)

## 1. Persiapan & Menjalankan XAMPP
Menjalankan modul **Apache** dan **MySQL** melalui XAMPP Control Panel, lalu membuat folder `lab8_php_database` di dalam direktori `htdocs`.

![XAMPP Control Panel](Screenshot/01_XAMPP.png)

## 2. Membuat Database dan Tabel
Membuka phpMyAdmin melalui `http://localhost/phpmyadmin/`, kemudian membuat database `latihan1`, membuat tabel `data_barang`, dan menambahkan data awal.

```sql
CREATE DATABASE latihan1;
USE latihan1;

CREATE TABLE data_barang (
    id_barang INT(10) AUTO_INCREMENT PRIMARY KEY,
    kategori VARCHAR(30),
    nama VARCHAR(50),
    gambar VARCHAR(100),
    harga_beli DECIMAL(10,0),
    harga_jual DECIMAL(10,0),
    stok INT(4)
);

INSERT INTO data_barang (kategori, nama, gambar, harga_beli, harga_jual, stok)
VALUES 
('Elektronik', 'HP Samsung Android', 'hp_samsung.jpg', 2000000, 2400000, 5),
('Elektronik', 'HP Xiaomi Android', 'hp_xiaomi.jpg', 1000000, 1400000, 5),
('Elektronik', 'HP OPPO Android', 'hp_oppo.jpg', 1800000, 2300000, 5);
```

![Database dan Tabel phpMyAdmin](Screenshot/02_Databases_Tabel.png)
![Tampilan Database dan Tabel phpMyAdmin](Screenshot/02_Tabel.png)

## 3. Membuat File Koneksi (`koneksi.php`)
Membuat file `koneksi.php` untuk menghubungkan aplikasi PHP dengan database `latihan1` menggunakan `mysqli_connect()`. Pengujian dilakukan melalui `http://localhost/lab8_php_database/koneksi.php`.

![File Koneksi](Screenshot/03_koneksi.png)

## 4. Menampilkan Data / Read (`index.php`)
Membuat `index.php` untuk mengambil seluruh data dari tabel `data_barang` dengan query `SELECT * FROM data_barang` dan menampilkannya dalam bentuk tabel HTML beserta tautan **Tambah Barang**, **Ubah**, dan **Hapus**.

![Halaman Index Data Barang](Screenshot/04_Data.png)

## 5. Menambah Data / Create (`tambah.php`)
Membuat `tambah.php` yang berisi form input data barang dan upload gambar ke folder `gambar/`, lalu menyimpan data ke database menggunakan query `INSERT INTO data_barang`.

![Halaman Tambah Barang](Screenshot/05_tambah.png)

## 6. Mengubah Data / Update (`ubah.php`)
Membuat `ubah.php` untuk mengambil data barang berdasarkan parameter `id`, menampilkan nilai lama pada form, dan memperbarui data ke database menggunakan query `UPDATE data_barang`.

![Halaman Ubah Barang](Screenshot/06_ubah.png)

## 7. Menghapus Data / Delete (`hapus.php`)
Membuat `hapus.php` untuk menghapus baris data dari tabel `data_barang` berdasarkan `id_barang` yang dipilih menggunakan query `DELETE FROM data_barang`.

![Hasil Setelah Hapus Data](Screenshot/07_hapus.png)
![Hasil Setelah Hapus Data](Screenshot/07_hapuss.png)

