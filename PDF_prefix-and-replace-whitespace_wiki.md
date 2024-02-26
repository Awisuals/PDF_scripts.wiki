# PDF Prefix and Replace Whitespace Tool Wiki

## Overview
This tool automates the process of renaming PDF files in a specified folder by adding a prefix to each file name and replacing any whitespaces with underscores. It streamlines file organization and ensures consistency in file naming conventions.

## Features
- Adds a specified prefix to the names of all PDF files in a folder.
- Replaces whitespaces in file names with underscores for better file name consistency.
- Works with any directory containing PDF files.

## Requirements
- Python 3.x
- The `os` module (included in the standard Python library)
- The `argparse` module (for command-line argument processing)

## Usage
1. Ensure Python 3.x is installed on your system.
2. Place the script in a directory of your choice.
3. Run the script from the command line, specifying the folder path containing the PDF files and the desired prefix. For example:
```bash
python PDF_prefix-and-replace-whitespace.py [-h] folder_path prefix
```

Rename all PDFs in a folder with a specified prefix and replace spaces with underscores.

positional arguments:

> folder_path  
>> Path to the folder containing the PDF files.

> prefix       
>> Prefix to add to the PDF files. Should be of the form ''myPrefix_''.

options:

>-h, --help
>>show this help message and exit

## Example
Before running the script:
```
my document.pdf
another file.pdf
```
After running the script with the prefix "new_":
```
new_my_document.pdf
new_another_file.pdf
```

## Troubleshooting
- Ensure the folder path provided to the script is correct and accessible.
- Verify that the script has permission to modify files in the specified folder.

## Author
- Name: Antero Voutilainen
- Contact: antero.vouti@outlook.com

## License
See License file.