# REST Assured API Automation Framework

## Overview

A Java-based API Automation Framework built using REST Assured and TestNG, designed to validate REST APIs through reusable, maintainable, and scalable automation scripts. The framework supports comprehensive API validation, detailed reporting, and structured logging to ensure reliable API testing.

## Key Features

- **REST Assured:** Automates REST API testing and HTTP request/response validation.
- **Java:** Core programming language.
- **TestNG:** Test execution, assertions, grouping, and suite management.
- **Maven:** Dependency and build management.
- **CRUD Operations:** Supports GET, POST, PUT, PATCH, and DELETE requests.
- **Request & Response Validation:** Validates status codes, headers, response bodies, and response times.
- **JSONPath:** Extracts and validates JSON response attributes.
- **Extent Reports:** Generates detailed and interactive HTML test reports.
- **Log4j:** Captures execution logs for debugging and troubleshooting.
- **Reusable Utilities:** Centralized request specifications, payload handling, and common methods.

## Prerequisites

- Java JDK 11 or above (as per project configuration).
- Maven.
- IntelliJ IDEA or Eclipse.
- Access to the API environment under test.

## Getting Started

### 1. Download the Project

- Open the GitHub repository.
- Click **Code → Download ZIP**.
- Extract the downloaded ZIP file.

Alternatively, clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/rest-assured-api-automation.git
```

### 2. Import into IDE

**Eclipse:**
1. Select **File → Import**.
2. Choose **Existing Maven Projects**.
3. Browse and select the project folder.
4. Finish the import and allow dependencies to download.

### 3. Configure the Framework

- Verify Java and Maven configurations.
- Update API base URI and environment details.
- Configure authentication credentials or tokens if required.
- Verify request payloads and test data.

Avoid committing sensitive credentials to GitHub.

## Test Execution

The framework supports execution through TestNG XML and Maven.

**Option 1: Run using TestNG XML**

1. Locate `testng.xml` in the project root.
2. Right-click the file.
3. Select **Run as TestNG Suite** (Eclipse) or **Run** (IntelliJ IDEA).

**Option 2: Run using Maven**

Execute from the project root:

```bash
mvn clean test
```

To execute a specific TestNG suite:

```bash
mvn clean test -Dsurefire.suiteXmlFiles=testng.xml
```

*The specific suite command requires compatible Maven Surefire configuration.*

## Reporting & Logging

### Extent Reports

Generates interactive HTML reports containing:
- Passed, failed, and skipped test cases.
- Test execution details.
- Failure messages and validation results.
- Request/response details, if configured.

### Log4j

Captures execution information such as:
- API request execution.
- Response status codes.
- Validation checkpoints.
- Exceptions and debugging details.

Reports and logs are generated in their configured output directories.

## Best Practices

- Maintain reusable request specifications.
- Separate API endpoints, payloads, and test logic.
- Use meaningful assertions.
- Cover positive and negative scenarios.
- Avoid hardcoded credentials and environment-specific values.
- Maintain independent and reusable test cases.

## Future Enhancements

- Data-driven API testing.
- Parallel execution.
- Database validation.
- Advanced schema validation.
- CI/CD integration.
- API performance testing.

## Author

**Quality Automation Engineer**

Passionate about building smarter test automation solutions, identifying defects, improving software quality, and ensuring reliable software delivery.

---

Thank you for visiting! Contributions, suggestions, and feedback are always welcome.
