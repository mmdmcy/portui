# Usage

PortUI runs from a repository's own launcher scripts. Each command below runs from the repository root.

## Start a new idea

Clone PortUI into a new folder. The clone ships a starter app in `.portui/`.

```sh
git clone https://github.com/mmdmcy/portui.git my-idea
cd my-idea
sh ./portui.sh --list
```

On Windows PowerShell, use `.\portui.ps1 -List`. Edit `.portui/manifest.env` and `.portui/actions/` to turn the clone into a project.

## Add PortUI to an existing repository

Clone PortUI beside the repository, then create a starter app and vendor the runtime:

```sh
git clone https://github.com/mmdmcy/portui.git .portui-src
sh ./.portui-src/portui.sh --init-project .
```

`--init-project` creates `portui/` with a starter manifest and actions. A repository that already has `portui/manifest.env` or `.portui/manifest.env` only needs the runtime refreshed:

```sh
sh ./.portui-src/portui.sh --install-project .
```

Both commands leave this layout:

```text
repo-name/
  .portui-runtime/
  portui.sh
  portui.ps1
  portui.cmd
  portui/ or .portui/
```

The repository is then self-contained. The temporary `.portui-src` clone can be deleted.

## Run actions

```sh
sh ./portui.sh --list                # print the actions
sh ./portui.sh --run doctor          # run one action without the menu
sh ./portui.sh                       # open the arrow-key menu
```

Windows PowerShell: `.\portui.ps1 -List`, `.\portui.ps1 -Run doctor`. Command Prompt: `portui.cmd --list`, `portui.cmd --run doctor`.

## Missing programs

When an action names a program that is not installed, PortUI exits with status 127. It prints the program, the action and the working directory. The project installs the program; PortUI does not.

## Manifest and actions

The format of `manifest.env` and the action files is in [manifest-spec.md](manifest-spec.md).
