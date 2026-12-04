# C04 — Deterministic Dataset Generation & SHA-256 Verification

## Identitas dan metode

- Kelompok: `GRP-02`; dataset: `DS-GRP-02`; 500 record.
- Tanggal dataset: `2026-11-23`.
- Generator: `1. Data Source & Ingestion/scripts/generate_csv.py`.
- Dua run memakai `generation_seed=202602`; satu run memakai seed berbeda `202702` (seed kelompok + 100).
- Config utama `UAS-DATA-QUALITY/config/group_config.json` tidak diubah. Config seed B terisolasi di `seedB_config.json`.
- Wrapper PowerShell pada brief tidak dijalankan karena `pwsh` tidak tersedia. Generator Python yang sama (`generate_csv.py`) dipanggil langsung; setiap CSV diverifikasi 500 record, skema 15 kolom, ID transaksi unik, tanggal sesuai, dan 0 quarantine. Manifest SHA-256 dibuat dengan fungsi `compute_canonical_sha256` yang sama dengan wrapper.

## Perbandingan manifest

| Run | `generation_seed` | Record | Quarantine | `raw_file_sha256` | `canonical_records_sha256` | Sama dengan Dataset B resmi? |
|---|---:|---:|---:|---|---|---|
| Dataset B resmi GRP-02 | 202602 | 500 | 0 | `2adfbd5a58f85a59fa139ee5ecb5d4a260d4ab745c6b0b70091498f5dc73b5df` | `64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380` | Referensi |
| `run_seedA_1` | 202602 | 500 | 0 | `2adfbd5a58f85a59fa139ee5ecb5d4a260d4ab745c6b0b70091498f5dc73b5df` | `64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380` | Ya, keduanya identik |
| `run_seedA_2` | 202602 | 500 | 0 | `2adfbd5a58f85a59fa139ee5ecb5d4a260d4ab745c6b0b70091498f5dc73b5df` | `64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380` | Ya, keduanya identik |
| `run_seedB` | 202702 | 500 | 0 | `dd813f38dd6999dcf8738f3f7015c70974846dfc694afd13fe2c19a83f550e7c` | `a78de690f68a0ae368d372f53f9b8aeb81664e465b82c8979cdd2da5c908a377` | Tidak, hash berubah |

## Interpretasi

Hash raw mengautentikasi byte CSV persis, termasuk urutan baris, delimiter, quoting, dan line endings. Hash canonical dihitung dari record yang diparse melalui canonical JSON serialization; ia memverifikasi kesetaraan isi record terhadap format byte. Dalam percobaan ini kedua hash seed A sama persis dengan dataset resmi. Seed B mengubah kedua hash, sementara tetap menghasilkan 500 record valid tanpa karantina. Perubahan seed dibuktikan terhadap konten aktual, bukan hanya nilai manifest.

`generation_seed` mengendalikan generator sehingga Dataset B dapat direproduksi lintas run/mesin. `fault_injection_seed` berbeda fungsi: `derive_deterministic_seed(group_id, scenario_id, run_number, base_seed)` menghasilkan seed per run eksperimen untuk variasi fault yang dapat direproduksi. Jangan pakai atau ubah `fault_injection_seed` untuk membuat ulang Dataset B; pemisahan menjaga baseline tetap tetap dan variasi eksperimen tetap terkontrol.

Keempat anggota perlu hash canonical sama agar memakai populasi dasar transaksi yang sama sebelum fault injection; hasil uji antaranggotanya jadi dapat dibandingkan. Perubahan satu input seed dibuktikan dengan membandingkan SHA-256 canonical seed A dan B: nilainya berbeda, sementara validasi struktur tetap lulus.

## Evidence

- Dataset resmi dan manifest pembanding: `UAS-DATA-QUALITY/01-ENVIRONMENT/generated/GRP-02/`.
- Config uji seed berbeda: `seedB_config.json`.
- `run_seedA_1/GRP-02_DS-GRP-02.csv` dan `run_seedA_1/GRP-02_dataset_manifest.json`.
- `run_seedA_2/GRP-02_DS-GRP-02.csv` dan `run_seedA_2/GRP-02_dataset_manifest.json`.
- `run_seedB/GRP-02_DS-GRP-02.csv` dan `run_seedB/GRP-02_dataset_manifest.json`.

Seluruh artefak run uji berada di folder C04; dataset dan config utama kelompok dibiarkan utuh.