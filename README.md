# Prof SALEHUDDIN Creator
Package: `com.profsalehuddin.creator` · Android 10+ · Kotlin · Compose · Material 3 · Room

## Status
- Tahap 1 (selesai): struktur proyek, tema gelap, dashboard 13 modul, Room (18 tabel), Create Project & Project Library yang berfungsi.
- Tahap 2 (selesai, belum dikompilasi/diuji di perangkat): Video Editor + Export berbasis Media3 Transformer.
  - Import video/gambar/audio (SAF), timeline 2 track (video/gambar & audio), trim, split, urut, salin, hapus, kecepatan 0.25x–4x, volume, brightness/contrast/saturation, rotate, flip, preview ExoPlayer.
  - Export MP4: 400/480/720/1080/1440/2160 (hanya yang didukung encoder perangkat), FPS 24–60 (hanya turun), H.264/H.265, bitrate, estimasi ukuran, simpan ke Galeri/folder pilihan, progress.
  - Belum ada: reverse, transisi, keyframe, chroma key, masking, stabilisasi, teks/subtitle, watermark, PiP, multi-layer lebih dari 2 track, export di latar belakang, resume export.
- Tahap 3 (selesai, belum dikompilasi/diuji di perangkat): Audio Studio + Lyrics Studio.
  - Audio Studio (mandiri): decode audio, waveform, trim, pitch shift (Sonic), EQ bass/mid/treble, vocal presence, low-cut, noise gate, compressor, echo, reverb, gain, fade, normalize; 60 preset suara + 105 preset genre (parameter efek, disimpan di Room); preview & export WAV/M4A ke Music/ProfSalehuddinCreator.
  - Belum ada: vocal isolation, pitch correction/auto-tune, denoise AI, voice synthesis (butuh model AI lokal); volume automation; mixing multi-file (ada di timeline Video Editor).
  - Lyrics Studio (per proyek): lirik manual, impor TXT/SRT, ekspor SRT, tap-sync, atur waktu ±0,1 dtk, 100 gaya tipografi (10 font x 10 tema efek), glow/shadow/outline/gradient, karaoke, animasi, latar gradien/gambar, 6 preset, preview real-time, export MP4 (16:9, 9:16, 1:1).
  - Belum ada: auto subtitle (butuh model speech recognition lokal), paket 100 bahasa.
- Tahap 4 (selesai, belum dikompilasi/diuji di perangkat): Spectrum Studio + Loop Studio (keduanya mandiri, tanpa proyek).
  - Spectrum: analisis FFT lokal 30 fps (64 band), 100 gaya (10 tipe x 10 palet) — Circular, Linear, Wave, Bars Mirror, Neon, Minimalis, 3D, Equalizer, Radial Wave, Partikel; warna kustom, ukuran, posisi, sensitivitas, jumlah bar, latar gradien/gambar/video, durasi; preview real-time; export MP4 16:9/9:16/1:1.
  - Loop: Seamless, Crossfade, Reverse, Ping-pong; titik awal/akhir kustom; durasi target detik/menit/jam; musik latar ikut di-loop; preview berulang; cek sambungan (visual + audio) sebelum export.
  - Batasan: Reverse/Ping-pong/Crossfade hanya untuk rentang <= 60 dtk dan tanpa audio asli video; loop animasi belum ada; export hanya saat aplikasi terbuka.
- Tahap 5–10: belum dibangun. Modul terkait menampilkan status "belum diimplementasi".

## Build APK
Push ke GitHub → tab **Actions** → *Build APK* → unduh artifact `ProfSalehuddinCreator-debug-apk`.
Untuk APK release bertanda tangan, tambahkan keystore lewat GitHub Secrets.

## App logo
The PSC logo is included in `assets/psc-logo-original.png`.
Android launcher icon assets are installed under `app/src/main/res/mipmap-*` and registered in `AndroidManifest.xml` as `@mipmap/ic_launcher`.
An in-app drawable copy is available at `app/src/main/res/drawable/psc_logo.png`.
