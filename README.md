# LuCode AI — Android starter project

Aplikasi Android sederhana untuk chat coding menggunakan endpoint OpenAI-compatible Hugging Face Inference Providers.

## Build APK
1. Upload project ini ke repositori GitHub.
2. Buka tab **Actions** dan jalankan workflow **Build LuCode APK**.
3. Setelah selesai, buka hasil run workflow dan unduh artifact `LuCode-debug-apk`.
4. Ekstrak ZIP artifact dan pasang `app-debug.apk` di Android. Android mungkin meminta izin instalasi dari sumber tersebut.

Atau buka project ini di Android Studio pada komputer, lalu jalankan `gradle assembleDebug`.

## Konfigurasi
Di aplikasi, tekan ⚙ dan masukkan Hugging Face token dengan akses Inference Providers, lalu model ID yang tersedia di akun/provider kamu. Model default hanya contoh; ketersediaan model dapat berubah.

Jangan membagikan token. Token disimpan di SharedPreferences lokal aplikasi, tetapi bukan penyimpanan terenkripsi tingkat tinggi. Gunakan token dengan hak minimum dan cabut token jika bocor. API bisa memiliki batas gratis atau biaya. Aplikasi tidak menjamin penggunaan API gratis.

## Batasan versi 1
- Memerlukan internet dan API token.
- Percakapan tidak disimpan setelah aplikasi ditutup.
- Tidak menjalankan kode yang dihasilkan.
- Model/provider dapat menolak request jika model tidak tersedia atau kuota habis.
