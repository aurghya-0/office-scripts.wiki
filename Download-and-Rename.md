## Automated File Download and Renaming Script

### Overview

This script is designed to automate the process of downloading and renaming files from Google Drive. It uses a CSV file as input, which contains the links to the files on Google Drive along with the desired new names. The script fetches each file, renames it according to the specified format, and saves it in a designated folder on the local machine.

### Features

- **Google Drive Authentication**: The script utilizes Google OAuth 2.0 to authenticate and connect to Google Drive.
- **Automated File Downloading**: It downloads files from Google Drive based on file links provided in a CSV file.
- **Custom File Renaming**: The script renames each downloaded file according to a specified pattern, making it easier to organize and identify the files.

### Input

- **CSV File**: The script expects a CSV file (e.g., `CC_CA1.csv`) with the following columns:
  - `Roll`: The roll number of the student.
  - `Name`: The name of the student.
  - `Link`: The Google Drive link to the file.

### Output

- **Renamed Files**: The script saves the downloaded files in a folder named `CC_CA1` (or any other specified folder), with names formatted as:
  - `Roll - Name.extension`
  - Example: `1234 - John Doe.pdf`

### Usage

#### Step 1: Prepare the Input CSV File

- Ensure the CSV file (`CC_CA1.csv`) contains the correct data with columns for `Roll`, `Name`, and `Link`.
- Example CSV content:
  ```csv
  Roll,Name,Link
  1234,John Doe,https://drive.google.com/file/d/1A2B3C4D5E6F7/view?usp=sharing
  5678,Jane Smith,https://drive.google.com/file/d/7H8I9J0K1L2M3/view?usp=sharing
  ```

#### Step 2: Authenticate Google Drive

- When the script is executed, it will prompt you to authenticate with Google Drive using OAuth 2.0. This step ensures that the script has access to your Google Drive files.

#### Step 3: Execute the Script

- Run the script in a Python environment where `pydrive` and `pandas` libraries are installed.
- The script will:
  1. Authenticate your Google Drive account.
  2. Download each file specified in the CSV.
  3. Rename the files according to the `Roll - Name` pattern.
  4. Save the files in the `CC_CA1` directory.

### Example Execution

```bash
python script_name.py
```

### Dependencies

- Python 3.x
- PyDrive
- Pandas

### Installation

To install the required dependencies, run the following commands:

```bash
pip install pydrive pandas
```

### Error Handling

- If a file download fails, the script will print an error message and continue to the next file. Ensure that the links in the CSV are correct and accessible.

### Folder Structure

- The script saves the downloaded files in a folder named `CC_CA1` by default. This folder will be created in the current working directory if it does not exist.

### License

This script is provided under the MIT License.
