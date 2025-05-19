# Binary Executable Installation

## Windows Installation

The simplest way to install Qris on Windows is to download the `qris.exe` file from [Latest Release](https://github.com/paralogismos/qris/releases/latest). This file can be placed in the `C:\Windows\System32\` directory, or in any other directory on the Windows executable search path.

## Linux Installation

No Linux binaries are currently available, but this may change in the future.

# Installation from Source

> [!NOTE]
> You will need to have [Go](https://go.dev/dl/) installed on your system before attempting to build Qris from source. Prefer Go 1.24 or later, but Go 1.22 or later will probably work.

## Using the Makefile
Download the source code from [Latest Release](https://github.com/paralogismos/qris/releases/latest) and unpack it in a build directory, or
clone the [qris repository](https://github.com/paralogismos/qris) in a build directory with `git clone https://github.com/paralogismos/qris.git`. The repository code may be slightly ahead of the latest release code.

The Makefile should work on any Linux system, or on any Windows system with `make` installed. This has been verified for Linux (Debian 12) and Windows 10 for both PowerShell and the Windows Command Prompt (`cmd.exe`). There is currently no `.bat` file for installation on Windows, but this may change in the future. Windows users can always use the `go` tool as described below if necessary.

- Navigate to the top `qris` directory.

- Run `make install` to install a copy of the `qris` executable. The executable will be installed in the `$GOPATH/bin/` directory, or in `$HOME/go/bin/` if `GOPATH` is not available. After installation run `qris` without any arguments to see the version number and verify that the installation was successful.

- Run `make uninstall` to remove the installed program.

- Run `make build` to build a local copy of the `qris` executable, which will be placed in the `qris/cmd/qris/` directory.

- Run `make clean` to remove a locally built executable.

## Using the `go` Tool

You can also achieve the same results as above by using Go's built in tooling (which is what the Makefile uses). Navigate to the `qris/cmd/qris` directory and run `go install` to install `qris`, or run `go build` to build a local copy of the executable.
