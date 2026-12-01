# Ojing — Product Workflow & Planning

## 1. Konsep Aplikasi

Ojing adalah aplikasi Android untuk memutar koleksi musik berdasarkan paket/tema, bukan memilih lagu satu per satu. Selain pemutar musik bertema, Ojing menyediakan fitur nilai tambah untuk penggemar berupa **Biodata & Wallpaper Penyanyi** resolusi tinggi.

Contoh koleksi: Ojing Full Bass, Ojing Yeni Inka, Ojing Viral, Ojing Terbaru, Ojing Nonstop

User memilih koleksi, menekan Play, lalu lagu diputar secara berurutan otomatis. User juga dapat melihat biodata penyanyi dan mengunduh/memasang wallpaper penyanyi favoritnya.

## 2. User Journey

### A. Pertama Kali Membuka Aplikasi

1. User membuka Ojing.
2. Aplikasi memeriksa katalog lokal di Room.
3. Jika belum ada, aplikasi menyalin **seed catalog dari `assets/`** ke Room agar tampilan tidak kosong.
4. Jika online, aplikasi melakukan conditional GET ke `catalog.json` di GitHub raw (§3C). `304` → seed tetap dipakai; `200` → snapshot divalidasi lalu menggantikan isi Room dalam satu transaksi.
5. Jika offline dan seed tidak tersedia, tampilkan pesan "Katalog belum tersedia, hubungkan ke internet".
6. User melihat daftar koleksi Ojing.

### B. Membuka Aplikasi Berikutnya

1. Aplikasi langsung memakai katalog lokal (Room) tanpa menunggu jaringan.
2. Discovery: `GET` ke raw GitHub dengan header `If-None-Match: "<etag_lokal>"`. Ini tidak memblokir tampilan lokal.
3. `304 Not Modified` → katalog lokal tetap dipakai (0 byte download). `200 OK` → JSON berisi snapshot lengkap; validasi lalu terapkan langsung ke Room via `@Insert(onConflict = OnConflictStrategy.REPLACE)` dalam satu transaksi (Server Wins).
4. Tidak ada logika diffing manual: jika owner mengubah judul/metadata atau menambah lagu baru, data di Room langsung diperbarui otomatis.
5. Tidak ada request terpisah untuk daftar lagu — snapshot JSON sudah memuat seluruh koleksi, lagu, dan artis.

### C. Memilih Koleksi dan Memutar Lagu

Playback berjalan otomatis dan instan tanpa dialog modal atau toggle mode putar di Settings:

1. User memilih koleksi, misalnya Ojing Viral.
2. User menekan Play (atau tombol Putar).
3. Aplikasi memeriksa ketersediaan file media setiap lagu secara otomatis:
   - **Jika file sudah tersimpan di perangkat** → langsung putar file lokal (hemat kuota, instan).
   - **Jika file belum tersimpan dan perangkat online** → langsung putar via streaming dari Cloudflare R2 secara publik tanpa menyimpan file.
   - **Jika file belum tersimpan dan perangkat offline** → tampilkan pesan: *"Tidak ada koneksi internet dan lagu belum diunduh"*.
4. **Download untuk Offline:** User dapat mengunduh seluruh koleksi secara eksplisit dengan menekan tombol/ikon **"Download Koleksi"** di halaman detail Ojing. Seluruh lagu diunduh di background, dan setelah selesai, otomatis diputar secara lokal saat offline maupun online.
5. Lagu berikutnya diputar otomatis sesuai urutan koleksi (dari file lokal jika tersedia, atau stream jika online), secara gapless (tanpa jeda). Di akhir koleksi, loop kembali ke lagu pertama (loop all).

User tidak perlu memilih lagu satu per satu dan tidak terganggu oleh pop-up konfirmasi.

### D. Memilih Koleksi Lain

Contoh: user sebelumnya sudah memutar Ojing Viral, lalu memilih Ojing Terbaru.

1. Aplikasi memeriksa daftar lagu Ojing Terbaru dari katalog lokal.
2. Aplikasi mengecek media yang sudah tersimpan di perangkat berdasarkan identitas lagu.
3. Lagu yang sudah tersedia tidak perlu diunduh ulang.
4. Lagu yang belum tersedia diunduh saat dibutuhkan.
5. File lagu yang sama dapat digunakan oleh beberapa koleksi Ojing.

### E. Ketika Terjadi Gangguan Playback atau Download

1. Aplikasi mendeteksi kegagalan playback, buffering, download, atau koneksi.
2. Aplikasi menampilkan error dan memberi tahu user.
3. Aplikasi menawarkan opsi untuk mengunduh media.
4. User menentukan tindakan selanjutnya.

### F. Melihat Biodata & Mengakses Wallpaper Penyanyi

1. Dari detail koleksi atau mini-player saat lagu diputar, user dapat mengetuk nama penyanyi/artis.
2. Aplikasi menampilkan layar / modal Profil Penyanyi.
3. User dapat membaca biodata singkat penyanyi (disimpan lokal di Room dari `catalog.json`).
4. User dapat melihat foto penyanyi resolusi tinggi (`photo_url`).
5. Untuk menyimpan foto ke galeri, aplikasi menulisnya ke `MediaStore.Images` melalui `ContentResolver.insert()`. Di Android 10+ (API 29+) operasi ini tidak memerlukan izin storage; jika versi lebih lama didukung oleh `minSdk`, gunakan izin `WRITE_EXTERNAL_STORAGE` yang dibatasi dengan `maxSdkVersion="28"` dan minta saat runtime pada API 23–28.
6. Untuk menerapkan foto sebagai wallpaper, aplikasi menggunakan `WallpaperManager` dan mendeklarasikan izin `SET_WALLPAPER`.

