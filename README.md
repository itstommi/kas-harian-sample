# Kas Harian (sample)

Dashboard keuangan harian dengan identitas buku kas / struk belanja:
saldo besar di kartu struk bergaris perforasi, grafik pengeluaran 7 hari
yang bisa diketuk, rincian kategori bulan ini, dan catat transaksi
(masuk/keluar, nominal, kategori, keterangan, tanggal) yang tersimpan
lokal di HP pakai `localStorage`. Bahasa Indonesia, hijau daun pisang /
kunyit / merah bata, Plus Jakarta Sans + IBM Plex Mono.

Aplikasi web-nya satu file di `www/index.html`, dibungkus
[Capacitor](https://capacitorjs.com) jadi aplikasi Android.

## Download APK

Buka tab **Releases** di repo ini, ambil `kas-harian-debug.apk` dari
release terbaru, lalu pasang di HP Android.

Ini APK debug buat sample (belum ditandatangani resmi buat Play Store),
jadi Android akan minta izin "instal aplikasi dari sumber ini" saat
pertama kali memasang. Data transaksi tidak dikirim ke mana-mana,
semuanya tinggal di HP.

## Cara APK dibuat

Setiap push ke `main` (atau jalan manual lewat tab Actions),
GitHub Actions menjalankan `.github/workflows/build-apk.yml`:

1. `npm install` — pasang Capacitor
2. `npx cap add android` + `npx cap sync android` — buat proyek Android
3. `./gradlew assembleDebug` — compile APK
4. APK di-upload sebagai artifact dan diterbitkan sebagai Release

Folder `android/` sengaja tidak disimpan di repo karena dibuat ulang
oleh Capacitor setiap build.

## Jalan lokal (opsional)

```sh
npm install
npx cap add android
npx cap sync android
# buka folder android/ di Android Studio, atau:
cd android && ./gradlew assembleDebug
```

Buat lihat tampilan web-nya saja, buka `www/index.html` di browser.
