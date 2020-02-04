# DevOps Foundations: Containers

(By: David Linthicum; Released Jul 7, 2017)

## Introduction

### Welcome

### What you should know

additional courses: lynda.com

## Chapter 1. Container Basics

### Introduction to containers

Containers are just another way to deploy applications. So, it's a development paradigm where we can actually stick the application, along with some of the operating system stuff, inside a container and so it's self-contained and isolated into itself and therefore, we're able to move it from place to place.

#### Why containers?
* agility
* scalability/high availability
* cost optimization
* portability

#### Common use cases
* CI/CD automation
* autoscaling microservices architectures
* containers as a service
* hybrid cloud architectures.

#### Container advantages
* Docker tooling makes Linux container technology easy, reliable, and accessible.
* Better resource utilization, separation at process level not the OS.
* Dependencies packaged into layers.
* Multiple OSs and package version without the mess of conflicts and mismatches since they're isolated within the container.
* Portability.
* Between environments (dev, test, production. So, and that's kind of a link with devops as well.
* Between providers on-prem, traditional systems, Amazon Web Services, Google, Azure, and anybody else that supports container run time.
* Allowing building of Immunable Infrastructure.
* Once an application is in production, it cannot be changed or modified, which is an advantage.
* Updates require proper change controls and code review.
* Enables faster mean time to revenue.

### Containers vs. virtual machines

While a virtual machine is something that'll actually contain an application. It'll contain storage. It'll contain infrastructure. Where containers really kind of focus more on the application level.

<table>
  <tr>
    <td>Value</td><td>Containers</td><td>Virtual Machines</td>
  </tr>
  <tr>
    <td>Boot speed</td><td>V</td><td></td>
  </tr>
  <tr>
    <td>Footprint size</td><td>V</td><td></td>
  </tr>
  <tr>
    <td>Maturity</td><td></td><td>V</td>
  </tr>
  <tr>
    <td>Security</td><td></td><td>V</td>
  </tr>
  <tr>
    <td>Easy of patching</td><td>V</td><td></td>
  </tr>
  <tr>
    <td>Developer Agility</td><td>V</td><td></td>
  </tr>
</table>


Containers within VMs give you the best of both worlds:
Pros: Increase security; Data protection; Standard
Cons: Additional overhead; Slight performance hit

### Container basics

* Containers approach software development differently.
* It's not about managing the application development process.
* It's about structure and deployment.

Old way
* Inefficient use of resources
* Solving same problems over and over
* Patching nightmare
* High overhead on management and ops

New way (pack the binary/lib your applications need into a "Platform")
* Bring your own technologies
* Standardize
* Portability
* Roll your own PaaS

Layered Approach
* Containers use union file systems and independent layers.
* There is no overlap with files from other containers.
* Operating systems, applications, and libraries all reside in the container layer.
* Layers are cached for fast building.

### Basic container architecture

* Containers are isolated, and an instance of the OS runs within a container as well as the applications.
* However, they do share some resources.

(The diagrams: Container Reference Architecture vs. Container Ecosystem)

![Container Reference Architecture](https://github.com/zachtcho/DevOps/blob/master/ContainerReferenceArchitecture.png)

![Container Ecosystem](https://github.com/zachtcho/DevOps/blob/master/ContainerEcosystem.png)

### Container standards that matter

(orchestration layers: Kubernetes, Mesos)
(competitors to Docker: 4 OS, rocket container)

### When to use containers

It depends - They do add cost, and complexity. There should be a clear use case.

#### Why Containers?
* Manage complexity by leveraging container abstractions
* Leverage automation with containers to maximize their portability and value
* Provide better security and governance
* Provide better distributed computing capabilities
* Provide automation services that can provide policy-based optimization and self-configuration

### When not to use containers

* Applications typically need to be adapted to support a container architecture.
* You can use containers to evaluate the use case, structure, and how the application should be deployed.
* Often containers are "force fit" to a use case.
* Enterprises end up spending way too much money and time adapting apps to get too few benefits.

(So in other words, we decide to go to containers because of the whole manage by magazine concept. We think that it's the right thing to do because the excitement and amount of people out there, perhaps including myself, that are beating the container drum.)

### Use case: To container or not to container

Disruptive Vectors with Weighting (you could customize them):
* code portability
* data portability
* cloud needed features
* app performance
* data performance
* use of services
* governance and security
* business agility

## Chapter 2. Fundamentals of Container Building

### Building new applications using containers

Advantages:
* truly distributed
* scaling
* portability

Disadvantages:
* costs more
* more complex
* support varies (but getting better)

### Moving existing applications to containers

Advantages:
* allow nonportable applications to be portable
* if refactoring anyway, (then why not)

Disadvantages:
* costs more than just lift-and-shift
* more complex in terms of DevOps
* questions about the true value or portability

### Step 1: Plan your containerized applications

### Step 2: Basics of container design

#### Understand the components
* How they interoperate
* How they will behave at runtime

#### What's What?
* Images are read-only templates used to create Docker containers.
* Containers hold everything needed for an application to run.
* Registries are stateless, scalable server-side applications that allow you to store and distribute Docker images.
(Think of Docker Hub as GitHub for Docker container images.)
(A container image is to a container as a VM template is to a VM.)

### Step 3: Consider data

Data needs to be persisted in Docker for most applications.
Containers are only short-term and once a container is removed, it is gone.

=> Docker data volumes (other databases have their solutions)

### Step 4: The build

Install Docker
Build image
Run Docker image
(A Docker container is an instance of a Docker image.)

### Step 5: Consider deployment and operations

* Have to operate these containers for years and years
* Consider the Ops in DevOps and how they will be continuously improved
* Know orchestration is key to healthy container deployments and operations

#### Why do we need orchestration tools?
* Containers are a tool for isolation and portability, but by themselves accomplish nothing.
* You need to manage and autoscale your production container based on architectures.
* Modern architectures move many of the "-ilities" out of the application layer and into the orchestration tools.
* New apps should take advantage of Kubernetes (K8) (K8s) or other orchestration tools.

#### Docker Trio
* Swarm (clustering of hosts)
* Compose (app composition)
* Machine (Docker on different platforms)
...

#### Kubernetes
* Cluster abstraction model (Pods, Services, Replicators)
* Abstraction that allow focus on application development vs. infrastructure
* Fine-grained health checking
* Supports jobs and DaemonSets as well
* Built-in service discovery, deployment, and configuration maps

#### Mesos and Mesosphere
* Platform for building distributed applications
* Battle tested at Twitter, Airbnb, Netflix, eBay, HubSpot, etc.
* Mesos can be quite raw on its own.
* Mesosphere aims to ease adoption.
* Mesosphere has a much broader platform, which is focused beyond containers.
* Mesosphere is now used for MS Azure Container Service.

### Use case: Building a container for the first time

#### Docker Tool Suite
* Docker Engine
* Docker Hub
* Docker Trusted Registry
* Docker Machine
* Docker Cloud
* Docker Universal Control Plane
* Docker Compose
(Docker Datacenter platform)

## Chapter 3. Leveraging Container Fundamentals

### Container applications

* Myth one, just throw everything in a container and move it to the cloud. It's much more for moving into the cloud.
* Myth two, containers are not secure.
* Myth three, to secure containers you must run in a VM.
* Myth four, containers simplify deployments.

### Container application, example 1

* CI/CD automation
* Autoscaling microservices architectures
* Containers as a Service (CaaS)
* Hybrid cloud architecture (portability)
* Application migration
* Cost optimization

Use Case: CI/CD Pipelines
![CI/CD Pipelines](https://github.com/zachtcho/DevOps/blob/master/CICD%20Pipelines.png)

### Container application, example 2

Use Case: Autoscaling Highly Available Architectures

## Chapter 4. Where to Next?

### Understanding the standards

Docker leads the pack for today. (But it is not the only game in town.)
A robust ecosystem is needed.

### Understanding the tools

(A fool with a tool, is still a fool.)

#### Growing List of Tools
* Amazon ECS
* Azure Container Service
* Cloud Foundry's Diego
* CoreOS fleet
* Docker Swarm
* Google Container Engine
* Kubernetes
* Mesosphere Marathon
* Cloud Native Computing Foundation

### Understanding the process

* Focus on people and process
* Look at organizational patterns

#### Organizational Patterns
1. shared responsibility (Ops and Dev)
2. centralized control (Ops)
3. decentralized control (Dev or CCT)

### Understanding the skills

* Docker is developer focused.
* Architecture and design skills are needed.
* Cloud focus is helpful.

#### Docker Skills
* Developers
* Architects
* Operators
* DevOps
* Security
* Data
* Management
* Governance

## Conclusion

### Next steps

* Determine if containers are right for you
* Consider your applications and use of data
* Consider your use of cloud computing
* Consider what's important to your enterprises
* Do a POC
* Learn all you can before moving forward
* Don't get bogged down with the tools
