# Catat Trip — Aplikasi Android Offline Pencatat Pengeluaran Perjalanan

Aplikasi Android ringan dan **100% offline** (tanpa izin internet sama sekali) untuk mencatat pengeluaran perjalanan luar negeri, titipan/setoran iuran antar peserta, perhitungan siapa mengganti ke siapa dalam Rupiah, GPS satelit offline, dan export spreadsheet `.xlsx` (4 sheet) + `.csv` langsung ke folder `Downloads/CatatTrip` di HP Android.

## Cara 1 (Paling Mudah — Tanpa Install Android Studio): Build APK Gratis lewat GitHub

Kamu bisa menghasilkan file `.apk` langsung di cloud secara gratis dalam ~2 menit:

1. Buat akun gratis di [GitHub](https://github.com) lalu buat repository baru (misal: `catat-trip-android`).
2. Ekstrak file ZIP ini di laptop/HP, lalu unggah **seluruh isi folder** (termasuk folder `.github`) ke repository GitHub tersebut.
3. Buka tab **Actions** di repository GitHub kamu — workflow **Build Catat Trip APK** akan otomatis berjalan (atau klik **Run workflow**).
4. Setelah selesai (centang hijau), klik hasil build lalu unduh **CatatTrip-APK** di bagian **Artifacts**.
5. Ekstrak file `app-debug.apk`, pindahkan ke HP Android, lalu ketuk untuk menginstall (aktifkan *Install dari sumber tidak dikenal* jika diminta).

## Cara 2 (Lokal): Build dengan Android Studio

1. Install [Android Studio](https://developer.android.com/studio).
2. Pilih **Open** dan arahkan ke folder `catat-trip-android` ini.
3. Tunggu proses Gradle Sync selesai.
4. Untuk tes cepat: klik menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
5. Untuk dibagikan ke publik / Google Play Store: klik **Build → Generate Signed App Bundle / APK**, buat *Keystore* baru (simpan baik-baik file `.jks` dan password-nya), lalu pilih varian **release**.

## Cara Membagikan Gratis ke Traveller Lain

- **Gratis total (tanpa biaya pendaftaran):** Buka tab **Releases** di repository GitHub kamu → **Create a new release** → unggah file `.apk` signed release → bagikan link rilisnya ke sesama traveller!
- **Lewat Google Play Store:** Daftar akun Google Play Console (biaya pendaftaran sekali bayar $25), build format **App Bundle (`.aab`)** di Android Studio, lalu unggah ke Play Console.

## Fitur Teknis Android yang Sudah Disiapkan

- **100% Offline:** Tidak meminta izin `INTERNET` di `AndroidManifest.xml`, data tersimpan lokal di HP.
- **GPS Satelit Offline:** Menggunakan `WebViewAssetLoader` (origin HTTPS lokal) + izin `ACCESS_FINE_LOCATION` & `ACCESS_COARSE_LOCATION` + `WebChromeClient.onGeolocationPermissionsShowPrompt`, sehingga tombol GPS langsung memunculkan popup izin lokasi native Android.
- **Export Spreadsheet Native:** Menggunakan `AndroidBridge` (`MediaStore.Downloads` + `FileProvider`) sehingga tombol Export `.xlsx` / `.csv` otomatis menyimpan file ke `Downloads/CatatTrip/` sekaligus membuka menu Share Android (bisa langsung kirim ke WhatsApp / buka di Google Sheets atau Excel).
