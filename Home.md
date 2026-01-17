# NimbusDesk – Project Wiki

## Overview

**NimbusDesk** is a backend-first SaaS project built with modern **.NET** to demonstrate clean architecture, domain-driven design, and production-grade backend engineering practices.

The project is intentionally built **slowly and deliberately**, prioritizing:
- correctness over speed
- clarity over cleverness
- long-term maintainability over quick wins

NimbusDesk is designed as a **lightweight ticketing system** for small businesses and also serves as a portfolio-quality reference for clean backend architecture.

---

## Goals of the Project

- Build a real-world backend system, not a demo
- Apply Clean Architecture correctly
- Keep business rules protected inside the domain
- Avoid framework-driven design
- Make the system easy to reason about, test, and evolve
- Build in public and document architectural decisions

---

## High-Level Architecture

NimbusDesk follows **Clean Architecture** with strict boundaries:


Each layer has a single responsibility and depends only on layers inward.

---

## Layer Responsibilities

### Domain Layer
**Purpose:** Business rules and invariants

- Contains core entities and value objects
- Enforces all business rules (ticket lifecycle, valid transitions)
- Has no dependencies on frameworks, databases, or HTTP
- Throws domain-specific exceptions when rules are violated
- Fully unit-tested

Examples:
- `Ticket` entity
- `TicketStatus` and `TicketPriority` value objects

---

### Application Layer
**Purpose:** Use cases and orchestration

- Coordinates domain behavior
- Defines commands and handlers
- Performs application-level validation
- Depends only on domain abstractions
- No persistence or HTTP concerns

Examples:
- CreateTicket use case
- CloseTicket use case
- Application-layer validation using FluentValidation

---

### Infrastructure Layer
**Purpose:** Technical implementations

- Implements persistence using EF Core
- Contains DbContext, repositories, and mappings
- Uses Fluent API mapping (no domain pollution)
- Adapts domain models to database schema

Key principle:

> Infrastructure depends on Domain — never the other way around.

---

### API Layer
**Purpose:** System boundary (HTTP)

- Handles HTTP requests and responses
- Translates HTTP input into application commands
- Contains no business logic
- Global exception handling middleware
- Responsible for dependency injection and startup configuration

---

## Domain Model

### Ticket
Represents a customer issue.

Key properties:
- `Id`
- `Title`
- `Description`
- `Status`
- `Priority`
- `CreatedAt`
- `ClosedAt`

Rules enforced by the domain:
- A ticket always starts as **Open**
- Invalid state transitions are prevented
- A ticket cannot be closed twice
- `ClosedAt` is set only when the ticket is closed

---

### TicketStatus (Value Object)
Allowed values:
- Open
- InProgress
- Waiting
- Closed

Invalid values are rejected at domain boundaries.

---

### TicketPriority (Value Object)
Allowed values:
- Low
- Medium
- High

---

## Validation Strategy

NimbusDesk uses **layered validation**.

### Application-Layer Validation
- Validates request shape and basic correctness
- Prevents bad input from reaching the domain
- Implemented using FluentValidation
- Works on primitive types, not domain objects

### Domain Validation
- Enforces business rules
- Throws `DomainException` when invariants are violated

---

## Error Handling

- Centralized global exception-handling middleware
- `DomainException` → HTTP 400
- Validation errors → HTTP 400 with structured response
- Unhandled errors → HTTP 500 with safe message
- No stack traces exposed to clients

---

## Persistence & Migrations

- SQL Server is used as the database
- EF Core with Fluent API mapping
- No EF attributes in domain entities
- Migrations live in the Infrastructure project
- Database updates executed via startup project (API)

---

## API Endpoints (Current)

- `POST /api/tickets` → Create a ticket
- `GET /api/tickets/{id}` → Get ticket by ID
- `POST /api/tickets/{id}/close` → Close a ticket

All endpoints respect domain rules and validation boundaries.

---

## Testing Strategy

- xUnit used for testing
- Domain tests written before persistence
- Business rules locked with unit tests
- Integration tests planned for API + database

---

## Configuration & Secrets

- `appsettings.json` committed with safe defaults
- `appsettings.Development.json` ignored
- No secrets committed to source control
- Designed for future use with environment variables and cloud secret stores

---

## Branching Strategy

- `main` → stable milestones
- `develop` → active development

This keeps the main branch clean and always in a releasable state.

---

## Current Status

**Completed**
- Clean Architecture setup
- Domain model with invariants
- Domain unit tests
- Application use cases (Create, GetById, Close)
- EF Core mapping and migrations
- Global exception handling
- Application-layer validation

**Planned**
- Integration tests
- Read/list endpoints
- Multi-tenant foundations
- Authentication & authorization
- Cloud deployment
- Responsible AI features (later phase)

---

## Philosophy

NimbusDesk is built with the belief that:
- good software is calm
- boundaries matter
- business rules deserve protection
- architecture is about decision-making, not folders

This project values **engineering depth over feature count**.
