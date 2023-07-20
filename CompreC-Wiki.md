# CompreC Wiki

Welcome to the CompreC wiki! CompreC is a powerful command-line utility written in C that allows you to efficiently work with zip archives. It provides a range of options for browsing, extracting, bruteforcing, and manipulating zip files.

## Installation

To start using CompreC, please ensure that you have the 'make' utility installed on your system. Follow these steps to get started:

Clone the repository:
bash
Copy code
   ```shell
git clone https://github.com/Dourin/compreC.git
   ```
Navigate to the project directory:
cd CompreC
Compile the source code using the 'make' command:
go
Copy code
make
Run the executable:
bash
Copy code
./programme.exe [options]

## Usage

CompreC supports the following command-line options:

-h, --help: Display the help message.
-o, --open: Open a zip file for browsing.
-b, --bruteforce: Attempt to bruteforce the password for the zip file.
-d, --dictionary <filename>: Attempt to bruteforce the password using a dictionary file.
-e, --extract <filename>: Extract a specific file from the zip archive.
-i, --include <filename>: Include a file in the zip archive.
Please note that some options may require additional arguments or user input.

## Examples

Here are some examples demonstrating how to use CompreC:

Open a zip file for browsing:
bash
Copy code
./programme.exe -o
Attempt to bruteforce the password for the zip file:
bash
Copy code
   ```shell
./programme.exe -b
Attempt to bruteforce the password using a dictionary file:
bash
Copy code
   ```shell
./programme.exe -d dictionary.txt
   ```
Extract a specific file from the zip archive:
bash
Copy code
   ```shell
./programme.exe -e file.txt
   ```
Include a file in the zip archive:
bash
Copy code
   ```shell
./programme.exe -i file.txt
   ```
Feel free to explore CompreC's various options and leverage its capabilities for efficient zip archive management. If you encounter any issues or have questions, refer to the provided help message using the -h or --help option or consult the documentation for further guidance. Happy zipping!