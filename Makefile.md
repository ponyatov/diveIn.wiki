## #Makefile
#diveIn #Rust

It is handy to use a well-known tool `make` for software project management: it
- groups shell commands in blocks,
- tracks file dependencies, and
- provides variables for text substitution in commands.

## some variables useful for most projects

```makefile
# \ var
# detect module/project name by current directory
MODULE  = $(notdir $(CURDIR))
# detect OS name (only Linux in view)
OS      = $(shell uname -s)
# current date in the `ddmmyy` format
NOW     = $(shell date +%d%m%y)
# release hash: four hex digits (for snapshots)
REL     = $(shell git rev-parse --short=4 HEAD)
# number of CPU cores (for parallel builds)
CORES   = $(shell grep processor /proc/cpuinfo| wc -l)
# / var
```

## directories

```makefile
# current (project) directory
CWD     = $(CURDIR)
# compiled/executable files (target dir)
BIN     = $(CWD)/bin
# documentation & external manuals downloads
DOC     = $(CWD)/doc
# libraries / scripts
LIB     = $(CWD)/lib
# source code (not for all languages, Rust/C included)
SRC     = $(CWD)/src
# temporary/generated files
TMP     = $(CWD)/tmp
# CArgo/Rust compiler binaries
CAR     = $(HOME)/.cargo/bin
```

## tools

```makefile
# \ tool
# http/ftp download tool
CURL    = curl -L -o
# Rust toolchain installer/updater
RUSTUP  = $(CAR)/rustup
# Rust Project Manager (most used)
CARGO   = $(CAR)/cargo
# Rust Compiler
RUSTC   = $(CAR)/rustc
# / tool
```

## source code lists

```makefile
# scripts (Forth-like)
F += $(shell find lib -type f -regex ".+.f$$")
# C/C++
C += $(shell find src -type f -regex ".+.c(pp)?$$")
# Rust
R += $(shell find src -type f -regex ".+.rs$$")
# all source code included into MERGE (public code)
S += $(F) $(C) $(R) Cargo.toml
```

## default make targets

```makefile
# \ all

# run tests & source code autoformat
.PHONY: all
all: $(R)
	$(CARGO) test && $(CARGO) fmt

# run program in interactive mode (REPL/GUI)
.PHONY: repl
repl: $(R)
	$(CARGO) run $(L)

# / all
```

