# Microservice Structural Diagram
-- Insert microservice image --

The old monolithic Caliber has been divvied up into pillars of functionality. Each table is now a microservice which contains it's own database, repository, services, and controller required to return the same endpoints as the monolith. There are some services not directly tied to a specific table, such as the PDFService, these are standalone services.
Additionally, the Netflix stack was utilized to provide Discovery and Gateway services for the other microservices.

## Repository Microservices
Each repository service contains a set of stereotypical packages: config, controller, model, repository, service.
### Config package
The config package contains a composition configuration class. Splitting up the database table-wise and migrating from Hibernate to Spring Data came at a cost. One such consequence is that the old hibernate beans that were provided before need to be reconstructed. The bean reconstruction is facilitated by messaging (RabbitMQ) whose factory is instantiated within and wired within this class.
### Controller Package
The controller package contains a REST controller class. In the previous monolithic structure there was a TrainingController which possessed the endpoints for trainers, trainees, batch and location. The trainee endpoints are now located within the Trainee microservice, the trainer endpoints within the Trainer microservice, etc.
### Model Package
The model package contains all the same model classes of old, but with a few alterations and some new models. The old models have had their JPA annotations removed. There are now annotated Simple beans.

Simple beans are the old model classes, but their nested classes have been replaced with their appropriate foreign key if necessary, and circular dependencies have been removed. For example the Trainer bean contains a set of Batches. In the past, hibernate created the table structure necessary to handle these sort of one-to-many relations. Now that the Trainer and Batch information have been divided into their own microservices, utilizing hibernate to resolve these relations isn't possible. Thus, the SimpleTrainer bean doesn't have a set of Batches.

In order to return the old hibernate bean to the front-end (because that is what is expected), the old bean had to be recomposed. This will be handled by the classes within the service package.
### Repository Package
The repository package contains a single interface. This interface is Spring Data. It implements JpaRepositroy which allows data access through method signatures.
### Service Package
