# Skin Lesion Classification

This project aims to automate the diagnosis and classification of various skin diseases using a trained Machine Learning model. The project provides a user-friendly application to infer results using the model.

## Project Structure
- `app.py`: The main runtime application script to serve the classification model and present inference results.
- `skin_disease_classification_model.h5`: The serialized and trained model file.
- `Skin_Report.pdf`: Comprehensive documentation, background, and analytical report on model performance and logic.
- `venv/` & `.env`: Local python environment handling properties.

## Getting Started

1. Clone this repository to your local machine:
   ```bash
   git clone https://github.com/Nischal-S143/ML_Skin_Lesion.git
   ```
2. Set up your virtual environment and install the required dependencies (such as `tensorflow`, `flask`/`fastapi`, etc., depending on `app.py`).
3. Run the application:
   ```bash
   python app.py
   ```
   
## Documentation

For a deep dive into the architecture, dataset, feature engineering, and metrics, please review the included `Skin_Report.pdf`.
