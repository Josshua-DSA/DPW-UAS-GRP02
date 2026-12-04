# LAPORAN AKHIR EKSPERIMEN UAS DATA QUALITY — CAMPUSFLOW (`GRP-02`)

---

## 1. Identitas Kelompok & Informasi Reproduksibilitas
- **Group ID:** `GRP-02`
- **Tanggal Pelaksanaan:** `2026-12-04`
- **Generation Seed & Formula Version:** `202602` | `peixoto2025-v1` (`configuration_checksum`: `52cda3cbb7281e4a0cdc0c1dd69e1b65d4ab260340d2019b3862bdae2375350e`)
- **Daftar Anggota (4 Mahasiswa):**
  1. `3324600011` — Joshua Remedial Syeba (`M1`, `HOST-3f108104dc`)
  2. `3324600002` — Muhammad Ikhwan Fitoriqillah (`M2`, `HOST-e204e4f222`)
  3. `3324600019` — Arfi Adi Nugroho (`M3`, `HOST-70cbcf681f`)
  4. `3324600029` — Muhammad Zidan Akmal Nur Rochman (`M4`, `HOST-fbed4dda22`)

---

## 2. Dataset Identity & Checksum (Dataset A & Dataset B)

| Atribut | Dataset A (Common Control) | Dataset B (Group-Generated) |
| :--- | :--- | :--- |
| **Dataset ID** | `seed_csv_l1` (`DS-CTRL-500`) | `DS-GRP-02` |
| **Lokasi File** | `1. Data Source & Ingestion/data/batch/canteen_transactions_seed.csv` | `01-ENVIRONMENT/generated/GRP-02/GRP-02_DS-GRP-02.csv` |
| **Jumlah Record** | `500` | `500` (`0` quarantined, `500` unique `transaction_id`) |
| **Tanggal Transaksi** | `2026-11-21` | `2026-11-23` |
| **Generation Seed** | *(Statis)* | `202602` |
| **Raw File SHA-256** | `4c76492c66757744f02203c9819d37344fbbd5baaec9af826461adf611828494` | `2adfbd5a58f85a59fa139ee5ecb5d4a260d4ab745c6b0b70091498f5dc73b5df` |
| **Canonical SHA-256** | `43b9293f72c668c5e6b51eccd3e35520ab3b06c961517be7e4acaa650ecc3d54` | `64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380` |

---

## 3. Environment Verification & Experiment Execution Summary
- **Hasil Preflight (`01-ENVIRONMENT/preflight_GRP-02.json`):** `PASS` (`2026-12-04T02:17:17Z`), seluruh checksum terkunci & Dataset A terverifikasi cocok.
- **Status Layanan / Mode Eksekusi:**
  - **Validation-Boundary (`25` runs):** `E0–E4 × 5` repetisi dijalankan lintas 4 mesin anggota (`M1: 7`, `M2: 6`, `M3: 6`, `M4: 6`).
  - **Full-Stack Container (`5` runs terpisah):** `E0–E4 × 1` dijalankan pada stack Docker lokal masing-masing anggota (`M1: 2`, `M2: 1`, `M3: 1`, `M4: 1`) dengan isolasi `warehouse_exp_db` dan MinIO namespace.
- **Ringkasan Eksekusi (`multi_env_consolidation_manifest.json`):** `30/30` runs lengkap (`25` Validation + `5` Full-Stack), `0` failed, `modes_strictly_separated_in_statistics = true`, `DatasetImmutable = True`.

---

## 4. Ringkasan Statistik Skenario E0–E4 (5 Repetisi Validation-Boundary)
*(Sumber: `07-QUALITY-SCORE/GRP-02/scenario_statistics.csv`, `sample_std_ddof_1`.)*

