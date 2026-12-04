# LOG OBSERVASI EKSPERIMEN UAS CAMPUSFLOW — E4 TIMELINESS

## 1. Identitas Run
- **Group ID:** `GRP-02`
- **Dataset ID:** `DS-GRP-02`
- **Scenario ID:** `SCN-E4-TIME`
- **Run Number:** `1–5` (Validation oleh `M4`) + `run_01` (Full-Stack oleh `M4`)
- **Waktu Eksekusi (UTC):** `2026-12-04T08:16:50Z – 08:16:51Z` (Validation) | `2026-12-04T08:47:13Z` (Full-Stack)

---

## 2. Kondisi Awal (Pre-Run State)
- **Status Service / Environment:** Preflight `PASS`; Full-Stack dijalankan terisolasi pada `warehouse_exp_db` (`M4`).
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
- **Completeness / SLA Breach:** `completeness_rate = 1.0`, `post_quarantine_purity = 0.85`, `sla_breach_count = 75` per run
- **Durasi Eksekusi:** `0.006683s – 0.007037s` (mean `0.006795s` pada Validation); `140.723s` pada Full-Stack (`valid = 500`, `quar = 0`, `gold_fct_rows = 485`, `dbt_test_pass = 57`).

---

## 4. Anomali atau Error yang Ditemukan
1. Seluruh `75` fault ketepatan waktu (`15%`: keterlambatan kedatangan melewati SLA, future timestamp, dan ketidaksesuaian tanggal transaksi) lolos 100% dari `BatchValidator` (`FN = 75`, `Recall = 0.0`, `sla_breach_count = 75`).
2. Pada Full-Stack `run_01`, seluruh 500 record diteruskan ke hilir dan `dbt test` lulus `57/57` meskipun `75` pelanggaran SLA mencapai lapisan Gold.

---

## 5. Diagnosis Kelompok
- `BatchValidator` hanya memeriksa format string timestamp ISO-8601 dan tidak membandingkan `event_ts` terhadap `batch_reference_time` (`2026-11-23T20:00:00Z`) maupun batas `max_staleness_seconds`, sehingga seluruh pelanggaran timeliness lolos sebagai `VALID`.

---

## 6. Bukti Pendukung (Evidence Paths)
- **Preflight / Manifest:** `01-ENVIRONMENT/preflight_GRP-02.json`
- **Valid / Quarantine Output:** `06-TIMELINESS/GRP-02/SCN-E4-TIME/run_01..run_05/valid_output.json` & `quarantine_output.json`
- **Result JSON / Summary CSV:** `experiments/results/GRP-02/experiment_summary.csv` & `08-REPORTING/GRP-02/fullstack_summary/fullstack_run_summary.csv`
