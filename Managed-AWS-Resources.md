These are the AWS resources managed by **coldbrew-cli**.

## Cluster Resources

- ECS
  - ECS Cluster `coldbrew-{cluster_name}`
- Auto Scaling
  - Launch Configuration `coldbrew-{cluster_name}-lc` _(for ECS Container Instnaces)_
  - Auto Scaling Group `coldbrew-{cluster_name}-asg` _(for ECS Container Instnaces)_
- IAM
  - IAM Role `coldbrew-{cluster-name}-ecs-service-role` _(for ECS Service Role)_
  - IAM Instance Profile `coldbrew-{cluster_name}-instance-profile` _(for ECS Container Instances)_
- EC2
  - EC2 Security Group `coldbrew-{cluster-name}-instance-sg` _(for ECS Container Instances)_

## App Resources

- ECS
  - ECS Task Definition `{app_name}`
  - ECS Service `{app_name}`
- ECR
  - ECR Repository `coldbrew/{app_name}`
- ELB
  - ELB Application Load Balancer `{app_name}-elb`
  - ELB Target Group `{app_name}-elb-tg`
- EC2
  - EC2 Security Group `{app_name}-elb-sg` _(for ELB Load Balancer)_