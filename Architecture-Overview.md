# Caliber Microservices Overview
Caliber Microservices converts the current monolithic architecture into microservices. The transition entailed disposing of Hibernate as the data access framework, and instead utilizing Spring Data. Spring MVC continues to provide controller functionality. Each microservice is hosted on the embedded tomcat server provided by Spring Boot. For development purposes each microservice is provided with an H2 embedded database.

Front-end functionality was untouched, and remains the same. Endpoints provided by the original Caliber application remain the same as well.