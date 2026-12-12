# git-worktreeinclude

`apply` copies only ignored files matched by the include file (by default, `.worktreeinclude` in the source worktree). Never copy or overwrite tracked files, even with `--force`.

- For matching or copy changes, exercise real worktrees in `internal/engine/engine_integration_test.go`. Check that dry runs leave the target unchanged and conflicts preserve existing files by default.
- For CLI changes, check exit codes and JSON output against the [README](README.md) in `internal/cli/cli_integration_test.go`.
- Run `make test` during development and `make ci` for the full Go checks. `make fmt` formats tracked Go files only.
