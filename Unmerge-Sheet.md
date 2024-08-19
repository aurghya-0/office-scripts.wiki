## Excel Cell Unmerging and Data Filling Script

### Overview

This script automates the process of unmerging cells in Excel files and filling in the resulting empty cells with the appropriate data. It processes all `.xlsx` files in a specified directory, unmerges any merged cells, and then forward-fills the resulting blank cells with the preceding data. The modified files are saved in a separate folder within the same directory.

### Features

- **Batch Processing**: Automatically processes all Excel files (`.xlsx`) within a specified directory.
- **Unmerging Cells**: Unmerges any merged cells in the Excel files.
- **Data Filling**: Forward-fills empty cells that result from unmerging, ensuring data consistency.
- **Organized Output**: Saves the modified Excel files in a dedicated `modified` folder within the specified directory.

### Input

- **Excel Files**: The script expects all the `.xlsx` files to be located in a specified directory. These files may contain merged cells that need to be unmerged and filled.

### Output

- **Modified Excel Files**: The script creates a `modified` folder within the input directory and saves the processed Excel files there. The modified files have the same names as the original files.

### Usage

#### Step 1: Prepare the Directory

- Place all the `.xlsx` files that you want to process in a designated directory (e.g., `excel/`).

#### Step 2: Execute the Script

- Run the script in a Python environment. The script will:
  1. Scan the specified directory for `.xlsx` files.
  2. Unmerge any merged cells in these files.
  3. Forward-fill any resulting empty cells.
  4. Save the modified files in a new `modified` folder within the same directory.

### Example Directory Structure

Before running the script:

```
/excel
    |-- file1.xlsx
    |-- file2.xlsx
```

After running the script:

```
/excel
    |-- file1.xlsx
    |-- file2.xlsx
    /modified
        |-- file1.xlsx
        |-- file2.xlsx
```

### Example Execution

```bash
python script_name.py
```

### Dependencies

- Python 3.x
- Pandas
- Openpyxl (implicitly used by Pandas when working with Excel files)

### Installation

To install the required dependencies, run the following command:

```bash
pip install pandas
```

### Error Handling

- Ensure that the input directory exists and contains `.xlsx` files before running the script. The script will automatically create a `modified` folder if it does not exist.

### Folder Structure

- **Input Directory**: The directory containing the original `.xlsx` files (e.g., `excel/`).
- **Output Directory**: A `modified` folder is created within the input directory to store the processed files.

### License

This script is provided under the MIT License.
