# Event Sourcing Architecture

## Introduction

Event Sourcing is a software architecture pattern in which every change to an application's state is stored as an immutable event instead of updating and overwriting the current data. Each event represents something that has already happened, such as `OrderCreated`, `PaymentReceived`, or `ProductAddedToCart`. The event store becomes the primary source of truth, and the application's current state is reconstructed by replaying all events in chronological order. This approach provides complete traceability, simplifies auditing, improves debugging, and enables reliable recovery after failures. Event Sourcing is commonly used together with Command Query Responsibility Segregation (CQRS) to separate write operations from read operations.

---

# Why Event Sourcing?

Traditional applications update records directly in a database. As a result, previous states are lost unless additional auditing mechanisms are implemented.

Event Sourcing preserves every state transition by storing all events permanently.

Benefits include:

* Complete audit history
* Event replay
* Time-travel debugging
* Better fault recovery
* Improved support for distributed systems

---

# Traditional CRUD vs Event Sourcing

## Traditional CRUD

```text
Create Order
      |
      v
+------------------+
| Orders Table     |
| Status=Created   |
+------------------+
      |
Update Status
      |
      v
+------------------+
| Status=Shipped   |
+------------------+
```

Previous states are overwritten.

## Event Sourcing

```text
OrderCreated
PaymentReceived
OrderPacked
OrderShipped
```

Nothing is overwritten.

Every state transition is preserved.

---

# Architecture

```mermaid
flowchart LR

A[User Command]
B[Command Handler]
C[Domain Aggregate]
D[Event Store]
E[Projection]
F[Read Database]
G[Application]

A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
```

---

# Main Components

## Command

A command represents a user's request to perform an action.

Examples:

* CreateOrder
* CancelOrder
* ShipOrder
* MakePayment

Commands are validated before producing events.

---

## Event

An event is an immutable record describing something that has already happened.

Examples:

* OrderCreated
* PaymentReceived
* OrderCancelled
* ProductAdded

Example JSON event:

```json
{
  "eventId": "1001",
  "type": "OrderCreated",
  "orderId": "500",
  "customerId": "101",
  "amount": 250,
  "timestamp": "2026-07-25T10:30:00Z"
}
```

Events should never be modified after they are stored.

---

## Event Store

The Event Store stores all events in chronological order.

Example:

| Event Number | Event |
|--------------|-------|
| 1 | OrderCreated |
| 2 | ItemAdded |
| 3 | PaymentReceived |
| 4 | OrderPacked |
| 5 | OrderShipped |

The Event Store is:

* Append-only
* Immutable
* Durable
* The source of truth

---

## Aggregate

An Aggregate contains business rules.

Example:

```
ShipOrder Command

↓

Validate Order

↓

Generate OrderShipped Event
```

Business rules ensure that invalid operations cannot occur.

Example:

* An unpaid order cannot be shipped.
* A cancelled order cannot be paid.

---

## Projection

A projection converts events into query-friendly data.

Example:

Events

```
OrderCreated
PaymentReceived
OrderShipped
```

Read Model

```
Order ID
Customer
Status
Amount
```

Applications query the read model instead of replaying events every time.

---

# Event Flow

```mermaid
sequenceDiagram

actor User

User->>Application: CreateOrder Command
Application->>Aggregate: Validate Command
Aggregate->>Event Store: Save OrderCreated Event
Event Store->>Projection: Publish Event
Projection->>Read Database: Update Status
Read Database-->>User: Display Current State
```

---

# Step-by-Step Example

### Step 1

User submits:

```
CreateOrder
```

### Step 2

Application validates:

* Customer exists
* Inventory available
* Payment information valid

### Step 3

Application generates:

```
OrderCreated
```

### Step 4

Event is stored.

```
OrderCreated
```

### Step 5

Projection updates the read model.

```
Order 501

Status = Created
```

### Step 6

Customer pays.

```
PaymentReceived
```

Read model becomes:

```
Status = Paid
```

---

# Rebuilding Application State

Suppose the read database is accidentally deleted.

The application simply replays:

```
OrderCreated

↓

PaymentReceived

↓

OrderPacked

↓

OrderShipped
```

The current order status becomes:

```
Shipped
```

No information is lost because every event is stored permanently.

---

# Snapshotting

Applications with millions of events may require significant replay time.

Snapshots periodically save the latest aggregate state.

Example:

```
Events

1
2
3
...
1000

↓

Snapshot

↓

Replay only

1001
1002
1003
```

Snapshots improve performance by reducing replay time.

---

# CQRS Integration

Event Sourcing is commonly combined with CQRS.

```mermaid
flowchart LR

A[Commands]
B[Write Model]
C[Event Store]
D[Projection]
E[Read Model]
F[Queries]

A --> B
B --> C
C --> D
D --> E
E --> F
```

Benefits include:

* Faster queries
* Independent scaling
* Better separation of responsibilities

---

# Java Example

## Event

```java
public record OrderCreatedEvent(
    String orderId,
    String customerId
) {}
```

---

## Command

```java
public record CreateOrderCommand(
    String orderId,
    String customerId
) {}
```

---

## Aggregate

```java
public class OrderAggregate {

    public OrderCreatedEvent handle(CreateOrderCommand command) {
        return new OrderCreatedEvent(
                command.orderId(),
                command.customerId()
        );
    }

}
```

---

# Advantages

* Complete audit history
* Reliable recovery
* Time-travel debugging
* Easy event replay
* Better scalability
* Supports distributed systems
* Works well with CQRS
* Simplifies business event tracking

---

# Disadvantages

* More complex architecture
* Larger storage requirements
* Event versioning must be managed carefully
* Replay can become slow without snapshots
* Eventual consistency increases complexity

---

# Best Practices

* Keep events immutable.
* Name events in the past tense.
* Include timestamps and unique identifiers.
* Store only business facts.
* Use snapshots for large event streams.
* Make event handlers idempotent.
* Version events carefully.
* Keep aggregates focused on business rules.

---

# Common Use Cases

Event Sourcing is commonly used in:

* Banking systems
* Financial applications
* E-commerce platforms
* Inventory management
* Order processing
* Healthcare systems
* Insurance systems
* Logistics platforms
* Booking systems

---

# Conclusion

Event Sourcing is a powerful architectural pattern that stores every change as an immutable event instead of updating existing records. By treating the event store as the source of truth, applications can rebuild state at any time through event replay. This approach provides complete traceability, simplifies auditing, improves debugging, and supports reliable disaster recovery. Although Event Sourcing introduces additional complexity and requires careful event design, it is an excellent choice for systems where maintaining a complete history of changes is critical.

---

# References

* https://martinfowler.com/eaaDev/EventSourcing.html
* https://learn.microsoft.com/azure/architecture/patterns/event-sourcing
* https://microservices.io/patterns/data/event-sourcing.html
* https://docs.eventsourcingdb.io
* https://github.blog/2015-01-21-rendering-mermaid-diagrams-on-github/
* https://github.github.com/gfm/