## 3. Workflow Pengelolaan Katalog

### A. Scraping dan Pengelolaan Data

Scraper dijalankan secara manual oleh owner menggunakan **CLI ingestion script** (mis. Python/Node) ketika diperlukan. Tidak ada scraping terjadwal dan tidak dipicu oleh aktivitas user. Skrip ini mengotomatiskan penarikan metadata, ekstraksi/download audio via yt-dlp, upload ke R2, dan penyusunan `catalog.json` secara atomik untuk meminimalkan risiko kerapuhan yt-dlp dan kesalahan edit manual.

Alur:

1. Owner menjalankan script otomasi CLI.
2. Script menjalankan yt-dlp untuk mengekstrak metadata dan audio dari YouTube, lalu mengunggah file media ke bucket Cloudflare R2 publik.
3. Data diproses dan disusun menjadi entitas:
   - Songs
   - Artists
   - collections
   - collection_songs
4. Owner meninjau hasil metadata koleksi Ojing.
5. Script meng-generate `catalog.json`, dan owner memublikasikannya lewat commit baru di repository GitHub publik. **Tidak ada database katalog di server.**

Asumsi v1: Ojing bersifat 100% immutable setelah dipublish (termasuk judul, deskripsi, thumbnail, dan daftar lagu). Tidak ada fitur edit. Owner hanya bisa menambah Ojing baru atau menghapus Ojing utuh. ID Ojing menggunakan UUID global unik dan dilarang digunakan ulang. Jika ingin mengubah isi atau metadata koleksi, hapus Ojing lama lalu buat Ojing baru dengan UUID baru (mis. "Ojing Viral 2").

Metadata lagu minimal:
- Song ID
- Title
- Artist ID
- YouTube URL
- source_key (kunci unik untuk dedup lagu lintas Ojing)
- size_bytes (untuk konfirmasi ukuran unduhan; verifikasi hash SHA-256 ditiadakan dari client demi efisiensi)
- duration_ms (integer milidetik; diekstrak scraper yt-dlp dan disertakan di `catalog.json`)
- status (`available` | `unavailable` | `unknown` | `removed`)

Artist disimpan sebagai entitas terpisah agar biodata tidak perlu diulang pada setiap lagu.

### B. Format & Sumber Katalog

- **Source of truth:** satu file `catalog.json` di repository GitHub publik.
- **Pengiriman:** dibaca langsung dari `https://raw.githubusercontent.com/<owner>/<repo>/main/catalog.json`.
- Struktur minimal:

```json
{
  "version": 42,
  "publishedAt": "2026-11-29T10:00:00Z",
  "schemaVersion": 1,
  "minAppVersion": 1,
  "artists": [],
  "songs": [],
  "collections": [],
  "collectionSongs": []
}
```

- `version` = integer monoton yang dinaikkan owner tiap publish; jangan pernah reuse.
- `publishedAt` = timestamp UTC ISO 8601.
- Satu file = satu snapshot atomik._update terjadi lewat commit baru, bukan patch sebagian.
- Repository harus publik. **Jangan menyimpan token/PAT atau secret apa pun di APK.**
- Raw GitHub lewat CDN, sehingga update tidak instan (bisa tertunda beberapa menit). Untuk katalog ini hal itu diterima.
- Jika later dibutuhkan CDN lebih stabil, jsDelivr atau GitHub Pages bisa dipasang di depan tanpa mengubah format JSON.

### C. Sinkronisasi Katalog

- Database lokal tetap Room (SQLite).
- `Catalog Meta` menyimpan `version` (dari JSON), `etag` (header HTTP), dan `published_at` (dari JSON).
- Alur Sinkronisasi Sederhana:

  1. Saat aplikasi dibuka atau pull-to-refresh, HP mengirim `GET` ke raw GitHub dengan `If-None-Match: "<etag_lokal>"`.
  2. `304 Not Modified` → data belum berubah, 0 byte download, langsung pakai Room lokal.
  3. `200 OK` → ada update katalog dari owner. HP memvalidasi `schemaVersion` / `minAppVersion`, lalu memasukkan data snapshot ke Room dalam satu `@Transaction` menggunakan `OnConflictStrategy.REPLACE` (Server Wins).
  4. **Tanpa Diffing Manual:** Room / SQLite native secara instan meng-insert data baru dan meng-update data lama yang berubah tanpa perlu looping atau rekonsiliasi custom.
  5. Kolom lokal-only pada `songs` (`download_state`, `local_path`, `downloaded_at`) tidak disertakan dalam `catalog.json` dan harus dipertahankan saat sinkronisasi; Server Wins berlaku untuk kolom katalog.
  6. ETag baru disimpan di `Catalog Meta` untuk request berikutnya.
