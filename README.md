# I_dont_like_C-

## Overview

This project is a multi-component data processing and analysis toolkit, likely focused on game telemetry, statistics, and emotion analysis. It consists of Python scripts for data preparation and aggregation, as well as a C# plugin for the game Risk of Rain 2 (RoR2) to collect and manage in-game statistics.

## Project Structure

```
├── DATASET.csv                # Main dataset file
├── Python/                    # Python scripts for data processing
│   ├── data_convertation.py
│   ├── data_joining.py
│   ├── data_joining2.py
│   ├── erip_dataset.py
│   ├── heart_rate_preparation.py
│   ├── image_emotion.py
│   ├── image_preparation.py
│   └── DataAggregation/       # Aggregators for various data types
│       ├── AxisAggregator.py
│       ├── ButtonsAggregator.py
│       ├── DataAggregator.py
│       ├── EmotionAggregator.py
│       ├── EnemiesAggregator.py
│       ├── HealthAggregator.py
│       ├── ItemsAggregator.py
│       └── StatsAggregator.py
├── RoR2/                      # C# plugin for Risk of Rain 2
│   └── source/
│       └── ScienceKit/
│           ├── Log.cs
│           ├── RowFormatter.cs
│           ├── ScienceKitPlugin.cs
│           ├── StatisticsPersistentManager.cs
│           ├── StatisticType.cs
│           ├── Statistics/
│           │   ├── AxisStatistics.cs
│           │   ├── BaseRunStatistics.cs
│           │   ├── ButtonsStatistics.cs
│           │   ├── GameSimplifier.cs
│           │   ├── InputStatistics.cs
│           │   ├── ItemStatistics.cs
│           │   ├── KillStatistics.cs
│           │   ├── PlayerHealthStatistics.cs
│           │   ├── PlayerStatsStatistics.cs
│           │   ├── SpawnStatistics.cs
│           │   └── Entries/
│           │       ├── AxisInputEntry.cs
│           │       ├── ButtonInputEntry.cs
│           │       ├── IEntry.cs
│           │       ├── ItemEntry.cs
│           │       ├── KillEntry.cs
│           │       ├── PlayerHealthEntry.cs
│           │       ├── PlayerStatsEntry.cs
│           │       └── SpawnEntry.cs
│           └── ... (project files, binaries, and settings)
```

## Main Components

### Python Scripts

- **Data Preparation & Aggregation:**
  - Scripts in `Python/` handle data conversion, joining, heart rate and emotion data preparation, and image processing.
  - The `DataAggregation/` subfolder contains specialized aggregators for axes, buttons, emotions, enemies, health, items, and stats.

### RoR2 ScienceKit Plugin (C#)

- **Statistics Collection:**
  - The `ScienceKit` plugin collects, formats, and persists various in-game statistics for Risk of Rain 2.
  - Includes modules for different statistic types (input, items, kills, health, player stats, spawns, etc.) and entry definitions.

## Usage

1. **Data Processing:**
   - Use the Python scripts to preprocess and aggregate raw data from `DATASET.csv` or other sources.
2. **Game Plugin:**
   - Build and deploy the `ScienceKit` plugin to collect in-game statistics from RoR2.
3. **Analysis:**
   - Use the processed data for further analysis, visualization, or research.

## Requirements

- **Python:** Python 3.x, with standard data science libraries (e.g., pandas, numpy, etc.)
- **C#:** .NET Standard 2.0 compatible environment for building the RoR2 plugin.

## License

This project is for educational and research purposes. Please check individual files for specific license information.
