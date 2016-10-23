**coldbrew-cli** is based on two core concepts: _clusters_ and _apps_.

<img src="https://s3-us-west-2.amazonaws.com/media.coldbrewcloud.com/assets/coldbrew-cli/concept1.png" width="350">

## Applications / Apps

An application is the minimal unit of deployment, which includes a set of configurations, AWS resources, Docker images, etc. Typically you would create an app for a project of yours, but, it's totally possible to create/manage multiple apps with a single code project.

An app is identified by its name and it has to be unique in the cluster.

## Clusters

A cluster is a set of configurations and AWS resources. A cluster can have multiple applications running. Applications running in the same cluster will share some of configurations and AWS resources (e.g. EC2 Container Instances in ECS Cluster), but, the isolation level between applications are still pretty good because they're running inside Docker containers.

A cluster is identified by its name, and, it must be unique in your AWS account and region.

_In the upcoming releases, applications in the same cluster might be able to connect or share resources between them._

