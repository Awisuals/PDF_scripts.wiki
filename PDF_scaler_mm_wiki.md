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
python PDF_scaler_mm.py --source_pdf_path "source.pdf" --target_width_mm 210 --target_height_mm 297 --output_pdf_path "scaled.pdf"
```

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