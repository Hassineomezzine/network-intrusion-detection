# Network Intrusion Detection Using Machine Learning

A machine learning project focused on detecting malicious network traffic using the **UNSW-NB15 dataset**. The objective is to distinguish normal network activity from attacks and explore the performance of different classification models.

## Project Overview

Network intrusion detection is an important part of cybersecurity. Traditional security systems often rely on predefined rules, while machine learning can identify suspicious patterns in network traffic.

In this project, I explored machine learning techniques to build and evaluate models capable of detecting network attacks.

## Dataset

**UNSW-NB15 Dataset**

The dataset contains real-world normal network activity and nine categories of simulated attacks.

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

3. **Model Training**
   - Training machine learning classification models
   - Hyperparameter tuning
   - Comparing model performance

4. **Model Evaluation**
   - Accuracy
   - Precision
   - Recall
   - F1-score
   - Confusion matrix
   - ROC-AUC

## Models and Results

### Random Forest – Binary Classification

Final test-set evaluation:

| Class | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Normal | 0.98 | 0.73 | 0.83 |
| Attack | 0.82 | 0.99 | 0.89 |

| Metric | Score |
|---|---:|
| Accuracy | 0.87 |

**Test samples:** 82,332

The model achieved a high attack recall of 0.99, meaning it detected most malicious traffic in the test set. However, its lower recall for normal traffic indicates that some normal connections were incorrectly classified as attacks.

*Additional models and multiclass classification experiments are explored in the notebook.*

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook / Google Colab

## Repository Structure

```text
UNSW-NB15-Network-Intrusion-Detection/
│
├── UNSW_NB15_Intrusion_Detection.ipynb
├── README.md
├── requirements.txt
```

## Installation

Clone the repository:

```bash
git clone https://github.com/YOUR-USERNAME/UNSW-NB15-Network-Intrusion-Detection.git
cd UNSW-NB15-Network-Intrusion-Detection
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Open the notebook using Jupyter:

```bash
jupyter notebook
```

You can also run it directly using [Google Colab](https://colab.research.google.com/).

## Future Improvements

- Improve detection of normal traffic.
- Explore additional machine learning algorithms.
- Optimize hyperparameters and feature selection.
- Investigate class imbalance.
- Further improve multiclass attack classification.
- Explore deep learning approaches.

## Author

**Omezzine Hassine**

Computer Science Engineering Student – ENSI, Tunisia

Interested in Machine Learning, Artificial Intelligence, and Cybersecurity.

---

If you find this project interesting, feel free to ⭐ the repository!
