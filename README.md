# PortUI

Zero-dependency terminal menus for one project's commands, on Linux, macOS and Windows: a manifest and action files in the repository, opened by a launcher script.

PortUI does not build executables, install packages or replace the project's own logic.


## Layout

- `portui.sh`, `portui.ps1`, `portui.cmd`: The launchers for Linux and macOS, PowerShell, and Command Prompt.
- `.portui/`: The starter app: a manifest and three actions. A clone works at once.
- `examples/`: A single manifest, and a workspace with two projects.
- `ci/`: The smoke tests: `test-posix.sh` and `test-powershell.ps1`.
- `docs/`: [Usage](docs/usage.md) and the [manifest format](docs/manifest-spec.md).
- `CHANGELOG.md`, `CONTRIBUTING.md`, `SECURITY.md`, `CODE_OF_CONDUCT.md`: Project policy.


## Status

| Check                             | Linux | macOS | Windows |
|-----------------------------------|-------|-------|---------|
| `sh -n portui.sh`                 | Y     | N     | N       |
| `ci/test-posix.sh` (smoke tests)  | Y     | N     | N       |
| `ci/test-powershell.ps1`          | N     | N     | N       |

N: not run there.


## Use

```sh
sh ./portui.sh --list
sh ./portui.sh --run doctor
```

| Option | Does |
|--------|------|
| `--list` | Print the actions of the selected manifest and exit. |
| `--run ACTION_ID` | Run one action without the menu. |
| `--init-project DIR` | Create a starter app in a repository, then vendor the runtime. |
| `--install-project DIR` | Vendor or refresh the runtime in a repository that has an app. |
| `--manifest-dir DIR` | Use one manifest directory. |
| `--workspace DIR`, `--project ID`, `--list-projects` | Work with several projects under one folder. |

Every workflow, with its Windows form, is in [docs/usage.md](docs/usage.md).


## Build

There is nothing to build. The smoke tests run on a POSIX shell:

```sh
sh -n ./portui.sh
sh ./ci/test-posix.sh
```


## License

MIT, see [LICENSE](LICENSE).
