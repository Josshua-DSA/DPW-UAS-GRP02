# Log Observasi — SCN-E2-COMP (Completeness)

## 1. Identitas Run
- **Group ID:** GRP-02
- **Dataset ID:** DS-GRP-02
- **Scenario ID:** SCN-E2-COMP
- **Run Number:** 1, 2, 3 (slice M2, validation) + 1 (full-stack, terpisah)
- **Waktu Eksekusi (UTC):** 2026-12-04T09:08:06Z (validation), 2026-12-04T09:19:18Z (full-stack)

## 2. Kondisi Awal (Pre-Run State)
- **Status Environment:** `uas-preflight.ps1 -CheckDocker` PASS (13 container aktif, Airflow API sehat, dbt tersedia, `warehouse_exp_db` siap)
- **Checksum Dataset B (SHA-256):** `2adfbd5a58f85a59fa139ee5ecb5d4a260d4ab745c6b0b70091498f5dc73b5df`
- **Canonical SHA-256 Dataset B:** `64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380`
- **Mode Eksekusi:** validation (R01–R03) dan fullstack (FS R01, dilaporkan terpisah)

## 3. Hasil yang Diamati (Observed Results)

### 3.1 Validation-Boundary (M2)

| Run | Input | Valid | Quarantine | Rate (%) | Branch | Status | TP | FP | TN | FN | Precision | Recall | F1 | Completeness | Omission | Durasi (s) |
|---|---:|---:|---:|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| R01 | 475 | 425 | 50 | 10.5263 | INVALID | REJECTED | 50 | 0 | 425 | 0 | 1.0 | 1.0 | 1.0 | 0.950 | 25 | 0.007692 |
| R02 | 479 | 425 | 54 | 11.2735 | INVALID | REJECTED | 54 | 0 | 425 | 0 | 1.0 | 1.0 | 1.0 | 0.958 | 21 | 0.008318 |
| R03 | 473 | 425 | 48 | 10.1480 | INVALID | REJECTED | 48 | 0 | 425 | 0 | 1.0 | 1.0 | 1.0 | 0.946 | 27 | 0.009102 |

### 3.2 Full-Stack (M2, bukti integrasi E2E — JANGAN dicampur ke statistik validation)

| Run | Input | Valid | Quarantine | Rate (%) | Branch | Airflow State | TP | FP | TN | FN | Completeness | Omission | Durasi (s) |
|---|---:|---:|---:|---:|---|---|---:|---:|---:|---:|---:|---:|---:|
| FS R01 | 475 | 425 | 50 | 10.5263 | INVALID | success | 50 | 0 | 425 | 0 | 0.950 | 25 | 19.603 |

## 4. Anomali atau Error yang Ditemukan
1. **Record omission 21–27 baris** pada input E2; baris yang dihilangkan tidak pernah sampai ke validator sehingga tidak bisa dikarantina.
2. **Quarantine rate 10.15–11.27%** melewati gerbang 10%, sehingga ketiga run masuk cabang **INVALID/REJECTED**.
3. **Tidak ada false positive** (`FP = 0`) dan tidak ada record valid yang salah dikarantina.

## 5. Diagnosis Kelompok
Fault completeness tipe *missing field* / *missing value* tertangkap oleh kontrak Pydantic (TP tinggi, recall 1.0 pada baris yang masuk). Namun fault *record omission* menghilangkan baris sebelum validasi, sehingga secara alami tidak terlihat oleh validator baris-tunggal; ini terlihat dari `completeness_rate` 0.946–0.958, bukan dari quarantine. Karena omission + missing field mendorong error rate di atas 10%, `branch_validation_decision` memilih cabang INVALID dan pipeline menolak batch. Full-stack run menunjukkan perilaku gate yang sama melalui Airflow, dengan status DAG `success` karena cabang penolakan memang dirancang sebagai jalur yang valid.

## 6. Bukti Pendukung (Evidence Paths)
- **Preflight:** `UAS-DATA-QUALITY/01-ENVIRONMENT/preflight_GRP-02.json`
- **Dataset manifest:** `UAS-DATA-QUALITY/01-ENVIRONMENT/generated/GRP-02/GRP-02_dataset_manifest.json`
- **Slice M2 (validation):** `member_M2/results/GRP-02/SCN-E2-COMP/run_01` s.d. `run_03`
- **Slice M2 (full-stack):** `member_M2/results_fullstack/GRP-02/SCN-E2-COMP/run_01`
- **Evidence skenario:** `UAS-DATA-QUALITY/04-COMPLETENESS/GRP-02/SCN-E2-COMP/run_01` s.d. `run_03`
- **Summary:** `member_M2/results/GRP-02/experiment_summary.csv` dan `member_M2/results_fullstack/GRP-02/experiment_summary.csv`
