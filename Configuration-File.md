You can define your application's deployment and running behaviors using configuration file.

A sample configuration file:

```yaml
name: echo
cluster: cluster1
port: 8080                          
cpu: 1.0
memory: 200m
units: 4

load_balancer:
  enabled: true                      
  https: no                         
  port: 80                          
                                    
  health_check:
    interval: 30s                   
    path: "/ping"                   
    status: "200-299"               
    timeout: 10s
    healthy_limit: 5
    unhealthy_limit: 5

aws:
  elb_name: echo_elb
  elb_target_group_name: echo_elb_tg
  elb_security_group_name: echo_elb_sg
  ecr_namespace: coldbrew/echo

docker:
  bin: docker
```

## App Attributes

### .name
Application name. Max 32 characters. Alphanumeric, underline, dash acceptable.

### .cluster
Name of the cluster where your application will run. Max 32 characters. Alphanumeric, underline, dash acceptable.

### .port
TCP port your application is exposing. If your application does not expose any ports, specify `0`.

### .cpu

....

### .memory

....

### .units

...

### .env

## Load Balancer

### .load_balancer.enabled

### .load_balancer.https

### .load_balancer.port

## Load Balancer Health Check

### .load_balancer.health_check.interval

### .load_balancer.health_check.path

### .load_balancer.health_check.status

### .load_balancer.health_check.timeout

### .load_balancer.health_check.healthy-limit

### .load_balancer.health_check.unhealthy-limit

## AWS

### .aws.elb_name

- default: `"{application-name}-elb"`
- If no ELB Load Balancer found with this name, CLI will create and configure a new one.

### .aws.elb_target_group_name

- default: `"{application-name}-elb-tg"`
- If no ELB Target Group found with this name, CLI will create and configure a new one.

### .aws.elb_security_group_name

- default: `"{application-name}-elb-sg"`
- If no EC2 Security Group found with this name, CLI will create and configure a new one.

### .aws.ecr_repo_name

## Docker

### .docker.bin
