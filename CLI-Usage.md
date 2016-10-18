# CLI Usage

`$ coldbrew {command} [flags...]`

## Global Flags
- `--app-dir={app_directory}` (alias: `-D`)
  - Specifies the target application directory.
  - default: `.` _(current working directory)_
- `--config={config_file}` (alias: `-C`)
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

### `$ coldbrew apply`
- Creates/updates/deletes AWS resources to build the deployment environment as defined in the configuration file.
- Flags:
  - `--initial-capacity={num_instances}`: set the initial number of container instances in the cluster

### `$ coldbrew deploy`
- build docker image and deploy to target environment
- flags:
  - `--tag`: ECR image tag; default: `latest`
  - `--docker-image={docker-image-full-uri}`: skip build step and use specified local docker image
  - `--cpu=1.0`
  - `--memory=100m`
  - `--units=4`
  - `--env KEY=value`

### `$ coldbrew status`
- see running status

### `$ coldbrew set-capacity {N}`
- increase/decrease number of container instances in the target ECS cluster

### `$ coldbrew logs`
- Shows standard/error outputs from all running apps.
- Flags
  - `--follow` (alias `-f`): show new outputs continuously

### `$ coldbrew destroy`
- Deletes all AWS resources that were created by CLI.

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

resources:
  cpu: 1.0                          # default: 0.5
  memory: 200M                      # default: 500M
  units: 4                          # default: 1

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
  cluster_name: cluster1            # ECS cluster name; default: "coldbrew"
  service_role: role1               # ECS service role (IAM) name; default: "coldbrew-service-role"
  ecr_namespace: myapps             # default:"coldbrew"
  container_instances:
    security_group: sg-123456789    # default: new SG created with proper LB incounds
                                    # if specified, a new inbound rule (from LB) will be added if needed
    image_id: ami-123456789         # default: auto-discover default coldbrew image in each region
    keypair: key1                   # default: no key assigned to instances (= no direct SSH access)
    instance_type: t2.micro         # default: t2.micro

docker:
  bin: "/usr/local/bin/docker"      # default: "docker"
```