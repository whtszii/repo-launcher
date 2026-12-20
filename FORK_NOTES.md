# Nusa Launcher (fork dari ZalithLauncher)

Fork dari https://github.com/ZalithLauncher/ZalithLauncher, dilisensikan GPL-3.0 (lihat LICENSE).
Semua perubahan atas kode upstream wajib tetap open source dengan lisensi yang sama.

## Perubahan dari upstream
- Nama app, nama file APK, dan applicationId: `ZalithLauncher/gradle.properties`
- Signing release memakai keystore sendiri (env `KEYSTORE_PATH`, `KEYSTORE_PASSWORD`, `KEY_ALIAS`, `KEY_PASSWORD`); tanpa itu otomatis pakai debug.keystore
- Workflow CI diganti agar jalan di repo fork

## Cara build
1. Push ke GitHub milik Anda, buka tab Actions, jalankan "Build Nusa Launcher" lalu unduh APK dari Artifacts.
2. Lokal: Android Studio + JDK 17, `./gradlew jre_lwjgl3glfw:build` lalu `./gradlew ZalithLauncher:assembleRelease -Darch=arm64`.
3. (Opsional) CurseForge: isi secret `CURSEFORGE_API_KEY`.

## Ganti nama/ID
Edit `launcher_name`, `launcher_app_name`, `launcher_application_id` di `ZalithLauncher/gradle.properties`.
