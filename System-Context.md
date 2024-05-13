# System Context

```mermaid
C4Context

title System Context diagram

Person(personAlias, "User", "a customer of the bank")
System(systemAlias, "EMI Calculator", "Allow customers calculate EMI for a loan")

Rel(personAlias, systemAlias, "view historical and calculates EMI using")

UpdateLayoutConfig($c4ShapeInRow="1")
```

## Functional requirements

- User can insert the values to calculate the EMI for a loan
- User can request a historical of all the queries done to the calculator