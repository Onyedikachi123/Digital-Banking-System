# Digital Banking System

A multi-service digital banking demo focused on transaction and fraud-detection flows. The repository description identifies Spring Boot, Kafka, Redis, and Saga patterns; service modules are organized at the root.

## Technology

Java and Spring Boot, with Docker Compose configuration for supporting infrastructure.

## Getting started

Requirements: a compatible JDK, Maven, and Docker Compose. Use `mvn clean install` from the repository root to build the Maven project. Use `docker compose up -d` to start the supporting services defined in `docker-compose.yml`. Start application services from their individual modules.
