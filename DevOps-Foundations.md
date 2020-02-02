# DevOps Foundations

## Introduction

Culture
1. team process
2. team standard
3. management style

(The three pillars of DevOps; 3 practices (Ch.3)) Infrastructure automation, continuous delivery, reliability engineering (Ch.4, 5, 6)

Common tools and practices

Moves from cloud to containers, to serverless architectures

Information security

## Chapter 1. DevOps Basics

### What is DevOps?

First, DevOps is the practice of operations and development engineers participating together through the entire service lifecycle, from the design and development process all the way to production support.

Second, DevOps is also characterized by operations staff making use of many of the same techniques as developers for their systems work.

Break DevOps into five levels: values, principles, methods, practices, and tools. (在 Ch1. DevOps Basics 的各小節中說明)

#### Why do we care?

The first reason is that it's been shown to be effective in improving both IT and business outcomes.

The second reason is that it makes your daily life easier.

### DevOps core values: CAMS
* Culture
* Automation
* Measurement
* Sharing

Kaizen: discrete continuous improvement.

### DevOps principles: The three ways

1. Systems thinking
2. Amplifying feedback loops
3. A culture of continuous experimentation and learning

### Your DevOps playbook (methods)

The five most prevalent DevOps methodologies:

1. People over process over tools

2. Continuous delivery