- 7. Aturan paksaan `minAppVersion`: jika `minAppVersion` di `catalog.json` > versi aplikasi saat ini, **tolak snapshot tersebut** — jangan terapkan ke Room. Pertahankan katalog lokal (seed/local) dan tampilkan pesan permintaan update (mis. "Perbarui aplikasi").
- 8. Forward-compat: parser katalog wajib **mengabaikan field `catalog.json` yang tidak dikenali**, supaya owner bisa menambah field opsional di commit mendatang tanpa membuat klien v1 error.
- Validasi `status` lagu dilakukan owner via scraper/backend, bukan client.
- Retry dengan backoff; jika GitHub tidak tersedia, tetap pakai katalog lokal.
- Seed catalog dibundel di `assets/` dan disalin ke Room saat first run.
- Ukuran snapshot ≈ 300 KB–1 MB untuk 1.000 lagu. Gunakan gzip/brotli. Di atas ~5 MB baru pertimbangkan delta update atau pecah file.

### D. Kontrak Media & Akses Langsung (Tanpa Backend/Worker)

- **100% Serverless & Backendless:** Tidak ada backend API dan **tidak ada Cloudflare Worker**.
- Katalog dibaca langsung dari raw GitHub (`catalog.json`).
- Media diakses langsung dari Cloudflare R2 publik via custom domain / CDN (mis. `https://media.ojing.app/{songId}.m4a` atau public bucket). Egress Cloudflare R2 100% gratis.
- Akses media bersifat publik ("loske wae", tanpa signed URL, tanpa token autentikasi, tanpa TTL).
- Format penamaan media konsisten: `{songId}.m4a` langsung dipetakan dari katalog.
- `schemaVersion` dan `minAppVersion` ada di `catalog.json`; client lama diminta update, bukan crash.

## 4. Workflow Pengelolaan Media

### A. Penyimpanan Media

Keputusan:
- Sumber media: YouTube.
- Mekanisme pengadaan yang dipilih: yt-dlp.
- Cloud storage: Cloudflare R2 (public bucket / custom domain CDN, diakses langsung tanpa Worker).
- Local storage: app-specific storage (`filesDir` / `getExternalFilesDir()`), bukan `cacheDir`, tanpa izin storage luas.
- Media disimpan secara persisten, bukan cache sementara.
- Identitas penyimpanan media berdasarkan lagu, bukan koleksi Ojing.

### B. Download dan Playback

1. User menekan Play pada sebuah koleksi:
   - File tersedia lokal → langsung putar file lokal.
   - File belum tersedia lokal & online → langsung stream dari URL publik Cloudflare R2.
   - File belum tersedia lokal & offline → tampilkan pesan koneksi / CTA unduh saat online.
2. Download offline dilakukan via aksi eksplisit user:
   - User menekan tombol/ikon **Download Koleksi** pada halaman Ojing.
   - Unduhan berjalan di background menggunakan Media3 `DownloadService`.
   - File yang selesai diunduh disimpan persisten di app-specific storage dan ditandai tersedia offline.
3. Media diputar menggunakan Media3 secara gapless.
4. Media yang sudah tersimpan di perangkat otomatis digunakan kembali oleh koleksi lain yang memuat lagu yang sama (dedup via `source_key`).

### C. Detail Mekanisme Unduhan

Mekanisme unduhan menggunakan implementasi resmi bawaan **Android Media3 (`DownloadManager` + `DownloadService` + `CacheDataSource`)**:
- **Native Media3 Handling:** Media3 menangani I/O download, chunked resume, penulisan file, disk caching, retry, dan notifikasi foreground service secara native. Tidak membuat download engine kustom (OkHttp, file `.part` manual, atau tracking byte manual ditiadakan).
- **Akses Media Permanen:** Media diakses langsung dari URL publik Cloudflare R2 tanpa token expiry.
- **Transisi Playback Mulus:** File yang sedang atau sudah diunduh dibaca langsung oleh ExoPlayer lewat `CacheDataSource` tanpa perlu logic pengalihan manual antara stream dan file lokal.
- **Konkurensi & Prioritas:** Media3 DownloadManager membatasi konkurensi unduhan (maksimal 2 lagu bersamaan).
- **Startup Cepat (Tanpa Rekonsiliasi Berat):** Tidak melakukan scanning disk penuh saat cold start aplikasi; pengecekan integritas file dilakukan secara lazy hanya saat lagu akan diputar atau dihapus.
- **Integritas Unduhan (SHA-256):** §3A menghilangkan verifikasi hash SHA-256 dari client demi efisiensi. Karena `catalog.json` tidak memuat SHA-256 (tidak ada referensi hash di katalog), klien hanya melakukan pengecekan minimum lokal setelah download selesai:
  - File tersedia di `filesDir`;
  - File tidak kosong;
  - `file.length() == size_bytes` (dari `catalog.json`).
  Jika pengecekan gagal, hapus file `.part` dan retry (bawaan Media3). Tidak ada hash SHA-256 yang disimpan.

Detail implementasi pengadaan media dan pemrosesan sumber harus mengikuti mekanisme akses serta penggunaan konten yang diizinkan.

### D. Error Taxonomy

| Kode | Penyebab | Aksi UI | Retry |
|---|---|---|---|
| `NETWORK` | Tidak ada koneksi | CTA retry | Ya, backoff |
| `TIMEOUT` | Server lambat | CTA retry | Ya, backoff |
| `SOURCE_GONE` | 404/410, takedown | Catat flag runtime sementara, skip playback saat ini; jangan ubah status katalog | Tidak |
| `STORAGE_FULL` | Ruang habis | Hentikan download, minta hapus | Setelah user hapus |
| `SIZE_MISMATCH` | Ukuran file tidak cocok | Hapus, unduh ulang | Sekali |
| `DECODER` | Format tidak didukung / file rusak | Tandai rusak, unduh ulang | Sekali |
| `PERMISSION` | Izin notifikasi/storage | Arahkan ke settings | Setelah user ubah |
| `DOWNLOAD_STALLED` | Download berhenti | Resume dari byte terakhir | Ya |

