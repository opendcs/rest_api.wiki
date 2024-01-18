# Documentation

## OpenAPI/Swagger

The OpenDCS REST API maintains a swagger.json that is manually curated for all OpenAPI documentation. 

Auto-generating OpenAPI documentation is more maintainable than manually curating a swagger.json file because it reduces the risk of human error and ensures that the documentation stays in sync with the code. When the API changes, the documentation is automatically updated to reflect those changes. This eliminates the need for developers to remember to manually update the swagger.json file every time they make a change to the API, which can be error-prone and time-consuming. Auto-generation also ensures consistency in the documentation, as it follows the same format and conventions based on the code. Overall, it leads to more accurate, up-to-date, and reliable API documentation, improving maintainability and usability for both developers and end-users.

RMA created a GitHub issue to track switching from manual OpenAPI configuration to instead auto-generate the configuration using Java annotations: https://github.com/opendcs/rest_api/issues/78
