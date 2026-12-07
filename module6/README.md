# Module 6: Modifying GNU Coreutils (`ls` and `whoami`)

## 1. Problem Statement
In this systems programming assignment using GNU `coreutils-9.7` in C, we modify two standard command-line utilities:
- **`ls` (`src/ls.c`):** Change the default output format when invoked without a format flag so it displays long-format details (`-l`: permissions, link count, owner, group, byte size, modification timestamp, and name) instead of multi-column/single-column layout.
- **`whoami` (`src/whoami.c`):** Prefix the output with `"You are: "` before printing the current user's login name (`You are: <username>`).

## 2. Describe the Solution
- **`whoami.c`:** Located the username output statement at the end of `main` (`puts (pw->pw_name);`) and replaced it with `printf ("You are: %s\n", pw->pw_name);` so the prefix and username print on a single line.
- **`ls.c`:** Updated the default format assignment when `ls_mode == LS_LS` (and no explicit format option overrides it) to use `long_format` instead of choosing `many_per_line` or `one_per_line`.
- **Build & Verification:** Recompiled the modified sources with `make` inside `build/coreutils-9.7` and tested `./build/coreutils-9.7/src/ls` and `./build/coreutils-9.7/src/whoami` in the Linux terminal.

## 3. Pros and Cons of Your Solution
### Pros
- Minimal, targeted changes to existing GNU `coreutils` logic without rewriting core directory-reading or user-lookup routines.
- Reuses `coreutils`'s existing `long_format` rendering code path, keeping permissions, timestamps, and alignment consistent with `-l`.
- Quick to compile and test locally using `make`.

### Cons
- Changes default behavior that scripts or users may expect to be compact/columnar (`ls`) or bare (`whoami`), which could break output parsers expecting standard formatting.
- Lives in a local build tree (`coreutils-9.7`) rather than replacing system-wide binaries unless explicitly installed or invoked by path.
- Future upstream `coreutils` updates could shift line numbers or surrounding format-selection logic during merges.
