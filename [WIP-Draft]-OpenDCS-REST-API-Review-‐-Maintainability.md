# Maintainability
## Static Code Analysis

RMA utilized the SonarCloud's analysis tool to offer insight into the maintainability of the repository https://sonarcloud.io/project/overview?id=opendcs_rest_api. SonarCloud is a cloud-based code quality and security service that can be used to analyze the maintainability of a repository. It performs automatic analysis of code to detect bugs, vulnerabilities, and code smells. For maintainability, it specifically looks at factors like code complexity, duplications, and coding rules violations. It provides a Maintainability Rating based on the estimated time to fix all maintainability rule violations. Given the already large size of the codebase, the static analysis tool can provide great insight to triage the largest maintainability offenders. RMA established the rule set that was collaboratively developed with HEC in order to meet CWMS ATO standards. This rule set is the basis for what is run against this repository.

A first analysis of the code provides a breakdown per Gradle module:

| Module | Lines of Code | Bugs | Vulnerabilities | Code Smells | Security Hotspots | Coverage | Duplications
| --- | --- | --- | --- | --- | --- | --- | --- |
| opendcs-rest-api-jetty/src | 640 | 7 | 0 | 183 | 5 | 10.1% | 0.0%
| opendcs-rest-api/src | 20,332 | 18 | 21 | 4,721 | 17 | 0.1% | 4.4%
| opendcs-web-client-jetty/src | 200 | 0 | 0 | 98 | 0 | 12.3% | 0.0%
| opendcs-web-client/src | 49,984 | 136 | 12 | 2,336 | 4 | 1.4% | 2.3%


## OpenAPI/Swagger

The OpenDCS REST API maintains a swagger.json that is manually curated for all OpenAPI documentation. 

Auto-generating OpenAPI documentation is more maintainable than manually curating a swagger.json file because it reduces the risk of human error and ensures that the documentation stays in sync with the code. When the API changes, the documentation is automatically updated to reflect those changes. This eliminates the need for developers to remember to manually update the swagger.json file every time they make a change to the API, which can be error-prone and time-consuming. Auto-generation also ensures consistency in the documentation, as it follows the same format and conventions based on the code. Overall, it leads to more accurate, up-to-date, and reliable API documentation, improving maintainability and usability for both developers and end-users.

RMA created a GitHub issue to track switching from manual OpenAPI configuration to instead auto-generate the configuration using Java annotations: https://github.com/opendcs/rest_api/issues/78


## Logging

The REST API Jetty installer manually configured the Java Util Logging root logger in order to configure log output to a file. Additionally there are System.out.println calls throughout the codebase that are not logged to the output file as identified through the [Sonar analysis](https://sonarcloud.io/project/issues?impactSoftwareQualities=MAINTAINABILITY&resolved=false&rules=java%3AS106&id=opendcs_rest_api).

Using a logging.properties file is recommended over programmatically configuring Java Util Logging's root logger due to its flexibility and maintainability. With a properties file, developers can easily change the logging configuration without modifying the source code, which is especially useful in different environments (development, testing, production, etc.) where different levels of logging might be required. It also allows for centralized management of all logging properties, making it easier to maintain and understand the logging configuration. Furthermore, changes in logging settings do not require a recompilation of the application, just a restart. On the other hand, programmatically configuring the logger within the code can lead to scattered and hard-to-manage logging configurations, and changes require a recompilation and redeployment of the application.

RMA created a GitHub issue to track switching from programmatic logging configuration to instead use a logging.properties file: https://github.com/opendcs/rest_api/issues/63

Using a logging API is more maintainable than using System.out.println for several reasons. Firstly, the API can provide different logging levels (SEVERE, WARNING, INFO, etc.), which allow for more granular control over what information is logged and when. This is not possible with System.out.println, which outputs everything regardless of its importance. Secondly, logging API's support output to different targets, not just the console, but also file systems, sockets, etc., and can be easily configured to change the output target. Logging API's support formatting of log messages, which can make the logs easier to read and parse. Using a logging framework will also improve performance, as they can be configured to log messages asynchronously. On the other hand, using System.out.println can slow down an application because it is a synchronous operation.

The opendcs application is transitioning to using SLF4J as the logging API. This library provides a facade to allow for many different backend logging systems. RMA recommends following the opendcs example and to start using SLF4J while utilizing Java Util Logging for the provided installer. RMA created a GitHub issue to track changing System.out calls to use SLF4J instead: https://github.com/opendcs/rest_api/issues/79
