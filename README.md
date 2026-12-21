# Prediksi Pembatalan Reservasi Hotel

<p align="center">
  <img src="./reports/figures/eda_hotel.png" alt="Rasio pembatalan berdasarkan jenis hotel" width="720">
</p>

Repositori penelitian untuk memprediksi probabilitas pembatalan reservasi hotel menggunakan pendekatan **CRISP-DM**. Proyek membandingkan Logistic Regression, Random Forest, dan XGBoost, dengan penyetelan ambang keputusan berbasis biaya serta kalibrasi probabilitas.

## Ringkasan

- **Model utama:** calibrated XGBoost
- **Model pembanding:** Logistic Regression dan Random Forest
- **Strategi evaluasi:** temporal split dan cross-validation
- **Output:** probabilitas pembatalan, prediksi biner, serta rekomendasi tindakan
- **Artefak model:** `models/best_calibrated_xgb_model.pkl`
- **Kontrak API:** `api/schemas/openapi.yaml`

## Metode

Alur eksperimen tercatat dalam notebook utama:

```text
notebooks/Prediksi_Pembatalan_Reservasi_Hotel_.ipynb
```

Tahapan penelitian meliputi:

1. Audit dan pemahaman data.
2. Exploratory Data Analysis (EDA).
3. Pembersihan dan persiapan fitur.
4. Pemisahan data secara temporal.
5. Pelatihan model baseline dan model yang disetel.
6. Kalibrasi probabilitas.
7. Penyetelan threshold berdasarkan biaya atau F2-score.
8. Evaluasi, perbandingan novelty, dan analisis biaya.

Pemisahan data mengikuti `configs/split.json`:

- **Cutoff temporal:** `2017-01-12`
- **Data training:** 84.634 reservasi
- **Data testing:** 23.989 reservasi
- **Data dikeluarkan:** 10.767 reservasi
- **Jumlah fold temporal:** 3

## Hasil Artefak

Tabel evaluasi utama tersedia di `reports/tables/`:

| Artefak | Fungsi |
|---|---|
| `evaluation_all.csv` | Perbandingan metrik model, policy, dan jenis hotel |
| `calibration_metrics.csv` | Brier score dan log loss |
| `thresholds.csv` | Threshold global dan threshold per jenis hotel |
| `bootstrap_cost.csv` | Estimasi gain biaya dan confidence interval |
| `parameters.csv` | Parameter terbaik hasil tuning |
| `predictions_main.csv` | Probabilitas dan prediksi pada set evaluasi |
| `novelty_comparison.csv` | Perbandingan pendekatan utama dan novelty |
| `importance_*.csv` | Kepentingan fitur untuk masing-masing model |

Visualisasi tersedia di `reports/figures/`, termasuk kurva ROC, precision-recall, kalibrasi, confusion matrix, feature importance, threshold, dan analisis biaya.

## Struktur Direktori

```text
.
├── api/
│   └── schemas/
│       └── openapi.yaml
├── configs/
│   ├── environment.json
│   └── split.json
├── data/
│   └── raw/
│       ├── hotels.csv
│       └── main_12.csv
├── docs/
│   └── model-card.md
├── models/
│   └── best_calibrated_xgb_model.pkl
├── notebooks/
│   └── Prediksi_Pembatalan_Reservasi_Hotel_.ipynb
├── reports/
│   ├── figures/
│   └── tables/
├── .gitignore
├── README.md
└── requirements.txt
```

## Instalasi

Disarankan menggunakan Python 3.13 dan lingkungan virtual Windows. Versi library yang direkomendasikan tercatat di `requirements.txt` dan `configs/environment.json`.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Apabila PowerShell menolak eksekusi skrip aktivasi:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

## Menjalankan Notebook

```powershell
jupyter notebook notebooks\Prediksi_Pembatalan_Reservasi_Hotel_.ipynb
```

Jalankan semua cell secara berurutan untuk mereproduksi preprocessing, training, evaluasi, dan artefak laporan.

## Kontrak API

Spesifikasi OpenAPI tersedia di `api/schemas/openapi.yaml`.

- **Health check:** `GET /health`
- **Prediksi:** `POST /api/v1/predict-cancellation`

Request memerlukan 13 fitur:

- `hotel`
- `lead_time`
- `arrival_date_month`
- `stays_in_weekend_nights`
- `stays_in_week_nights`
- `adults`
- `children`
- `babies`
- `meal`
- `market_segment`
- `distribution_channel`
- `reserved_room_type`
- `customer_type`

Response berisi `probability_cancellation`, `threshold_applied`, `prediction`, dan `action_recommendation`. Schema lengkap dapat digunakan sebagai acuan implementasi FastAPI, Flask, atau backend lainnya.

## Reproducibility dan Artefak

- Gunakan `configs/split.json` sebagai batas pembagian temporal.
- Gunakan `configs/environment.json` sebagai catatan versi runtime dan checksum data.
- Jangan mengubah file mentah secara langsung.
- Simpan model baru beserta konfigurasi, threshold, tanggal pembuatan, checksum, dan model card.
- Jangan memuat `.pkl` dari sumber yang tidak dipercaya karena format pickle dapat menjalankan kode saat dimuat.

Dokumentasi batas penggunaan dan keterbatasan model tersedia di `docs/model-card.md`.
