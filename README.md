# Simple Inventory

Aplikasi manajemen inventaris sederhana berbasis **Flutter** yang terintegrasi dengan **Firebase Authentication**, **Cloud Firestore**, dan layanan API eksternal untuk menampilkan kutipan harian pada halaman dashboard.

---

## Daftar Isi

- [Fitur Utama](#fitur-utama)
- [Teknologi yang Digunakan](#teknologi-yang-digunakan)
- [Arsitektur & Struktur Proyek](#arsitektur--struktur-proyek)
- [Struktur Data Firestore](#struktur-data-firestore)
- [Prasyarat](#prasyarat)
- [Instalasi & Menjalankan Aplikasi](#instalasi--menjalankan-aplikasi)
- [Konfigurasi Firebase](#konfigurasi-firebase)
- [Alur Aplikasi](#alur-aplikasi)
- [Pengujian & Analisis Kode](#pengujian--analisis-kode)
- [Lisensi](#lisensi)

---

## Fitur Utama

- **Splash Screen**: Tampilan pembuka selama 3 detik sebelum mengarahkan pengguna sesuai status autentikasi.
- **Autentikasi Pengguna**: Registrasi akun baru dan login menggunakan email dan kata sandi melalui Firebase Authentication, serta fitur logout di dashboard.
- **Persistent Auth State**: Pemantauan status login secara otomatis menggunakan `authStateChanges()`.
- **Manajemen Inventaris (CRUD Real-Time)**:
  - Menambahkan data barang (`nama` dan `jumlah`).
  - Menampilkan daftar barang milik pengguna secara real-time dari Cloud Firestore.
  - Mengubah dan menghapus data barang langsung dari daftar.
- **Kutipan Harian**: Mengambil dan menampilkan kutipan acak dari endpoint eksternal (`dummyjson.com`) pada dashboard.
- **UI Material 3**: Antarmuka sederhana dan bersih menggunakan Material Design 3.

---

## Teknologi yang Digunakan

| Komponen | Teknologi / Paket | Versi (di `pubspec.yaml`) |
| --- | --- | --- |
| Framework | Flutter & Dart SDK | `^3.13.3` |
| Inisialisasi Firebase | `firebase_core` | `^5.2.0` |
| Autentikasi | `firebase_auth` | `^7.1.0` |
| Database Real-Time | `cloud_firestore` | `^7.2.0` |
| HTTP Client | `http` | `^1.6.0` |
| Ikon | `cupertino_icons` | `^1.0.8` |
| Linter | `flutter_lints` | `^6.0.0` |

---

## Arsitektur & Struktur Proyek

```text
lib/
├── main.dart                     # Entry point aplikasi & inisialisasi Firebase
├── firebase_options.dart         # Konfigurasi Firebase per platform (FlutterFire CLI)
├── screens/
│   ├── splash_screen.dart        # Halaman pembuka aplikasi
│   ├── auth_gate.dart            # Pengarah otomatis ke LoginScreen atau DashboardScreen
│   ├── login_screen.dart         # Halaman masuk pengguna
│   ├── register_screen.dart      # Halaman pendaftaran akun & penyimpanan profil user
│   └── dashboard_screen.dart     # Dashboard utama (kutipan harian & daftar barang)
├── services/
│   └── api_service.dart          # Pengambilan data kutipan dari dummyjson.com
└── widgets/
    └── barang_widget.dart        # Komponen CRUD inventaris barang per pengguna
```

---

## Struktur Data Firestore

Data disimpan di Cloud Firestore dengan struktur per pengguna:

```text
users/
└── {uid}/
    ├── nama: string
    ├── email: string
    └── barang/
        └── {barangId}/
            ├── nama: string
            └── jumlah: string
```

---

## Prasyarat

- **Flutter SDK** yang kompatibel dengan Dart SDK `^3.13.3`.
- **Android Studio** / **VS Code** dengan ekstensi Flutter dan Dart.
- **Akun & Proyek Firebase** dengan layanan berikut aktif:
  - **Firebase Authentication** (metode *Email/Password*).
  - **Cloud Firestore**.
- Perangkat fisik Android/iOS, emulator, atau target platform lain yang didukung (`android`, `ios`, `macos`, `web`, `windows`).

---

## Instalasi & Menjalankan Aplikasi

1. **Clone repository**

   ```bash
   git clone https://github.com/Luthfi1006/simple_inventory-flutter.git
   cd simple_inventory-flutter
   ```

2. **Unduh dependensi Flutter**

   ```bash
   flutter pub get
   ```

3. **Jalankan aplikasi**

   ```bash
   flutter run
   ```

---

## Konfigurasi Firebase

Proyek ini sudah menyertakan `lib/firebase_options.dart` dan `android/app/google-services.json` yang dihasilkan melalui FlutterFire CLI. Jika ingin menghubungkan aplikasi ke proyek Firebase milik Anda sendiri:

1. Pasang dan masuk ke Firebase CLI serta FlutterFire CLI.
2. Jalankan konfigurasi ulang:

   ```bash
   flutterfire configure
   ```

3. Pastikan **Email/Password Sign-in** pada Firebase Authentication dan database **Cloud Firestore** telah diaktifkan.
4. Terapkan **Firestore Security Rules** agar setiap pengguna hanya dapat membaca dan menulis dokumen di bawah `users/{uid}` miliknya sendiri, misalnya:

   ```javascript
   rules_version = '2';
   service cloud.firestore {
     match /databases/{database}/documents {
       match /users/{userId}/{document=**} {
         allow read, write: if request.auth != null && request.auth.uid == userId;
       }
     }
   }
   ```

> **Catatan:** Konfigurasi `firebase_options.dart` saat ini mencakup target `android`, `ios`, `macos`, `web`, dan `windows` (target `linux` belum dikonfigurasi).

---

## Alur Aplikasi

1. `SplashScreen` tampil selama 3 detik saat aplikasi dibuka.
2. `AuthGate` memantau status autentikasi Firebase:
   - Jika belum masuk, pengguna diarahkan ke `LoginScreen` (dan dapat berpindah ke `RegisterScreen`).
   - Jika sudah masuk, pengguna diarahkan ke `DashboardScreen`.
3. Pada `DashboardScreen`, aplikasi menampilkan email pengguna, kutipan harian dari `ApiService.getQuote()`, serta daftar inventaris melalui `BarangWidget`.

---

## Pengujian & Analisis Kode

Untuk memeriksa kualitas kode statis:

```bash
flutter analyze
```

Untuk menjalankan unit/widget test:

```bash
flutter test
```

*(Catatan: `test/widget_test.dart` saat ini masih merupakan template bawaan Flutter dan perlu disesuaikan dengan inisialisasi Firebase sebelum digunakan untuk pengujian penuh.)*

---

## Lisensi

Belum ada lisensi yang ditentukan. Silakan hubungi pemilik repository jika ingin menggunakan atau mendistribusikan ulang proyek ini.
