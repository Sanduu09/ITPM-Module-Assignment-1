# IT23606524 – IT3040 Assignment 1

## Project Title
Automated Testing for Singlish to Sinhala Transliteration System

## Repository


---

## Project Structure

IT3040_Assignment_1/

- test_automation.py           → Playwright automation script  
- Assignment 1 - Test cases.xlsx → Excel file with test cases & results  
- requirements.txt             → Python dependencies  
- README.md                    → Project documentation  

---

## Technologies Used

- Python  
- Playwright (UI Automation)  
- OpenPyXL (Excel handling)  

---

## Setup Instructions

### 1. Open project folder in terminal

### 2. (Optional) Activate virtual environment

### 3. Install dependencies
pip install -r requirements.txt
python -m playwright install

---

## How to Run the Automation
python test_automation.py --excel "Assignment 1 - Test cases.xlsx" --url "https://www.pixelssuite.com/chat-translator
"

---

## Output

- The script automatically updates the Excel file  
- The following columns are filled:
  - Actual output  
  - Status (PASS / FAIL)  

---

## Test Case Details

- Total Test Cases: 50  
- Test Type: Negative Testing  

### Covered Scenarios:
- Singlish variations  
- Mixed English + Singlish inputs  
- Emojis and symbols  
- Numbers, dates, and currency  
- Slang and casual language  
- Platform names and digital terms  

---

## Important Notes

- The system uses strict comparison  
- Even small differences (spacing, spelling) result in FAIL  
- Many FAIL results are expected because:
  - Transliteration inconsistencies  
  - Complex mixed-language inputs  
  - Limitations of the system  

---

## Student Information

- Student ID: IT23606524 
- Module: IT3040  
- Assignment: Assignment 1 (Option 1)  

---

## Final Status

✔ Automation script successfully executed  
✔ Excel file updated with results  
✔ All required test cases covered  

---

## Submission Notes

- Virtual environment (venv) is excluded  
- Repository is public and accessible  
- All required files are included  