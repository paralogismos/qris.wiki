
# Qris Description

Qris is a command line program for processing files written in a specific format to create `.ris` files suitable for import into [EndNote](https://support.clarivate.com/Endnote/). Input files may be in the form of either `.docx` files or `.txt` files. These files should contain citation sources and quotes written in the format described on the [Qris Input and Output Format](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats) wiki page.

# Qris Releases

A Windows executable is included in [Releases](https://github.com/paralogismos/qris/releases) for convenience. Check the [Latest Release](https://github.com/paralogismos/qris/releases/latest) page.

For detailed information about installation see the [Installation](https://github.com/paralogismos/qris/wiki/Installation) wiki page.

# Qris Basic Usage

See the [Qris Command Line Flags](https://github.com/paralogismos/qris/wiki/Qris-Command-Line-Flags) wiki page for a more complete description of command line functionality.

## Processing a Single File

From the command line, navigate to a directory containing a `.docx` or `.txt` file to be processed. Then run Qris:

```none
$ qris -f myFile.docx
```

Qris will create a `myFile_PARSED.ris` file intended for importing into EndNote. A second file, `myFile_DISCARD.txt`, is also created if the `myFile.docx` input file contains any malformed or extraneous lines which Qris could not parse, or if it contains any explicit [Discard Lines](https://github.com/paralogismos/qris/wiki/Qris-Input-and-Output-Formats#discard-lines).

## Processing Multiple Files

From the command line, navigate to a directory containing multiple `.docx` files or `.txt` files to be processed. Then run Qris:

```none
$ qris -b .
```

Qris will create new output files as described above for each input file in the directory.
