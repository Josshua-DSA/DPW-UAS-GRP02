# INDIVIDUAL CHALLENGE SUMMARY — `3324600011 (Joshua Remedial Syeba)`

- **Group ID:** `GRP-02` | **Member Role:** `M1`
- **Tanggal Penyelesaian:** `2026-12-04`
- **Status Kesiapan Random Demonstration:** `SIAP UNTUK SEMUA C01–C04`

---

## Ringkasan Pelaksanaan C01–C04 (Infrastruktur Lokal Sendiri)

| Challenge | Judul | Status Eksekusi | Path Bukti Utama | Temuan Kunci & Checksum / Angka Aktual |
| :---: | :--- | :---: | :--- | :--- |
| **C01** | Fault Diagnosis | `DONE` | `C01-FAULT-DIAGNOSIS/diagnosis_report.md` & `work/GRP-02/` | `E1` `TP=40, FN=35, Recall=0.5333`; `E3` `TP=0, FN=75, Recall=0.0` (celah validasi lintas-baris) |
| **C02** | Pipeline Recovery | `DONE` | `C02-PIPELINE-RECOVERY/recovery_log.md` & `work/GRP-02/` | 13 container/Airflow/`dbt` sehat; `--resume` memulihkan tepat `run_04` (`5/5` selesai); `warehouse_db` utuh `371 → 371` baris |
| **C03** | Data Quality Trade-off | `DONE` | `C03-DATA-QUALITY-TRADEOFF/tradeoff_analysis.md` & `work/GRP-02/` | `E2` `quarantine_rate` `9.9576%–11.2735%` (`4/5` ditolak gate `10%`, `r4` lolos); `E4` `0%` karantina tetapi `75` SLA breach |
| **C04** | Reproducibility | `DONE` | `C04-REPRODUCIBILITY/reproducibility_report.md` & `run_seedA_1..B/` | Seed `202602` (`run_seedA_1` & `run_seedA_2`) canonical SHA-256 `64f60603...` identik Dataset B; Seed `202702` berubah ke `a78de690...` |

---

## Refleksi Teknis Singkat per Challenge
1. **C01 (Fault Diagnosis):** `BatchValidator` hanya memeriksa kontrak per baris, sehingga pada `E1` hanya menangkap fault sintaks/aritmetika (`TP=40`, `FN=35`) dan pada `E3` meloloskan seluruh `75` fault duplikasi serta konflik relasional (`Recall=0.0`). Dampak hilirnya adalah polusi agregasi dan inkonsistensi dimensi pada tabel Gold jika tidak ada deduplikasi serta uji referensial di hilir.
2. **C02 (Pipeline Recovery):** Penghapusan `run_04/run_manifest.json` berhasil dipulihkan secara presisi menggunakan `--resume` tanpa menimpa `run_01..03` dan `run_05` (`SKIPPED_ALREADY_COMPLETED`). Selama inspeksi dan recovery non-destruktif, tidak ada volume Docker yang dihapus dan jumlah baris produksi `warehouse_db` tetap terjaga (`371 → 371`).
3. **C03 (Data Quality Trade-off):** Pada `E2`, variasi jumlah *omission* (`21–28` record) mengubah denominator input (`472–479`) sehingga `run_04` (`9.9576%`) lolos gate `10%` sedangkan 4 run lain (`10.1480%–11.2735%`) ditolak. Sementara pada `E4`, `quarantine_rate = 0%` tidak menjamin kesiapan SLA karena `75` pelanggaran ketepatan waktu tetap lolos ke hilir.
4. **C04 (Reproducibility):** Dua pembangkitan terpisah memakai `generation_seed = 202602` menghasilkan `raw_file_sha256` (`2adfbd5a...`) dan `canonical_records_sha256` (`64f60603...`) yang identik 100% dengan Dataset B resmi `GRP-02`. Mengubah seed menjadi `202702` menghasilkan dataset valid berbeda (`a78de690...`), membuktikan determinisme terkontrol yang terpisah dari `fault_injection_seed`.
