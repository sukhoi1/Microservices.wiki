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
