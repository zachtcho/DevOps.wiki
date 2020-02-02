# DevOps Foundations

## Introduction

Culture
1. team process
2. team standard
3. management style

(The three pillars of DevOps) Infrastructure automation, continuous delivery, reliability engineering (Ch.4, 5, 6)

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

### ITIL, ITSM, and the SDLC

## Chapter 4. Infrastructure Automation

## Chapter 5. Continuous Delivery

## Chapter 6. Reliability Engineering

## Chapter 7. Additional DevOps Resources

...

## Chapter 8. 

## Conclusion