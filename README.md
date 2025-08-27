# 🌸 Iris Classification Project

## 📌 Project Overview

This project builds a **machine learning model** to classify iris
flowers into three species:\
- *Iris Setosa*\
- *Iris Versicolour*\
- *Iris Virginica*

The classification is based on four flower features:\
- Sepal Length\
- Sepal Width\
- Petal Length\
- Petal Width

This dataset is one of the most famous beginner datasets in machine
learning and is widely used for classification tasks.

------------------------------------------------------------------------

## 🎯 Objectives

-   Perform **data exploration and visualization**.\
-   Apply **machine learning algorithms** (Logistic Regression, SVM,
    KNN, Decision Trees, Random Forest).\
-   Compare model performances using **accuracy and classification
    metrics**.\
-   Achieve a reliable model through **hyperparameter tuning** and
    **cross-validation**.

------------------------------------------------------------------------

## 🗂 Dataset

The dataset contains 150 samples with 5 columns:

  Column          Description
  --------------- ---------------------------------------------
  SepalLengthCm   Sepal length in cm
  SepalWidthCm    Sepal width in cm
  PetalLengthCm   Petal length in cm
  PetalWidthCm    Petal width in cm
  Species         Iris species (Setosa/Versicolour/Virginica)

------------------------------------------------------------------------

## 📊 Exploratory Data Analysis

-   Pair plots to visualize feature separability.\
-   Correlation heatmap to check relationships.\
-   Histograms & boxplots for feature distribution.

------------------------------------------------------------------------

## ⚙️ Model Training

The following models were trained and compared:\
- Logistic Regression\
- K-Nearest Neighbors (KNN)\
- Support Vector Machine (SVM)\
- Decision Tree\
- Random Forest

------------------------------------------------------------------------

## 📈 Results

  Model                 Accuracy
  --------------------- ----------
  Logistic Regression   \~95%
  KNN                   \~94%
  Decision Tree         \~95%
  Random Forest         \~96%
  SVM                   \~97%

------------------------------------------------------------------------

## 🚀 How to Run

1.  Open the notebook in **Google Colab** or Jupyter.\

2.  Install required libraries:

    ``` bash
    pip install pandas numpy matplotlib seaborn scikit-learn
    ```

3.  Load the dataset (`Iris.csv`) and run all cells.

------------------------------------------------------------------------

## 📝 Conclusion

-   SVM performed the best with \~97% accuracy.\
-   Petal dimensions are the most important features for
    classification.\
-   The project demonstrates the complete ML pipeline: **EDA →
    Preprocessing → Training → Evaluation → Tuning**.

------------------------------------------------------------------------

## 📌 Author

Developed as a **beginner-friendly machine learning project**.
