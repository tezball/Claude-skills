---
name: clean-architecture-ddd
description: Apply Clean Architecture and Domain-Driven Design when shaping a codebase. Domain at the center, dependencies pointing inward, ubiquitous language in the model, behavior on entities (not anemic data). Use when introducing a new module, designing a feature with non-trivial domain logic, reviewing layering, or refactoring code that has business rules tangled with frameworks/IO.
---

# Clean Architecture + DDD

The domain is the heart of the application. Frameworks, databases, HTTP, and UI are details that plug in at the edges.

> "When possible" — small scripts, glue code, and one-off CLIs don't need this. Apply it where there is real business logic worth modelling.

## Layering (inside-out)

```
┌─────────────────────────────────────────────┐
│  Infrastructure  (DB, HTTP clients, queues) │
│  ┌───────────────────────────────────────┐  │
│  │  Adapters  (controllers, repos impls) │  │
│  │  ┌─────────────────────────────────┐  │  │
│  │  │  Application  (use cases)       │  │  │
│  │  │  ┌───────────────────────────┐  │  │  │
│  │  │  │  Domain  (entities, VOs,  │  │  │  │
│  │  │  │  aggregates, services,    │  │  │  │
│  │  │  │  events, ports/interfaces)│  │  │  │
│  │  │  └───────────────────────────┘  │  │  │
│  │  └─────────────────────────────────┘  │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

**Rule of dependencies:** source code dependencies only point inward. The domain depends on nothing. Application depends only on domain. Adapters depend on application + domain. Infrastructure wires it all.

## What lives where

- **Domain** — entities, value objects, aggregates, domain services, domain events, repository *interfaces* (ports), invariants. Pure. No `@Entity` (JPA), no `@RestController`, no `import jakarta.*` or framework annotations except where the framework is genuinely zero-cost.
- **Application** — use cases / interactors that orchestrate domain objects to fulfil a user goal. One use case per goal (`PlaceOrder`, `CancelSubscription`). Transactional boundary lives here.
- **Adapters** — controllers translating HTTP/CLI/queue to use case calls; repository implementations translating between domain and persistence; presenters translating domain to view models.
- **Infrastructure** — concrete tech: Spring, Hibernate, Kafka, AWS SDK, file system. Configuration and wiring.

## DDD building blocks

- **Entity** — has identity that persists across changes (`Order#id`). Equality by id.
- **Value Object** — defined by its attributes; immutable; equality by value (`Money`, `EmailAddress`, `DateRange`). Prefer VOs for any concept that isn't an identity.
- **Aggregate** — cluster of entities + VOs with one **aggregate root** as the only external entry point. Invariants are enforced inside the aggregate. Other aggregates are referenced by id, never by object reference.
- **Domain Service** — behavior that doesn't naturally belong to a single entity (e.g. `TransferFundsService` between two `Account` aggregates).
- **Repository** — collection-like interface for an aggregate root, defined in the domain, implemented in adapters.
- **Domain Event** — past-tense fact (`OrderPlaced`, `PaymentFailed`). Emitted from aggregates; handled outside.
- **Factory** — encapsulates non-trivial construction, especially when invariants must hold from birth.
- **Bounded Context** — a model boundary with its own ubiquitous language. The same word (`Customer`) can mean different things in `Sales` vs `Support`; don't unify them.

## Rules

1. **No anemic models.** If your entity is only getters and setters and the logic lives in a `*Service`, move the logic onto the entity. Behavior belongs with the data it operates on.
2. **Ubiquitous language.** Class, method, and variable names match the words domain experts use. Rename code when the language evolves.
3. **Value objects over primitives.** A `String email` is a bug magnet; an `EmailAddress` validates on construction and self-documents.
4. **Aggregates enforce invariants.** Mutations go through the root. The root never returns mutable internals — return copies or VOs.
5. **Reference other aggregates by id.** `Order` holds `CustomerId`, not `Customer`. Cross-aggregate consistency is eventual, via domain events.
6. **Ports in, adapters out.** Domain declares `interface OrderRepository`; the JPA/Mongo implementation lives in adapters and is injected.
7. **Use cases are thin.** They load aggregates, call domain methods, persist, emit events. Business rules stay in the domain.
8. **Frameworks are details.** You should be able to swap Spring for Micronaut, or Postgres for DynamoDB, without touching the domain. If you can't, the layering has leaked.
9. **Tests follow the layers.** Unit tests for domain (no mocks needed — it's pure). Use case tests with in-memory ports. Adapter/integration tests for real IO. End-to-end tests sparingly.

## Smells

- Domain classes annotated with `@Entity`, `@Table`, `@JsonProperty`, etc.
- A `*Service` containing all the business logic and entities holding only fields.
- Controllers calling repositories directly.
- Use cases containing SQL, HTTP, or framework concerns.
- One giant aggregate spanning the whole system.
- Repositories with query methods that leak persistence concerns (`findByEmailIgnoreCaseAndStatusIn`) into use cases.

## When to skip / soften

- Trivial CRUD with no real invariants — a thinner stack is fine.
- Prototypes and spikes — note the debt, simplify later.
- Cross-cutting infrastructure (logging, metrics) — applied via decorators/aspects, not modelled in the domain.

## Checklist for a new module

- [ ] Can I describe the model using only domain words?
- [ ] Does the domain compile without any framework dependency?
- [ ] Are aggregates clearly identified, with one root each?
- [ ] Are repositories defined as interfaces in the domain?
- [ ] Do use cases read like a script of domain operations?
- [ ] Could I delete the web layer and still run the domain in tests?
