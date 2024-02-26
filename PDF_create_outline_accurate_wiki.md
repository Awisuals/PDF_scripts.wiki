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

```bash
python PDF_create_outline_accurate.py [-h] [-r] [-ap ADJUST_PAGE] text_file_path pdf_file_path output_pdf_path
```
Add bookmarks to a PDF file based on a text file.

positional arguments:
> text_file_path        
>> - Path to the text file containing bookmarks and page numbers.
> pdf_file_path         
>> - Path to the PDF file to which bookmarks will be added.
> output_pdf_path       
>> - Path to save the modified PDF file with bookmarks.

options:
> -h, --help            
>> - show this help message and exit
> -r, --replace         
>> - Replace the original file and rename the new file to the original name
> -ap ADJUST_PAGE, --adjust_page ADJUST_PAGE
>> - Adjust the placing of the outline based on pdf paging.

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
