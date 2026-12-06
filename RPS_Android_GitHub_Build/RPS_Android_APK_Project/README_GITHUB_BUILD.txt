RPS Android - GitHub Cloud Build

Cara:
1. Buat repository GitHub baru bernama RPS-Android.
2. Upload seluruh isi folder RPS_Android_APK_Project ke root repository (jangan upload folder pembungkusnya).
3. Pastikan file .github/workflows/build-apk.yml ikut ter-upload.
4. Buka tab Actions, pilih "Build RPS Android APK", lalu klik Run workflow.
5. Setelah selesai, buka hasil run dan unduh artifact "RPS-Android-APK".
6. Ekstrak ZIP artifact; di dalamnya ada app-debug.apk.

Catatan:
- Ini APK prototipe desain. Belum terhubung ke login, Google Apps Script, atau data Google Sheets RPS.
- Jangan upload Code.gs produksi, URL rahasia, token, password, atau data pelanggan ke repository publik.
- Jika GitHub Actions dibatasi oleh kebijakan kantor, minta persetujuan IT atau gunakan akun/repository yang diizinkan.
