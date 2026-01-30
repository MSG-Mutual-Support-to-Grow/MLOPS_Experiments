# ML-Ops Exercise 3: Iris Classification Model

A simple machine learning application that trains a Logistic Regression model on the Iris dataset and evaluates its accuracy. This project demonstrates containerization of a ML model using Docker.

## Overview

This project implements a basic machine learning pipeline that:
- Loads the Iris dataset from scikit-learn
- Splits data into training (80%) and testing (20%) sets
- Trains a Logistic Regression classifier
- Evaluates and prints the model accuracy

## Project Structure

```
.
├── Dockerfile          # Docker container configuration
├── ml.py              # Main ML training script
├── requirements.txt   # Python dependencies
└── README.md          # This file
```

## Dependencies

- **scikit-learn**: Machine learning library for model training and evaluation

## Installation

### Option 1: Run with Python directly

1. Clone or download this project:
```bash
cd d:\projects\personal_work\mlops\ex3
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the script:
```bash
python ml.py
```

### Option 2: Run with Docker

1. Build the Docker image:
```bash
docker build -t tutorial_ml_run .
```

2. Run the container:
```bash
docker run tutorial_ml_run
```

## Usage

### Local Execution
```bash
# Install requirements
pip install scikit-learn

# Run the model
python ml.py
```

### Docker Execution
```bash
# Build the image
docker build -t tutorial_ml_run .

# Run the container
docker run tutorial_ml_run
```

## Expected Output

```
Model Accuracy: 1.0
```

The model should achieve 100% accuracy on the test set when using the Iris dataset with these parameters.

## Model Details

- **Dataset**: Iris (150 samples, 4 features, 3 classes)
- **Model**: Logistic Regression
- **Test Size**: 20% (30 samples)
- **Random State**: 42 (for reproducibility)
- **Max Iterations**: 200

## How It Works

1. **Data Loading**: The Iris dataset is loaded with features (X) and target labels (y)
2. **Train-Test Split**: Data is split into 80% training and 20% testing data
3. **Model Training**: Logistic Regression model is fitted on training data
4. **Prediction**: Model predicts classes for test data
5. **Evaluation**: Accuracy is calculated and printed

## File Descriptions

- **ml.py**: Contains the complete ML pipeline
- **Dockerfile**: Defines the container with Python 3.10, installs dependencies, and runs ml.py
- **requirements.txt**: Lists Python package dependencies

## Notes

- The random_state=42 ensures reproducible results across different runs
- The Iris dataset is built into scikit-learn and requires no external data files
- This is a educational example demonstrating MLOps containerization practices
