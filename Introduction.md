Titanoboa is fully distributed, highly scalable and fault tolerant workflow orchestration platform. It employs hybrid iPaaS and FaaS concepts and runs on the JVM. You can run it on your laptop, on-premises or in a cloud.

# Philosophy 

## Immutability and Functional Principles
titanoboba.io started off as an experiment: how would a workflow engine or a batch processing engine (e.g. [Spring Batch](https://spring.io/projects/spring-batch)) look like if it was written following [functional programming ](https://en.wikipedia.org/wiki/Functional_programming) principles with a strong focus on immutability? Since titanoboa processes workflows in immutable way, it can be be fully distributed. Even titanoboa cluster operates in immutable master-less way so there is no limit of the scalability or the number of nodes you can add.

## Modularity
titanoboa is platform-agnostic. It does not expect you to run certain type of database or message provider. It is just a simple jar file and you can run it as such with no external dependencies - which is great for agile development & testing. You can use your own choice of message broker if you want the workflows to be distributed across multiple nodes as well as you can use your preferred database to archive the workflow jobs into.

## Did we drink the PaaS/FaaS/Serverless/Kubernetes Kool Aid?
titanoboa approaches these problems in a bit [naughty](http://www.paulgraham.com/founders.html) way: instead of running a bunch of microservice instances for each (pre-compiled) step of a workflow and orchestrating the flow (as AWS [step functions](https://aws.amazon.com/step-functions/) so) a titanoboa server instance can process any workflow step you throw at it - if you wish (and allow it in production, which you may not) - you can even let it compile and execute new workflow/step code you throw at it during runtime. And you can allow this to happen only for workflow code that comes form your trusted (and tested) repository. This way no downtime (and pretty much no deployment) is required to deploy new workflows on running titanoboa nodes! Also, running multiple versions in parallel is trivial.