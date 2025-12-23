# Intrusion Detection Project

This repository contains a notebook and scripts for training intrusion detection models on the NSL-KDD / KDD-style datasets.

Contents
- `intrusion.ipynb` — Jupyter notebook with data loading, preprocessing, feature selection, and model training (Logistic Regression and Random Forest).
- `KDDTrain+.txt`, `KDDTest+.txt` — dataset files (not included by default; see below).
- `environment.yml` — Conda environment specification to create a reproducible environment.

Setup
1. Install Miniconda/Anaconda if you don't have conda: https://docs.conda.io/
2. From the project root, create the environment:

```powershell
conda env create -f environment.yml
conda activate intrusion_env
```

3. Start Jupyter Notebook and select the `Python (intrusion_env)` kernel:

```powershell
jupyter notebook
```

Data
- The repository `.gitignore` excludes `KDDTrain+.txt` and `KDDTest+.txt` to avoid committing large data files. Place the dataset files in the project root if you want to run the notebook locally.
- If you want to include datasets in the Git history, consider using Git LFS or remove the filenames from `.gitignore`.

Usage
- Open `intrusion.ipynb` in Jupyter and run the cells. The notebook includes steps for label encoding, feature selection, model training, evaluation, and a final accuracy comparison plot.

Notes & Suggestions
- Logistic Regression may require feature scaling and a higher `max_iter` to converge; see the notebook warnings.
- Random Forest achieved high accuracy in the notebook; consider cross-validation and hyperparameter tuning to validate results.

Push to GitHub
1. Initialize the repository (if not already):

```powershell
git init
git add .
git commit -m "Initial commit: add project files and environment"
```

2. Add a remote and push (replace `<remote-url>`):

```powershell
git remote add origin <remote-url>
git branch -M main
git push -u origin main
```

If you want, I can initialize the git repo here and make the initial commit for you. Provide the GitHub remote URL if you want me to add the remote and push.
