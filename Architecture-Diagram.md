# Architecture

<img width="1131" height="1053" alt="A graphic illustration of the monolith architecture" src="https://github.com/user-attachments/assets/655fa263-5127-4ddc-9c6c-11fe00d464fa" />

## Summary

A layered monolith application designed as a minimum viable product. Structured with separation of concerns for maintainability and extensibility.

### UI Layer
Handles user interaction through the console. Captures input and displays results.

### Application Services Layer
Governs business logic. Perform tasks with domain objects like recording debts, payments, and bills. It contains the core workflow logic.

### Domain Layer
Defines the core business entities (e.g., Debt, Bill, Payment) and their rules. This layer encapsulates domain and class relationships.

### Persistence Layer
Responsible for storing and retrieving application data and business state between sessions.