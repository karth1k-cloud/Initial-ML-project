# 📘 ML Prediction Pipeline using GitHub Actions

A Machine Learning prediction pipeline that trains a linear regression model and runs predictions, automated via GitHub Actions CI/CD.

## 🏗 Project Structure

```
CICD_G1/
├── src/
│   ├── __init__.py
│   ├── train.py          # Model training
│   ├── predict.py        # Prediction logic
│   └── model.pkl         # Saved model (generated)
├── data/
│   └── data.csv          # Sample dataset
├── main.py               # Entry point
├── requirements.txt
├── .github/
│   └── workflows/
│       └── ml.yml        # GitHub Actions workflow
└── README.md
```

## ⚙️ Local Setup

```bash
python -m venv venv
venv\Scripts\activate        # Windows
pip install -r requirements.txt
```

## 🔁 Run Locally

```bash
python main.py
```

**Expected output:**
```
Model trained and saved!
Prediction for input 10: 20.0
```

## 🚀 CI/CD with GitHub Actions

The workflow (`.github/workflows/ml.yml`) triggers on every push to `main`:

1. Checks out the code
2. Sets up Python 3.11
3. Installs dependencies
4. Runs the ML pipeline

### Push to GitHub

```bash
git init
git add .
git commit -m "Initial ML project"
git branch -M main
git remote add origin <your-repo-url>
git push -u origin main
```

Then visit **GitHub → Actions tab** to see the pipeline run.

## 🔄 Optional Enhancements

- **Scheduled runs:** Add `cron: "0 9 * * *"` to run daily
- **Real datasets:** Replace dummy data with `pd.read_csv("data/data.csv")`
- **Save outputs:** Write predictions to `output.txt`
- **Model versioning:** Integrate DVC or MLflow
