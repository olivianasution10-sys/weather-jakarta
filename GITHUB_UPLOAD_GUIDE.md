# Upload ke GitHub dan buat APK tanpa VS Code

ZIP ini adalah proyek sumber yang sudah disiapkan untuk diunggah ke GitHub. Workflow GitHub Actions disertakan agar GitHub dapat membangun APK di cloud.

## 1. Buat repository GitHub
1. Masuk ke https://github.com
2. Login atau buat akun.
3. Klik tombol **New repository**.
4. Isi nama repository: `weather-jakarta`.
5. Pilih **Public** atau **Private** sesuai arahan dosen.
6. Klik **Create repository**.

## 2. Unggah isi ZIP ke repository
1. Ekstrak `weather-jakarta-github.zip` di komputer.
2. Buka repository yang baru dibuat di GitHub.
3. Klik **Add file** > **Upload files**.
4. Buka folder hasil ekstrak.
5. Pilih dan unggah SEMUA ISI folder `weather-jakarta` (bukan folder luarnya saja), termasuk folder tersembunyi `.github`.
6. Tunggu unggahan selesai, isi pesan commit misalnya `Upload Weather Jakarta project`, lalu klik **Commit changes**.

Penting: folder `.github/workflows` harus ikut terunggah. Folder itu berisi instruksi agar GitHub membuat APK.

## 3. Jalankan pembuatan APK
1. Di repository GitHub, klik tab **Actions**.
2. Pilih workflow **Build Android APK**.
3. Klik **Run workflow** > **Run workflow**.
4. Tunggu sampai proses selesai dan statusnya hijau (Success).

Workflow juga berjalan otomatis setiap kali ada perubahan yang diunggah ke branch `main`.

## 4. Unduh APK
1. Buka hasil workflow yang berstatus Success.
2. Gulir ke bagian **Artifacts** di bawah.
3. Klik `weather-jakarta-debug-apk`.
4. GitHub akan mengunduh ZIP yang berisi `app-debug.apk`.
5. Ekstrak ZIP tersebut untuk mendapatkan file APK.

## Catatan
- GitHub Actions membangun APK di server GitHub; komputer tetap perlu browser dan internet, tetapi tidak perlu VS Code atau Android Studio untuk proses build cloud ini.
- Akun/repository harus mengizinkan GitHub Actions. Pada repository publik, penggunaan runner standar tersedia sesuai kebijakan GitHub; akun privat dapat memiliki batas menit.
- APK yang dihasilkan adalah debug APK untuk pengujian, bukan signed release APK.
- File ZIP ini adalah kode sumber, bukan APK siap instal.
