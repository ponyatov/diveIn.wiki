# Project structure
#diveIn 

```
Makefile       helper scripts using GNU Make
README.md
.gitignore
Cargo.toml     project file (cargo)
src/           source code directory
  main.rs      main .rs module (required)
  module.rs    module in file
  another/     module in separate directory (hierarchical)
    mod.rs     required for dir-based
.vscode
tmp/
target/debug/hello    compiled executable file (machine code)
```

## manual project creation from the scratch

```
$ mkdir ~/diveIn ; cd ~/diveIn
$ mkdir bin doc tmp .vscode
$ touch bin/.gitignore doc/.gitignore tmp/.gitignore
$ cd .vscode
$ touch settings.json extensions.json tasks.json ; cd ..
$ mkdir src
$ touch Cargo.toml src/main.rs
```

It is a common practice to share source code via some git-related services, such as GitHub or BitBucket.

I use http://bitbucket.org for my own private branch with working changes backup and to sync between working computers:

```
$ git init ; git checkout -b mybranch
$ git add remote bb git@bitbucket.org:ponyatov/divein.git
$ git add ... ; git commit -m "initial"
$ git push -v -u bb mybranch
```

For public projects I use GitHub with `dev`/`test`/`main` branches:

```
$ git checkout -b dev
$ git remote add gh git@github.com:ponyatov/diveIn.git
$ git push -v -u gh dev
$ git checkout mybranch
```

## [[Rust/diveIn/Makefile|Makefile]]

It is handy to use a well-known tool `make` for software project management: it
- groups shell commands in blocks,
- tracks file dependencies, and
- provides variables for text substitution in commands.

see more in [[Rust/diveIn/Makefile|appendix]]

## `README.md`

For projects with public sources hosted on GitHub, it is a common practice to provide a short project description in the `README.md` file, including installation commands, short usage samples, links to other resources, etc. At least, you should include the project (module) name, short description, and your contacts.

```
#  Rust dive In
## source code samples for the book

(c) Dmitry Ponyatov <<dponyatov@gmail.com>> 2021 All rights reserved

github: https://github.com/ponyatov/diveIn
```

## `.gitignore`

Some files should not be included in the version control: such as temporary and generated files, logs, executables, etc. This must be done by providing a `.gitignore` file with masks.

```
*~
*.swp
*.log

/target/
/Cargo.lock

!.gitignore
```

Empty directories which should be automatically created by the `git clone` command, can be marked with an empty `.gitignore` in it.

## [[Rust/diveIn/VSCode|VSCode configuration for Rust]]

described in a separate appendix

## [[Cargo]]

## `main.rs`

```Rust
fn main(){}
```

