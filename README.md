# 🌞 PV Plant Performance Analysis

This repository contains a comprehensive analysis of solar (PV) plant performance data using Python and Jupyter Notebooks.

---

## 🧭 Table of Contents
* [Overview](#overview)
* [Objective](#objective)
* [Dataset Structure](#dataset-structure)
* [Steps Performed](#steps-performed)
* [Output](#output)
* [Additional Feature](#additional-feature)
* [Technologies Used](#technologies-used)
* [Key Insights](#key-insights)
* [Files Included](#files-included)
* [How to Run](#how-to-run)
* [Note](#note)

---


## 📌 Overview
This project processes **solar plant performance data** (PR and GHI) and visualizes the results through an informative chart showing trends, averages, and performance against budget.

The analysis collates data from multiple CSV files across folders and generates:
- A single processed dataset containing **Date**, **GHI**, and **PR**
- A detailed visualization with:
  - Daily PR scatter points color-coded by GHI
  - 30-day moving average line
  - Budget line decreasing annually by 0.8%
  - Performance statistics (7-day, 30-day, 60-day averages)

---

## 🎯 Objective
To build a clean, reproducible pipeline that:
1. **Processes** raw PR and GHI data into one unified dataset.
2. **Visualizes** the data with key trends and budget performance indicators.

---

## 📂 Dataset Structure
The dataset is organized into directories by **parameter** and **year-month**:

```plaintext
PR/
└── 2023-01/
    ├── 2023-01-01_PR.csv
    └── 2023-01-06_PR.csv

GHI/
└── 2023-01/
    ├── 2023-01-01_GHI.csv
    └── 2023-01-06_GHI.csv

```


---

## ⚙️ Steps Performed
### 1. Data Processing
- Read all PR and GHI CSV files.
- Extract and merge into a single DataFrame.
- Output CSV contains:
  - **Date**
  - **GHI**
  - **PR**

✅ Final file: `processed_data.csv` (982 rows)

### 2. Visualization
Generated a graph with:
- **Scatter points** for daily PR (colored by GHI range)
  - GHI < 2: Navy Blue  
  - 2 ≤ GHI < 4: Light Blue  
  - 4 ≤ GHI < 6: Orange  
  - GHI ≥ 6: Brown
- **Red line:** 30-day moving average of PR  
- **Dark green line:** Budget line (starts at 73.9 and decreases by 0.8% yearly)
- **Performance stats box:** average PR over last 7, 30, 60 days, etc.

---

## 📈 Output
The output includes:
- `processed_data.csv`
- Generated visualization graph (e.g. `pr_ghi_visualization.png`)

---

## 🚀 Additional Feature
The script can accept **start** and **end date** arguments to filter data dynamically:
```python
generate_graph(start_date="2024-01-01", end_date="2024-06-30")

```

## 🧰 Technologies Used
- **Python**  
- **Pandas**  
- **Matplotlib**  
- **NumPy**  
- **Datetime**

---

## 🧠 Key Insights
- Automates yearly budget line computation  
- Tracks moving average for trend detection  
- Visualizes solar performance health over time  

---

## 📜 Files Included
- `PV_Data_Analysis.ipynb` – Jupyter notebook with full code  
- `processed_data.csv` – Combined data  
- `pr_ghi_visualization.png` – Output visualization  

---

## ▶️ How to Run

Follow these steps to set up the environment and run the analysis:

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/your-username/PV-Plant-Performance-Analysis.git](https://github.com/your-username/PV-Plant-Performance-Analysis.git)
    cd PV-Plant-Performance-Analysis
    ```

2.  **Install required libraries:**
    ```bash
    pip install pandas matplotlib numpy
    ```

3.  **Open the Jupyter Notebook:**
    ```bash
    jupyter notebook PV_Data_Analysis.ipynb
    ```

4.  Run all cells within the notebook (`PV_Data_Analysis.ipynb`) to generate the processed CSV and visualization.

---

## 💡 Note

This is part of a Take-Home Assessment on solar plant performance analysis.
