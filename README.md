# Segmentasi Karakteristik Gim Indie di Steam Menggunakan K-Means, DBSCAN, dan Agglomerative Clustering untuk Mengidentifikasi Pola Kesuksesan Komersial

Tugas Besar mata kuliah Data Mining 2026 (*clustering*).

Folder ini berisi notebook `Eksperimen_Final.ipynb`, yaitu program lengkap untuk eksperimen pada artikel kelompok. Notebook berjalan dari awal sekali, mulai dari memuat dataset langsung dari Hugging Face sampai evaluasi dan interpretasi klaster, sehingga tidak membutuhkan file CSV apa pun di awal. Urutan isinya mengikuti tahapan penelitian pada artikel, dan setiap sel kode diikuti penjelasan singkat tentang apa yang dilakukan program dan hasilnya

## Deskripsi

Penelitian ini mengelompokkan gim indie di Steam berdasarkan karakteristik komersialnya. Masalah yang diangkat adalah jumlah gim indie yang sangat banyak dengan tingkat keberhasilan yang timpang, sedangkan pengelompokan pada penelitian sebelumnya lebih banyak memakai genre dan kategori sehingga klaster yang terbentuk tidak menggambarkan kesuksesan komersial. Penelitian ini hanya memakai lima atribut yang mewakili sisi komersial sebuah gim, lalu membandingkan tiga algoritma *clustering* dengan sebuah *baseline* dari penelitian terdahulu

Alur utamanya adalah sebagai berikut.

1. **Pengumpulan data.** Notebook memuat Steam Games Dataset (124.146 gim, 41 atribut) dari Hugging Face, lalu menyisakan gim bergenre Indie yang memiliki minimal 10 ulasan
2. **Audit atribut dan seleksi fitur.** Ke-41 atribut diperiksa dari sisi jenis data, kelengkapan, redundansi (korelasi Spearman), dan relevansi, sehingga tersisa 5 atribut
3. **Audit data dan EDA.** Statistik deskriptif, *skewness*, *missing value*, duplikasi, deteksi outlier dengan IQR, dan korelasi antaratribut
4. **Prapemrosesan.** Imputasi median bila ada nilai kosong, pengecekan duplikasi, outlier **tidak dihapus** (karena merupakan gim yang benar-benar sukses), transformasi `log1p` pada 4 atribut yang miring, lalu standardisasi Z-Score
5. **Pemodelan.** *Baseline* K-Means replikasi Aulia et al. (2024), lalu K-Means, DBSCAN, dan Agglomerative Clustering pada 5 atribut
6. **Evaluasi.** Silhouette Score dan Davies-Bouldin Index (DBI) untuk memilih model, ditambah *Normalized Mutual Information* (NMI) untuk melihat kesepakatan antarmodel
7. **Interpretasi.** Profil median tiap klaster dan penamaan tingkat kesuksesan komersial berdasarkan indikator Ma (2025)

Lima atribut yang dipakai:

| No | Atribut          | Asal                                   | Makna                                         |
| -- | ---------------- | -------------------------------------- | --------------------------------------------- |
| 1  | `price`          | atribut asli                           | Harga gim (USD)                               |
| 2  | `owners_mid`     | nilai tengah rentang `estimated_owners` | Estimasi jumlah pemilik                       |
| 3  | `total_reviews`  | `positive` + `negative`                | Volume respons pasar                          |
| 4  | `positive_ratio` | `positive` / `total_reviews`           | Penerimaan pengguna                           |
| 5  | `peak_ccu`       | atribut asli                           | Jumlah pemain bersamaan tertinggi             |

`log1p` diterapkan pada `price`, `owners_mid`, `total_reviews`, dan `peak_ccu`. `positive_ratio` tidak ditransformasi karena sudah berada pada rentang 0 sampai 1.

Empat model yang dibandingkan:

