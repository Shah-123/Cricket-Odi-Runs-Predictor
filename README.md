# 🏏 Cricket ODI Runs Predictor

A machine learning-powered web application and API that predicts the final score of an ODI (One Day International) cricket match based on real-time match conditions.

## 🚀 Overview

This project leverages historical ODI match data to provide accurate score predictions. It offers two interfaces:
1. **Streamlit Web App**: A user-friendly dashboard for interactive predictions.
2. **FastAPI Backend**: A high-performance API for programmatic access to predictions.

## ✨ Features

- **Real-time Prediction**: Predicts total runs based on current score, balls left, and wickets lost.
- **Dynamic Input**: Supports various venues and all major international cricket teams.
- **Advanced Preprocessing**: Uses automated pipelines for feature scaling and categorical encoding.
- **High Performance**: Built with **XGBoost**, one of the most efficient gradient boosting frameworks.

## 🛠️ Tech Stack

- **Languge**: Python 3.x
- **Frontend/UI**: [Streamlit](https://streamlit.io/)
- **API Framework**: [FastAPI](https://fastapi.tiangolo.com/)
- **ML Frameworks**: 
  - [XGBoost](https://xgboost.readthedocs.io/)
  - [Scikit-Learn](https://scikit-learn.org/)
- **Data Manipulation**: [Pandas](https://pandas.pydata.org/)
- **Model Persistence**: [Joblib](https://joblib.readthedocs.io/)

## 📥 Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Shah-123/Cricket-Odi-Runs-Predictor.git
   cd Cricket-Odi-Runs-Predictor
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## 🎮 Usage

### 1. Running the Web App (Streamlit)
To launch the interactive dashboard, run:
```bash
streamlit run Cricket_score_prediction.py
```
This will open the app in your local browser at `http://localhost:8501`.

### 2. Running the API Backend (FastAPI)
To start the API server, run:
```bash
uvicorn Backend:app --reload
```
The API will be available at `http://localhost:8000`. You can access the interactive documentation at `http://localhost:8000/docs`.

The API Backend requires a pre-trained model file named `trained_model.pkl`. You can generate this by training the model in `Cricket.ipynb` or by modifying `Backend.py` to train on startup (similar to the Streamlit app).

## 📊 Model Details

The prediction engine uses an **XGBoost Regressor** trained on a comprehensive dataset of ODI matches. Key input features include:
- **Venue**: The stadium where the match is played.
- **Batting Team**: The team currently batting.
- **Bowling Team**: The team currently bowling.
- **Match State**: Balls left, wickets left, current score, current run rate (CRR).
- **Recent Momentum**: Total runs scored in the last 5 overs.

## 📁 Project Structure

```text
Cricket-Odi-Runs-Predictor/
├── Cricket.ipynb              # Model development and EDA
├── Cricket_score_prediction.py # Streamlit UI implementation
├── Backend.py                 # FastAPI implementation
├── final_data.csv             # Processed dataset
├── requirements.txt           # Project dependencies
└── README.md                  # Project documentation
```

## 🤝 Contributing

Contributions are welcome! If you'd like to improve the model or add new features, please fork the repository and create a pull request.

## 📜 License

This project is licensed under the MIT License.

---
**Disclaimer:** This is a data-driven prediction tool and should be used for educational/entertainment purposes. Actual match results may vary.
