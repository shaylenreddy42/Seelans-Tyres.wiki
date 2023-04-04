# Address Service

## Purpose

Provides functionality to work with customer's addresses

## Mindmap of Dependencies

```mermaid

mindmap
    (Address Service)
        [Mandatory]
            SeelansTyresAddressDb | Unhealthy
        [Optional]
            Elasticsearch | Degraded

```

## Description of Dependencies

### Mandatory

* SeelansTyresAddressDb: Used to store a customer's addresses
  * Health status when down: Unhealthy

### Optional

* Elasticsearch: Used for logging
  * Health status when down: Degraded
