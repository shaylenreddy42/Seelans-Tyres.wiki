# Identity Service

## Purpose

Acts as an identity provider for the solution as well as a customer API

This subsystem consists of four db contexts that are migrated to one database:
* ConfigurationDbContext: Stores IdentityServer4's configuration data
* PersistedGrantDbContext: Stores IdentityServer4's operational data
* CustomerDbContext: A slightly custom AspNetCore Identity data store
* UnpublishedUpdateDbContext: Stores unpublished updates for retry

It raises two events in the architecture:
* Delete Account
* Update Account

## Mindmap of Dependencies

```mermaid

mindmap
    (Identity Service)
        [Mandatory]
            SeelansTyresIdentityDb | Unhealthy
        [Optional]
            Elasticsearch | Degraded
        [Environment Specific]
            [Development]
                RabbitMQ | Degraded
            [Other]
                2 Azure Service Bus Topics | Degraded

```

## Description of Dependencies

### Mandatory

* SeelansTyresIdentityDb: Stores IdentityServer4's configuration and operational data, as well as the customer database, and unpublished updates
  * Health status when down: Unhealthy

### Optional

* Elasticsearch: Used for logging
  * Health status when down: Degraded

### Environment-Specific

#### Development

* RabbitMQ: Message bus used in development
  * Health status when down: Degraded

#### Other

* 2 Azure Service Bus Topics: Message bus used in any other environment
  * Health status when down: Degraded
