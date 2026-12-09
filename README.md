# Hi, I'm Mary Ammar 👋

### 🤖 Machine Learning & Deep Learning · Computer Vision · Signal Processing · Scientific AI

I build **machine learning and deep learning models** for real-world data: detecting rare events in time series,
analysing biomedical signals and imaging data, and training surrogate models that replace expensive physical simulations.
I care about the full pipeline, from raw data to a **tested, containerised and reproducible** model.

- 🔭 Working on: **3D density estimation for cancer-on-chip cell tracking** and an **MLOps pipeline for simulation surrogates**
- 🧠 Interests: deep learning, computer vision, anomaly detection, scientific machine learning
- 📫 Reach me: *your.email@example.com*

> 💼 **Open to opportunities:** I'm looking for a **6-month internship (2027)** in
> **Machine Learning / Deep Learning**, **Computer Vision** or **Image & Signal Processing**.
> Feel free to [reach out](ammarmary02@gmail.com)!

---

### 🛠️ Tech stack

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-189FDD?style=flat)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat&logo=pytest&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat&logo=git&logoColor=white)

### 🧠 What I work on

| Area | Topics |
|---|---|
| **Deep Learning** | Convolutional & recurrent autoencoders, representation learning, anomaly detection |
| **Machine Learning** | Gradient boosting (XGBoost), Random Forest, SVM, Isolation Forest, model interpretability (SHAP) |
| **Computer Vision & Signals** | Image and signal processing, biomedical time series (ECG, ICU data) |
| **Scientific ML** | Surrogate models, reduced-order models, uncertainty quantification |
| **MLOps** | Reproducible pipelines, Docker, CI/CD, testing, remote compute servers |

---

### 🚀 Projects

> Most of my projects live in **private** repositories, so the code isn't public.
> Reports and demos are available on request.

#### 🔬 Current

**🔹 3D Kernel Density Estimation for Cell Tracking on Cancer-on-Chip** · *in progress*  
Building a pipeline for a **digital twin of cancer-on-chip experiments**: cell-tracking data is turned into
3D density fields that feed microscopic and macroscopic models, which are then calibrated and validated against
real experiments. In collaboration with IAC-CNR (Rome), D34Health project.  
`Python` `C++` `KDE` `Inverse problems` `Calibration`

**🔹 Thermal Fin Surrogate Model & MLOps Pipeline** · *in progress*  
End-to-end ML workflow on a remote compute server: design the parameter space and sampling plan, run a
**simulation campaign on the Gaya server**, build a versioned training dataset, train and validate a
**Gradient Boosting surrogate**, then use it for **design optimisation**.  
`Python` `Gradient Boosting` `MLOps` `Remote server` `Surrogate modelling`

#### ✅ Completed

**🔹 Anomaly Detection on ECG Time Series (MIT-BIH)** · *Internship, IRMA / Cemosis*  
Built a complete pipeline from raw ECG signal to a decision on every heartbeat and compared **10 methods**
(statistical baselines, Isolation Forest, One-class SVM, Random Forest, XGBoost, convolutional and recurrent
autoencoders) under a strict inter-patient protocol.
- Supervision raised F1 from **0.427 to 0.721** on the same features
- An unsupervised autoencoder caught the rarest arrhythmia class **4× better** than the best supervised model
- Delivered as an installable Python package with **64 tests**, **CI** and a **Docker image** published on ghcr.io

`Python` `PyTorch` `XGBoost` `SHAP` `Docker` `GitHub Actions` `pytest`

**🔹 Early Sepsis Prediction from ICU Data** · *Research project, with Jean Heckel*  
Predicting sepsis early from hourly ICU records (PhysioNet/CinC Challenge 2019), dealing with missing values,
variable-length stays and heavy class imbalance. Compared two imputation strategies with a rolling-window
feature pipeline, explored the data with PCA and time-series analysis, and benchmarked Logistic Regression,
GBM and XGBoost (best **AUC ≈ 0.77**) with decision-threshold optimisation.  
`Python` `scikit-learn` `XGBoost` `PCA` `Time series`

---

### 🤝 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/mary-ammar-45b987267/)
[![Email](https://img.shields.io/badge/Email-D14836?style=flat&logo=gmail&logoColor=white)](ammarmary02@gmail.com)
