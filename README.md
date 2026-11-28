# linux_tools

A small collection of Bash command-line utilities developed on Arch Linux for recursively fixing directory/file permissions and counting directory contents.

## Project Structure

```text
linux_tools/
├── README.md          # Project documentation
├── repermission.sh    # Recursively checks and updates directory and file permissions in the current directory
└── stat.sh            # Recursively counts files, hidden files, directories, hidden directories, and total items
```

## Scripts

### `repermission.sh`

Recursively walks the current working directory and checks whether every directory has permissions `drwxr-xr-x` and every regular file has permissions `-rw-r--r--`, applying `chmod` to entries that do not match.

- **Inputs:** None. The script accepts no command-line arguments and always operates recursively on the current working directory (`.`).
- **Operation:**
  1. Iterates over all directories (`find . -type d -print`), inspects each entry's symbolic mode with `stat -c %A`, and if it is not `drwxr-xr-x`, runs `chmod a+rx,u+w` on the directory.
  2. Iterates over all regular files (`find . -type f -print`), inspects each entry's symbolic mode with `stat -c %A`, and if it is not `-rw-r--r--`, runs `chmod a+r,u+w` on the file.
- **Outputs:**
  - Modifies permissions of mismatched directories and files in place under `.`.
  - Prints each changed entry to `stdout`, reporting both its previous permission string and the resulting permission string:
    ```text
    Directory ./example has wrong permission: drwx------
    This has been changed to drwxr-xr-x
    File ./example/notes.txt has wrong permission: -rw-------
    This has been changed to -rw-r--r--
    ```

### `stat.sh`

Recursively counts regular files, hidden files, directories, hidden directories, and total items inside a target directory.

- **Inputs:**
  - **Positional argument (optional):** `directory` (`$1`) — path to the directory to inspect.
  - **Interactive prompt (fallback):** If invoked with anything other than 1 argument (`$# -ne 1`), the script prints `Enter a directory :` and reads the target path from `stdin`.
- **Operation:**
  1. Changes into the target directory (`cd $directory`) and prints its resolved absolute path (`$PWD`).
  2. Runs five recursive `find .//.` queries piped to `grep -c //` (using the `.//.` prefix to count matched entries):
     - `files`: `find .//. -type f -print | grep -c //`
     - `hiddenfiles`: `find .//. -type f -iname ".*" -ls | grep -c //`
     - `directories`: `find .//. -type d -print | grep -c //`
     - `hiddendirectories`: `find .//. -type d -iname ".*" -ls | grep -c //`
     - `total`: `find .//. ! -name . -print | grep -c //`
  3. Subtracts `1` from each count and prints the summary.
- **Outputs:**
  - Read-only; makes no changes to the filesystem.
  - Prints the resolved directory path followed by five summary lines to `stdout`:
    ```text
    /path/to/target
    There are 12 files
    There are 2 hidden files
    There are 4 directories
    There are 1 hidden directories
    There are 17 total items
    ```

## Usage & Execution Order

`repermission.sh` and `stat.sh` are **independent standalone utilities**—there is no required pipeline or data handoff between them, and either script can be run on its own in any order.

Because neither script includes a `#!/usr/bin/env bash` shebang or the executable bit in the repository, run them explicitly with `bash`:

### Inspect a directory with `stat.sh`

```bash
# Pass the target directory as a single argument
bash stat.sh /path/to/directory

# Or run interactively without arguments (prompts: "Enter a directory :")
bash stat.sh
```

### Repermission a directory tree with `repermission.sh`

Because `repermission.sh` always operates on the current working directory (`.`), change into the target directory first and invoke the script by its path:

```bash
cd /path/to/target-directory
bash /path/to/linux_tools/repermission.sh
```

### Using both together

If you want an overview of a directory before modifying its permissions, run `stat.sh` first, then run `repermission.sh` inside the target directory:

```bash
bash /path/to/linux_tools/stat.sh /path/to/target-directory
cd /path/to/target-directory
bash /path/to/linux_tools/repermission.sh
```

## Prerequisites & Dependencies

Developed on **Arch Linux**. Both scripts rely on standard Linux/GNU userland tools:

- **Bash** — Both scripts use the `declare` builtin (`declare` in `repermission.sh`, `declare -i` in `stat.sh`), which is not available in strict POSIX `/bin/sh` implementations such as `dash`.
- **GNU Coreutils** (`stat`, `chmod`) — `repermission.sh` uses `stat -c %A`, which is GNU `stat` syntax (BSD/macOS `stat` uses `-f` instead of `-c`).
- **GNU Findutils** (`find`) — Used by both scripts (`stat.sh` uses `-iname` and `-ls`).
- **grep** — Used by `stat.sh` (`grep -c //`).

## Notes & Caveats

- **No shebang / non-executable by default:** Neither `.sh` file starts with a `#!` line or has the executable bit set in Git. Invoke them via `bash <script>.sh`.
- **Additive `chmod` in `repermission.sh`:** The script uses `chmod a+rx,u+w` for directories and `chmod a+r,u+w` for files. Because these flags are additive (`+`), they add missing read/execute/owner-write bits but **do not remove** extra bits (such as group/other write permissions, executable bits on files, or setuid/setgid/sticky bits). An entry such as `-rwxr-xr-x` or `drwxrwxrwx` will be flagged as mismatched, yet its extra bits will remain after `chmod` runs.
- **Recursive scope of `repermission.sh`:** `find .` includes the current directory (`.`) itself as well as hidden files and directories (such as `.git/`). Avoid running it in system directories or repositories where executable scripts or restricted permissions (e.g. SSH keys) must be preserved.
- **Paths containing whitespace or special characters:**
  - `repermission.sh` iterates over unquoted `$(find ...)` output and passes unquoted `$i`/`$j` to `stat` and `chmod`, so filenames or directory names containing spaces, newlines, or glob characters will be split and fail.
  - `stat.sh` runs unquoted `cd $directory`, so target directory paths with spaces will not resolve properly.
- **Unchecked `cd` in `stat.sh`:** `stat.sh` does not exit if `cd $directory` fails; if given a nonexistent or inaccessible path, `cd` prints an error and the script proceeds to count items in the current working directory instead.
- **Off-by-one (`-1`) counts in `stat.sh`:** All five printed totals subtract `1` (`$((count-1))`). While subtracting `1` offsets the root `.//.` entry matched by `find .//. -type d` (and `find .//. -type d -iname ".*"`), `files`, `hiddenfiles`, and `total` (which already excludes `.` via `! -name .`) do not include `.//.` in their match set—so those three reported numbers are 1 lower than the actual count (e.g., an empty directory reports `-1` for files, hidden files, and total items).
