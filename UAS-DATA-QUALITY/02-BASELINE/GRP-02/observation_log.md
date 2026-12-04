# LOG OBSERVASI EKSPERIMEN UAS CAMPUSFLOW — E0 BASELINE

## 1. Identitas Run
- **Group ID:** `GRP-02`
- **Dataset ID:** `DS-GRP-02`
- **Scenario ID:** `SCN-E0-BASE`
- **Run Number:** `1–5` (Validation-Boundary oleh `M1`) + `run_01` (Full-Stack oleh `M1`)
- **Waktu Eksekusi (UTC):** `2026-12-04T02:17:49Z` (Validation) | `2026-12-04T04:52:05Z` (Full-Stack)

---

## 2. Kondisi Awal (Pre-Run State)
- **Status Service / Environment:** Preflight `PASS` (`01-ENVIRONMENT/preflight_GRP-02.json`); Docker CampusFlow `healthy` untuk Full-Stack (`airflow_api=200`, `dbt 1.12.7`, `warehouse_exp_db` terisolasi).
- **Checksum Dataset Dasar (`SHA-256`):**
  - Raw: `2adfbd5a58f85a59fa139ee5ecb5d4a260d4ab745c6b0b70091498f5dc73b5df`
  - Canonical: `64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380`
- **Mode Eksekusi:** `validation` (`5` repetisi) & `fullstack` (`1` run terpisah)

---

## 3. Hasil yang Diamati (Observed Results)
- **Jumlah Record Masuk:** `500` per run (`run_01` s.d. `run_05`)
- **Jumlah Record Valid:** `500` (`valid_output_ratio = 1.0`)
- **Jumlah Record Quarantined:** `0`
- **Quarantine Rate (%):** `0.0%`
- **Pipeline / Branch Status:** `VALID` / `SUCCESS`
- **Metrik Deteksi (`TP`, `FP`, `TN`, `FN`, `Precision`, `Recall`, `F1`, `TNR`, `FPR`):**
  - `TP = 0`, `FP = 0`, `TN = 500`, `FN = 0`
  - `Precision = N/A`, `Recall = N/A`, `F1 = N/A` (tidak ada positif/fault pada baseline)
  - `Accuracy = 1.0`, `TNR = 1.0`, `FPR = 0.0`
- **Completeness / SLA Breach:** `completeness_rate = 1.0`, `omission_count = 0`, `sla_breach_count = 0`
- **Durasi Eksekusi:** `0.004007s – 0.004102s` (mean `0.004048s` pada Validation); `142.129s` pada Full-Stack (`gold_fct_rows = 485`, `dbt_test_pass = 57`, `warehouse_db = 371` tidak berubah).

---

## 4. Anomali atau Error yang Ditemukan
1. Tidak ada fault maupun false positive pada ke-5 run Validation-Boundary (`0` quarantined, `0` SLA breach).
2. Pada Full-Stack `run_01`, `gold_fct_rows` berjumlah `485` (lebih kecil dari `500` input) akibat proses deduplikasi/agregasi model Gold, sementara database produksi `warehouse_db` tetap terisolasi (`371` baris sebelum dan sesudah run).

---

## 5. Diagnosis Kelompok
- Pada skenario `E0` (`CLEAN_BASELINE`, `fault_rate = 0.0`), seluruh 500 record Dataset B memenuhi kontrak skema dan aturan aritmetika `BatchValidator`, sehingga seluruhnya lolos ke output valid dengan `TNR = 1.0` dan `FPR = 0.0`.

---

## 6. Bukti Pendukung (Evidence Paths)
- **Preflight / Manifest:** `01-ENVIRONMENT/preflight_GRP-02.json` & `01-ENVIRONMENT/generated/GRP-02/GRP-02_dataset_manifest.json`
- **Valid / Quarantine Output:** `02-BASELINE/GRP-02/SCN-E0-BASE/run_01..run_05/valid_output.json` & `quarantine_output.json`
- **Result JSON / Summary CSV:** `experiments/results/GRP-02/experiment_summary.csv` & `08-REPORTING/GRP-02/fullstack_summary/fullstack_run_summary.csv`
