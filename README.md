# REST API Automation Framework

Production-grade API testing framework built with REST Assured, TestNG, and Allure.

## Description and workflow

**Description:** A Java REST Assured, TestNG, and Allure framework for deterministic API checks, request
handling, and JSON schema validation.

**Workflow:**
1. The default TestNG suite starts a local WireMock fixture.
2. Reusable API clients send requests to the fixture and tests verify responses and schemas.
3. The suite stops the fixture after tests; Allure results are available for reporting.

**Run and validate:** Run `mvn test` for the local fixture suite; it requires no
   external API or credentials.

## Tech Stack
- Java 17
- REST Assured 5.4.0
- TestNG 7.9.0
- Jackson 2.16.1
- Allure Reports
- JSON Schema Validation

## Framework Architecture
src
├── main/java/com/api/automation
│   ├── client       → ApiClient (GET, POST, PUT, DELETE)
│   ├── config       → ConfigManager (Singleton)
│   ├── models       → User, LoginRequest (POJOs)
│   └── utils        → SchemaValidator
└── test/java/com/api/automation
├── base         → BaseTest
└── tests        → GetUserTest, CreateUserTest

## Key Features
- Reusable ApiClient with RequestSpecBuilder
- API Key authentication
- JSON Schema Validation
- Allure test reporting
- TestNG parallel execution

## Run the local end-to-end suite

The default TestNG suite starts its WireMock server on loopback, runs the API
tests against deterministic fixtures, and stops the server afterward. It needs
no external API, account, API key, or network access:

```powershell
mvn test
```

For CI, the same local fixture suite runs without secrets. `BASE_URL` and
`API_KEY` can override the example configuration for a separately authorized
integration environment; do not put real values in tracked files.

The example `api.key` in `config.properties` is a non-secret fixture token.
The framework's current test suite targets only `127.0.0.1:8089`.