# ERIP — Emotion Recognition using In-game Parameters

A research project that detects player emotions by analyzing behavioral data collected during **Risk of Rain 2** gameplay — no cameras or sensors required.

## How it works

1. A **C# BepInEx mod** (`RoR2/`) hooks into Risk of Rain 2 and records player stats (health, damage, kills, movement, etc.) during a session.
2. The raw data is saved and labeled, forming `DATASET.csv`.
3. A **Python ML pipeline** (`Python/`) trains a classifier on the dataset to predict emotional states like stress, calm, or excitement.

## Project Structure

```
ERIP/
├── RoR2/         # C# mod for Risk of Rain 2 (data collection)
├── Python/       # ML pipeline (training & inference)
└── DATASET.csv   # Labeled gameplay sessions
```

## Getting Started

**Mod (data collection)**
1. Install [BepInEx 5.x](https://github.com/BepInEx/BepInEx) into your Risk of Rain 2 directory.
2. Build the `RoR2/` project and drop the `.dll` into `BepInEx/plugins/`.
3. Launch the game — session data will be logged automatically.

**ML Pipeline**
```bash
pip install -r requirements.txt
python train.py --data DATASET.csv
python predict.py --input session_log.csv
```

## Author

[Dmitriy211](https://github.com/Dmitriy211)