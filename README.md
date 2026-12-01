# Command-line interpreter

A Bash-like command interpreter in C. Work in progress: see Status below.

## Technical details

42 Abu Dhabi project: **minishell**.

A small shell in C: parsing, expansion, pipes, redirections, signal handling and a
set of builtins. This is the solo version. A 42 Abu Dhabi project.

## Status

Incomplete. The source layout is in place (`src/parse`, `src/exec`,
`src/builtin`, plus the vendored `libft/`), but the top-level `Makefile` is empty
and six tracked files have no content, so this does not build as it stands.

Two finished versions built with classmates:

- [symmetrical-carnival-minishell](https://github.com/myousaf64/symmetrical-carnival-minishell)
- [baking_classes_minishell](https://github.com/myousaf64/baking_classes_minishell)

## TODO

- [ ] Write the top-level `Makefile`. It is empty, so nothing builds.
      `baking_classes_minishell/Makefile` is a working reference for this layout.
- [ ] Fill the six empty files: `inc/exec.h`, `src/builtin/cd.c`,
      `src/builtin/env.c`, `src/builtin/exit.c`, `src/builtin/export.c`,
      `src/builtin/unset.c`.
- [ ] Build with `-Wall -Wextra -Werror` and check for leaks.
