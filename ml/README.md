# AirCast ML

Trening i weryfikacja modeli prognozowania jakości powietrza dla Krakowa.

Część monorepo **AirCast**. Backend: [`../backend/`](../backend/), frontend: [`../frontend/`](../frontend/).

## Stack

- Python, scikit-learn (HistGradientBoostingRegressor)
- pandas, numpy, joblib
- Dane: pomiary GIOŚ/Kaggle 2017–2023

## Modele

Wytrenowane modele dla: PM10, PM2.5, PM1, NO₂, O₃, CO, SO₂.

Pliki `.joblib` w `models/` — po treningu kopiowane do `../backend/models/` do użycia w API.

## Uruchomienie

```bash
pip install -r requirements.txt
python train.py           # trening wszystkich modeli
python verify_models.py   # weryfikacja (MAE, R², wykresy)
python correlation_and_data_prep.py  # przygotowanie danych
```

## Struktura

```
ml/
├── data/                  # zmergowane CSV per zanieczyszczenie
├── joint_data_2017-2023/  # surowe dane wielostacyjne
├── models/                # wytrenowane modele .joblib
├── scripts/               # narzędzia pomocnicze
├── train.py               # główny skrypt treningu
└── verify_models.py       # weryfikacja modeli
```
