## Microservices - Articles, Blogs, Github
* [Microservices - Martin](https://martinfowler.com/articles/microservices.html)
* [Implementing Domain-Driven Design for Microservice Architecture | Github](https://github.com/ernesen/DDD)
* [Pattern: Microservice Architecture](https://microservices.io/patterns/microservices.html)
* [FTGO example application - Microservice patterns book | Github](https://github.com/microservices-patterns/ftgo-application)
* https://www.dotnetcurry.com/microsoft-azure/microservices-architecture
* https://docs.microsoft.com/en-us/dotnet/architecture/microservices/multi-container-microservice-net-applications/microservice-application-design

## Books
* [5 best books](https://towardsdatascience.com/5-best-microservices-book-db981ef9c433)
* [Microservices book - Saw Newman](https://learning.oreilly.com/library/view/building-microservices-2nd/9781492034018/ch02.html#idm45112649291336)

## Videos
* [Master Microservices with Spring Boot and Spring Cloud | in28Minutes | Udemy](https://www.udemy.com/course/microservices-with-spring-boot-and-spring-cloud/)
* [Microservices: Clean Architecture, DDD, SAGA, Outbox & Kafka | Ali Gelenler | Udemy](https://www.udemy.com/course/microservices-clean-architecture-ddd-saga-outbox-kafka-kubernetes/)
* [Event-Driven Microservices: Spring Boot, Kafka and Elastic | Ali Gelenler | Udemy](https://www.udemy.com/course/event-driven-microservices-spring-boot-kafka-and-elasticsearch/)
* [REST API following CLEAN ARCHITECTURE & DDD Tutorial | Amichai Mantinband | Youtube](https://www.youtube.com/playlist?list=PLzYkqgWkHPKBcDIP5gzLfASkQyTdy0t4k)
* [Clean Architecture & DDD Series | Milan Jovanović | Youtube](https://www.youtube.com/watch?v=tLk4pZZtiDY&list=PLYpjLpq5ZDGstQ5afRz-34o_0dexr1RGa)
* [Spring Boot Microservices Level 1: Communication and Discovery | Youtube | Java Brains](https://www.youtube.com/playlist?list=PLqq-6Pq4lTTZSKAFG6aCDVDP86Qx4lNas)
* [Spring Boot Microservices Level 2: Fault Tolerance and Resilience | Youtube | Java Brains](https://www.youtube.com/playlist?list=PLqq-6Pq4lTTbXZY_elyGv7IkKrfkSrX5e)
* [Spring Boot Microservices Level 3: Microservice configuration | Youtube | Java Brains](https://www.youtube.com/playlist?list=PLqq-6Pq4lTTaoaVoQVfRJPqvNTCjcTvJB)
* [Microservices using SpringBoot | Full Example | Youtube](https://www.youtube.com/watch?v=BnknNTN8icw)
* [Top 25 Microservice Interview Questions Answered - Java Brains | Youtube](https://www.youtube.com/watch?v=o36vWQCRrp0&t=21s)

## .NET Microservices
* [.NET Microservices: Architecture for Containerized .NET Applications](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/)
* [dotnet-architecture / eShopOnContainers | Github](https://github.com/dotnet-architecture/eShopOnContainers)
* [Create microservices with .NET and ASP.NET Core](https://docs.microsoft.com/en-us/learn/paths/create-microservices-with-dotnet/?WT.mc_id=friends-0000-NANIL)

## Application architecture patterns - Clean, Hexagonal and Onion Architecture, Decomposition strategies
* [Clean Architecture - ASP.NET Web API - Amichai Mantinband | Video](https://www.youtube.com/channel/UClz49zOCnzsclUJY-t62lIw)
* [The Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
* [The Onion Architecture : part 1](https://jeffreypalermo.com/2008/07/the-onion-architecture-part-1/)
* [How to Build Microservices Using Onion Architecture: Hands-On Experience](https://www.sam-solutions.com/blog/building-microservice-with-onion-architecture/#:~:text=The%20idea%20of%20the%20Onion,core%2C%20which%20is%20the%20domain.)
* [10 Best Software Architecture Patterns You Must Know About](https://www.favtuts.com/10-best-software-architecture-patterns-you-must-know-about/)

#### Questions:
* What would be the architecture of your microservice?  What are the different ways to implement a microservices architecture pattern? 
  -API REST-based topology, application REST-based topology, and the centralized messaging topology
  -https://learning.oreilly.com/library/view/software-architecture-patterns/9781491971437/ch04.html#idm46407727554064
* What are the challenges in designing microservices? logging, inter communication, tracing issues, if one service is down request can't be processed.
* What are the differences in layered, onion, hexagonal and clean architecture patterns?
* what are the challenges you may face while decomposing application into microservices?
* What is the difference between SOA and microservice architecture?

## Interprocess communication in a microservices architecture
#### Communicating using the synchronous Remote procedure invocation pattern
##### REST, gRPC 
##### Fault tolerance and resilience - Handling partial failure using Retry & Circuit Breaker Patterns
* [Implement the Circuit Breaker pattern](https://docs.microsoft.com/en-us/dotnet/architecture/microservices/implement-resilient-applications/implement-circuit-breaker-pattern)
* [Retry & Circuit Breaker Patterns in C# with Polly](https://medium.com/@therealjordanlee/retry-circuit-breaker-patterns-in-c-with-polly-9aa24c5fe23a)
* [C# – How to use Polly to do retries](https://makolyte.com/csharp-how-to-use-polly-to-do-retries/)
* [C# – Circuit breaker with Polly](https://makolyte.com/csharp-circuit-breaker-with-polly/)
* [How To Integrate Circuit Breaker And Retry In A Spring Boot Application Using Resilience4J | youtube](https://www.youtube.com/watch?v=RZFJLeHf5kw)
* [Circuit Breaker And Retry with Spring Cloud Resiliance4j](https://refactorfirst.com/spring-cloud-resiliance4j-circuitbreaker-and-retry.html)
##### Service discovery

#### Communicating using the Asynchronous messaging pattern
##### Broker based messaging - Kafka message broker
* [Using Apache Kafka with .NET](https://www.red-gate.com/simple-talk/development/dotnet-development/using-apache-kafka-with-net/)
* [Working with Apache Kafka in ASP.NET 6 Core](https://www.codemag.com/Article/2201061/Working-with-Apache-Kafka-in-ASP.NET-6-Core)
* [Spring Boot + Apache Kafka Hello World Example](https://www.javainuse.com/spring/spring-boot-apache-kafka-hello-world)

##### Transactional messaging

#### Websocket server and angular client 
* [Building a WebSocket Server in a Microservice Architecture](https://betterprogramming.pub/building-a-websocket-server-in-a-microservice-architecture-50c6c6432e2b)
* [Spring Boot + Angular 8 + WebSocket Example Tutorial](https://www.javaguides.net/2019/06/spring-boot-angular-8-websocket-example-tutorial.html)
* [STOMP Over WebSocket](http://jmesnil.net/stomp-websocket/doc/)
* [Using WebSocket to build an interactive web application](https://spring.io/guides/gs/messaging-stomp-websocket/)

#### Questions
* API first pattern or ui, which one will you design first?
* REST, gRPC, graphQL, kafka/rabbitMQ message broker
* How do you handle security when communicating with other microservices? Ans: use https or authentication
* Why hard coded urls are bad and instead use discovery server? Ans: Changes require code updates, Dynamic URL's in the cloud, Load balancing, multiple environments
* What is service discovery? What are the pros and cons of client side vs server side discovery?
 --https://www.baeldung.com/spring-cloud-netflix-eureka
* How can you implement retry & circuit breaker? 

## Managing transactions with sagas
#### Transactional patterns
* [Pattern: Saga](https://microservices.io/patterns/data/saga.html)
* [Distributed Transaction in C# Microservices using SAGA Pattern](https://www.c-sharpcorner.com/article/distributed-transaction-in-c-sharp-microservices-using-saga-pattern/)
* [Distributed Transactions Manager | Github](https://github.com/dtm-labs/dtm)
* [Orchestration-based Saga on Serverless](https://github.com/Azure-Samples/saga-orchestration-serverless)
* [choreography-saga-dotnet](https://github.com/GokGokalp/choreography-saga-dotnet)
* [Implementation of Choreography-based Saga in .NET Microservices](https://www.gokhan-gokalp.com/en/implementation-of-choreography-based-saga-in-dotnet-microservices/)
* [Saga Pattern | Application Transactions Using Microservices – Part I](https://www.couchbase.com/blog/saga-pattern-implement-business-transactions-using-microservices-part/)
* [Saga Pattern | How to Implement Business Transactions Using Microservices – Part II](https://www.couchbase.com/blog/saga-pattern-implement-business-transactions-using-microservices-part-2/)

## Designing business logic in a microservice architecture
#### Aggregate Pattern
* [Why Your Microservices Architecture Needs Aggregates](https://betterprogramming.pub/why-your-microservices-architecture-needs-aggregates-342b16dd9b6d)
* [Developing Transactional Microservices Using Aggregates, Event Sourcing and CQRS - Part 1](https://www.infoq.com/articles/microservices-aggregates-events-cqrs-part-1-richardson/)
* [Aggregate pattern](https://badia-kharroubi.gitbooks.io/microservices-architecture/content/patterns/tactical-patterns/aggregate-pattern.html)

## Developing business logic with event sourcing
#### Event Sourcing Pattern
* [Event Sourcing Example & Explained in plain English](https://codeopinion.com/event-sourcing-example-explained-in-plain-english/)
* [Event Sourcing | Videos | CodeOpinion](https://www.youtube.com/playlist?list=PLThyvG1mlMzkRKJnhzvxtSAbY8oxENLUQ)
* [Event Sourcing with Examples in Node.js](https://blog.risingstack.com/event-sourcing-with-examples-node-js-at-scale/#:~:text=Good%20examples%20for%20Event%20Sourcing,and%20events%20are%20your%20commits.)
* [Event Sourcing Pattern in Microservices Architectures](https://medium.com/design-microservices-architecture-with-patterns/event-sourcing-pattern-in-microservices-architectures-e72bf0fc9274)
* [CQRS and Event Sourcing in Java| baeldung.com](https://www.baeldung.com/cqrs-event-sourcing-java)
* [Event Sourcing | Martin Fowler](https://martinfowler.com/eaaDev/EventSourcing.html)

## Implementing queries in a microservice architecture
#### CQRS
* [CQRS](https://martinfowler.com/bliki/CQRS.html)
* [Architectural Microservices Patterns: SAGA, Outbox and CQRS with Kafka | Ali Gelenler](https://medium.com/@ali.gelenler/architectural-microservices-patterns-saga-outbox-and-cqrs-with-kafka-25469d75c18c)
* [CQRS Design Pattern in Microservices Architectures | Mehmet Ozkaya](https://medium.com/design-microservices-architecture-with-patterns/cqrs-design-pattern-in-microservices-architectures-5d41e359768c)
* [CQRS Pattern Using MediatR In .NET 5](https://www.c-sharpcorner.com/article/cqrs-pattern-using-mediatr-in-net-5/)
* [Make a real-time query across multiple microservices using Kafka](https://medium.com/nerd-for-tech/make-a-real-time-query-across-multiple-microservices-using-kafka-ecd46d651acd)
* [Microservices With CQRS and Event Sourcing](https://dzone.com/articles/microservices-with-cqrs-and-event-sourcing)
* [Event sourcing, CQRS, stream processing and Apache Kafka: What’s the connection?](https://www.confluent.io/blog/event-sourcing-cqrs-stream-processing-apache-kafka-whats-connection/)

#### Questions
* When to use CQRS and when not to use CQRS? Give examples.
* What are the differences between Saga and CQRS?
* Why CQRS and event sourcing be used together?
* What are projections in Event Sourcing?
* Why should we use event sourcing and CQRS together?
* Give a real life scenario to explain where you will use event sourcing.
* What are the advatntages of using microservices?
* What are the challenges?
* How do you test 3 microservices when you develop?
* How do identify performance issues in microservices?

## External API patterns


#### Questions
* What is the difference between aggregator and API gateway pattern? - https://stackoverflow.com/questions/68044745/api-gateway-pattern-vs-aggregator-pattern-in-the-context-of-microservices#:~:text=The%20API%20Gateway%20usually%20is,respond%20(similarly%20to%20an%20aggregator)


## Developing production ready services
#### Security
#### Log aggregation pattern
#### Distributed tracing pattern

#### Questions
* How can you secure communication between 2 microservices?
https://www.okta.com/resources/whitepaper/8-ways-to-secure-your-microservices-architecture/
* If you api gateway level security do that then how you can secure communication between 2 microservices?
* How do you trace logs in a distributed architecture?

## Deploying microservices

#### Questions
* What is API first design?
* What is server less deployment?
* How do you deploy RESTful service using AWS Lambda and AWS gateway?

## Aggregator pattern
* [Service Aggregator Pattern | Mehmet Ozkaya](https://medium.com/design-microservices-architecture-with-patterns/service-aggregator-pattern-e87561a47ac6)
* [Aggregator Pattern](https://itabok.iasaglobal.org/aggregator-pattern/)
* [Microservices Integration Aggregators](https://dzone.com/articles/microservices-integration-aggregators)
* [Aggregator Microservices](https://java-design-patterns.com/patterns/aggregator-microservices/)

#### Questions
* What is aggregator pattern? How will you implement aggregator pattern using branch pattern?

## Twelve-Factor Methodology
* [The Twelve-Factor App](https://12factor.net/)
* [Twelve-Factor Methodology in a Spring Boot Microservice](https://www.baeldung.com/spring-boot-12-factor)
* [Using the 12-Factor Approach for Microservices](https://blog.clearscale.com/12-factor-approach-for-microservices/)

## Micro frontends
* [Micro Frontends](https://martinfowler.com/articles/micro-frontends.html)
* [How To Implement Micro-Frontend Architecture With Angular](https://medium.com/bb-tutorials-and-thoughts/how-to-implement-micro-frontend-architecture-with-angular-e6828a0a049c)
* [Cross micro frontends communication](https://dev.to/luistak/cross-micro-frontends-communication-30m3)
* [What is monorepo? (and should you use it?)](https://semaphoreci.com/blog/what-is-monorepo#:~:text=A%20monorepo%20is%20a%20version,Monorepos%20can%20reach%20colossal%20sizes.)


************************************************************QUESTIONS*********************************************




