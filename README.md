# Spring Boot FIPE API

This project is a Spring Boot application that provides an API for retrieving FIPE table values and interacting with an external API that requires an API key.

## Project Structure

```
spring-boot-fipe-api
├── src
│   ├── main
│   │   ├── java
│   │   │   └── com
│   │   │       └── example
│   │   │           └── fipeapi
│   │   │               ├── FipeApiApplication.java
│   │   │               ├── controller
│   │   │               │   ├── FipeController.java
│   │   │               │   └── ApiKeyController.java
│   │   │               ├── service
│   │   │               │   ├── FipeService.java
│   │   │               │   └── ApiKeyService.java
│   │   │               └── model
│   │   │                   └── FipeModel.java
│   │   └── resources
│   │       ├── application.properties
│   │       └── static
│   │       └── templates
│   └── test
│       ├── java
│       │   └── com
│       │       └── example
│       │           └── fipeapi
│       │               └── FipeApiApplicationTests.java
│       └── resources
├── mvnw
├── mvnw.cmd
└── pom.xml
```

## Setup Instructions

1. **Clone the repository:**
   ```
   git clone <repository-url>
   cd spring-boot-fipe-api
   ```

2. **Build the project:**
   ```
   ./mvnw clean install
   ```

3. **Run the application:**
   ```
   ./mvnw spring-boot:run
   ```

## Usage

### Retrieve FIPE Table Value

Send a POST request to `/fipe` with the following JSON body:

```json
{
  "marca": "string",
  "modelo": "string",
  "ano": "integer"
}
```

### Access External API

Send a GET request to `/apikey` with the required API key in the headers.

## Dependencies

This project uses the following dependencies:

- Spring Boot
- Spring Web
- Spring Boot Starter Test

## License

This project is licensed under the MIT License.