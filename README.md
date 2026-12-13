# Weather Jakarta

Aplikasi sederhana Ionic Vue + TypeScript untuk menampilkan waktu (`time`) dan temperatur (`temperature_2m`) dari Open-Meteo API.

## Catatan penting
Folder ini berisi kode sumber proyek, bukan file APK siap pasang. Untuk menjalankan dan membangun APK, komputer tetap memerlukan Node.js, Android Studio, dan Android SDK.

## Persiapan
1. Instal Node.js versi LTS: https://nodejs.org/
2. Instal Android Studio: https://developer.android.com/studio
3. Ekstrak ZIP ini.
4. Buka folder `weather-jakarta` di VS Code.
5. Buka Terminal di VS Code dan jalankan:

```bash
npm install
npm run dev
```

Vite akan menampilkan alamat lokal (biasanya http://localhost:5173).

## Membuat proyek Android
Setelah aplikasi web berhasil dijalankan:

```bash
npm run build
npx cap add android
npx cap sync android
npx cap open android
```

Di Android Studio tunggu Gradle Sync selesai, lalu pilih:
Build > Build Bundle(s) / APK(s) > Build APK(s).

APK debug biasanya berada di:
`android/app/build/outputs/apk/debug/app-debug.apk`

Jika `android` sudah pernah ditambahkan, lewati perintah `npx cap add android` dan jalankan `npx cap sync android`.

## API
Open-Meteo forecast API untuk koordinat Jakarta, timezone Asia/Jakarta, satu hari prakiraan.
