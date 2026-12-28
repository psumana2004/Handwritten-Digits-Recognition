# Handwritten Digits Recognition

## Project Overview

Handwritten Digits Recognition is a machine learning and deep learning project that identifies handwritten numerical digits (0–9) using image classification techniques.

The project uses the **MNIST dataset**, a standard benchmark dataset containing 70,000 grayscale images of handwritten digits. Multiple machine learning and neural network models are developed and evaluated to identify the best-performing classifier.

A Convolutional Neural Network (CNN) is selected as the final model based on its validation and test performance. The project also demonstrates prediction using an externally uploaded handwritten digit image.

## Project Objectives

- Perform exploratory data analysis on the MNIST dataset.
- Understand image characteristics and digit distribution.
- Apply image preprocessing and normalization techniques.
- Develop multiple machine learning and deep learning models.
- Compare model performance using appropriate evaluation metrics.
- Select the best-performing classification model.
- Predict handwritten digits from user-uploaded images.

## Dataset Description

**Dataset:** MNIST Handwritten Digit Database

The dataset consists of:

| Dataset | Number of Images |
|---|---:|
| Training | 60,000 |
| Testing | 10,000 |
| **Total** | **70,000** |

Dataset characteristics:

- Image dimensions: 28 × 28 pixels
- Image format: Grayscale
- Pixel intensity range: 0–255
- Number of classes: 10 (digits 0–9)

The dataset was loaded using TensorFlow Keras:

```python
from tensorflow.keras.datasets import mnist

(x_train, y_train), (x_test, y_test) = mnist.load_data()
```

## Technologies Used

- Python
- Google Colab
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- Pillow (PIL)

## Project Workflow

1. **Data Acquisition:** Loaded the MNIST dataset using TensorFlow Keras.
2. **Data Inspection:** Examined dataset dimensions, data types, pixel ranges and class distributions.
3. **Exploratory Data Analysis:** Visualized digit samples, class distributions, pixel intensities and handwriting variations.
4. **Data Preprocessing:** Applied stratified train-validation splitting, pixel normalization, flattening and image reshaping.
5. **Model Development:** Implemented six classification approaches.
6. **Model Evaluation:** Compared models using accuracy, precision, recall, F1-score, confusion matrices and classification reports.
7. **Final Model Selection:** Selected CNN based on validation performance.
8. **Image Prediction:** Tested the final model using an externally uploaded handwritten digit image.

## Machine Learning Models

The following models were implemented:

1. Dummy Classifier
2. Linear Support Vector Machine (SVM)
3. Random Forest Classifier
4. K-Nearest Neighbors (KNN) with PCA
5. Artificial Neural Network (ANN)
6. Convolutional Neural Network (CNN)

## Model Comparison Results

The following table presents the validation accuracy of the evaluated models.

| Model | Validation Accuracy |
|---|---:|
| Dummy Classifier | 11.23% |
| Linear SVM | 91.49% |
| Random Forest | 96.65% |
| KNN with PCA | 97.73% |
| Artificial Neural Network | 98.05% |
| **Convolutional Neural Network (CNN)** | **98.94%** |

### Final CNN Performance

The selected CNN architecture was retrained using the complete original training dataset.

| Evaluation Metric | Test Score |
|---|---:|
| Accuracy | 99.06% |
| Macro Precision | 99.05% |
| Macro Recall | 99.05% |
| Macro F1-score | 99.05% |
| Weighted F1-score | 99.06% |

The final CNN achieved **99.06% accuracy** on the independent test dataset containing 10,000 images.

## External Image Prediction

The final CNN was also tested using an externally uploaded handwritten digit image.

The image was converted to grayscale, resized to 28 × 28 pixels, normalized and prepared for CNN prediction.

**Observed prediction:**
- Predicted digit: 3
- Prediction confidence: 100.0%

This demonstrates the model's ability to process an external image and generate a digit classification.

*Note: Prediction confidence represents the model's estimated probability and does not guarantee correctness.*

## How to Run the Project

The complete implementation is provided in a single Jupyter Notebook.

### Option 1: Google Colab (Recommended)

1. Open [Google Colab](https://colab.research.google.com/).
2. Download or clone this repository.
3. Open `Handwritten_Digits_Recognition.ipynb`.
4. Execute the notebook cells sequentially.
5. The MNIST dataset will be loaded through TensorFlow Keras.
6. Follow the notebook instructions to train, evaluate and test the models.
7. Upload a handwritten digit image in the external prediction section.

### Option 2: Jupyter Notebook

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/Handwritten-Digits-Recognition.git
```

2. Navigate to the project directory:

```bash
cd Handwritten-Digits-Recognition
```

3. Install the required libraries:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn tensorflow pillow jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `Handwritten_Digits_Recognition.ipynb` and execute the cells sequentially.

## Project Structure

```text
Handwritten-Digits-Recognition/
│
├── Handwritten_Digits_Recognition.ipynb
├── README.md
├── .gitignore
└── LICENSE (optional)
```

## Challenges Faced

- Understanding and loading the provided MNIST dataset.
- Handling image preprocessing and pixel normalization.
- Managing variations in handwritten digit shapes and writing styles.
- Comparing traditional machine learning algorithms with neural networks.
- Identifying misclassified images through confusion matrix analysis.
- Preparing external images to match MNIST input requirements.

## Future Improvements

- Extend recognition to multiple handwritten digits in a single image.
- Improve image preprocessing through automatic cropping and centering.
- Experiment with additional CNN architectures and hyperparameter configurations.
- Test the model on more diverse real-world handwriting datasets.
- Develop a user-friendly web application for handwritten digit recognition.

## Conclusion

This project demonstrates the application of machine learning and deep learning techniques to handwritten digit classification.

Among the six evaluated models, the Convolutional Neural Network achieved the best validation accuracy of 98.94% and a final test accuracy of 99.06%.

The project successfully combines exploratory data analysis, image preprocessing, model comparison and external image prediction to build an effective handwritten digit recognition system.

## Author

**Bhumika P.**


