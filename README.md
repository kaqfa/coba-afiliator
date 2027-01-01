# Harness Afiliator

Satu folder kerja untuk membuat video afiliasi pendek dari foto produk dan rekaman suaramu sendiri. AI menulis naskah dan menjalankan alatnya, kamu yang menyetujui.

Repo ini dibuat untuk belajar cara kerja *harness* AI yang paling sederhana: struktur, aturan, skill (SOP), dan alat.

## Cara Memakai

1. Klik **Use this template**, lalu buat repo **Private** milikmu.
2. Unduh ke komputer dan buka foldernya di aplikasi AI yang dapat menjalankan perintah.
3. Minta AI memeriksa alat:

   > Baca PASANG.md, periksa alat apa saja yang belum ada, lalu minta izin saya sebelum memasangnya.

4. Mulai dari contoh yang tersedia:

   > Baca ATURAN.md, lalu buatkan naskah untuk produk/botol-minum.

5. Baca naskahnya. Kalau sudah cocok, jawab "setuju".
6. Rekam suaramu per adegan, simpan di `suara/` sebagai `01.m4a`, `02.m4a`, dan seterusnya.
7. Lanjutkan:

   > Rekaman sudah lengkap. Rakit videonya.

Untuk produk baru, salin folder `produk/botol-minum`, lalu ganti foto dan `fakta.md`.

## Isi Folder

| Berkas | Fungsi |
|---|---|
| `ATURAN.md` | Hal yang wajib dan dilarang, serta daftar skill |
| `PASANG.md` | Alat yang dibutuhkan dan cara memeriksanya |
| `CATATAN.md` | Riwayat pekerjaan dan pelajaran |
| `skill/` | SOP: tulis naskah, periksa naskah, rakit video |
| `produk/` | Satu folder untuk satu produk |
| `AGENTS.md`, `CLAUDE.md` | Mengarahkan aplikasi AI ke `ATURAN.md` |

## Batasan

- Tidak membuat adegan dengan AI. Gambarnya hanya dari foto yang kamu sediakan.
- Tidak mengunggah otomatis.
- Pemeriksaan naskah dilakukan oleh AI, jadi tetap baca sendiri sebelum menyetujui.

## Inspirasi

Alurnya terinspirasi dari [TikTok Viral Factory](https://github.com/Vanszs/Tiktok-Agentic-Video) karya Vanszs (lisensi MIT), yang memakai delapan agen AI. Repo ini jauh lebih sederhana dan ditulis dari awal, tanpa menyalin kodenya. Kalau butuh versi lengkap, pelajari proyek aslinya.

## Lisensi

MIT
