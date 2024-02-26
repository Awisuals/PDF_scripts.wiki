
# PDF Keyword Outline Creator

## Overview

The `PDF_create_outline_rough.py` script is a utility tool for enhancing PDF navigability by adding outlines (bookmarks) based on the occurrence of specified keywords within the document. It utilizes the PyMuPDF library to search through the PDF content, identify the pages where each keyword is found, and generate a corresponding outline.

## Features

- **Keyword Search**: Identifies pages containing specified keywords.
- **Outline Creation**: Generates an outline for the PDF, with entries for each found keyword, linking to the respective pages.
- **Customizable Output**: Saves the modified PDF with outlines to a new file, preserving the original document.

## Requirements

- Python 3.x
- PyMuPDF (fitz)

To install PyMuPDF, run:

```bash
pip install PyMuPDF
```

## Usage

1. **Preparing Keyword List**: Create a list of keywords or phrases you want to search within the PDF.

2. **Running the Script**: Use the following command structure to execute the script:

```bash
python PDF_create_outline_rough.py [-h] [-k KEYWORDS [KEYWORDS ...]] [-r] pdf_path output_pdf_path
```

Rough PDF Outline Creator based on Keywords

positional arguments:
  pdf_path              Path to the input PDF file
  output_pdf_path       Path to the output PDF file with outlines

options:
  -h, --help            show this help message and exit
  -k KEYWORDS [KEYWORDS ...], --keywords KEYWORDS [KEYWORDS ...]
                        Keywords to search for in the PDF
  -r, --replace         Replace the original file and rename the new file to the original name

- `pdf_path`: Path to the source PDF file.
- `keywords`: Comma-separated list of keywords to search for in the PDF.
- `output_pdf_path`: Path where the modified PDF, with outlines added, will be saved.
- `--replace` (optional): Flag to replace the original PDF with the modified version.

## Example

```bash
python PDF_create_outline_rough.py --pdf_path "input.pdf" --keywords "Introduction,Chapter 1,Conclusion" --output_pdf_path "output.pdf"
```

This command searches for the keywords "Introduction", "Chapter 1", and "Conclusion" in `input.pdf`, adds an outline entry for each keyword found, and saves the modified document as `output.pdf`.

## Troubleshooting

- Ensure all paths and filenames are correctly specified.
- Keywords are case-insensitive but must match the exact phrases in the PDF.

## Author
- Name: Antero Voutilainen
- Contact: antero.vouti@outlook.com

## License
See License file.
