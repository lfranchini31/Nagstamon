# Copilot / AI agent instructions for Nagstamon

This repository is a Python 3 Qt-based desktop application (PyQt5/6) for monitoring multiple monitoring backends. Keep guidance concise and focused on patterns and workflows that make you productive immediately.

- **Big picture:** `nagstamon.py` is the CLI entry that bootstraps the Qt app, locks the config folder and shows the main status window. The codebase is organized as a package `Nagstamon/` with two main concerns:
  - `Nagstamon/qui/` — GUI code, dialogs, widgets, app lifecycle (see `Nagstamon/qui/__init__.py`).
  - `Nagstamon/servers/` — server integration modules (each server implements a server class and mapping logic, e.g. `Alertmanager.py`).

- **Where to start when changing behavior:**
  - For UI changes: look under `Nagstamon/qui/`, `statuswindow` and `dialogs/`.
  - For integrations and data mapping: inspect `Nagstamon/servers/*` (server classes expose processing methods like `_process_alert`).
  - Global configuration and feature flags live in `Nagstamon/config.py` and are consumed as `conf` throughout the code.

- **Key developer workflows**
  - Run locally: `python3 nagstamon.py` (ensure platform deps from `requirements/` are installed).
  - Run unit tests: `python3 -m unittest discover` or target individual tests such as `python3 -m unittest tests.test_alertmanager`.
  - Lint (used in tests): `pylint Nagstamon/servers/Alertmanager` — tests call `pylint` directly to assert lintability of server modules.
  - Build / packaging: see `setup.py` for setuptools options and `build/build.py` for helper packaging workflows.

- **Project-specific conventions**
  - Servers expose classes named like `<Name>Server` and often implement an internal `_process_*` method that returns a normalized dict or `False` for skipped items (see `tests/test_alertmanager.py` for examples).
  - Mapping configuration uses comma-separated field lists assigned to attributes like `map_to_hostname`, `map_to_servicename`, and `map_to_status_information` on server objects.
  - Single-instance locking is enforced via `Nagstamon.helpers.lock_config_folder(conf.configdir)` — preserve this pattern when adding new startup behavior.
  - Platform-specific Qt/backends: `setup.py` selects PyQt5 vs PyQt6 based on OS/distro; prefer conditional imports and keep packaging metadata in `setup.py` in sync.

- **Files and directories to reference quickly**
  - `nagstamon.py` — app entry and lifecycle
  - `Nagstamon/config.py` — application config and `AppInfo`
  - `Nagstamon/qui/` — GUI app, `statuswindow`, `helpers`, `dialogs`
  - `Nagstamon/servers/` — integrations (Alertmanager, Prometheus, Nagios, Zabbix, etc.)
  - `Nagstamon/resources/` — bundled assets (icons, desktop, manpage)
  - `tests/` — unit tests and JSON fixtures used for server input examples
  - `requirements/` — platform-specific dependency hints
  - `build/` — packaging scripts and debian packaging helpers

- **Testing and examples**
  - The `tests/` directory contains JSON fixtures used to exercise server parsing (e.g. `tests/test_alertmanager_*.json`). Use those to reproduce parsing behavior quickly.
  - When adding new server parsers, include a unit test that loads a fixture and asserts the normalized result, following `tests/test_alertmanager.py`.

- **External integrations & runtime notes**
  - The app integrates with multiple monitoring backends; each server module may require additional third-party libs (see `requirements/*`).
  - Key runtime concerns: Qt (PyQt5/6), `keyring` backends, and OS-specific packaging differences handled in `setup.py`.

If anything here is unclear or you want more detail for a specific change (example: adding a new `servers/` integration or modifying a dialog), tell me which area and I'll expand the instructions or add example patches/tests.