| Kode | Model                                          | Fitur                                                      | Penentuan parameter                          |
| ---- | ---------------------------------------------- | ---------------------------------------------------------- | -------------------------------------------- |
| B0   | Baseline: K-Means replikasi Aulia et al. (2024) | 90 fitur (5 numerik + 28 genre + 57 kategori), tanpa log   | Elbow, k = 1 sampai 10                       |
| M1   | K-Means                                        | 5 atribut hasil prapemrosesan                              | Elbow + Silhouette, k = 1 sampai 10          |
| M2   | DBSCAN                                         | 5 atribut hasil prapemrosesan                              | `min_samples` = 2 x jumlah atribut, `eps` dari grafik k-distance |
| M3   | Agglomerative Clustering                       | 5 atribut hasil prapemrosesan                              | *Linkage* dan k dari dendrogram + Silhouette |

*Baseline* mengikuti pengaturan Aulia et al. (2024), *Game and Application Purchasing Patterns on Steam using K-Means Algorithm*, Jurnal SISFOKOM 13(3), doi:10.32736/sisfokom.v13i3.2214. `estimated_owners` dipecah menjadi `min_owner` dan `max_owner`, genre dan kategori di-*encode* dengan `MultiLabelBinarizer`, lalu diskalakan dengan `StandardScaler`. Filter tahun rilis tidak ditiru karena populasi penelitian ini adalah seluruh gim indie, dan Purity tidak dihitung karena membutuhkan label.

Parameter yang dicari pada setiap model:

| Algoritma     | Nilai yang dicoba                                               | Terpilih                     |
| ------------- | --------------------------------------------------------------- | ---------------------------- |
| K-Means       | `k` = 1 sampai 10 (`init="k-means++"`, `n_init=10`)              | k = 2                        |
| DBSCAN        | `eps` = 0,3; 0,4; 0,5; 0,6; 0,7; 0,8; 1,0 dengan `min_samples` = 10 | eps = 0,7                    |
| Agglomerative | `linkage` = ward, complete, average; `k` = 2, 3, 4, 5            | Ward, k = 2                  |

Agglomerative Clustering membutuhkan matriks jarak n x n yang untuk 40.581 data memerlukan memori lebih dari 6 GB. Karena itu hierarki dibentuk dari sampel acak 10.000 gim (`random_state=42`), lalu gim lainnya dipetakan ke *centroid* klaster terdekat dengan `NearestCentroid`.

### Ringkasan hasil

Hasil pada 40.581 gim indie (Silhouette dihitung pada sampel acak 10.000 data, DBI pada seluruh data, dan untuk DBSCAN keduanya dihitung tanpa *noise*):

| Model                                           | Fitur | Parameter                  | Klaster | *Noise*      | Silhouette | DBI       |
| ----------------------------------------------- | ----- | -------------------------- | ------- | ------------ | ---------- | --------- |
| Baseline: K-Means replikasi Aulia et al. (2024) | 90    | k = 3                      | 3       | 0            | 0,333      | 2,514     |
| K-Means                                         | 5     | k = 2                      | 2       | 0            | 0,441      | 1,085     |
| DBSCAN                                          | 5     | eps = 0,7; min_samples = 10 | 3       | 784 (1,93%)  | 0,259      | 1,258     |
| **Agglomerative Clustering (Ward)**             | **5** | **k = 2**                  | **2**   | **0**        | **0,495**  | **0,893** |

Agglomerative Clustering (Ward) memberi Silhouette tertinggi dan DBI terendah sehingga dipilih sebagai model terbaik. Ketiga model dengan 5 atribut mengungguli *baseline*, yang klasternya terbentuk berdasarkan jenis kategori (aksesibilitas, *multi-player*, *single-player*) dan bukan kesuksesan komersial, terlihat dari median estimasi pemilik ketiga klasternya yang sama, yaitu 10.000. Replikasi *baseline* menghasilkan Silhouette 0,333, dekat dengan 0,345 yang dilaporkan Aulia et al.

