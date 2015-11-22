[**HOME**](Home) > [**NFJS 2015**](NFJS 2015) > [**Building a Microservices Architecture**](Building a Microservices Architecture)

Neil Ford

###SOA
We started with a Service Orientened Architecture.  Why?

- Reuse


What doesn't work in a SOA

- Incremental Change
- Operational Complexity

Having a large SOA with shared resources doesn't scale well. He used the example of airlines put under stress when the Icelandic volcano errupted.  They had too much load all at once on a single resource (customer lookup).  

Architecture is abstract until it is operationalized.  

###Domain Driven Design
Take the logical ideas of DDD and the practices of Continouious Delivery and you get Microservices.  

Sometime you have an API layer that crosses all the services - there is no intelligence in the API layer.
Usually the communication layer between the API and services is REST or a lightweight message bus. 
DDD Bounded Context remains physical - Each service has it's own data store. 

Service Orchistration always happens Service-to-Service.  There is no over all coordinator. 

###Products, not Projects

Amazon has a rule: You build it, you run it.  
Also their team size follows the 2 pizza rule.  No team should be larger than 2 pizzas could feed. 
Put the pain close to home. If you have to get up in the middle of the night to fix it, you'll work harder to make it better.  If your small team see's your struggle, it because more human and closer to home.  

Conways Law
Organizing people in cross function teams.  Don't have a DBA team and a UI team.  Have a Sales team, Customer team, each has the people it needs.  

On demand scalability is an operational concern, not an architecture.  

###Smart Endpoints, dumb pipes
HTTP REST or lightweight messaging bus.  Don't use an ESB, too much gets built into an ESB and it becomes a anchor. 

###Standardize on integration, not platform
embrace  polyglot solutions where sensible.  

###Decentralized Data Management
ACID vs BASE
Basic Availability
Soft-state
Eventual Consistency

A lot of microservices are Eventual Consistency archs. 
Avoid distributed transaction if at all possible.  

###Decentralized Governance
All services to make their own decisions.  
In a monolithic, if you need a ORM, you have to pick the one with the most features because it has to support all services. 
In a microservices arch, each service can pick what works for them.  

##Benefits of Microservices
It's the first post-devops created architecture
Allows you to "right size" the pieces that makes sense. 
Asynchronicity - Timely partial results are preferred over slow complete results. 

CQRS Pattern
http://martinfowler.com/bliki/CQRS.html

Complected Deployments
Evolutionary Architecture

- Components are deployed
- features are released
- applications are composed of routing - you can get rid of services that are no longer used (but only if you track metrics on who's using what)

Less risk as you decouple your services.  Deploying a monolith is all risk, it either works or it doesn't. 

Monitoring is a big deal, but it is harder in a Microservices Architecture. 

- Logstash
- Kibana

You need to be able to aggregate monitors to get a rolled up picture. 

Use Synthetic transactions to test. 
Use Correlation IDs to help you follow requests though an architecture

There is a good book called "Release It" that talks about a lot of these devops ideas. 

###Shared Nothing Architecture
Well, not really.  You have things like all services need to report metrics, use the same integration points, etc.  These are things like Service Templates which Dropwizard can give you. 
Never put any shared domain classes in a service template. 

###Orchestration
The service knows how to start and enact the orchistration. i.e. Change address service knows is has to notify other services of the change. 

###Unit testing
you likely want to test you domain services with the most rigor. 

###Integration Testing
between services or to external services. 
Between service and datastores. 

###Component testing
have different configurations - use an in memory DB, sub services. This can add complexity though. 

###Consumer Driven Contracts
You clients provide you with tests that you agree to always make pass. 

## Deployment

- All services should be deployed the same way.  Don't make someone have to understand all the differnt underlying architectures. 
- Don't let changes build up. 
- Service discovery
- Service visualization
- Tools: [http://www.devopsbookmarks.com](http://www.devopsbookmarks.com)

## Service Based Architecture
A Microservices architecture with some comprimises.  Like shared DB, composed services, etc.
He has a migration plan in his slides showing how you could splith a monolith into a Services Based Arch. 




