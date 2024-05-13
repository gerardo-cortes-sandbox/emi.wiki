# Containers

```mermaid
C4Component

Person(user, "User", "a customer of the bank")

System_Boundary(b1, "EMI System") {
    Container(ui, "EMI-UI", "angular", "The main interface that the customer interacts with")
    Container(api, "EMI-API", "java", "Handles all business logic")
    ContainerDb(db, "Database", "H2", "Store EMI calculations and user data")
}

Rel(user, ui, "view historical and calculates using", HTTP)
Rel(api, db, "Reads/Writes")
Rel(ui, api, "Uses", "HTTP/JSON")

UpdateLayoutConfig($c4ShapeInRow="3")

```

## EMI-UI
Provides the functionality to users via web browser
- TypeScript
- Angular

## EMI-API
Provides functionality via JSON/REST API
- Java
- Spring Boot
- Maven

## DB
Storage calculations and user data.
- Relational Database Schema
- H2
