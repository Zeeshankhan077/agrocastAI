# AgroCast AI - Crop Price Prediction and Recommendation

This project runs a single Flask backend (127.0.0.1:5000) that provides:
- Crop Price Prediction
- Crop Recommendation

## Structure
- `Crop-Price-Prediction-Using-Random-Forest-main/src/` — price prediction backend
- `Crop_Recommendation-main/` — crop recommendation backend
- `index/` — frontend landing and prediction UI

## Run Price Prediction
```powershell
cd "Crop-Price-Prediction-Using-Random-Forest-main/src"
python -m venv .venv
.venv\Scripts\pip install -r requirements.txt
$env:MONGO_URL="mongodb://localhost:27017/cropdb"
.venv\Scripts\python app.py
```

## Frontend
- Open `index/index.html` (landing) and `index/predict.html` (price prediction UI)
- Recommendation is served at `http://127.0.0.1:5000/recommend`
