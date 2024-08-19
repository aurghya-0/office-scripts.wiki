## Random Attendance and Marks Generator Script

### Overview

This script is designed to generate random attendance records and marks for a group of students. It creates a CSV file containing the attendance data and generates a list of random marks. The attendance is marked as 'P' (Present) or 'A' (Absent) for a specified number of students over a number of days, while the marks are generated within a specified range.

### Features

- **Random Attendance Generation**:
  - Generates random attendance data for a given number of students over a specified number of days.
  - Attendance is recorded as 'P' (Present) or 'A' (Absent) with customizable probabilities.
- **Random Marks Generation**:
  - Generates random marks for a specified number of students within a given range.
  - Marks are randomly assigned between the specified minimum and maximum values.
- **CSV Output**:
  - The attendance data is saved in a CSV file named `attendance.csv`.

### Input

- **Number of Students**: The total number of students for whom attendance and marks will be generated.
- **Number of Days**: The number of days over which the attendance is recorded.
- **Marks Range**: The minimum and maximum values for the marks.

### Output

- **Attendance CSV**: A CSV file named `attendance.csv` is generated, containing the attendance records for each student over the specified number of days.
- **Random Marks List**: A list of random marks generated for the specified number of students.

### Usage

#### Step 1: Generate Random Attendance

- Call the `generate_random_attendance(n_students, n_days)` function to generate the attendance data.
  - `n_students`: The number of students (e.g., 30).
  - `n_days`: The number of days (e.g., 10).
- The function generates a CSV file `attendance.csv` with the attendance data.

#### Step 2: Generate Random Marks

- Call the `generate_random_marks(n_students, marks_max, marks_min)` function to generate the marks.
  - `n_students`: The number of students (e.g., 30).
  - `marks_max`: The maximum possible mark (e.g., 24).
  - `marks_min`: The minimum possible mark (e.g., 21).
- The function returns a list of randomly generated marks within the specified range.

### Example Execution

```python
if __name__ == "__main__":
    generated_marks = generate_random_marks(30, 24, 21)
    print(generated_marks)
```

### Example Output

- **Attendance CSV (`attendance.csv`)**:
  ```csv
  0,P,P,A,P,P,A,P,P,P,P
  1,P,P,P,P,P,P,A,P,P,P
  2,A,A,P,P,P,A,P,A,P,P
  ...
  ```
- **Marks List**:
  ```python
  [22, 23, 21, 24, 22, 23, 21, ...]
  ```

### Dependencies

- Python 3.x
- Pandas
- NumPy

### Installation

To install the required dependencies, run the following command:

```bash
pip install pandas numpy
```

### Error Handling

- Ensure that the input parameters (e.g., number of students, number of days, marks range) are provided correctly before running the script.

### License

This script is provided under the MIT License.
