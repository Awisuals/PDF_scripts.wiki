# PDF Text Extraction and Manipulation Tool Wiki

## Overview
This tool automates the extraction and manipulation of text from PDF documents. It leverages powerful libraries to extract text and applies a series of regular expressions for text cleanup and formatting.

## Features
- Extracts text from PDF documents using the `pdfminer` library.
- Applies regular expressions to manipulate and format the extracted text.
- Supports outputting the manipulated text to a text file.

## Requirements
- Python 3.x
- `pdfminer` library for text extraction
- `TextBlob` library (optional, based on the snippet provided)
- `re` module for regular expressions

## Usage
1. Ensure Python 3.x, `pdfminer`, and optionally `TextBlob` are installed.
2. Use the `extract_text_from_pdf` function to extract text from a PDF file.
3. Apply text manipulation with the `manipulate_text` function.
4. Output the final text to a file using `output_to_txt_file`.

Example command:
```python
from PDF_extract_txt import organize_and_output_final_text
organize_and_output_final_text('input_pdf_path.pdf', 'output_text_path.txt')
```
Or run the script in IDE.

## Example
Given a PDF document, the tool extracts text and applies specified formatting rules, such as adding line breaks or replacing sequences of dots with semicolons.

## Troubleshooting
- Ensure all dependencies are installed and up-to-date.
- Verify paths to input PDFs and output files are correct.

## Author
- Name: Antero Voutilainen
- Contact: antero.vouti@outlook.com

## License
See License file.