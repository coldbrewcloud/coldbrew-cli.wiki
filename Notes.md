## coldbrew CLI usage

`$ coldbrew setup`

`$ coldbrew deploy`
- deploy new version of app

`$ coldbrew status`
- see running status

`$ coldbrew set-capacity {N}`
- increase/decrease number of container instances in the target ECS cluster

`$ coldbrew logs -f`
- see application logs

`$ coldbrew destroy`
- delete all AWS resources created by the tool

## Other utility functions

`$ coldbrew create-key {keypair-name}`
- creates a new key-pair
`$ coldbrew ecs-logs`
- view ECS event logs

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
  https: no
  port: 80  # default: 80 for HTTP, 443 for HTTPS
  health-check:
    interval: 30s
    path: "/ping"
    status: "200-299"
    timeout: 5s
    healthy-limit: 5
    unhealthy-limit: 2 
  
env:
  key1: value1
  key2: value2

aws:
  vpc: vpc-123456789
  cluster-name: cluster1   # ECS cluster name; default: "coldbrew"
  ecr-namespace: myapps  # default:"coldbrew"   
  instances:
    security-group: sg-123456789  # optional; a new inbound rule (from LB) will be added if needed
    image-id: ami-123456789  # default: auto-discover default image IDs per region
    keypair: key1
    instance-type: t2.micro
```