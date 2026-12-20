# Prediksi Pembatalan Reservasi Hotel

Repositori penelitian dan model machine learning untuk memprediksi pembatalan reservasi hotel berdasarkan fitur pemesanan.

## Gambaran Proyek

- Pendekatan: CRISP-DM
- Model utama: calibrated XGBoost
- Model pembanding: Logistic Regression dan Random Forest
- Validasi: temporal split dan cross-validation
- Artefak utama: `models/best_calibrated_xgb_model.pkl`

Jalankan notebook utama untuk mereproduksi analisis:

```text
notebooks/Prediksi_Pembatalan_Reservasi_Hotel_.ipynb
```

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
│       └── main_12.csv
├── docs/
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

## Peran Direktori

- `data/raw/`: data sumber mentah. Jangan ubah file mentah secara langsung.
- `notebooks/`: notebook eksperimen dan alur CRISP-DM.
- `configs/`: parameter lingkungan dan definisi temporal split.
- `models/`: model yang dipilih untuk deployment. Simpan versi model dan metadata bersama.
- `api/schemas/`: kontrak API OpenAPI untuk tim backend.
- `reports/figures/`: visualisasi hasil EDA dan evaluasi.
- `reports/tables/`: tabel metrik, prediksi, dan ringkasan eksperimen.
- `docs/`: dokumentasi arsitektur, model, dan proses data.

## Artefak

`environment.json` mencatat versi Python dan library, sedangkan `split.json` mencatat batas pemisahan data temporal. Jangan mengganti artefak tanpa memperbarui konfigurasi dan dokumentasinya.

Untuk model biner `.pkl`, produksi sebaiknya menggunakan artefak bertanda versi, misalnya `best_calibrated_xgb_model_v1.pkl`, dan menyimpan checksum serta metadata versi. Pastikan artefak yang diterbitkan aman untuk dimuat; jangan memuat pickle yang tidak berasal dari sumber tepercaya.

Jika `hasil_novelty.zip` tersedia, tempatkan sebagai `reports/hasil_novelty.zip` atau gunakan GitHub Releases untuk file besar/binari. Tambahkan dokumentasi isi, versi, tanggal, dan checksum.

## Instalasi

Gunakan Python 3.13 atau lingkungan yang kompatibel dengan versi di `configs/environment.json`.

```bash
python -m venv .venv
.venv\Scripts\activate
python -m pip install -r requirements.txt
jupyter notebook
```

## Kontrak API

Skema HTTP tersedia di `api/schemas/openapi.yaml` dan telah diselaraskan dengan fitur notebook serta kontrak pada penelitian:

- Endpoint: `POST /api/v1/predict-cancellation`
- Request: 13 fitur pemesanan, termasuk `hotel`, `lead_time`, dan informasi tipe reservasi.
- Response: `probability_cancellation`, `threshold_applied`, `prediction`, dan `action_recommendation`.

Tim backend dapat mengimplementasikan endpoint tersebut dalam FastAPI atau Flask dengan memuat model dari `models/best_calibrated_xgb_model.pkl`.
