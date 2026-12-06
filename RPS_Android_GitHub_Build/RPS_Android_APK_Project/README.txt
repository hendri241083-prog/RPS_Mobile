RPS WebMonitoring Android — Prototype APK project

Isi:
- app/src/main/assets/index.html : desain HTML RPS yang dibungkus ke aplikasi.
- app/src/main/java/com/facenote/rps/MainActivity.java : Android WebView launcher.
- app/build.gradle dan file Gradle : konfigurasi proyek Android.

Cara membuat APK:
1. Install Android Studio pada komputer.
2. Extract ZIP ini.
3. Android Studio > Open > pilih folder RPS_Android_APK_Project.
4. Tunggu Gradle Sync selesai (internet diperlukan saat pertama kali).
5. Pilih Build > Build Bundle(s) / APK(s) > Build APK(s).
6. APK debug tersedia di app/build/outputs/apk/debug/app-debug.apk.

Catatan:
- Proyek ini adalah APK pembungkus desain HTML offline.
- Belum terhubung ke Code.gs, Google Spreadsheet, autentikasi, role, notifikasi push,
  upload/download Excel, atau database RPS.
- Untuk integrasi operasional, backend dan alur login perlu disambungkan dan diuji.
