THE FINAL DECREE — ASSETS

Masukkan foto milikmu ke folder assets dengan nama berikut:
- ronova.png             : artwork/siluet Ronova di bagian intro dan hero
- ronova-eye.png         : ikon mata untuk tombol mini-game dan panel ramalan
- soobin-main.png        : foto utama persona di bagian biodata
- soobin-secondary.png   : foto tambahan (disiapkan untuk pengembangan berikutnya)
- chapter-1.png          : gambar Chapter I — The First Feather
- chapter-2.png          : gambar Chapter II — The Lost One
- chapter-3.png          : gambar Chapter III — The Return

Format yang disarankan: PNG atau WebP. Jika memakai WebP/JPG, ubah ekstensi path terkait di media.js.
Ukuran saran:
- ronova.png: portrait/vertical atau square besar, transparan bila memungkinkan
- ronova-eye.png: PNG transparan, square
- soobin-main.png: portrait vertical, latar boleh transparan atau foto biasa
- chapter images: landscape

Untuk mengubah biodata, edit bagian profile di media.js.
Jalankan dengan membuka index.html. Untuk hasil paling stabil, gunakan Live Server / local web server.
Mini-game menyimpan ramalan di localStorage: satu hasil per browser/perangkat. Menghapus data situs/browser akan menghapus penyimpanan itu.

VIDEO PEMBUKA RONOVA
- ronova-intro.mp4 : video cinematic pembuka, target durasi 15 detik.
  Letakkan video ini di folder assets dengan nama persis tersebut.
  HP: frame portrait hampir memenuhi layar (maksimal 84svh).
  Desktop: frame maksimal 1280x720, video tidak dipotong (object-fit: contain).
  Setelah video selesai, halaman utama tampil dengan transisi fade-in.
- Jawaban pertanyaan awal disimpan di localStorage agar tidak ditanya lagi
  pada kunjungan berikutnya di browser yang sama.
- Video otomatis diputar sekali per tab/sesi menggunakan sessionStorage.
  Klik artwork Ronova di bagian hero untuk memutar ulang kapan saja.
- Jika autoplay diblokir browser, pengunjung dapat mengetuk area video untuk memulai.
