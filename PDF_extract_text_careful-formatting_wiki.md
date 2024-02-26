# PDF Text Extraction and Formatting Tool Wiki

## Overview
This tool is designed to extract text from PDF files and apply careful formatting rules. It is particularly useful for processing documents to identify titles, page numbers, and apply specific formatting preferences.

## Features
- Extracts text from each page of a PDF file.
- Applies custom formatting rules to text lines, including title and page number extraction.
- Utilizes the PyMuPDF (fitz) library for efficient PDF manipulation.

## Requirements
- Python 3.x
- PyMuPDF (fitz) library

## Usage
1. Ensure Python 3.x and PyMuPDF are installed in your environment.
2. Call the `extract_and_format_text` function with the path to the PDF file as its argument.

Example usage in Python:
```python
from PDF_extract_text_careful-formatting import extract_and_format_text
extract_and_format_text('path/to/your/document.pdf')
```

Or run the script in IDE.

## Example
Given a PDF with lines like:
```
Chapter 1: Introduction... 1
```
The script will format it to:
```
Chapter 1: Introduction 1
```

## Troubleshooting
- Make sure the PyMuPDF library is correctly installed and up-to-date.
- Verify the path to the PDF file is correct and accessible.

## Author
- Name: Antero Voutilainen
- Contact: antero.vouti@outlook.com

## License
See License file.