This is what happens when you `deploy` with some changes in your configuration file/flags.

## Service- or Task-Level Changes

These configuration changes require ECS Services and/or ECS Task Definitions. A new ECS Task Definition revision will be created and the ECS Service will also be updated accordingly.

_In the future, we might implement to separate service-level changes (e.g. `.units`) so it does not create new ECS Task Definition revision._

Applicable to:
- `.units`
- `.cpu`
- `.memory`
- `.env`

## App Name and Cluster Name

If you `deploy` with different app name (`.name`) and/or cluster name (`.cluster`), basically you are starting a new application (in a new cluster if you changed the cluster name as well). 

It's **highly recommended** to `delete` the app using the old configuration before you make this change. Otherwise, you will have to delete all AWS resources created for old app configuration manually. CLI will NOT delete the old resources when you `deploy` with new app name or cluster name.

## Load Balancer Changes



## Global Changes

All apps and clusters managed by CLI are specific to your AWS account/region/VPC. Therefore, if you change your AWS access/secret keys, region, or VPC IDs, you will be starting from a completely different environment. You may have to start from creating cluster(s). CLI will NOT delete anything in the old environment (account/region/VPC).

## Other Changes

All other changes in the configuration (e.g. `.docker.bin`) will not have any effects on running apps/clusters/environments.