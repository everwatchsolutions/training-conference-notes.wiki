# VoxxedDays Banff 2018


## Anywheres and Somewheres: are there lessons for the software industry?
Mike Bauer, CTO of Arcurve Inc

Anywheres and Somewheres - concept developed by British journalist David Goodhart

Types of people
Anywheres: Portable achieved identities, educated, comfortable with new ideas

Somewheres: Geographic identity, established, find rapid change unsettling

Enterprise Companies: (Somewheres)
- Core business not driven by tech (but they need it)
- Tech change forced by outside influence
- Culture of risk avoidance
- Ex: Taxis, local store, classified ads, local paper, movie theater, classrooms

E-commerce / B2C (Anywheres)
- Tech is essential to business model
- Business model may evolve rapidly and drastically
- Culture of rapid change, fail-fast, fix it
- Ex: Uber, Amazon, Kijiji, streaming service, 

What can we take away:
- Look at the opposing view. If you are a Somewhere type of company, how can you become more of an Anywhere? What could you change? 
- As an Anywhere, what can you learn from the Somewheres? How can you incorporate the Somewheres to make you better?

## People + Tools: Building a Culture of Continuous Delivery
Adam Jordens - Netflix - @ajordens

Moment of Truth - something you choose to do, spend time with family, hike, play a game, watch Netflix 
You can only be successful as a business if you win one of those moments of truth. 

Netflix is a Media Company, a Technology Company

Their cloud migration started in 2010
Took them 6 years to fully migrate to the cloud

15% of global peak internet traffic

Netflix Open Connect - they deploy hardware to ISPs that they push data to so its closer to the client. They constantly push updates to these. 

Delivery Matters:
If you do one thing, get good at delivering. 

Things that complicate systems:
People - most problems are created by human error

Process:
Give engineers freedom and responsibilities
Context over Control - make sure you understand the larger picture
You build it, you run it

Their teams typically only have developers - you have to think of all the impacts, you don’t have an architect who’s going to watch over your shoulder

How do we make the act of deploying pain free and sufficiently boring?
- make deployments happen so often they have to be pain free
- Don’t make a lot of fan fare around deployments. They are supposed to happen and work

Netflix uses:
Jenkins, Nebula, Spinnaker , metrics (4 billion a second!), all on top of AWS

Spinnaker:
- CD pipeline and Infrastructure control pane
- Codified best practices
- Multi-cloud ( AWS, Titus, GCP, Kubernetes)
- Extensible and open source

What about ... Ansible (etc)
- They have a strong preference for Immutable Infrastructure

What about ... Terraform?
- They are pushing towards declarative resource definitions

As your deployments increase in number, your impacts go down. Their availability has gone up as their deployments have increased.

Accept Failure as Normal
- Chaos Testing (Chaos Monkey) - Introduce problems on purpose
- Region Evacuation 
- They used to warn people they were going to do these things or make these services opt in. Not any more, they just do it. 
- Incident Reviews and Learnings - learn from our mistakes 


Implement Gradual Change
- Push more often, not huge bulk changes
- Trust in the machinery (process)

Leverage Tooling & Automation
- All production deployments should be red/black
- Prefer regional deployments vs global
- Avoid deployments at peak times
- Use automated rollbacks

They build->Debian package-> docker image/ami->test->smoke test->canary deployment->all good?->deploy

Netflix Workflow Toolkit (Newt)
- Consistent bootstrapping
- Jenkins jobs
- Spinnaker Pipelines
- Container-based testing
- Documentation (mkdocs)

Titus
- Mesos Framework
- Tight integration with AWS resource types
- Came out before the open source Kubernetes

## Org Refactoring and Culture Hacking
Andrew Harmel-Law - Tech Principal @ ThoughtWorks
@al94781

“Hacking teams is almost as much fun as hacking code”

Good book: The Goal - Eli Goldratt
- Features have no value until they are in the hands of the users. So any activity spent on non-features is a waste of time. 

