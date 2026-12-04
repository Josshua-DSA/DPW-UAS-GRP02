# Member M2 — GRP-02 Execution Summary

**Member:** Muhammad Ikhwan Fitoriqillah (NIM 3324600002)

## Slice yang dikerjakan

| Mode | Skenario | Run | Status |
|---|---|---|---|
| Validation-Boundary | SCN-E1-ACC | R03, R04, R05 | 3/3 COMPLETED |
| Validation-Boundary | SCN-E2-COMP | R01, R02, R03 | 3/3 COMPLETED |
| Full-Stack Container | SCN-E2-COMP | R01 | 1/1 success |

Total: **6 validation runs + 1 full-stack run**, 0 failed.

## Dataset

- Dataset B: `UAS-DATA-QUALITY/01-ENVIRONMENT/generated/GRP-02/GRP-02_DS-GRP-02.csv`
- Raw SHA-256: `2adfbd5a58f85a59fa139ee5ecb5d4a260d4ab745c6b0b70091498f5dc73b5df`
- Canonical SHA-256: `64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380`
- Generation seed: `202602`, group date `2026-11-23`

## Hasil ringkas

### SCN-E1-ACC (validation)

| Run | Valid | Quarantine | Rate | Branch | Recall | F1 |
|---|---:|---:|---:|---|---:|---:|
| R03 | 459 | 41 | 8.20% | VALID | 0.5467 | 0.7069 |
| R04 | 452 | 48 | 9.60% | VALID | 0.6400 | 0.7805 |
| R05 | 452 | 48 | 9.60% | VALID | 0.6400 | 0.7805 |

Catatan: false negative muncul karena validator tidak memeriksa kebenaran semantik harga/item; gate 10% membuat E1 tetap VALID.

### SCN-E2-COMP (validation)

| Run | Input | Valid | Quarantine | Rate | Branch | Completeness |
|---|---:|---:|---:|---:|---|---:|
| R01 | 475 | 425 | 50 | 10.5263% | INVALID | 0.950 |
| R02 | 479 | 425 | 54 | 11.2735% | INVALID | 0.958 |
| R03 | 473 | 425 | 48 | 10.1480% | INVALID | 0.946 |

### SCN-E2-COMP (full-stack)

| Run | Airflow State | Valid | Quarantine | Rate | Completeness |
|---|---|---|---:|---:|---:|
| FS R01 | success | 425 | 50 | 10.5263% | 0.950 |

## Perintah yang digunakan

```powershell
# Validation slice M2
powershell -ExecutionPolicy Bypass -File "UAS-DATA-QUALITY\scripts\uas-run.ps1" `
  -GroupId GRP-02 -MemberId M2 -UseAllocation -Mode validation -OutputRoot "member_M2\results"

# Full-stack slice M2
powershell -ExecutionPolicy Bypass -File "UAS-DATA-QUALITY\scripts\uas-run.ps1" `
  -GroupId GRP-02 -MemberId M2 -UseAllocation -Mode fullstack -OutputRoot "member_M2\results_fullstack"
```

## Bukti

- Preflight: `UAS-DATA-QUALITY/01-ENVIRONMENT/preflight_GRP-02.json`
- Validation: `member_M2/results/GRP-02/`
- Full-stack: `member_M2/results_fullstack/GRP-02/`
- Log observasi: `UAS-DATA-QUALITY/03-ACCURACY/GRP-02/observation_log.md`, `UAS-DATA-QUALITY/04-COMPLETENESS/GRP-02/observation_log.md`
- Evidence skenario: `UAS-DATA-QUALITY/03-ACCURACY/GRP-02/`, `UAS-DATA-QUALITY/04-COMPLETENESS/GRP-02/`
