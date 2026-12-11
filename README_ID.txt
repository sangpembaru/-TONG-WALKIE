TONG-WALKIE — proyek sumber Android awal

STATUS PENTING:
- Ini adalah kode sumber awal, BUKAN APK siap pasang.
- Belum dikompilasi atau diuji pada perangkat fisik.
- Wi-Fi dirancang sebagai mode grup (host + maksimal 9 anggota).
- Bluetooth pada prototipe ini adalah koneksi RFCOMM satu lawan satu, bukan grup 10 HP.
- Prototipe ini belum memiliki enkripsi, penanganan tabrakan pembicara, kompresi audio, foreground service, atau pemulihan koneksi otomatis.
- Jangan gunakan untuk komunikasi darurat atau informasi rahasia.

Build:
1. Buka folder proyek ini di Android Studio/IDE Android yang mendukung Gradle.
2. Gunakan JDK 17 dan Android SDK 35.
3. Sync Gradle, lalu Build > Build APK(s).
4. APK biasanya muncul di app/build/outputs/apk/debug/app-debug.apk.

Uji Wi-Fi:
1. Sambungkan semua HP ke hotspot/router Wi-Fi yang sama (internet tidak dibutuhkan).
2. Di HP host, tekan JADIKAN HP INI HOST WI-FI.
3. Cari alamat IP lokal host pada detail jaringan Wi-Fi/hotspot.
4. Di HP anggota, masukkan IP tersebut lalu tekan GABUNG WI-FI.
5. Izinkan mikrofon, lalu tekan dan tahan tombol bicara.

Uji Bluetooth:
1. Pasangkan dua HP dari pengaturan Bluetooth Android.
2. Di HP host, tekan BUKA HOST BLUETOOTH.
3. Masukkan alamat MAC Bluetooth host pada HP kedua dan tekan SAMBUNG BLUETOOTH.
4. Izinkan akses Bluetooth dan mikrofon.

Catatan: Android versi baru membatasi akses alamat MAC dan Bluetooth; uji pada perangkat sasaran diperlukan.
