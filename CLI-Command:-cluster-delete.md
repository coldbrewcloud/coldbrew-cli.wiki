<img src="https://raw.githubusercontent.com/coldbrewcloud/assets/master/coldbrew-cli/command-cluster-delete.gif?v=1" width="800">

## Usage

`coldbrew cluster-delete <cluster-name> [flags]`

`cluster-delete` command helps you clean up the cluster. **coldbrew-cli** will look into the current status, and, will delete all AWS resources.

## Flags

_See [here](https://github.com/coldbrewcloud/coldbrew-cli/wiki/CLI-Global-Flags) for global flags._


#### `--yes` / `-y`

If you use this flag, **coldbrew-cli** will delete all AWS resources with no confirmation.

#### `--continue`

If you use this flag, **coldbrew-cli** will continue to delete other AWS resources in case of errors.
