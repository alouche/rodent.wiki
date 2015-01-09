# Rodent Wiki!

## Rodent commands

### set

Set allows you to set a version of Go to use globally or locally.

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