| Scenario | Kategori Metrik | Metrik | Valid Runs | Mean | Std | Min | Max |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| `SCN-E0-BASE` | `validator_performance` | `quarantine_rate_percent` | `5` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E0-BASE` | `validator_performance` | `recall` | `0` | `N/A` | `N/A` | `N/A` | `N/A` |
| `SCN-E0-BASE` | `validator_performance` | `specificity_tnr` | `5` | `1.0` | `0.0` | `1.0` | `1.0` |
| `SCN-E1-ACC` | `validator_performance` | `quarantine_rate_percent` | `5` | `8.84` | `0.753658` | `8.0` | `9.6` |
| `SCN-E1-ACC` | `validator_performance` | `precision` | `5` | `1.0` | `0.0` | `1.0` | `1.0` |
| `SCN-E1-ACC` | `validator_performance` | `recall` | `5` | `0.58934` | `0.050246` | `0.5333` | `0.64` |
| `SCN-E1-ACC` | `validator_performance` | `f1_score` | `5` | `0.7406` | `0.039831` | `0.6956` | `0.7805` |
| `SCN-E2-COMP` | `validator_performance` | `quarantine_rate_percent` | `5` | `10.52394` | `0.514819` | `9.9576` | `11.2735` |
| `SCN-E2-COMP` | `validator_performance` | `precision` | `5` | `1.0` | `0.0` | `1.0` | `1.0` |
| `SCN-E2-COMP` | `validator_performance` | `recall` | `5` | `1.0` | `0.0` | `1.0` | `1.0` |
| `SCN-E2-COMP` | `validator_performance` | `f1_score` | `5` | `1.0` | `0.0` | `1.0` | `1.0` |
| `SCN-E3-CONS` | `validator_performance` | `quarantine_rate_percent` | `5` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E3-CONS` | `validator_performance` | `recall` | `5` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E3-CONS` | `validator_performance` | `confusion_matrix_accuracy` | `5` | `0.85` | `0.0` | `0.85` | `0.85` |
| `SCN-E4-TIME` | `validator_performance` | `quarantine_rate_percent` | `5` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E4-TIME` | `validator_performance` | `recall` | `5` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E4-TIME` | `validator_performance` | `confusion_matrix_accuracy` | `5` | `0.85` | `0.0` | `0.85` | `0.85` |

### Ringkasan Eksekusi Full-Stack Container (`5` Runs Terpisah)
*(Sumber: `08-REPORTING/GRP-02/fullstack_summary/fullstack_run_summary.csv`)*

| Scenario | Member | Airflow State | Durasi (s) | Valid | Quarantined | Gold `fct` Rows | `dbt test` Pass |
| :--- | :---: | :---: | ---: | ---: | ---: | ---: | ---: |
| `SCN-E0-BASE` | `M1` | `success` | `142.129` | `500` | `0` | `485` | `57` |
| `SCN-E1-ACC` | `M1` | `success` | `144.749` | `460` | `40` | `446` | `57` |
| `SCN-E2-COMP` | `M2` | `success` | `19.603` | `425` | `50` | `0` *(rejected)* | `—` |
| `SCN-E3-CONS` | `M3` | `success` | `267.31` | `500` | `0` | `469` | `57` |
| `SCN-E4-TIME` | `M4` | `success` | `140.723` | `500` | `0` | `485` | `57` |

---

## 5. Validator Performance Analysis (`E0`–`E4`)
- **E0 (Baseline):** `Valid = 500`, `Quarantined = 0`, `TNR = 1.0`, `FPR = 0.0`. `Precision/Recall/F1` bernilai `N/A` karena tidak ada instance positif (fault) pada skenario baseline.
- **E1 (Accuracy):** `Precision = 1.0`, `Recall = 0.58934 ± 0.050246` (rentang `0.5333–0.64`), `F1 = 0.7406 ± 0.039831`, `Quarantine Rate = 8.84% ± 0.75%`. Fault sintaks/aritmetika tertangkap, sedangkan fault semantik katalog/harga menu tetap lolos (`post_quarantine_purity = 0.932477`).
- **E2 (Completeness):** `Precision = 1.0`, `Recall = 1.0`, `F1 = 1.0` terhadap record bermasalah yang diterima validator. Namun `Quarantine Rate` bervariasi `9.9576% – 11.2735%` (mean `10.52394%`), sehingga run dengan proporsi *omission* lebih tinggi berada di sekitar/bawah batas gate `10%`, sedangkan yang di atas `10%` ditolak ke jalur `INVALID` (terlihat pada Full-Stack `E2`: `quar = 50`, `gold_fct_rows = 0`).
- **E3 (Consistency):** `Quarantined = 0`, `Recall = 0.0`, `FN = 75`, `Precision = N/A`, `Accuracy = 0.85` karena validator baris-tunggal tidak memeriksa duplikasi `transaction_id` maupun konflik relasional lintas-kolom/antar-record.
- **E4 (Timeliness):** `Quarantined = 0`, `Recall = 0.0`, `FN = 75`, `Precision = N/A`, `Accuracy = 0.85` karena validator hanya memeriksa format ISO-8601 tanpa mengevaluasi keterlambatan kedatangan terhadap SLA (`batch_reference_time`).

---

## 6. Data Quality Dimension Analysis
*(Sumber: `07-QUALITY-SCORE/GRP-02/scenario_statistics.csv`)*

| Scenario | `completeness_rate` (Mean) | `content_completeness_ratio` (Mean) | `eq7_completeness_ratio` (Mean) | `omission_count` (Mean) | `post_quarantine_purity` (Mean) | `sla_breach_count` (Mean) |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `SCN-E0-BASE` | `1.0` | `1.0` | `1.0` | `0.0` | `1.0` | `0.0` |
| `SCN-E1-ACC` | `1.0` | `1.0` | `1.0` | `0.0` | `0.932477` | `0.0` |
| `SCN-E2-COMP` | `0.95` | `0.894761` | `0.85` | `25.0` | `1.0` | `0.0` |
| `SCN-E3-CONS` | `1.0` | `1.0` | `1.0` | `0.0` | `0.85` | `0.0` |
| `SCN-E4-TIME` | `1.0` | `1.0` | `1.0` | `0.0` | `0.85` | `75.0` |

- Pada `E2`, *record omission* menurunkan jumlah input sebelum validator (`omission_count = 21–28`, mean `25.0`), sehingga `completeness_rate = 0.95` dan `eq7_completeness_ratio = 0.85`.
- Pada `E1`, `E3`, dan `E4`, karena sebagian/seluruh fault lolos karantina, `post_quarantine_purity` turun menjadi `0.932477` (`E1`) dan `0.85` (`E3`, `E4`), serta `E4` membawa `75` pelanggaran SLA ke lapisan hilir.

---

## 7. Weighted Quality Score (`WQS`) Calculation & Interpretation
- **Status Konfigurasi (`score_manifest.json`):** `BLOCKED_PENDING_LECTURER_APPROVAL`
- **Referensi Sumber:** `07-QUALITY-SCORE/GRP-02/quality_score_summary.csv` & `quality_score_results.json`
- **Bobot & Formula:** Sesuai tata kelola eksperimen, bobot dimensi untuk formula `peixoto2025-v1` masih menunggu persetujuan dosen sehingga nilai `WQS` tidak dihitung dan tidak dibuat angka fiktif.

---

## 8. Longitudinal Analysis (`LWQS` & `QSD`)
- **Status (`score_manifest.json`):** `NOT_AVAILABLE`
- **Alasan / Interpretasi:** Kelima repetisi (`R01–R05`) merupakan *repeatability trials* pada Dataset B yang sama (`2026-11-23`), bukan deret waktu historis multi-periode; oleh karena itu `LWQS` dan `QSD` sah berstatus `NOT_AVAILABLE`.

---

## 9. Graphs & Evidence References
- **Grafik Skenario & Variasi Repetisi:**
  - `07-QUALITY-SCORE/GRP-02/figures/scenario_comparison.png` (`scenario_comparison_data.csv`)
  - `07-QUALITY-SCORE/GRP-02/figures/repetition_variation.png` (`repetition_variation_data.csv`)
- **Grafik Longitudinal:** `NOT_AVAILABLE`
- **Bundle & SHA-256 Archive:** `submissions/GRP-02_UAS_BUNDLE.zip` & `submissions/GRP-02_UAS_BUNDLE.sha256`

---

## 10. Limitations, Research Findings & Conclusions
- **Tata Kelola Evidence:** Statistik `25` run *Validation-Boundary* dipisahkan ketat dari `5` run *Full-Stack Container*. Metrik `classifier_accuracy` mengukur kinerja klasifikasi validator dan bukan *Data Accuracy* untuk WQS.
- **Temuan Empiris Utama `GRP-02`:**
  1. Sebagian fault semantik pada `E1` lolos melewati `BatchValidator` (`recall` mean `0.58934`, `post_quarantine_purity` mean `0.932477`).
  2. Validator stateless tidak mendeteksi fault `E3` (`recall = 0.0`, `FN = 75`) maupun `E4` (`recall = 0.0`, `FN = 75`, `sla_breach_count = 75`).
  3. Pada `E2`, variasi komposisi *omission* (`21–28` record) menyebabkan `quarantine_rate_percent` berada di rentang `9.9576% – 11.2735%` di sekitar ambang `10%`; pada Full-Stack `E2`, batch ditolak (`gold_fct_rows = 0`).
  4. Pada Full-Stack `E3`, Spark melakukan deduplikasi `transaction_id` (`gold_fct_rows = 469`), namun konflik relasional dan pelanggaran SLA `E4` (`gold_fct_rows = 485`) tetap lolos ke Gold dengan `dbt test = 57/57 PASS`.
- **Informasi Reproduksibilitas:** `dataset_id = DS-GRP-02`, `generation_seed = 202602`, `formula_version = peixoto2025-v1`, `configuration_checksum = 52cda3cbb7281e4a0cdc0c1dd69e1b65d4ab260340d2019b3862bdae2375350e`, `score_manifest.json`.
