# Rakit Video

Dipakai saat: status naskah `disetujui` dan rekaman di `suara/` sudah lengkap.

1. Periksa alat sesuai `PASANG.md`.
2. Cocokkan jumlah adegan dengan rekaman: adegan 01 memakai `suara/01.m4a`, dan seterusnya. Jika kurang, berhenti dan beri tahu saya.
3. Buat folder `kerja/` di folder produk. Semua berkas sementara disimpan di sana.
4. Ukur durasi setiap rekaman:

   ```
   ffprobe -v error -show_entries format=duration -of csv=p=0 suara/01.m4a
   ```

5. Buat klip setiap adegan. Ganti `FRAME` dengan durasi x 30, dibulatkan ke atas, dan `DETIK` dengan FRAME / 30:

   ```
   ffmpeg -y -i foto/01.jpg -i suara/01.m4a -filter_complex "[0:v]split[a][b];[a]scale=2160:3840:force_original_aspect_ratio=increase,crop=2160:3840,gblur=sigma=220:steps=3[bg];[b]scale=2160:3840:force_original_aspect_ratio=decrease[fg];[bg][fg]overlay=(W-w)/2:(H-h)/2,zoompan=z='1+0.0006*on':x='iw/2-iw/zoom/2':y='ih/2-ih/zoom/2':d=FRAME:s=1080x1920:fps=30,format=yuv420p[v];[1:a]aresample=48000,aformat=channel_layouts=stereo,apad[s]" -map "[v]" -map "[s]" -t DETIK -c:v libx264 -crf 18 -c:a aac kerja/01.mp4
   ```

6. Tulis `kerja/daftar.txt` berisi `file '01.mp4'` dan seterusnya, satu baris per klip.
7. Tulis `kerja/teks.srt` dari kolom "Teks layar". Waktu mulai setiap adegan adalah jumlah FRAME / 30 dari adegan sebelumnya. Teks yang lebih dari 22 karakter dipecah menjadi dua baris. Jangan pisahkan angka dari satuannya, misalnya "9 cm".
8. Gabungkan, tempelkan teks, dan ratakan volume:

   ```
   ffmpeg -y -f concat -safe 0 -i kerja/daftar.txt -vf "subtitles=kerja/teks.srt:force_style='FontSize=15,Bold=1,Outline=2,MarginV=70'" -af loudnorm=I=-14:TP=-1.5,aresample=48000 -c:v libx264 -crf 20 -c:a aac -movflags +faststart video.mp4
   ```

9. Ambil satu gambar dari tengah setiap adegan, lalu lihat apakah teksnya terbaca dan produknya tidak tertutup.
10. Perbarui `CATATAN.md`.

Selesai jika: ukuran video 1080x1920, selisih durasinya dengan total suara kurang dari setengah detik, dan semua teks terbaca.
