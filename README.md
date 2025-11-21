# 🧪 Python Jupyter Environment Setup for VSCode

This guide explains how to set up a **virtual environment** and install **Jupyter Notebook** for running Python notebooks locally in an isolated environment.

---

## 📁 Project Setup

- Navigate and enter in your project folder
   ```powershell
   cd project
   ```
## 🐍 Create a Virtual Environment
1. Create the virtual environment
   ```
   python -m venv venv
   ```

2. Activate the virtual environment
   ```powershell
   .\venv\Scripts\Activate
   ```

After activation, your PowerShell prompt should look like:
```
(venv) PS C:\Users\name\location\test folder\pytest>
```
## 📦 Install Jupyter and Dependencies
3. Install Jupyter and IPython Kernel
   ```
   pip install jupyter ipykernel
   ```
This installs:
- JupyterLab / Notebook (for running notebooks)
- IPython Kernel (backend for executing Python code)
4. Register your virtual environment as a Jupyter kernel
   ```
   python -m ipykernel install --user --name=venv --display-name "Python (venv)"
   ```
   This ensures Jupyter recognizes your `venv` as a selectable kernel.
   
## 📘 Freeze Requirements
6. Save all installed packages to a requirements file
   ```
   pip freeze > requirements.txt
   ```
   This will generate a `requirements.txt` file that lists all installed dependencies.
   
   You can later recreate the environment using:
   ```
   pip install -r requirements.txt
   ```
### 🚀 Launch Jupyter Notebook
7. Start Jupyter Notebook
   ```
   jupyter notebook
   ```
Then open your browser and navigate to: [http://localhost:8888](http://localhost:8888) 
You can now create new notebooks (.ipynb) and start coding!
## 🧹 Deactivating the Environment
8. When you're done, deactivate the virtual environment:
   ```
   deactivate
   ```
