# PharmaPOS System

A microservices system built with **.NET**. Two services work together: employee changes in one service create and update users in the other. Authentication is handled by **Keycloak**, and the services talk through **RabbitMQ** and REST. The whole system starts with one command.

![PharmaPOS users list showing a user created from an employee](docs/pharmapos-users.png)

## Services

| Service | Role | Repo |
|---|---|---|
| **EmployeeAdminPortal** | Employee management. Publishes employee events and proxies PharmaPOS admin data. | [EmployeeAdminPortal](https://github.com/MahmoudAyta/EmployeeAdminPortal) |
| **PharmaPOS** | Pharmacy point of sale. Consumes employee events to sync users and exposes admin-only endpoints. | [Pharma_POS](https://github.com/MahmoudAyta/Pharma_POS) |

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
    POS->>POS: Create user (same id)
    Admin->>POS: GET /api/Admin/users (Admin JWT)
    POS-->>Admin: Users list, including the new user
```

Update and delete work the same way: `EmployeeUpdated` changes the PharmaPOS user, and `EmployeeDeleted` deactivates it. Consumers ignore duplicate events.

## Features

* Event-driven user sync with MassTransit and RabbitMQ
* JWT authentication with Keycloak, including realm role mapping
* Role-based authorization (`Admin`, `Pharmacist`, `Cashier`)
* Service-to-service authentication with the OAuth2 client credentials flow
* Swagger UI login through Keycloak (password flow)
* Clear error responses when a downstream service is unavailable (503)
* Databases created automatically on startup in development
* Everything runs with Docker Compose

## Quick Start

Requirements: **Docker Desktop** and **Git**.

Clone the three repos **side by side** in one folder. The compose file uses relative paths to build the APIs:

```bash
git clone https://github.com/MahmoudAyta/pharmapos-system.git
git clone https://github.com/MahmoudAyta/EmployeeAdminPortal.git
git clone https://github.com/MahmoudAyta/Pharma_POS.git
cd pharmapos-system
docker compose up --build
```

The first build takes a few minutes. When the logs show both APIs listening, open the links below.

| What | Address | Login |
|---|---|---|
| EmployeeAdminPortal Swagger | http://localhost:5237/swagger | see below |
| PharmaPOS Swagger | http://localhost:5043/swagger | see below |
| Keycloak admin | http://localhost:8080 | `admin` / `admin` |
| RabbitMQ UI | http://localhost:15672 | `guest` / `guest` |
| SQL Server | `localhost,1433` | `sa` / `Dev_Passw0rd!` |

### Try it

1. Open the EmployeeAdminPortal Swagger and click **Authorize**:
   username `testadmin`, password `123456`, client_id `employee-portal-api`, client_secret `dev-employee-secret`.
2. `POST /api/Employees` with a new employee.
3. Open the PharmaPOS Swagger and click **Authorize**:
   username `testadmin`, password `123456`, client_id `pharmapos-api`, client_secret `dev-pharmapos-secret`.
4. `GET /api/Admin/users`. The new employee is there with the same `id`.
5. Back in EmployeeAdminPortal, `GET /api/PharmaPOS/users` returns the same list through a service-to-service call.

**EmployeeAdminPortal**

![EmployeeAdminPortal Swagger](https://github.com/user-attachments/assets/f2fcaa1e-143d-492e-9b5a-e8fa20d2d56b)

**PharmaPOS**

![PharmaPOS Swagger](https://github.com/user-attachments/assets/10817aa5-280d-4e53-b35f-c3d6b38f3b13)

![Creating an employee](https://github.com/user-attachments/assets/a4abbfc6-5709-4e2f-a641-6cc42ec615fe)

![RabbitMQ queues](https://github.com/user-attachments/assets/95a4a13f-5146-4ea1-b0f8-712b305c76f4)

To stop everything: `docker compose down`.

## Notes

* All credentials and secrets in this repo are **development-only** values. Do not reuse them anywhere real.
* Keycloak runs in dev mode and imports the `pharmapos` realm from `keycloak/pharmapos-realm.json` at startup.
* The project uses MassTransit 8.x.

## Tech Stack

.NET, ASP.NET Core, Entity Framework Core, SQL Server, MassTransit, RabbitMQ, Keycloak, Docker Compose, Serilog, Swagger

## Roadmap

* Unit tests and GitHub Actions CI
* Outbox pattern, so events are not lost when RabbitMQ is down
* `[Authorize]` on the employee endpoints
* SignalR notifications
* API gateway (YARP)
* Shared contracts package
