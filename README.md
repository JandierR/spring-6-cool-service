# Cool Drink Service (`spring-6-cool-service`)

> **Course Project:** Built as part of a hands-on microservices ecosystem following John Thompson's *Spring Framework 6 / Spring Boot 3* course.

## Overview

The `spring-6-cool-service` is an event-driven worker microservice within the Brewery ecosystem. Operating as an asynchronous background worker, it listens for beverage preparation events published to Apache Kafka and handles orders categorized under cool-temperature preparation profiles.

It uses `spring-7-rest-mvc-api` to deserialize incoming event payloads and publishes completion events (`DrinkPreparedEvent`) back to Kafka once preparation is complete.

## Key Features

* **Kafka Listener:** Consumes `DrinkRequestEvent` messages asynchronously from Apache Kafka topics.
* **Temperature Processing:** Filters and handles order lines specifically requiring cool preparation parameters.
* **Event Feedback Loop:** Emits a `DrinkPreparedEvent` back to Kafka to inform downstream systems when drink fulfillment completes.
* **Shared Data Contract:** Imports `spring-7-rest-mvc-api` for shared DTOs and event payload definitions.

## Role in Architecture

```mermaid
graph TD
    ResourceServer[Brewery Resource Server] -->|1. Publishes DrinkRequestEvent| Kafka[Apache Kafka]
    
    subgraph Cool Worker Domain
        Kafka -->|2. Consumes Event| CoolService[Cool Service<br/>spring-6-cool-service]
        CoolService -->|3. Processes Cool Drink| CoolService
        CoolService -->|4. Publishes DrinkPreparedEvent| Kafka
    end
    
    subgraph Shared Contracts
        SharedLib[spring-7-rest-mvc-api] -. Maven Dependency .-> CoolService
    end

```

## Tech Stack & Dependencies

* **Java Version:** 17
* **Framework:** Spring Boot 3
* **Messaging:** Apache Kafka (`spring-kafka`)
* **Shared Library:** `spring-7-rest-mvc-api`
* **Tools:** Lombok, Maven

## Getting Started

### Prerequisites

1. Java 17+
2. Apache Kafka running on port `9092`
3. Local installation of `spring-7-rest-mvc-api` (`./mvnw clean install`)

### Configuration

Kafka listener settings are defined in `src/main/resources/application.yml`:

```yaml
spring:
  kafka:
    bootstrap-servers: localhost:9092
    consumer:
      group-id: cool-service-group
      auto-offset-reset: earliest

```

### Running Locally

```bash
# Clone the repository
git clone [https://github.com/JandierR/spring-6-cool-service.git](https://github.com/JandierR/spring-6-cool-service.git)
cd spring-6-cool-service

# Run the listener service
./mvnw spring-boot:run

```

## Testing

Run unit and listener integration tests using Maven:

```bash
./mvnw test

```
