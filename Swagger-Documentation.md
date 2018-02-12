The [Swagger documentation](https://swagger.io/) framework has been added to Caliber. Swagger is the most popular documentation tool for API's. It provides an easily accessible way to view the endpoints and functionality of an API. For each endpoint, Swagger displays the HTTP verbs used to interact with the URI, the parameters entered and returned, and the HTTP status codes that can be returned. This allows developers to gain a thorough understanding of the API without ever directly looking at the code. Swagger includes a user interface feature that makes the documentation easy to read and understand.

For our project, Swagger was implemented using the [SpringFox framework](http://springfox.github.io/springfox/). SpringFox automatically parses the code and generates the Swagger documentation whenever the application is run. This documents any changes that have taken place since the application was last run and allows developers to see them. 

Because we implemented a microservice architecture, Swagger had to be set up a little differently. Each service first generates its own Swagger document. These individual pages are visible at the URL for the service plus (/swagger-ui.html). For example, running Caliber locally, the Swagger document for the address service can be found at localhost:8900/swagger-ui.html. These pages are then registered with Zuul by using their respective URI's and names found in the configuration on GitHub. Zuul pulls these pages into one document where the user can switch between pages using a navigation dropdown at the top of the page. This is found at the URL for Zuul plus (/swagger-ui.html). Running locally, this page is localhost:8081/swagger-ui.html.

To incorporate Swagger documentation into any future services:
First add the two SpringFox dependencies to the pom file for the service.
<dependency>
    <groupId>io.springfox</groupId>
		    <artifactId>springfox-swagger2</artifactId>
		    <version>2.8.0</version>
		</dependency>
		
		<dependency>
		    <groupId>io.springfox</groupId>
		    <artifactId>springfox-swagger-ui</artifactId>
		    <version>2.8.0</version>
		</dependency>
Second, copy the SwaggerConfig class from another service.
Finally, add the URL path to the Zuul DocumentationController Class paths.

These two tutorials were my main source for setting up Swagger and SpringFox for the project:

[Monolith or individual service ](http://www.baeldung.com/swagger-2-documentation-for-spring-rest-api)

[Microservice architecture](https://piotrminkowski.wordpress.com/2017/04/14/microservices-api-documentation-with-swagger2/)