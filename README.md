# plant-disease-prediction-cnn-deep-leanring-project
This repository is about building an Image classifier CNN with Python on Plant Disease Prediction.

Kaggle Dataset Link: https://www.kaggle.com/datasets/abdallahalidev/plantvillage-dataset

Trained Model Link: [[https://drive.google.com/file/d/1i466c4XOs048Q54EPCqgzoG8zWcARnrj/view?usp=sharing](https://drive.google.com/file/d/1rKh-IElSdHTqax7XdfSdZTn-r8T_qWPf/view?usp=sharing)](https://drive.google.com/file/d/1rKh-IElSdHTqax7XdfSdZTn-r8T_qWPf/view?usp=drive_link)https://drive.google.com/file/d/1rKh-IElSdHTqax7XdfSdZTn-r8T_qWPf/view?usp=drive_link

## Run locally

Use **64-bit Python 3.9, 3.10, or 3.11**. Place the trained weights at `app/trained_model/plant_disease_prediction_model.h5` and keep `app/class_indices.json` next to `app/main.py`.

### Windows (Command Prompt)

The `py -3.10 -m venv .venv` step **creates** the `.venv` folder on your machine. Inside it, Python adds `Scripts\activate.bat` (that file is not part of this Git repo; it is standard for every Windows venv).

```bat
cd path\to\plant-disease-prediction-cnn-deep-leanring-project\app
py -3.10 -m venv .venv
.venv\Scripts\activate.bat
python -m pip install -U pip
pip install -r requirements.txt
streamlit run main.py
```

If you prefer not to use `activate.bat`, run pip and Streamlit with the venv’s executables directly (from the `app` folder): `.venv\Scripts\python.exe -m pip install -U pip`, then `.venv\Scripts\pip.exe install -r requirements.txt`, then `.venv\Scripts\streamlit.exe run main.py`.

Then open the URL shown in the terminal (usually `http://localhost:8501`).

**Windows (PowerShell):** use `.\.venv\Scripts\Activate.ps1` instead of `activate.bat` after creating the venv. If activation is blocked, run `Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser` once, or use Command Prompt with `activate.bat` above.

If `import tensorflow` fails with a missing DLL error, install the latest **Microsoft Visual C++ Redistributable** for x64 from Microsoft.

### macOS / Linux (bash)

```bash
cd /path/to/plant-disease-prediction-cnn-deep-leanring-project/app
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
pip install -r requirements.txt
streamlit run main.py
```

Use `python3.10` (or similar) instead of `python3` if your default Python is too new (for example 3.13) for TensorFlow wheels.

