PROYEK ANDROID - SUBSIDI TEPAT WEBVIEW

PENTING:
- Ini adalah proyek sumber Android Studio, bukan file APK yang sudah dikompilasi.
- Proyek membuka situs resmi https://subsiditepat.mypertamina.id/ melalui WebView.
- File HTML yang dikirim sebelumnya hanya salinan halaman awal dan merujuk ke aset JavaScript/CSS eksternal; karena itu tidak cukup untuk menjadi aplikasi offline mandiri.
- Pemilih gambar Android disediakan ketika halaman meminta pemilihan file. Ini tidak mengubah aturan server Pertamina. Jika server mewajibkan foto kamera langsung, pemilihan galeri mungkin tetap ditolak.

CARA MEMBUAT APK:
1. Instal Android Studio pada komputer.
2. Buka folder SubsidiTepatWebView.
3. Tunggu Gradle Sync selesai.
4. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
5. APK debug biasanya muncul di app/build/outputs/apk/debug/app-debug.apk.

Kebutuhan:
- Android Studio versi yang mendukung Android Gradle Plugin 8.7.3.
- JDK 17.
- Koneksi internet saat build dan saat menggunakan aplikasi.

Keamanan:
Aplikasi hanya memuat domain resmi Subsidi Tepat. Jangan masukkan kredensial pada aplikasi atau situs yang tidak resmi.
