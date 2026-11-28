# Code

Applies to code.  `repos.md` also applies.

## Stack

Python preferred.  JavaScript when it makes sense.  R when necessary.

## Dependencies

- Project-local.  Do not install system-wide when a local environment is available.
- Python: one `.venv/`.  `requirements.txt` is its full `pip freeze`.
- Node: one `node_modules/`.  `package.json` and its lockfile declare it.

## Principles

- A module does not require an unrelated module.  Its interface, logic, and records sit behind an explicit boundary.
- Records stay apart from the program that reads them.
- Core code is cross-platform.  Platform-specific work stays in thin adapters.
- Logic sits in pure modules, tested without a display, disk, or network.
- Tests use the stack's own runner, `pytest` or `node --test`.  No framework beyond that.
