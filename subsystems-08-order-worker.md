# Order Worker

## Purpose

To listen to events that occur in the architecture and update the database that stores customer's orders

Events:
* Delete Account
* Update Account
* Update Tyre

## Mindmap of Dependencies

```mermaid

mindmap
    (Order Worker)
        [Mandatory]
            SeelansTyresOrderDb | Unhealthy
            Identity Service | Unhealthy
        [Optional]
            Elasticsearch | Degraded
        [Environment Specific]
            [Development]
                RabbitMQ | Degraded
            [Other]
                3 Azure Service Bus Topic Subscriptions | Degraded

```

## Description of Dependencies

### Mandatory

* SeelansTyresOrderDb: Used to update a customer's orders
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

* 3 Azure Service Bus Topic Subscriptions: Message bus used in any other environment
  * Health status when down: Degraded
