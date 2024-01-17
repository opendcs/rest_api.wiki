This review covers the OpenDCS REST API, a new project hosted on GitHub under the OpenDCS organization. The evaluation focuses on four critical aspects of software development: Configuration, Maintainability, Security, and Documentation. The aim is to assess the project's structure and configuration, its maintainability in terms of code quality and modularity, the robustness of its security measures, and the quality of its documentation. This review provides insights into the project's current state and offers recommendations for potential improvements.

# Configuration
## REST API

The OpenDCS REST API was originally configured with both maven and ant build scripts. The maven pom.xml was responsible for dependency management and building the TAR file jetty installer. The ant build script then filtered out compiled classes, extracted dependencies (filtering out Jetty dependencies), and built a WAR file. The entirety of the source code for the REST API was under a single maven module.

Incorporating both Maven and Ant build scripts for different tasks in a project configuration can lead to decreased maintainability. This approach necessitates that developers understand and maintain two distinct build systems, increasing the complexity of the build process. Additionally, this setup can create confusion about which script is responsible for which tasks, particularly for new contributors or when diagnosing build issues. Filtering out class files and dependencies is an anti-pattern as there is then no compile-time enforcement of class file dependencies. Consequently, it is generally more efficient and manageable to consolidate build tasks under a single, well-documented build system.

RMA recommended that the build scripts be converted to Gradle and that two separate modules would be created. One that compiled and built the war file, and another that used the first module as a dependency but added in jetty dependencies in order to build a TAR file jetty installer. Installation scripts were added to that second Jetty module. Additionally, Gradle provides extensive plugin support and custom task definitions that will allow for greater support for features like integration testing and docker image creation. 

## Web Client

The OpenDCS Web Client was not configured with any build scripts. Instead, the WAR file was built manually by developers within the Eclipse IDE. 

Manually building artifacts through an IDE like Eclipse can decrease maintainability because it introduces a dependency on the specific IDE and its configuration. This means that any developer who wants to build the project must use the same IDE and have it configured in the same way, which can be difficult to ensure, especially in larger teams or open-source projects. Instead, automated build scripts can be executed regardless of the IDE or development environment and ensure that the build process is consistent and reproducible, which makes the project easier to maintain. Automated build scripts also facilitate continuous integration and deployment, as they can be run automatically by build servers.

RMA recommended creating similar Gradle modules for the REST API and Jetty installer for the same purposes. 


## Naming

### Modules

The REST API source code lived at the root level of the code repository while the Web Client code lived under a "web_client" directory. With the addition of the Gradle modules (introduced above) standard naming was needed.

RMA recommended naming the repositories with the "opendcs-" prefix which is standard to other artifacts created under the OpenDCS GitHub organization. The recommended modules were:

opendcs-rest-api
opendcs-rest-api-jetty
opendcs-web-client
opendcs-web-client-jetty

This follows naming conventions for the artifacts that they produce, using the maven artifactId naming convention of lower case, dash delimited. Note that the REST API originally bundled the WAR and TAR artifacts under the "odcsapi" naming. In order to follow the other OpenDCS naming conventions, the full "opendcs" prefix was recommended instead.

Continuous Integration/Continuous Deployment (CI/CD)

The OpenDCS REST API was not configured with any build server configuration.

Using a CI/CD server is considered a best practice for compiling, packaging, and releasing software. It ensures a consistent and automated process, reducing the risk of human error and increasing efficiency. It allows for frequent integration of code changes, leading to early detection of potential issues and easier debugging. Automated tests can be run to verify the integrity of the software at each integration point. Furthermore, it enables rapid deployment and release of updates, ensuring that end-users always have access to the latest, most stable version of the software. 

RMA recommended that GitHub Actions be created to facility the CI/CD pipeline. A separate service is unnecessary given the requirements for the project, and GitHub Actions provide a robust suite of tools for building, packaging, testing, and deploying software. The following pipelines were recommended for a starting point for the repository and can later be extended with further automation.

Source code compiling
Running automated tests
Packaging WAR and TAR files
Running static code analysis
Releasing artifacts for client download

Given HEC's current commitment to migrating their codebase to Java 11, RMA also recommended that CI automation be added for compiling and testing code for multiple versions of Java (8, 11, 17, 21) to ensure compatibility. The source code is targeted for Java 8 given that is the version Corps District T7's use for their Tomcat servers.

### Java packages

The following are the packages for each module in the project: 

* opendcs-rest-api
  * org.opendcs.odcsapi
* opendcs-rest-api-jetty
  * org.opendcs.odcsapi.jetty
