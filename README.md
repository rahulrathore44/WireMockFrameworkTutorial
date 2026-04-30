# WireMock Framework Tutorial

Multi-module Maven project for WireMock HTTP mocking in Java.

**Java 21 | Maven | WireMock 3.13.0**

## Course Link (Discount Coupon)

https://www.udemy.com/course/mastering-wiremock-for-effective-api-testing/

## YouTube Playlist

- **Generative AI & MCP Server** https://www.youtube.com/playlist?list=PLlsKgYi2Lw71W87UuedhbpOvIWNifPVo9

- **Karate framework - Test Automation Made Simple** https://www.youtube.com/playlist?list=PLlsKgYi2Lw72TXZxTNVvRn7A8IznAJcz2

- **C# HttpClient** https://www.youtube.com/playlist?list=PLlsKgYi2Lw722PMqESdivKJQgRtJAdbzn


## Modules

- **wiremocklearning** - Basic WireMock examples and tutorials
- **library** - Production-ready Pet API client with layered architecture

## Technology Stack

| Framework | Version | Purpose |
|-----------|---------|---------|
| WireMock | 3.13.0 | HTTP mocking |
| JUnit Jupiter | 5.12.2 | Testing framework |
| Apache HttpComponents | 4.5.14 | HTTP client |
| Jackson | 2.20.0 | JSON/XML serialization |
| Resilience4j | 2.3.0 | Retry patterns |
| Handlebars | 4.5.0 | Response templating |

## Architecture

### library Module - 5 Layer Design

1. **Configuration** (`org.learning.config`) - Client setup with Builder pattern
2. **Communication** (`org.learning.communication`) - HTTP operations with retry support
3. **Transformation** (`org.learning.transform`) - JSON/XML serialization
4. **Validation** (`org.learning.validation`) - Schema validation
5. **Interaction** (`org.learning.interaction`) - High-level API facade (`PetLibrary`)

## Build & Run

### Command Line

```bash
# Build entire project
mvn clean install

# Build specific module
mvn clean install -pl library

# Run all tests
mvn test

# Run tests for specific module
mvn test -pl library

# Run single test class
mvn test -Dtest=TestStartServer

# Run specific test method
mvn test -Dtest=TestStartServer#testServerStart
```

### IDE

**IntelliJ IDEA:**
- Import: File → Open → Select project root
- Run tests: Right-click test/class/method → Run
- Build: Build → Build Project (Ctrl+F9)

**Eclipse:**
- Import: File → Import → Maven → Existing Maven Projects
- Run tests: Right-click → Run As → JUnit Test

## Usage Example

```java
// Configure client
Configuration config = new Configuration.ConfigurationBuilder()
    .withUrl("http://localhost:8080")
    .withContentType(ContentType.APPLICATION_JSON)
    .build();

// Initialize library
PetLibrary library = PetLibrary.getBuilder()
    .withConfiguration(config)
    .withDataType(DataType.JSON)
    .build();

// Use API
Pet pet = library.createPet(newPet);
List<Pet> allPets = library.getAllPets();
Pet foundPet = library.findPetById(123);
library.deletePet(123);
```

## Testing with WireMock

```java
@WireMockTest(httpPort = 8080)
class MyTest {
    @Test
    void testApi(WireMockRuntimeInfo wmInfo) {
        stubFor(get(urlPathEqualTo("/api/pets"))
            .willReturn(aResponse()
                .withStatus(200)
                .withBody("{\"id\":1,\"name\":\"Fluffy\"}")));
    }
}
```