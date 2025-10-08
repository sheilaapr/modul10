# 🎮 Game App

Aplikasi **Flutter** yang menampilkan daftar game gratis beserta detail lengkapnya seperti deskripsi, spesifikasi minimum, dan screenshot. Data diambil secara real-time dari API menggunakan model JSON.

---

## ✨ Fitur Utama
- 📋 **Daftar Game:** Menampilkan semua game dengan gambar dan judul.  
- 🔍 **Detail Game:** Menampilkan informasi lengkap seperti genre, platform, publisher, developer, dan tanggal rilis.  
- 🖼️ **Screenshot Horizontal Scroll:** Menampilkan screenshot game yang bisa digulir secara horizontal menggunakan `ListView`.  
- ⚙️ **Model JSON Otomatis:** Menggunakan `json_serializable` untuk konversi JSON otomatis dari dan ke objek Dart.

---

## 🛠️ Keperluan yang Digunakan
- **Flutter SDK**  
- **Dart Language**  
- **json_serializable** & **build_runner** (untuk generate file model otomatis)  
- **Material Design Widgets**

---

## ▶️ Cara Menjalankan Proyek
1. Pastikan sudah menginstal **Flutter SDK**.  
2. Jalankan perintah berikut di terminal:
   ```bash
   flutter pub get
   flutter pub run build_runner build
   flutter run
