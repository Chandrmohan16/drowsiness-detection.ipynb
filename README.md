# 💤 Drowsiness Detection Using EEG Signals

## 📌 Introduction
Driver drowsiness is a major cause of road accidents worldwide. This project aims to **detect drowsiness in real-time using EEG (Electroencephalogram) signals** combined with **Machine Learning (ML) and Deep Learning (DL) models**.  
By monitoring brainwave activity, the system can alert drivers before they fall asleep, improving road safety.

---

## 🎯 Objectives
- Collect and preprocess EEG data for drowsiness detection.
- Extract meaningful features (Hjorth parameters, Power Spectral Density, Entropy).
- Implement traditional ML models (SVM, Random Forest).
- Develop a hybrid deep learning model (Conv1D + LSTM) for improved accuracy.
- Compare model performances and analyze results.

---

## 📂 Project Structure
drowsiness-detection/
│── data/ # EEG dataset (or link to source)
│── preprocessing/ # Signal filtering & artifact removal
│── features/ # Feature extraction scripts
│── models/ # ML and DL models
│── results/ # Visualizations & evaluation metrics
│── notebooks/ # Colab/Jupyter notebooks
│── README.md # Project documentation


---

## ⚙️ Methodology
1. **Data Collection**  
   - EEG signals collected from open-source datasets.  
   - Preprocessed to remove noise and artifacts.

2. **Preprocessing**  
   - Bandpass filtering (0.5–45 Hz).  
   - Normalization and segmentation of signals.  

3. **Feature Extraction**  
   - Hjorth parameters (Activity, Mobility, Complexity).  
   - Power Spectral Density (PSD).  
   - Shannon Entropy & other time-frequency features.  

4. **Model Training**  
   - **Machine Learning:** SVM, Random Forest, Logistic Regression.  
   - **Deep Learning:** Conv1D + LSTM for temporal feature learning.  

5. **Evaluation Metrics**  
   - Accuracy, Precision, Recall, F1-Score.  
   - Confusion Matrix and ROC Curve.

---

## 🚀 Technologies Used
- **Python**  
- **Libraries:** NumPy, Pandas, Matplotlib, Scikit-learn, TensorFlow/Keras, MNE  
- **Platform:** Google Colab / Jupyter Notebook  

---

## 📊 Results
- SVM achieved ~85% accuracy.  
- Conv1D + LSTM deep learning model achieved **92% accuracy** in detecting drowsiness.  
- Real-time implementation is feasible with optimized models.

---

## 🖥️ How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/drowsiness-detection.git
   cd drowsiness-detection
