# Household Waste Segregation Classification Using K-Nearest Neighbors (KNN)

## Project Overview

This project investigates the use of the **K-Nearest Neighbors (KNN)** algorithm to classify household waste segregation practices into three categories:

- **Consistent** – Households that regularly practice proper waste segregation.
- **Partial** – Households that practice waste segregation inconsistently or only for certain waste types.
- **Inconsistent** – Households that do not regularly practice waste segregation.

## Dataset Description

The dataset contains 100 household observations collected through informal surveys and brief interviews with friends and relatives.

### Data Dictionary

| Variable | Description | Role |
|---|---|---|
| `response_id` | Unique identifier for each response | Metadata |
| `response_date` | Date the response was recorded | Metadata |
| `household_size` | Number of people living in the household | Predictor |
| `separate_waste_bins_available` | Availability of separate waste bins | Predictor |
| `waste_storage_space_available` | Availability of sufficient waste storage space | Predictor |
| `waste_segregation_knowledge_score` | Respondent's waste segregation knowledge score (0–5) | Predictor |
| `perceived_ease_of_waste_segregation` | Perceived ease of practicing waste segregation (1–5) | Predictor |
| `segregation_practice_class` | Household waste segregation classification | Target |


## Algorithms and Models

| Model | Description |
|---|---|
| Scratch KNN | Manually implemented distance calculation, neighbor selection, and voting |
| Scikit-learn KNN | KNN implemented using `sklearn.neighbors.KNeighborsClassifier` |
| Majority-Class Baseline | Predicts the most frequent class |
| Logistic Regression | Baseline classification algorithm for comparison |


## Evaluation Metrics

The following metrics are used to evaluate classification performance:

- **Accuracy:** Proportion of correctly classified observations.
- **Balanced Accuracy:** Average recall across all target classes.
- **Precision:** Proportion of correct predictions among all predictions for a particular class.
- **Recall:** Proportion of actual observations correctly identified.
- **F1-score:** Harmonic mean of precision and recall.
- **Confusion Matrix:** Shows correct and incorrect classifications for each class.

Macro-averaged precision, recall, and F1-score are also considered to assess performance across all three categories.


## Project Structure

```text
household-waste-segregation-knn/
│
├── data/
│   └── knn_sprint1.csv
│
├── notebooks/
│   └── RNTP_sprint1.ipynb
│
├── README.md
└── requirements.txt
```

*The structure above is a suggested organization. Adjust the filenames and folders to match the actual GitHub repository.*

## Installation and Setup

### 1. Clone the Repository

```bash
git clone <repository-url>
cd household-waste-segregation-knn
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook and execute the cells sequentially.

## Requirements

The project uses the following Python packages:

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
jupyter
```

## Limitations

- The dataset contains only 100 household observations.
- Convenience sampling may limit the representativeness of the collected responses.
- Self-reported answers may be affected by recall or response bias.
- The relatively small test set limits the confidence of the final performance estimates.
- The Partial category remains difficult to distinguish from the other classes.
- The model should be treated as an exploratory classification tool rather than a basis for consequential household decisions.

## License

This project is intended for academic and educational purposes.
