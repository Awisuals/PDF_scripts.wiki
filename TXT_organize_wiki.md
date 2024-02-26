# TXT File Organizer Tool Wiki

## Overview
This tool is designed to read, organize, and output text from a .txt file based on numerical values following semicolons in each line. It offers an efficient way to sort and manage text data that adheres to a specific format, making it valuable for preparing lists or data entries for further processing or analysis.

## Features
- Filters lines based on the presence of numbers after semicolons.
- Organizes lines by numerical order based on the numbers found after semicolons.
- Outputs the organized content to a new .txt file or overwrites the original file.

## Requirements
- Python 3.x
- The `re` module for regular expressions (included in the standard Python library)

## Usage
1. Ensure Python 3.x is installed.
2. Place the script in a directory with access to the target .txt files.
3. Run the script from the command line or another Python environment, specifying the input and output file paths.

Example usage in Python:
```python
from TXT_organize import organize_and_output_final_text
input_path = 'path/to/input_file.txt'
output_path = 'path/to/output_file.txt'
organize_and_output_final_text(input_path, output_path)
```

## Example
Given an input .txt file with lines like:
```
Item 1; 3
Item 2; 1
Item 3; 2
```
The output file will be organized as:
```
Item 2; 1
Item 3; 2
Item 1; 3
```

## Troubleshooting
- Verify the input and output paths are correct and accessible.
- Ensure the input file follows the expected format with numbers after semicolons.

## Author
- Name: Antero Voutilainen
- Contact: antero.vouti@outlook.com

## License
See License file.