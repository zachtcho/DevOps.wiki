# DevOps Foundations

(By: James Wickett and Ernest Mueller; Released Nov 22, 2016)

## Introduction

### Welcome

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

### Small + fast = better

* Continuous Integration is the practice of automatically building and unit testing the entire application frequently. Ideally on every source code check in.
* Continuous Delivery is the additional practice of deploying every change to a production like environment, and performing automated integration and acceptance testing.
* Continuous Deployment extends this, to where every change goes through full enough automated testing. That it's deployed automatically to production.

Continuous Delivery has the following benefits:
1. Time to market goes down
2. Quality increases not decreases
3. Limits your Work In Progress
4. Shortens lead times for changes
5. Improves Mean Time To Recover (MTTR)

### Continuous integration practices

Continuous Delivery:
Code => Build => Unit Tests => Code Validation => Packaging => Artifact (?)

(看起來，重點是：把 task 切成有價值的獨立 sub-tasks)

To successfully perform Continuous Integration:
1. Builds should pass the coffee test (< 5 minutes)
2. Commit really small bits
3. Don’t leave the build broken
4. Use a trunk based development flow (branch-based vs. trunk-based)
5. Don't allow flaky tests, fix them!
6. The build should return a status, a log, and an artifact

### The continuous delivery pipeline

To successfully perform Continuous Delivery:
1. Only build artifacts once
2. Artifacts should be immutable
3. Deployment should go to a copy of production before going into production
4. Stop deploys if it a previous step fails
5. Deployments should be idempotent (等冪。In other words, redeploying should leave your system in the same state.)

Once you've planned out your CD pipeline, trace a single code change through it and answer these two questions:
1. Are you able to audit a single change and trace it through the whole system? This is going to be called your cycle.
2. And how fast can you move that single change into production? This is your overall cycle time. (Focus on cycle time.)

### The role of QA

