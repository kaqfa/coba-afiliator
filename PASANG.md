# Alat yang Dibutuhkan

1. Aplikasi AI di komputer yang dapat membuka folder dan menjalankan perintah.
2. FFmpeg, untuk merakit video.
   - Windows: `winget install Gyan.FFmpeg`
   - macOS: `brew install ffmpeg-full`, lalu ikuti petunjuk PATH yang ditampilkan
   - Ubuntu: `sudo apt install ffmpeg`
3. Ponsel, untuk memotret produk secara vertikal (9:16) dan merekam suara.

# Cara Memeriksa

- `ffmpeg -version` dan `ffprobe -version` menampilkan nomor versi.
- `ffmpeg -filters` memuat filter bernama `subtitles` dan `zoompan`.

Jika ada yang gagal, jelaskan masalahnya dan minta izin saya sebelum memasang.
