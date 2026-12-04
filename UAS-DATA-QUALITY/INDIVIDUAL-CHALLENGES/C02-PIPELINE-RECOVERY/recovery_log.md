# C02 — Pipeline Recovery Log

## Ringkasan

- Kelompok: `GRP-02`
- Operator: `M1`
- Waktu pelaksanaan: 2026-12-04 (UTC)
- Ruang lingkup eksperimen: `validation` E0, 5 repetisi, output hanya di folder C02 ini.
- Hasil resume: 5/5 run selesai; tepat `run_04` dipulihkan.
- Dataset B: 500 record; `DatasetImmutable=True`.
- Database `warehouse_db`: 371 baris sebelum dan sesudah recovery. Tidak ada operasi tulis database.

## Inspeksi sebelum recovery

- `docker compose ps`: 13 container berjalan; service Airflow dan dependensi utama berstatus healthy.
- Airflow API `http://localhost:8080/api/v2/monitor/health`: komponen metadatabase, scheduler, triggerer, dan dag processor melaporkan `healthy`.
- dbt tersedia di container `airflow-scheduler` pada `/home/airflow/.local/bin/dbt`.
- Dataset `UAS-DATA-QUALITY/01-ENVIRONMENT/generated/GRP-02/GRP-02_DS-GRP-02.csv` tersedia, 500 record.
- Preflight PowerShell resmi `uas-preflight.ps1 -CheckDocker` tidak dijalankan: `pwsh` tidak tersedia di host Linux. Pemeriksaan Docker/API/dbt/database dilakukan manual dan hasilnya dicatat di sini; ini bukan output preflight resmi.

### Ketidaksesuaian baseline database

Challenge C02 menetapkan baseline `warehouse_db` sebanyak 238 baris. Inspeksi aktual menemukan 371 baris pada `gold.fct_canteen_transactions` sebelum recovery dan 371 sesudahnya. Tabel berisi 350 `SUCCESS` dan 21 `PENDING`, tanpa perubahan oleh eksperimen C02. Baseline tidak di-reset atau diubah agar sesuai brief; verifikasi preservasi yang terbukti adalah `371 → 371`, bukan `238 → 238`.

## Simulasi gangguan terkontrol

Perintah eksperimen pertama menjalankan E0 lima kali di output terisolasi:

```text
--group-id GRP-02
--scenario E0
--repetitions 5
--mode validation
--output-root UAS-DATA-QUALITY/INDIVIDUAL-CHALLENGES/C02-PIPELINE-RECOVERY/work
--member-id M1
```

Runner melaporkan `[COMPLETED] Group=GRP-02 Completed=5/5 Failed=0 DatasetImmutable=True`.

Untuk mensimulasikan run terputus sesuai brief, hanya file manifest berikut dihapus dari folder eksperimen C02:

`work/GRP-02/SCN-E0-BASE/run_04/run_manifest.json`

Tidak ada file pada C01, hasil eksperimen kelompok, atau volume/database Docker yang dihapus. Artefak `experiment_result.json` dan `execution_log.txt` run 04 tetap ada ketika manifest dihilangkan.

## Recovery dengan `--resume`

Runner dijalankan ulang dengan argumen sama dan flag `--resume`. Hasil aktual pada `group_execution_summary.json`:

| Run | Status resume |
|---|---|
| `run_01` | `SKIPPED_ALREADY_COMPLETED` |
| `run_02` | `SKIPPED_ALREADY_COMPLETED` |
| `run_03` | `SKIPPED_ALREADY_COMPLETED` |
| `run_04` | `COMPLETED` |
| `run_05` | `SKIPPED_ALREADY_COMPLETED` |

Ringkasan runner: `planned_runs=5`, `completed_runs=5`, `failed_runs_count=0`, `overall_status=COMPLETED`, `dataset_immutability_verified=true`. Seluruh lima run kini memiliki `run_manifest.json`, `experiment_result.json`, dan `execution_log.txt`; setiap manifest berstatus `COMPLETED` dan mencatat 500 input record.

Checksum canonical Dataset B pada manifest run:

`64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380`

## Verifikasi sesudah recovery

- Resume memulihkan tepat `run_04`; run yang sudah selesai tidak dieksekusi ulang.
- Dataset tetap 500 record dan runner menandai `DatasetImmutable=True`.
- `warehouse_db.gold.fct_canteen_transactions`: 371 baris sebelum dan sesudah; tidak ada perubahan database oleh run validation.
- Airflow API tetap `healthy` saat diperiksa sesudah recovery.
- Tidak menjalankan `docker compose down -v`, `--force`, SQL reset, atau inisialisasi ulang baseline.

## Batasan dan tindak lanjut

1. Baseline 238 baris dari brief tidak cocok dengan database aktif (371). Ini dilaporkan apa adanya; butuh pemilik/dosen memastikan apakah database perlu baseline resmi sebelum menilai kriteria tersebut. Belum ada tindakan destruktif atau reset.
2. Bukti preflight resmi belum tersedia karena PowerShell Core (`pwsh`) tidak terpasang. Manual checks di atas bukan pengganti file JSON resmi `preflight_before/01-ENVIRONMENT/preflight_GRP-02.json`.
3. Perintah C02 hanya menjalankan mode `validation`; eksperimen ini memverifikasi mekanisme `--resume` dan tidak menulis ke warehouse. Hasilnya tidak membuktikan pemulihan transaksi pada full-stack pipeline.

## Artefak bukti

- Ringkasan resume: `work/GRP-02/group_execution_summary.json`
- CSV ringkasan: `work/GRP-02/experiment_summary.csv`
- Manifest, log, dan hasil tiap run: `work/GRP-02/SCN-E0-BASE/run_01/` hingga `run_05/`
- Run target yang dipulihkan: `work/GRP-02/SCN-E0-BASE/run_04/run_manifest.json`, `execution_log.txt`, `experiment_result.json`
- Spesifikasi challenge: `../../challenges/C02-PIPELINE-RECOVERY.md`

Screenshot terminal dapat ditambahkan sebagai bukti pendukung; artefak runner dan query aktual menjadi bukti utama. Jangan sertakan kredensial atau token pada screenshot.
