# CLAUDE.md

This file gives Claude Code guidance for working in this repository.

## Overview

`git-script` is a small Bash utility that sets up a new Git repository in one step.

## Files

- `git-script.sh`: the whole program.

## Usage

```bash
./git-script.sh <repo-directory>
```

The script:
1. Prints an author banner.
2. Runs `git init <repo-directory>` and `cd`s into it.
3. Writes `.gitattributes` with `* text=auto` (normalizes line endings).
4. Stages everything and makes the first commit.

## Notes for changes

- Plain Bash, with no dependencies beyond `git`.
- The script does not check that an argument was given. With no argument, it runs `git init` in the current directory.
- It does not stop on errors (`set -e` is not used). If `cd` fails, the later commands run in the wrong directory.
- The commit message "Initinal setup" has a typo. Fixing it changes what the script outputs.
- Check edits with `bash -n git-script.sh` (syntax) and `shellcheck git-script.sh` if it is installed.
