# SakuKu Mobile (Capacitor + PWA Wrapper)

Project mobile Android berbasis **Capacitor** untuk aplikasi **SakuKu** yang langsung terhubung ke hosting production:
`https://sakukurpl.vercel.app/`

Dibuat agar bisa dibuild dan di-release **sepenuhnya lewat CLI** menggunakan **Java + Gradle + Android Command Line Tools** (tanpa Android Studio).

---

## Struktur Project

- `capacitor.config.json` — Konfigurasi Capacitor (`appId: com.sakuku.app`, `server.url: https://sakukurpl.vercel.app`, `errorPath: offline.html`).
- `www/index.html` — Shell HTML PWA & redirect fallback.
- `www/offline.html` — Halaman offline otomatis ketika perangkat tidak punya koneksi internet.
- `www/manifest.webmanifest` & `www/sw.js` — Manifest dan service worker PWA.
- `android/` — Project native Android (Gradle + Java).
- `android/keystore.properties.example` — Contoh konfigurasi signing release.

---

## Prasyarat (Tanpa Android Studio)

Pastikan sudah terpasang:
- **Node.js** & **npm**
- **Java JDK 21** (`java` & `keytool`)
- **Android Command Line Tools** (`ANDROID_HOME=C:\Android`, `sdkmanager`, `platform-tools`, `build-tools`, `platforms;android-37.0`)
- **Gradle** atau wrapper `android\gradlew.bat`

---

## Perintah Build Harian (CLI)

> Catatan PowerShell: jika `npm` atau `npx` terblokir Execution Policy, gunakan `npm.cmd` dan `npx.cmd`.

### 1. Sinkronisasi perubahan config / `www/` ke Android
```powershell
cd "C:\Users\ACER AIO\Documents\PlatformIO\sakuku-mobile"
npx.cmd cap sync android
```

### 2. Build APK Debug (untuk testing di HP)
```powershell
cd "C:\Users\ACER AIO\Documents\PlatformIO\sakuku-mobile\android"
.\gradlew.bat assembleDebug
```
Output APK Debug:
`android\app\build\outputs\apk\debug\app-debug.apk`

Install langsung ke HP yang terhubung USB Debugging:
```powershell
C:\Android\platform-tools\adb.exe install -r app\build\outputs\apk\debug\app-debug.apk
```

---

## Cara Build & Upload Release (APK & AAB)

### Langkah 1: Buat Keystore Release (sekali saja)
Gunakan `keytool` bawaan Java JDK:
```powershell
cd "C:\Users\ACER AIO\Documents\PlatformIO\sakuku-mobile\android"
keytool -genkeypair -v -keystore sakuku-release.jks -alias sakuku -keyalg RSA -keysize 2048 -validity 10000
```
> **PENTING:** Simpan file `sakuku-release.jks` dan password-nya di tempat aman (jangan dihapus dan jangan di-commit ke Git). Kalau hilang, kamu tidak bisa meng-update aplikasi dengan Application ID yang sama di Play Store.

### Langkah 2: Buat `android/keystore.properties`
Salin `keystore.properties.example` menjadi `keystore.properties`:
```powershell
Copy-Item keystore.properties.example keystore.properties
```
Lalu isi dengan password yang kamu buat saat `keytool`:
```properties
storeFile=sakuku-release.jks
storePassword=PASSWORD_KEYSTORE_KAMU
keyAlias=sakuku
keyPassword=PASSWORD_KEY_KAMU
```

### Langkah 3: Naikkan Versi (setiap kali rilis baru)
Edit `android\app\build.gradle` di bagian `defaultConfig`:
- `versionCode` -> naikkan bilangan bulat (misal `1` -> `2` -> `3`)
- `versionName` -> ubah versi (misal `"1.0.0"` -> `"1.0.1"`)

### Langkah 4: Build Release AAB (untuk Google Play Store) & APK Release (untuk install langsung / GitHub Release)
```powershell
cd "C:\Users\ACER AIO\Documents\PlatformIO\sakuku-mobile\android"
.\gradlew.bat clean bundleRelease assembleRelease
```
Hasil build:
- **AAB (Google Play Store):** `android\app\build\outputs\bundle\release\app-release.aab`
- **APK Release (distribusi langsung / GitHub Releases):** `android\app\build\outputs\apk\release\app-release.apk`

Verifikasi signature APK dengan `apksigner` dari Android Build-Tools:
```powershell
C:\Android\build-tools\37.0.0\apksigner.bat verify --print-certs app\build\outputs\apk\release\app-release.apk
```

### Langkah 5: Upload Release
1. **Via Google Play Console (Rekomendasi untuk Play Store):**
   - Masuk ke [Google Play Console](https://play.google.com/console) -> buat aplikasi baru (`SakuKu`, Bahasa Indonesia, Gratis).
   - Lengkapi **App content** (Privacy Policy, Data Safety, Target Audience, Content Rating) dan **Store listing** (ikon 512x512, feature graphic 1024x500, screenshot HP).
   - Buka menu **Testing -> Internal testing** (atau **Production**) -> **Create new release**.
   - Upload file **`app-release.aab`**.
   - Isi **Release notes**, klik **Next -> Save -> Publish / Submit for review**.
   - (Jika Play Console meminta Play App Signing, pilih *Use Google-generated key* dan upload AAB yang sudah di-sign dengan `sakuku-release.jks` sebagai *upload key*).

2. **Via GitHub Releases / Distribusi Langsung (APK):**
   - **Manual:** File siap upload ada di folder `release/` (`SakuKu-v1.0.0.apk`, `SakuKu-v1.0.0.aab`, `SHA256SUMS.txt`, dan `RELEASE_NOTES.md`). Buka **Releases -> Draft a new release** di repo GitHub, buat tag `v1.0.0`, dan unggah file-file tersebut.
   - **Otomatis via GitHub Actions (`.github/workflows/android-release.yml`):**
     Tambahkan 4 *Repository Secrets* di **GitHub Repo -> Settings -> Secrets and variables -> Actions**:
     - `ANDROID_KEYSTORE_BASE64` — hasil base64 dari `android/sakuku-release.jks`:
       ```powershell
       [Convert]::ToBase64String([IO.File]::ReadAllBytes("android\sakuku-release.jks")) | Set-Clipboard
       ```
     - `ANDROID_KEYSTORE_PASSWORD` — isi `storePassword` dari `android/keystore.properties`
     - `ANDROID_KEY_ALIAS` — `sakuku`
     - `ANDROID_KEY_PASSWORD` — isi `keyPassword` dari `android/keystore.properties`

     Setelah itu cukup push tag `v*` ke GitHub:
     ```powershell
     git tag v1.0.0
     git push origin v1.0.0
     ```
     Workflow akan otomatis membuild APK & AAB bertanda tangan lalu menerbitkan GitHub Release beserta `SHA256SUMS.txt`.
