NUANU - TUGAS LAPANGA ANDROID

Ini adalah proyek Android Studio untuk membangun APK Android dari aplikasi web Nuanu.
APK belum dikompilasi di lingkungan ini karena Android SDK/Gradle tidak tersedia.

CARA BUILD DENGAN ANDROID STUDIO
1. Ekstrak ZIP.
2. Instal Android Studio versi terbaru dan Android SDK Platform 35.
3. Buka folder proyek Nuanu_Tugas_Lapanga_Android.
4. Tunggu Gradle Sync selesai.
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK debug akan tersedia di:
   app/build/outputs/apk/debug/app-debug.apk

CARA BUILD OTOMATIS DENGAN GITHUB
1. Buat repository GitHub baru dan upload semua isi folder proyek.
2. Buka tab Actions.
3. Jalankan workflow "Build Nuanu APK" (workflow_dispatch).
4. Unduh artifact "Nuanu-Tugas-Lapanga-APK" dari hasil workflow.

CATATAN
- Aplikasi Android membungkus web app di dalam WebView.
- Supabase URL dan anon/public key dimasukkan dari layar konfigurasi aplikasi.
- Foto dan GPS memerlukan izin Android.
- GPS memerlukan koneksi HTTPS dan persetujuan izin lokasi.
- Gunakan hanya Supabase anon/public key; jangan pernah menanam service_role key.
- APK debug cocok untuk uji internal. Distribusi produksi sebaiknya memakai signing key milik perusahaan.
