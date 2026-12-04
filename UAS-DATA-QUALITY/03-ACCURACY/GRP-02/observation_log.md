# Log Observasi — SCN-E1-ACC (Accuracy)

## 1. Identitas Run
- **Group ID:** GRP-02
- **Dataset ID:** DS-GRP-02
- **Scenario ID:** SCN-E1-ACC
- **Run Number:** 3, 4, 5 (slice M2)
- **Waktu Eksekusi (UTC):** 2026-12-04T09:08:06Z

## 2. Kondisi Awal (Pre-Run State)
- **Status Environment:** `uas-preflight.ps1` PASS (Dataset A & locked checksums cocok; Docker tidak diperlukan untuk mode validation)
- **Checksum Dataset B (SHA-256):** `2adfbd5a58f85a59fa139ee5ecb5d4a260d4ab745c6b0b70091498f5dc73b5df`
- **Canonical SHA-256 Dataset B:** `64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380`
- **Mode Eksekusi:** validation (Validation-Boundary)

## 3. Hasil yang Diamati (Observed Results)

| Run | Input | Valid | Quarantine | Rate (%) | Branch | Status | TP | FP | TN | FN | Precision | Recall | F1 | Accuracy | TNR | FPR | Durasi (s) |
|---|---:|---:|---:|---:|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| R03 | 500 | 459 | 41 | 8.20 | VALID | SUCCESS | 41 | 0 | 425 | 34 | 1.0000 | 0.5467 | 0.7069 | 0.932 | 1.0 | 0.0 | 0.012694 |
| R04 | 500 | 452 | 48 | 9.60 | VALID | SUCCESS | 48 | 0 | 425 | 27 | 1.0000 | 0.6400 | 0.7805 | 0.946 | 1.0 | 0.0 | 0.009769 |
| R05 | 500 | 452 | 48 | 9.60 | VALID | SUCCESS | 48 | 0 | 425 | 27 | 1.0000 | 0.6400 | 0.7805 | 0.946 | 1.0 | 0.0 | 0.008028 |

- **Completeness / Arrival Lag:** tidak relevan untuk E1 (bukan skenario completeness/timeliness).

## 4. Anomali atau Error yang Ditemukan
1. **False negative 34 / 27 / 27 record:** sebagian fault E1 lolos dari `BatchValidator`.
2. **Tidak ada false positive** (`FP = 0`) pada ketiga run.
3. **Quarantine rate 8.2–9.6%**, masih di bawah gerbang 10%, sehingga `branch_validation_decision` memilih **VALID** dan pipeline tetap berstatus `SUCCESS`.

## 5. Diagnosis Kelompok
`BatchValidator` menegakkan kontrak baris: tipe data, enum, regex ID, range quantity, dan konsistensi aritmetika `total_amount = quantity × unit_price`. Validator **tidak** memverifikasi kebenaran semantik harga katalog atau item asing, sehingga fault `E1_SEMANTIC_PRICE_MISMATCH` dan `E1_SEMANTIC_UNKNOWN_ITEM` dapat lolos. Karena itu precision sempurna (1.0) tetapi recall hanya 0.55–0.64. Ini menunjukkan `classifier_accuracy`/detection rate bukan ukuran *Data Accuracy*; gate 10% juga membuat E1 tetap masuk cabang VALID.

## 6. Bukti Pendukung (Evidence Paths)
- **Preflight:** `UAS-DATA-QUALITY/01-ENVIRONMENT/preflight_GRP-02.json`
- **Dataset manifest:** `UAS-DATA-QUALITY/01-ENVIRONMENT/generated/GRP-02/GRP-02_dataset_manifest.json`
- **Slice M2 (validation):** `member_M2/results/GRP-02/SCN-E1-ACC/run_03` s.d. `run_05`
- **Evidence skenario:** `UAS-DATA-QUALITY/03-ACCURACY/GRP-02/SCN-E1-ACC/run_03` s.d. `run_05`
- **Summary:** `member_M2/results/GRP-02/experiment_summary.csv`
