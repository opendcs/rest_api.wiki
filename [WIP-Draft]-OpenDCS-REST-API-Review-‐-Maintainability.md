# Maintainability
## CI/CD
RMA highly recommended adding automated Continuous Integration (CI) and Continuous Deployment (CD) through GitHub Actions for the OpenDCS REST API repository as there was no equivalent system built for the existing codebase. 

CI/CD can enormously affect the maintainability of code. CI/CD pipelines automate the process of integrating changes, testing them, and deploying build artifacts, ensuring that the codebase is always in a deployable and reliable condition. This practice can prevent integration issues, while enhancing maintainability. Since CI executes a consistent series of tests before integration, it gives developers immediate feedback on their changes, allowing for faster identification and resolution of bugs or vulnerabilities. Automated CI/CD also encourages small, frequent updates that simplify the debugging process and reduce the risk associated with integrating large bulks of changes, thus improving code maintainability.

Automated CD reduces the manual effort and potential for human error in the deployment process, helping ensure that the application runs consistently in different environments. This tighter feedback loop leads to higher quality code that is easier to maintain and evolve. Overall, automated CI/CD promotes best coding practices, higher-quality code, and a more responsive development cycle, which enhances the maintainability of the software over time.

RMA tracked adding GitHub Actions as issues: https://github.com/opendcs/rest_api/issues/29, https://github.com/opendcs/rest_api/issues/30, https://github.com/opendcs/rest_api/issues/31, https://github.com/opendcs/rest_api/issues/32, https://github.com/opendcs/rest_api/issues/33, and https://github.com/opendcs/rest_api/issues/34. Under this work the repository added automated tasks for compiling, testing, and packaging the code as well as tasks for [static code analysis](https://github.com/opendcs/rest_api/wiki/%5BWIP-Draft%5D-OpenDCS-REST-API-Review-%E2%80%90-Maintainability#static-code-analysis), generating code coverage and [security vulnerability reports](https://github.com/opendcs/rest_api/wiki/%5BWIP-Draft%5D-OpenDCS-REST-API-Review-%E2%80%90-Security#owasp-zap).

## Static Code Analysis

RMA utilized the SonarCloud's analysis tool to offer insight into the maintainability of the repository https://sonarcloud.io/project/overview?id=opendcs_rest_api. SonarCloud is a cloud-based code quality and security service that can be used to analyze the maintainability of a repository. It performs automatic analysis of code to detect bugs, vulnerabilities, and code smells. For maintainability, it specifically looks at factors like code complexity, duplications, and coding rules violations. It provides a Maintainability Rating based on the estimated time to fix all maintainability rule violations. Given the already large size of the codebase, the static analysis tool can provide great insight to triage the largest maintainability offenders. RMA established the rule set that was collaboratively developed with HEC in order to meet CWMS ATO standards. This rule set is the basis for what is run against this repository.

A first analysis of the code provides a breakdown per Gradle module:

| Module | Lines of Code | Bugs | Vulnerabilities | Code Smells | Security Hotspots | Coverage | Duplications
| --- | --- | --- | --- | --- | --- | --- | --- |
| opendcs-rest-api-jetty/src | 640 | 7 | 0 | 183 | 5 | 10.1% | 0.0%
| opendcs-rest-api/src | 20,332 | 18 | 21 | 4,721 | 17 | 0.1% | 4.4%
| opendcs-web-client-jetty/src | 200 | 0 | 0 | 98 | 0 | 12.3% | 0.0%
| opendcs-web-client/src | 49,984 | 136 | 12 | 2,336 | 4 | 1.4% | 2.3%


RMA added the SonarCloud static analysis to the CI/CD pipeline under PR: https://github.com/opendcs/rest_api/issues/33.

## Logging

The REST API Jetty installer manually configured the Java Util Logging root logger in order to configure log output to a file. Additionally there are System.out.println calls throughout the codebase that are not logged to the output file as identified through the [Sonar analysis](https://sonarcloud.io/project/issues?impactSoftwareQualities=MAINTAINABILITY&resolved=false&rules=java%3AS106&id=opendcs_rest_api).

Using a logging.properties file is recommended over programmatically configuring Java Util Logging's root logger due to its flexibility and maintainability. With a properties file, developers can easily change the logging configuration without modifying the source code, which is especially useful in different environments (development, testing, production, etc.) where different levels of logging might be required. It also allows for centralized management of all logging properties, making it easier to maintain and understand the logging configuration. Furthermore, changes in logging settings do not require a recompilation of the application, just a restart. On the other hand, programmatically configuring the logger within the code can lead to scattered and hard-to-manage logging configurations, and changes require a recompilation and redeployment of the application.

RMA created a GitHub issue to track switching from programmatic logging configuration to instead use a logging.properties file: https://github.com/opendcs/rest_api/issues/63

Using a logging API is more maintainable than using System.out.println for several reasons. Firstly, the API can provide different logging levels (SEVERE, WARNING, INFO, etc.), which allow for more granular control over what information is logged and when. This is not possible with System.out.println, which outputs everything regardless of its importance. Secondly, logging API's support output to different targets, not just the console, but also file systems, sockets, etc., and can be easily configured to change the output target. Logging API's support formatting of log messages, which can make the logs easier to read and parse. Using a logging framework will also improve performance, as they can be configured to log messages asynchronously. On the other hand, using System.out.println can slow down an application because it is a synchronous operation.

The opendcs application is transitioning to using SLF4J as the logging API. This library provides a facade to allow for many different backend logging systems. OLAV updated the jetty Start files were updated to use SLF4J in the following pull request - https://github.com/opendcs/rest_api/pull/85. RMA and OLAV recommend following the opendcs example and to start using SLF4J while utilizing Java Util Logging for the provided installer. RMA created a GitHub issue to track changing System.out calls to use SLF4J instead: https://github.com/opendcs/rest_api/issues/79
