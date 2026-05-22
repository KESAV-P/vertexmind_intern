# Step-by-Step Guide: Exploratory Data Analysis with Jupyter & Pandas

Welcome to your guide on setting up your data science environment and building an Exploratory Data Analysis (EDA) notebook. This guide will walk you through setting up Python packages, loading datasets, exploring data, creating visualizations, and preparing your work for submission.

---

## 🛠️ Step 1: Environment Setup

There are two primary ways to set up your Python environment for data science: **Anaconda** (recommended for beginners) or **pip/virtualenv** (lightweight).

### Option A: Anaconda Installation (Recommended)
Anaconda is a package manager and environment manager that comes pre-packed with most data science libraries.
1. Download the installer from the [Official Anaconda Website](https://www.anaconda.com/download/).
2. Run the installer and follow the instructions on screen.
3. Open your terminal (macOS/Linux) or Anaconda Prompt (Windows) and launch Jupyter Notebook/JupyterLab:
   ```bash
   jupyter lab
   ```

### Option B: Lightweight Setup with `pip`
If you prefer not to install Anaconda, you can install the necessary packages using `pip`:
1. Ensure Python is installed (`python3 --version`).
2. Create and activate a virtual environment:
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # macOS/Linux
   # or
   .\venv\Scripts\activate   # Windows
   ```
3. Install the required packages:
   ```bash
   pip install pandas matplotlib seaborn notebook jupyterlab
   ```
4. Run Jupyter Lab:
   ```bash
   jupyter lab
   ```

---

## 📥 Step 2: Selecting and Loading Data

For this guide, we are using the classic **Titanic Dataset** from Kaggle, which is excellent for learning EDA.

### How to get a dataset from Kaggle:
1. Navigate to [Kaggle](https://www.kaggle.com/).
2. Search for the dataset you want (e.g., "Titanic - Machine Learning from Disaster").
3. Download the `train.csv` file.
4. Place the CSV file in your project folder.

### Loading data in Python:
Use Pandas' `pd.read_csv()` function to load your dataset:

```python
import pandas as pd

# Load the Titanic dataset
df = pd.read_csv('titanic.csv')

# View the first 5 rows
df.head()
```

---

## 📊 Step 3: Exploratory Data Analysis (EDA)

EDA helps us understand the structure, types, missing values, and statistical summary of our dataset. Here are the core commands you should run:

| Command | Purpose | Example Output / Usage |
| :--- | :--- | :--- |
| `df.info()` | Summary of column names, data types, and non-null counts. | Shows missing values across columns. |
| `df.describe()` | Statistical summary (mean, std, min, percentiles, max) for numeric columns. | `df.describe()` or `df.describe(include='O')` for text. |
| `df.value_counts()` | Frequency table of unique values in a specific column. | `df['Sex'].value_counts()` |
| `df.isnull().sum()` | Total number of missing (NaN) values per column. | Helps plan for data cleaning. |

---

## 📈 Step 4: Data Visualization

Visualizations allow us to identify distributions, outliers, and patterns. A histogram is particularly useful for showing the distribution of numerical variables (like passenger age or fare).

We can use `matplotlib` along with `seaborn` (built on top of matplotlib) for clean, modern styling.

```python
import matplotlib.pyplot as plt
import seaborn as sns

# Set a clean visual theme
sns.set_theme(style="whitegrid")

# Create a figure and axis
plt.figure(figsize=(10, 6))

# Plot histogram of Age
sns.histplot(data=df, x='Age', kde=True, bins=30, color='#3498db')

# Add titles and labels
plt.title('Distribution of Passenger Ages on the Titanic', fontsize=16, fontweight='bold', pad=15)
plt.xlabel('Age (Years)', fontsize=12)
plt.ylabel('Count', fontsize=12)

# Show/save the plot
plt.tight_layout()
plt.show()
```

---

## 🚀 Step 5: Submission & Best Practices

Once you finish your notebook:
1. **Clean up cells:** Run your notebook from top to bottom (Kernel ➡️ Restart & Run All) to make sure there are no execution order errors.
2. **Add documentation:** Write markdown cells explaining *why* you are making certain decisions and *what* your findings are.
3. **Submit/Share:**
   - Commit and push your notebook (`.ipynb`) and files to a GitHub repository.
   - Alternatively, you can upload your notebook directly to a Kaggle Notebook (Kernel) and make it public.
