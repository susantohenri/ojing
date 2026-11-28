# Ojing — Product Workflow & Planning

## 1. Konsep Aplikasi

Ojing adalah aplikasi Android untuk memutar koleksi musik berdasarkan paket/tema, bukan memilih lagu satu per satu.

Contoh koleksi:
- Ojing Full Bass
- Ojing Yeni Inka
- Ojing Viral
- Ojing Terbaru
- Ojing Nonstop

User memilih koleksi, menekan Play, lalu lagu diputar secara berurutan otomatis.

## 2. User Journey

### A. Pertama Kali Membuka Aplikasi

1. User membuka Ojing.
2. Aplikasi memeriksa apakah katalog sudah tersedia di penyimpanan lokal.
3. Jika belum tersedia, aplikasi otomatis mengambil katalog terbaru dari server.
4. Katalog disimpan ke database lokal (Room).
5. User melihat daftar koleksi Ojing.

### B. Membuka Aplikasi Berikutnya

1. Aplikasi menggunakan katalog lokal.
2. Aplikasi memeriksa versi katalog di server.
3. Jika versinya sama, aplikasi tetap menggunakan katalog lokal.
4. Jika ada versi baru, aplikasi menawarkan update kepada user.
5. Jika user menyetujui, aplikasi mengambil katalog terbaru dan mengganti katalog lokal.
6. Jika user menolak, aplikasi tetap menggunakan katalog lokal yang ada.

### C. Memilih Koleksi dan Memutar Lagu

1. User memilih koleksi, misalnya Ojing Viral.
2. User menekan Play.
3. Aplikasi memeriksa ketersediaan file media setiap lagu.
4. Jika file sudah tersimpan di perangkat, gunakan file lokal.
5. Jika file belum tersedia, aplikasi mengunduh media dari Cloudflare R2.
6. Setelah tersedia, media diputar menggunakan Media3.
7. Lagu berikutnya diputar otomatis sesuai urutan koleksi.

User tidak perlu memilih lagu satu per satu.

### D. Memilih Koleksi Lain

Contoh: user sebelumnya sudah memutar Ojing Viral, lalu memilih Ojing Terbaru.

1. Aplikasi memeriksa daftar lagu Ojing Terbaru.
2. Aplikasi mengecek media yang sudah tersimpan di perangkat berdasarkan identitas lagu.
3. Lagu yang sudah tersedia tidak perlu diunduh ulang.
4. Lagu yang belum tersedia diunduh saat dibutuhkan.
5. File lagu yang sama dapat digunakan oleh beberapa koleksi Ojing.

### E. Ketika Terjadi Gangguan Playback atau Download

1. Aplikasi mendeteksi kegagalan playback, buffering, download, atau koneksi.
2. Aplikasi menampilkan error dan memberi tahu user.
3. Aplikasi menawarkan opsi untuk mengunduh media.
4. User menentukan tindakan selanjutnya.

## 3. Workflow Pengelolaan Katalog

### A. Scraping dan Pengelolaan Data

Scraper dijalankan secara manual oleh owner ketika diperlukan. Tidak ada scraping terjadwal dan tidak dipicu oleh aktivitas user.

Alur:

1. Owner menjalankan scraper.
2. Scraper mengambil metadata katalog dari YouTube.
3. Data diproses dan disusun menjadi entitas:
   - Songs
   - Artists
   - Ojing
   - Ojing-Songs
4. Owner mengelola hasil scraping dan koleksi Ojing.
5. Owner memublikasikan katalog ke Cloudflare D1.
6. Versi katalog diperbarui.

Metadata lagu minimal:
- Song ID
- Title
- Artist ID
- Duration
- Thumbnail
- YouTube Video ID
- YouTube URL

Artist disimpan sebagai entitas terpisah agar biodata tidak perlu diulang pada setiap lagu.

### B. Sinkronisasi Katalog

- Database katalog cloud: Cloudflare D1.
- API/backend: Cloudflare Workers.
- Database lokal: Room (SQLite).
- Strategi update: full update, replace katalog lokal.
- User yang belum memiliki katalog lokal: otomatis mendapatkan katalog terbaru.
- User yang sudah memiliki katalog lokal: ditawari update jika tersedia versi baru.

## 4. Workflow Pengelolaan Media

### A. Penyimpanan Media

Keputusan:
- Sumber media: YouTube.
- Mekanisme pengadaan yang dipilih: yt-dlp.
- Cloud storage: Cloudflare R2.
- Local storage: Android Internal Storage.
- Media disimpan secara persisten, bukan cache sementara.
- Identitas penyimpanan media berdasarkan lagu, bukan koleksi Ojing.

### B. Download dan Playback

1. User menekan Play pada sebuah koleksi.
2. Aplikasi mengecek media lokal.
3. Jika tersedia, aplikasi langsung memutar file lokal.
4. Jika belum tersedia, aplikasi mengambil media dari R2.
5. Media disimpan secara lokal.
6. Media diputar menggunakan Media3.
7. Media yang sama dapat digunakan kembali oleh koleksi lain.

Detail implementasi pengadaan media dan pemrosesan sumber harus mengikuti mekanisme akses serta penggunaan konten yang diizinkan.

## 5. Arsitektur dan Penyimpanan

