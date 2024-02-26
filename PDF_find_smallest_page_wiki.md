# PDF Smallest Page Finder Wiki

## Overview
This tool analyzes a PDF document to find the page with the smallest size. It uses the PyPDF2 library to read the document, convert page dimensions from points to millimeters, and identify the page with the smallest area.

## Features
- Reads PDF documents using PyPDF2.
- Converts page dimensions from points to millimeters for accurate measurements.
- Identifies the smallest page based on area calculation.

## Requirements
- Python 3.x
- PyPDF2 library

## Usage
1. Ensure Python 3.x and PyPDF2 are installed.
2. Import and call the `find_smallest_page_size` function with the path to your PDF file as its argument.

Example usage in Python:
```python
from PDF_find_smallest_page import find_smallest_page_size
pdf_path = 'path/to/your/document.pdf'
smallest_page_size = find_smallest_page_size(pdf_path)
print(smallest_page_size)
```
Or run in IDE.

## Example
Given a PDF document with varying page sizes, the script calculates and returns the dimensions of the smallest page in millimeters, for example, `(210.0, 297.0)` for an A4 size page.

## Troubleshooting
- Ensure the PyPDF2 library is correctly installed and up-to-date.
- Verify the path to the PDF file is correct and accessible.

## Author
- Name: Antero Voutilainen
- Contact: antero.vouti@outlook.com

## License
See License file.