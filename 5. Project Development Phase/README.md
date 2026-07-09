# Human Development Index (HDI) Prediction

## Project Overview

This project predicts the Human Development Index (HDI) of a country using Machine Learning.

The model uses:
- Country
- Expected Years of Schooling
- Mean Years of Schooling
- Gross National Income (GNI) Per Capita

to predict the HDI score and classify it into:
- Low HDI
- Medium HDI
- High HDI
- Very High HDI

---

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-Learn
- Flask
- HTML
- CSS

---

## Machine Learning Model

Model Used:
- Linear Regression

Performance Metrics:
- R² Score: 0.9808
- MSE: 0.0005

---

## Project Structure

```text
Dataset/
  └── HDI.csv
Flask/
  ├── static/
  ├── templates/
  ├── app.py
  ├── models.py
  ├── init_db.py
  ├── schema.sql
  ├── HDI.pkl
  └── hdi_wellbeing.db
Training/
  ├── HumDevIndex.ipynb
  └── train.py
```

---

## Setup & Running Instructions

### Clone Repository
```bash
git clone <repository-url>
```

### Navigate to Flask Folder
```bash
cd "5. Project Development Phase/Flask"
```

### Install Dependencies
```bash
pip install -r requirements.txt
```

### Initialize Database
```bash
python init_db.py
```

### Run Application
```bash
python app.py
```

Open:
```text
http://127.0.0.1:8000
```

## Features
- HDI Prediction
- Country Selection
- Interactive Web Interface
- HDI Category Classification
