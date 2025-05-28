```none
$ qris -help
Usage of qris:
  -b string
    	Path to a directory containing files to be parsed, absolute or relative.
  -config string
    	p, path: Show path to configuration file.
    	r, rm, remove: Remove configuration file.
  -d string
    	Set the current working directory.
  -datestamp
    	Include AD datestamp field. (default true)
  -enc string
    	Output encoding.
    	One of 'ascii', 'ansi', 'utf8', or 'utf16' (default "ansi")
  -f string
    	Path to a file to be parsed, absolute or relative.
  -linend string
    	Line ending for output.
    	One of 'lf', 'crlf', or 'platform'. (default "platform")
  -volume
    	Include VL volume field.
```

Qris always displays its version number and the current working directory when the `qris` command is invoked. If no working directory has been explicitly specified, and if there is no working directory saved in the user's configuration file, Qris uses the current working directory assigned to the user's terminal window.

# Qris Flags

## `-h`, `-help`

Show the above help message.

## `-b <directory-path>`

The `-b` flag instructs Qris to process all valid input files in the specified directory. This path may be absolute or relative to the current working directory.

Note that Qris will only process files which have either `.txt` or `.docx` extensions. Qris will also ignore any discard files that may have been created during previous processing.

The `-b` flag can also accept a `.` argument. This tells Qris to process all valid input files in the current working directory.

### Examples

This will process all files in the directory `myBatchDirectory` under the current working directory:

```none
$ qris -b myBatchDirectory
```

This will process all files in the current working directory:

```none
$ qris -b .
```
  
## `-config <command>`

The `-config` flag takes one of `p`, `path`, `r`, `rm`, or `remove` as a command. If `p` or `path` is given the path to the user's configuration file is shown. If `r`, `rm`, or `remove` is given the configuration file is removed.

## `-d <directory-path>`

The `-d` flag sets the current working directory to a fixed directory. This flag must be provided a path to a directory; this path may be absolute or relative with respect to the current working directory. Once this flag is used to set a working directory, all relative paths used by Qris will be relative to this directory. Absolute paths remain absolute. The fixed working directory is saved in the `~/qris/qris.conf` configuration file (where `~` is the user's home directory).

## `-datestamp`

The `-datestamp` flag enables/disables the datestamp field AD in output files. This field is enabled by default. use `-datestamp=false` to disable.

## `-enc <encoding>`

The `-enc` flag specifies the encoding of output files. The argument to encoding may be one of `ascii`, `ansi`, `utf8`, or `utf16`. The default is `ansi` which is an extended ASCII recognized by older versions of EndNote which may not support Unicode.

## `-f <file-path>`

The `-f` flag specifies a path to a single `.docx` or `.txt` file to be processed. The path may be absolute or relative to the current working directory.

Note that Qris will only process a file if it has either a `.txt` or a `.docx` extension in the file name. Qris ignores any file which is suffixed with `_DISCARD.txt`.

### Examples

This will process `myFile.docx` in the current working directory:

```none
$ qris -f myFile.docx
```

This will process `myFile.docx` in the directory specified by the absolute path `/pathToWorkDir/`:

```none
$ qris -f /pathToWorkDir/myFile.docx
```

This will process `myFile.docx` in the directory specified by the absolute path `c:\pathToWorkDir\`:

```none
> qris -f c:\pathToWorkDir\myFile.docx
```

## `-linend <line-ending-style>`

The `-linend` flag specifies the line-ending style to be used in output files. The line-ending style argument may be one of `lf`, `crlf`, or `platform`. `lf` specifies the use of standard Unix LF endings. `crlf` specifies the use of standard Windows CRLF endings. `platform` specifies the use of the line-ending style of the current platform. The default is `platform`.

## `-volume`

The `-volume` flag enables/disables the volume field VL in output files. This field is disabled by default. Use `-volume` or `-volume=true` to enable.
