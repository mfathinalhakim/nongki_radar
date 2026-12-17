# Nongki Radar
Aplikasi Flutter pencari kafe, kedai kopi, dan restoran di sekitar pengguna (UAS Pemrograman Mobile).

## Persiapan
- Flutter SDK dengan Dart 3.13.3 atau lebih baru (sama seperti proyek UTS), Android Studio (untuk Android SDK), VS Code + ekstensi Flutter.
- Cek dengan `flutter doctor`, lalu `flutter doctor --android-licenses`.

## Menjalankan (Windows + HP Android)
1. Ekstrak zip ke folder tanpa spasi, misalnya `C:\proyek\nongki_radar`.
2. VS Code > File > Open Folder > pilih `nongki_radar`.
3. Terminal (Ctrl+`), jalankan `flutter pub get`.
4. Di HP: Pengaturan > Tentang Ponsel > ketuk "Nomor Build" 7 kali.
5. Opsi Pengembang > aktifkan "USB Debugging" (Xiaomi: juga "Instal via USB").
6. Sambungkan kabel data, pilih "Izinkan" pada dialog di HP.
7. `flutter devices`, lalu `flutter run`. Build pertama butuh internet dan beberapa menit.
8. Di HP, izinkan lokasi dan notifikasi.

## Kendala umum
| Masalah | Solusi |
|---|---|
| HP tidak muncul | Ganti kabel data, mode USB "Transfer File", pasang driver USB |
| Muncul data contoh | Cek internet, tekan "Coba lagi" (server Overpass bisa sibuk) |
| Lokasi bawaan Malang | Aktifkan GPS, izinkan lokasi, tekan refresh |
| Notifikasi tidak muncul | Pengaturan > Aplikasi > Nongki Radar > Notifikasi |
| Error build aneh | `flutter clean` lalu `flutter pub get` |

## Fungsi file
| File | Fungsi |
|---|---|
| lib/main.dart | Titik awal, tema, BottomNavigationBar |
| lib/models/place.dart | Struktur data tempat, konversi JSON, format jarak |
| lib/services/location_service.dart | Izin, GPS, nama kecamatan dan kota |
| lib/services/place_service.dart | Request Overpass API dan data cadangan |
| lib/services/notif_service.dart | Notifikasi lokal |
| lib/controllers/place_controller.dart | Loading, jarak, pencarian, filter (GetX) |
| lib/controllers/favorite_controller.dart | CRUD favorit dengan SharedPreferences |
| lib/screens/home_screen.dart | Halaman Eksplorasi |
| lib/screens/detail_screen.dart | Halaman Detail |
| lib/screens/favorite_screen.dart | Halaman Favorit |
| lib/screens/widgets.dart | Kartu tempat, badge jarak, form catatan |
| AndroidManifest.xml | Izin internet, lokasi, notifikasi |
| android/app/build.gradle.kts | ID aplikasi, Java 17, desugaring untuk notifikasi |

## Alur kerja
1. Aplikasi dibuka, PlaceController meminta posisi GPS (akurasi medium, batas 10 detik).
2. Koordinat diterjemahkan menjadi nama daerah.
3. PlaceService mengirim query Overpass radius 2 km. Jika gagal, dipakai data contoh.
4. Jarak dihitung dengan `Geolocator.distanceBetween` (jarak garis lurus), lalu diurutkan.
5. `Obx` memperbarui tampilan otomatis saat data, pencarian, atau filter berubah.
6. Favorit disimpan sebagai teks JSON di HP, sehingga tetap ada setelah aplikasi ditutup.
