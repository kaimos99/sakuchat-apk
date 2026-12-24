# Cara Membuat File APK SakuChat (Siap Install di Android)

Paket ini berisi seluruh source code **SakuChat** versi terbaru yang siap dibungkus menjadi aplikasi Android **`.apk`** menggunakan **Capacitor**.

## Isi Paket
- `www/index.html` — Aplikasi SakuChat lengkap (Chat AI ID/EN, Auto-Kategori, Tanggal Alami, Analisa 50/30/20, Backup Excel 3-Sheet, Dual Storage `localStorage` + `IndexedDB`).
- `package.json` — Konfigurasi dependensi Capacitor Android.
- `capacitor.config.json` — Konfigurasi identitas aplikasi (`id.sakuchat.app`, nama `SakuChat`).
- `.github/workflows/build-apk.yml` — Otomatisasi build APK gratis lewat GitHub Actions tanpa perlu install Android Studio.

---

## Cara 1 (Paling Mudah — Tanpa Install Android Studio)
1. Buat repository baru (boleh **Private**) di [GitHub](https://github.com/new).
2. Ekstrak ZIP ini, lalu upload semua file & folder (termasuk folder `.github/workflows/build-apk.yml`) ke repository tersebut.
3. Buka tab **Actions** di repository GitHub kamu.
4. Klik workflow **Build SakuChat Android APK** → tunggu proses build selesai (~3–5 menit).
5. Unduh file **`SakuChat-debug-apk`** di bagian **Artifacts**, ekstrak, lalu kirim file **`app-debug.apk`** ke HP Android dan install (izinkan *Install from unknown sources* jika diminta).

---

## Cara 2 (Lokal dengan Android Studio)
Pastikan sudah terpasang **Node.js 20+** dan **Android Studio** (dengan Android SDK & Java 17):

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

Di Android Studio:
1. Tunggu Gradle sync selesai.
2. Pilih menu **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
3. File **`app-debug.apk`** siap dipasang di HP Android dari folder `android/app/build/outputs/apk/debug/`.

## Penyimpanan Data di APK
Setelah dipasang sebagai APK Android, data transaksi, kategori, dan aturan AI tersimpan di penyimpanan internal privat milik aplikasi **SakuChat** (tidak ikut terhapus saat membersihkan cache Chrome). Data baru terhapus jika aplikasi di-uninstall atau di-clear data melalui Pengaturan Android. Untuk cadangan ekstra saat ganti HP, tetap gunakan tombol **Ekspor Excel** di tab **Riwayat**.
