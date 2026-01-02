# Detecting Cyber Attacks Using Machine Learning

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Python](https://img.shields.io/badge/python-3.8%2B-blue.svg)
![Machine Learning](https://img.shields.io/badge/ML-CyberSecurity-red.svg)

A comprehensive machine learning project focused on detecting various cyber attacks in IoT and Edge environments using the **Edge-IIoTset** dataset. This project implements multiple classification algorithms to identify and categorize network threats effectively.

## 📖 Table of Contents
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Usage](#-usage)
- [Dataset](#-dataset)
- [Visualizations](#-visualizations)
- [Models Performance](#-models-performance)
- [Contributing](#-contributing)
- [License](#-license)

## ✨ Features
- **Attack Detection**: Binary classification (Attack vs. Normal) and Multi-class classification for specific attack types.
- **Data Preprocessing**: Handling mixed data types, missing values, and feature scaling.
- **Multiple Models**: Implementation of Random Forest, XGBoost, Decision Trees, and Logistic Regression.
- **Performance Analysis**: Detailed evaluation using Confusion Matrices, Classification Reports, and Accuracy metrics.
- **Visualization**: Exploratory Data Analysis (EDA) with informative charts.

## 🛠 Tech Stack
- **Language**: Python
- **Data Handling**: Pandas, NumPy
- **Machine Learning**: Scikit-Learn, XGBoost
- **Visualization**: Matplotlib, Seaborn
- **Environment**: Jupyter Notebook / Google Colab

## 📂 Project Structure
```text
Detecting Cyber Attacks Using Machine Learning/
├── data/                               # Dataset directory
│   └── ML-EdgeIIoT-dataset.csv.zip
├── Detecting Cyber Attacks Using Machine Learning/
│   ├── model 0/                        # Model evaluation results
│   │   ├── accuracy for each class.png
│   │   ├── classification report.png
│   │   ├── confution matrix.png
│   │   └── model.png
│   ├── data counting.png               # EDA Visuals
│   ├── data informations.png
│   ├── data splitting.png
│   ├── data.png
│   └── output.png
├── videos/                             # Project demonstration videos
│   ├── 1.mp4
│   ├── 2.mp4
│   ├── 3.mp4
│   └── 4.mp4
├── Detecting Cyber Attacks Using Machine Learning 1.ipynb
├── Detecting Cyber Attacks Using Machine Learning 2.ipynb
├── Detecting Cyber Attacks Using Machine Learning 3.ipynb
├── requirements.txt
└── README.md
```

## 🚀 Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-username/detecting-cyber-attacks.git
   cd detecting-cyber-attacks
   ```

2. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

## 💻 Usage

1. Open the Jupyter Notebook environment:
   ```bash
   jupyter notebook
   ```
2. Run the notebooks in sequential order:
   - `Detecting Cyber Attacks Using Machine Learning 1.ipynb`: Data loading and initial exploration.
   - `Detecting Cyber Attacks Using Machine Learning 2.ipynb`: Feature engineering and baseline models.
   - `Detecting Cyber Attacks Using Machine Learning 3.ipynb`: Advanced models (XGBoost) and final evaluation.

## 📊 Dataset
The project utilizes the **Edge-IIoTset**, a comprehensive cybersecurity dataset for IoT and Edge computing. It includes various attack categories such as MITM, DDoS, Brute Force, and more.

## 📈 Visualizations

### Data Distribution
![Data Distribution](<Detecting Cyber Attacks Using Machine Learning/data counting.png>)

### Model Performance (Sample)
![Confusion Matrix](<Detecting Cyber Attacks Using Machine Learning/model 0/confution matrix.png>)
![Accuracy per Class](<Detecting Cyber Attacks Using Machine Learning/model 0/accuracy for each class.png>)

## 🏆 Models Performance
The models achieve high accuracy in detecting various attack types. Key metrics analyzed include:
- **Precision**: How many detected attacks were actually attacks.
- **Recall**: How many actual attacks were correctly detected.
- **F1-Score**: Harmonic mean of Precision and Recall.

## 🤝 Contributing
Contributions are welcome! If you have any suggestions or find any bugs, please feel free to open an issue or submit a pull request.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📜 License
Distributed under the MIT License. See `LICENSE` for more information.

## 🙌 Acknowledgements
- [Edge-IIoTset Dataset Authors]
- All contributors and open-source libraries used.
