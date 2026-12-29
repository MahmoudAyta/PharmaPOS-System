# PharmaPOS System

A microservices system built with **.NET**. Two services work together, secured by **Keycloak** and connected through **RabbitMQ**.

## Services

| Service | Role | Repo |
|---|---|---|
| **EmployeeAdminPortal** | Employee management. Publishes employee events and proxies PharmaPOS admin data. | [EmployeeAdminPortal](https://github.com/MahmoudAyta/EmployeeAdminPortal) |
| **PharmaPOS** | Pharmacy point of sale. Consumes employee events to sync users and exposes admin endpoints. | [PharmaPOS](https://github.com/MahmoudAyta/Pharma_POS) |

## Architecture

```mermaid
flowchart LR
    KC[Keycloak]
    EAP[EmployeeAdminPortal]
    MQ[(RabbitMQ)]
    POS[PharmaPOS]
    DB1[(SQL Server)]
    DB2[(SQL Server)]

    EAP --> DB1
    POS --> DB2
    EAP -- "Employee events" --> MQ
    MQ -- "consume" --> POS
    EAP -- "REST + JWT" --> POS
    EAP -. "client credentials token" .-> KC
    POS -. "validate JWT" .-> KC
```

## Event Flow

```mermaid
sequenceDiagram
    participant Admin
    participant EAP as EmployeeAdminPortal
    participant MQ as RabbitMQ
    participant POS as PharmaPOS

    Admin->>EAP: POST /api/Employees
    EAP->>EAP: Save employee
    EAP->>MQ: Publish EmployeeCreated
    MQ->>POS: Deliver event
    POS->>POS: Create user
    Admin->>POS: GET /api/Admin/users (Admin JWT)
    POS-->>Admin: Users list, including the new user
```

## Authentication

* **Users** log in through Keycloak (OAuth2 password flow in Swagger UI) and call APIs with a JWT.
* **Service to service:** EmployeeAdminPortal gets a token with the client credentials flow and calls PharmaPOS admin endpoints.
* **Roles** (`Admin`, `Pharmacist`, `Cashier`) are read from the Keycloak `realm_access.roles` claim.

## Tech Stack

.NET, ASP.NET Core, Entity Framework Core, SQL Server, MassTransit, RabbitMQ, Keycloak, Serilog, Swagger

## Run Locally

Requirements: .NET SDK, SQL Server, Docker (for RabbitMQ), Keycloak with realm `pharmapos`.

1. Start RabbitMQ:
   ```bash
   docker run -d --name rabbitmq -p 5672:5672 -p 15672:15672 rabbitmq:3-management
   ```
2. Start Keycloak and import or create the `pharmapos` realm with the clients `employee-portal-api` and `pharmapos-api`.
3. Run PharmaPOS (`https://localhost:7088`). See its README.
4. Run EmployeeAdminPortal. See its README.
5. Create an employee in EmployeeAdminPortal Swagger. The new user then appears in PharmaPOS `GET /api/Admin/users`.

## Roadmap

* docker-compose for the full system
* Outbox pattern and idempotent consumers
* `EmployeeUpdated` consumer
* SignalR notifications
* API gateway (YARP)
* CI with GitHub Actions
