# 🎬 Netflix Content Type Prediction

## 📌 Project Overview

The Netflix Content Type Prediction project is a Machine Learning classification system that predicts whether a Netflix title is a **Movie** or a **TV Show** based on its available information.

The project uses Python and Scikit-learn to preprocess data, train classification models, evaluate their performance, and make predictions through an interactive Streamlit web application.

## 🎯 Project Objective

The main objective is to build a classification model that can identify the content type of Netflix titles using the following features:

- Director
- Country
- Content Rating
- Release Year

## 📂 Dataset Information

The project uses a Netflix Movies and TV Shows dataset.

**Dataset details:**
- Total records: 8,790
- Total columns: 10
- Target variable: `type`
- Target categories: Movie and TV Show

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Streamlit
- Joblib
- Jupyter Notebook

## ⚙️ Machine Learning Workflow

1. Dataset Loading
2. Data Exploration
3. Data Cleaning and Missing Value Handling
4. Feature Selection
5. Feature Encoding
6. Train-Test Split
7. Model Training
8. Model Evaluation
9. Model Comparison
10. Streamlit Application Development

## 🤖 Machine Learning Algorithms

Three classification algorithms were initially evaluated:

1. Logistic Regression
2. Decision Tree Classifier
3. Random Forest Classifier

The Decision Tree model was selected for the final application after removing the `listed_in` feature to avoid target leakage.

## 📊 Model Performance

**Decision Tree Classifier**

- Training Accuracy: To be confirmed after final validation
- Testing Accuracy: 93.97%

The reported testing accuracy was obtained using an 80/20 train-test split.

## 🔍 Feature Engineering

The following features were used:

- Director and Country: Combined into a text feature and transformed using TF-IDF.
- Rating: Encoded using One-Hot Encoding.
- Release Year: Standardized using StandardScaler.

The `listed_in` feature was excluded because its category descriptions can directly reveal whether content is a Movie or TV Show.

## 🌐 Streamlit Web Application

The project includes an interactive web application where users can enter:

- Director Name
- Country
- Content Rating
- Release Year

The trained model predicts whether the entered content is a Movie or TV Show.

## 📁 Project Structure

```text
Netflix_Content_Type_Prediction/
│
├── Dataset.csv
├── content_type_prediction.ipynb
├── content_type_model.pkl
├── app.py
├── requirements.txt
├── README.md
│
└── screenshots/
    ├── 01_homepage.png
    ├── 02_movie_prediction.png
    └── 03_tv_show_prediction.png
```

## 🚀 Installation and Execution

### Step 1: Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

### Step 2: Navigate to the Project Folder

```bash
cd Netflix_Content_Type_Prediction
```

### Step 3: Install Dependencies

```bash
pip install -r requirements.txt
```

### Step 4: Run the Streamlit Application

```bash
streamlit run app.py
```

The application will open in your web browser.

## 📦 Requirements

The project dependencies are listed in `requirements.txt`:

```text
pandas
numpy
scikit-learn
streamlit
joblib
```

## 💡 Key Learnings

Through this project, I gained practical experience in:

- Binary Classification
- Data Preprocessing
- Feature Engineering
- TF-IDF Vectorization
- One-Hot Encoding
- Decision Tree Classification
- Model Evaluation
- Avoiding Target Leakage
- Building Interactive ML Applications using Streamlit

## 👨‍💻 Internship Project

**Organization:** Auspify Technologies

**Domain:** Machine Learning

**Project:** Task 2 – Content Type Prediction Model

---

⭐ This project was developed as part of my Machine Learning Internship at Auspify Technologies.