Kode error digunakan untuk penanganan runtime dan telemetry tanpa data identifikator; tidak disimpan sebagai data katalog. Untuk `SOURCE_GONE`, client dapat memakai flag runtime sementara (mis. `playback_error = true`) untuk melewatkan lagu pada playback saat itu saja. Flag tersebut tidak disimpan ke Room dan tidak mengubah `songs.status`; status katalog hanya diperbarui owner melalui snapshot katalog. Jangan retry `SOURCE_GONE` otomatis.

### E. Perilaku Saat Koneksi Berubah

Tidak ada batasan jenis jaringan (Wi-Fi/seluler/roaming) untuk streaming maupun download. Media3 menangani I/O, retry, dan notifikasi native tanpa constraint per jaringan. Koneksi putus → buffer → error → CTA retry/unduh.

### F. Detail Playback

- Buffering: spinner + "Menyiapkan lagu"; setelah ~5 detik tampilkan "Koneksi lambat" + opsi unduh.
- Resume posisi terakhir dan queue setelah proses mati.
- Shuffle: default off untuk koleksi kurasi (urutan kurasi tidak boleh hilang karena shuffle tidak sengaja).
- Seek di stream vs file pinned tetap akurat.
- AVRCP metadata (title/artist/artwork).

## 5. Arsitektur dan Penyimpanan

| Komponen | Teknologi | Fungsi |
|---|---|---|
| Source of truth katalog | GitHub repo publik, `catalog.json` | Menyimpan katalog; versi = commit |
| Pengiriman katalog | raw.githubusercontent.com | Conditional GET + ETag, tanpa API own-server |
| Cloud Media Storage | Cloudflare R2 (Public / CDN Domain) | Menyimpan dan menyajikan file media publik langsung |
| Local Database | Room / SQLite | Menyimpan katalog lokal + status unduhan |
| Local Media Storage | app-specific storage | Menyimpan media offline |
| Playback | Android Media3 | Memutar audio |
| Analytics | Firebase Analytics (GA4) | Analitik penggunaan aplikasi |
| Local Database | Room / SQLite | Menyimpan katalog lokal + status unduhan |
| Local Media Storage | app-specific storage | Menyimpan media offline |
| Playback | Android Media3 | Memutar audio |
| Analytics | Firebase Analytics (GA4) | Analitik penggunaan aplikasi |

Firebase tetap digunakan untuk GA4 dan layanan Firebase lain yang diperlukan. **Katalog tidak disimpan di Firebase maupun di database server; source of truth-nya adalah `catalog.json` di GitHub.**

## 6. Model Data

Entitas utama:

### Artists

- id (UUID global TEXT)
- name (nama penyanyi/artis)
- biography (teks profil dan biodata ringkas penyanyi)
- photo_url (URL gambar HD untuk foto profil dan wallpaper penyanyi)

Entitas `Artists` bersifat wajib karena menopang fitur Biodata & Wallpaper Penyanyi. Relasi `songs.artist_id -> artists.id` menghubungkan lagu dengan artis penyanyinya.

### Songs

- id (UUID global TEXT, dibuat sekali, tidak pernah di-regenerate atau di-reuse)
- title
- artist_id
- youtube_url
- source_key (UNIQUE, untuk dedup lagu yang sama lintas Ojing)
- size_bytes
- duration_ms (integer milidetik; berasal dari scraper yt-dlp dan disimpan di `catalog.json` serta Room)
- status (`available` | `unavailable` | `unknown` | `removed`)
  - `available`: lagu aktif & valid, bisa di-stream/unduh.
  - `unavailable`: sumber invalid/takedown; cegah unduhan & stream baru.
  - `unknown`: belum divalidasi owner (default lagu baru).
  - `removed`: dihapus dari katalog, skip dari playback.
- last_validated_at (epoch milliseconds UTC)
- download_state (status unduhan lokal; hanya di Room, default belum diunduh)
- local_path (path media lokal; hanya di Room, null jika belum diunduh)
- downloaded_at (epoch milliseconds UTC; hanya di Room, null jika belum diunduh)

Aturan ID lagu global:
- ID lagu dibuat sekali per lagu, bersifat global, dan tidak pernah di-regenerate.
- Lagu yang sama yang masuk ke beberapa Ojing harus menggunakan ID yang sama; deduplikasi lintas Ojing dilakukan melalui `source_key`.
- Jangan reuse ID lagu yang sudah dihapus.

Keputusan: `duration_ms` ditambahkan ke entitas `Songs` dan katalog `catalog.json`; `thumbnail_url` tidak ditambahkan ke `Songs`. Hanya entitas `collections` yang menyimpan `thumbnail_url`. Status unduhan (`download_state`, `local_path`, `downloaded_at`) disimpan langsung pada baris `songs` di Room; tidak ada tabel `downloads`. Progres byte dan retry ditangani Media3, bukan tracking kustom.

### Catalog Meta

- version (integer monoton dari `catalog.json`)
- etag (header HTTP dari raw GitHub)
- published_at (dari `publishedAt` di JSON, UTC)

### collections

- id (UUID global TEXT, tidak pernah digunakan ulang)
- slug
- name
- description
- thumbnail_url
- sort_order
- created_at (epoch ms UTC)
- updated_at (epoch ms UTC)

