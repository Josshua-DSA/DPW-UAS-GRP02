# C03 — Data Quality Trade-off Analysis

## Identitas dan metode

- Kelompok: `GRP-02`
- Operator: `M1`
- Dataset: `DS-GRP-02`, 500 record; checksum canonical `64f60603d3528d6eb8b1f75ae38c53bbd17936529445111b190e5e2fe1838380`
- Mode: `validation`; threshold produksi tidak diubah.
- E2 dan E4 masing-masing dijalankan 5 repetisi di folder kerja C03.
- `experiment_summary.csv` dan `experiment_results.json` di folder kerja digabung dari sepuluh artefak per-run. Ringkasan default runner ditulis ulang saat skenario kedua dijalankan; file gabungan ini mempertahankan hasil individual kedua skenario.

## Hasil Expected vs Actual

Expected: gate quarantine 10% menolak batch bila `quarantine_rate_percent > 10`; persis 10% tidak dinyatakan ditolak oleh spesifikasi. Run E2/E4 tetap berjalan dalam mode validation; `branch_decision` dan `pipeline_status` berikut adalah hasil evaluasi eksperimen, bukan eksekusi live warehouse.

| Skenario/run | Input diterima | Valid | Karantina | Quarantine rate | Gate / pipeline aktual | Completeness | Omission | TP / FN |
|---|---:|---:|---:|---:|---|---:|---:|---:|
| E2 / 1 | 475 | 425 | 50 | 10.5263% | INVALID / REJECTED | 0.950 | 25 | 50 / 0 |
| E2 / 2 | 479 | 425 | 54 | 11.2735% | INVALID / REJECTED | 0.958 | 21 | 54 / 0 |
| E2 / 3 | 473 | 425 | 48 | 10.1480% | INVALID / REJECTED | 0.946 | 27 | 48 / 0 |
| E2 / 4 | 472 | 425 | 47 | 9.9576% | VALID / SUCCESS | 0.944 | 28 | 47 / 0 |
| E2 / 5 | 476 | 425 | 51 | 10.7143% | INVALID / REJECTED | 0.952 | 24 | 51 / 0 |
| E4 / 1 | 500 | 500 | 0 | 0% | VALID / SUCCESS | 1.000 | 0 | 0 / 75 |
| E4 / 2 | 500 | 500 | 0 | 0% | VALID / SUCCESS | 1.000 | 0 | 0 / 75 |
| E4 / 3 | 500 | 500 | 0 | 0% | VALID / SUCCESS | 1.000 | 0 | 0 / 75 |
| E4 / 4 | 500 | 500 | 0 | 0% | VALID / SUCCESS | 1.000 | 0 | 0 / 75 |
| E4 / 5 | 500 | 500 | 0 | 0% | VALID / SUCCESS | 1.000 | 0 | 0 / 75 |

## Analisis E2: omissions mengubah denominator gate

E2 menyuntikkan fault missing-value, missing-field, dan record omission. Omission mengurangi jumlah record yang diterima validator, sedangkan missing-field/value masih menjadi record teramati dan dapat dikarantina. Karena itu, proporsi karantina dihitung terhadap input yang diterima, bukan terhadap 500 record sumber. Run 4 menghilangkan 28 record; 47 dari 472 record teramati dikarantina (`9.9576%`), sedikit di bawah gate, sehingga batch berstatus `VALID`/`SUCCESS`. Namun completeness hanya `0.944`: 28 record hilang tetap merupakan data yang tidak lengkap. Gate lolos bukan bukti bahwa populasi sumber utuh.

Run 1–3 dan 5 memiliki quarantine rate di atas 10% dan ditolak. Semua fault E2 yang teramati terdeteksi dalam lima run (`FN=0`); omission tidak muncul sebagai record untuk divalidasi, sehingga merupakan risiko kehilangan yang terpisah dari klasifikasi karantina.

**Contoh payload quarantine, E2 run 1:** `TXN-20261123-JD315` memiliki `item_name=""`; kontrak menolak string yang lebih pendek dari dua karakter. Detail payload tersedia di `evidence/E2-run01-payload-samples.json` dan sumber lengkap `work/GRP-02/SCN-E2-COMP/run_01/quarantine_output.json`.

## Analisis E4: timeliness tidak tercermin pada completeness

Kelima run E4 meloloskan 500 record, mengarantina nol, dan mencatat `completeness_rate=1.0`. Namun setiap run mengevaluasi 75 fault E4 dan melewatkan semuanya (`TP=0`, `FN=75`, recall 0). Contoh run 1: `TXN-20261123-VUQQA` memiliki timestamp `2026-11-24T20:00:00Z`, bertipe `E4_FUTURE_EVENT_TIMESTAMP`, tetapi lolos ke valid output. Karena tidak ada validasi ketepatan waktu, quarantine rate 0% dan completeness 100% tidak membuktikan kepatuhan SLA atau ketepatan event-time.

## Komponen terdampak dan risiko

- **Gate berbasis quarantine rate:** empat dari lima run E2 ditolak; run 4 lolos walau completeness turun menjadi 94.4% karena omission tidak menambah jumlah record karantina.
- **BatchValidator / pemeriksaan kelengkapan:** menangkap record E2 dengan field wajib kosong/tidak valid, tetapi tidak dapat mengarantina record yang dihilangkan sebelum validasi.
- **Pemeriksaan timeliness:** lima run E4 lolos tanpa karantina walau tiap run punya 75 fault E4; SLA breach atau event-time yang keliru dapat diteruskan ke pelaporan.
- **Risiko threshold ketat (mis. 2%):** batch dengan error kecil bisa ditolak, menambah false rejection operasional dan keterlambatan proses.
- **Risiko threshold longgar (mis. 25%):** batch dengan banyak record bermasalah dapat lolos; kontaminasi dan bias downstream meningkat.
- Angka 2% dan 25% adalah ilustrasi konseptual dari pertanyaan challenge, bukan threshold yang diuji. Eksperimen ini tidak mengubah threshold maupun menguji alternatifnya.

## Artefak bukti

Relatif terhadap folder C03:

- Sepuluh baris summary E2+E4: `work/GRP-02/experiment_summary.csv`
- Hasil gabungan per run: `work/GRP-02/experiment_results.json`
- E2 sample valid + quarantined: `evidence/E2-run01-payload-samples.json`
- Artefak lengkap tiap repetisi: `work/GRP-02/SCN-E2-COMP/run_01..run_05/` dan `work/GRP-02/SCN-E4-TIME/run_01..run_05/`
- Ringkasan eksekusi E2 dan E4: `work/GRP-02/group_execution_summary.json` (ringkasan terakhir hanya merepresentasikan pemanggilan E4; tiap hasil run ada di direktori skenario masing-masing).

Semua kesimpulan dibatasi pada Dataset B, konfigurasi fault, dan sepuluh run validation ini. Eksperimen tidak menulis ke `warehouse_db` dan bukan bukti full-stack.