---
name: bootstrap-python-workspace
description: "Bootstrap a Python-only uv workspace with PEP 420 namespace packages, Ruff, ty, pytest, Invoke, RTK, and structured Loguru logging. Use for a new structured Python repository; preserve existing architecture when adapting an established project."
---

# Bootstrap a Python workspace

Use the scaffold in a new or empty directory. In an existing repository, inspect its
layout and apply only the conventions that fit. Consult [architecture](references/architecture.md)
for naming and member ownership, and [coding conventions](references/coding.md) when writing Python.

Choose the distribution prefix and import namespace independently. Infer them from the
request, or use neutral names and state the assumption. The renderer accepts one Python
identifier for the shared PEP 420 namespace. Adapt the assets for nested namespaces.
The target Python version defaults to 3.12 and must be at least 3.12.

## Create

Locate this skill's directory using the path supplied by the agent, then run:

```bash
python3 /path/to/bootstrap-python-workspace/scripts/bootstrap.py /path/to/new-project \
  --name example --namespace example --python 3.12
```

The standard-library script renders a virtual workspace root, a core library, a services
library that depends on core, tests, tasks, docs, and agent instructions. Install dependencies
in the verification step.

## Complete and verify

From the generated root:

```bash
uv sync --all-packages
uv run inv check
uv run inv test.all
uv build --all-packages
```

Review the selected Python version and tool constraints; update them when needed and
commit the generated `uv.lock`. RTK is an external executable, not a Python dependency.
Install it using its upstream instructions if absent. The default tasks require RTK;
`--no-rtk` runs tools directly for diagnosis or environments without it. Do not install
unrelated packages named `rtk` from a Python index.

Build and install all member wheels together into a clean environment and verify
namespace imports outside the source checkout. This detects packaging errors editable
installs can hide. Also run `uv run inv -l` and check that failure exit codes propagate.

For a requested CLI, use the companion `build-python-cli` workflow when available.
Keep the generated closeout instructions for updating docs, the changelog, and
evidence-backed open items in `docs/development/next-steps.md`.

## Scope

Keep this Python-only. Add infrastructure, services, CI, publishing, or licenses only
when requested. Do not copy machine-specific paths or configuration into the result.
