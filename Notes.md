## coldbrew CLI usage

`$ coldbrew setup`

`$ coldbrew deploy`
- deploy new version of app

`$ coldbrew status`
- see running status

`$ coldbrew set-capacity {N}`
- increase/decrease number of container instances in the target ECS cluster

`$ coldbrew destroy`
- delete all AWS resources created by the tool

## Other utility functions

`$ coldbrew create-key {keypair-name}`
- creates a new key-pair


## Configuration File

```yaml
app:
  name: echo  # default: app directory name
  ping-path: /ping  # health check URL path (should return status 200-299)
  cpu: 1.0
  memory: 200M
  units: 4

load-balancer:
  name: lb1 # will be used as ELB load balancer and target group name
  ping-path: "/ping"
  
  
env:
  key1: value1
  key2: value2

aws:
  keypair: key1
  ecs-cluster-name: cluster1   # default: "coldbrew"
  ecs-instance-image-id: ami-123456789  # default: auto-discover default image IDs per region
  ecs-instance-type: t2.micro
  ecr-namespace: myapps  # default:"coldbrew"
  vpc: vpc-123456789
```