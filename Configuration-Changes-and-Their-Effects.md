This is what happens when you `deploy` with some changes in your configuration file/flags.

## Load Balancer Changes

These changes will require some updates in ELB Load Balancer and/or ELB Target Group. There will be no effects on the running tasks/services. 

- `.load_balancer.health_check.*`

## Service- or Task-Level Changes

These configuration changes require ECS Services and/or ECS Task Definitions. A new ECS Task Definition revision will be created and the ECS Service will also be updated accordingly.

_In the future, we might implement to separate service-level changes (e.g. `.units`) so it does not create new ECS Task Definition revision._

- `.units`
- `.cpu`
- `.memory`
- `.env`
- `.logging.driver`
- `.logging.options`
- `.aws.ecr_repo_name` _(CLI will NOT delete old ECR Repository.)_

## App-Level Changes

Some configuration changes will be simply ignored after the initial `deploy`. Technically, the initial `deploy` run creates a new ECS Service, and, the later `deploy`s are simply updating the same ECS Service. And for that reason, some changes are difficult to apply without recreating resources.

If you want to change these configurations, you will have to `delete` and re-`deploy` your app.

- `.port`
- `.load_balancer.enabled`
- `.load_balancer.https_port`
- `.load_balancer.port`
- `.aws.elb_name`
- `.aws.elb_target_group_name`
- `.aws.elb_security_group_name`
- `.aws.elb_certificate_arn`

## App Name and Cluster Name

If you `deploy` with different app name (`.name`) and/or cluster name (`.cluster`), basically you are starting a new application (in a new cluster if you changed the cluster name as well). 

It's **highly recommended** to `delete` the app using the old configuration before you make this change. Otherwise, you will have to delete all AWS resources created for old app configuration manually. CLI will NOT delete the old resources when you `deploy` with new app name or cluster name.

- `.name`
- `.cluster`

## Global Changes

All apps and clusters managed by CLI are specific to your AWS account/region/VPC. Therefore, if you change your AWS access/secret keys, region, or VPC IDs, you will be starting from a completely different environment. You may have to start from creating cluster(s). CLI will NOT delete anything in the old environment (account/region/VPC).

- `--aws-access-key`/`$AWS_ACCESS_KEY_ID`
- `--aws-secret-key`/`$AWS_SECRET_ACCESS_KEY`
- `--aws-region`/`$AWS_REGION`
- `--aws-vpc`/`$AWS_VPC`

## Other Changes

All other changes in the configuration (e.g. `.docker.bin`) will not have any effects on running apps/clusters/environments.