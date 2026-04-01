# 📚 Website Biodata Siswa - CRUD System

Sebuah website manajemen data siswa dengan fitur CRUD (Create, Read, Update, Delete) yang lengkap.

## 🚀 Fitur-Fitur

- ✅ **Login & Logout** - Sistem autentikasi untuk keamanan akses
- ✅ **Create (Tambah)** - Menambah data siswa baru dengan upload foto
- ✅ **Read (Lihat)** - Menampilkan semua data siswa dalam bentuk tabel
- ✅ **Update (Edit)** - Mengubah data siswa yang sudah ada
- ✅ **Delete (Hapus)** - Menghapus data siswa beserta fotonya
- ✅ **Search** - Mencari data siswa berdasarkan NISN, Nama, atau Kelas
- ✅ **Export CSV** - Export data ke file CSV untuk data backup
- ✅ **Upload Foto** - Dukungan upload foto untuk setiap siswa
- ✅ **Responsive Design** - Interface yang rapi dan modern

## 📋 Persyaratan

- PHP 7.0 atau lebih tinggi
- MySQL 5.0 atau lebih tinggi
- XAMPP atau web server lainnya
- Browser modern (Chrome, Firefox, Safari, Edge)

## 📦 Instalasi

### 1. Setup Database

Buka phpMyAdmin dan lakukan salah satu dari:

**Opsi A: Import SQL File**
- Buka phpMyAdmin
- Klik "New" untuk membuat database baru
- Klik tab "Import"
- Pilih file `database.sql`
- Klik "Go"

**Opsi B: Klik "New" → Buat database baru dengan nama `biodata_siswa` → Import file SQL

**Opsi C: Manual SQL**
```sql
CREATE DATABASE biodata_siswa;
USE biodata_siswa;

CREATE TABLE siswa (
  nisn VARCHAR(20) PRIMARY KEY,
  nama VARCHAR(100) NOT NULL,
  kelas VARCHAR(50) NOT NULL,
  alamat TEXT NOT NULL,
  no_telp VARCHAR(20) NOT NULL,
  email VARCHAR(100) NOT NULL,
  foto VARCHAR(255),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
) ENGINE=InnoDB DEFAULT CHARSET=utf8mb4;
```

### 2. Setup File Project

1. Pastikan semua file sudah ada di folder `c:\xampp\htdocs\biodata_siswa\`
2. Buat folder `admin/upload/` jika belum ada
3. Pastikan folder `upload` memiliki permission write

```
biodata_siswa/
├── index.php
├── database.sql
├── README.md
├── .htaccess
└── admin/
    ├── koneksi.php
    ├── login.php
    ├── logout.php
    ├── dashboard.php
    ├── tambah.php
    ├── edit.php
    ├── hapus.php
    ├── export.php
    ├── tambah_admin.php
    └── upload/          (folder untuk upload foto)
```

### 3. Buat Folder Upload

Buat folder `upload` di dalam folder `admin`:
```
admin/upload/
```

Pastikan folder ini memiliki permission 755 atau 777.

## 🔐 Login Credentials

Username: `admin`
Password: `admin123`

*Catatan: Untuk production, ubah credentials ini di file `admin/login.php`*

## 💻 Cara Menggunakan

### 1. Akses Website
Buka browser dan kunjungi: `http://localhost/biodata_siswa/`

### 2. Login
Masukkan username dan password yang sudah ditentukan

### 3. Dashboard
Setelah login, Anda akan melihat:
- Daftar semua siswa dalam tabel
- Tombol untuk tambah siswa baru
- Tombol untuk export data ke CSV
- Pencarian data siswa
- Total jumlah siswa

### 4. Tambah Data Siswa
- Klik tombol "➕ Tambah Siswa"
- Isi semua form yang tersedia:
  - NISN (wajib, unik)
  - Nama Lengkap
  - Kelas
  - Alamat
  - No Telp
  - Email
  - Foto (opsional)
- Klik "Simpan"

### 5. Edit Data Siswa
- Klik tombol "✏️ Edit" pada baris siswa
- Ubah data yang ingin diubah
- Upload foto baru jika ingin mengubahnya (opsional)
- Klik "Update"

### 6. Hapus Data Siswa
- Klik tombol "🗑️ Hapus" pada baris siswa
- Konfirmasi penghapusan
- Data (termasuk foto) akan dihapus

### 7. Cari Data Siswa
- Di form pencarian, masukkan NISN, Nama, atau Kelas
- Klik tombol "🔍 Cari"
- Hasil pencarian akan ditampilkan

### 8. Export ke CSV
- Klik tombol "📤 Export CSV"
- File CSV akan otomatis diunduh dengan nama `data_siswa.csv`
- File dapat dibuka dengan Excel atau Google Sheets

## 📝 Struktur Database

### Tabel: `siswa`

| Kolom | Tipe | Keterangan |
|-------|------|-----------|
| nisn | VARCHAR(20) | Nomor Induk Siswa Nasional (Primary Key) |
| nama | VARCHAR(100) | Nama lengkap siswa |
| kelas | VARCHAR(50) | Kelas siswa (X A, X B, XI A, dll) |
| alamat | TEXT | Alamat lengkap siswa |
| no_telp | VARCHAR(20) | Nomor telepon siswa |
| email | VARCHAR(100) | Email siswa |
| foto | VARCHAR(255) | Nama file foto (opsional) |
| created_at | TIMESTAMP | Tanggal pembuatan data |
| updated_at | TIMESTAMP | Tanggal update terakhir |

## 🛡️ Keamanan

Untuk meningkatkan keamanan website:

1. **Ubah Login Credentials**
   - Edit file `admin/login.php`
   - Ubah username dan password default

2. **Gunakan Prepared Statements**
   - Ganti query SQL dengan prepared statements untuk mencegah SQL injection

3. **Validasi Input**
   - Tambahkan validasi client-side dan server-side

4. **Konfigurasi Server**
   - Batasi akses folder `upload`
   - Guna htaccess untuk proteksi file sensitif

5. **SSL/HTTPS**
   - Gunakan HTTPS pada production

## 🐛 Troubleshooting

### 1. Error: "Koneksi database gagal"
- Pastikan MySQL server sudah running
- Cek username dan password di `admin/koneksi.php`
- Pastikan database `biodata_siswa` sudah dibuat

### 2. Error: "Folder upload tidak ditemukan"
- Buat folder `admin/upload/`
- Pastikan folder memiliki permission write

### 3. Foto tidak tertampil
- Pastikan folder `upload` sudah dibuat
- Cek permission folder (minimal 755)
- Pastikan file foto berada di folder yang benar

### 4. Login failure
- Cek username dan password (default: admin/admin123)
- Pastikan session sudah diaktifkan di PHP
- Clear browser cookies

### 5. File tidak bisa dihapus
- Pastikan folder `upload` memiliki permission 777
- Check folder ownership

## 📞 Kontak & Support

Jika ada pertanyaan atau masalah, silakan hubungi developer.

## 📜 Lisensi

Project ini bebas digunakan untuk keperluan pribadi dan pendidikan.

---

**Last Updated:** 2026-04-01
**Version:** 1.0.0
