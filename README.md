# Air Quality Transformer — Sustainable Smart Cities 🌆🌫️

A Transformer-based deep learning framework for forecasting air pollutant levels (CO, NO₂, NOₓ, Benzene), built on the UCI Air Quality dataset and benchmarked against LSTM, GRU, and CNN baselines.

Research paper + implementation submitted as an AI/Deep Learning project at Galala University.

https://ieeexplore.ieee.org/document/11581965

## 📄 Abstract

Air quality prediction is vital for public health and sustainable urban management, but pollution data is noisy, has complex temporal dependencies, and often contains missing values. This project builds a full preprocessing pipeline (missing-value handling, outlier removal, cyclical time feature engineering) and a multi-head self-attention Transformer model to forecast key pollutants, comparing it against traditional deep learning approaches.

## 🏆 Results

| Model | R² Score | MAE | RMSE |
|---|---|---|---|
| LSTM | 0.7812 | 9.462 | 13.842 |
| GRU | 0.8256 | 7.846 | 11.672 |
| CNN | 0.8721 | 6.214 | 9.231 |
| **Transformer (Ours)** | **0.9133** | **4.862** | **7.215** |

The Transformer model achieved the best performance across all metrics, effectively capturing both short- and long-term temporal dependencies via multi-head self-attention.

See [`docs/poster.jpg`](docs/poster.jpg) for the full visual breakdown of methodology and findings.

## 🧠 Methodology

1. **Data preprocessing** — missing value imputation, outlier removal, normalization
2. **Feature engineering** — cyclical encodings for hour/day/month (sin/cos) to capture daily and seasonal patterns
3. **Baseline models** — LSTM, GRU, and CNN (1D convolution) sequence models
4. **Transformer architecture** — 8 stacked transformer encoder blocks with multi-head self-attention, residual connections, layer normalization, and global average pooling
5. **Evaluation** — MSE, RMSE, MAE, and R² across all four models on a held-out test set

## 🛠️ Tech Stack

- Python, TensorFlow / Keras
- scikit-learn (preprocessing, metrics, train/test splitting)
- pandas, NumPy, SciPy
- Matplotlib, Seaborn (visualization)

## 🚀 Getting Started

```bash
git clone https://github.com/mirnawalid/AirQuality-Transformer-SmartCities.git
cd AirQuality-Transformer-SmartCities

pip install -r requirements.txt

jupyter notebook notebooks/air_quality_transformer.ipynb
```

Run all cells top to bottom — the notebook generates the dataset, trains all four models, evaluates them, and produces the comparison charts.

## 📁 Project Structure

```
AirQuality-Transformer-SmartCities/
├── README.md
├── .gitignore
├── requirements.txt
├── notebooks/
│   └── air_quality_transformer.ipynb
└── docs/
    ├── paper.pdf
    └── poster.jpg
```

## 👥 Authors

- Mohamed Desoky — Faculty of Computer Sciences and Engineering, Galala University
- Mahmoud Emad — Faculty of Computer Sciences and Engineering, Galala University
- **Mirna Walid Shehata** — Faculty of Computer Sciences and Engineering, Galala University
- Safa Hafez Elaskary — Faculty of Computer Sciences and Engineering, Galala University

## 📬 Contact

**Mirna Walid**
📧 mws103561@gu.edu.eg
📞 +20 109031364
🔗 [LinkedIn](https://linkedin.com/in/mirna-walid-145a163b5)
💻 [GitHub](https://github.com/mirnawalid)
