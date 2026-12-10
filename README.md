# AI-Powered Keylogger Detection System

A Python-based cybersecurity project that uses machine learning and behavioral monitoring to identify potentially suspicious keylogging activity through a graphical user interface.

## Overview

The AI-Powered Keylogger Detection System combines process monitoring with a trained Random Forest model to help identify suspicious application behavior. It provides a graphical dashboard for monitoring and supports offline analysis of CSV datasets.

## Features

- **Real-Time Process Monitoring:** Monitors running processes for potentially suspicious behavior.
- **Machine Learning Detection:** Uses a trained Random Forest classifier to analyze process-related features.
- **Graphical User Interface:** Provides a dashboard built with CustomTkinter.
- **Confidence-Based Alerts:** Displays detection results and confidence information.
- **Offline CSV Scanning:** Allows users to analyze CSV datasets using the trained model.
- **Behavioral Monitoring:** Supports agent-based monitoring and suspicious activity classification.

## Application Screenshots

The following screenshots demonstrate the application's graphical interface, detection alerts, agent-based monitoring, and offline CSV scanning.

### 1. Main Application Dashboard

![Main Application Dashboard](docs/images/dashboard.jpg)

### 2. High-Confidence Detection Alert

![High-Confidence Detection Alert](docs/images/high-confidence-alert.jpg)

### 3. Agent-Based Behavioral Detection

![Agent-Based Behavioral Detection](docs/images/agent-detection.jpg)

### 4. Offline CSV Scanning

![Offline CSV Scanning](docs/images/csv-scan.jpg)

## Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core development |
| CustomTkinter | Graphical user interface |
| Scikit-learn | Machine learning classification |
| Random Forest | Detection model |
| Pandas | Dataset processing |
| NumPy | Numerical operations |
| Psutil | Process and system monitoring |
| Joblib | Model loading |

## Project Structure

```text
keylogger-detection-system/
│
├── docs/
│   └── images/
│       ├── dashboard.jpg
│       ├── high-confidence-alert.jpg
│       ├── agent-detection.jpg
│       └── csv-scan.jpg
│
├── models/
│   ├── keylogger_detector_merged_model.pkl
│   └── keylogger_detector_model.pkl
│
├── gui_app.py
├── predict.py
├── predictor.py
├── requirements.txt
├── .gitignore
├── LICENSE
└── README.md
```

*Note: This is a simplified overview of the main project files.*

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/dhruv-rohilla/keylogger-detection-system.git
```

### 2. Navigate to the Project Directory

```bash
cd keylogger-detection-system
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the Application

```bash
python gui_app.py
```

## Machine Learning Model

The project uses a Random Forest classification model trained to distinguish between normal and potentially suspicious process behavior based on extracted features.

The trained model files are stored in the `models/` directory.

## Disclaimer

This project was developed for educational and cybersecurity research purposes. It is intended to demonstrate machine learning-based detection and behavioral monitoring concepts. It is not a replacement for professional endpoint detection and response (EDR) solutions.

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

**Developed by Dhruv Rohilla**
