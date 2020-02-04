# DevOps Foundations: Containers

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

### When to use containers

### When not to use containers

### Use case: To container or not to container

## Chapter 2. Fundamentals of Container Building

### Building new applications using containers

### Moving existing applications to containers

### Step 1: Plan your containerized applications

### Step 2: Basics of container design

### Step 3: Consider data

### Step 4: The build

### Step 5: Consider deployment and operations

### Use case: Building a container for the first time

## Chapter 3. Leveraging Container Fundamentals

### Container applications

### Container application, example 1

### Container application, example 2

## Chapter 4. Where to Next?

### Understanding the standards

### Understanding the tools

### Understanding the process

### Understanding the skills

## Conclusion

### Next steps

