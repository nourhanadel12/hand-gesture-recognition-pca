# Hand Gesture Recognition Using PCA

An end-to-end hand gesture recognition system built using classical computer vision and machine learning techniques.

The project combines image preprocessing, hand segmentation, HOG feature extraction, PCA dimensionality reduction, and classification using SVM, Random Forest, and KNN. The best-performing model is deployed through an interactive Gradio web application.

---

## 📊 Dataset

The project uses the **LeapGestRecog dataset (GTI-UPM / Kaggle)**:

- 20,000 grayscale images
- 10 hand gesture classes
- Multiple subjects
- Image resolution: 240 × 640

---

## 🔄 Pipeline

```text
Preprocessing
     ↓
Hand Segmentation
     ↓
HOG Feature Extraction
     ↓
StandardScaler + PCA
     ↓
SVM / Random Forest / KNN
     ↓
Gesture Prediction
```

## Key Techniques

- **Preprocessing:** Resize, NLM denoising, CLAHE, Gaussian smoothing
- **Segmentation:** Otsu thresholding + morphological operations
- **Feature Extraction:** HOG
- **Dimensionality Reduction:** PCA retaining 95% variance
- **Classification:** SVM, Random Forest, KNN
- **Deployment:** Gradio

---

## 📈 Results

| Model | Test Accuracy | 5-Fold CV Mean |
| :--- | :--- | :--- |
| **SVM (RBF)** | ~95% | ~94% |
| **Random Forest** | ~91% | ~90% |
| **KNN (k=5)** | ~88% | ~87% |

*SVM achieved the best overall performance and was selected for deployment.*

---

## 🌐 Gradio Application

The deployed application allows users to upload a hand gesture image and receive:

- Predicted gesture label
- Segmented hand visualization
- Model information and performance

---

## 🛠️ Technologies

`Python` · `OpenCV` · `NumPy` · `Scikit-learn` · `HOG` · `PCA` · `SVM` · `Random Forest` · `KNN` · `Gradio`

---

## 📁 Project Files

| File | Description |
| :--- | :--- |
| `hand_gesture_recognition_pca.ipynb` | Complete implementation and experiments |
| `Hand_Gesture_Recognition_Using_PCA.pdf` | Project report |
| `README.md` | Project documentation |
