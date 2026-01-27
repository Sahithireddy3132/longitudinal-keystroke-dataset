# Parkinson's Keystroke Dataset 🧠⌨️

A comprehensive dataset capturing keystroke dynamics of individuals with and without Parkinson's Disease. This repository contains longitudinal keystroke analysis data that can be used for research, machine learning, and early detection studies.

## 📋 What's This About?

Parkinson's Disease affects the nervous system and can impact motor control, including typing patterns. This dataset explores the relationship between keystroke dynamics—how we type—and Parkinson's Disease diagnosis. By analyzing typing patterns like key press duration, latency between keystrokes, and rhythm, we can potentially contribute to early detection and monitoring of the disease.

## 📊 Dataset Contents

- **Longitudinal_dataset.csv** - Contains keystroke timing measurements collected over time from study participants, including:
  - Keystroke duration metrics
  - Inter-key latency (time between key presses)
  - Typing speed and acceleration patterns
  - Participant status (Parkinson's or control group)
  - Time-series measurements for longitudinal analysis

## 🚀 How to Use This Data

1. **Download the dataset** - Clone this repository
2. **Load in your tool of choice:**
   ```python
   import pandas as pd
   df = pd.read_csv('Longitudinal_dataset.csv')
   ```
3. **Explore the data** - Check the shape, columns, and summary statistics
4. **Build models** - Use for classification, time-series analysis, or pattern recognition

## 🔬 Potential Applications

- Early detection of Parkinson's Disease
- Monitoring disease progression
- Biometric authentication and identification
- Understanding motor control changes
- Machine learning model development

## 📝 Data Notes

- All data has been de-identified to protect participant privacy
- Longitudinal structure allows for studying changes over time
- Multiple measurements per participant for robust analysis

## 🤝 Contributing

Found issues or have suggestions? Feel free to open an issue or submit a pull request!

## 📜 License & Citation

If you use this dataset in your research, please cite appropriately and respect any institutional review board (IRB) guidelines and privacy considerations.

---

**Questions?** Feel free to reach out or check the documentation for more details about the dataset structure and methodology.

Happy researching! 🔬
