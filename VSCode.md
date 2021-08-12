# #VSCode configuration for #Rust
#diveIn 

VSCode is a good, portable, and relatively light IDE that can be good for Rust development with a light tuning. This configuration can be done individually for every separate project by adding `.vscode` local configs.

```
$ sudo apt update
$ sudo install -u code
```

Sharing IDE configs into a public project is a discussable subject as any user wants to have his own preferences. In our case, we'll put these config scripts under version control because they are not very easy. 

## `.vscode/extensions.json`

After the fresh install of VSCode, we need to add few plugins which are required for Rust or handy to use in any project.

```json
{
  "recommendations": [
    "ryuta46.multi-command",
    "stkb.rewrap",
    "auchenberg.vscode-browser-preview",
    // specific for Rust
    "rust-lang.rust",
    "bungcip.better-toml",
  ]
}
```

You'll be prompted to install these requirements after the project opening in VSCode, or you can do it manually via entering `@recommended` in a plugin search field.

## `.vscode/tasks.json`

Some project processing should be run in a separate terminal window, or in the background. Only a few samples of `make` usage, how IDE tasks can be created for a single project:

```json
{
    "version": "2.0.0",
    "tasks": [
        {
            "label":          "project: install",
            "type":           "shell",
            "command":        "make install",
            "problemMatcher": []
        },
        {
            "label":          "project: update",
            "type":           "shell",
            "command":        "make update",
            "problemMatcher": []
        },
```
- switching git branches:
```json
        {
            "label":          "git: dev",
            "type":           "shell",
            "command":        "make dev",
            "problemMatcher": []
        },
        {
            "label":          "git: mybranch",
            "type":           "shell",
            "command":        "make mybranch",
            "problemMatcher": []
        },
    ]
}
```

## `.vscode/settings.json`

```json
{
    // \ multi: hotkey bindings
    "multiCommand.commands": [
        ...
    ],
    // / multi

    // \ files
    // exclude files from left-side IDE view
    "files.exclude": {
        "**/target/**":true,
    },
    // disable file changes watch
    // (count is limited by OS and slows down refresh)
    "files.watcherExclude": {
    },
    // associate file types with
    // syntax highlight & editor plugins
    "files.associations": {
    },
    // \ files

    // \ editor: tunings
    "editor.tabSize": 4,
    "editor.rulers": [80],
    "workbench.tree.indent": 32,
    // / editor

    "browser-preview.startUrl": "127.0.0.1:34401/"
}
```

- `files` section removes unneeded files from the IDE view, and speedups editors refresh for changing files.
	- While you run compilers and data generation scripts, there are thousands of files can be generated, the file count can be so large that it can overflow `iwatch` OS limits, and VSCode will be complaining about it.
	- If your IDE shows these large file counts, it spends a lot of time to detect that some files in your editor tabs were changed and must be refreshed. Sometimes this process can spend dozens of seconds, which is not pleasant for the work.

- `multi` section is the most important part of the settings.json: it binds hotkeys and runs project processing tasks

```json
{
    "command": "multiCommand.f12",
    "sequence": [
        "workbench.action.files.saveAll",
        {"command": "workbench.action.terminal.sendSequence",
            "args": {"text": "\u000D clear ; make all \u000D"}}
    ]
},
```

This binding uses the `multicommand` plugin to 
- save all changed files, then 
- send a shell command to the *active terminal window*.

It also can run an IDE task, but I found this unusable: every task runs in a new terminal window, and after the end of its run this terminal should be manually closed, every time.

I feel better to have one or two interactive terminal shells at the bottom of the IDE window. I can manually enter OS commands, create dir/files, run `make` and show its run log with mouse scroller.

PS: VSCode still has no `focus-on-hoover` feature, sic!
