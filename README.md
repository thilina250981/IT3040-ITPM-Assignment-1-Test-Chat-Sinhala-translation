# IT3040-ITPM-Assignment-1-Test-Chat-Sinhala-translation
This repository contains an end-to-end test automation project built with Playwright. It includes test scripts, configuration files, and a README with instructions to install dependencies and run the tests

# Playwright Test Automation – Singlish to Sinhala Transliteration

## 📌 Overview

This project is developed as part of the **IT3040 – ITPM Assignment 1**.
It evaluates the accuracy of the **Singlish to Sinhala transliteration** feature in the Pixelssuite Chat Translator.

The project includes automated test scripts built using **Playwright (Python)** to identify incorrect transliterations based on predefined test cases.

## 🎯 Objective

* Test how accurately chat-style Singlish input is converted into Sinhala
* Identify failure scenarios across different input types
* Automate test execution and record results in an Excel sheet

## 🛠️ Requirements

Make sure you have the following installed:

* Python (3.8 or higher)
* Internet connection

## 📦 Installation (One-Time Setup)

Open Command Prompt and navigate to the project directory:

```bash
cd D:\test_automation
```

Run the following commands:

pip install -U pip
pip install playwright openpyxl
playwright install

## ▶️ Running the Automation Script

From the same directory (`D:\test_automation`), run:

python test_automation.py --excel "test_automation/IT23287990 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator" --wait-ms 5000 --type-delay-ms 80 --slow-mo-ms 200 --save-every 1 --keep-open

```

## ⚙️ Parameter Explanation

* `--excel` → Path to the Excel file containing test cases
* `--url` → Target application URL
* `--wait-ms` → Wait time after actions (milliseconds)
* `--type-delay-ms` → Delay between typing characters
* `--slow-mo-ms` → Slows down execution for visibility
* `--save-every` → Saves results after each test case
* `--keep-open` → Keeps browser open after execution

## 📊 Output

* Test results are automatically recorded in the Excel file:
  **“IT23287990 - Test cases.xlsx”**

## 📁 Project Structure

```
test_automation/
│
├── test_automation.py
├── IT23287990 - Test cases.xlsx
├── README.md
└── (other Playwright-related files)
```

## ⚠️ Notes

* Ensure the Excel file name and path are correct
* Do not rename the Excel file after updating the script
* The repository must be **public** for evaluation

## 👤 Author

T Gunasekara
IT23287990

IT23287990
