# PDF Create Outline Tool Wiki

## Overview
This tool is designed for creating PDF outlines (bookmarks) by accurately parsing a text file that lists bookmarks, their target page numbers, and indentation levels. It provides a convenient way to enhance PDF navigation and organization.

## Features
- Parses bookmark information from a text file.
- Supports indentation levels for hierarchical bookmark structure.
- Adjusts page numbers based on a given offset.
- Adds parsed bookmarks to a PDF file using the PyMuPDF library.

## Requirements
- Python 3.x
- PyMuPDF (fitz) library
- argparse module (for command-line interface)

## Usage
1. Ensure you have Python 3.x and the PyMuPDF library installed.
2. Prepare a text file with your bookmarks formatted as follows: each line represents a bookmark with its page number and title, separated by indentation levels for hierarchy.
3. Run the script from the command line with the required arguments: the path to the PDF file, the path to the bookmarks text file, and an optional page adjustment value.

Example command:
```
python PDF_create_outline_accurate.py -pdf your_pdf_file.pdf -bookmarks your_bookmarks.txt -adjust 1
```

## Example
Text file format:
```
Introduction;1
    Chapter 1: Getting Started;2
        Overview;3
        Installation;4
    Chapter 2: Advanced Topics;5
        Deep Dive;6
```

## Troubleshooting
- Ensure the text file is correctly formatted with the proper indentation.
- Check that the PyMuPDF library is installed and up-to-date.
- Verify the PDF and text file paths are correct.

## Author
- Name: Antero Voutilainen
- Contact: antero.vouti@outlook.com

## License
See License file.
