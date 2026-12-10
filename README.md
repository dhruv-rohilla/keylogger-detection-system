# AI-Powered Keylogger Detection System

A Python-based defensive cybersecurity application that uses machine learning and process behavior monitoring to identify potentially suspicious keylogger activity.

## Overview

This project combines behavioral monitoring with a machine learning-based detection system to help identify processes exhibiting suspicious activity. It includes a graphical user interface for monitoring and reviewing security alerts.

The application is designed for defensive security research and educational purposes. It does not record or capture users' keystrokes.

## Features

- Machine learning-based suspicious process detection.
- Process behavior monitoring.
- Graphical user interface built with CustomTkinter.
- Real-time security alert display.
- Whitelist management for trusted processes.
- CSV-based prediction support.
- Trained Random Forest classification model.

## Technology Stack

- **Language:** Python
- **Machine Learning:** Scikit-learn
- **Data Processing:** Pandas, NumPy
- **System Monitoring:** psutil
- **GUI:** CustomTkinter
- **Model Persistence:** Joblib

## Project Structure

```text
keylogger-detection-system/
├── data/
├── models/
├── docs/
│   ├── images/
│   └── diagrams/
├── app.py
├── gui_app.py
├── detection_engine.py
├── behavioral_monitor.py
├── feature_builder.py
├── predict.py
├── predictor.py
├── whitelist_manager.py
├── requirements.txt
└── README.md
```

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/dhruv-rohilla/keylogger-detection-system.git
   cd keylogger-detection-system
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv venv
   ```

   Windows:

   ```bash
   venv\Scripts\activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

## Running the Application

Launch the graphical interface:

```bash
python gui_app.py
```

Ensure the required trained model files are present in the `models/` directory before running prediction functionality.

## Disclaimer

This project is intended strictly for educational and defensive cybersecurity purposes. It is designed to detect suspicious behavior and does not collect or store keystrokes.

## License

This project is licensed under the MIT License.
