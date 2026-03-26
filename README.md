# 🏥 Medical Data Cleaning Pipeline

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python](https://img.shields.io/badge/Python-3.8%2B-blue)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Cleaning-green)

An end-to-end Python pipeline for cleaning and normalizing medical transcripts (MTSamples). This project transforms unstructured clinical text into a validated, structured JSONL format, optimized for training NLP (Natural Language Processing) models.

## 🎯 Project Overview
Medical data is notoriously messy. This repository demonstrates a robust Data Quality Engineering approach to handle missing values, normalize text, structure nested data, and validate the final output. 

The entire methodology is thoroughly documented in the accompanying technical manual (compiled in LaTeX).

## 🛠️ Key Features & Transformations
* **Filtering & Selection:** Isolated specific medical specialties (e.g., Surgery) from the raw dataset.
* **Accept/Reject System:** Removed incomplete, noisy, or excessively short medical transcripts.
* **Text Normalization:** Utilized Regex to clean text, handle hidden characters, and format strings.
* **Structural Typing:** Converted flat string keywords into native JSON arrays to prevent CSV-related export issues.
* **Final Validation:** Automated checks to guarantee 0 duplicates and 0 critical null values.

## 📁 Repository Structure
* `surgery_training_clean_dataset.jsonl`: The final, cleaned, and normalized dataset ready for NLP tasks.
* `Data_cleaning_process.ipynb`: The Python source code containing the step-by-step cleaning pipeline.
* `mtsamples.csv`: The original raw dataset.
* Manuale in PDF: The comprehensive technical manual detailing the theory and practice behind this pipeline.

## 📖 Documentation (Italian)
> **Note:** The extensive technical manual, **"Python per il Data Cleaning: teoria e pratica"**, is provided in Italian. 
It explains the fundamental theory of Python for data manipulation and provides a line-by-line breakdown of the practical choices made during this specific clinical data cleaning process.

## 🚀 How to Use

1. Clone the repository:
```bash
git clone [https://github.com/Bernardosalerno/Data-cleaning-and-documentation-process-full-guide.git](https://github.com/Bernardosalerno/Data-cleaning-and-documentation-process-full-guide.git)
```

2. Load the JSONL file using Pandas:
```python
import pandas as pd
df = pd.read_json('surgery_training_clean_dataset.jsonl', lines=True)
print(df.head())
```

## ⚖️ License & Credits
* **Code & Documentation:** This project is licensed under the [MIT License](LICENSE).
* **Data Source:** The original raw data was sourced from [MTSamples](https://mtsamples.com/) and has been processed, filtered, and cleaned specifically for this project.
