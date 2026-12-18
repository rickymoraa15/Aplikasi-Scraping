# Claim Part Destruction (PWA Mobile & Desktop)

Aplikasi web PWA (Progressive Web App) untuk input data & foto pemusnahan sparepart klaim dengan export Excel (`.xlsx`) format resmi **100% full-cell** tanpa ruang sisa.

## Fitur Utama
- **1 Perangkat = 1 Database Privat (IndexedDB)**: Aman dipakai 20–50+ orang bersamaan tanpa tabrakan data dan tanpa lag server.
- **Smart Import Excel & CSV**: Mendukung Template 16 kolom, Template 15 kolom, dan file List Scraping, termasuk ekstraksi foto tertanam otomatis via JSZip.
- **Kamera & Galeri HP Langsung**: Menggunakan elemen `<label>` native agar berjalan lancar di Android, iOS, maupun APK.
- **Tipe Mobil & Default Dinamis**: Mengikuti data yang diimpor atau diinput masing-masing pengguna.
- **Export Excel 100% Full-Cell**: Foto mengisi penuh kolom L, M, dan N tanpa ruang kosong atau tumpang tindih di Microsoft Excel & WPS Office.
- **PWA Siap Android & iOS**: Mendukung *Install App* (Android), *Add to Home Screen* (iPhone), dan build `.apk` via PWABuilder.

## Cara Deploy ke Vercel
1. Upload seluruh file ini ke repository GitHub.
2. Buka [vercel.com](https://vercel.com), klik **Add New Project**, pilih repository GitHub Anda, lalu klik **Deploy**.
3. Bagikan link `.vercel.app` ke tim.
