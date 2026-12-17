# Kirana Pintar Memasak (Versi 01)
Aplikasi edukasi memasak dan kuliner Indonesia. Dibuat oleh KIRANA CANTIK.
Kritik dan saran: WhatsApp 085604987866.

## Isi
18 resep dengan foto sendiri, link YouTube dan situs masakan, teks berjalan yang bisa diedit, kalkulator porsi, 10 rempah, 38 provinsi, 6 teknik dasar, 52 soal kuis, catatan, daftar belanja, menu mingguan, timer, konversi takaran, pencarian kuliner Google Maps, lencana dan streak, serta berbagi via WhatsApp.

## Unggah ke GitHub Pages
1. Buat repository baru di github.com (publik), misalnya `kirana-pintar-memasak`.
2. Tekan Add file > Upload files, unggah SEMUA isi folder ini (index.html, manifest.json, service-worker.js, folder assets) lalu Commit.
3. Buka Settings > Pages. Pada Source pilih Deploy from a branch, branch `main`, folder `/ (root)`, lalu Save.
4. Tunggu 1-2 menit. Alamat aplikasi: `https://NAMAKAMU.github.io/kirana-pintar-memasak/`.

## Pasang di layar utama Android
Buka alamat di Chrome, tekan menu tiga titik, pilih Tambahkan ke layar utama (Install app).

## Sinkron data ke GitHub
Aplikasi tidak punya server, jadi sinkron memakai repository data milik kamu sendiri.
1. Buat repository BARU yang PRIVAT, misalnya `kirana-data` (jangan pakai repo aplikasi yang publik, karena data bisa dibaca orang lain).
2. GitHub > Settings > Developer settings > Fine-grained tokens > Generate. Pilih hanya repo `kirana-data`, izin Contents: Read and write.
3. Di aplikasi: Profil > Sinkron GitHub, isi pengguna, nama repo, dan token, tekan Simpan, lalu Kirim data atau Ambil data.
Token hanya disimpan di perangkat. Fitur ini hanya berjalan setelah aplikasi dibuka dari GitHub Pages.

## Menambah data
Resep (REC), rempah (REMP), provinsi (DAE), teknik (TEK), dan soal (QS) ada di bagian DATA pada index.html.
