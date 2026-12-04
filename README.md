# EEG-Based Epileptic Spike Classification Using Machine Learning

## Project Overview

This project explores the application of machine learning techniques for identifying and classifying epileptic spikes from EEG (Electroencephalogram) signals.

The study focuses on developing and evaluating three classification approaches:

- **Artificial Neural Network (ANN)**
- **Random Forest (RF)**
- **Support Vector Classifier (SVC)**

The objective is to investigate how different machine learning algorithms can learn patterns from EEG signal characteristics and distinguish between the two target classes.

## Dataset Acknowledgement

The EEG dataset used in this project was **provided by my project supervisor/professor for academic and research purposes**.

I would like to acknowledge and express my gratitude for providing the dataset and the opportunity to explore machine learning applications in EEG signal analysis.

## Methodology

The project follows a structured signal-processing and machine-learning pipeline:

1. **EEG Signal Acquisition:** Loading and examining the provided EEG recording.
2. **Signal Preprocessing:** Applying band-pass filtering and notch filtering to reduce unwanted noise and frequency interference.
3. **Spike Detection:** Identifying candidate epileptic spikes using signal-based thresholding techniques.
4. **Feature Extraction:** Extracting statistical, temporal, and frequency-domain features from segmented EEG windows.
5. **Model Development:** Training three different classification models.
6. **Model Evaluation:** Assessing model performance using classification metrics and visualizations.

## Machine Learning Models

| Model | Approach |
|---|---|
| ANN | Neural network with multiple hidden layers, batch normalization, dropout and regularization |
| Random Forest | Ensemble-based classification with hyperparameter tuning |
| SVC | Support Vector Classification with kernel-based learning and hyperparameter optimization |

## Model Evaluation

The models are evaluated using:

- Accuracy
- Precision
- Recall (Sensitivity)
- F1-score
- ROC-AUC
- Confusion Matrix
- Precision-Recall AUC (ANN pipeline)

The evaluation focuses on understanding the classification performance of each model rather than relying solely on accuracy.

## Repository Structure

```text
EEG-Epileptic-Spike-Classification/
│
├── ANN MODEL.ipynb
├── RANDOM FOREST MODE.ipynb
├── SVC MODEL.ipynb
├── 5xlsx_svc_predictions.csv
└── README.md
```

## Tools and Technologies

- Python
- NumPy
- Pandas
- SciPy
- Matplotlib
- Scikit-learn
- TensorFlow / Keras
- Jupyter Notebook

## Key Learning Outcomes

- Understanding EEG signal preprocessing and filtering techniques.
- Applying statistical and frequency-domain feature extraction to biomedical signals.
- Implementing ANN, Random Forest, and SVC classification pipelines.
- Understanding model evaluation through sensitivity, specificity, precision, recall, and ROC-AUC.
- Exploring the intersection of biotechnology, biomedical signal processing, and machine learning.

## Acknowledgements

I sincerely thank my professor/project supervisor for providing the EEG dataset and guiding this academic exploration.

This project has been a valuable learning experience in applying computational and machine learning techniques to biomedical signal analysis.

---

**Disclaimer:** This project is intended for academic and educational purposes. The classification outputs are experimental and should not be interpreted as clinical diagnoses or validated medical predictions.
