# minishell

A small shell in C: parsing, expansion, pipes, redirections, signal handling and a
set of builtins. This is the solo version. A 42 Abu Dhabi project.

## Status

Incomplete. The source layout is in place (`src/parse`, `src/exec`,
`src/builtin`, plus the vendored `libft/`), but the top-level `Makefile` is empty
and five `.c` files have no content, so this does not build as it stands.

Two finished versions built with classmates:

- [symmetrical-carnival-minishell](https://github.com/myousaf64/symmetrical-carnival-minishell)
- [baking_classes_minishell](https://github.com/myousaf64/baking_classes_minishell)

## To make it build

Write the top-level `Makefile` to compile `src/**/*.c` against `inc/` and link
`libft/libft.a`. `baking_classes_minishell/Makefile` is a working reference for
the same layout.
