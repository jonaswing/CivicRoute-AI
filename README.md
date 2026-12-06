# CivicRoute AI

Course assessment for Development for Artificial Intelligence.

## The project

A council receives requests about potholes, waterleaks, broken street lights, and illegal dumping. The notebook in this repo trains a small neural network which predicts the most likely category, so that the municipal employee can route the cases to the correct departments faster. Even though the model makes predictions, the municipal employee is still responsible and needed for the final decision.

## Dataset

The csv file  "data/civic_requests_prepared.csv" contains 600 structured requests and 13 features (600 rows and 13 columns). The target is "category_label". It has 150 rows in each of the four categories, which are: "pothole", "water_leak", "broken_streetlight" and "illegal_dumping".

## Tools

Jupyter, Python, NumPy, Pandas, scikit-learn, and TensorFlow/Keras.

## How to use

1. Open the notebook "civicroute_structured_tensorflow_starter.ipynb".
2. Choose the project's virtual environment as the kernel.
3. Run the cells in the notebook from top to bottom.

It reads the csv file in the data folder "data/civic_requests_prepared.csv". Charts from training and test results are saved in the outputs folder (confusion_matrix.png and training_curves.png). 

## Results

The model reached about 74% accuracy on the test set. Illegal dumping and water leaks were predicted correctly most reliably. Potholes were often mixed up with broken streetlights or water leaks. The model predicted two water leaks as broken streetlights. The training and validation curves are saved in outputs/training_curves.png.

## Next steps

The predictions from the model should be used as suggestions. The employee should still assess unsure cases, especially for potholes and water leaks.

## Requirements
Python 3.11 with pandas, numpy, matplotlib, scikit-learn and tensorflow installed.
