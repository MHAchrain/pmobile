[README.md](https://github.com/user-attachments/files/24260400/README.md)
# 📒 Notes App — Flutter

Aplikasi Notes ini dikembangkan sebagai tugas mata kuliah **Pemrograman Mobile 1** menggunakan framework **Flutter**. Aplikasi ini berfungsi untuk membantu pengguna mencatat dan mengelola informasi secara sederhana dan efisien.

---

## 🎯 Tujuan Aplikasi

- Mengimplementasikan framework Flutter dalam pengembangan aplikasi mobile
- Menyediakan fitur tambah, edit, dan hapus catatan
- Menerapkan SharedPreferences untuk penyimpanan data sederhana
- Menggunakan Provider sebagai state management
- Memastikan antarmuka aplikasi responsif dan mudah digunakan

## Setup ⚙️

Pastikan Flutter SDK (stable) sudah terpasang  
Pastikan Dart SDK sudah tersedia  
Gunakan Android Studio atau Visual Studio Code 💻  
Sediakan Android Emulator atau perangkat fisik 📱  
Pastikan Git sudah terpasang  
Cek instalasi Flutter dengan perintah:  
flutter doctor

---

## Langkah menjalankan aplikasi ▶️

Clone repository:  
git clone https://github.com/MHAchrain/pmobile.git  
Masuk ke folder project:  
cd pmobile  
Install dependencies:  
flutter pub get  
Jalankan aplikasi:  
flutter run

## Cara build aplikasi 🏗️

Build APK Android:  
flutter build apk  
Lokasi file APK:  
build/app/outputs/flutter-apk/app-release.apk

## 👤 Contact Person

### Ketua Kelompok

- **Nama Lengkap** : Muhammad Hikmaturrahman Achrain
- **NIM** : 2405059
- **Program Studi** : D4 Rekayasa Perangkat Lunak
- **Email** : mhikturrahman2@gmail.com
- **No. Telp** :+813-8808-5396

### Anggota 1

- **Nama Lengkap** : Sakhi Ardra Handaru
- **NIM** : 2405061
- **Program Studi** : D4 Rekayasa Perangkat Lunak
- **Email** : ardrasakhi390@gmail.com
- **No. Telp** : 0857-8219-3025

### Anggota 2

- **Nama Lengkap** : Nabil Stani Syabana
- **NIM** : 2405062
- **Program Studi** : D4 Rekayasa Perangkat Lunak
- **Email** : nabilsybn894@gmail.com
- **No. Telp** : 0815-7481-4563

## 🧱 Arsitektur Singkat

Aplikasi menggunakan konsep **client–server**:

- Flutter sebagai client (UI dan interaksi pengguna)
- Provider untuk pengelolaan state aplikasi
- REST API lokal sebagai backend
- Database MySQL untuk penyimpanan data  
  Komunikasi data dilakukan menggunakan format JSON.

---

## 🔗 Daftar Endpoint API

| Method | Endpoint    | Keterangan                 |
| ------ | ----------- | -------------------------- |
| POST   | /login      | Autentikasi pengguna       |
| GET    | /notes      | Menampilkan daftar catatan |
| POST   | /notes      | Menambah catatan           |
| PUT    | /notes/{id} | Mengubah catatan           |
| DELETE | /notes/{id} | Menghapus catatan          |

---

## ⚙️ Setup & Cara Menjalankan

1. Clone repository:
   ```bash
   git clone https://github.com/MHAchrain/pmobile
   ```

## 📦 Dependencies

Aplikasi Notes ini menggunakan beberapa dependency Flutter untuk mendukung fitur utama aplikasi, antara lain:

- **flutter**  
  Framework utama untuk pengembangan aplikasi mobile berbasis Android.

- **cupertino_icons (^1.0.8)**  
  Menyediakan ikon bergaya iOS untuk komponen antarmuka pengguna.

- **provider (^6.1.5+1)**  
  Digunakan sebagai state management untuk mengelola perubahan data dan memastikan UI diperbarui secara otomatis.

- **shared_preferences (^2.5.3)**  
  Digunakan untuk menyimpan data preferensi pengguna secara lokal, seperti status login dan pengaturan tema (light/dark).

- **http (^1.6.0)**  
  Digunakan untuk melakukan komunikasi REST API sederhana menggunakan metode HTTP seperti GET dan POST.

- **dio (^5.9.0)**  
  Digunakan sebagai HTTP client alternatif untuk menangani request API yang lebih kompleks serta error handling.

- **rename_app (^1.6.5)**  
  Digunakan untuk mengubah nama aplikasi dan package name secara cepat dan mudah.

Seluruh dependency dan versinya dapat dilihat pada file `pubspec.yaml`.
