# LAPORAN AKHIR EKSPERIMEN UAS DATA QUALITY — CAMPUSFLOW (`GRP-02`)

---

## 1. Identitas Kelompok & Informasi Reproduksibilitas
- **Group ID:** `GRP-02`
- **Tanggal Pelaksanaan:** `2026-12-04`
- **Generation Seed & Formula Version:** `202602` | `peixoto2025-v1`
- **Configuration Checksum (`score_manifest.json`):** `52cda3cbb7281e4a0cdc0c1dd69e1b65d4ab260340d2019b3862bdae2375350e`
- **Experiment Matrix Checksum (`uas_locked_matrix.json` / `experiment_matrix.json`):** `cf06ec774f41582a7cc9f186455bd1dd7b91741fc2bcf469f2a59f803a0f0f69`
- **Repositori Kelompok:** [https://github.com/Josshua-DSA/DPW-UAS-GRP02](https://github.com/Josshua-DSA/DPW-UAS-GRP02)
- **Daftar Anggota & Alokasi Eksekusi (`30` Runs):**

| Slot | NIM | Nama Lengkap | Machine ID | Slice Validation-Boundary (`25`) | Slice Full-Stack (`5`) | Total |
| :---: | :--- | :--- | :--- | :--- | :--- | :---: |
| **M1** | `3324600011` | Joshua Remedial Syeba | `HOST-3f108104dc` | `E0 (R01–R05)` + `E1 (R01–R02)` (`7` runs) | `FS E0 (R01)` + `FS E1 (R01)` (`2` runs) | **9** |
| **M2** | `3324600002` | Muhammad Ikhwan Fitoriqillah | `HOST-e204e4f222` | `E1 (R03–R05)` + `E2 (R01–R03)` (`6` runs) | `FS E2 (R01)` (`1` run) | **7** |
| **M3** | `3324600019` | Arfi Adi Nugroho | `HOST-70cbcf681f` | `E2 (R04–R05)` + `E3 (R01–R04)` (`6` runs) | `FS E3 (R01)` (`1` run) | **7** |
| **M4** | `3324600029` | Muhammad Zidan Akmal Nur Rochman | `HOST-fbed4dda22` | `E3 (R05)` + `E4 (R01–R05)` (`6` runs) | `FS E4 (R01)` (`1` run) | **7** |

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
- **Hasil Preflight (`01-ENVIRONMENT/preflight_GRP-02.json`):** `PASS` (`2026-12-04T02:17:17Z`), seluruh file terkunci (`uas_locked_matrix.json`, `experiment_matrix.json`, dan Dataset A `canteen_transactions_seed.csv`) terverifikasi cocok dengan SHA-256 resmi.
- **Status Layanan & Mode Eksekusi:**
  - **Validation-Boundary (`25` runs):** `E0–E4 × 5` repetisi dijalankan lintas 4 mesin anggota (`M1: 7`, `M2: 6`, `M3: 6`, `M4: 6`) memakai Dataset B `DS-GRP-02` yang identik.
  - **Full-Stack Container (`5` runs terpisah):** `E0–E4 × 1` dijalankan pada stack Docker lokal masing-masing anggota (`M1: 2`, `M2: 1`, `M3: 1`, `M4: 1`) melalui Airflow → Spark → Delta/MinIO → PostgreSQL `warehouse_exp_db` → dbt dengan isolasi terhadap `warehouse_db` produksi.
- **Ringkasan Konsolidasi (`08-REPORTING/GRP-02/multi_env_consolidation_manifest.json`):**
  - Dikonsolidasikan pada `2026-12-04T09:43:21Z`.
  - Total eksekusi: `30/30` runs (`25` Validation-Boundary + `5` Full-Stack), `0` failed.
  - `modes_strictly_separated_in_statistics = true`, `DatasetImmutable = True`.

---

## 4. Ringkasan Statistik Skenario E0–E4 (5 Repetisi Validation-Boundary)
*(Seluruh angka pada tabel ini bersumber dari `07-QUALITY-SCORE/GRP-02/scenario_statistics.csv` dengan konvensi `sample_std_ddof_1`. Nilai `N/A` dipertahankan apa adanya tanpa diubah menjadi `0`.)*

| Scenario | Kategori Metrik | Metrik | Valid Runs | Mean | Std | Min | Max | Median |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| `SCN-E0-BASE` | `validator_performance` | `quarantine_rate_percent` | `5` | `0.0` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E0-BASE` | `validator_performance` | `precision` | `0` | `N/A` | `N/A` | `N/A` | `N/A` | `N/A` |
| `SCN-E0-BASE` | `validator_performance` | `recall` | `0` | `N/A` | `N/A` | `N/A` | `N/A` | `N/A` |
| `SCN-E0-BASE` | `validator_performance` | `f1_score` | `0` | `N/A` | `N/A` | `N/A` | `N/A` | `N/A` |
| `SCN-E0-BASE` | `validator_performance` | `confusion_matrix_accuracy` | `5` | `1.0` | `0.0` | `1.0` | `1.0` | `1.0` |
| `SCN-E0-BASE` | `validator_performance` | `specificity_tnr` | `5` | `1.0` | `0.0` | `1.0` | `1.0` | `1.0` |
| `SCN-E0-BASE` | `validator_performance` | `false_positive_rate` | `5` | `0.0` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E0-BASE` | `validator_performance` | `processing_duration_seconds` | `5` | `0.004048` | `4.1e-05` | `0.004007` | `0.004102` | `0.004039` |
| `SCN-E0-BASE` | `validator_performance` | `per_record_latency_ms` | `5` | `0.008096` | `8.2e-05` | `0.008014` | `0.008204` | `0.008078` |
| `SCN-E1-ACC` | `validator_performance` | `quarantine_rate_percent` | `5` | `8.84` | `0.753658` | `8.0` | `9.6` | `8.8` |
| `SCN-E1-ACC` | `validator_performance` | `precision` | `5` | `1.0` | `0.0` | `1.0` | `1.0` | `1.0` |
| `SCN-E1-ACC` | `validator_performance` | `recall` | `5` | `0.58934` | `0.050246` | `0.5333` | `0.64` | `0.5867` |
| `SCN-E1-ACC` | `validator_performance` | `f1_score` | `5` | `0.7406` | `0.039831` | `0.6956` | `0.7805` | `0.7395` |
| `SCN-E1-ACC` | `validator_performance` | `confusion_matrix_accuracy` | `5` | `0.9384` | `0.007537` | `0.93` | `0.946` | `0.938` |
| `SCN-E1-ACC` | `validator_performance` | `specificity_tnr` | `5` | `1.0` | `0.0` | `1.0` | `1.0` | `1.0` |
| `SCN-E1-ACC` | `validator_performance` | `processing_duration_seconds` | `5` | `0.007763` | `0.003685` | `0.004137` | `0.012694` | `0.008028` |
| `SCN-E1-ACC` | `validator_performance` | `per_record_latency_ms` | `5` | `0.015527` | `0.007371` | `0.008274` | `0.025388` | `0.016056` |
| `SCN-E2-COMP` | `validator_performance` | `quarantine_rate_percent` | `5` | `10.52394` | `0.514819` | `9.9576` | `11.2735` | `10.5263` |
| `SCN-E2-COMP` | `validator_performance` | `precision` | `5` | `1.0` | `0.0` | `1.0` | `1.0` | `1.0` |
| `SCN-E2-COMP` | `validator_performance` | `recall` | `5` | `1.0` | `0.0` | `1.0` | `1.0` | `1.0` |
| `SCN-E2-COMP` | `validator_performance` | `f1_score` | `5` | `1.0` | `0.0` | `1.0` | `1.0` | `1.0` |
| `SCN-E2-COMP` | `validator_performance` | `confusion_matrix_accuracy` | `5` | `1.0` | `0.0` | `1.0` | `1.0` | `1.0` |
| `SCN-E2-COMP` | `validator_performance` | `processing_duration_seconds` | `5` | `0.007774` | `0.000958` | `0.006877` | `0.009102` | `0.007692` |
| `SCN-E2-COMP` | `validator_performance` | `per_record_latency_ms` | `5` | `0.016365` | `0.002012` | `0.014452` | `0.019243` | `0.016194` |
| `SCN-E3-CONS` | `validator_performance` | `quarantine_rate_percent` | `5` | `0.0` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E3-CONS` | `validator_performance` | `precision` | `0` | `N/A` | `N/A` | `N/A` | `N/A` | `N/A` |
| `SCN-E3-CONS` | `validator_performance` | `recall` | `5` | `0.0` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E3-CONS` | `validator_performance` | `f1_score` | `0` | `N/A` | `N/A` | `N/A` | `N/A` | `N/A` |
| `SCN-E3-CONS` | `validator_performance` | `confusion_matrix_accuracy` | `5` | `0.85` | `0.0` | `0.85` | `0.85` | `0.85` |
| `SCN-E3-CONS` | `validator_performance` | `processing_duration_seconds` | `5` | `0.007396` | `0.000385` | `0.007009` | `0.007801` | `0.007367` |
| `SCN-E3-CONS` | `validator_performance` | `per_record_latency_ms` | `5` | `0.014792` | `0.00077` | `0.014018` | `0.015602` | `0.014734` |
| `SCN-E4-TIME` | `validator_performance` | `quarantine_rate_percent` | `5` | `0.0` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E4-TIME` | `validator_performance` | `precision` | `0` | `N/A` | `N/A` | `N/A` | `N/A` | `N/A` |
| `SCN-E4-TIME` | `validator_performance` | `recall` | `5` | `0.0` | `0.0` | `0.0` | `0.0` | `0.0` |
| `SCN-E4-TIME` | `validator_performance` | `f1_score` | `0` | `N/A` | `N/A` | `N/A` | `N/A` | `N/A` |
| `SCN-E4-TIME` | `validator_performance` | `confusion_matrix_accuracy` | `5` | `0.85` | `0.0` | `0.85` | `0.85` | `0.85` |
| `SCN-E4-TIME` | `validator_performance` | `processing_duration_seconds` | `5` | `0.006795` | `0.000139` | `0.006683` | `0.007037` | `0.006758` |
| `SCN-E4-TIME` | `validator_performance` | `per_record_latency_ms` | `5` | `0.01359` | `0.000279` | `0.013366` | `0.014074` | `0.013516` |

### Ringkasan Eksekusi Full-Stack Container (`5` Runs Terpisah)
*(Sumber: `08-REPORTING/GRP-02/fullstack_summary/fullstack_run_summary.csv`. Tidak digabungkan ke perhitungan statistik Validation-Boundary.)*

| Scenario | Member | Airflow DAG Run ID | State | Durasi (s) | Valid | Quarantined | Gold `fct` Rows | `dbt test` Pass | Prod `warehouse_db` Rows |
| :--- | :---: | :--- | :---: | ---: | ---: | ---: | ---: | :---: | ---: |
| `SCN-E0-BASE` | `M1` | `fs_GRP-02_SCN-E0-BASE_r01_20261204T045205` | `success` | `142.129` | `500` | `0` | `485` | `57` | `371` |
| `SCN-E1-ACC` | `M1` | `fs_GRP-02_SCN-E1-ACC_r01_20261204T045430` | `success` | `144.749` | `460` | `40` | `446` | `57` | `371` |
| `SCN-E2-COMP` | `M2` | `fs_GRP-02_SCN-E2-COMP_r01_20261204T091918` | `success` | `19.603` | `425` | `50` | `0` *(rejected)* | `—` | `137` |
| `SCN-E3-CONS` | `M3` | `fs_GRP-02_SCN-E3-CONS_r01_20261204T030454` | `success` | `267.31` | `500` | `0` | `469` | `57` | `189` |
| `SCN-E4-TIME` | `M4` | `fs_GRP-02_SCN-E4-TIME_r01_20261204T084713` | `success` | `140.723` | `500` | `0` | `485` | `57` | `238` |

---

## 5. Validator Performance Analysis (`E0`–`E4`)
*(Catatan metodologis: metrik `confusion_matrix_accuracy` mengukur kinerja klasifikasi `BatchValidator`, dan **bukan** nilai Data Accuracy untuk perhitungan WQS.)*

- **E0 (Baseline):** Seluruh `500` record di semua 5 repetisi lolos valid (`TN = 500`, `FP = 0`, `Quarantined = 0`, `TNR = 1.0`, `FPR = 0.0`, `Accuracy = 1.0`). Nilai `Precision`, `Recall`, dan `F1` bernilai `N/A` karena tidak ada fault (`TP + FN = 0` dan `TP + FP = 0`).
- **E1 (Accuracy):** Dari `75` fault per run (`15%`), `BatchValidator` menangkap `40–48` fault sintaks/aritmetika (`TP = 40..48`, `FN = 27..35`) dengan `FP = 0`, sehingga `Precision = 1.0`, `Recall = 0.5333–0.64` (mean `0.58934`), `F1 = 0.6956–0.7805` (mean `0.7406`), dan `Quarantine Rate = 8.0%–9.6%` (mean `8.84%`). Karena masih di bawah gate `10%`, seluruh 5 run masuk cabang `VALID` dan fault semantik (harga katalog / item asing) lolos ke output valid.
- **E2 (Completeness):** Untuk record yang masuk ke validator (`472–479` baris), `BatchValidator` menangkap 100% fault *missing field* & *missing value* (`TP = 47..54`, `FN = 0`, `FP = 0`, `Precision = 1.0`, `Recall = 1.0`, `F1 = 1.0`). Variasi *record omission* (`21–28` baris) mengubah denominator input sehingga `Quarantine Rate` berada di `9.9576%–11.2735%` (mean `10.52394%`): `R04` (`9.9576%`, `47/472`) lolos cabang `VALID`, sedangkan `R01–R03` dan `R05` (`10.1480%–11.2735%`) ditolak ke cabang `INVALID / REJECTED` — konsisten dengan Full-Stack `E2` (`quar = 50`, `gold_fct_rows = 0`, durasi `19.603s`).
- **E3 (Consistency):** `TP = 0`, `FP = 0`, `TN = 425`, `FN = 75`, `Quarantine Rate = 0.0%`, `Recall = 0.0`, `Precision = N/A`, `F1 = N/A`, `Accuracy = 0.85`. `BatchValidator` baris-tunggal tidak memiliki status/memori atau referensi silang untuk mendeteksi duplikasi `transaction_id` maupun konflik relasional stan/jurusan/menu.
- **E4 (Timeliness):** `TP = 0`, `FP = 0`, `TN = 425`, `FN = 75`, `Quarantine Rate = 0.0%`, `Recall = 0.0`, `Precision = N/A`, `F1 = N/A`, `Accuracy = 0.85`. Validator hanya mengecek format ISO-8601 tanpa mengevaluasi keterlambatan kedatangan terhadap `batch_reference_time` (`2026-11-23T20:00:00Z`) maupun `max_staleness_seconds`.

---

## 6. Data Quality Dimension Analysis
*(Sumber: `07-QUALITY-SCORE/GRP-02/scenario_statistics.csv` — nilai mean dari 5 repetisi Validation-Boundary)*

| Scenario | `completeness_rate` (Eq. 3) | `content_completeness_ratio` (Eq. 2) | `eq7_completeness_ratio` | `omission_count` | `valid_output_ratio` | `post_quarantine_purity` | `sla_breach_count` |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `SCN-E0-BASE` | `1.0` | `1.0` | `1.0` | `0.0` | `1.0` | `1.0` | `0.0` |
| `SCN-E1-ACC` | `1.0` | `1.0` | `1.0` | `0.0` | `0.9116` | `0.932477` | `0.0` |
| `SCN-E2-COMP` | `0.95` | `0.894761` | `0.85` | `25.0` | `0.894761` | `1.0` | `0.0` |
| `SCN-E3-CONS` | `1.0` | `1.0` | `1.0` | `0.0` | `1.0` | `0.85` | `0.0` |
| `SCN-E4-TIME` | `1.0` | `1.0` | `1.0` | `0.0` | `1.0` | `0.85` | `75.0` |

- **Completeness (`E2`):** *Record omission* (`21–28` baris, mean `25.0`) menurunkan `completeness_rate` menjadi `0.95` (rentang `0.944–0.958`), sementara kombinasi *omission* + karantina *missing field/value* menurunkan `content_completeness_ratio` menjadi `0.894761` dan `eq7_completeness_ratio` menjadi `0.85`, namun `post_quarantine_purity` tetap `1.0` karena seluruh fault non-omission tertangkap.
- **Purity & Timeliness (`E1`, `E3`, `E4`):** Karena sebagian (`E1`) atau seluruh (`E3`, `E4`) fault lolos dari validasi, `post_quarantine_purity` turun menjadi `0.932477` (`E1`) dan `0.85` (`E3`, `E4`). Pada `E4`, `75` pelanggaran SLA (`sla_breach_count = 75.0`) lolos sepenuhnya ke hilir.

---

## 7. Weighted Quality Score (`WQS`) Calculation & Interpretation
- **Status Konfigurasi (`07-QUALITY-SCORE/GRP-02/score_manifest.json`):** `BLOCKED_PENDING_LECTURER_APPROVAL`
- **Referensi Sumber:** `07-QUALITY-SCORE/GRP-02/quality_score_summary.csv` & `07-QUALITY-SCORE/GRP-02/quality_score_results.json`
- **Bobot & Formula:** Sesuai tata kelola eksperimen, formula `peixoto2025-v1` masih menunggu persetujuan resmi bobot dimensi dari dosen sehingga `WQS` bernilai `NOT_AVAILABLE` (`BLOCKED_PENDING_LECTURER_APPROVAL`) dan tidak dibuat angka fiktif.

---

## 8. Longitudinal Analysis (`LWQS` & `QSD`)
- **Status (`07-QUALITY-SCORE/GRP-02/score_manifest.json`):** `NOT_AVAILABLE`
- **Alasan / Interpretasi:** Kelima repetisi (`R01–R05`) merupakan *repeatability trials* di atas Dataset B yang sama (`2026-11-23`, seed `202602`), bukan deret waktu longitudinal multi-periode; oleh karena itu `LWQS` dan `QSD` sah berstatus `NOT_AVAILABLE`.

---

## 9. Graphs & Evidence References
- **Grafik Perbandingan Skenario & Variasi Repetisi:**
  - `07-QUALITY-SCORE/GRP-02/figures/scenario_comparison.png` (data: `scenario_comparison_data.csv` & `.json`)
  - `07-QUALITY-SCORE/GRP-02/figures/repetition_variation.png` (data: `repetition_variation_data.csv` & `.json`)

![Perbandingan Skenario E0-E4 GRP-02](../07-QUALITY-SCORE/GRP-02/figures/scenario_comparison.png)

![Variasi Repetisi R01-R05 GRP-02](../07-QUALITY-SCORE/GRP-02/figures/repetition_variation.png)

- **Grafik Longitudinal:** `NOT_AVAILABLE`
- **Arsip Submission Kelompok:** `submissions/GRP-02_UAS_BUNDLE.zip` & `submissions/GRP-02_UAS_BUNDLE.sha256`

---

## 10. Limitations, Research Findings & Conclusions
- **Tata Kelola Evidence:** Statistik `25` run *Validation-Boundary* dipisahkan ketat dari `5` run *Full-Stack Container*. Metrik `classifier_accuracy` mengukur akurasi klasifikasi validator dan bukan *Data Accuracy* untuk WQS.
- **Temuan Keterbatasan Teknis pada Hasil Aktual `GRP-02`:**
  1. Sebagian *fault accuracy* semantik pada `E1` lolos melewati `BatchValidator` (`recall` mean `0.58934`, `post_quarantine_purity` mean `0.932477`).
  2. Validator *stateless* per baris belum mendeteksi *fault consistency* (`E3`, `recall = 0.0`, `FN = 75`) maupun *fault timeliness* (`E4`, `recall = 0.0`, `FN = 75`, `sla_breach_count = 75`).
  3. Ambang error karantina `10%` memengaruhi keputusan cabang `VALID`/`INVALID` pada `E2`: `R04` (`9.9576%` karena `28` omission) lolos `VALID`, sedangkan 4 run lain (`10.1480%–11.2735%`) ditolak ke webhook (`INVALID`), termasuk pada Full-Stack `E2` (`gold_fct_rows = 0`).
  4. Pada Full-Stack `E3`, Spark berhasil melakukan deduplikasi `transaction_id` (`500 → 469` baris pada `gold.fct_canteen_transactions`), tetapi konflik relasional antar-kolom tidak terblokir.
  5. *Fault timeliness* (`E4`) tetap lolos sampai lapisan Gold warehouse (`485` baris di `gold.fct_canteen_transactions`) karena tidak diblokir di validasi maupun skema hilir.
  6. Kelulusan `dbt test` (`57/57 PASS` pada `E0`, `E1`, `E3`, `E4`) pada data yang lolos filter tidak menjamin seluruh dimensi kualitas data (akurasi semantik, konsistensi relasional, dan ketepatan waktu SLA) terpenuhi.
- **Informasi Reproduksibilitas:** `dataset_id = DS-GRP-02`, `generation_seed = 202602`, `formula_version = peixoto2025-v1`, `configuration_checksum = 52cda3cbb7281e4a0cdc0c1dd69e1b65d4ab260340d2019b3862bdae2375350e`, `score_manifest.json`.

---

## Lampiran A — Tautan Repositori GitHub & Peta Artefak

- **Repositori Kelompok (`GRP-02`):** [https://github.com/Josshua-DSA/DPW-UAS-GRP02](https://github.com/Josshua-DSA/DPW-UAS-GRP02)
- **Repositori Upstream (Dosen):** [https://github.com/grez1917/DPW-Pertemuan-14](https://github.com/grez1917/DPW-Pertemuan-14)

| Komponen / Artefak | Path Lokal (`UAS-DATA-QUALITY/` / Root) | Tautan Langsung GitHub (`Josshua-DSA/DPW-UAS-GRP02`) |
| :--- | :--- | :--- |
| Konfigurasi Kelompok (`GRP-02`) | `UAS-DATA-QUALITY/config/group_config.json` | [group_config.json](https://github.com/Josshua-DSA/DPW-UAS-GRP02/blob/main/UAS-DATA-QUALITY/config/group_config.json) |
| Preflight & Dataset B (`DS-GRP-02`) | `UAS-DATA-QUALITY/01-ENVIRONMENT/` | [01-ENVIRONMENT](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/UAS-DATA-QUALITY/01-ENVIRONMENT) |
| Evidence `E0` – `E4` (`02`..`06`) | `UAS-DATA-QUALITY/02-BASELINE/` .. `06-TIMELINESS/` | [UAS-DATA-QUALITY](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/UAS-DATA-QUALITY) |
| Slice Anggota `M1` (`3324600011`) | `member_M1/` | [member_M1](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/member_M1) |
| Slice Anggota `M2` (`3324600002`) | `member_M2/` | [member_M2](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/member_M2) |
| Slice Anggota `M3` (`3324600019`) | `member_M3/` | [member_M3](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/member_M3) |
| Slice Anggota `M4` (`3324600029`) | `member_M4/` | [member_M4](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/member_M4) |
| Hasil Konsolidasi Validation (`25` runs) | `experiments/results/GRP-02/` | [experiments/results/GRP-02](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/experiments/results/GRP-02) |
| Hasil Konsolidasi Full-Stack (`5` runs) | `experiments/results_fullstack/GRP-02/` | [experiments/results_fullstack/GRP-02](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/experiments/results_fullstack/GRP-02) |
| Statistik, Skor & Grafik (`07-QUALITY-SCORE`) | `UAS-DATA-QUALITY/07-QUALITY-SCORE/GRP-02/` | [07-QUALITY-SCORE/GRP-02](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/UAS-DATA-QUALITY/07-QUALITY-SCORE/GRP-02) |
| Pelaporan & Manifest Konsolidasi | `UAS-DATA-QUALITY/08-REPORTING/` | [08-REPORTING](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/UAS-DATA-QUALITY/08-REPORTING) |
| Individual Challenges `M1` (`C01–C04`) | `UAS-DATA-QUALITY/INDIVIDUAL-CHALLENGES/` | [INDIVIDUAL-CHALLENGES](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/UAS-DATA-QUALITY/INDIVIDUAL-CHALLENGES) |
| Arsip Bundle Submission (`.zip` & `.sha256`) | `UAS-DATA-QUALITY/submissions/` | [submissions](https://github.com/Josshua-DSA/DPW-UAS-GRP02/tree/main/UAS-DATA-QUALITY/submissions) |

---

## Lampiran B — Tabel Rinci Seluruh 25 Run Validation-Boundary (`E0–E4 × R01–R05`)
*(Sumber: `experiments/results/GRP-02/experiment_summary.csv`)*

| Scenario | Run | Seed | Input | Valid | Quar | Q-Rate (%) | Branch | TP | FN | Prec | Rec | F1 | Acc | Comp | Omiss | Dur (s) |
| :--- | :---: | ---: | ---: | ---: | ---: | ---: | :---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `SCN-E0-BASE` | `R01` | `3059092181` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `0` | `N/A` | `N/A` | `N/A` | `1.0` | `1.0` | `0` | `0.004079` |
| `SCN-E0-BASE` | `R02` | `344491408` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `0` | `N/A` | `N/A` | `N/A` | `1.0` | `1.0` | `0` | `0.004039` |
| `SCN-E0-BASE` | `R03` | `3407094498` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `0` | `N/A` | `N/A` | `N/A` | `1.0` | `1.0` | `0` | `0.004014` |
| `SCN-E0-BASE` | `R04` | `1773714785` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `0` | `N/A` | `N/A` | `N/A` | `1.0` | `1.0` | `0` | `0.004102` |
| `SCN-E0-BASE` | `R05` | `1869624979` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `0` | `N/A` | `N/A` | `N/A` | `1.0` | `1.0` | `0` | `0.004007` |
| `SCN-E1-ACC` | `R01` | `848355061` | `500` | `460` | `40` | `8.0` | `VALID` | `40` | `35` | `1.0` | `0.5333` | `0.6956` | `0.93` | `1.0` | `0` | `0.004137` |
| `SCN-E1-ACC` | `R02` | `1464413297` | `500` | `456` | `44` | `8.8` | `VALID` | `44` | `31` | `1.0` | `0.5867` | `0.7395` | `0.938` | `1.0` | `0` | `0.004189` |
| `SCN-E1-ACC` | `R03` | `2287978920` | `500` | `459` | `41` | `8.2` | `VALID` | `41` | `34` | `1.0` | `0.5467` | `0.7069` | `0.932` | `1.0` | `0` | `0.012694` |
| `SCN-E1-ACC` | `R04` | `1237756056` | `500` | `452` | `48` | `9.6` | `VALID` | `48` | `27` | `1.0` | `0.64` | `0.7805` | `0.946` | `1.0` | `0` | `0.009769` |
| `SCN-E1-ACC` | `R05` | `1072349318` | `500` | `452` | `48` | `9.6` | `VALID` | `48` | `27` | `1.0` | `0.64` | `0.7805` | `0.946` | `1.0` | `0` | `0.008028` |
| `SCN-E2-COMP` | `R01` | `2290458227` | `475` | `425` | `50` | `10.5263` | `INVALID` | `50` | `0` | `1.0` | `1.0` | `1.0` | `1.0` | `0.95` | `25` | `0.007692` |
| `SCN-E2-COMP` | `R02` | `1346326594` | `479` | `425` | `54` | `11.2735` | `INVALID` | `54` | `0` | `1.0` | `1.0` | `1.0` | `1.0` | `0.958` | `21` | `0.008318` |
| `SCN-E2-COMP` | `R03` | `3052278255` | `473` | `425` | `48` | `10.148` | `INVALID` | `48` | `0` | `1.0` | `1.0` | `1.0` | `1.0` | `0.946` | `27` | `0.009102` |
| `SCN-E2-COMP` | `R04` | `3813505484` | `472` | `425` | `47` | `9.9576` | `VALID` | `47` | `0` | `1.0` | `1.0` | `1.0` | `1.0` | `0.944` | `28` | `0.006877` |
| `SCN-E2-COMP` | `R05` | `3681704335` | `476` | `425` | `51` | `10.7143` | `INVALID` | `51` | `0` | `1.0` | `1.0` | `1.0` | `1.0` | `0.952` | `24` | `0.006879` |
| `SCN-E3-CONS` | `R01` | `2957763158` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `75` | `N/A` | `0.0` | `N/A` | `0.85` | `1.0` | `0` | `0.007774` |
| `SCN-E3-CONS` | `R02` | `382156914` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `75` | `N/A` | `0.0` | `N/A` | `0.85` | `1.0` | `0` | `0.007028` |
| `SCN-E3-CONS` | `R03` | `624184637` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `75` | `N/A` | `0.0` | `N/A` | `0.85` | `1.0` | `0` | `0.007801` |
| `SCN-E3-CONS` | `R04` | `1651286680` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `75` | `N/A` | `0.0` | `N/A` | `0.85` | `1.0` | `0` | `0.007367` |
| `SCN-E3-CONS` | `R05` | `4247800559` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `75` | `N/A` | `0.0` | `N/A` | `0.85` | `1.0` | `0` | `0.007009` |
| `SCN-E4-TIME` | `R01` | `1134339083` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `75` | `N/A` | `0.0` | `N/A` | `0.85` | `1.0` | `0` | `0.006728` |
| `SCN-E4-TIME` | `R02` | `3070279056` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `75` | `N/A` | `0.0` | `N/A` | `0.85` | `1.0` | `0` | `0.006758` |
| `SCN-E4-TIME` | `R03` | `3529680060` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `75` | `N/A` | `0.0` | `N/A` | `0.85` | `1.0` | `0` | `0.006768` |
| `SCN-E4-TIME` | `R04` | `2564349496` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `75` | `N/A` | `0.0` | `N/A` | `0.85` | `1.0` | `0` | `0.007037` |
| `SCN-E4-TIME` | `R05` | `3418125038` | `500` | `500` | `0` | `0.0` | `VALID` | `0` | `75` | `N/A` | `0.0` | `N/A` | `0.85` | `1.0` | `0` | `0.006683` |

---

## Lampiran C — Ringkasan Individual Challenges (`M1` — `3324600011`) & Checksum Artefak Provenance

*(Bagian ini dilaporkan terpisah sebagai lampiran individu sesuai aturan pemisahan evidence kelompok vs individu.)*

### C.1 Ringkasan Pelaksanaan `C01–C04` (`M1` — Joshua Remedial Syeba)
- **Sumber:** [INDIVIDUAL-SUMMARY.md](https://github.com/Josshua-DSA/DPW-UAS-GRP02/blob/main/UAS-DATA-QUALITY/INDIVIDUAL-CHALLENGES/INDIVIDUAL-SUMMARY.md)

| Challenge | Judul | Status | Bukti Utama | Temuan Kunci |
| :---: | :--- | :---: | :--- | :--- |
| **C01** | Fault Diagnosis | `DONE` | `C01-FAULT-DIAGNOSIS/diagnosis_report.md` | `E1` `TP=40, FN=35, Recall=0.5333`; `E3` `TP=0, FN=75, Recall=0.0` |
| **C02** | Pipeline Recovery | `DONE` | `C02-PIPELINE-RECOVERY/recovery_log.md` | 13 container/Airflow/`dbt` sehat; `--resume` pulihkan `run_04` (`5/5` selesai); `warehouse_db` utuh `371 → 371` baris |
| **C03** | Data Quality Trade-off | `DONE` | `C03-DATA-QUALITY-TRADEOFF/tradeoff_analysis.md` | `E2` `quarantine_rate` `9.9576%–11.2735%` (`4/5` ditolak gate `10%`, `r4` lolos); `E4` `0%` karantina dengan `75` SLA breach |
| **C04** | Reproducibility | `DONE` | `C04-REPRODUCIBILITY/reproducibility_report.md` | Seed `202602` (`run_seedA_1` & `run_seedA_2`) canonical SHA-256 `64f60603...` identik Dataset B; Seed `202702` berubah ke `a78de690...` |

### C.2 Checksum Artefak Provenance (`SHA-256`)
- **Validation Consolidated (`experiment_results.json`):** `60d27cf8ccae401fe7e21e29e65ed2297e4a84adb2de2bd3d536447c8c678237`
- **Validation Consolidated (`experiment_summary.csv`):** `9ed48d62827fc03725dcd186c4acbb2c5460f2070784defd26899cb2ce50d012`
- **Full-Stack Consolidated (`experiment_results.json`):** `20e0d51cdb57d21df16104bd9a22a04f924d4bde833e416a7e3dc8f05e06f3f3`
- **Full-Stack Consolidated (`fullstack_run_summary.csv`):** `8f1ab9c236f391f2fc20010f90b07757fc73da592efd8b8088bc8d7f53f18ca2`
- **Bundle Individual `M1` (`GRP-02_3324600011_INDIVIDUAL_CHALLENGE.zip`):** `7e2cad33b371f7a99a18963fdce049d555522ab652e4227e0b3b6edcfbf17a49`
