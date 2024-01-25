# Documentation

## Initial Documentation
Initial documentation was uploaded to GitHub via an MS Word Document [restapi.docx](https://github.com/opendcs/rest_api/blob/main/doc-source/opendcs-restapi.docx). This document describes how to run the OpenDCS REST API for embedded jetty with descriptions on how to run Apache Ant and Maven tasks in order to build the tarball installation and WAR file respectively. The documentation also included references for authentication and in-depth descriptions of usage of the REST endpoints. There was no documentation included for the OpenDCS web client.

RMA helped to migrate documentation for building and running the application into Markdown format files within the repository in order to keep them updated as the source evolved. This was tracked under Issue https://github.com/opendcs/rest_api/issues/28. RMA also recommends that the REST API endpoint documentation exist within the OpenAPI, coupled with source control and utilizing the existing [OpenDCS  ReadTheDocs](https://opendcs-env.readthedocs.io/en/latest/#) for more verbose documentation detail. The ReadTheDocs is also a good place to establish documentation for the OpenDCS web client application.

RMA has added issues https://github.com/opendcs/rest_api/issues/100 and https://github.com/opendcs/rest_api/issues/101 to track these suggestions.

## OpenAPI/Swagger

The OpenDCS REST API maintains a swagger.json that is manually curated for all OpenAPI documentation. Auto-generating OpenAPI documentation is more maintainable than manually curating a swagger.json file because it reduces the risk of human error and ensures that the documentation stays in sync with the code. When the API changes, the documentation is automatically updated to reflect those changes. This eliminates the need for developers to remember to manually update the swagger.json file every time they make a change to the API, which can be error-prone and time-consuming. Auto-generation also ensures consistency in the documentation, as it follows the same format and conventions based on the code. Overall, it leads to more accurate, up-to-date, and reliable API documentation, improving maintainability and usability for both developers and end-users.

RMA created a GitHub issue to track switching from manual OpenAPI configuration to instead auto-generate the configuration using Java annotations: https://github.com/opendcs/rest_api/issues/78
