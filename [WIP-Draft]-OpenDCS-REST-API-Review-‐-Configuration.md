# Configuration
## REST API

The OpenDCS REST API was originally configured with both maven and ant build scripts. The maven pom.xml was responsible for dependency management and building the TAR file jetty installer. The ant build script then filtered out compiled classes, extracted dependencies (filtering out Jetty dependencies), and built a WAR file. The entirety of the source code for the REST API was under a single maven module.

Incorporating both Maven and Ant build scripts for different tasks in a project configuration can lead to decreased maintainability. This approach necessitates that developers understand and maintain two distinct build systems, increasing the complexity of the build process. Additionally, this setup can create confusion about which script is responsible for which tasks, particularly for new contributors or when diagnosing build issues. Filtering out class files and dependencies is an anti-pattern as there is then no compile-time enforcement of class file dependencies. Consequently, it is generally more efficient and manageable to consolidate build tasks under a single, well-documented build system.

RMA recommended that the build scripts be converted to Gradle and that two separate modules would be created. One that compiled and built the war file, and another that used the first module as a dependency but added in jetty dependencies in order to build a TAR file jetty installer. Installation scripts were added to that second Jetty module. Additionally, Gradle provides extensive plugin support and custom task definitions that will allow for greater support for features like integration testing and docker image creation. 


## Web Client

The OpenDCS Web Client was not configured with any build scripts. Instead, the WAR file was built manually by developers within the Eclipse IDE. 

Manually building artifacts through an IDE like Eclipse can decrease maintainability because it introduces a dependency on the specific IDE and its configuration. This means that any developer who wants to build the project must use the same IDE and have it configured in the same way, which can be difficult to ensure, especially in larger teams or open-source projects. Instead, automated build scripts can be executed regardless of the IDE or development environment and ensure that the build process is consistent and reproducible, which makes the project easier to maintain. Automated build scripts also facilitate continuous integration and deployment, as they can be run automatically by build servers.

RMA recommended creating similar Gradle modules for the REST API and Jetty installer for the same purposes. 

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


RMA tracked support of all source code refactors and gradle build script generation recommendations in issues: https://github.com/opendcs/rest_api/issues/27 and https://github.com/opendcs/rest_api/issues/23 and work was accomplished in the linked PR's.