| Komponen | Teknologi | Fungsi |
|---|---|---|
| API / Backend | Cloudflare Workers | Menyediakan API aplikasi |
| Cloud Database | Cloudflare D1 | Menyimpan katalog |
| Cloud Media Storage | Cloudflare R2 | Menyimpan file media |
| Local Database | Room / SQLite | Menyimpan katalog lokal |
| Local Media Storage | Android Internal Storage | Menyimpan media offline |
| Playback | Android Media3 | Memutar audio/video |
| Analytics | Firebase Analytics (GA4) | Analitik penggunaan aplikasi |

Firebase tetap digunakan untuk GA4 dan layanan Firebase lain yang diperlukan, bukan sebagai database utama katalog.

## 6. Model Data

Entitas utama:

### Artists
- id
- name
- biography
- photo_url

### Songs
- id
- title
- artist_id
- duration
- thumbnail_url
- youtube_video_id
- youtube_url

### Ojing
- id
- name
- description
- thumbnail_url
- created_at
- updated_at

### Ojing-Songs
- id
- ojing_id
- song_id
- position

Relasi:
- Satu Artist dapat memiliki banyak Songs.
- Satu Song dapat masuk ke beberapa Ojing.
- Satu Ojing memiliki banyak Songs.
- Urutan lagu ditentukan oleh position.

### Catalog Metadata
- catalog_version
- updated_at

## 7. Fitur Aplikasi

### Katalog
- Daftar koleksi Ojing.
- Detail koleksi.
- Informasi lagu dan penyanyi.
- Update katalog.

### Playback
- Play / Pause.
- Next / Previous.
- Progress dan seek.
- Shuffle.
- Repeat.
- Playlist otomatis.
- Background playback.

### Offline
- Download media saat Play.
- Penyimpanan media lokal persisten.
- Penggunaan ulang media lintas koleksi.
- Playback tanpa koneksi internet.

### Preferensi User
- Pilihan audio atau video.
- Kualitas media.
- Batas ukuran download.
- Pengaturan download melalui Wi-Fi/mobile data.
- Notifikasi download.

## 8. Kompatibilitas Android Head Unit

Aplikasi perlu mempertimbangkan:
- Tampilan landscape.
- Kontrol playback yang mudah diakses.
- Background playback.
- Media session dan notification controls.
- Navigasi yang sederhana.

## 9. TBD — Dibahas Later

### A. Pengelolaan Media
- [ ] Kebijakan pembersihan file media lokal.
- [ ] Apakah user bisa menghapus media secara manual?
- [ ] Kapan file media boleh dihapus otomatis?
- [ ] Penanganan media yang gagal diunduh.

### B. Konfirmasi dan Preferensi User

Default berikut adalah usulan awal, belum keputusan final.

| Konfirmasi | Default |
|---|---|
| Download media untuk offline playback? | Ya, saat user menekan Play |
| Batas ukuran download sebelum meminta konfirmasi | 100 MB |
| Pilihan konten: musik audio atau video klip | Musik audio |
| Kualitas audio | Standard, misalnya 128 kbps |
| Kualitas video | 480p |
| Download menggunakan mobile data? | Tidak, Wi-Fi saja |
| Download otomatis lagu berikutnya? | Ya, selama masih dalam koleksi yang diputar |
| Download seluruh koleksi sekaligus? | Tidak |
| Tampilkan estimasi ukuran download? | Ya |
| Notifikasi ketika download selesai? | Ya |
| Jika ruang penyimpanan hampir habis | Minta konfirmasi user |
| Preferensi audio/video berlaku global atau per koleksi? | Belum ditentukan |

### C. Penanganan URL YouTube Invalid

- [ ] Jika YouTube Video ID atau URL sudah invalid, bagaimana status lagu di katalog?
- [ ] Apakah user diberi notifikasi?
- [ ] Jika file media sudah tersimpan lokal, apakah tetap bisa diputar? Default: ya.
- [ ] Apakah owner perlu melakukan validasi ulang katalog?

Usulan status lagu:
- `available`
- `unavailable`
- `unknown`

### D. Playback dan Download
- [ ] Detail UX ketika buffering.
- [ ] Retry download.
- [ ] Retry playback.
- [ ] Penanganan koneksi terputus.
- [ ] Penanganan download yang terhenti.
- [ ] Apakah download dapat dilanjutkan dari posisi terakhir?

### E. Infrastruktur dan Operasional
- [ ] Estimasi biaya Cloudflare D1, Workers, dan R2.
- [ ] Strategi backup database katalog.
- [ ] Monitoring penggunaan storage dan bandwidth.
- [ ] Strategi pengelolaan file media di R2.

## 10. Prinsip Produk

1. User memilih koleksi, bukan lagu satu per satu.
2. Playback berjalan otomatis dan berurutan.
3. Katalog disimpan lokal agar aplikasi tidak perlu mengambil seluruh katalog setiap kali dibuka.
4. User memiliki kendali atas update katalog jika sudah memiliki katalog lokal.
5. Media disimpan secara persisten dan dapat digunakan ulang lintas koleksi.
6. Offline playback merupakan fitur wajib.
7. Download dilakukan ketika user menekan Play.
8. Pengalaman penggunaan harus sederhana dan minim langkah.
