# Model Card

## Intended Use

Model mendukung analisis risiko pembatalan reservasi hotel. Gunakan sebagai sistem pengambilan keputusan yang dapat diaudit, bukan sebagai satu-satunya keputusan operasional.

## Training

- Data: `data/raw/main_12.csv`
- Temporal split: `configs/split.json`
- Environment: `configs/environment.json`
- Primary artifact: `models/best_calibrated_xgb_model.pkl`
- Evaluation results: `reports/tables/evaluation_all.csv`

## Metrics

Gunakan `reports/tables/calibration_metrics.csv`, `reports/tables/thresholds.csv`, dan tabel evaluasi lain sebagai sumber hasil utama.

## Limitations

Performa dapat berubah mengikuti periode reservasi, jenis hotel, kanal pemesanan, dan perubahan perilaku pelanggan. Evaluasi ulang perlu dilakukan sebelum deployment dan ketika distribusi data berubah.

## Safety

Jangan menyimpan atau mengirim data pribadi tanpa kontrol akses. Pastikan prediksi memiliki batas keputusan yang disetujui oleh pemilik bisnis.
