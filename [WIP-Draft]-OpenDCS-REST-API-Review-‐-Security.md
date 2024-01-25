# Security

## Dependency Management

Dependency management has a significant impact on security. In software development, dependencies are external packages or modules that your project relies on. If these dependencies are not properly managed, they can introduce security vulnerabilities into your project. For instance, an outdated dependency may have known security flaws that attackers can exploit. Furthermore, dependencies can have their own dependencies, creating a complex network of packages where a vulnerability in any one of them can put the entire project at risk. Therefore, keeping dependencies up-to-date and regularly checking them for known vulnerabilities is crucial for maintaining the security of your project.

GitHub's Dependabot is a tool that can help you stay on top of security vulnerabilities in your dependencies. Dependabot automatically checks your project's dependencies for known security vulnerabilities and creates pull requests to update them to a secure version. It also supports version updates for dependencies, ensuring that your project is not only secure but also taking advantage of the latest features and improvements in the dependencies you use. This automated process greatly reduces the manual effort required to maintain and secure your project's dependencies. The Dependabot tool not only analyzes dependencies pulled in through gradle's artifact management, but also updates actions defined in the GitHub Actions workflows. This allows both the application and the tools used by the CI/CD process to stay ahead of known security vulnerabilities.

The OpenDCS Rest Api Dependabot is always looking to update dependencies, but in some cases, those dependencies cannot be updated because the project needs to stay within Java 8 compatibility for the short term.  Other than that, RMA and OLAV have updated the dependencies identified by Dependabot.

Dependabot was added to the GitHub repository under PR's: https://github.com/opendcs/rest_api/pull/57 and https://github.com/opendcs/rest_api/pull/65

# Security Analysis

## Static Code Analysis

SonarCloud's security hotspot review process involves a manual review of these identified areas. The tool provides guidance on why the code may be a security risk, what the impact could be, and how to fix it. This helps developers understand the potential issue and make an informed decision about whether it needs to be addressed. These security hotspots were the primary targets in the code changes made by OLAV.

SonarCloud's rules are designed to detect potential security vulnerabilities in code, and many of these rules are based on standards and recommendations from well-known security organizations such as the Open Web Application Security Project (OWASP), the Common Weakness Enumeration (CWE), and the SysAdmin, Audit, Network, and Security (SANS) Institute. SonarCloud's rules align with the OWASP Top 10, a list of the most critical web application security risks, and can detect common software security weaknesses listed in CWE. Additionally, SonarCloud's rules enforce secure coding practices recommended by SANS, making it a comprehensive tool for maintaining code security.

Code updates performed for fixing security flaws identified by SonarCloud are tracking in the attached PR's in issue: https://github.com/opendcs/rest_api/issues/36.

## OWASP Zap

OWASP ZAP (Zed Attack Proxy) is a powerful tool for security testing of web applications and APIs. One of its features is the ability to import and scan OpenAPI definitions (also known as Swagger definitions). This allows ZAP to understand the structure of your REST API, including the available endpoints, the HTTP methods that can be used with each endpoint, and the expected request and response formats. This information can then be used to automatically generate and send malicious requests to your API to test for common security vulnerabilities.

RMA started an initial implementation of adding the OWASP Zap API scanner to the CI/CD process in PR: https://github.com/opendcs/rest_api/pull/64, but the work could not be completed due to issues with the way the OpenAPI JSON file is manually generated (open issue: https://github.com/opendcs/rest_api/issues/78)

## Software Bill of Materials (SBOM)
RMA recommends deploying a Software Bill of Materials (SBOM) for each of the deployed artifacts. An SBOM is a detailed inventory of all components in a piece of software, including open-source components, third-party components, and direct dependencies. The SBOM provides transparency into the software's components to identify potential security vulnerabilities, licensing issues, and component versions. 

RMA investigated integrating CycloneDx SBOM generation into the CI/CD pipeline. The work was done under PR: https://github.com/opendcs/rest_api/pull/91. The CycloneDx gradle integration would generate an XML or JSON formatted SBOM, but has the limitation that we would still need another tool for visualizing the dependencies. 

Upon further review, the built-in GitHub SBOM, along with GitHub's Dependencies Graph and the Dependabot tool solves most concerns with generating SBOM's. GitHub's Dependency Graph is a feature that helps you to visualize and understand the dependencies in your repository by providing a graphical representation of the packages, libraries, and applications your code depends on. From this view anyone can generate the SBOM file though the website interface. Dependabot allows for the dependencies to analyzed regularly for security updates and automatically generates Pull Requests. These features coupled together provide more powerful tooling than the CycloneDx gradle plugin. The addition of the GitHub Dependency Graph was performed under PR: https://github.com/opendcs/rest_api/pull/102.

RMA has tracked the work for generating and deploying SBOM under issue https://github.com/opendcs/rest_api/issues/41.