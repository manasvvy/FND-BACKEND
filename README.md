
The architecture separates data preparation, modeling, and inference to ensure modularity and reproducibility. Deployment considerations were incorporated early in the design.

---

## Data Processing Pipeline

The preprocessing pipeline was designed to be modular and reproducible:

- Text cleaning and normalization  
- Tokenization and lemmatization  
- TF-IDF vectorization  
- Sentiment-based feature augmentation  
- Class imbalance handling using SMOTE  

Each stage was evaluated independently to understand its contribution to model performance and error behavior.

---

## Models Implemented

The following models were trained and evaluated using consistent metrics:

- Naive Bayes  
- Support Vector Machine (SVM)  
- Logistic Regression  
- K-Nearest Neighbors (KNN)  
- Feedforward Neural Network  
- LSTM (Long Short-Term Memory)  

Model selection was based on:
- accuracy,
- qualitative error patterns,
- ability to capture contextual dependencies in text.

---

## Results

- The LSTM model achieved **89.89% accuracy**, outperforming traditional machine learning baselines.
- Sequence-based modeling reduced misclassification caused by isolated keyword patterns.
- Traditional models remained competitive in speed and interpretability, highlighting practical trade-offs between performance and complexity.

---

## Deployment

The selected model was deployed using a **Flask-based backend** that:

- accepts raw news text as input,
- performs real-time preprocessing,
- returns predictions with confidence scores.

The deployment layer was designed to mirror production inference flows rather than a research-only setup.

---

## Key Learnings

- Contextual sequence modeling significantly improves performance for language-based classification tasks.
- End-to-end pipelines matter as much as model choice.
- Deployment constraints should influence model selection early, not as an afterthought.

---

## Tech Stack

- **Language:** Python  
- **ML / DL:** TensorFlow, Keras, Scikit-learn  
- **NLP:** NLTK  
- **Data:** Pandas, NumPy  
- **Backend:** Flask  

---

## Project Status

Completed

---

## Final Note

This project prioritizes system design, evaluation rigor, and deployment realism over model novelty, reflecting how machine learning systems are built and assessed in real-world environments.
