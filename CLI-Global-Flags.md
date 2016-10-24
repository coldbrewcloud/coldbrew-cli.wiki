## Flags


#### `--app-dir` / `-D`

Specify the application directory.

- Default: `"."` _(current working directory)_

#### `--config` / `-C`

Specify the [configuration file](https://github.com/coldbrewcloud/coldbrew-cli/wiki/Configuration-File) path.

- Default: `"{app-dir}/coldbrew.conf"`

#### `--config-format`

Specify the configuration file format.

- Acceptable: `"yaml"`, `"json"`
- Default: `"yaml"`

#### `--disable-color`

Disable colored outputs.

- Default: _(coloring enabled)_

#### `--aws-access-key`

**[Required]** AWS Access Key ID.

- Environment variable: `$AWS_ACCESS_KEY_ID`

#### `--aws-secrte-key`

**[Required]** AWS Secret Access Key.

- Environment variable: `$$AWS_SECRET_ACCESS_KEY`

#### `--aws-region`

AWS region name.

- Environment variable: `$AWS_REGION`
- Default: `"us-west-2"`

#### `--aws-vpc`

AWS VPC ID. 

- Environment variable: `$AWS_VPC`
- Default: _([default VPC](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/default-vpc.html) of AWS account will be used)_

#### `--version`

Show **coldbrew-cli** version.

#### `--help`

Show helps.