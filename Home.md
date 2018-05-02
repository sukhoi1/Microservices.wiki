Welcome to the Microservices wiki!

### microservices - 
     * an application as a collection of loosely coupled services;
     * enables the continuous delivery/deployment of large applications;
     * technology stack;
* The microservice architecture is not a silver bullet
* microservice architecture pattern language is a collection of patterns
* http://microservices.io/

### Event Sourcing
https://msdn.microsoft.com/en-us/library/jj591559.aspx

* Old approach: (multiple ORM entities) ORM layer will be significantly more complex. You will also need to consider exactly when the load and save operations must happen to balance the demands of consistency, reliability, scalability, and performance.
* New approach: (single event entity) This second approach is simpler it replaces a complex relational schema in the data store with a much simpler one. You will still need to consider performance and scalability optimizations for reading from and writing to the store, but the impact of these optimizations on reliability and consistency should be much easier to understand.

### DDD
Domain-driven design (DDD) is  an approach to software development for complex needs by connecting the implementation to an evolving model: project's primary focus on the core domain and iteratively refine model;

### Event-driven architecture
* An event-driven architecture consists of event creators and event consumers.
* Event-driven architecture: publisher subscriber pattern
* message-driven architecture vs. event-driven architecture 
       * message has a clear addressable recipient
       * while an event just happen for others (0-N) to observe it

       * **Events driven architectures can be implemented with or without messaging**. Messaging is one way to communicate events raised by producers to consumers in a reliable, guaranteed manner. 
       * source: https://stackoverflow.com/questions/1659351/message-driven-vs-event-driven-approaches-to-application-integration
       
