# 🫀 HeartGuard-AI

### Advanced AI-Powered Heart Disease Risk Assessment System

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.8+-blue?style=for-the-badge&logo=python" alt="Python">
  <img src="https://img.shields.io/badge/Streamlit-1.28+-red?style=for-the-badge&logo=streamlit" alt="Streamlit">
  <img src="https://img.shields.io/badge/Machine Learning-Random Forest-green?style=for-the-badge&logo=scikit-learn" alt="ML">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License">
</p>

---

## 🔬 About HeartGuard-AI

HeartGuard-AI is an advanced artificial intelligence system designed to assess cardiovascular disease risk using machine learning algorithms. Built with a Random Forest classifier and integrated with SHAP (SHapley Additive exPlanations) for model interpretability, it provides comprehensive risk analysis with transparent, understandable results.

> **⚠️ Medical Disclaimer**: This tool is for educational and research purposes only. It is NOT a substitute for professional medical advice, diagnosis, or treatment. Always consult qualified healthcare providers for medical concerns.

---

## ✨ Key Features

| Feature | Description |
|---------|-------------|
| 🧠 **AI Prediction Engine** | Random Forest ML model trained on comprehensive cardiovascular datasets |
| 📊 **Interactive Dashboard** | Real-time visualization of risk factors, probabilities, and confidence metrics |
| 💡 **SHAP Explainability** | Transparent AI decision-making with feature-level impact analysis |
| 🔒 **Privacy-First Architecture** | All processing happens locally - no patient data leaves your system |
| 📈 **Risk Stratification** | Multi-factor scoring system with detailed risk categorization |
| 🎯 **Personalized Recommendations** | Tailored health guidance based on individual risk profiles |

---

## 🏗️ Technical Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    HeartGuard-AI Architecture               │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  ┌──────────────┐    ┌──────────────┐    ┌─────────────┐ │
│  │   User       │───▶│  Streamlit    │───▶│   ML Model   │ │
│  │   Input      │    │   Frontend    │    │  (Random     │ │
│  │   (13 feats) │    │   (UI/UX)     │    │   Forest)    │ │
│  └──────────────┘    └──────────────┘    └─────────────┘ │
│                             │                   │           │
│                             ▼                   ▼           │
│                      ┌──────────────┐    ┌─────────────┐  │
│                      │ Visualization │    │   SHAP      │  │
│                      │   (Charts)    │    │ Explainability│ │
│                      └──────────────┘    └─────────────┘  │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

---

## 📊 Input Features

The model analyzes 13 clinical parameters:

| # | Feature | Description | Range |
|---|---------|-------------|-------|
| 1 | Age | Patient age | 29-77 years |
| 2 | Sex | Gender (1=Male, 0=Female) | 0-1 |
| 3 | CP | Chest pain type | 0-3 |
| 4 | Trestbps | Resting blood pressure | 94-200 mmHg |
| 5 | Chol | Serum cholesterol | 126-564 mg/dl |
| 6 | FBS | Fasting blood sugar >120 mg/dl | 0-1 |
| 7 | RestECG | Resting ECG results | 0-2 |
| 8 | Thalach | Maximum heart rate | 71-202 bpm |
| 9 | Exang | Exercise-induced angina | 0-1 |
| 10 | Oldpeak | ST depression | 0.0-6.2 |
| 11 | Slope | ST segment slope | 0-2 |
| 12 | CA | Major vessels colored by fluoroscopy | 0-3 |
| 13 | Thal | Thalassemia | 1-3 |

---

## 🚀 Installation & Setup

### Prerequisites

- Python 3.8 or higher
- pip package manager

### Quick Start

```bash
# 1. Clone the repository
git clone https://github.com/JitendraNishad91/HeartGuard-AI.git
cd HeartGuard-AI

# 2. Create virtual environment
python -m venv venv

# 3. Activate virtual environment
# On Windows:
venv\Scripts\activate
# On Linux/Mac:
source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Run the application
streamlit run app.py
```

---

## 📦 Dependencies

```
streamlit>=1.28.0
pandas>=2.0.0
numpy>=1.24.0
scikit-learn>=1.3.0
matplotlib>=3.7.0
seaborn>=0.12.0
shap>=0.42.0
streamlit-shap>=0.2.0
joblib>=1.3.0
```

---

## 💻 Usage Guide

### Running the Application

1. Launch the Streamlit app:
   ```bash
   streamlit run app.py
   ```

2. The application will open in your default browser at `http://localhost:8501`

3. Enter patient data in the sidebar:
   - Demographics (age, gender)
   - Cardiovascular symptoms
   - Vital signs & lab results
   - Cardiac test results

4. Click **"Analyze Heart Disease Risk"** to get predictions

### Understanding Results

- **Risk Level**: Low / Moderate / High / Very High
- **Probability**: Percentage chance of heart disease
- **Confidence**: Model's prediction certainty
- **SHAP Analysis**: Feature-by-feature impact explanation

---

## 🎯 Model Performance

| Metric | Score |
|--------|-------|
| Training Accuracy | ~95% |
| Test Accuracy | ~90%+ |
| Out-of-Bag Score | ~88% |

---

## 🔍 SHAP Explainability

HeartGuard-AI uses SHAP (SHapley Additive exPlanations) to provide:

- **Force Plots**: Visual representation of feature contributions
- **Feature Importance**: Ranked list of most influential factors
- **Directional Impact**: Shows which features increase/decrease risk

This ensures healthcare providers can understand and validate AI decisions.

---

## 📁 Project Structure

```
HeartGuard-AI/
├── app.py                      # Main Streamlit application
├── train_and_save_model.py     # Model training script
├── requirements.txt           # Python dependencies
├── README.md                  # Project documentation
│
├── Model Files/
│   ├── heart_disease_model.pkl    # Trained ML model
│   ├── scaler.pkl                 # Feature scaler
│   ├── X_train_scaled_sample.pkl # SHAP background data
│   ├── feature_columns.pkl        # Feature names
│   ├── feature_importance.csv    # Feature rankings
│   └── model_metadata.pkl         # Model information
│
└── .devcontainer/
    └── devcontainer.json      # Dev container config
```

---

## 🛡️ Privacy & Security

- ✅ **No Data Storage**: Patient information is processed in memory only
- ✅ **Local Processing**: All ML inference happens on your local machine
- ✅ **No External APIs**: No data is sent to external servers
- ✅ **HIPAA Awareness**: Designed with healthcare privacy principles

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📝 License

This project is licensed under the **MIT License** - see the LICENSE file for details.

---

## 👨‍💻 Author

**Jitendra Nishad**
- GitHub: [@JitendraNishad91](https://github.com/JitendraNishad91)

---

## 🙏 Acknowledgments

- Heart Disease Dataset contributors
- Streamlit team for the amazing framework
- SHAP authors for model interpretability tools

---

## 📞 Support

For technical support and questions:
- 📧 Email: support@heartguard-ai.com
- 🐛 Issues: GitHub Issues page

---

<div align="center">

**HeartGuard-AI** - *Advancing Cardiovascular Health through Artificial Intelligence*

 Made with ❤️ for better heart health

</div>