Model terbaik membagi gim indie menjadi dua tingkat kesuksesan:

| Tingkat                  | Jumlah gim     | Median pemilik | Median ulasan | Median rasio positif | Gim dengan rasio positif ≥ 0,8 | Median estimasi pendapatan |
| ------------------------ | -------------- | -------------- | ------------- | -------------------- | ------------------------------ | -------------------------- |
| Sukses secara komersial  | 3.850 (9,5%)   | 350.000        | 2.934         | 0,88                 | 75,7%                          | USD 1.046.500              |
| Jangkauan terbatas       | 36.731 (90,5%) | 10.000         | 44            | 0,81                 | 52,3%                          | USD 36.400                 |

NMI dipakai sebagai metrik pelengkap, bukan dasar pemilihan model. NMI K-Means dengan Agglomerative sebesar 0,546, dan seluruh 3.850 gim klaster sukses versi Agglomerative juga berada di klaster sukses versi K-Means (6.491 gim), sehingga Agglomerative memberi batas yang lebih ketat. NMI *baseline* terhadap ketiga model di bawah 0,02, yang menegaskan bahwa *baseline* mengelompokkan gim dengan cara yang sama sekali berbeda.

## Dataset

Dataset yang dipakai adalah [Steam Games Dataset](https://huggingface.co/datasets/FronkonGames/steam-games-dataset) oleh FronkonGames di Hugging Face. Notebook memuatnya langsung dengan library `datasets`, lalu menyimpan salinan lokal `steam_games_dataset.xlsx` agar notebook tetap bisa dijalankan saat Hugging Face tidak dapat diakses.

Tahapan seleksi data:

| Tahap                                  | Jumlah gim |
| -------------------------------------- | ---------- |
| Dataset awal (41 atribut)              | 124.146    |
| Bergenre Indie                         | 81.746     |
| Indie dengan minimal 10 ulasan         | 40.581     |

Syarat minimal 10 ulasan dipakai karena rasio ulasan positif dari 1 sampai 2 ulasan tidak stabil, dan gim tanpa ulasan hampir tidak memiliki unsur kesuksesan komersial.

Dasar seleksi fitur dari 41 atribut menjadi 5 atribut:

| Tahap         | Jumlah atribut | Alasan tidak dipakai                                                                                       |
| ------------- | -------------- | ---------------------------------------------------------------------------------------------------------- |
| 1. Jenis data | 21             | Identitas, teks bebas, URL/kontak, dan daftar tidak dapat dihitung jaraknya (genre dan kategori hanya dipakai pada *baseline*) |
| 2. Kelengkapan | 7             | Nilai nol atau kosong ≥ 90%, misalnya `user_score`, `required_age`, `metacritic_score`, `score_rank`        |
| 3. Redundansi | 5              | Korelasi Spearman tinggi, misalnya `average_playtime_forever` dengan `median_playtime_forever` (ρ = 0,99)  |
| 4. Relevansi  | 5              | Menggambarkan fitur produk, platform, atau waktu rilis, bukan kinerja komersial (\|ρ\| ≤ 0,33)              |

Tiga atribut asal dipakai langsung (`price`, `peak_ccu`, dan `estimated_owners` yang diubah menjadi `owners_mid`), ditambah `positive` dan `negative` yang diolah menjadi `total_reviews` dan `positive_ratio`. Kelima atribut terpilih lengkap tanpa nilai kosong dan tidak saling redundan (ρ antaratribut ≤ 0,63).

## Panduan Menjalankan

### 1. Kebutuhan

- Python 3.10 atau lebih baru (notebook diuji dengan Python 3.14)
- Jupyter Notebook, JupyterLab, atau VS Code dengan ekstensi Jupyter
- Koneksi internet saat pertama kali dijalankan, karena dataset diunduh dari Hugging Face
- RAM minimal 8 GB disarankan

Pasang library dengan:

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn datasets openpyxl jupyter
```

`openpyxl` dibutuhkan untuk menyimpan dan membaca salinan dataset dalam format Excel. Tidak perlu GPU.

### 2. Susun folder

Cukup letakkan notebook di satu folder. Semua file lain dibuat oleh notebook.

```
eksperimen/
├── Eksperimen_Final.ipynb
├── README.md
├── steam_games_dataset.xlsx      <- dibuat otomatis (salinan lokal dataset)
├── output_5atribut/              <- tabel hasil (*.csv)
└── figures_5atribut/             <- gambar hasil (*.png)
```

### 3. Jalankan notebook

1. Buka `Eksperimen_Final.ipynb`.
2. Pilih **Run All**, atau jalankan sel satu per satu dari atas.
3. Bagian 1 akan mencetak sumber data, jumlah gim awal, dan jumlah gim setelah setiap filter.

Bagian yang paling lama adalah mengunduh dataset dan mengekspornya ke Excel (sekitar 120 MB), *tuning* K-Means dan *baseline* untuk k = 1 sampai 10, *tuning* `eps` DBSCAN, serta *tuning linkage* Agglomerative pada sampel 10.000 gim. Lama totalnya bergantung pada koneksi internet dan kecepatan laptop.

Jika Hugging Face tidak dapat diakses, notebook otomatis membaca `steam_games_dataset.xlsx` dari folder yang sama.

### 4. Parameter penting

| Parameter          | Nilai                 | Fungsi                                                         |
| ------------------ | --------------------- | -------------------------------------------------------------- |
| `SEED`             | `42`                  | Nilai acak untuk K-Means, sampel Silhouette, sampel Agglomerative, dan PCA |
| `FOLDER_GAMBAR`    | `"figures_5atribut"`  | Folder penyimpanan gambar                                      |
| `FOLDER_OUTPUT`    | `"output_5atribut"`   | Folder penyimpanan tabel hasil                                 |
| Minimal ulasan     | `10`                  | Gim dengan `positive + negative < 10` dibuang                  |
| `sample_size`      | `10000`               | Ukuran sampel untuk Silhouette Score                           |
| `min_samples`      | `10`                  | 2 x jumlah atribut (Sander et al., 1998) untuk DBSCAN          |
| `eps`              | `0.7`                 | Radius tetangga DBSCAN, dipilih dari grafik k-distance         |
| Sampel Agglomerative | `10000`             | Jumlah gim untuk membentuk hierarki                            |

`SEED` jangan diubah agar hasil konsisten dengan artikel. Perlu diingat bahwa dataset di Hugging Face dapat diperbarui oleh pembuatnya, sehingga jumlah gim dan angka hasil bisa sedikit bergeser jika versi dataset berubah.

### 5. Hasil

Tabel disimpan ke `output_5atribut/`:

- `dataset_indie_5_atribut.csv` berisi 40.581 gim dengan 5 atribut sebelum prapemrosesan.
- `dataset_siap_clustering.csv` berisi data setelah `log1p` dan standardisasi.
- `eda_outlier_iqr.csv`, `prep_skewness.csv`
- `kmeans_pemilihan_k.csv`, `dbscan_tuning_eps.csv`, `agglomerative_tuning.csv`
- `tabel_perbandingan.csv`, `nmi_antar_model.csv`
- `profil_klaster_baseline.csv`, `profil_klaster_kmeans.csv`, `profil_klaster_dbscan.csv`, `profil_klaster_agglomerative.csv`, `profil_klaster_kmeans_k3.csv`
- `karakteristik_komersial.csv`

Gambar (300 dpi) disimpan ke `figures_5atribut/`:

- `eda0_korelasi_semua_atribut.png`, `eda1_distribusi.png`, `eda2_boxplot.png`, `eda3_korelasi.png`
- `prep_distribusi_log.png`
- `baseline_elbow.png`, `kmeans_elbow_silhouette.png`, `dbscan_k_distance.png`, `agglomerative_dendrogram.png`
- `hasil_pca.png`, `nmi_antar_model.png`, `karakteristik_komersial.png`

## Struktur Notebook

| Bagian                                   | Isi                                                                                          | Cell         |
| ---------------------------------------- | -------------------------------------------------------------------------------------------- | ------------ |
| Persiapan                                | Judul, alur penelitian, library, dan pengaturan                                              | 0 sampai 2   |
| 1. Pengumpulan Data                      | Memuat dataset, ekspor ke Excel, filter Indie dan minimal 10 ulasan, audit 41 atribut dan seleksi fitur | 3 sampai 17  |
| 2. Audit Data dan EDA                    | Atribut turunan, statistik deskriptif, *missing value*, distribusi, outlier IQR, korelasi Spearman | 18 sampai 29 |
| 3. Prapemrosesan Data                    | Seleksi atribut, *missing value*, duplikasi, outlier, `log1p`, standardisasi, *quality gate* | 30 sampai 38 |
| 4.1 Baseline                             | K-Means replikasi Aulia et al. (2024) dengan 90 fitur                                        | 39 sampai 46 |
| 4.2 K-Means                              | Elbow dan Silhouette k = 1 sampai 10, eksekusi k terpilih                                    | 47 sampai 49 |
| 4.3 DBSCAN                               | Grafik k-distance, *tuning* `eps`, eksekusi                                                  | 50 sampai 53 |
| 4.4 Agglomerative Clustering             | Sampel 10.000 gim, *tuning linkage* dan k, dendrogram, pemetaan seluruh data                 | 54 sampai 58 |
| 5. Evaluasi dan Perbandingan             | Tabel perbandingan, visualisasi PCA, *crosstab* K-Means dan Agglomerative, NMI antarmodel     | 59 sampai 69 |
| 6. Profil Klaster dan Interpretasi       | Profil median tiap klaster, karakteristik kesuksesan komersial, analisis tambahan K-Means k = 3 | 70 sampai 80 |
| Ringkasan                                | Tabel hasil, interpretasi, dan keterbatasan                                                  | 81           |

## Masalah yang Mungkin Akan Terjadi

- **`ModuleNotFoundError` (misalnya `datasets`, `openpyxl`, `seaborn`).** Library belum terpasang di environment yang sama dengan kernel Jupyter. Jalankan perintah `pip install` di atas pada environment tersebut.
- **"Gagal memuat dari Hugging Face" lalu `FileNotFoundError: steam_games_dataset.xlsx`.** Hugging Face tidak dapat diakses dan salinan lokal belum ada. Periksa koneksi lalu jalankan ulang sel 1.1, atau letakkan salinan dataset bernama `steam_games_dataset.xlsx` di folder notebook.
- **Peringatan "You are sending unauthenticated requests to the HF Hub".** Ini normal. Dataset tetap terunduh tanpa token, hanya batas kecepatannya lebih rendah.
- **Peringatan "Cell contents too long, truncated to 32767 characters" saat ekspor Excel.** Ini normal. Excel membatasi panjang isi sel, dan yang terpotong hanya kolom teks panjang seperti deskripsi gim yang tidak dipakai dalam analisis.
- **`MemoryError` pada Agglomerative Clustering.** Terjadi jika Agglomerative dijalankan pada seluruh 40.581 data. Pastikan sel 4.4.1 (sampel 10.000 gim) dijalankan lebih dulu dan jangan mengganti `X_sampel` dengan `X_scaled`.
- **`NameError` (misalnya `df`, `X_scaled`, atau `fitur` belum didefinisikan).** Sel tidak dijalankan berurutan. Jalankan notebook dari sel paling atas.
- **Angka sedikit berbeda dengan artikel.** Dataset di Hugging Face mungkin sudah diperbarui, atau versi scikit-learn berbeda. Ini wajar dan bukan kesalahan program.
