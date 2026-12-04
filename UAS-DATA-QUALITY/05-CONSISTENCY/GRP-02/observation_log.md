# LOG OBSERVASI EKSPERIMEN UAS CAMPUSFLOW — E3 CONSISTENCY

## 1. Identitas Run
- **Group ID:** `GRP-02`
- **Dataset ID:** `DS-GRP-02`
- **Scenario ID:** `SCN-E3-CONS`
- **Run Number:** `1–4` (Validation oleh `M3`), `5` (Validation oleh `M4`) + `run_01` (Full-Stack oleh `M3`)
- **Waktu Eksekusi (UTC):** `2026-12-04T03:02:10Z` (`r1–r4`), `2026-12-04T08:16:50Z` (`r5`) | `2026-12-04T03:04:54Z` (Full-Stack)

---

## 2. Kondisi Awal (Pre-Run State)
- **Status Service / Environment:** Preflight `PASS`; Full-Stack dijalankan terisolasi pada `warehouse_exp_db` (`M3`).
- **Checksum Dataset Dasar (`SHA-256`):**
  - Raw: `2adfbd5a58f85a59fa139ee5ecb5d4a260d4ab745c6b0b70091498f5dc73b5df`
  - Canonical: `64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380`
- **Mode Eksekusi:** `validation` (`5` repetisi) & `fullstack` (`1` run terpisah)

---

## 3. Hasil yang Diamati (Observed Results)
- **Jumlah Record Masuk:** `500` per run (`run_01` s.d. `run_05`)
- **Jumlah Record Valid:** `500`
- **Jumlah Record Quarantined:** `0`
- **Quarantine Rate (%):** `0.0%`
- **Pipeline / Branch Status:** `VALID` / `SUCCESS`
- **Metrik Deteksi (`TP`, `FP`, `TN`, `FN`, `Precision`, `Recall`, `F1`, `TNR`, `FPR`):**
  - `TP = 0`, `FP = 0`, `TN = 425`, `FN = 75` (konsisten di seluruh 5 run)
  - `Precision = N/A`, `Recall = 0.0`, `F1 = N/A`
  - `Accuracy = 0.85`, `TNR = 1.0`, `FPR = 0.0`
- **Completeness / Purity:** `completeness_rate = 1.0`, `post_quarantine_purity = 0.85`
- **Durasi Eksekusi:** `0.007009s – 0.007801s` (mean `0.007396s` pada Validation); `267.31s` pada Full-Stack (`valid = 500`, `quar = 0`, `gold_fct_rows = 469`, `dbt_test_pass = 57`).

---

## 4. Anomali atau Error yang Ditemukan
1. Seluruh `75` fault konsistensi (`15%`, termasuk konflik relasional stan/jurusan/menu dan duplikasi `transaction_id`) **lolos 100%** dari `BatchValidator` (`FN = 75`, `Recall = 0.0`, `post_quarantine_purity = 0.85`).
2. Pada Full-Stack `run_01`, Spark melakukan deduplikasi `transaction_id` sehingga `gold_fct_rows` turun menjadi `469` dan `dbt test` tetap lulus `57/57`, namun konflik relasional antar-kolom tetap lolos hingga Gold.

---

## 5. Diagnosis Kelompok
- `BatchValidator` bersifat *stateless* per baris (row-level contract validation), sehingga tidak memiliki memori atau tabel referensi untuk memeriksa duplikasi `transaction_id` maupun konflik relasional lintas-kolom/antar-record.

---

## 6. Bukti Pendukung (Evidence Paths)
- **Preflight / Manifest:** `01-ENVIRONMENT/preflight_GRP-02.json`
- **Valid / Quarantine Output:** `05-CONSISTENCY/GRP-02/SCN-E3-CONS/run_01..run_05/valid_output.json` & `quarantine_output.json`
- **Result JSON / Summary CSV:** `experiments/results/GRP-02/experiment_summary.csv` & `08-REPORTING/GRP-02/fullstack_summary/fullstack_run_summary.csv`
