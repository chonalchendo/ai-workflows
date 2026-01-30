---
name: designing-architecture
description: Software architecture principles and patterns including SOLID, DDD, hexagonal architecture, and system design. Use when designing new systems, choosing architectural patterns, making technology decisions, or planning for scalability.
---

# Designing Architecture

Principles and patterns for designing maintainable, scalable, and robust software systems.

## Core Architecture Principles

### SOLID Principles

| Principle                 | Summary                                     | Violation Sign                           |
| ------------------------- | ------------------------------------------- | ---------------------------------------- |
| **S**ingle Responsibility | One reason to change                        | Class does too many things               |
| **O**pen/Closed           | Open for extension, closed for modification | Modifying existing code for new features |
| **L**iskov Substitution   | Subtypes replaceable for base types         | Overrides break parent behavior          |
| **I**nterface Segregation | Small, focused interfaces                   | Classes implement unused methods         |
| **D**ependency Inversion  | Depend on abstractions                      | High-level modules depend on low-level   |

### The Dependency Rule

```
Outer layers depend on inner layers, NEVER the reverse.

┌─────────────────────────────────────┐
│     Frameworks & Drivers           │  ← Database, Web, UI
├─────────────────────────────────────┤
│     Interface Adapters             │  ← Controllers, Presenters, Gateways
├─────────────────────────────────────┤
│     Application Business Rules     │  ← Use Cases
├─────────────────────────────────────┤
│     Enterprise Business Rules      │  ← Entities
└─────────────────────────────────────┘

Dependencies point INWARD only.
```

## Architectural Patterns

### Layered Architecture

```
┌─────────────────────────────────────┐
│     Presentation Layer             │  ← UI, API Controllers
├─────────────────────────────────────┤
│     Application Layer              │  ← Use Cases, Services
├─────────────────────────────────────┤
│     Domain Layer                   │  ← Business Logic, Entities
├─────────────────────────────────────┤
│     Infrastructure Layer           │  ← Database, External APIs
└─────────────────────────────────────┘
```

**Use when**: Traditional applications, clear separation needed
**Avoid when**: High-performance needs, event-driven systems

### Hexagonal Architecture (Ports & Adapters)

```
           ┌───────────────┐
           │   Primary     │
           │   Adapters    │  ← REST API, CLI, GraphQL
           └───────┬───────┘
                   │
        ┌──────────▼──────────┐
        │                     │
        │   ┌───────────┐     │
        │   │   Core    │     │
Primary │   │  Domain   │     │ Secondary
Ports   │   │  Logic    │     │ Ports
        │   └───────────┘     │
        │                     │
        └──────────┬──────────┘
                   │
           ┌───────▼───────┐
           │   Secondary   │
           │   Adapters    │  ← Database, Message Queue, External API
           └───────────────┘
```

**Use when**: Testability is critical, multiple interfaces needed
**Avoid when**: Simple CRUD applications

### Event-Driven Architecture

```
Event Source → Event Bus → Event Handlers
     │              │              │
     ▼              ▼              ▼
  Produces    Routes Events    Consumes
  Events      (Kafka, RabbitMQ)  Events
```

**Use when**: Async processing, decoupling, audit trails
**Avoid when**: Immediate consistency required, simple workflows

## Design Patterns

### Creational Patterns

| Pattern                  | Purpose                                 | When to Use                      |
| ------------------------ | --------------------------------------- | -------------------------------- |
| **Factory**              | Create objects without specifying class | Object creation logic is complex |
| **Builder**              | Construct complex objects step-by-step  | Many optional parameters         |
| **Singleton**            | Single instance globally                | Shared resource (use sparingly)  |
| **Dependency Injection** | Inject dependencies externally          | Testability, loose coupling      |

### Structural Patterns

| Pattern        | Purpose                                | When to Use                                 |
| -------------- | -------------------------------------- | ------------------------------------------- |
| **Adapter**    | Convert interface to another           | Integrating incompatible systems            |
| **Decorator**  | Add behavior dynamically               | Extending functionality without inheritance |
| **Facade**     | Simplified interface to complex system | Hiding complexity                           |
| **Repository** | Abstract data access                   | Separating domain from persistence          |

### Behavioral Patterns

| Pattern                     | Purpose                        | When to Use                     |
| --------------------------- | ------------------------------ | ------------------------------- |
| **Strategy**                | Interchangeable algorithms     | Multiple ways to do something   |
| **Observer**                | Notify dependents of changes   | Event systems, reactive updates |
| **Command**                 | Encapsulate actions as objects | Undo/redo, queuing, logging     |
| **Chain of Responsibility** | Pass request along handlers    | Middleware, validation chains   |

## Domain-Driven Design Concepts

### Strategic Design

| Concept                 | Definition                                        | Example                                   |
| ----------------------- | ------------------------------------------------- | ----------------------------------------- |
| **Bounded Context**     | Explicit boundary for a domain model              | Order context, Shipping context           |
| **Ubiquitous Language** | Shared vocabulary between devs and domain experts | "Order", "Line Item", "Fulfillment"       |
| **Context Map**         | How bounded contexts relate                       | Customer shared between Sales and Support |

### Tactical Patterns

| Pattern            | Purpose                              | Example                      |
| ------------------ | ------------------------------------ | ---------------------------- |
| **Entity**         | Object with identity                 | User, Order                  |
| **Value Object**   | Object without identity              | Money, Address               |
| **Aggregate**      | Cluster of entities with root        | Order + LineItems            |
| **Domain Event**   | Something that happened              | OrderPlaced, PaymentReceived |
| **Repository**     | Collection-like access to aggregates | OrderRepository              |
| **Domain Service** | Logic that doesn't fit entities      | PricingService               |

## System Design Considerations

### Scalability Patterns

| Pattern                | Description            | Trade-off              |
| ---------------------- | ---------------------- | ---------------------- |
| **Horizontal Scaling** | Add more instances     | Statelessness required |
| **Vertical Scaling**   | Bigger machines        | Hardware limits        |
| **Caching**            | Store computed results | Cache invalidation     |
| **Database Sharding**  | Split data across DBs  | Query complexity       |
| **Read Replicas**      | Separate read/write    | Eventual consistency   |

### Resilience Patterns

| Pattern                | Purpose                   | Implementation                            |
| ---------------------- | ------------------------- | ----------------------------------------- |
| **Circuit Breaker**    | Prevent cascade failures  | Fail fast when downstream is down         |
| **Retry with Backoff** | Handle transient failures | Exponential delay between retries         |
| **Bulkhead**           | Isolate failures          | Separate thread pools per dependency      |
| **Timeout**            | Bound waiting time        | Max wait for responses                    |
| **Fallback**           | Graceful degradation      | Default behavior when service unavailable |

## Anti-Patterns to Avoid

1. **Big Ball of Mud** - No clear structure, everything depends on everything
2. **Golden Hammer** - Using one pattern for all problems
3. **Premature Optimization** - Designing for scale before proving need
4. **Analysis Paralysis** - Over-designing, never shipping
5. **Distributed Monolith** - Microservices with tight coupling
6. **Anemic Domain Model** - Entities with only getters/setters
7. **God Object** - One class that does everything
8. **Leaky Abstraction** - Implementation details leak through interfaces

## Decision Checklist

Before finalizing an architecture decision, verify:

- [ ] Does it solve the actual problem?
- [ ] Is it the simplest solution that works?
- [ ] Can the team maintain it?
- [ ] Does it align with existing patterns?
- [ ] Is it testable?
- [ ] Can it evolve as requirements change?
- [ ] Are the trade-offs acceptable?
- [ ] Is the decision documented?