(In short, it's the practice of coding, testing, and releasing software frequently, in really small batches so that you can improve the overall quality and velocity.)

3. Lean management
* Work in small batches
* Work in progress limits
* Feedback loops
* Visualization

4. (Visible Ops style) Change Control
* Eliminating fragile artifacts
* Creating a repeatable build process
* Managing dependencies
* Creating an environment of continual improvement

5. Infrastructure as Code
* System treated like code
* Checked into source control
* Reviewed, built, and tested
* Managed programmatically

### 10 practices for DevOps success

10. Incident Command System (???)
9. Developers On Call
8. Public Status Pages
7. Blameless Postmortems
6. Embedded Teams
5. The Cloud
4. Andon Cords
3. Dependency Injection
2. Blue/Green Deployment
1. Chaos Monkey (???)

### DevOps tools: The cart or the horse?

... the DevOps toolchain. There's not a single tool that will do everything you need. What you want is a series of tools that can be composed into a toolchain to address your needs.

Also, keep in mind that every tool you implement has a logistics tail. That's a fancy way of saying it has an ongoing cost. It may cost money, but even if it doesn't have a list price, people in your department have to spend the time to learn it, and it's another application itself that needs maintenance, upgrades, etc.

#### Tool Criteria 
1. Programmable
2. Verifiable
3. Well behaved

## Chapter 2. DevOps: A Culture Problem

### The IT crowd and the coming storm
技術上一個人 15 min 可以做完的事，卻花了 6 weeks 在部門間公文旅行。

### Use your words
用溝通打破藩籬。

#### Blameless Postmortems
1. A description of the incident
2. A description of the root cause
3. How the incident was stabilized or fixed.
4. A timeline of events including all actions taken to resolve the incident
5. How the incident affected customers
6. Remediations and corrective actions.

#### Transparent Uptime
1. Admit Failure
2. Sound Like A Human
3. Have A Communication Channel
4. Above All Else, Be Authentic

### Do unto others

#### Trust Blockers
* Lack of Context
* Conflicting Goals

### Throwing things over walls

(Conway's Law: ... organization communication structure...)

The Westrum Model (of organizational culture):
* Pathological (power-oriented)
* Bureaucratic (rule-oriented)
* Generative (performance-oriented)

minimum viable process

The management best practices... go well with DevOps implementations
1. Reorganizing into independent cross-functional teams
2. People first (understanding the fears people have that are barriers to change and helping them through it)
3. Lean Agile processes (to keep your effort focused on value creation)

### Kaizen: Continuous improvement

Kaizen’s Guiding Principles:
* Good processes bring good results
* Go see for yourself to grasp the current situation (gemba) (現場)
* Speak with data, manage by facts
* Take action to contain and correct root causes of problems
* Work as a team
* Kaizen is everybody’s business

Kaizen process:
Plan => Do => Check => Act =>

#### 5 Whys
(When using the five whys, there's four things to keep in mind:)
1. Focus on underlying causes not symptoms.
2. Don't accept answers like not enough time. You know we always work under constraints. We need to know what caused us to exceed those constraints.
3. Usually there'll be forks in your five why's as multiple causes contribute to one element. A diagram called a fish bone diagram can be used to track all of these.
4. Don't accept human error as a root cause. That always points to a process failure, or a lack of a process with sufficient safe guards.
(A quote used in five whys activities is people don't fail, processes do.) 

## Chapter 3. The Building Blocks of DevOps

### DevOps building block: Agile

(DevOps Manifesto)

### DevOps building block: Lean

#### 7 Principles of Lean Software Development
1. Eliminate waste 
2. Amplify learning
 3. Decide as late as possible
4. Deliver as fast as possible 
5. Empower the team
6. Build integrity in
7. See the whole


Muda: work that absorbs resources but adds no value
Muri: unreasonable work imposed on workers and machines
Mura: work coming in unevenly instead of a constant or regular flow

#### The Seven Wastes (Muda) of Lean Software
Waste #1 - Partially Done Work 
Waste #2 - Extra Features
 Waste #3 - Relearning 
Waste #4 - Handoffs 
Waste #5 - Delays 
Waste #6 - Task Switching
 Waste #7 - Defects

#### Build-Measure-Learn
1. Build the minimum viable product
2. Measure the outcome and the internal metrics
3. Learn about your problem and your solution
4. Repeat. Go deep where it's needed

Value Stream Mapping, where you analyze the entire pathway of value creation, and understand what exact value's added where, how long it takes, and where waste resides in that pathway.

CAMS + Lean => CALMS

### ITIL, ITSM, and the SDLC

...that's people first and that doesn't introduce waste or bottlenecks into the value stream in the name of standards or best practices.

ITSM: IT Service Management

ITIL: Information Technology Infrastructure Library, the first ITSM framework (other frameworks, like COBIT...)
(2001: ITILv2, 2007: ITILv3, 2011: ITILv3 update as ITIL 2011)

#### ITIL phases
1. Service strategy
2. Service design
3. Service transition
4. Service operation

## Chapter 4. Infrastructure Automation

### Infrastructures as code

AWS CloudFormation

### Golden image to foil ball

#### Configuration management
* Provisioning, is the process of making a server ready for operation. Including hardware, OS, system services, and network connectivity.
* Deployment is the process of automatically deploying and upgrading applications on a server.
* Orchestration, is the act of performing coordinated operations across multiple systems.
* Configuration management itself is an over arching term, dealing with change control of system configuration after initial provisioning. But it's also often applied to maintaining and upgrading applications and application dependencies.
(There are also a couple important terms describing how tools approach configuration management)
* Imperative, also known as procedural. This is an approach where commands desired to produce a state are defined and then executed.
* Declarative, also known as functional. This is an approach where you define the desired state, and the tool converges the existing system on the model.
* Idempotent. This is the ability to execute the CM procedure repeatedly. And end up in the same state each time.
* Self service, is the ability for an end user to kick off one of these processes without having to go through other people.

CFEngine, Puppet, Chef DSL
Capistrano, Ad Hoc code...
Ghost, Common?, Tivoli, HP
Ansible, SaltStack
Rundeck

Golden Image or Foil Ball by Luke Kanies.

#### A variety of orchestrated deployment techniques
* Canery (Staged) deployment pattern: you upgrade one server in a fleet, and see how it works before upgrading the rest.
* Blue Green Deployments: Where you have two identical environments. One of which is production, and one of which is staging. New code is put under the staging environments. And then the two environments are swapped.
* Cluster immune system deployment

### Immutable deployment

Azure resource management templates

... In the container world, this is becoming even more customary, and is called immutable infrastructure for systems, and immutable delivery for apps.

Maven

Apache Hadoop, ZooKeeper

Container orchestration tools, like Mesos, and Kubernetes. There are also newer stabs at traditional CMDBs, like Tumblr's Collins project.

### Your infrastructure toolchain

Terraform, Ubuntu's Juju... (refer to handout)

To configure machines running in their environment - using tools like Chef, Puppet, Ansible, Salt, or CFEngine can help you accomplish this.

(linter) Ruby linter, Rubocop; Chef specific linter Foodcritic
(unit testing) Chefspec
(full integration testing) KitchenCI
(CMDB) Ohai, Ohai profile
(Services Directory Tools) etcd, ZooKeeper, Consul

(Docker Platform - Orchestration of containers) Docker Swarm, Google Kubernetes, Mesos
(Private Container Services) Rancher, Google Cloud Platform, Amazon ECS
Habitat

## Chapter 5. Continuous Delivery

## Chapter 6. Reliability Engineering

## Chapter 7. Additional DevOps Resources

...

## Chapter 8. 

## Conclusion