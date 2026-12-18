# HyperAI Engine A8+ — Shizuku Edition

Target awal: Samsung Galaxy A8+ SM-A730F, Stock ROM Android 9 (API 28), non-root.

## Isi versi awal
- Dashboard gelap sederhana.
- Status koneksi dan izin Shizuku.
- Informasi RAM dan kapasitas baterai.
- GitHub Actions untuk membangun APK debug.

## Batasan penting
Versi ini adalah **starter build**, bukan mesin optimasi penuh. Android membatasi kontrol CPU/kernel dan pengelolaan proses latar belakang tanpa hak istimewa khusus. Shizuku hanya memberikan akses melalui layanan ADB yang sedang berjalan dan izin yang disetujui pengguna. Jangan menganggap tombol izin sebagai bukti bahwa semua optimasi sudah tersedia.

## Build APK dari HP
1. Upload seluruh isi ZIP ini ke repository GitHub baru (ekstrak ZIP terlebih dahulu).
2. Pastikan file `.github/workflows/build-apk.yml` ikut ter-upload.
3. Buka tab **Actions** di GitHub.
4. Pilih **Build HyperAI Engine APK**, lalu **Run workflow**.
5. Setelah selesai, unduh artifact `HyperAI-Engine-A8-debug`.
6. Ekstrak artifact dan instal `app-debug.apk` di Galaxy A8+.

## Catatan teknis
- minSdk 28 (Android 9).
- targetSdk 28 untuk kompatibilitas awal pada Android 9.
- Shizuku API 13.1.5.
- APK debug belum ditandatangani sebagai rilis produksi.
