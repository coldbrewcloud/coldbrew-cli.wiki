```yaml
name: echo
cluster: cluster1
port: 8080                          
cpu: 1.0
memory: 200m
units: 4

env:                                
  key1: value1
  key2: value2

logging:
  type: default                     

load_balancer:
  name: lb1                         
  https: no                         
  port: 80                          
  security_group: sg-123456789
                                    
  health_check:
    interval: 30s                   
    path: "/ping"                   
    status: "200-299"               
    timeout: 5s                     
    healthy_limit: 5
    unhealthy_limit: 2

aws:
  elb_lb_name: echo_lb
  elb_target_name: echo_target
  ecr_namespace: myapps

docker:
  bin: "/usr/local/bin/docker"   
```