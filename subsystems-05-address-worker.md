# Address Worker

## Purpose

To listen to events that occur in the architecture and update the database that stores customer's addresses

Events:
* Delete Account

## Mindmap of Dependencies

```mermaid

mindmap
    (Address Worker)
        [Mandatory]
            SeelansTyresAddressDb | Unhealthy
            Identity Service | Unhealthy
        [Optional]
            Elasticsearch | Degraded
        [Environment Specific]
            [Development]
                RabbitMQ | Degraded
            [Other]
                1 Azure Service Bus Topic Subscription | Degraded

```

## Description of Dependencies

### Mandatory

* SeelansTyresAddressDb: Used to update a customer's addresses
  * Health status when down: Unhealthy
* Identity Service: Used to valid the access token from messages
  * Health status when down: Unhealthy

### Optional

* Elasticsearch: Used for logging
  * Health status when down: Degraded

### Environment-Specific

#### Development

* RabbitMQ: Message bus used in development
  * Health status when down: Degraded

#### Other

* 1 Azure Service Bus Topic Subscription: Message bus used in any other environment
  * Health status when down: Degraded
