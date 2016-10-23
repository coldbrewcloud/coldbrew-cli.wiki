# CLI Usage

`$ coldbrew {command} [flags...]`

## Global Flags
- `--app-dir={app_directory}` (alias: `-D`)
  - Specifies the target application directory.
  - This must be either an absolute path or a relative path to the current working directory.
  - default: `.` _(current working directory)_
- `--config={config_file}` (alias: `-f`)
  - Configuration file. This must be either an absolute path or a relative path to the application directory (`--app-dir`)
  - default: `"coldbrew.conf"` file in the application directory (specified by `--app-dir` flag)
- `--config-format={format}`
  - Configuration file format: `"yaml"` or `"json"`
  - default: `"yaml"`
- `--aws-region={region}`: AWS region (default: `$AWS_REGION` or `us-west-2`)
- `--aws-access-key={access_key}`: AWS access token (default: `$AWS_ACCESS_KEY_ID`)
- `--aws-secret-key={secret_key}`: AWS secret token (default: `$AWS_SECRET_ACCESS_KEY`)
- `--aws-vpc={vpc_id}`
  - AWS VPC ID
  - default: 1) `$AWS_VPC` or 2) [default VPC](http://docs.aws.amazon.com/AmazonVPC/latest/UserGuide/default-vpc.html) for the AWS account
- `--verbose`: enable verbose logging
- `--help` or `--help-long`: show help
- `--version`: show CLI version

## Main Commands

### `$ coldbrew init` or `$ coldbrew create`
- Creates a configuration file with auto-default values.

```bash
$ coldbrew init
Creating configuration file [coldbrew.conf].... DONE
```

### `$ coldbrew deploy`
- Prepares docker image and deploys to the cluster
- Flags:
  - `--tag`: ECR image tag; default: `latest`
  - `--docker-image={docker-image-full-uri}`: skip build step and use specified local docker image
  - `--cpu=1.0`
  - `--memory=100m`
  - `--units=4`
  - `--env KEY=value`

```bash
Building Docker image [865092420289.dkr.ecr.us-west-2.amazonaws.com/coldbrew/app1:latest]...
 > ...
 > ...
 > ...
Pushing Docker image [865092420289.dkr.ecr.us-west-2.amazonaws.com/coldbrew/app1:latest]...
 > ...
 > ...
 > ...
Updating ECS task definition [coldbrew_taskdef_app1:49]... DONE
Updating ECS service [coldbrew_service_app1]... DONE 
```

### `$ coldbrew status`
- Shows status of all clusters and their running apps

```bash
$ coldbrew status
Gathering status for [app1]... DONE
...
```

### `$ coldbrew logs`
- Shows standard/error outputs from all running apps.
- Flags
  - `--follow` (alias `-f`): show new outputs continuously

## Cluster Management

### `$ coldbrew cluster-create {cluster_name}`
- Creates and configures AWS resource to set up new cluster
- Flags:
  - `--key={keypair_name}`: default no keypair assigned to instances
  - `--vpc={vpc_id}`: VPC ID; default to use account default VPC
  - `--instance-type={ec2_instance_type}`: default `t2.micro`
  - `--instance-count={num_instances}`: default `1`
  - `--instance-profile={profile_name}`: IAM Instance Profile name for container instances
  - `--force`: create all resources without confirm; default `false`

### `$ coldbrew cluster-status {cluster_name}`
- Shows the current cluster status
- Flags:
  - `--vpc={vpc_id}`: VPC ID; default to use account default VPC

### `$ coldbrew cluster-delete {cluster_name}`
- Deletes AWS resource to clean up cluster
- Flags:
  - `--vpc={vpc_id}`: VPC ID; default to use account default VPC
  - `--force`: delete all resource without confirm; default `false`
  - `--continue`: continue deleting on error; default `false`

## Utility Commands

### `$ coldbrew show-config`
- shows merged configs

### `$ coldbrew create-key {keypair-name}`
- creates a new key-pair

### `$ coldbrew ecs-logs`
- view ECS event logs

`$ coldbrew build`
- build docker image
- `deploy` command does include this step by default
- flags:
  - `--docker-image={full-uri}`: image and tag
