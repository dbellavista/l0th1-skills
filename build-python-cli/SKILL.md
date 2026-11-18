---
name: build-python-cli
description: "Build or extend typed Cyclopts CLIs with lazy command registration, searchable metadata, structured output, Loguru logging, and testable application logic. Use for product command-line interfaces, not repository automation tasks."
---

# Build a Python CLI

Keep product commands in an application member and development tasks in Invoke.
Consult [CLI design](references/cli-design.md) when changing registration, output,
error handling, or confirmation behavior.

## Scaffold or adapt

For a workspace made by `bootstrap-python-workspace`, run:

```bash
python3 /path/to/build-python-cli/scripts/add_cli.py /path/to/project --command examplectl
```

Use the script for the companion bootstrap layout. It reads naming from the ownership
ledger, creates the app and docs, updates workspace sources and ownership, and checks
for collisions before writing. Run `uv sync --all-packages` afterward. For an existing
CLI or another layout, adapt the relevant assets in place.

## Add a command

1. Put application logic in its owning library; keep the CLI function a thin adapter.
2. Write a typed `def` or `async def` under `commands/<group>/`. Prefer one or two
   positional identity arguments and keyword-only configuration. Use `Path`, enums,
   `Literal`, and repeatable lists rather than manually parsing strings.
3. Add a `CommandSpec` with its tuple path, `module:function` target, one-line help,
   and search tags. Keep help equal to the function's first docstring line. Use a
   NumPy-style `Parameters` section for argument help. Create nested group apps from
   metadata; do not import leaf modules while registering commands.
4. Return a JSON-serializable result, or `None`. The CLI boundary owns output and error
   status. Log stable messages with named kwargs using Loguru, never print diagnostics
   to stdout. Applications configure the shared formatter once.
5. For destructive operations, call the shared confirmation helper before mutation.
   Describe scope, support `--dry-run` when feasible, and require explicit `--yes` when
   stdin is not a terminal. A dry-run must perform no mutation and must report its plan.
6. Update the generated catalog, affected docs, and tests. Record actionable findings
   in the project's development backlog when appropriate.

## Verify

```bash
uv run examplectl --help
uv run examplectl find greeting
uv run examplectl --json greet Ada
uv run examplectl system ping
uv run examplectl catalog --output docs/cli.md
uv run inv check
uv run inv test.run --project apps/example-cli
```

Use the project's executable, member path, and commands for these checks. Test async and
sync execution, invalid input, failure status, stdout/stderr separation, and destructive
confirmation where applicable. Verify that registry targets resolve, names and help match
the catalog, and root help, group help, and search leave leaf modules unloaded. Install
the wheel with its member dependencies to verify packaging.

Shell completion is optional: consult the installed Cyclopts version, generate scripts
explicitly, and keep completion free of expensive startup or unbounded external lookups.
