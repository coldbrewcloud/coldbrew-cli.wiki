<img src="https://raw.githubusercontent.com/coldbrewcloud/assets/master/coldbrew-cli/command-delete.gif?v=1" width="800">

## Usage

`coldbrew delete [flags]`

`delete` command helps you clean up resources for the application.

## Flags

_See [here](https://github.com/coldbrewcloud/coldbrew-cli/wiki/CLI-Global-Flags) for global flags._

#### `--app-name`

App name. If you use this flag, this will override app name in the configuration file _(if any)_.

#### `--cluster-name`

Cluster name. If you use this flag, this will override cluster name in the configuration file _(if any)_.

#### `--yes` / `-y`

If you use this flag, **coldbrew-cli** will delete all AWS resources with no confirmation.

#### `--continue`

If you use this flag, **coldbrew-cli** will continue to delete other AWS resources in case of errors.
