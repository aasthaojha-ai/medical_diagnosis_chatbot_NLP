# 🩺 Medical Symptom Assistant

An advanced, completely offline and standalone **Streamlit** dashboard designed for real-time medical symptom tracking and classification. The system uses a two-tier machine learning and deep learning architecture to recognize symptoms from unstructured chat query inputs and map those symptoms into clinical disease predictions, complete with description, severity metrics, and recommended precautions.

---

## 🌟 Key Features

*   **Offline-First Native Chat UI**: An elegant, ChatGPT-style chat interface using Streamlit's native messaging capabilities. No database connections, cloud storage, or external API calls are required.
*   **Deep Learning NLP Engine (Tier 1)**: Tokenizes, stems, and analyzes free-text user descriptions to identify and map raw speech into structured symptom classes using a PyTorch neural network.
*   **Ensemble Disease Predictor (Tier 2)**: Processes a binary symptom checklist vector using a Scikit-Learn classifier to predict the most probable clinical condition.
*   **Interactive Sidebar Symptom Log**: 
    *   Lists all currently identified symptoms in real time.
    *   Provides quick-removal buttons (`❌`) to delete mistakenly classified symptoms.
    *   Includes a **Manual Symptom Selector** to search and add symptoms directly from the database if the NLP model does not recognize them.
*   **Clinical Diagnosis Report Card**: Formats a professional summary featuring:
    *   Predicted Disease
    *   Condition Description
    *   Bullet-point recommended clinical precautions (with automatic cleanup of missing/empty values)
    *   Symptom severity weights (with a high-visibility alert recommending professional clinical consultation if severity levels cross warning thresholds).

---

## 📂 Project Directory Structure

The repository is structured logically to represent each component of the training and deployment pipeline:

```bash
├── app.py                     # Standalone Streamlit application (Main Dashboard)
├── app_flask_backup.py        # Reference backup of the original Flask web app
├── model_training.ipynb       # Jupyter notebook detailing dataset analysis & model training
├── nnet.py                    # PyTorch Neural Network architecture definition
├── nltk_utils.py              # NLP utility functions (tokenization, Porter stemming, bag of words)
├── intents.json               # Intent configuration file mapping conversational patterns to symptom tags
│
├── data/                      # Folder containing structured dataset CSV files
│   ├── dataset.csv            # Raw clinical symptoms-to-disease training records
│   ├── list_of_symptoms.pickle# Serialized python list of the dataset's column headers
│   ├── Symptom-severity.csv   # Mapped weights representing the clinical severity of each symptom
│   ├── symptom_Description.csv# Detailed medical descriptions of target diseases
│   └── symptom_precaution.csv # Recommended self-care and medical precautions per disease
│
└── models/                    # Folder containing trained model checkpoint weights
    ├── data.pth               # PyTorch NLP symptom classification weights
    └── fitted_model.pickle    # Scikit-Learn disease prediction classifier (DecisionTree/Ensemble)
```

---

## ⚙️ Technical Architecture

This application operates on a robust **double-layered classification pipeline**:

```mermaid
graph TD
    UserQuery[User types query: 'My abdomen hurts & I have a fever'] --> Preprocessing[nltk_utils: Tokenize + Porter Stemmer]
    Preprocessing --> NLP[nnet: PyTorch NeuralNet]
    NLP --> TagPrediction[Predict Symptom: abdominal_pain & high_fever]
    TagPrediction --> Log[Add to Sidebar Symptom Log]
    
    Log --> UserAction[User types 'Done' or clicks 'Run Diagnosis']
    UserAction --> MLInput[Generate Binary Symptom Checklist Vector]
    MLInput --> MLClassifier[models: Scikit-learn Classifier]
    MLClassifier --> DiseasePrediction[Predict Disease: e.g., Typhoid]
    DiseasePrediction --> CSVLookup[Lookup Description, Precautions, and Severity Weights]
    CSVLookup --> Output[Render Clinical Diagnosis Card + Severity Warnings]
```

---

## 🚀 Getting Started

### 📋 Prerequisites
Make sure you have **Python 3.8 or newer** installed on your system.

### 🔌 Installation

1. Clone or extract this repository to your local drive.
2. Install the necessary packages. It is highly recommended to use a virtual environment:

#### Windows:
```bash
python -m venv venv
venv\Scripts\activate
pip install streamlit torch nltk numpy pandas scikit-learn
```

#### Linux/macOS:
```bash
python3 -m venv venv
source venv/bin/activate
pip install streamlit torch nltk numpy pandas scikit-learn
```

---

## 🖥️ Running the Application

To launch your offline dashboard, navigate to the project directory in your terminal and run:

```bash
streamlit run app.py
```

The server will automatically start, and a local browser window will open at:
`http://localhost:8501`

---

## ⚠️ Disclaimer
This assistant uses machine learning models trained on open-source medical datasets to estimate possible conditions based on reported symptoms. **This application is NOT a replacement for professional medical advice, diagnosis, or treatment.** Always seek the guidance of your physician or other qualified health provider with any questions you may have regarding a medical condition.
