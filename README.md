# Network Intrusion Detection Using Machine Learning

A machine learning project focused on detecting malicious network traffic using the **UNSW-NB15 dataset**. The objective is to distinguish normal network activity from attacks and compare the performance of different classification models.

## Project Overview

Network intrusion detection is an important part of cybersecurity. In this project, I explored machine learning techniques to identify suspicious patterns in network traffic and evaluate how effectively different models detect attacks.

## Dataset

**UNSW-NB15 Dataset**

The dataset contains normal network activity and nine categories of simulated attacks:

- Normal traffic
- Fuzzers
- Analysis
- Backdoors
- DoS
- Exploits
- Generic
- Reconnaissance
- Shellcode
- Worms

Dataset source: [UNSW-NB15 – UNSW Canberra](https://research.unsw.edu.au/projects/unsw-nb15-dataset)

## Project Workflow

1. **Data preprocessing**
   - Data loading and exploration
   - Handling missing values
   - Encoding categorical features
   - Feature preparation

2. **Exploratory Data Analysis**
   - Class distribution analysis
   - Feature analysis
   - Visualization of network traffic patterns

3. **Model training**
   - Training classification models
   - Hyperparameter tuning
   - Comparing model performance

4. **Model evaluation**
   - Accuracy, precision, recall, and F1-score
   - Confusion matrices
   - ROC-AUC and PR-AUC

## Models and Final Results

The following results are from the final binary-classification test-set evaluation (**82,332 samples**).

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC | PR-AUC |
|---|---:|---:|---:|---:|---:|---:|
| **XGBoost** | **0.8929** | **0.8563** | 0.9679 | **0.9087** | **0.9825** | **0.9872** |
| LightGBM | 0.8843 | 0.8427 | **0.9710** | 0.9023 | 0.9817 | 0.9866 |
| Random Forest | 0.8700 | 0.8157 | 0.9868 | 0.8931 | 0.9807 | 0.9852 |

XGBoost achieved the highest accuracy and F1-score overall. Random Forest achieved the highest recall, detecting the largest proportion of attacks, while LightGBM also showed strong attack detection performance.

### Class-wise test results

**XGBoost**

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Normal | 0.95 | 0.80 | 0.87 | 37,000 |
| Attack | 0.86 | 0.97 | 0.91 | 45,332 |
| **Accuracy** |  |  | **0.89** | **82,332** |

**LightGBM**

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Normal | 0.96 | 0.78 | 0.86 | 37,000 |
| Attack | 0.84 | 0.97 | 0.90 | 45,332 |
| **Accuracy** |  |  | **0.88** | **82,332** |

**Random Forest**

| Class | Precision | Recall | F1-score | Support |
|---|---:|---:|---:|---:|
| Normal | 0.98 | 0.73 | 0.83 | 37,000 |
| Attack | 0.82 | 0.99 | 0.89 | 45,332 |
| **Accuracy** |  |  | **0.87** | **82,332** |

### Confusion matrices

Rows represent the true labels and columns represent the predicted labels. The label order is **Normal (0), Attack (1)**.

**XGBoost**

```text
                 Predicted
                 Normal  Attack
True Normal       29639    7361
True Attack        1455   43877
```

**LightGBM**

```text
                 Predicted
                 Normal  Attack
True Normal       28784    8216
True Attack        1313   44019
```

**Random Forest**

```text
                 Predicted
                 Normal  Attack
True Normal       26894   10106
True Attack         599   44733
```

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- LightGBM
- Jupyter Notebook / Google Colab

## Repository Structure

```text
network-intrusion-detection/
├── UNSW_NB15_Intrusion_Detection.ipynb
├── README.md
└── requirements.txt
```

## Installation

Clone the repository:

```bash
git clone https://github.com/mini-pekka-programming/network-intrusion-detection.git
cd network-intrusion-detection
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the notebook using Jupyter:

```bash
jupyter notebook
```

You can also run the notebook directly using [Google Colab](https://colab.research.google.com/).

## Future Improvements

- Improve the classification of normal traffic and reduce false positives.
- Further optimize model hyperparameters and feature selection.
- Investigate class imbalance.
- Continue evaluating multiclass attack classification.
- Explore deep learning approaches.

## Author

**Omezzine Hassine**  
Computer Science Engineering Student – ENSI, Tunisia

Interested in Machine Learning, Artificial Intelligence, and Cybersecurity.

---

If you find this project interesting, feel free to ⭐ the repository!
