# Spring Boot RabbitMQ Microservices Demo

This project demonstrates a microservices architecture using Spring Boot and RabbitMQ for asynchronous messaging. It consists of multiple services acting as producers and consumers.

## Architecture Overview

The system is composed of the following components:

*   **microservices-messaging-producer**: A Spring Boot application that acts as a message producer, sending messages to a RabbitMQ exchange.
*   **microservices-messaging-consumer**: A Spring Boot application that consumes messages from RabbitMQ and interacts with a MySQL database.
*   **spring-rabbitmq-consumer**: An additional consumer service demonstrating RabbitMQ integration.
*   **demo**: A demo service (likely another example or utility service within the ecosystem).

## Technologies Used

*   **Java**: 17
*   **Spring Boot**: 3.2.0 / 3.5.9
*   **RabbitMQ**: Message Broker
*   **MySQL**: Relational Database
*   **Lombok**: Boilerplate code reduction
*   **Maven**: Build tool

## Prerequisites

Before running the applications, ensure you have the following installed and running:

*   **JDK 17**
*   **Maven**
*   **RabbitMQ Server** (running on default port 5672)
*   **MySQL Server** (running on default port 3306)

## Getting Started

### 1. Build the Projects

Navigate to each service directory and build the project using Maven:

```bash
cd microservices-messaging-producer
mvn clean install

cd ../microservices-messaging-consumer
mvn clean install

# Repeat for other services as needed
```

### 2. Run the Services

You can run each service using the Spring Boot Maven plugin:

**Producer:**
```bash
cd microservices-messaging-producer
mvn spring-boot:run
```

**Consumer:**
```bash
cd microservices-messaging-consumer
mvn spring-boot:run
```

Ensure your RabbitMQ and MySQL servers are running before starting the services. Configuration for these connections can typically be found in `src/main/resources/application.properties` or `application.yml` within each project.
