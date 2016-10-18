# CLI Usage

`$ coldbrew {command} [flags...]`

## Global Flags
- `--app-dir={app_directory}` (alias: `-D`)
  - Specifies the target application directory.
  - default: `.` _(current working directory)_
- `--cluster={cluster_name}` (alias: `-c`)
  - Specifies the cluster name
- `--config={config_file}` (alias: `-f`)
  - Specifies configuration file path (in either JSON or YAML format).
  - default: `coldbrew.conf` file in the application directory (specified by `--app-dir` flag)
- `--aws-region={region}`: AWS region (default: `$AWS_REGION` or `us-west-2`)
- `--aws-access-key={access_key}`: AWS access token (default: `$AWS_ACCESS_KEY_ID`)
- `--aws-secret-key={secret_key}`: AWS secret token (default: `$AWS_SECRET_ACCESS_KEY`)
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
- Creates a new cluster.
- Flags:
  - `--instance-type={ec2_instance_type}`: default `t2.micro`
  - `--initial-capacity={num_instances}`: default `1`
  - `--keypair={keypair_name}`: default no keypair assigned to instances
```bash
$ coldbrew cluster-create cluster1
Creating Launch Configuration [coldbrew_cluster1_lc]... DONE
Creating Auto Scaling Group [coldbrew_cluster1_asg]... DONE
Creating ECS cluster [coldbrew_cluster1]... DONE
Scaling Auto Scaling Group [coldbrew_cluster1_asg] up to [1]... DONE
```

### `$ coldbrew cluster-status {cluster_name}`
```bash
$ coldbrew cluster-status cluster1
cluster1:
  image_id: ami-19383848
  instance_type: t2.micro
  num_instances: 5
  instances:
  - i-0436e65df320c5c39: APPS 2 | CPU 1.0/2.0 | MEM 1024M/4096M
  - i-0436e65df320c5c39: APPS 4 | CPU 0.74/2.0 | MEM 512M/4096M
```

### `$ coldbrew cluster-capacity {cluster_name} {capacity}`
```bash
$ coldbrew cluster-capacity cluster1 4
Scaling Auto Scaling Group [coldbrew_cluster1_asg] to [4]... DONE
```

### `$ coldbrew cluster-delete {cluster_name}`
```bash
$ coldbrew cluster-delete cluster1
Scaling Auto Scaling Group [asg1] down to 0... DONE
Deleting Auto Scaling Group [asg1]... DONE
Deleting Launch Configuration [lc1]... DONE
Deleting ECS Cluster [cluster1]... DONE
```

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

## Configuration File

```yaml
name: echo                          # default: use app directory name
port: 8080                          # default: EXPOSE value in Dockerfile, or 80 if not found
cluster: cluster1                   # default: cluster1
cpu: 1.0                            # default: 0.5
memory: 200M                        # default: 500M
units: 4                            # default: 1

env:                                # environment variables that will be passed to running applications
  key1: value1
  key2: value2

logging:
  type: default                     # currently available options: "none", "default" (CloudWatch Logs)
                                    # "coldbrew logs" command works only with "default" logging type

load_balancer:
  name: lb1                         # will be used as ELB load balancer and target group name
  https: no                         # current version does not support HTTPS yet
  port: 80                          # default: 80 for HTTP, 443 for HTTPS
  health_check:
    interval: 30s                   # default: 30s
    path: "/ping"                   # default: /
    status: "200-299"               # default: 200-299
    timeout: 5s                     # default: 5s
    healthy_limit: 5                # default: 5
    unhealthy_limit: 2              # default: 2

aws:
  vpc: vpc-123456789                # default: auto-detect account default VPC

docker:
  bin: "/usr/local/bin/docker"      # default: "docker"
```