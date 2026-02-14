# Sample Spring Boot Project

A sample Spring Boot application built with **Java 21**.

## Requirements

- Java 21 or higher

## Building the Project

```bash
./gradlew build
```

## Running the Application

```bash
./gradlew bootRun
```

Or run the JAR directly:

```bash
java -jar build/libs/sample-spring-boot-1.0.0-SNAPSHOT.jar
```

## Testing

Run the test suite:

```bash
./gradlew test
```

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/hello` | GET | Returns a greeting message and Java version |

### Example Request

```bash
curl http://localhost:8080/api/hello
```

### Example Response

```json
{
  "message": "Hello from Spring Boot!",
  "javaVersion": "21.0.9"
}
```

## Project Structure

```
├── src/
│   ├── main/
│   │   ├── java/com/example/sample/
│   │   │   ├── SampleApplication.java
│   │   │   └── controller/
│   │   │       └── HelloController.java
│   │   └── resources/
│   │       └── application.properties
│   └── test/
│       └── java/com/example/sample/
│           └── controller/
│               └── HelloControllerTest.java
├── build.gradle
├── settings.gradle
└── README.md
```
