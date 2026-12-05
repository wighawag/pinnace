---
'pinnace': minor
---

The `pinnace` bin loads the current directory's `.env` files with ldenv 0.10 (was 0.3), so a `.env` can name more files in `LDENV_EXTRA_FILES` and a `${VAR}` reference to one of their values expands to it instead of an empty string. Breaking for an env file written for ldenv 0.3: `ENV_EXTRA_FILES` is refused (renamed `LDENV_EXTRA_FILES`), so is `ENV_ROOT_FOLDER` (replaced by `LDENV_OVERRIDE_FOLDER` or `LDENV_BASE_FOLDER`), `MODE_ENV` and `.root.env` are no longer read, and a reference to a key that only a later file defines expands empty; an env file ldenv refuses stops the bin with its message (`<file>: <reason>`), exit 1. An exported value still wins over every file.
