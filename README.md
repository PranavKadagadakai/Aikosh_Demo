# AIKosh SDK & Customer Churn Analytics Workshop

## Overview

This workshop consists of two hands-on notebooks:

### Notebook A: AIKosh Platform & SDK

Learn how to:

* Authenticate with AIKosh
* Discover datasets
* Discover models
* Inspect metadata
* Explore asset file structures
* Download datasets and models
* Understand dataset-model compatibility

### Notebook B: Customer Churn Analytics

Learn how to:

* Frame a business analytics problem
* Explore customer churn data
* Visualize patterns
* Train a machine learning model
* Generate churn predictions
* Interpret business impact

---

# AIKosh Platform

AIKosh is the National AI Repository developed under the IndiaAI Mission. It provides access to datasets, AI models, metadata, documentation, and APIs that support AI research, development, and deployment.

Throughout this workshop, we will use the AIKosh Python SDK to discover datasets and models, inspect metadata, explore file structures, and download AI assets programmatically.

## Important Links

### AIKosh Portal

https://aikosh.indiaai.gov.in/home

### AIKosh Python SDK

https://pypi.org/project/aikosh/

### AIKosh Documentation

The SDK includes built-in function discovery:

```python
import aikosh

aikosh.list_functions()
```

This allows users to explore available SDK functionality directly from Python.

---

# Prerequisites

## Option 1: Local Python Setup (Recommended)

### Install Python

Download and install Python 3.11+:

https://www.python.org/downloads/

Verify installation:

```bash
python --version
```

or

```bash
python3 --version
```

---

## Create Virtual Environment

### Windows

```bash
python -m venv .venv
```

Activate:

```bash
.venv\Scripts\activate
```

---

### macOS / Linux

```bash
python3 -m venv .venv
```

Activate:

```bash
source .venv/bin/activate
```

---

## Upgrade pip

```bash
python -m pip install --upgrade pip
```

---

## Install Workshop Packages

```bash
pip install notebook
pip install pandas
pip install seaborn
pip install matplotlib
pip install scikit-learn
pip install python-dotenv
pip install aikosh
```

---

## Start Jupyter Notebook

```bash
python -m notebook --port 8080
```

Open the displayed URL in your browser.

---

# AIKosh API Key Setup

## Windows

Create a file named:

```text
.env
```

Contents:

```text
AIKOSH_API_KEY=YOUR_API_KEY_HERE
```

---

## macOS / Linux

Create:

```text
.env
```

Contents:

```text
AIKOSH_API_KEY=YOUR_API_KEY_HERE
```

---

## Load Environment Variables

```python
from dotenv import load_dotenv
import os

load_dotenv()

API_KEY = os.getenv("AIKOSH_API_KEY")
```

---

# Option 2: Google Colab

## Create Notebook

Open:

https://colab.research.google.com

Create a new notebook.

---

## Install Dependencies

Run:

```python
!pip install -q aikosh pandas seaborn matplotlib scikit-learn python-dotenv
```

---

## Configure AIKosh API Key

Open:

**Secrets** (🔑 icon on left sidebar)

Create:

```text
AIKOSH_API_KEY
```

Paste your AIKosh API key as the value.

Enable notebook access.

---

## Read Secret

```python
from google.colab import userdata

API_KEY = userdata.get("AIKOSH_API_KEY")
```

---

## Upload Dataset for Churn Notebook

From the left sidebar:

```text
Files
→ Upload
→ Telco-Customer-Churn.csv
```

---

# Notebook A: AIKosh SDK

## Step 1 — Import Libraries

```python
import os
import aikosh

from dotenv import load_dotenv
```

---

## Step 2 — Load API Key

### Local

```python
load_dotenv()

API_KEY = os.getenv("AIKOSH_API_KEY")

aikosh.set_api_key(API_KEY)
```

### Google Colab

```python
from google.colab import userdata

API_KEY = userdata.get("AIKOSH_API_KEY")

aikosh.set_api_key(API_KEY)
```

---

## Step 3 — Verify Connectivity

```python
print(aikosh.ping())
```

---

## Step 4 — Explore Available Functions

```python
aikosh.list_functions()
```

---

## Step 5 — View Dataset Filter Metadata

```python
aikosh.get_datasets_filter_info()
```

---

## Step 6 — View Model Filter Metadata

```python
aikosh.get_models_filter_info()
```

---

## Step 7 — Search Datasets

```python
datasets = aikosh.list_directory(
    "dataset",
    filters={
        "page": 1,
        "size": 10,
        "keyword": "health",
        "accessScope": "all"
    }
)

datasets
```

