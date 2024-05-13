# Containers

```mermaid
C4Component

title Component diagram

Person(user, "User", "a customer of the bank")

System_Boundary(b1, "EMI System") {
    Container(ui, "UI", "angular", "The main interface that the customer interacts with")
    Container(api, "API", "java", "Handles all business logic")
    ContainerDb(db, "Database", "H2", "Store EMI calculations and user data")
}

Rel(user, ui, "view historical and calculates using", HTTP)
Rel(api, db, "Reads/Writes")
Rel(ui, api, "Uses")

UpdateLayoutConfig($c4ShapeInRow="3")

```

## EMI-UI

## EMI-API