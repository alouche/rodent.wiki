### RODENT_DISABLE_REVERSE_SEARCH

rodentrc files when not found within the existing directory are lookup until the very top directory. This allows you for example to call "go" from which deep nested folder structure of your project.

### RODENT_DEBUG

Enable debug mode

### RODENT_DISABLE_RC_SECURITY

By default, local rodentrc files are only loaded if added to the safety path listing. This is to prevent anyone shipping a code base with custom shell code in the rc file. When set, this environment variable will remove the security filter.