# Student Exam Eligibility Script

Link to program - [eligibility_check.py](https://github.com/aurghya-0/office-scripts/blob/main/eligibility_check.py)

## Overview

This script is designed to generate a student exam eligibility report in Excel format based on attendance data. The script reads a CSV file containing student attendance information, applies specific eligibility criteria, and outputs the results into a well-formatted Excel file. The report includes details on each student's eligibility to sit for exams in their respective courses.

## Features

- **Course Filtering**: Excludes courses with "PRACTICAL" or "LECTURE" tags from the analysis.
- **Eligibility Logic**:
  - Students enrolled in any of the designated "Project" courses are automatically eligible for all courses.
  - Students with overall attendance greater than or equal to 75% are eligible for all courses.
  - Students with course-specific attendance greater than or equal to 75% are eligible for that specific course.
  - Otherwise, students are marked as "Not allowed" for the course.
- **Excel Report Generation**:
  - Merges cells for student names, overall attendance, and eligibility status where applicable.
  - Formats and aligns the cells to improve readability.

## Input

- **CSV File**: The script expects a CSV file named `CSE.csv` with the following columns:
  - `Student`: Name of the student.
  - `Registration Id`: Student's registration ID.
  - `Batch Year`: The year the student batch is assigned.
  - `Programme Section`: The section of the program.
  - `Course`: Name of the course.
  - `Present`: Percentage of attendance for the course.
  - `Overall Present`: Overall attendance percentage across all courses.

## Output

- **Excel File**: The script generates an Excel file named `student_exam_eligibility.xlsx` with the following columns:
  - `student_name`: Name of the student.
  - `registration_id`: Student's registration ID.
  - `batch_year`: The year the student batch is assigned.
  - `programme_section`: The section of the program.
  - `course_name`: Name of the course.
  - `attendance_percentage`: Percentage of attendance for the course.
  - `overall_attendance`: Overall attendance percentage across all courses.
  - `eligibility`: Indicates if the student is allowed to sit for the exam in the course.

## Project Courses

The script considers the following courses as "Project" courses:

- `Basic Internship [CSE(INT)301]  [PROJECT]`
- `Intermediate Internship [CSE(INT)501]  [PROJECT]`
- `Advanced Internship [CSE(INT)701]  [PROJECT]`

## Usage

1. **Prepare Input Data**: Ensure the input CSV file (`CSE.csv`) is formatted correctly with the necessary columns.
2. **Run the Script**: Execute the script in a Python environment where `pandas` and `openpyxl` libraries are installed.
3. **Check the Output**: The Excel file (`student_exam_eligibility.xlsx`) will be generated in the same directory as the script. Open this file to review the student eligibility report.

## Dependencies

- Python 3.x
- Pandas
- Openpyxl

## Installation

To install the required dependencies, run the following command:

```bash
pip install pandas openpyxl
```

## License

This script is provided under the MIT License.
