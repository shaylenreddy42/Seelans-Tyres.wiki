# Order Service

## Purpose

Provides functionality to work with customer's orders

## Mindmap of Dependencies

```mermaid

mindmap
    (Order Service)
        [Mandatory]
            SeelansTyresOrderDb | Unhealthy
        [Optional]
            Elasticsearch | Degraded

```

## Description of Dependencies

### Mandatory

* SeelansTyresOrderDb: Used to store a customer's orders
  * Health status when down: Unhealthy

### Optional

* Elasticsearch: Used for logging
  * Health status when down: Degraded
