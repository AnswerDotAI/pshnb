# pshnb

NB: this file is designed for an LLM reader, not a human. Add it to your LLM's context and ask it to explain.

`fastship` notebook project (`ship-path = "."`, `test-use-ipython = true`): edit root notebooks, not generated `pshnb/core.py` or `pshnb/_modidx.py`.

- layout: `00_core.ipynb` (`ShellInterpreter`, `PshMagic`, `create_ipython_config` → `pshnb/core.py`); `index.ipynb` (homepage / `README.md`); `pshnb/__init__.py` (version + re-exports); `pyproject.toml` (`[tool.fastship]`, `pshnb_install` script)
- `ShellInterpreter`: `pexpect` shell (`bash` or `$SHELL`; `sudo -i` when `sudo=True`), `TERM=dumb`, `stty -echo`, 8-byte hex sentinel for synchronous completion; `__call__` strips echoed command and trailing whitespace
- `PshMagic.bash`: `%bash`/`%%bash` flags `-r/--reset` (optional shell), `-s/-S` sudo, `-x/-X` `@{name}` namespace expansion (`shell_replace`), `-t` timeout, `-c` sync cwd, `-o` return magic object
- install magic: `pshnb_install` → `create_ipython_config` appends `pshnb.core` to `profile_default/ipython_config.py` if absent
- workflow: edit notebooks → `ship-export`, `ship-clean`, `ship-test` (or `ship-prepare`); reverse-sync `.py` edits with `ship-sync`; docs: `ship-docs` / `ship-preview` (`https://answerdotai.github.io/pshnb`)
- errors: `pexpect` `TIMEOUT` surfaces when a command exceeds timeout
