# 📚 End-to-End Book Recommender System

An end-to-end Machine Learning project that builds a production-ready
**Book Recommendation System** using a modular pipeline architecture and
a Streamlit-based interactive web interface.

This project demonstrates clean ML engineering practices including
configuration management, modular components, reproducibility, and
structured workflow execution.

------------------------------------------------------------------------

## 🚀 Project Overview

The system performs:

-   Data Ingestion\
-   Data Validation\
-   Data Transformation\
-   Model Training\
-   Model Evaluation\
-   Recommendation Generation via Streamlit UI

The architecture follows a **pipeline-based workflow**, ensuring
scalability and maintainability.

------------------------------------------------------------------------

## 🏗️ Project Architecture

    End-to-End Book Recommender System/
    │
    ├── books_recommender/
    │   ├── components/
    │   │   ├── stage_00_data_ingestion.py
    │   │   ├── stage_01_data_validation.py
    │   │   ├── stage_02_data_transformation.py
    │   │   ├── stage_03_model_trainer.py
    │   │   ├── stage_04_model_evaluation.py
    │   │
    │   ├── config/
    │   │   └── configuration.py
    │   │
    │   ├── constants/
    │   │   └── __init__.py
    │   │
    │   ├── pipeline/
    │   │   └── training_pipeline.py
    │   │
    │   └── utils/
    │
    ├── config/
    │   └── config.yaml
    │
    ├── app.py
    ├── main.py
    ├── requirements.txt
    └── README.md

------------------------------------------------------------------------

## ⚙️ Tech Stack

-   Python
-   Pandas
-   NumPy
-   Scikit-learn
-   YAML (Configuration Management)
-   Streamlit
-   Modular ML Pipeline Architecture
-   Conda Environment

------------------------------------------------------------------------

## 🧠 Recommendation Approach

The system uses:

-   User--Item Interaction Matrix\
-   Collaborative Filtering\
-   Cosine Similarity\
-   Model Serialization

------------------------------------------------------------------------

## 🔄 Pipeline Workflow

### 1️⃣ Data Ingestion

-   Downloads or loads dataset\
-   Extracts raw data\
-   Stores artifacts

### 2️⃣ Data Validation

-   Schema validation\
-   Missing value checks\
-   Structural integrity verification

### 3️⃣ Data Transformation

-   Preprocessing\
-   Feature engineering\
-   Matrix construction

### 4️⃣ Model Training

-   Similarity computation\
-   Recommendation logic building

### 5️⃣ Model Evaluation

-   Model performance validation

------------------------------------------------------------------------

## 🛠️ Installation & Setup

### Step 1: Clone Repository

    git clone https://github.com/autumnsumo/End-to-End-Book-Recommender-System.git
    cd End-to-End-Book-Recommender-System

### Step 2: Create Conda Environment

    conda create -n book python=3.9 -y
    conda activate book

### Step 3: Install Dependencies

    pip install -r requirements.txt

If requirements.txt is missing:

    pip install pandas numpy scikit-learn pyyaml six streamlit

------------------------------------------------------------------------

## ▶️ Running the Application (Streamlit UI)

After activating the environment:

    streamlit run app.py

Streamlit will generate a local URL:

    http://localhost:8501

Open it in your browser to interact with the Book Recommender System.

------------------------------------------------------------------------

## 🖥️ Application Features

-   Select a book from dropdown\
-   Get top recommended similar books\
-   Interactive UI\
-   Real-time recommendation results\
-   Clean web-based interface

------------------------------------------------------------------------

## 📦 Artifacts Generated

-   Raw Dataset\
-   Processed Dataset\
-   Trained Model\
-   Similarity Matrix

------------------------------------------------------------------------

## 🎯 Future Improvements

-   REST API deployment using FastAPI\
-   Dockerization\
-   CI/CD integration\
-   Cloud deployment (AWS/GCP/Azure)\
-   Enhanced evaluation metrics

------------------------------------------------------------------------

## 📌 Learning Outcomes

This project demonstrates:

-   ML system design\
-   Clean code structuring\
-   Dependency management\
-   Configuration-driven pipelines\
-   Recommender system fundamentals

------------------------------------------------------------------------

## 👨‍💻 Author

Rohith Kumar\
B.Tech CSE (AIML)\
Machine Learning & AI Enthusiast