#### Types of Testing:
* Unit Testing
* Code Hygiene (...the sum of the best practices from your development community for the particular language or framework that you're using. It is usually accomplished through linters, formatters, banned functions checks)
* Integration Testing
* TDD / BDD /ATDD (The flow with Test-Driven Development is that you start with the desired outcome written as a test. You then write code to pass the test, and then you rinse, wash, and repeat. Behavior-Driven Development: work with the business stakeholder to describe the desired business functionality and expresses the test in a DSL that is pretty close to the English language. Acceptance-Test-Driven Development finds scenarios from the end users' perspective. You write automated tests with examples of these use cases, and then running them repeatedly while the code is being developed.)
* Infrastructure Testing (...starting up a host and running the configuration management code, running all the tests, and then turning it all off.)
* Performance Testing (dedicated performance test: load tests, stress tests, soak tests, and spike tests.)
* Security Testing (...as a simulated attack test)

For item 1~4, 3 strategies to deal with slow test for not break 5-minute coffee rule:
1. Use nonblocking tests in your pipeline
2. Use time-scheduled testing (aka a nightly testing suite)
3. Use monitoring to accomplish some test goals

### Your CI toolchain

The idea of a pipeline is a series of phases each backed by a specific tool. - Let's look at the six key phases for continuous delivery and the tooling that's associated with it. The key areas are:
* Version Control (Git, GitHub, BitBucket)
* CI Systems (Jenkins, GoCD, Bamboo, TeamCity, TravisCI, CircleCI)
* Build (Make/Rake, Maven, Gulp, Packer)
* Test (unit testing: Junit... ; code hygiene: golint/gofmt, RuboCop; integrate testing: Robot, Protractor, Cucumber, (Selenium for UI testing), Sauce Labs, infrastructure testing: KitchenCI; performance testing: ApacheBench, JMeter; security testing: outside end - Galen(?), Mitten(?), code inspection - Brakeman(?); Vagrant, Otto, Docker Compose)
* Artifact repository (Artifactory, Nexus, Docker Hub, AWS S3
* Deployment (Rundeck, UrbanCode, ThoughtWorks, Deployinator)
(Refer to handout)

## Chapter 6. Reliability Engineering

### Engineering doesn't end with deployment

... it's increasingly rare for outages and production problems to be caused by the infrastructure. ... it's not an exaggeration to say that 90% of production issues are software problems. ... But in traditional IT when reliability, performance, or security are mentioned they sometimes can get referred to as non-functional requirements. ... many product managers don't even consider them to be part of their responsibility.

#### Key success metrics
* Deployment frequency
* Lead time for changes
* Change failure rate
* MTTR
(* MTBF)

Patrick Debois identified four key areas of DevOps:
* extending delivery to production
* extending feedback from operations to development
* embedding development (knowledge) into operations
* embedding operations (knowledge) into development

=> design for operation, and operate for design

### Design for operation: Theory

(Refer to handout)
Release It!
* application first approach
* integration points is the number one cause of issues in an architecture
* cascading failure based on an issue with an integration point is the number one threat to stability in a layered architecture...
* circuit breaker functionality

12factor.net
Factorish GitHub project

... dev comes from school, ops comes from the street. Developers tend to come from comp sci backgrounds, but a lot of system administrators are self taught, and so brushing up on theory is very important.

### Design for operation: Practice

Operations experience:

#### 1. The hard truth is that all systems fail.
Approach: deliberate adversary; example: Chaos Monkey
"If it hurts, do it more often." The best way to avoid failure, is to fail constantly.
Many new architectures avoid the trap of single points of failure, by replicating everything. Cassandra (a big data solution)...

#### 2. Performance
code profiler
application performance management (APM) tool
The general approach however, is make sure you have operational expertise incorporated into the development phase of your product, and that you design in performance and availability from the beginning.

#### 3. Maintenance

### Operate for design: Metrics and monitoring

How complex systems fail?

#### The 6 Monitoring Areas
1. Service Performance and Uptime
2. Software Component Metrics
3. System Metrics
4. App Metrics
5. Performance 
6. Security

#### 5. Performance
RUM (Real User Monitoring)
* Linting
* Code formatting
* Banned function checks

#### 6. Security (monitoring)
4 keys areas:
1. System (bad TTL, SSL settings; open ports and services...)
2. Application (XSS, SQL injection...)
3. Custom events in application (password resets, invalid logins, new account creation...)
4. Anomalies (HTTP 401s, Access stems from irregular IP segments...)

Overmonitoring

### Operate for design: Logging

#### The 5 Ws of logging
* What happened
* When it happened
* Where did it happen
* Who was involved
* Where the entity came from

Logging can be used for lots of purposes, ranging from audit to forensics to trouble shooting, resource management, to intrusion detection to user experience.

One of the first goals in any environment is centralized logging. Sending all the logs, via syslog or store and forward agents, to a centralized location, that's key but how you do it is important.

#### 5 principles
1. Do not collect log data if you never plan to use it.
2. Retain log data for as long as it's conceivable that it could be used.
3. Log all you can, but alert only on what you must respond to. (Clearly define your log levels, error, warn, info...)
4. Don't try to make your logging more available or more secure than your production stack.
5. Logs change.

... monitoring, metrics, and logging are three feedback loops that bring operations back into design. (Remember, the other processes that can create feedback loops, such as incident command system, blameless postmortems, and transparence uptimes, which we've discussed elsewhere in the course.)

### Your SRE toolchain

#### Monitoring
SaaS monitoring: Pingdom, Datadog, Netuitive, Ruxit, Librato, New Relic, AppDynamics
Open source monitoring: statsd, ganglia, graphite, and grafana; InfluxDB, OpenTSDB, metrics.dropwizard.io

#### Metrics
Icinga, Sensu, Nagios, Prometheus, Sysdig

#### Logging
Splunk, SumoLogic, Logentries, ELK Stack

??? PagerDuty, VictorOps, Flapjack, StatusPage, Rerun, Rundeck

## Chapter 7. Additional DevOps Resources

### Unicorns, horses, and donkeys, oh my

There are three conferences that I highly recommend, DevOpsDays, Velocity, and DevOps Enterprise Summit (DOES).

There's technology-specific events like ChefConf (and PuppetConf?) or AWS re:Invent.
There's events like Monitorama, Surge, Scale, Structure. They all focus on certain aspects of DevOps.
And other conferences now have a DevOps track like RSA and GlassCon in the security space.
devopsconferences.org
User groups: check meetup.com and ask around. There are DevOps and other related meetups in many cities.

### The 10 best DevOps books you need to read

(Refer to handout)
10. The Visible Ops
9. Continuous Delivery
8. Release It!
7. Effective DevOps
6. Lean Software Development: An Agile Toolkit
5. Web Operations
4. The Practice of Cloud System Administration
3. The DevOps Handbook - How to create world-class agility, reliability, and security in technology organizations.
2. Leading the Transformation
1. The Phoenix Project

### Navigating the series of tubes

Twitter is the most active social network, DevOps wise, so I'll mention important Twitter handles as I go.

The best single source is pretty old-school. It's an email newsletter. DevOps Weekly (devopsweekly.com) is a great weekly email newsletter...

As for general purpose websites... I'd say the primary one is devops.com, an aggregator site run by Alan Shimel...
There's a couple other generic tech aggregators with DevOps channels like DZone and InfoQ.

Podcast: devopscafe.org , theshipshow.com , arresteddevops.com , foodfightshow.com (Chef-centric) , devopsmastery.com

blogs: kitchensoap.com , itrevolution.com/devops-blog , dev2ops.org , continuousdelivery.com/blog , Stochastic Resonance: goo.gl/B6dN0s , jedi.be/blog , morethanseven.net , theagileadmin.com (講師本人)

## Chapter 8. The Future of DevOps

### Cloud to containers to serverless solutions

Public cloud is a cloud that someone else builds and operates.
Private cloud is one you build out and host in your own corporate data center.
Hybrid cloud is the common practice of using some mix of these.

Basically, you bundle the app and its dependencies into a container and use that as the deployable artifact.
In cloud, new servers show up every day and take five minutes to provision. Now containers show up every couple minutes and take seconds to provision.
Just as cloud is a forcing function to adopt config management, containers are making orchestration and microservice patterns necessary.
We also find ourselves moving towards the immutable infrastructure deployment pattern with Docker.
The complexity of many config management systems has become a drag on agility. Docker containers are more composable and allow greater independence.

People aren't done fighting about the definition of server-less yet, it's also known as functions as a service (FaaS) or nanocompute...
Martin Fowler explains them as instead of relying on long-running virtual machines, server-less applications are invoked and provisioned as they're called and are de-provisoined afterwards. - AWS Lambda, Firebase, and Google Cloud Function are examples of server-less architectures.

### The rugged frontier of DevOps: Security

The Rugged Manifesto
... deputizing a security champion in each group.

compliance auditors need to understand the system - defined automation vs. discover-based auditing

continuous delivery - DevOps Audit Defense Toolkit

In CICD we move security testing from the end of the cycle to the left. There  are four key areas: software supply chain, security regression testing, environment validation, and attack testing.

Continuous Audit

## Conclusion

### Next steps: Am I a DevOp now?
