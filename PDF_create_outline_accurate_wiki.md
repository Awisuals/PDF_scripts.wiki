
# PDF Bookmark Adder

## Description
This script allows you to automatically add hierarchical bookmarks to a PDF document. It reads a specially formatted text file containing bookmark names, their target page numbers, and indentation levels to structure the bookmarks hierarchically within the PDF.

## Features
- Parses a text file for bookmarks and associated page numbers.
- Supports hierarchical bookmarks based on indentation.
- Adjusts bookmark page numbers based on a given offset.
- Can replace the original PDF with the modified one or save as a new file.

## Requirements
- Python 3.x
- PyMuPDF (fitz)

## Installation
Ensure Python 3.x is installed on your system. Then, install PyMuPDF using pip:

```bash
pip install PyMuPDF
```

## Usage

### Basic Command
```bash
python PDF_create_outline_accurate.py <text_file_path> <pdf_file_path> <output_pdf_path>
```

### Arguments
- `text_file_path`: Path to the text file containing the bookmarks and page numbers.
- `pdf_file_path`: Path to the PDF file to which bookmarks will be added.
- `output_pdf_path`: Path where the modified PDF file will be saved.
- `-r` or `--replace`: (Optional) Replace the original PDF file with the modified one.
- `-ap` or `--adjust_page`: (Optional) Adjust the placement of bookmarks based on PDF paging. Default is 1.

### Text File Format
The text file should contain one bookmark per line, formatted as follows:
```
Bookmark Name;Page Number
```
Indentation (spaces or tabs) at the beginning of each line indicates the bookmark hierarchy level.

## Example

Given a text file `bookmarks.txt` with the following content:

```
Chapter 1;1
  Section 1.1;2
Chapter 2;5
```

Run the script as follows:

```bash
python PDF_create_outline_accurate.py bookmarks.txt input.pdf output.pdf
```

## Author
- Name: [Your Name]
- Contact: [Your Contact Information]

## License
[Specify the license under which this script is released.]