People placed into the same system, no matter how different, will produce the same level of results. 

How do we fix it?
- Traditional re-orgs and transformations - top down
- We (as software engineers) can do a better job: We are engineers, we are really good at pointing out things that are broken and designing systems to fix broken things. 

1. An organizations structure is best served by being in a constant state of change
2. The best people to drive these changes are those closest o the action - the makers
3. Our existing maker skills are ideally suited for this work 

Map the Human Architecture 
Don’t ever assume that other people know what every one else does
Using Circles and Roles, you can group all the things your team/org does. 
Book: Holacracy 

Read the Dynamic System
You need to observe the dynamic system to see if you are making things better or worse. 

Make the Right Change
Look at how you can seperate the problems into different threads that make sense. Can you automate some but not others?
- See the power of the small change, but the right change. 
- Observe the impact on the goal
- Maintain quality
- Watch for feedback

Books: 
Thinking in Systems
The Goal
The Fifth Discipline
The Toyota Way

Kill Consensus
It’s hard to get consensus - meetings
The advice process:
- Anyone can make any decision after seeking advice from everyone who will be meaningfully affected, and those with expertise.

Try it: maybe start with architecture decisions. 
As you do this, you’ll see better decision, more ownership, speed and transparency. 

Google Advice Process

Beyond Delegation
Culture: of
The best way to help us is for other to make transparent as many processes and open up as many data stores as possible and then trust us to get on with improving things. 

It’s about Power

Devolution beats Delegation:
- don’t just give someone a task to do, give them the power to make the changes to solve the problem the right way. 

Advice Process++:
- Power will be initially held by managers/leaders
- Role-models will be required
- It’s a safe way to transfer power (and a gateway drug)

Circles and Roles++:
- Invite co-workers
- invite new owners
- Make / encourage changes
- Let hierarchy emerge as, where and when required


Other books: 
Turn the ship around
Reinventing organizations 

## Augmented Intelligence - Using Cognitive Technologies to make smarter, faster users
Quorum - Land Management

Challenges in adopting AI
- The technology is changing so rapidly
- Hard to integrate Ai with existing processes
- Expertise is expensive and there aren’t many people that have it
- Managers don’t understand it
- Latest tech is immature
- Many of these tech stacks require you to rethink how you are doing things

Cognitive Technologies include:
- Machine Learning
- Artificial Intelligence
- Deep Learning Neural Networks
- Natural Language Processing
- Computer Vision / OCR
- Robotic Process Automation (RPA)

What are the benefits of integrating these technologies?
- Replacing people - 

State of Enterprise Software
- Mostly CRUD application and they are horrible
- Enterprises usually don’t want to fix things that are “working” 
- But at the same time, they want to use AI to solve their problems and throw $$$ at it

Land Management
- The System of Record for Oil and Gas companies.  How much their land it worth, what’s left in the well, what’s the land worth, etc. 
- Deals with contracts, documents, GIS data, broker management, obligations, payments

A big part is having a person read a legal document and then enter the info into a system. They even have documents from the 1800’s that are still valid. 

How can we make it better?
- How do you OCR old leases?

Innovation Adoption Methodology
- Ideation:
    - Tech Feasibility
    - Value Proposition 
    - Key Questions
    - Innovation Opportunities 
- MVP/Preview - Incubation 
- Beta - Implementation

Software challenges:
- Data & Integration
- No brute force - ocr with keywords and regex 
- User proficiency - the younger crowd doesn’t have the expertise to help train the models, the older generation doesn’t want to change
- External Factors - technology keeps changing
- Data Quality is a never ending challenge

Human Centered Design Approach
- Emphasize with the user. Check it out on YouTube
- 3 stages:
    - Discover
        - Explore, Listen, Research, Understand
    - Design
        - Create, Prototype, Test, Iterate
    - Deliver
        - Build, Implement, Transition
        - Measure
