# I_dont_like_C-

## Overview

**I_dont_like_C-** is a comprehensive toolkit for collecting, processing, and analyzing game telemetry and emotion data, with a focus on Risk of Rain 2 (RoR2). The project combines:

- **Python scripts** for data preparation, aggregation, and emotion/image analysis.
- **A C# plugin** for RoR2 to collect, format, and persist in-game statistics.

This toolkit is designed for research, data science, and game analytics applications.

---

## Project Structure

```
├── DATASET.csv                # Main dataset file (raw or aggregated data)
├── Python/                    # Python scripts for data processing
│   ├── data_convertation.py         # Data type conversions and cleaning
│   ├── data_joining.py              # Merges multiple data sources
│   ├── data_joining2.py             # Alternative/extended data merging
│   ├── erip_dataset.py               # ERIP-specific dataset preparation
│   ├── heart_rate_preparation.py     # Heart rate data cleaning/formatting
│   ├── image_emotion.py              # Emotion recognition from images
│   ├── image_preparation.py          # Image preprocessing for analysis
│   └── DataAggregation/              # Specialized data aggregators
│       ├── AxisAggregator.py         # Aggregates axis input data
│       ├── ButtonsAggregator.py      # Aggregates button input data
│       ├── DataAggregator.py         # General aggregation logic
│       ├── EmotionAggregator.py      # Aggregates emotion data
│       ├── EnemiesAggregator.py      # Aggregates enemy encounter data
│       ├── HealthAggregator.py       # Aggregates health-related data
│       ├── ItemsAggregator.py        # Aggregates item pickup/usage data
│       └── StatsAggregator.py        # Aggregates player statistics
├── RoR2/                      # C# plugin for Risk of Rain 2
│   └── source/
│       └── ScienceKit/
│           ├── Log.cs                        # Logging utilities
│           ├── RowFormatter.cs               # Formats data rows for output
│           ├── ScienceKitPlugin.cs           # Main plugin entry point
│           ├── StatisticsPersistentManager.cs# Handles persistent storage
│           ├── StatisticType.cs              # Enum/types for statistics
│           ├── Statistics/
│           │   ├── AxisStatistics.cs         # Axis input statistics
│           │   ├── BaseRunStatistics.cs      # Base class for run stats
│           │   ├── ButtonsStatistics.cs      # Button input statistics
│           │   ├── GameSimplifier.cs         # Simplifies game data
│           │   ├── InputStatistics.cs        # General input statistics
│           │   ├── ItemStatistics.cs         # Item-related statistics
│           │   ├── KillStatistics.cs         # Kill/death statistics
│           │   ├── PlayerHealthStatistics.cs # Player health tracking
│           │   ├── PlayerStatsStatistics.cs  # Player stats tracking
│           │   ├── SpawnStatistics.cs        # Enemy spawn statistics
│           │   └── Entries/
│           │       ├── AxisInputEntry.cs     # Axis input entry definition
│           │       ├── ButtonInputEntry.cs   # Button input entry definition
│           │       ├── IEntry.cs             # Entry interface
│           │       ├── ItemEntry.cs          # Item entry definition
│           │       ├── KillEntry.cs          # Kill entry definition
│           │       ├── PlayerHealthEntry.cs  # Player health entry
│           │       ├── PlayerStatsEntry.cs   # Player stats entry
│           │       └── SpawnEntry.cs         # Spawn entry definition
│           └── ... (project files, binaries, and settings)
```

---

## Detailed Components

### 1. Python Data Processing

- **Data Preparation:**
  - Scripts like `data_convertation.py`, `data_joining.py`, and `erip_dataset.py` clean, merge, and prepare raw telemetry and physiological data (e.g., heart rate, emotion, image data).
- **Aggregation:**
  - The `DataAggregation/` folder contains modular aggregators for different data types (inputs, items, health, stats, etc.), making it easy to extend or customize aggregation logic.
- **Emotion & Image Analysis:**
  - `image_emotion.py` and `image_preparation.py` provide tools for extracting emotion data from images, supporting affective computing research.

### 2. RoR2 ScienceKit Plugin (C#)

- **Statistics Collection:**
  - The plugin hooks into RoR2 to collect detailed in-game statistics (inputs, items, kills, health, player stats, spawns, etc.).
- **Persistence & Formatting:**
  - Data is formatted and persisted for later analysis, using a modular entry/statistics system for extensibility.
- **Integration:**
  - Designed to output data in a format compatible with the Python scripts for seamless analysis.

---

## Data Flow

1. **In-Game Data Collection:**
   - The ScienceKit plugin collects and logs in-game events and statistics during RoR2 sessions.
2. **Export:**
   - Data is exported (e.g., as CSV or similar) for offline analysis.
3. **Preprocessing:**
   - Python scripts clean, merge, and aggregate the exported data, possibly combining it with physiological or emotion data.
4. **Analysis:**
   - Aggregated data is used for statistical analysis, visualization, or machine learning.

---

## Setup & Usage

### Python Environment

1. **Install Python 3.x** (if not already installed).
2. **Install dependencies:**
   - Recommended: `pip install pandas numpy` (add others as needed for your analysis).
3. **Run scripts:**
   - Example: `python Python/data_joining.py`
   - Adjust script arguments/paths as needed for your data.

### Building the RoR2 Plugin

1. **Requirements:**
   - .NET Standard 2.0 SDK or compatible build environment.
   - Reference to RoR2 modding libraries (e.g., R2API, BepInEx, etc. if required).
2. **Build:**
   - Open the `ScienceKit.csproj` in your C# IDE (e.g., Rider, Visual Studio, VS Code with C# extension).
   - Build the project to produce the plugin DLL.
3. **Deploy:**
   - Copy the built DLL to your RoR2 plugins/mods folder.
   - Launch RoR2 to start collecting data.

### Data Analysis

1. **Prepare data:**
   - Use the Python scripts to preprocess and aggregate the exported game data.
2. **Analyze:**
   - Use your preferred tools (Python, Jupyter, R, etc.) for further analysis, visualization, or machine learning.

---

## Extending the Toolkit

- **Add new aggregators:**
  - Create new Python modules in `DataAggregation/` for additional data types.
- **Extend plugin statistics:**
  - Add new statistic or entry types in the C# plugin for more detailed telemetry.

---

## Requirements

- **Python:** Python 3.x, with standard data science libraries (e.g., pandas, numpy, etc.)
- **C#:** .NET Standard 2.0 compatible environment for building the RoR2 plugin.
- **RoR2:** Risk of Rain 2 game (for plugin use).

---

## License

This project is for educational and research purposes. Please check individual files for specific license information.
