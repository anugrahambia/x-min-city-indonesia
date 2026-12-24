# X-Min City Indonesia

Eksplorasi waktu jalan kaki aktual ke fasilitas sehari-hari (POI) per kelompok usia dan jenis kelamin, pada grid heksagon H3 resolusi 10 (sekitar 0,015 km²), untuk kota-kota di Indonesia.

**Dashboard:** https://anugrahambia.github.io/x-min-city-indonesia/

Kota yang tersedia saat ini: **Jakarta**. Kota lain menyusul.

*English summary: an interactive explorer of network walking times from every H3 resolution-10 hexagon to the nearest everyday facilities, by age group and sex, for Indonesian cities. Data and interface are kept separate: the app loads the city data listed in `data/kota.json`.*

## Struktur repo

```
index.html                 aplikasi (berjalan sepenuhnya di browser)
data/
  kota.json                daftar kota yang tersedia dan lokasi file datanya
  Jakarta/
    Jakarta_indikator_hex_populasi_lengkap.parquet
```

Aplikasi dan data dipisah. Mengubah aplikasi cukup dengan mengubah `index.html`, dan memperbarui data cukup dengan mengganti file di `data/`.

## Cara pakai

- **Daring:** buka tautan aplikasi di atas. Data kota dimuat otomatis, dan kota lain bisa dipilih di bilah samping.
- **Lokal:** browser memblokir pemuatan otomatis bila `index.html` dibuka langsung sebagai file. Ada dua cara:
  - jalankan server lokal di folder repo, misalnya `python3 -m http.server`, lalu buka `http://localhost:8000`; atau
  - buka `index.html` lalu seret file `.parquet` ke kotak unggah. File hanya dibaca di browser dan tidak dikirim ke mana pun.

## Data

Satu baris mewakili satu heksagon H3 resolusi 10.

| Kolom | Isi |
|---|---|
| `index` | ID heksagon H3 |
| `kelurahan`, `kecamatan`, `kota` | Wilayah administrasi tempat titik tengah heksagon berada |
| `kategori_pusat` | `pusat`, `non-pusat`, atau `lainnya` (klasifikasi pusat kota aktual) |
| `tersambung` | `1` bila heksagon tersambung ke jaringan jalan |
| `pop_<profil>` | Jumlah penduduk WorldPop 2026 per profil (orang) |
| `t5_<profil>_<subkategori>` | Median waktu jalan kaki ke 5 POI terdekat (menit), level subkategori |
| `t1_<profil>_<subkategori>` | Waktu jalan kaki ke POI terdekat (menit), level subkategori |
| `t5_<profil>_<Kategori>`, `t1_<profil>_<Kategori>` | Median subkategori yang relevan dalam satu kategori (menit), level kategori |

`<profil>` adalah kelompok usia dan jenis kelamin (`L` laki-laki, `P` perempuan):

| Profil | Usia | Kecepatan L / P (km/jam) |
|---|---|---|
| `anak_5_9` | 5–9 | 4,54 / 4,54 |
| `anak_10_14` | 10–14 | 4,54 / 4,54 |
| `remaja` | 15–19 | 5,01 / 5,07 |
| `dewasa` | 20–59 | 5,14 / 5,05 |
| `lansia_awal` | 60–74 | 4,45 / 4,25 |
| `lansia_akhir` | 75+ | 3,49 / 3,38 |

Kolom waktu hanya ada untuk subkategori yang relevan bagi kelompok usia tersebut. Contohnya, tidak ada kolom Edukasi untuk lansia.

### Metode singkat

1. Jaringan jalan pejalan kaki dibangun dari OpenStreetMap. Titik asal (pusat heksagon) dan POI ditempelkan ke ruas jalan terdekat, dengan batas 250 m.
2. Jarak jaringan ke *k* POI terdekat per subkategori dihitung dengan Dijkstra multi-sumber (k = 5).
3. Jarak diubah menjadi waktu dengan kecepatan jalan kaki tiap profil.
4. Semua agregasi memakai **median**.
5. Penduduk WorldPop 2026 (100 m) dibagi ke heksagon secara proporsional menurut luas irisan piksel dan heksagon.

## Lisensi

- **Kode** (`index.html`): [MIT](LICENSE). Bebas dipakai, diubah, dan disebarluaskan, dengan tetap mencantumkan pemberitahuan hak cipta.
- **Data** (`data/`): [CC BY 4.0](LICENSE-DATA). Bebas dipakai dan diolah, dengan atribusi.
- `index.html` juga memuat [hyparquet](https://github.com/hyparam/hyparquet) (MIT, © Hyperparam) untuk membaca file parquet.

**Permintaan (bukan syarat lisensi):** kami sangat menghargai bila Anda menghubungi kami sebelum menggunakan data atau aplikasi ini, agar kami dapat membantu dan mengetahui pemanfaatannya.

**Kontak:** anugrahambia@gmail.com

### Atribusi sumber data

- Jaringan jalan dan POI: © kontributor [OpenStreetMap](https://www.openstreetmap.org/copyright), tersedia di bawah Open Database License (ODbL).
- Penduduk: [WorldPop](https://www.worldpop.org/) 2026, estimasi per usia dan jenis kelamin, 100 m (CC BY 4.0).
- Batas kelurahan: Badan Informasi Geospasial (BIG), batas desa/kelurahan skala 1:10.000.

### Sitasi yang disarankan

> X-Min City Indonesia: walking time to everyday facilities by age group and sex on H3 resolution-10 hexagons (2026). https://github.com/anugrahambia/x-min-city-indonesia

## Menambah kota

1. Salin `<Kota>_indikator_hex_populasi_lengkap.parquet` ke `data/<Kota>/`.
2. Tambahkan satu baris ke `data/kota.json`:
   ```json
   {"kota": "<Kota>", "file": "data/<Kota>/<Kota>_indikator_hex_populasi_lengkap.parquet"}
   ```
3. Commit dan push.

Catatan pengembangan: tampilan *Hierarki vs SNI* masih memakai jumlah POI Jakarta yang tertanam di `index.html` (`SNIDATA`). Bagian ini perlu dibuat per kota sebelum kota lain ditambahkan.
