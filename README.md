# Catat Trip — Aplikasi Android Offline Pencatat Pengeluaran Perjalanan

Aplikasi Android ringan untuk mencatat pengeluaran perjalanan luar negeri, titipan/setoran iuran antar peserta, perhitungan siapa mengganti ke siapa dalam Rupiah, update GPS dan kurs, foto/upload bukti transaksi, tampilan diagram pengeluaran, dan export spreadsheet `.xlsx` (4 sheet) + `.csv` langsung ke folder `Downloads/CatatTrip` di HP Android.

## Cara Membagikan Gratis ke Traveller Lain

- **Gratis total (tanpa biaya pendaftaran):** Buka tab **Releases** di repository GitHub kamu → **Create a new release** → unggah file `.apk` signed release → bagikan link rilisnya ke sesama traveller!

## Fitur Teknis Android yang Sudah Disiapkan

- Online hanya untuk update GPS dan kurs, selebihnya **100% Offline:** Tidak meminta izin `INTERNET` di `AndroidManifest.xml`, data tersimpan lokal di HP.
- Jika tidak online, maka **GPS Satelit Offline:** Menggunakan `WebViewAssetLoader` (origin HTTPS lokal) + izin `ACCESS_FINE_LOCATION` & `ACCESS_COARSE_LOCATION` + `WebChromeClient.onGeolocationPermissionsShowPrompt`, sehingga tombol GPS langsung memunculkan popup izin lokasi native Android.
- **Export Spreadsheet Native:** Menggunakan `AndroidBridge` (`MediaStore.Downloads` + `FileProvider`) sehingga tombol Export `.xlsx` / `.csv` otomatis menyimpan file ke `Downloads/CatatTrip/` sekaligus membuka menu Share Android (bisa langsung kirim ke WhatsApp / buka di Google Sheets atau Excel).
