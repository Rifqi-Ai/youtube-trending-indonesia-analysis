# YouTube Trending Indonesia Analysis (2021-2023)

Analisis performa video trending YouTube Indonesia: kategori yang mendominasi, kanal yang paling konsisten, dan kaitan waktu terbit dengan lama video bertahan di daftar trending.

**Dashboard interaktif (HTML):** versi online di GitHub Pages: https://rifqi-ai.github.io/youtube-trending-indonesia-analysis/ (berkas sumbernya `index.html` di repo ini).
**Dashboard Google Sheets:** https://docs.google.com/spreadsheets/d/1yuJMntfYQhghn5OkOt1UVWrhEPTiAbWOl354TGAEcMw
**Dashboard Excel:** dibangun dari template Panel de ventas (iaExcel) di atas data yang sama; berkas tersedia pada penulis.

## Pertanyaan bisnis

1. Kategori apa yang mendominasi trending sepanjang periode, diukur dari jumlah kemunculan dan jumlah video unik?
2. Kanal mana yang paling konsisten masuk trending, dan berapa rata-rata view per kemunculannya?
3. Berapa lama video bertahan di trending, dan apakah jam serta hari terbit berkaitan dengan lama bertahan itu?

## Dataset

- Nama: Indonesia's Trending YouTube Video Statistics
- Pembuat: Syahrul Hamdani, di Kaggle: https://www.kaggle.com/datasets/syahrulhamdani/indonesias-trending-youtube-video-statistics
- Diekstrak dari YouTube API. Satu baris = satu video pada satu tanggal trending.
- Cakupan: 172.347 baris, trending 7 Februari 2021 sampai 1 September 2023.

## Metode

- Pembersihan dan analisis dengan Python (pandas) di Google Colab, satu sel per langkah, dicatat di notebook `Analisis_YouTube_Trending.ipynb`.
- Definisi metrik dikunci sebelum perhitungan: video unik dihitung dari video_id; engagement = (like + comment) / view per baris lalu dirata-rata per kelompok; lama bertahan = jumlah tanggal trending berbeda per video_id; nama kategori dari penggabungan category.json pada category_id.
- Audit kualitas data: 53.122 baris (30,8%) tidak memiliki video_id, hampir semuanya dari 2021 (92,13% baris 2021); analisis video unik memakai 119.225 baris yang ber-video_id (13.339 video unik) dan cakupannya dinyatakan terbuka. Kategori id 29 tidak ada di kamus dataset dan dilabeli "Tidak tercantum di kamus (id 29)".
- Gerbang rekonsiliasi: jumlah baris dan total view tabel kerja sama persis dengan berkas mentah (172.347 baris; total view 550.757.503.560).

## Temuan utama

- Entertainment terbanyak secara kemunculan (48.625) dan video unik (3.891). Music kedua untuk kemunculan (39.986) tetapi pertama untuk total view (208,2 miliar, 37,8%) dan engagement kategori bernama tertinggi (6,37%).
- Kanal paling konsisten: Nihongo Mantappu (1.234 kemunculan, 113 video unik). Rata-rata view per kemunculan tertinggi: HYBE LABELS (31,3 juta; total 29,2 miliar).
- Lama bertahan rata-rata 8,92 hari (median 8, terlama 37). Video yang terbit pukul 11.00 sampai 19.00 WIB bertahan 9,5 sampai 10,3 hari; yang terbit pukul 04.00 sampai 06.00 WIB hanya 5,1 sampai 6,3 hari. Kaitan ini korelasi, bukan bukti sebab akibat. Rincian lengkap di `temuan.md`.

## Berkas

- `index.html` — dashboard HTML interaktif (filter tahun dan kategori).
- `temuan.md` — dokumen temuan lengkap.
- `kamus-data.md` — arti dan tipe tiap kolom tabel kerja.
- `data/ringkasan_kategori.csv`, `data/tren_bulanan.csv`, `data/kanal_teratas.csv` — tabel ringkasan hasil analisis.
- `Analisis_YouTube_Trending.ipynb` — notebook pengerjaan (pembersihan, audit, analisis).

## Alat

Python, pandas, Google Colab, Google Sheets, Microsoft Excel.