* opendcs-web-client
  * api
  * filter
  * portal
* opendcs-web-client-jetty
  * org.opendcs.odcswebclient.jetty

RMA recommends that each jar/war file is bundled with a unique namespace separate from other artifact dependencies. The opendcs repository currently packages with `org.opendcs` which clashes with the `org.opendcs.odcsapi` packaging here. For the time being that clash will likely not cause issues but standardization should occur in order to prevent namespace collision (and allow for JVM indexing optimization).

As far as the current naming that is established, RMA recommends updating to the something like the following in order to standardize across the modules:

* opendcs-rest-api
  * org.opendcs.rest.api
* opendcs-rest-api-jetty
  * org.opendcs.rest.jetty
* opendcs-web-client
  * org.opendcs.webclient.api
  * org.opendcs.webclient.filter
  * org.opendcs.webclient.portal
* opendcs-web-client-jetty
  * org.opendcs.webclient.jetty

Tracked as Issue #<add issue here>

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

# Security

## Dependency Management

Dependency management has a significant impact on security. In software development, dependencies are external packages or modules that your project relies on. If these dependencies are not properly managed, they can introduce security vulnerabilities into your project. For instance, an outdated dependency may have known security flaws that attackers can exploit. Furthermore, dependencies can have their own dependencies, creating a complex network of packages where a vulnerability in any one of them can put the entire project at risk. Therefore, keeping dependencies up-to-date and regularly checking them for known vulnerabilities is crucial for maintaining the security of your project.

GitHub's Dependabot is a tool that can help you stay on top of security vulnerabilities in your dependencies. Dependabot automatically checks your project's dependencies for known security vulnerabilities and creates pull requests to update them to a secure version. It also supports version updates for dependencies, ensuring that your project is not only secure but also taking advantage of the latest features and improvements in the dependencies you use. This automated process greatly reduces the manual effort required to maintain and secure your project's dependencies. The Dependabot tool not only analyzes dependencies pulled in through gradle's artifact management, but also updates actions defined in the GitHub Actions workflows. This allows both the application and the tools used by the CI/CD process to stay ahead of known security vulnerabilities.

Dependabot was added to the GitHub repository under PR's: https://github.com/opendcs/rest_api/pull/57 and https://github.com/opendcs/rest_api/pull/65

# Security Analysis

## Static Code Analysis

SonarCloud's security hotspot review process involves a manual review of these identified areas. The tool provides guidance on why the code may be a security risk, what the impact could be, and how to fix it. This helps developers understand the potential issue and make an informed decision about whether it needs to be addressed. 

SonarCloud's rules are designed to detect potential security vulnerabilities in code, and many of these rules are based on standards and recommendations from well-known security organizations such as the Open Web Application Security Project (OWASP), the Common Weakness Enumeration (CWE), and the SysAdmin, Audit, Network, and Security (SANS) Institute. SonarCloud's rules align with the OWASP Top 10, a list of the most critical web application security risks, and can detect common software security weaknesses listed in CWE. Additionally, SonarCloud's rules enforce secure coding practices recommended by SANS, making it a comprehensive tool for maintaining code security.

## OWASP Zap

OWASP ZAP (Zed Attack Proxy) is a powerful tool for security testing of web applications and APIs. One of its features is the ability to import and scan OpenAPI definitions (also known as Swagger definitions). This allows ZAP to understand the structure of your REST API, including the available endpoints, the HTTP methods that can be used with each endpoint, and the expected request and response formats. This information can then be used to automatically generate and send malicious requests to your API to test for common security vulnerabilities.

RMA started an initial implementation of adding the OWASP Zap API scanner to the CI/CD process in PR: https://github.com/opendcs/rest_api/pull/64, but the work could not be completed due to issues with the way the OpenAPI JSON file is manually generated (open issue: https://github.com/opendcs/rest_api/issues/78)

## Software Bill of Materials (SBOM)
RMA recommends deploying a Software Bill of Materials (SBOM) for each of the deployed artifacts. An SBOM is a detailed inventory of all components in a piece of software, including open-source components, third-party components, and direct dependencies. The SBOM provides transparency into the software's components to identify potential security vulnerabilities, licensing issues, and component versions. 

One standard SBOM specification is CycloneDX, which is a lightweight SBOM specification widely used in the software industry. Particularly used for security applications and supply chain component analysis, CycloneDX makes it easy for software tools to generate and consume SBOMs, promoting interoperability and consistency.

RMA has tracked the work for generating and deploying SBOM under issue https://github.com/opendcs/rest_api/issues/41 and under PR: https://github.com/opendcs/rest_api/pull/91.