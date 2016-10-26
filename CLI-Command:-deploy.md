<img src="https://raw.githubusercontent.com/coldbrewcloud/assets/master/coldbrew-cli/command-deploy.gif?v=1" width="800">

## Usage

`coldbrew deploy [flags]`

`deploy` builds and pushes Docker image of your application, and, update ECS resources to deploy new Docker image. It will also create and configure AWS resources as needed.

## Flags

_See [here](https://github.com/coldbrewcloud/coldbrew-cli/wiki/CLI-Global-Flags) for global flags._


#### `--dockerfile`

Specify your application's `Dockerfile` path. It must be either an absolute path or a relative path to your application directory (`--app-dir`). 

- Default: `"{app-dir}/Dockerfile"`

#### `--docker-image`

By default, **coldbrew-cli** will try to build Docker image using your `Dockerfile`. But if you want to use an existing (local) Docker image, you can specify the full URI of that image using this flag. With this flag presented, **coldbrew-cli** will not build the Docker image, but, it will simply tag the image so it can be pushed to the target ECR Repository.

#### `--units`

Specify the number of application units. This overrides `.units` in configuration file.

#### `--cpu`

Specify CPU allocation. This overrides `.cpu` in configuration file. See [here](https://github.com/coldbrewcloud/coldbrew-cli/wiki/Configuration-File#cpu) for more details.

#### `--memory`

Specify memory allocation. This overrides `.memory` in configuration file. See [here](https://github.com/coldbrewcloud/coldbrew-cli/wiki/Configuration-File#memory) for more details.

#### `--env` / `-E`

Specify environment variables. You can use this flag multiple times to define multiple environment variables. This also overrides `.env` in configuration file.

Example:
```bash
coldbrew deploy -E KEY1=value1 -E KEY2=value2
```