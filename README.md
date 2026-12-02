# CNC Machine Similarity and Predictive Maintenance

## 1. Project Overview

This project focuses on identifying similarities between CNC machines and predicting their operating conditions using data mining techniques.

The system uses Gower Similarity to calculate similarity between machines containing mixed data attributes and the k-Nearest Neighbors (k-NN) algorithm to classify machines into three categories:

- Normal
- Warning
- Critical

## 2. Objectives

- Calculate similarity between CNC machines.
- Handle nominal, binary, ordinal and numeric attributes.
- Identify machines with similar operating characteristics.
- Predict machine conditions using k-NN.
- Support predictive maintenance decisions.

## 3. Technologies Used

- Python
- Google Colab
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 4. Algorithms Used

**Gower Similarity:** Calculates similarity between objects containing different types of attributes.

**k-Nearest Neighbors (k-NN):** Classifies a machine based on the conditions of its nearest neighbouring machines.

## 5. Dataset Description

The dataset contains 150 CNC machine records.

Attributes include:
- Machine Type
- Coolant Type
- Maintenance Required
- Load Percentage
- Temperature
- Vibration
- Pressure
- Operating Hours
- Wear Level
- Machine Condition

The dataset is synthetically generated for academic demonstration.

## 6. Implementation

1. Dataset generation and preprocessing.
2. Identification of mixed attribute types.
3. Gower Similarity calculation.
4. Similarity matrix visualization.
5. k-NN classification.
6. New machine condition prediction.
7. Model performance evaluation.

## 7. Results

- Dataset records: 150
- Training records: 120
- Testing records: 30
- Number of nearest neighbours (k): 5
- Model accuracy: 70%

The model successfully predicts CNC machine conditions using similarity-based classification.

## 8. Conclusion

The project demonstrates how Gower Similarity and k-NN can be used together to analyse mixed-attribute CNC machine data and classify machine conditions.

The system can help identify machines with similar characteristics and demonstrate the concept of predictive maintenance.

## 9. Disclaimer

This project uses synthetic data for academic purposes. It is not validated for actual industrial maintenance or safety decisions.
