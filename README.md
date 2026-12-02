# SIP-Warga — Aplikasi Data Warga

Aplikasi Flutter untuk membantu pendataan warga pada tingkat RT/RW. Aplikasi menyediakan dashboard, pencarian, filter status warga, detail profil, dan pengeditan data dalam sesi aplikasi.

## Fitur

- Dashboard statistik warga
- Pencarian berdasarkan nama, NIK, atau alamat
- Filter warga berdasarkan status
- Detail data warga
- Edit data warga melalui bottom sheet
- Animasi entrance, count-up, status indicator, dan transisi halaman
- Dukungan pengaturan reduce motion

## Teknologi

- Flutter
- Dart
- Material 3
- Inter font
- Android, iOS, dan Web preview

## Menjalankan secara lokal

Pastikan Flutter SDK dan perangkat/emulator sudah tersedia.

```powershell
flutter pub get
flutter run -d chrome
```

Untuk menjalankan pada perangkat terhubung:

```powershell
flutter run
```

Build release:

```powershell
flutter build apk --release
flutter build web --release
```

Periksa konfigurasi lingkungan dengan:

```powershell
flutter doctor
```

## Pengujian dan analisis

```powershell
flutter analyze
flutter test
```

## Struktur utama

```text
lib/
  main.dart              # Entry point dan MaterialApp
  app_theme.dart         # Tema dan design tokens
  models.dart            # Model Resident dan data contoh
  widgets.dart           # Widget animasi dan interaksi
  dashboard_screen.dart  # Dashboard warga
  detail_screen.dart     # Detail dan edit data warga
test/                    # Widget test
assets/fonts/            # Font Inter lokal
web/                     # Konfigurasi Flutter web
```

## Desain

Desain UI disimpan pada `desain.figcraft` dan menggunakan frame mobile 390×844 dengan tema BCA blue. File tersebut merupakan sumber referensi desain; aplikasi Flutter berada di folder `lib/`.

## Catatan

Data pada versi ini merupakan data contoh dan perubahan edit tersimpan selama sesi aplikasi. Repository tidak mengklaim sebagai sistem produksi atau layanan penyimpanan data warga.
