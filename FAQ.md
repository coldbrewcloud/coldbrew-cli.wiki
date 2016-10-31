#### What do I need to use **coldbrew-cli**?
- Docker and AWS. _More specifically..._
  - [Docker](https://www.docker.com/) installed in your system
  - Either local Docker image to push or `Dockerfile` of your application
  - Your AWS access keys

#### What languages tech stacks does **coldbrew-cli** support?
- You can write your applications in any languages or tech stacks as long as it can be Docker-containerized.

#### Is **coldbrew-cli** free?
- Yes. Using **coldbrew-cli** to deploy Docker containers on your _own_ AWS environment is completely free. _Pretty obvious, but, you still have to pay for your AWS costs (like EC2 Instances, ELB Load Balancers, etc). There's nothing we can do about it._

#### Why did you make this tool?

- After building and running several production-level backend services using different tech stacks on different platforms like AWS (EC2/ECS), Google Cloud, Kubernetes, Mesos, etc for years, I saw some patterns that could be simplified and automated. And, as a developer, I always wanted a **simple** tool that lets me deploy my containers on a scalable server environment _(which happen to be AWS most of the time in my case)_ using well-known best practices. DevOps work is _really_ fun, but, at the end of the day, I always wanted to focus more on the application development side.
- Also I wanted to build the tool that does not involve too many high-level abstractions, because that typically comes with a learning curve and certain maintenance costs _for the tool itself_. I understand that's almost inevitable to support more complex use cases, but, I believe there can be a simple _(but balanced)_ approach that can cover 80% _(or even 90%)_ of such use cases. I'd like a tool that solves 90% of my problems and still does let me do the rest. _I like the products from [HashiCorp](https://www.hashicorp.com/) for that reason._

#### Which AWS regions does **coldbrew-cli** support?
- You can use **coldbrew-cli** in all [AWS regions that support ECS](http://docs.aws.amazon.com/general/latest/gr/rande.html#ecs_region).

#### How do I contribute to **coldbrew-cli**?
- Please make a pull request.

#### I need help!
- Please [create an issue](https://github.com/coldbrewcloud/coldbrew-cli/issues/new).