- Get to the fundamental problem, rather than solving for a symptom 

Raise your users understandings of the technology so they can suggest solutions on how to use the technology to solve their problems better


Leverage user experience, demonstrate wins:
- Show the importance of their effort. Let your users in on the metrics.  Show them that the work they are doing to train the system is making their job easier/faster. 
- Leverage the user, they are the best to train models, give feedback and surface new patterns. Gamify their experience
- Replace monotonous activities with creative ones. 

Build for speed, measure adoption
- Eat your own dog food 
- Make it modular and ship always. It’s ok to throw things away

Users have baggage, be willing to adapt to them

They are using Spacey for NLP/OCR. 

## Tech for Gen-Z

Adasteam.com

Different tech:
- Google Cardboard - VR
- Drones - There are Bone Drones that allow kids to build drones
- Cozmo
- OzoBot
- Sphero 
- Arduinos
- Mindstorms
- TinKerCad - friendly 3D modeling software 
- Bitsbox
- Minecraft
- Roblox
- Computer Virus Handshake Murder
- HTML Websites
    - Mozilla thimble
    - Codepen
- Prenda’s Code Club
- micro:bit
- Jetpack Jumper - tutorial to make a game, block code
- Blockly Games - create block code games
- Kodu - 3D game environment to make an xbox game - use a xbox controller to code
- Scratch - block coding

Why is it important to get kids involved in coding?
- early influence makes it easier
- How we frame computer science changes their view of it. Is it fun (cosmo, lego?) or is it “science”/nerdy?
- Tech should be inclusive, fun, and interesting

Collaborative Coding - like in Minecraft your friend could help you build a circuit. 

Canada Learning Code is another resource

## Practicing to be Perfect - Improving how you work through deliberate practice
Andy Ennamorato - Cloudabilty

We practice in other areas of our lives, what about software?

As developers, we are performers. We don’t often get to just play around, we have to produce code and ship it. 

There is a theme of practice to be at the top of your game. (He had many examples of sports, comedians, professionals, etc)

1. Develop skills others have figured out how to do (with a coach)
2. Practice outside your comfort zone and constantly try new things. Generally not enjoyable
3. Well-defined, specific goals to improve target performances 
4. Deliberate, requires attention
5. Feedback and modification or efforts in response to that feedback
6. Produces and depends on effective mental representations
7. Focus on particular aspects of skills and work to improve them specifically

Mental Representations:
How do we visualize or think about the problem in our minds
Mapping them to other familiar problem sets

Breakdown goals into to smaller pieces

Deliberate Practice as a developer
Kata:
- Codekata.com
- Codewars.com
- Can be repeated a lot
- Feedback is continuously available

Mentoring
- exercism.io

* Code Reviews / PRs
* #100DaysOfCode
* CodePen/CodeSandbox/Repl.it

Develop skills others have, figure out how they did it

Deliberate Practice as Teams:
Mentoring, Paring
Debt reduction
Performance improvements
20% time
Spikes/tracer bullets

Deliberate Practice in Organizations:
Big ideas don’t happen with just 1 person or in a single instant. 
Have people work on things that could turn into past performance to help in something new. 
Training, hackathons
Kaggle.com

He played with a few things, but one was UP. https://github.com/apex/up super simple way to deploy to lamdba, AWS, etc 

Zeit.co/now - global serverless deployments

Myelin and your brain. There is a cool blog post by Buffer about it. Practicing makes you smarter, physically changes your brain. 

# —-——— Day 2 —————

## Sending messages to the future

He thinks Reactive is the way to go

Software systems are defined by the data stored in it the messages flowing through it

Time is an integral part of all systems. We often want to do something after some amount of time has passed.  

He argues that making time arithmetic operations are hard to get right. Time zones, DST, etc all complicate it. 

Rather than doing things like:
If( message.date() > now - timeout) {
  DoThing()
}

