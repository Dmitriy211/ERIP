# ERIP – Emotion Recognition using In-game Parameters

## 📌 Project Overview

**ERIP (Emotion Recognition using In-game Parameters)** is a research-oriented project focused on detecting and classifying player emotions based on in-game behavioral data.

Instead of using facial recognition or physiological sensors, this project analyzes gameplay parameters (performance, actions, events, etc.) to estimate the emotional state of a player.

This approach can be useful in:

* Adaptive game design
* Player experience analysis
* AI-driven difficulty balancing
* Behavioral research

---

## 🎯 Project Goals

* Collect in-game performance parameters
* Store and structure gameplay data
* Build a dataset for emotion classification
* Apply machine learning techniques to predict emotional states
* Evaluate model performance

---

## 🛠 Technologies Used

### Programming Languages

* **C#** – Used for game-side parameter collection (likely integrated into a Unity-based environment)
* **Python** – Used for data processing, analysis, and machine learning

### Tools & Libraries

* Python data analysis libraries (e.g., pandas, numpy)
* Machine learning libraries (e.g., scikit-learn)
* Unity / Game integration (C# scripts)

---

## 📂 Repository Structure

```
ERIP/
│
├── Python/        # Data processing and ML models
├── RoR2/          # Game-related scripts (Risk of Rain 2 integration)
├── DATASET.csv    # Collected gameplay dataset
└── README.md      # Project documentation
```

### Folder Descriptions

* **Python/**
  Contains scripts for:

  * Data preprocessing
  * Feature extraction
  * Model training
  * Evaluation

* **RoR2/**
  Contains C# scripts related to in-game data collection.
  These scripts likely capture gameplay metrics such as:

  * Health changes
  * Damage dealt/received
  * Time survived
  * Game events

* **DATASET.csv**
  A structured dataset used to train and evaluate emotion recognition models.

---

## 📊 How It Works

1. **Data Collection**

   * In-game parameters are captured via C# scripts.
   * Data is exported to a structured format (CSV).

2. **Data Processing**

   * Python scripts clean and preprocess the dataset.
   * Features are selected or engineered.

3. **Model Training**

   * Machine learning models are trained on labeled emotional states.
   * Performance metrics are calculated.

4. **Emotion Prediction**

   * The trained model predicts player emotional states based on gameplay behavior.

---

## 🚀 How to Run (Python Part)

1. Clone the repository:

   ```bash
   git clone https://github.com/Dmitriy211/ERIP.git
   ```

2. Navigate to the Python directory:

   ```bash
   cd ERIP/Python
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Run the main script:

   ```bash
   python main.py
   ```

---

## 📈 Potential Improvements

* Add deep learning models (LSTM for temporal gameplay data)
* Real-time emotion prediction
* Larger dataset collection
* Cross-game validation
* Visualization dashboard

---

## 🔬 Research Applications

* Human-computer interaction studies
* Game psychology research
* Adaptive AI systems
* Player profiling

---

## 📄 License

Add a license file (e.g., MIT License) if you want others to freely use and modify the project.

---

## 🤝 Contributions

Contributions are welcome:

* Improve ML models
* Expand dataset
* Optimize feature engineering
* Improve documentation

---

## 📬 Contact

For questions or collaboration, please open an issue in this repository.

---

**ERIP – Understanding player emotions through gameplay behavior.**
