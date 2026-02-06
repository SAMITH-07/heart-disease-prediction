# Heart Disease Prediction

A machine learning project that predicts the likelihood of heart disease using patient data and the Naive Bayes algorithm.

## 📊 Project Overview

This project implements a heart disease prediction system that analyzes various medical parameters to determine whether a patient is likely to have heart disease. The model achieves **82.07% accuracy** using the Gaussian Naive Bayes classifier.

## 🎯 Performance Metrics

- **Accuracy**: 82.07%
- **Precision**: 0.827
- **Recall**: 0.835
- **F1 Score**: 0.831

## 📁 Dataset

The project uses the `hearts.csv` dataset containing **918 patient records** with the following features:

### Features
- `Age` - Patient's age
- `Sex` - Gender (M/F)
- `ChestPainType` - Type of chest pain (TA/ATA/NAP/ASY)
- `RestingBP` - Resting blood pressure (mm Hg)
- `Cholesterol` - Serum cholesterol (mm/dl)
- `FastingBS` - Fasting blood sugar (1: >120 mg/dl, 0: ≤120 mg/dl)
- `RestingECG` - Resting electrocardiogram results (Normal/LVH/ST)
- `MaxHR` - Maximum heart rate achieved
- `ExerciseAngina` - Exercise-induced angina (Y/N)
- `Oldpeak` - ST depression induced by exercise
- `ST_Slope` - Slope of the peak exercise ST segment (Up/Flat/Down)

### Target Variable
- `HeartDisease` - Output class (1: Heart disease, 0: Normal)

## 🚀 Getting Started

### Prerequisites

Install the required Python packages:

```bash
pip install pandas numpy scikit-learn
```

### Running the Project

1. Clone this repository:
```bash
git clone https://github.com/SAMITH-07/heart-disease-prediction.git
cd heart-disease-prediction
```

2. Run the prediction model:
```bash
python Model1.py
```

## 📋 Model Pipeline

1. **Data Loading**: Load the hearts.csv dataset
2. **Data Preprocessing**: Apply label encoding to categorical features
3. **Train-Test Split**: 80% training, 20% testing
4. **Model Training**: Gaussian Naive Bayes classifier
5. **Model Evaluation**: Calculate accuracy, precision, recall, and F1 score
6. **Prediction**: Make predictions on new patient data

## 🧪 Sample Prediction

The model includes a sample prediction for a 29-year-old patient:
```python
testPrediction = NB.predict([[29,0,2,100,106,1,2,80,1,1,1]])
# Result: "The Patient Have Heart Disease, please consult the Doctor"
```

## 📈 Confusion Matrix

```
[[70 17]
 [16 81]]
```

- **True Negatives**: 70
- **False Positives**: 17  
- **False Negatives**: 16
- **True Positives**: 81

## 🔧 Technologies Used

- **Python** - Programming language
- **Pandas** - Data manipulation and analysis
- **NumPy** - Numerical computing
- **Scikit-learn** - Machine learning library
- **Gaussian Naive Bayes** - Classification algorithm

## 📝 Model Details

### Data Preprocessing
- Label encoding applied to categorical variables:
  - Sex, ChestPainType, RestingECG, ExerciseAngina, ST_Slope

### Model Architecture
- **Algorithm**: Gaussian Naive Bayes
- **Training samples**: 734
- **Testing samples**: 184
- **Features**: 11 medical parameters

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 👨‍💻 Author

Created by **SAMITH-07**

---

⚠️ **Disclaimer**: This model is for educational purposes only and should not be used for actual medical diagnosis. Always consult with qualified healthcare professionals for medical concerns.