You would instead do:
SendToFuture(timeout, DoThingEvent(message));

Rather than doing things like pulling batch item/events within a time window, he had a lot of example where he would just have a collection of the things to count and then in the future, on a timeout for instance, remove the ones that times out from the collection.  Then you can just look at the collection for the things to operate on. 

Deferring messages to the future allows you to handle more messages because they are just sitting out there waiting until their time. He used the example of a juggler. You hand him a ball and he throws it in the air and it will come back down in 30 mins. Hand him  another ball and he throws that up and it will come back in 30 min. The catching hand is empty until the messages come back. I’m not sure I see how this is different than just handing to the next hand though...i guess you could have messages with different priorities that are handles differently. 

In RabbitMQ there is a timeToDeliver attribute

In RabbitMQ you could create bindings to go to a direct forward or to a time deferred queue by using routing keys.  

You could even cascade these routing patterns together to chain the delays together. 

I was worried about what happens if your time delayed queue get corrupted. But I guess it’s no different than your non-delayed queue getting corrupt. 

Real-time communication in event driven systems
Andrew Sullivan - quorum software

He was building an app for the demo.  This was the architecture. 

￼

They are using Service Fabric from Microsoft (his experience is with .net)
* Service communication
* Service discovery
* Telemetry
* Provision/upgrade
* Testing locally
* Manage downtime’s
* Scaling in/out

## Kubernetes, Draft and Helm
Raghavan “Rags” Srinivas - Microsoft
Rags@microsoft.com - @ragss

Why containers?
- Repeatable execution
    - Immutable env

He is flying through slides, but they are good slides. Should try to get them

He says Kubernets has pretty much won. Kube is the defacto standard 
- Portable
- Extensible
- Self-healing

Helm:
Kubernets Package Manager (like apt-get for kubernets)
You can just install apps thought helm. Like helm install mysql 

Helm Charts - Application definition

Draft: Streamlined Kubernetes Development
Developer workstations cannot mimic production
Similar to vagrant. `draft up` 

Hands on lab:
Github.com/ragsns/dockeronazure

`draft create` -> `draft up` -> `draft connect` 

the draft up builds the docker image and uploads it to the container registry. Seems very similar to the mvn plugin we used. 

draft connect make the application available on your local machine though some random port.  

You can get helm to do roll backs for you
`helm history appname`
`helm rollback ...`

Draft will create all the boilerplate services for you too. Like the load balancer. 

Training for Kubernetes: http://container.training/

## Graal: How to use the new JVM JIT Compiler in real life
@chrishalinger - Twitter
(He really knows his stuff when it comes to java compilers)

Graal is an umbrella term for 3 projects. The VM, the JIT compiler, substrate

Written in Java

JEP 295- ahead of time compliation
JEP 317: experiential JIT compiler

Using Oracle Cloud to spin up a vm, install everything to run his demo. 

He really thinks Graal should replace C2 compiler

Graal is already very stable. Twitter is already using it for many of their major services in production. They save a lot of money by doing this. “Twitter’s quest for the wholly graal runtime” https://www.youtube.com/watch?v=G-vlQaPMAxg

Old JIT compilers were not optimized for any languages but java.  

java —list-modules | grep jdk.internal.vm

Find how to enable Graal: http://openjdk.java.net/jeps/243
-XX:+UnlockExperimentalVMOptions -XX:+EnableJVMCI -XX:+UseJVMCICompiler -Djvmci.Compiler=<name of compiler> (there is only one compiler - graal, so you can remove the last option)

JVMCI is lazily initialized, it only happens at tier 4. So you won’t see it until you are actually doing more complicated things

Graal is just another java application running in your JVM

Java heap usage: 
- it’s written in java, so it will use java heap memory
- There will be more garbage collection at start up, but that’s ok cause once all the compilation is done, you’re good

He used scalabench to show differences with the default c2 JIT compiler and Graal. 


