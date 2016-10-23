## Service- or Task-Level Changes

These configuration changes require ECS Services and/or ECS Task Definitions. A new ECS Task Definition revision will be created and the ECS Service will also be updated accordingly.

_In the future, we might implement to separate service-level changes (e.g. `.units`) so it does not create new ECS Task Definition revision._

Applicable to:
- `.units`
- `.cpu`
- `.memory`
- `.env`

## Load Balancer Changes

Changes that require changes in load balancer.

Configuration
- `.port`

## App-Level Changes

Configurations
- `.name`

## Cluster-Level Changes

Configurations
- `.name`
