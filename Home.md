
# Qris Description

Qris is a command line program for processing files written in a specific format to create `.ris` files suitable for import into EndNote. Input files may be in the form of either `.docx` files or `.txt` files. These files should contain citation sources and quotes written in the format described on the [Qris Input and Output Format](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats) wiki page.

# Qris Releases

A Windows executable is included in [Releases](https://github.com/paralogismos/qris/releases) for convenience. Check the [Latest Release](https://github.com/paralogismos/qris/releases/latest).

For detailed information about installation see the [Installation](https://github.com/paralogismos/qris/wiki/Installation) wiki page.

# Qris Basic Usage

See the [Qris Command Line Flags](https://github.com/paralogismos/qris/wiki/Qris-Command-Line-Flags) wiki page for a more complete description of command line functionality.

## Processing a Single File

From the command line, navigate to a folder containing a `.docx` or `.txt` file to be processed. Then run Qris:

```none
$ qris -f myFile.docx
```

Qris will create two new files: `myFile_DISCARD.txt` and `myFile_PARSED.ris`. The `_PARSED.ris` file is intended for importing into EndNote, and the `_DISCARD.txt` file should contain any malformed or extraneous lines from the input file `myFile.docx` which were not written to the output file.

## Processing Multiple Files

From the command line, navigate to a folder containing multiple `.docx` files or `.txt` files to be processed. Then run Qris:

```none
$ qris -b .
```

Qris will create two new files for each input file: `_DISCARD.txt` and `_PARSED.ris` files as described above.
