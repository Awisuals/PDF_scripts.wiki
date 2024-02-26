# PDF Scaler Tool Wiki

## Overview
This tool scales the content of PDF files to a specified size in millimeters, offering a precise way to adjust PDF documents to fit specific dimensions. It leverages the PyMuPDF library to accurately manipulate and save the scaled PDFs.

## Features
- Scales PDF content to specified dimensions in millimeters.
- Supports conversion between millimeters and points for accurate scaling.
- Automatically replaces the original PDF with the scaled version, if desired.

## Requirements
- Python 3.x
- PyMuPDF (fitz) library
- argparse for command-line argument processing
- sys and os for system and file operations

## Usage
1. Ensure Python 3.x and PyMuPDF are installed.
2. Run the script with arguments specifying the source PDF path, target width and height in millimeters, and the output PDF path.

Example command:
```bash
python PDF_scaler_mm.py [-h] (-f FILE | -d DIRECTORY) [--replace] width height
```

Scale PDF content to a new size.

positional arguments:
  width                 Target width in millimeters.
  height                Target height in millimeters.

options:
  -h, --help            show this help message and exit
  -f FILE, --file FILE  Path to a single PDF file to be processed.
  -d DIRECTORY, --directory DIRECTORY
                        Path to a directory to process all PDF files within.
  --replace             Delete the original PDF and replace it with the new file.

## Example
To scale a PDF to A4 size, you would specify the target width as 210 mm and the height as 297 mm. The script adjusts the PDF content to fit these dimensions.

## Troubleshooting
- Make sure all dependencies are correctly installed.
- Verify the paths to the source and output PDF files are correct.
- Ensure the specified dimensions are positive numbers.

## Author
- Name: Antero Voutilainen
- Contact: antero.vouti@outlook.com

## License
See License file.