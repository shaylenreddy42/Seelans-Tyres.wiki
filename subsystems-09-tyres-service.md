# Tyres Service

Provides functionality to work with the tyre catalog

This subsystem consists of two db contexts that are migrated to one database:
* TyresDbContext: Stores the tyre catalog
* UnpublishedUpdateDbContext: Stores unpublished updates for retry

It raises one event in the architecture:
* Update Tyre

## Mindmap of Dependencies

```mermaid

mindmap
    (Tyres Service)
        [Mandatory]
            SeelansTyresTyresDb | Unhealthy
        [Optional]
            Elasticsearch | Degraded
        [Environment Specific]
            [Development]
                RabbitMQ | Degraded
            [Other]
                1 Azure Service Bus Topic | Degraded

```

## Description of Dependencies

### Mandatory

* SeelansTyresTyresDb: Used to store the tyre catalog
  * Health status when down: Unhealthy

### Optional

* Elasticsearch: Used for logging
  * Health status when down: Degraded

### Environment-Specific

#### Development

* RabbitMQ: Message bus used in development
  * Health status when down: Degraded

#### Other

* 1 Azure Service Bus Topic: Message bus used in any other environment
  * Health status when down: Degraded
