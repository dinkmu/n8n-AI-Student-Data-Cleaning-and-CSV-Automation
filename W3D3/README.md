# AI-Powered Student Data Cleaning and CSV Automation using n8n

## Project Overview

This project automates student enrollment data cleaning and validation using **n8n, Basic LLM Chain, and JavaScript**.

The workflow uses an AI language model to identify and correct inconsistent student information, standardize data formats, validate records, and convert the cleaned data into a CSV file.

The automation reduces manual data-entry errors and makes student records easier to manage.

## Technologies Used

- **n8n** – Workflow automation
- **Basic LLM Chain** – AI-powered data cleaning
- **JavaScript** – JSON parsing and data processing
- **Convert to File** – CSV generation
- **JSON** – Structured data format

## Project Workflow

1. **Input student data**
   - Receive multiple student enrollment records.
   - Process approximately 50 student records.

2. **Basic LLM Chain**
   - Clean and standardize student information.
   - Correct common email formatting errors where the intended address is clear.
   - Validate phone numbers.
   - Standardize course names and fee status.
   - Convert dates into a standard format.

3. **JavaScript Code node**
   - Parse AI-generated JSON strings.
   - Convert text output into structured JSON objects.
   - Process multiple student records.
   - Prepare data for CSV conversion.

4. **Convert to File**
   - Convert cleaned JSON records into CSV format.
   - Generate a downloadable student data file.

## Data Cleaning Rules

| Field | Cleaning rule |
|---|---|
| Student_ID | Preserve the original ID |
| Name | Convert to Title Case |
| Email | Correct common formatting errors where possible and validate |
| Phone | Accept numbers containing at least 6 digits |
| Course | Standardize to Python, Machine Learning, or Data Science |
| Fee_Paid | Convert Yes/No values into Boolean `true`/`false` |
| City | Convert to Title Case |
| Enrolled_Date | Convert to `YYYY-MM-DD` |

### Email correction examples

- `senthilgmail.com` → `senthil@gmail.com`
- `senthilk@gmail` → `senthilk@gmail.com`
- `manojyahoo.com` → `manoj@yahoo.com`

Uncorrectable email addresses are marked as `INVALID_EMAIL`. Email corrections should be reviewed when the intended address is ambiguous.

### Phone validation examples

- `9876543210` → Valid
- `747474` → Valid
- `12345` → `INVALID_PHONE`
- Missing phone number → `INVALID_PHONE`

This rule checks the number of digits only; it does not verify that a phone number is active or assigned.

### Date conversion examples

- `08-05-2025` → `2025-05-08`
- `05-03-2025` → `2025-03-05`
- `10-06-2025` → `2025-06-10`

The examples above assume the input date format is `DD-MM-YYYY`.

## Sample Input

```json
{
  "Student_ID": "STU1023",
  "Name": "prasanth j",
  "Email": "prasanthj@gmail.com",
  "Phone": "7474747474",
  "Course": "python",
  "Fee_Paid": "yes",
  "City": "madurai",
  "Enrolled_Date": "05-03-2025"
}
```

## Sample Cleaned Output

```json
{
  "Student_ID": "STU1023",
  "Name": "Prasanth J",
  "Email": "prasanthj@gmail.com",
  "Phone": "7474747474",
  "Course": "Python",
  "Fee_Paid": true,
  "City": "Madurai",
  "Enrolled_Date": "2025-03-05"
}
```

## Expected Output

The final CSV file contains structured student records with standardized fields.

Example filename: `students.csv`

The CSV can be opened using Microsoft Excel, Google Sheets, or other spreadsheet applications.

## How to Run

1. Open your n8n instance.
2. Create a new workflow.
3. Add your student data as input.
4. Connect a Basic LLM Chain node.
5. Configure the AI prompt with the data-cleaning rules.
6. Connect a JavaScript Code node to parse the AI output.
7. Add a Convert to File node.
8. Select **Convert to CSV**.
9. Execute the workflow.
10. Download the generated CSV file.

## Key Benefits

- Automates student data cleaning.
- Reduces manual data processing.
- Corrects common email formatting mistakes.
- Validates phone-number length.
- Standardizes student enrollment information.
- Converts AI-generated text into structured JSON.
- Generates CSV files automatically.
- Processes multiple student records in one workflow.

## Future Improvements

- Integrate Google Sheets for automatic data storage.
- Add duplicate student ID detection.
- Improve email validation and correction.
- Add country-aware phone number validation.
- Generate student enrollment reports automatically.
- Connect a database for long-term storage.

## Author

**Manoj K**

## Project Type

AI Automation | Data Cleaning | Workflow Automation | n8n | JavaScript

---

*This project demonstrates how AI and workflow automation can simplify student enrollment data management.*
