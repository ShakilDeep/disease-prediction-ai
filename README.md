# 🏥 MediAI - Intelligent Disease Prediction System

[![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=Streamlit&logoColor=white)](https://streamlit.io/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-FF6F00?style=for-the-badge&logo=tensorflow&logoColor=white)](https://www.tensorflow.org/)
[![Scikit-Learn](https://img.shields.io/badge/scikit--learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)](https://scikit-learn.org/)
[![Python](https://img.shields.io/badge/Python-3.9%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green.svg?style=for-the-badge)](LICENSE)

**MediAI** is a comprehensive, AI-powered medical diagnostic application designed to assist healthcare professionals and individuals in early disease detection. Built with a robust tech stack including **Streamlit**, **TensorFlow**, and **Scikit-learn**, it provides real-time analysis for multiple conditions using state-of-the-art machine learning models.

---

## 🌟 Key Features

### 🧠 Advanced AI Modules
The system features four specialized diagnostic modules trained on verified medical datasets:

| Module | Type | Model Architecture | Functionality |
|--------|------|-------------------|---------------|
| **🫁 Lung Disease** | Image Analysis | Custom CNN (Convolutional Neural Network) | Detects **Pneumonia**, **Tuberculosis**, or **Normal** conditions from Chest X-rays. |
| **🩺 Diabetes** | Clinical Data | Random Forest Classifier | Predicts **Type 2 Diabetes** risk based on 8 clinical parameters (Glucose, BMI, Insulin, etc.). |
| **🫘 Kidney Disease** | Clinical Data | Random Forest Classifier | Assesses **Chronic Kidney Disease (CKD)** risk analyzing 24 physiological markers. |
| **🎗️ Breast Cancer** | Image Analysis | VGG16 Transfer Learning | Performs **BI-RADS** assessment and malignancy detection from Mammograms with attention mapping. |

### 🚀 Platform Capabilities
*   **Real-Time Inference**: Instant predictions with high-performance model loading.
*   **Secure Authentication**: Built-in User Registration & Login system with Bcrypt hashing.
*   **Professional Reporting**: Generates downloadable, hospital-grade **PDF Medical Reports** for every analysis.
*   **Interactive Visualizations**: 
    *   Confidence Gauge Charts
    *   Radar Charts for Risk Profiles
    *   Feature Importance Graphs
    *   AI Attention Maps (Grad-CAM visualization)
*   **Data Persistence**: Integrated database support (MongoDB/SQL) to save and track patient history.
*   **Responsive Design**: Modern, mobile-friendly UI with custom CSS styling.

---

## 🛠️ Technology Stack

### **Frontend & UI**
*   **Streamlit**: Core framework for the web interface.
*   **Plotly**: Interactive graphing library for data visualization.
*   **FPDF**: PDF generation engine for medical reports.
*   **CSS3**: Custom styling for a professional, clean aesthetic.

### **Machine Learning & AI**
*   **TensorFlow / Keras**: Deep Learning framework for Image Processing (Lung & Breast models).
*   **Scikit-learn**: Classical ML algorithms for structured data (Diabetes & Kidney models).
*   **NumPy & Pandas**: High-performance data manipulation and analysis.
*   **Pillow (PIL)**: Image processing and manipulation.
*   **Joblib**: Efficient model serialization and loading.

### **Backend & Database**
*   **SQLAlchemy**: ORM for relational databases (SQLite, PostgreSQL, MySQL).
*   **PyMongo**: Driver for MongoDB integration.
*   **Bcrypt**: Industry-standard password hashing for security.
*   **Python-Dotenv**: Environment variable management.

---

## 📂 Project Structure

```
disease-prediction-ai/
├── 🏠 Home.py                 # Main application entry point
├── 📄 requirements.txt        # Project dependencies
├── 🐳 Dockerfile              # Containerization config
├── 📂 pages/                  # Streamlit multi-page routing
│   ├── 1_🫁_Lung_Disease.py
│   ├── 2_🩺_Diabetes.py
│   ├── 3_🫘_Kidney_Disease.py
│   ├── 4_🎗️_Breast_Cancer.py
│   ├── 5_📊_Prediction_History.py
│   ├── _Login.py
│   └── _Register.py
├── 📂 saved_models/           # Pre-trained AI models
│   ├── lung_disease_model.h5
│   ├── breast_cancer_image_model.h5
│   ├── diabetes_model.joblib
│   └── kidney_model.joblib
└── 📂 src/                    # Source code & utilities
    ├── 🔐 auth.py             # Authentication logic
    ├── 💾 database.py         # Database connection manager
    └── 🛠️ utils.py            # Helper functions
```

---

## ⚙️ Installation & Setup

### Prerequisites
*   Python 3.9 or higher
*   pip (Python Package Installer)

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/disease-prediction-ai.git
cd disease-prediction-ai
```

### 2. Create a Virtual Environment
```bash
# Windows
python -m venv venv
.\venv\Scripts\activate

# Linux/Mac
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure Environment
Create a `.env` file in the root directory:
```env
# Database Configuration (Choose one)
# For SQLite (Default/Easiest):
DATABASE_URL=sqlite:///./medical_ai.db

# For MongoDB:
# DATABASE_URL=mongodb://localhost:27017/medical_ai
```

### 5. Run the Application
```bash
streamlit run Home.py
```
The app will open in your browser at `http://localhost:8501`.

---

## 🛡️ Medical Disclaimer

**IMPORTANT**: This AI system is designed for **educational and research purposes only**. 

*   It is **NOT** a substitute for professional medical advice, diagnosis, or treatment.
*   Always seek the advice of your physician or other qualified health provider with any questions you may have regarding a medical condition.
*   The predictions provided by this system should be verified by clinical professionals.

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1.  Fork the project
2.  Create your feature branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

---

<div align="center">
  <sub>Built with ❤️ using Python & Streamlit</sub>
</div>
