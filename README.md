# RedesignPelemZamanNow

Aplikasi katalog film Android (Java): film yang sedang dan akan tayang, pencarian, favorit, pengingat harian, dan widget. Data dari TMDB.

## Yang bisa dicoba

- Buka menu samping untuk melihat film yang sedang tayang, akan tayang, favorit, atau untuk mencari film.
- Tandai film sebagai favorit dari halaman detail.
- Tambahkan widget film favorit ke layar utama ponsel.
- Jalankan modul `pelempavorit` untuk melihat daftar favorit dari aplikasi lain.

## Isi proyek

- `app/`: aplikasi utama
- `app/.../screen/`: halaman: sedang tayang, akan tayang, pencarian, favorit, dan detail
- `app/.../data/`: pengambilan data dari TMDB
- `app/.../db/`: penyimpanan favorit di SQLite dan ContentProvider
- `app/.../notification/`: pengingat harian pukul 07.00 dan film rilis hari itu pukul 08.00
- `app/.../widget/`: widget film favorit
- `pelempavorit/`: aplikasi kedua yang membaca daftar favorit

## Kebutuhan

- Android Studio 3.1 sampai Arctic Fox (2020.3.1), bisa diunduh dari [arsip Android Studio](https://developer.android.com/studio/archive)
- JDK 8
- Android SDK Platform 27
- Ponsel atau emulator Android 4.1 (API 16) ke atas
- Koneksi internet saat aplikasi dipakai

## Cara menjalankan

1. Unduh repo ini:

   ```bash
   git clone https://github.com/adammb86/RedesignPelemZamanNow.git
   ```

2. Buat API key sendiri di [TMDB](https://www.themoviedb.org/settings/api), lalu isikan ke `MyTMDBKey` di `gradle.properties`.
3. Buka foldernya di Android Studio, lalu pilih JDK 8 di **Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK**.
4. Tunggu sinkronisasi Gradle selesai, pilih modul `app` dan emulator atau ponsel, lalu tekan **Run**. Ulangi untuk modul `pelempavorit`.

Dari terminal, dengan JDK 8 dan perangkat yang sudah tersambung:

```bash
cd RedesignPelemZamanNow
./gradlew installDebug
```

Di Windows, pakai `gradlew.bat installDebug`.

## Catatan

- Kode ini belum membuat *notification channel*, sehingga notifikasinya tidak tampil di Android 8.0 (API 26) ke atas. Pakai emulator dengan API 25 atau di bawahnya.
- Proyek ini dibuat pada 2018 dengan Android Gradle Plugin 3.1.4. Android Studio yang lebih baru dari versi di atas meminta plugin itu diperbarui dulu, dan kodenya mungkin perlu disesuaikan.

## Sumber

Data film berasal dari [TMDB](https://www.themoviedb.org/). Proyek ini tidak berafiliasi dengan TMDB.