### collection_songs

- collection_id (REFERENCES collections.id)
- song_id (REFERENCES songs.id)
- position
- PRIMARY KEY (collection_id, song_id)
- UNIQUE (collection_id, position)

Relasi:
- Satu Artist dapat memiliki banyak Songs.
- Satu Song dapat masuk ke beberapa collections.
- Satu collections memiliki banyak Songs.
- Urutan lagu ditentukan oleh `position`.

Dalam kode/DB memakai `collections` dan `collection_songs`. Label "Ojing" tetap dipakai di UI.

## 7. Fitur Aplikasi

### Katalog

- Daftar koleksi Ojing.
- **Detail koleksi (wajib didefinisikan isi layarnya):**
  - Cover (thumbnail_url dari `collections`).
  - Judul (name) dan slug.
  - Deskripsi (description).
  - Jumlah lagu dalam koleksi.
  - Durasi total (dari `duration_ms` semua lagu, format mm:ss).
  - Daftar lagu: nama lagu, artis, status unduhan (tersedia/offline/berkas lokal).
  - Tombol **Download Koleksi** (eksplisit, sesuai §3C).
  - Keterangan terkait: koleksi ini juga ada di Ojing Lain, resume jika sudah pernah diputar.
- Artis, Biodata & Wallpaper

- Profil penyanyi: nama dan biodata ringkas.
- Wallpaper penyanyi: preview foto resolusi tinggi, unduh/simpan ke galeri perangkat, dan opsi terapkan langsung sebagai wallpaper HP.

### Playback

- Play / Pause.
- Next / Previous.
- Gapless playback antar lagu (crossfade ditiadakan di v1; Media3 mendukung gapless secara native).
- Shuffle.
- Repeat: loop all (kembali ke lagu pertama di akhir koleksi).
- Playlist otomatis.
- Background playback.

**Player, mini-player, dan antrean — UI & state (wajib didefinisikan):**
- Player utama (full screen): kontrol play/pause, next/previous, progress bar, seek, judul & artis, album art, queue progress.
- Mini-player (selalu di bawah home/menu): menunjukkan lagu yang sedang diputar, Next/Previous, pause/play, dan progress ringkas.
- Antrean (queue): tampilkan daftar lagu dalam koleksi yang sedang diputar, dengan state per lagu (sedang diputar, diunduh, belum diunduh, offline).
- State playlist: queue aktif (koleksi berjalan), pending (belum dimulai), dan selesai.
- Progress: user dapat seek; posisi direkam untuk resume.
- Shuffle: default off (sudah ditentukan di §9F).
- Repeat: loop all (default), disable sementara.

### Offline & Download

- Streaming R2 otomatis jika file belum diunduh (saat online).
- Unduh offline via tombol eksplisit **Download Koleksi** di detail Ojing.
- Playback offline instan untuk seluruh media yang sudah tersimpan di perangkat.
- Penyimpanan media lokal persisten (di `filesDir` / `getExternalFilesDir()`, bukan `cacheDir`, tanpa izin storage luas).
- Penggunaan ulang media lintas koleksi (deduplikasi via `source_key`).

### Pengaturan Aplikasi (Settings)

- **Pengelolaan Penyimpanan Offline:**
  - Menampilkan total ruang penyimpanan HP yang dipakai oleh file media Ojing.
  - Tombol **Hapus unduhan** per koleksi atau per lagu.
  - Tombol **Bersihkan semua unduhan** untuk menghapus seluruh media offline lokal.
  - Informasi: data offline akan terhapus saat uninstall aplikasi atau Clear data.
- Media disimpan di `filesDir` / `getExternalFilesDir()` (bukan `cacheDir`), tanpa izin storage luas.

## 8. Kompatibilitas Android Head Unit & Android Auto

Head unit dan Android Auto ditangani secara **less effort** tanpa membuat antarmuka khusus:
- **Zero Custom UI di V1:** Tidak membuat layout landscape khusus atau UI Car Mode terpisah di v1.
- **Otomatis via Media3 `MediaSessionService`:** Cukup mengimplementasikan `MediaSessionService` standar Media3. Sistem operasi Android Auto dan Android Head Unit otomatis merender kontrol media standar (Play, Pause, Next, Prev, judul lagu, dan nama artis) di dashboard mobil.
- **Kontrol Notifikasi & Lockscreen:** MediaSession otomatis menyediakan notifikasi sistem dan kontrol lockscreen di ponsel.

### Runtime & Format Android

- Playback: foreground service bertipe `mediaPlayback` via Media3 `MediaSessionService` (Android 14+).
- Download: Media3 `DownloadService`, bukan service yang selalu hidup.
- Android 13+: minta `POST_NOTIFICATIONS`; jika ditolak, progress tampil in-app.
- Audio focus: duck saat navigasi/notifikasi; pause saat Bluetooth/headphone putus.
- Audio: AAC/M4A (codec standar hemat resource).

### Android Manifest & Permissions

