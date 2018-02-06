# Current Data Model
--put current data model photo here--
# Updated Data Model
The current data model is the same as above, but now each table is contained within it's own embedded database within it's corresponding microservice. For example, TrainerRepositoryService embedded database only contains the Trainer table. When data is required from additional tables the Trainer microservice utilizes messaging to request and receive the required data.
# Embedded Database
The microservices use an h2 embedded database. This is not a design decision, using h2 as a runtime database was a testing and convenience decision. If you are a future iteration reading this, each microservice should instead be attached to an external database such as an RDS.

### Enabling h2
The embedded database is enabled by adding the h2 dependency within the pom.xml. The microservices currently have the scope set to runtime.

### Populating h2 database
On microservice startup Spring ORM (Hibernate) constructs the model classes denoted with JPA annotations (@Entity, @Table, etc). Once the table is constructed, Spring then runs the data-h2.sql file located in the microservice resources folder. The table is now populated with test data.

### Problems with using an embedded database
When a microservice is rebooted it is repopulated with the same test data regardless of the transactions that occurred in the microservice's previous lifecycle. A persistent external database would alleviate this issue.

Additionally, due to the way the microservices are constructed there is no way to scale a microservice with embedded databases. In the current system a controller uses a DAO to operate on the database. Let's imagine we have a cluster of 2 Trainer microservices. From the front-end I make a change to a trainer, docker chooses which copy of Trainer microservice will handle that request. That microservice then makes the change, but only to it's embedded database. Now, the two Trainer microservices have different data from each other. As above, this issue is resolved by having a persistent external database.