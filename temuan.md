# Rangkuman Temuan Proyek 2: Performa Video Trending YouTube Indonesia

Semua angka dari keluaran Colab Leira, sesi 26 Nov 2026 (28 sel).
Dataset: Indonesia's Trending YouTube Video Statistics (Kaggle,
Syahrul Hamdani), cakupan SELURUH periode atas keputusan Leira
26 Nov 2026: trending 7 Feb 2021 sampai 1 Sep 2023, 172.347 baris.

## Kualitas data (ringkas, log lengkap di notebook sel 19)

- Blok 53.122 baris (30,8 persen) tanpa video_id dan thumbnail:
  92,13 persen baris 2021; 2022 dan 2023 lengkap. Analisis video
  unik dan lama bertahan memakai 119.225 baris ber-video_id
  (13.339 video unik); cakupan diumumkan, bukan ditutupi.
- 24 video muncul di lebih dari satu kategori (selisih total unik
  per kategori 13.363 lawan 13.339 keseluruhan).
- Kategori id 29 (486 baris) tidak ada di kamus dataset, dilabeli
  "Tidak tercantum di kamus (id 29)".
- Rekonsiliasi lulus: baris 172.347 = 172.347, total view
  550.757.503.560 sama persis mentah lawan tabel kerja.

## Pertanyaan 1: kategori dominan

- Kemunculan: Entertainment 48.625 (28,21 persen), Music 39.986,
  People & Blogs 21.094, Gaming 16.486, Sports 14.790.
- Video unik: Entertainment 3.891, Music 2.480, Sports 1.638,
  Gaming 1.630, People & Blogs 1.533.
- Rata rata hari trending per video unik: Science & Technology
  tertinggi 11,81 (dari cuma 148 video), Travel & Events 10,96,
  Music 10,72, Entertainment 8,65, Sports 6,23, News & Politics 6,19.
- Bacaan: Entertainment menang karena volume. Music kuat di volume
  dan keawetan. News dan Sports cepat berganti.

## Pertanyaan 2: kanal paling konsisten

- Kemunculan terbanyak: Nihongo Mantappu 1.234 (113 video unik,
  rata rata view 2,04 juta), GadgetIn 1.181, SMTOWN 1.103,
  Ricis Official 1.088, TRANS7 OFFICIAL 1.064 (203 video unik).
- Rata rata view per kemunculan: HYBE LABELS 31,3 juta (total
  29,2 miliar, tertinggi), SMTOWN 20,2 juta (total 22,3 miliar).
- Kanal TV konsisten lewat pasokan video: TRANS7 203 video unik,
  RCTI 199, tapi rata rata view rendah (RCTI 0,88 juta).

## Engagement (definisi terkunci: (like + comment) / view per baris,
lalu dirata rata per kelompok)

- Per kategori bernama: Music tertinggi 6,37 persen, Entertainment
  4,95 persen, People & Blogs 4,84 persen, Gaming 4,58 persen.
  Terendah News & Politics 1,67 persen dan Sports 1,97 persen.
  Kelompok id 29 mencatat 7,67 persen tapi kecil dan tak bernama,
  tidak dijadikan tajuk.
- Per kanal: dikuasai kanal artis musik dan fandom (CHEN 35,9
  persen, SuperMVEVO 35,4 persen). Peringkat ini tanpa syarat
  jumlah kemunculan; dibaca di samping tabel konsistensi.

## Pertanyaan 3: lama bertahan dan waktu terbit

- Lama bertahan: rata rata 8,92 hari, median 8, maksimum 37.
  Video 1 hari: 1.298 (9,7 persen).
- Jam terbit (UTC) berpengaruh besar: terbit 04.00 sampai 12.00 UTC
  (11.00 sampai 19.00 WIB) bertahan 9,5 sampai 10,3 hari; terbit
  21.00 sampai 23.00 UTC (04.00 sampai 06.00 WIB) cuma 5,1 sampai
  6,3 hari. Kaitan, bukan bukti sebab akibat.
- Hari terbit berpengaruh kecil: Jumat 9,31 hari tertinggi, Sabtu
  8,24 terendah; rentang sekitar satu hari.
