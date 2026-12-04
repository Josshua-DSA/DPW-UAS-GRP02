# C01 — Fault Diagnosis & Quarantine Attribution

## Identitas dan metode

- Kelompok: `GRP-02`
- Operator: `M1`
- Dataset: `DS-GRP-02` — 500 record
- Mode: `validation`
- Repetisi: 1 untuk setiap skenario
- Output terisolasi: `UAS-DATA-QUALITY/INDIVIDUAL-CHALLENGES/C01-FAULT-DIAGNOSIS/work/GRP-02/`
- Runner melaporkan: `[COMPLETED]`, `DatasetImmutable=True`

Eksperimen memakai Dataset B kelompok yang sama, tanpa mengubah hasil eksperimen kelompok. Skenario E1 dan E3 dijalankan terpisah; E3 memakai `--resume` agar hasil E1 tetap utuh.

## Expected vs Actual

Expected di sini berarti kondisi yang hendak diuji oleh fault injection: fault E1/E3 harus dideteksi dan dikarantina; record normal harus tetap lolos. Jumlah deteksi aktual berasal dari confusion matrix eksperimen, bukan target yang direka.

| Skenario | Expected dari fault injection | Actual | Penilaian |
|---|---|---|---|
| E1 Accuracy | 75 fault E1 diuji; fault terdeteksi seharusnya dikarantina | 40 tertangkap/dikarantina, 35 lolos; 425 normal lolos, 0 false positive | Deteksi parsial; recall 0.5333 |
| E3 Consistency | 75 fault E3 diuji; konflik harus terdeteksi, record normal tetap lolos | 0 tertangkap, 75 lolos; 425 normal lolos, 0 false positive | Deteksi gagal; recall 0.0 |

## Hasil aktual — E1 Accuracy

| Metrik | Hasil |
|---|---:|
| Record input | 500 |
| True positive (fault tertangkap) | 40 |
| False negative (fault lolos) | 35 |
| True negative (record normal diloloskan) | 425 |
| False positive (record normal ditolak) | 0 |
| Record dikarantina | 40 |
| Precision | 1.0 |
| Recall | 0.5333 |
| F1-score | 0.6956 |
| Accuracy | 0.93 |

Validator menangkap 40 dari 75 fault E1. Contoh yang tertangkap: `TXN-20261123-B1AZB` memiliki `quantity=2` dan `unit_price=12000`, sehingga jumlah seharusnya `24000`; tetapi `total_amount=36500`. Record masuk karantina dengan alasan aritmetika tidak cocok.

Sebanyak 35 fault lolos. Contoh `TXN-20261123-GI0NP` berisi `item_name="Menu Khusus Tidak Terdaftar"`, tetapi lolos ke `valid_output.json`. Nilai aritmetikanya cocok, sehingga validasi kontrak baris tunggal tidak menangkap item yang tidak terdaftar di katalog.

## Hasil aktual — E3 Consistency

| Metrik | Hasil |
|---|---:|
| Record input | 500 |
| True positive (fault tertangkap) | 0 |
| False negative (fault lolos) | 75 |
| True negative (record normal diloloskan) | 425 |
| False positive (record normal ditolak) | 0 |
| Record dikarantina | 0 |
| Precision | `null` |
| Recall | 0.0 |
| F1-score | `null` |
| Accuracy | 0.85 |

Seluruh 75 fault E3 lolos dan tidak ada record E3 yang dikarantina. Accuracy `0.85` bukan bukti deteksi fault yang baik: validator meloloskan 425 record normal, tetapi gagal menangkap semua 75 fault.

Contoh konflik relasional: `TXN-20261123-P6HI0` memiliki `canteen_stall_id="STALL-04"` dan `canteen_stall_name="Kantin Barokah"`, tetapi lolos ke `valid_output.json`. Ini menunjukkan validasi tidak memeriksa kesesuaian ID stan dengan nama stan.

Contoh konflik duplikasi: `injected_dataset.json` memuat dua record dengan `transaction_id="TXN-20261123-XS3KU"`, tetapi atribut mahasiswa, waktu, stan, dan menu berbeda. Record tersebut juga ditemukan di `valid_output.json`; hasil evaluasi E3 mencatat `E3_DUPLICATE_CONFLICT` sebagai fault yang lolos.

### Anomali provenance E3

Metadata `missed_faults` untuk duplikasi mencatat `original_transaction_id="TXN-20261123-25H3C"`, sedangkan kedua payload di `injected_dataset.json` memakai ID `TXN-20261123-XS3KU`. ID `25H3C` tidak ditemukan saat dicari di `valid_output.json` maupun pada dua record yang diperiksa di `injected_dataset.json`. Karena itu, bukti menunjukkan adanya dua payload `XS3KU` yang konflik, tetapi metadata linkage ke ID asal tidak konsisten. Laporan ini tidak menyimpulkan bahwa payload `25H3C` hilang dari seluruh proses.

## Diagnosis komponen

- **`BatchValidator` bekerja untuk sebagian constraint per record.** Bukti: E1 menangkap ketidakcocokan `total_amount` terhadap `quantity × unit_price` dan mengirim record ke karantina.
- **Quarantine writer berfungsi pada record yang ditolak validator.** Bukti: `quarantine_output.json` E1 berisi 40 record; pada E3 jumlahnya 0 karena tidak ada fault yang ditandai invalid.
- **Cakupan validasi belum mencakup referensi katalog.** Item yang tidak terdaftar lolos ketika field dan perhitungan dasar valid.
- **Cakupan validasi belum mencakup pemeriksaan lintas-record dan relasional.** Konflik ID–nama stan serta duplikasi `transaction_id` dengan isi berbeda lolos.
- **Batas evaluasi yang teramati:** kesimpulan ini berlaku untuk skenario, dataset, dan run yang diuji; bukan klaim bahwa setiap variasi input akan selalu berperilaku sama.

## Dampak potensial ke downstream

- Item di luar katalog dapat masuk agregasi menu atau laporan penjualan sebagai produk yang tidak dikenal.
- Konflik ID–nama stan dapat salah mengatribusikan transaksi atau pendapatan ke stan.
- Duplikasi ID dengan isi berbeda dapat menggandakan hitungan, menciptakan konflik fakta transaksi, dan mengganggu agregasi downstream.

Dampak tersebut adalah risiko yang ditunjukkan oleh jenis fault dan jalur validasi; eksperimen C01 tidak menjalankan query downstream untuk mengukur dampak aktualnya.

## Artefak bukti

Semua path relatif ke `UAS-DATA-QUALITY/INDIVIDUAL-CHALLENGES/C01-FAULT-DIAGNOSIS/`:

- E1 log: `work/GRP-02/SCN-E1-ACC/run_01/execution_log.txt`
- E1 quarantine: `work/GRP-02/SCN-E1-ACC/run_01/quarantine_output.json`
- E1 hasil, confusion matrix, metrik, dan missed faults: `work/GRP-02/SCN-E1-ACC/run_01/experiment_result.json`
- E1 record yang lolos: `work/GRP-02/SCN-E1-ACC/run_01/valid_output.json`
- E3 hasil, confusion matrix, metrik, dan missed faults: `work/GRP-02/SCN-E3-CONS/run_01/experiment_result.json`
- E3 dataset terinjeksi: `work/GRP-02/SCN-E3-CONS/run_01/injected_dataset.json`
- E3 record yang lolos: `work/GRP-02/SCN-E3-CONS/run_01/valid_output.json`

Screenshot terminal bersifat pendukung; artefak JSON dan log di atas menjadi bukti utama sesuai checklist C01.