Deklarasikan izin berikut di `AndroidManifest.xml`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK" />
<uses-permission android:name="android.permission.FOREGROUND_SERVICE_DATA_SYNC" />
<uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
<uses-permission android:name="android.permission.SET_WALLPAPER" />
```

- `INTERNET` diperlukan untuk streaming dan unduhan; `ACCESS_NETWORK_STATE` untuk menentukan jalur online/offline.
- Deklarasikan `MediaSessionService` dengan `android:foregroundServiceType="mediaPlayback"`. Deklarasikan Media3 `DownloadService` dengan `android:foregroundServiceType="dataSync"`; untuk target Android 14+ (API 34+) tipe service dan izin foreground service yang sesuai wajib dideklarasikan.
- `POST_NOTIFICATIONS` harus ada di manifest dan diminta saat runtime pada Android 13+ (API 33+). Jika ditolak, tampilkan progress unduhan di aplikasi.
- Jangan meminta izin storage luas untuk menyimpan foto ke `MediaStore` pada Android 10+; batasan untuk Android versi lebih lama mengikuti `minSdk` final.

## 9. TBD — Dibahas Later

### A. Pengelolaan Media

- **Pembersihan media lokal:** user dapat menghapus unduhan per koleksi/per lagu atau membersihkan semua melalui Settings (§7).
- **Penghapusan otomatis:** eviction otomatis tidak digunakan pada v1; media dihapus melalui aksi manual user atau saat uninstall/Clear data (§7).
- [ ] Penanganan media yang gagal diunduh.
- **Hapus lagu:** user dapat menghapus media lokal per lagu; kosongkan `download_state`, `local_path`, dan `downloaded_at` pada baris `songs`.
- **Hapus Ojing:** hapus hanya baris `collection_songs` untuk koleksi itu. Jangan hard-delete `songs` yang masih direferensikan koleksi lain atau masih di-pin user. File lokal hanya dihapus jika tidak ada koleksi lain yang mereferensikan lagu tersebut dan lagu tidak di-pin user. Terapkan dalam satu transaksi dengan validasi referensi sebelum commit.

### B. Konfirmasi dan Preferensi User

Mode putar otomatis (stream jika belum ada lokal, putar lokal jika ada). Toggle global "Online vs Offline" dan modal konfirmasi ditiadakan dari Settings demi simplifikasi UX.

### C. Penanganan URL Sumber Invalid / Takedown

- Validasi status dilakukan oleh owner via scraper/backend, bukan oleh aplikasi client. Jadwalnya: manual saat scraper dijalankan (§3A); samakan dengan kata "berkala" bila ingin otomatis.
- **Aturan playback & download:**
  1. Jika file media **sudah diunduh lokal** (file ada & ukuran sesuai) → **tetap diputar**, abaikan status `unavailable`. Jangan hapus file lokal.
  2. Jika file media **belum diunduh** dan status `unavailable` → cegah unduhan baru, skip ke track berikutnya.
  3. Status `unknown` diperlakukan sebagai bisa diakses sampai ada hasil validasi.

### D. Playback dan Download

- [ ] Detail UX ketika buffering.
- [ ] Retry download.
- [ ] Retry playback.
- [ ] Penanganan koneksi terputus.
- [ ] Penanganan download yang terhenti.
- [ ] Apakah download dapat dilanjutkan dari posisi terakhir? Default: ya, via HTTP Range.
- [ ] Lirik lagu (synced / static LRC).

### E. Infrastruktur dan Operasional

- [ ] Pantau kuota storage R2 bulanan (< 10 GB). (Workers tidak digunakan).
- [ ] Pantau ketersediaan raw GitHub dan ETag; fallback tetap memakai katalog lokal.
- [ ] Tetapkan spending limit = $0 di dashboard Cloudflare.
- [ ] Batasi total penyimpanan file di Cloudflare R2 secara manual/pipeline (< 10 GB) agar tetap di free tier (eviction lokal di HP user tidak mempengaruhi kuota R2).
- [ ] Batasi ukuran `catalog.json` (target < 5 MB).
- [ ] Backup: riwayat commit GitHub sudah berfungsi sebagai histori katalog. Salinan opsional `catalog.json` bisa disimpan ke R2 secara manual.
- [ ] Monitoring: Cloudflare Analytics gratis + riwayat commit GitHub.
- [ ] Kurangi fitur atau hapus data lama saat mendekati batas, jangan upgrade ke berbayar.

### F. Fitur Spotify yang Bisa Diadaptasi untuk Ojing (Murni Ide / TBD)

> **Catatan Status (100% TBD):** Seluruh fitur di bawah ini berstatus **murni eksplorasi ide / belum diputuskan (TBD — To Be Decided)**. Tidak ada satu pun fitur di bagian ini yang sudah diputuskan untuk dikerjakan pada v1. Daftar ini hanya berfungsi sebagai bank ide untuk evaluasi post-v1.

#### F.1 Discovery & Personalization

| Fitur Spotify | Adaptasi untuk Ojing | Status |
|---|---|---|
| **Discover Weekly / Release Radar** | "Ojing Mingguan" — koleksi otomatis 20–30 lagu baru tiap minggu, dihitung lokal dari katalog | TBD |
| **Daily Mixes** | "Mix Harian" — 3–5 koleksi campuran otomatis per user dari riwayat putar lokal (Room) | TBD |
| **Artist / Song Radio** | "Radio Ojing" — antrean lagu serupa dari katalog yang sama | TBD |
| **Smart Shuffle / Enhance** | Tombol "Tambah Rekomendasi" di detail Ojing → sisipkan 3–5 lagu serupa (opt-in) | TBD |
| **Wrapped** | "Ojing Tahunanku" — statistik tahunan dari riwayat lokal: total jam, Ojing favorit, artis teratas | TBD |

#### F.2 Playback Experience

| Fitur Spotify | Adaptasi untuk Ojing | Status |
|---|---|---|
| **Crossfade** | Ditiadakan di v1 (Media3 butuh dual-player/custom AudioProcessor; high dev effort) | TBD / Ditiadakan |
| **Gapless Playback** | Native didukung Media3; diaktifkan untuk koleksi nonstop | Sudah Masuk v1 (§7) |
| **Sleep Timer** | 15/30/45/60 menit + "Akhir lagu ini" | TBD |
| **Equalizer Preset** | Bass Boost, Vocal, Flat, Custom 5-band — simpan di preferensi lokal | TBD |
| **Playback Speed** | 0.5x – 2.0x — opsi tambahan | TBD |
| **Canvas (Looping Visual)** | Artwork bergerak 3–8 detik per lagu | TBD |
| **Lyrics (Synced)** | LRC — butuh editor manual, ROI rendah | TBD |

#### F.3 Offline & Data Management

| Fitur Spotify | Adaptasi untuk Ojing | Status |
|---|---|---|
| **Download Quality** | Tidak masuk v1 (hanya satu rendition audio 128–160 kbps) | TBD |
| **Data Saver Mode** | Ditiadakan (tidak ada batasan jaringan) | Ditiadakan |
| **Offline Indicator** | Badge status tersedia offline di UI | TBD |
| **Smart Downloads** | Auto-unduh saat charging (opt-in) | TBD |
| **Storage Breakdown** | Tampilkan ukuran storage per Ojing + aksi hapus manual | Sudah Masuk v1 (§7) |

#### F.4 Social & Sharing

| Fitur Spotify | Adaptasi untuk Ojing | Status |
|---|---|---|
| **Share Teks Koleksi** | `Intent.ACTION_SEND` teks: "Dengarkan koleksi [Nama Ojing] di aplikasi Ojing!" | TBD |
| **Share ke Instagram Stories** | Template teks/artwork sederhana via Intent sharing | TBD |
| **QR Code Koleksi** | Generate QR di detail Ojing | TBD |
| **Friend Activity** | Tidak cocok (privasi, skala kecil) — skip | Ditiadakan |
| **Collaborative Playlist** | Tidak cocok (model kurasi owner) — skip | Ditiadakan |

**Opsi shareable untuk dipilih:**
- Share teks koleksi Ojing melalui Android share sheet.
- Share ke Instagram Stories dengan template teks/artwork.
- QR Code koleksi di halaman detail Ojing.

#### F.5 Home Unit & Automotive

| Fitur Spotify | Adaptasi untuk Ojing | Status |
|---|---|---|
| **Android Auto / Car Mode** | Otomatis lewat Media3 `MediaSessionService` (tanpa UI custom) | Sudah Masuk v1 (§8) |
| **Large Touch Targets** | Min 48dp, kontras tinggi, mode gelap default | TBD |
| **MediaSession + Notification** | Kontrol play/pause/next/prev di lockscreen & notifikasi | Sudah Masuk v1 (§8) |
| **Voice Commands** | "Putar Ojing Viral", "Lagu berikutnya" via Google Assistant | TBD |

#### F.6 Engagement & Retention

| Fitur Spotify | Adaptasi untuk Ojing | Status |
|---|---|---|
| **Daily Streak** | "Hari ke-X memutar musik" — badge kecil di home | TBD |
| **First Play Bonus** | Putar Ojing baru pertama kali → animasi kecil + pesan sapa | TBD |
| **Listening History** | "Baru Diputar" di home — 5 Ojing terakhir (disimpan lokal) | TBD |
| **Continue Listening** | Lanjutkan dari posisi terakhir per Ojing | TBD |

#### F.7 Monetization & AdMob Synergy

| Fitur Spotify | Adaptasi untuk Ojing | Status |
|---|---|---|
| **Ad-Free Session** | Rewarded ad 30 detik → 30 menit bebas iklan | TBD |
| **Native Ad in Catalog** | "Ojing Sponsor" di daftar koleksi — label jelas | TBD |
| **Interstitial at Natural Break** | Antar Ojing, bukan di tengah lagu — frequency cap 1/15 menit | TBD |
| **Banner Persistent** | Banner kecil di bottom home/detail — refresh 60 detik | TBD |

#### F.8 Status Keputusan: Belum Ada yang Diputuskan (100% TBD)

Seluruh fitur turunan Spotify di atas tidak ada yang diputuskan untuk dikerjakan pada v1. Scope v1 murni difokuskan pada:
1. Pemutar musik koleksi bertema secara berurutan & gapless.
2. Download offline via tombol eksplisit.
3. Fitur penggemar: Biodata ringkas & Wallpaper penyanyi HD.
4. Integrasi standar MediaSession (notifikasi & kontrol Head Unit otomatis).

### Rencana Biaya Nol & Trigger Pembayaran

Tujuan: **$0 per bulan**, tanpa layanan berbayar.

**Susunan biaya:**
- GitHub (repo publik untuk `catalog.json`): gratis.
- Cloudflare R2: free tier 10 GB-month, egress gratis.
- Cloudflare Workers: tidak digunakan (0 request, 0 biaya).
- Tidak ada D1, tidak ada database server, tidak ada monitoring berbayar.

**Langkah yang harus dipersiapkan:**
- Tetapkan spending limit = $0 di dashboard Cloudflare.
- Pantau kuota storage Cloudflare R2 bulanan (< 10 GB).
- Pantau ketersediaan raw GitHub; aplikasi sudah punya fallback katalog lokal.
- Batasi total volume file media di Cloudflare R2 oleh owner (< 10 GB) agar tetap di free tier.
- Batasi ukuran `catalog.json` agar nyaman diunduh.
- Backup: histori commit GitHub + salinan manual `catalog.json` ke R2 bila perlu.
- Monitoring: Cloudflare Analytics gratis.

**Trigger yang harus dihindari:**
- R2 storage > 10 GB-month → tagihan $0.015/GB-month.
- GitHub raw mengalami rate limit/abuse → mitigasi dengan conditional GET, backoff, dan cache lokal.

**Aksi saat mendekati batas:** kurangi fitur atau hapus data lama. Jangan upgrade ke berbayar.

### Konsistensi Istilah

Kesepakatan penulisan yang sudah dipakai di seluruh dokumen ini:

| Istilah | Keputusan |
|---|---|
| "TBD — Dibahas Later" | "TBD" atau "Belum diputuskan" |
| Ojing (UI) vs collections (kode) | Label UI "Ojing"; di kode/DB `collections` dan `collection_songs` |
| `Ojing-Songs` | `collection_songs`, snake_case, composite PK tanpa field `id` |
| "Android Internal Storage" | "app-specific storage (`filesDir` / `getExternalFilesDir`)" |
| `status` lagu | 4 nilai: `available`, `unavailable`, `unknown`, `removed` |
| `created_at` / `updated_at` | epoch milliseconds UTC |
| Urutan koleksi di home | memakai `sort_order` |

Tujuan: tidak ada perbedaan istilah antara dokumen, kode, dan database.

### Keputusan Desain

| # | Keputusan | Hasil | Status |
|---|---|---|---|
| 1 | Sumber katalog | `catalog.json` di GitHub publik, dibaca via raw | Selesai |
| 2 | Database katalog server | Tidak ada (D1 dihapus) | Selesai |
| 3 | ID lagu global | UUID sekali + `source_key` UNIQUE | Selesai |
| 4 | Seed catalog | Bundle di `assets/` | Selesai |
| 5 | Hapus Ojing | Hapus baris `collection_songs`; jangan hard-delete lagu yang masih direferensikan; file lokal mengikuti aturan referensi §9A | Selesai |
| 6 | `duration_ms` / `thumbnail_url` per lagu | `duration_ms` ditambahkan; `thumbnail_url` tidak ditambahkan | Selesai |
| 7 | Budget storage & eviction | Pengelolaan manual per koleksi/lagu & tombol bersihkan semua (LRU otomatis ditunda) | Selesai |
| 8 | Auth & anti-abuse | Tidak ada / Publik (loske wae, tanpa Worker, tanpa token) | Selesai |
| 9 | Akses media | Direct URL dari Cloudflare R2 publik / custom domain CDN | Selesai |
| 10 | Jadwal validasi lagu | Manual saat scraper dijalankan; samakan dengan §9C | TBD |
| 11 | Download engine | Media3 DownloadManager + DownloadService native (tanpa custom engine) | Selesai |
| 12 | Head Unit & Android Auto | MediaSessionService native Media3 (tanpa layout UI car mode khusus di v1) | Selesai |
| 13 | Mekanisme Share | Intent.ACTION_SEND teks biasa (tanpa web preview server) | TBD |
| 14 | Sinkronisasi Katalog | Room OnConflictStrategy.REPLACE / Server Wins (tanpa manual diffing) | Selesai |

## 11. Keputusan Tambahan (Owner)

Keputusan ini ditambahkan atas arah owner dan menjadi bagian dari `DISCUSSION.md`.

### G-2 — Legalitas Konten YouTube & Foto Artis
- Konten YouTube dan foto artis dianggap **urusan internal**; review legalitas **dilewati (skip)**.
- **Dilarang mempublikasikan apa pun yang terkait YouTube ke Play Store atau aplikasi klien**, termasuk artikel yang dibuat untuk keperluan promosi dan backlink.
- Keputusan ini mencakup item **D-03** dan gate **G-2**.

### G-3 — Package Name & Status Aplikasi
- Package name / `applicationId` final: `com.henrisusanto.creativeislandhub`
- Aplikasi Ojing adalah **repack / update dari aplikasi existing** dengan package name di atas, **bukan** aplikasi baru.
- Keputusan ini mencakup item **D-04** dan bagian package name dari gate **G-3**. (Folder `./android` belum disediakan — lihat D-05/P-01.)

---

## 10. Prinsip Produk

1. User memilih koleksi, bukan lagu satu per satu.
2. Playback berjalan otomatis dan berurutan (playlist berurutan, bukan mix panjang), secara gapless (tanpa jeda).
3. Katalog dibaca dari `catalog.json` di GitHub dan disimpan lokal di Room; aplikasi tidak bergantung pada database katalog di server.
4. Ojing bersifat immutable setelah publish; ubah isi dengan membuat Ojing baru, bukan mengedit yang lama.
5. Media disimpan secara persisten dan dapat digunakan ulang lintas koleksi.
6. Offline playback tersedia untuk media yang sudah diunduh ke perangkat.
7. Playback otomatis: utamakan file lokal jika sudah ada, fallback streaming R2 jika online, dan unduh offline dilakukan via tombol download eksplisit di halaman koleksi.
8. Di akhir koleksi, loop kembali ke lagu pertama (loop all).
9. Pengalaman penggunaan harus sederhana dan minim langkah.
