# Hello, World RESTful Web Service with Spring

This guide walks you through the process of creating a "Hello, World" RESTful web service with Spring.

## What You Will Build

You will build a service that accepts HTTP GET requests at:

    http://localhost:8080/greeting

It will respond with a JSON representation of a greeting, for example:

```json
{"id":1,"content":"Hello, World!"}
```

You can customize the greeting with an optional `name` parameter in the query string:

    http://localhost:8080/greeting?name=User

The `name` parameter value overrides the default value of `World` and is reflected in the response:

```json
{"id":1,"content":"Hello, User!"}
```

## What You Need

- Java 17 or later
- Gradle or Maven
- Your favorite IDE or editor

## Starting with Spring Initializr

You can use [Spring Initializr](https://start.spring.io/) to generate a pre-configured project. Choose Gradle or Maven, Java, and add the "Spring Web" dependency.

## Create a Resource Representation Class

The service handles `GET` requests for `/greeting`, optionally with a `name` parameter. The response is a JSON object like:

```json
{
  "id": 1,
  "content": "Hello, World!"
}
```

The `id` field is a unique identifier, and `content` is the greeting message.

Java example:

```java
public record Greeting(long id, String content, String host) { }
```

## Create a Resource Controller

The controller handles HTTP requests and returns a `Greeting` object:

```java
@RestController
public class GreetingController {
  private static final String template = "Hello, %s!";
  private final AtomicLong counter = new AtomicLong();

  @GetMapping("/greeting")
  public Greeting greeting(@RequestParam(defaultValue = "World") String name) {
    String host = "unknown";
    try {
      host = InetAddress.getLocalHost().getHostName();
    } catch (UnknownHostException e) {
      // leave host as "unknown"
    }
    return new Greeting(counter.incrementAndGet(), template.formatted(name), host);
  }
}
```

- `@GetMapping("/greeting")` maps GET requests to the `greeting()` method.
- `@RequestParam` binds the query parameter `name`.
- The method returns a new `Greeting` object, which Spring automatically converts to JSON.

## Run the Service

Build the project:

```
./gradlew build
```

Run the JAR file:

```
java -jar build/libs/rest-service-complete-0.0.1-SNAPSHOT.jar
```

## Test the Service

Visit `http://localhost:8080/greeting` in your browser or use curl:

```
curl http://localhost:8080/greeting
```

Response:

```json
{"id":1,"content":"Hello, World!","host":"your-hostname"}
```

Try with a name:

```
curl "http://localhost:8080/greeting?name=User"
```

Response:

```json
{"id":2,"content":"Hello, User!","host":"your-hostname"}
```

## See Also

- [Spring Guides](https://spring.io/guides)
- [Building an Application with Spring Boot](https://spring.io/guides/gs/spring-boot/)
- [Consuming a RESTful Web Service](https://spring.io/guides/gs/consuming-rest/)
