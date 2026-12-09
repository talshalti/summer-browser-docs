# Summer Browser 1.15.1

Dirilis 20 Juli 2026

Summer Browser 1.15.1 memperluas Aplikasi Summer dengan setelan dan widget, sekaligus menambahkan sistem “Sedang Diputar” lengkap. Browser mendapat isi otomatis untuk pembayaran dan profil multibahasa. Summer juga disiapkan untuk dibagikan melalui Mac App Store.

## Sorotan

- Menambahkan widget “Sedang Diputar” yang mengikuti audio dan video aktif antartab, menampilkan gambar atau pratinjau video langsung, dan menyediakan kontrol pemutaran, posisi, volume, penggantian sumber, dan fokus.
- Menambahkan widget dari aplikasi dengan eksekusi di sandbox, tindakan melalui host, ukuran prasetel responsif, seret, mode mengambang, dok, pelepasan, penyimpanan keadaan, dan kontrol visibilitas otomatis.
- Menambahkan setelan deklaratif untuk Aplikasi Summer, termasuk bagian, kolom bersyarat, validasi, nilai rahasia, kontrol setel ulang, dan konfigurasi yang disematkan di informasi aplikasi.
- Menambahkan isi otomatis kartu pembayaran tersimpan, dengan penyimpanan lokal aman, pengelolaan kartu, deteksi kolom, dan antarmuka pengaturan.
- Menambahkan pengemasan Mac App Store, hak aplikasi, dukungan runtime yang memperhitungkan sandbox, dan alat rilis otomatis.

## Aplikasi Summer dan widget

- Aplikasi kini dapat menyertakan satu atau lebih widget dan menampilkannya di bagian setelan “Aplikasi & Widget”.
- Menambahkan SDK widget yang dapat digunakan kembali untuk konteks aplikasi, tindakan host, seret, tampilan saat diam, dan streaming bingkai kanvas.
- Menambahkan batas izin widget dan validasi HTML, skrip, gaya, aset, serta perintah host yang disediakan aplikasi.
- Menambahkan dokumentasi khusus widget, cakupan skema, contoh, serta pengujian otomatis untuk siklus hidup, dok, sandbox, dan media.
- Menambahkan setelan CaptainWord yang dapat dikonfigurasi dan memindahkan opsinya ke kontrak setelan Aplikasi Summer.
- Informasi aplikasi mendapat tab “Setelan”. Deskripsi, metadata, lencana status, tindakan, pratinjau gambar, dan pengaturan tertanam terbaca jelas pada mode terang.

## Isi otomatis dan impor browser

- Menambahkan profil kartu pembayaran, tampilan merek kartu, kontrol edit dan hapus, dan pengisian otomatis formulir kartu kredit.
- Memperluas pengenalan kolom nama, alamat, kontak, dan pembayaran ke lebih banyak bentuk formulir yang digunakan sehari-hari.
- Meningkatkan isi otomatis pada formulir berbahasa Inggris, Ibrani, dan Arab, termasuk label kolom lokal, urutan alamat, dan tampilan profil.
- Menyederhanakan pengelolaan profil tersimpan, dengan avatar dan ringkasan lebih jelas, tampilan kosong, dan tata letak responsif.
- Menambahkan impor data browser ke pengenalan saat pertama dijalankan dan menampilkan tindakan impor saat tidak ada bookmark.

## macOS dan Mac App Store

- Menambahkan target build Mac App Store, dukungan profil provisioning dan hak aplikasi, paket universal, validasi, dan dokumentasi rilis.
- Menambahkan unduhan, sesi, dan akses file yang aman di sandbox, serta penanganan bookmark dengan cakupan keamanan terbatas.
- Meningkatkan migrasi bookmark Safari dan diagnostik migrasi.
- Menambahkan integrasi dengan setelan browser default di macOS dan identitas browser lengkap yang kompatibel dengan Chromium.
- Memperkuat pencarian di halaman, pemulihan tab, perilaku widget, dan cakupan pengujian pengenalan awal dalam paket macOS.

## Penyempurnaan browser dan media

- Menambahkan halaman bawaan `summer://error` untuk kegagalan navigasi.
- Meningkatkan pelacakan sesi media dan kontrol media ketika tab diaktifkan atau navigasi berubah.
- Pintasan desktop yang dibuat toko tetap ada setelah pembaruan aplikasi. Cara memulai lewat pintasan juga diperbaiki.
- Menambahkan bagian “Aplikasi & Widget” khusus untuk aplikasi terpasang dan widget aktif.

## Perbaikan

- Memperbaiki deteksi pembaruan yang dapat menawarkan pembaruan untuk versi yang sudah terpasang.
- Memperbaiki kontras ikon isi otomatis kata sandi tersimpan.
- Memperbaiki kontras informasi Aplikasi Summer pada tema terang. Tindakan utama yang disorot mendapat warna latar depan yang mengikuti tema.
- Memperbaiki urutan dan tampilan profil isi otomatis dalam bahasa dari kiri ke kanan maupun kanan ke kiri.
- Memperbaiki pintasan desktop agar instalasi yang dikelola toko tetap membuka tujuan yang dimaksud setelah pembaruan.

## Pengembangan dan rilis

- Mendokumentasikan kontrak pengaturan Aplikasi Summer dan widget serta memperluas skema manifes aplikasi.
- Menambahkan pengujian terfokus untuk kartu, profil isi otomatis, widget, setelan aplikasi, CaptainWord, kontrol media, integrasi macOS, migrasi Safari, kebijakan pembaruan, dan alur rilis.
- Memperbaiki konfigurasi pemeriksaan tipe UI rilis agar semua pemeriksaan mutu dapat dijalankan dari salinan kerja bersih.
