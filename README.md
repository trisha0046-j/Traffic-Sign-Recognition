# Traffic Sign Recognition using CNN

## Project Overview

This project focuses on building a **Traffic Sign Recognition system** using Convolutional Neural Networks (CNNs) and TensorFlow/Keras.

The model classifies traffic sign images into **43 different categories**. It uses image preprocessing, CNN-based feature extraction, and deep learning techniques to recognize traffic signs accurately.

The model achieved **98.16% accuracy on the test dataset**.

## Objectives

- Build a CNN model for traffic sign classification.
- Perform exploratory data analysis (EDA).
- Preprocess and normalize traffic sign images.
- Train and validate a deep learning model.
- Evaluate model performance using classification metrics.
- Analyze incorrectly classified images.

## Dataset Information

- Training images: 39,209
- Testing images: 12,630
- Number of classes: 43
- Image format: RGB
- Input image size: 32 × 32 pixels

The dataset contains traffic sign images belonging to 43 different classes.

*Note: The original dataset and large processed data files are not included in this repository.*

## Technologies Used

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow

1. Project setup and dataset loading
2. Exploratory Data Analysis (EDA)
3. Dataset quality and class distribution analysis
4. Image visualization and metadata investigation
5. Image preprocessing and ROI cropping
6. Image resizing to 32 × 32 pixels
7. Pixel normalization
8. Stratified train-validation split
9. CNN model development
10. Model training and optimization
11. Model evaluation on test data
12. Confusion matrix and classification report
13. Error analysis and sample predictions
14. Saving and testing the final trained model

## CNN Model Architecture

The model uses three convolutional blocks followed by fully connected layers.

| Layer | Configuration |
|---|---|
| Input | 32 × 32 × 3 |
| Conv2D | 32 filters, ReLU |
| Batch Normalization | Applied |
| Max Pooling | Applied |
| Dropout | 0.20 |
| Conv2D | 64 filters, ReLU |
| Batch Normalization | Applied |
| Max Pooling | Applied |
| Dropout | 0.25 |
| Conv2D | 128 filters, ReLU |
| Batch Normalization | Applied |
| Max Pooling | Applied |
| Dropout | 0.30 |
| Flatten | Feature conversion |
| Dense | 256 neurons, ReLU |
| Dropout | 0.50 |
| Output | 43 neurons, Softmax |

**Total Parameters:** 629,739

**Optimizer:** Adam

**Loss Function:** Sparse Categorical Crossentropy

**Evaluation Metric:** Accuracy

## Model Performance

The final CNN model achieved the following results:

| Metric | Result |
|---|---:|
| Training Accuracy | 99.45% |
| Validation Accuracy | 99.82% |
| Test Accuracy | 98.16% |
| Test Loss | 0.0834 |
| Test Images | 12,630 |
| Misclassified Images | 232 |

### Classification Report Summary

| Metric | Macro Average | Weighted Average |
|---|---:|---:|
| Precision | 97.80% | 98.24% |
| Recall | 96.90% | 98.16% |
| F1-Score | 97.18% | 98.14% |

## Error Analysis

The model's predictions were analyzed using a confusion matrix and incorrectly classified samples.

Some classification errors were associated with:

- Low lighting and blurred images.
- Similar-looking traffic sign shapes.
- Small image dimensions after resizing.
- Difficulty distinguishing certain traffic sign classes.

This analysis helped identify areas where model performance could be improved.

## Project Structure

```text
Traffic-Sign-Recognition/
│
├── Notebooks/
│   └── Traffic_Sign_Recognition.ipynb
│
├── Models/
│   └── final_traffic_sign_cnn.keras
│
├── Dataset/
│   └── (Dataset files not included)
│
├── README.md
└── .gitignore
```

*Folder and notebook names may differ depending on the uploaded files.*

## How to Run the Project

1. Clone this repository:

```bash
git clone https://github.com/YOUR-USERNAME/Traffic-Sign-Recognition.git
```

2. Install the required libraries:

```bash
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn jupyter
```

3. Download and place the dataset in the appropriate project directory.

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the project notebook and execute the cells.

## Future Improvements

- Experiment with deeper CNN architectures.
- Improve recognition of visually similar traffic signs.
- Apply data augmentation to improve generalization.
- Explore transfer learning techniques.
- Develop a real-time traffic sign recognition application.

## Conclusion

This project demonstrates the application of deep learning and CNNs for traffic sign classification. The final model achieved **98.16% test accuracy across 43 classes**, demonstrating strong classification performance on unseen test images.

The project provided practical experience in image preprocessing, exploratory data analysis, CNN architecture development, model optimization, performance evaluation, and error analysis.

---

**Developed as part of AI and Machine Learning project work.**