---

## Step 8 — Extract Dataset ID

```python
dataset_id = datasets["data"]["data"][0]["id"]

print(dataset_id)
```

---

## Step 9 — Retrieve Dataset Metadata

```python
dataset_metadata = aikosh.get_metadata(
    "dataset",
    dataset_id
)

dataset_metadata
```

---

## Step 10 — List Dataset Files

```python
aikosh.list_files(
    "dataset",
    dataset_id,
    filters={
        "directory_path": "",
        "page": 1,
        "limit": 50
    }
)
```

---

## Step 11 — Download Dataset

```python
aikosh.download(
    {
        "identifier": dataset_id,
        "type": "dataset",
        "destination_path": "./downloads"
    }
)
```

---

## Step 12 — Search Models

```python
models = aikosh.list_directory(
    "model",
    filters={
        "page": 1,
        "size": 10,
        "accessScope": "all"
    }
)

models
```

---

## Step 13 — Extract Model ID

```python
model_id = models["data"]["data"][0]["id"]

print(model_id)
```

---

## Step 14 — Retrieve Model Metadata

```python
model_metadata = aikosh.get_metadata(
    "model",
    model_id
)

model_metadata
```

---

## Step 15 — List Model Files

```python
aikosh.list_files(
    "model",
    model_id,
    filters={
        "directory_path": "",
        "page": 1,
        "limit": 50
    }
)
```

---

## Step 16 — Download Model

```python
aikosh.download(
    {
        "identifier": model_id,
        "type": "model",
        "destination_path": "./downloads/models"
    }
)
```

---

# Notebook B: Customer Churn Analytics

## Step 1 — Import Libraries

```python
import pandas as pd
import seaborn as sns

from sklearn.model_selection import train_test_split
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report
from sklearn.metrics import confusion_matrix
```

---

## Step 2 — Load Dataset

### Local

```python
df = pd.read_csv("Telco-Customer-Churn.csv")
```

### Google Colab

```python
df = pd.read_csv("/content/Telco-Customer-Churn.csv")
```

---

## Step 3 — Inspect Dataset

```python
df.head()
```

```python
df.shape
```

```python
df.info()
```

---

## Step 4 — Remove Customer Identifier

```python
df = df.drop(columns=["customerID"])
```

---

## Step 5 — Convert TotalCharges

```python
df["TotalCharges"] = pd.to_numeric(
    df["TotalCharges"],
    errors="coerce"
)
```

---

## Step 6 — Handle Missing Values

```python
df["TotalCharges"] = df["TotalCharges"].fillna(
    df["TotalCharges"].median()
)
```

---

## Step 7 — Churn Distribution

```python
df["Churn"].value_counts()
```

---

## Step 8 — Churn Visualization

```python
sns.countplot(
    x="Churn",
    data=df
)
```

---

## Step 9 — Contract Type vs Churn

```python
sns.countplot(
    x="Contract",
    hue="Churn",
    data=df
)
```

---

## Step 10 — Monthly Charges vs Churn

```python
sns.boxplot(
    x="Churn",
    y="MonthlyCharges",
    data=df
)
```

---

## Step 11 — Encode Categorical Variables

```python
df = pd.get_dummies(
    df,
    drop_first=True
)
```

---

## Step 12 — Define Features and Target

```python
X = df.drop(columns=["Churn_Yes"])

y = df["Churn_Yes"]
```

---

## Step 13 — Train/Test Split

```python
X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.2,
    random_state=42,
    stratify=y
)
```

---

## Step 14 — Train Logistic Regression Model

```python
model = LogisticRegression(
    max_iter=1000
)

model.fit(X_train, y_train)
```

---

## Step 15 — Generate Predictions

```python
preds = model.predict(X_test)

preds
```

---

## Step 16 — Generate Churn Probabilities

```python
probs = model.predict_proba(X_test)

probs[:5]
```

---

## Step 17 — Evaluate Model

```python
print(
    classification_report(
        y_test,
        preds
    )
)
```

---

## Step 18 — Confusion Matrix

```python
print(
    confusion_matrix(
        y_test,
        preds
    )
)
```

---

## Step 19 — Feature Importance Analysis

```python
coef_df = pd.DataFrame(
    {
        "Feature": X.columns,
        "Coefficient": model.coef_[0]
    }
)
```

---

## Step 20 — Identify Top Churn Drivers

```python
coef_df.sort_values(
    by="Coefficient",
    ascending=False
).head(10)
```
