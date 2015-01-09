# Rodent Wiki!

## Rodent commands

### set

"set" allows you to set a version of Go to use globally or locally.

```bash
$ rodent set
Usage: rodent set [options] <version>
       -g  Set version globally
       -l  Directory/Workspace level version
```
Example:
```bash
rodent set -g go1.4
```
By default the version of go in-use would be 1.4, however you can temporarily change the version in your current shell by executing the following command:
```bash
rodent set -l go1.3.3
```

### init

By default rodent's initialization occurs when you execute the "go" command to avoid performing eval calls whenever you use your shell with any commands. Sometimes, it is useful to work in a shell with the Go environment variables already set and inherited (i.e: vim, godoc etc.). For this, you may execute the following:
```bash
rodent init
```
to initialize your current shell. To do it automatically you may as well set "rodent init" in your shell profile file.
