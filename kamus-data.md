# Kamus Data: YouTube Trending Indonesia

Tabel kerja: `youtube_trending_bersih.csv`, 172.347 baris, 28 kolom.
Satu baris = satu video pada satu tanggal trending.
Berkas mentah tidak diubah; tabel kerja adalah turunan dari trending.csv dan category.json.

## Kolom dari berkas mentah yang dipertahankan

| Kolom | Tipe akhir | Arti dan catatan |
|---|---|---|
| video_id | teks | ID video YouTube. Kosong pada 53.122 baris (30,8%), hampir semua dari 2021; baris ini dikeluarkan dari analisis video unik |
| publish_time | datetime (UTC) | Waktu video diterbitkan, format campuran di berkas mentah, diurai dengan format mixed |
| channel_id | teks | ID kanal |
| channel_name | teks | Nama kanal |
| title | teks | Judul video |
| local_title | teks | Judul versi lokal |
| description | teks | Deskripsi video, 6.655 baris kosong |
| local_description | teks | Deskripsi versi lokal, 6.655 baris kosong |
| tags | teks | Tag video, 25.199 baris kosong |
| category_id | bilangan | ID kategori YouTube, digabung ke category.json untuk nama kategori |
| trending_time | datetime (UTC) | Tanggal video masuk daftar trending |
| duration | teks | Durasi asli format ISO 8601 (contoh PT5M7S), dipertahankan apa adanya |
| dimension | teks | Dimensi video (2d/3d) |
| definition | teks | Definisi video (hd/sd) |
| caption | boolean | Ketersediaan takarir |
| license_status | boolean | Status lisensi |
| live_status | teks | Status siaran langsung |
| view | bilangan (float) | Jumlah view pada tanggal trending itu, 10 baris kosong |
| like | bilangan (float) | Jumlah like, 1.321 baris kosong |
| dislike | bilangan (float) | Jumlah dislike, 118.717 baris kosong (68,9%), tidak dipakai dalam analisis |
| favorite | bilangan | Jumlah favorit |
| comment | bilangan (float) | Jumlah komentar, 483 baris kosong |

## Kolom turunan

| Kolom | Tipe | Cara membuat |
|---|---|---|
| tanggal | tanggal | Tanggal dari trending_time |
| durasi_detik | bilangan (float) | duration diubah dari ISO 8601 ke detik; nilai ekstrem 1.336.820 detik dipertahankan dan dicatat |
| kategori | teks | Nama kategori dari category.json lewat category_id; id 29 yang tidak ada di kamus dilabeli "Tidak tercantum di kamus (id 29)" (486 baris) |
| jam_terbit | bilangan 0-23 | Jam dari publish_time, zona UTC seperti tersimpan |
| hari_terbit | teks | Nama hari dari publish_time (bahasa Inggris) |
| tahun_trending | bilangan | Tahun dari trending_time |

## Kolom mentah yang dibuang dari tabel kerja

allowed_region dan blocked_region (kosong di lebih dari 96% baris), thumbnail_url, thumbnail_width, thumbnail_height (blok kosong yang sama dengan blok video_id, 53.122 baris). Pembuangan hanya di tabel kerja; berkas mentah utuh.

## Berkas irisan untuk Sheets dan Excel

`youtube_trending_sheets.csv`, 172.347 baris, 9 kolom: video_id, channel_name, kategori, tahun_trending, tanggal, view, like, comment, durasi_detik. Di Excel ditambah dua kolom Power Query: engagement = (like + comment) / view bila komponen lengkap, dan bulan = teks tahun-bulan dari tanggal. Di Sheets kolom engagement dan bulan_trending dibuat sebagai kolom bantu di tab data.
