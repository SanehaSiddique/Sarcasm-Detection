# 🔍 Sarcasm Detection using Machine Learning

## 📊 Project Overview
A machine learning-based sarcasm detection system that classifies text as sarcastic (1) or non-sarcastic (0) using traditional ML algorithms. The project demonstrates that well-engineered feature extraction with traditional ML can achieve competitive results comparable to deep learning approaches.

## 🎯 Key Achievement
**87.3% Accuracy** on test data, surpassing the typical 85% benchmark for sarcasm detection using traditional machine learning methods.

## 📈 Performance Summary

### **Voting Classifier Results**
- **Validation Accuracy:** 87.4%
- **Test Accuracy:** 85.4%

### **SVC with Word+Char Features Results**
- **Validation Accuracy:** 88.8%
- **Test Accuracy:** 87.3% ✅ **Best Result**

## 🏗️ Model Architecture

### **Pipeline 1: Voting Classifier**
```
Ensemble of:
├── Logistic Regression with TF-IDF
├── Support Vector Classifier with TF-IDF
└── Random Forest Classifier with TF-IDF
```

### **Pipeline 2: Enhanced Feature Engineering**
```
FeatureUnion:
├── Word-level Features:
│   └── TfidfVectorizer → SVC
└── Character-level Features:
    └── TfidfVectorizer
```

## 📊 Detailed Results

### **Voting Classifier Performance**
```
=== Testing Results ===
Accuracy: 85.4%
Class 0 (Non-sarcastic):
  Precision: 0.866, Recall: 0.854, F1: 0.860
Class 1 (Sarcastic):
  Precision: 0.841, Recall: 0.855, F1: 0.848
```

### **Enhanced SVC Performance** ⭐ **Best Model**
```
=== Testing Results ===
Accuracy: 87.3%
Class 0 (Non-sarcastic):
  Precision: 0.885, Recall: 0.871, F1: 0.878
Class 1 (Sarcastic):
  Precision: 0.860, Recall: 0.875, F1: 0.868
```

## 🔍 Key Insights

### **1. Feature Engineering Matters**
- **Word-level TF-IDF alone**: Good but limited
- **Word + Character-level TF-IDF**: Significant improvement
- **Character n-grams** capture sarcastic patterns like exaggeration, repetition, and unusual spellings

### **2. Model Selection**
- **Voting Classifier**: Ensemble didn't outperform single best model
- **SVC**: Best performance with combined features
- **Simple > Complex**: Single well-tuned model beat ensemble

### **3. Why This Works Better**
Sarcasm often involves:
- **Exaggeration** (character n-grams capture this)
- **Unusual word combinations** (TF-IDF captures context)
- **Stylistic patterns** (character-level features help)

## 📈 Comparative Analysis

| Model | Features | Validation Accuracy | Test Accuracy |
|-------|----------|-------------------|---------------|
| Voting Classifier | Word TF-IDF | 87.4% | 85.4% |
| **SVC** | **Word + Char TF-IDF** | **88.8%** | **87.3%** |
| Typical ML Baseline | Various | ~85.0% | ~85.0% |

**Improvement**: **+2.3%** over typical ML baselines

## 🎯 Why 87.3% is Significant

1. **Beats ML Benchmarks**: Typical ML sarcasm detection achieves ~85%
2. **Competitive with DL**: Some DL models only achieve 88-90% with much more complexity
3. **Computationally Efficient**: Much faster training/inference than neural networks
4. **Interpretable**: Feature importance can be analyzed (unlike black-box DL)

## 📚 Dataset Information
- **Source**: Kaggle sarcasm detection dataset
- **Classes**: 0 (Non-sarcastic), 1 (Sarcastic)
- **Preprocessing**: Standard NLP preprocessing applied
- **Train/Val/Test Split**: Properly separated to avoid data leakage

## 📝 Conclusion
This project successfully demonstrates that with careful feature engineering, traditional machine learning algorithms can achieve **87.3% accuracy** in sarcasm detection, **surpassing the typical 85% benchmark** and approaching the performance of more complex deep learning models while maintaining computational efficiency and interpretability.

---

**🏆 Achievement**: **87.3% test accuracy** - exceeding typical ML benchmarks for sarcasm detection by **2.3%** through intelligent feature engineering combining word and character-level TF-IDF features with a Support Vector Classifier.