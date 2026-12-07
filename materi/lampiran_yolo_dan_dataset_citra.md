# Skrip Pelatihan YOLOv8 (`yolo.py`) dan Dataset 40 Fitur (`dataset_fitur_citra.csv`)

Halaman lampiran ini menyediakan berkas sumber lengkap dari proyek **Analisis dan Klasifikasi Citra Digital: Kondisi Rak Sandal dan Sepatu** agar dapat diunduh maupun ditinjau langsung melalui web statis.

## 1. Unduh Berkas Proyek

- {download}`Unduh Notebook Lengkap (ekstraksi_fitur_citra.ipynb) <ekstraksi_fitur_citra.ipynb>`
- {download}`Unduh Dataset Ekstraksi Fitur (dataset_fitur_citra.csv) <dataset_fitur_citra.csv>`
- {download}`Unduh Skrip Pelatihan YOLOv8 (yolo.py) <yolo.py>`

## 2. Ringkasan Dataset (`dataset_fitur_citra.csv`)

Dataset berisi **382 baris data bersih** (hasil deduplikasi terhadap 388 berkas citra awal) dengan **42 kolom** (`filename`, `label`, serta **40 fitur struktur, tekstur, geometri spasial, dan *pair-matching*** bebas bias warna):

- **Distribusi kelas target (`label`):** `berantakan` = 200 citra, `rapi` = 182 citra.
- **Kelompok fitur utama:**
  1. **GLCM 32-level (5 fitur):** `glcm_energy`, `glcm_entropy`, `glcm_contrast`, `glcm_corr`, `glcm_homog`.
  2. **Local Binary Pattern (2 fitur):** `lbp_entropy`, `lbp_uniform_max`.
  3. **Orientasi Gradien Sobel ROI Penuh & Tengah 70% (8 fitur):** `roi_ori_entropy`, `roi_dom_angle_ratio`, `roi_cardinal_ratio`, `roi_ori_std`, `ctr_ori_entropy`, `ctr_dom_angle_ratio`, `ctr_cardinal_ratio`, `ctr_ori_std`.
  4. **Kerapatan Tepi Auto-Canny & Profil Proyeksi (5 fitur):** `edge_density`, `ctr_edge_density`, `edge_ctr_ratio`, `row_proj_cv`, `col_proj_cv`.
  5. **Garis Hough Sirkular & HOG (6 fitur):** `line_circ_var`, `line_angle_std`, `line_count`, `hog_entropy`, `hog_std`, `hog_p90`.
  6. **Grid Spasial 4x4 & Geometri Kontur Objek (10 fitur):** `grid_density_std`, `grid_density_cv`, `num_objects`, `obj_angle_std`, `baseline_std`, `aspect_ratio_std`, `overlap_ratio`, `nearest_dist_mean`, `nearest_dist_std`, `dist_all_std`.
  7. **Aturan *Pair-Matching* Sandal Sepasang (4 fitur):** `paired_ratio`, `pair_angle_diff_mean`, `pair_dist_cv`, `pair_size_sim_mean`.

## 3. Kode Sumber Lengkap `yolo.py`

Skrip berikut menjalankan pelatihan ulang `YOLOv8n-cls` dengan pembagian dataset bebas kebocoran lokasi (`GroupShuffleSplit`) serta empat augmentasi simulasi kamera bergerak (*flip*, *zoom-out*, *dark_tilt*, dan *bright_tilt*) khusus pada bagian data latih.

```{literalinclude} yolo.py
:language: python
:linenos:
```
