# Messaging

Initially, when the system was one giant monolith, databases had referential integrity

However, breaking down the system into microservices, and the databases too invites the challenge of keeping data in sync across microservices and their databases

There exists, however, a microservices anti-pattern of having the application split up, but the database is still one

As to why it's an anti-pattern, is because microservices need to be completely autonomous, have its own team maintaining each one, and having changes to its database be non-breaking to the other parts of the system

So, what's one solution for data-consistency across microservices ??

It's `Messaging`

When data is updated in one database, somehow those changes need to be sent over in an efficient way to dependent services

One thing to point out though, is that other microservices that rely on one's data should NOT be something that's known to a particular microservice

Said microservice should just send out the event containing the update, and it's the responsibility of dependant microservices to pick up that update and apply it to its database

## Events

There's three events in the system:
* `Delete Account`: When a user decides to delete their account, all data linked to that user across all microservices must also be deleted
* `Update Account`: When a user updates their phone number, for example, this change needs to be sent over
* `Update Tyre`: When a tyre has an update, this too is sent across

It's also worth noting the events that don't exist in the system and the reason for all of them is due to data integrity

Those are:
* `Delete Address`: Orders that used a certain address should remain intact
* `Delete Tyre`: Tyres that are deleted should NOT just magically be removed from order items that had them

This solution uses two `Message Brokers` so events will be shown with both even though they are identical

### Delete Account

#### RabbitMQ

```mermaid

flowchart LR
    identityservice[Identity Service]
    deleteaccountexchange[exchange.seelanstyres.deleteaccount]
    deleteaccountaddressqueue[seelanstyres.deleteaccount.addressservice.queue]
    deleteaccountorderqueue[seelanstyres.deleteaccount.orderservice.queue]
    addressworker[Address Worker]
    orderworker[Order Worker]
    identityservice --> deleteaccountexchange
    deleteaccountexchange --> deleteaccountaddressqueue
    deleteaccountexchange --> deleteaccountorderqueue
    deleteaccountaddressqueue --> addressworker
    deleteaccountorderqueue --> orderworker

```

#### Azure Service Bus

```mermaid

flowchart LR
    identityservice[Identity Service]
    deleteaccounttopic[sbt-seelanstyres-deleteaccount]
    deleteaccountaddresssub[seelanstyres-deleteaccount-addressservice]
    deleteaccountordersub[seelanstyres-deleteaccount-orderservice]
    addressworker[Address Worker]
    orderworker[Order Worker]
    identityservice --> deleteaccounttopic
    deleteaccounttopic --> deleteaccountaddresssub
    deleteaccounttopic --> deleteaccountordersub
    deleteaccountaddresssub --> addressworker
    deleteaccountordersub --> orderworker

```

### Update Account

#### RabbitMQ

```mermaid

flowchart LR
    identityservice[Identity Service]
    updateaccountexchange[exchange.seelanstyres.updateaccount]
    updateaccountorderqueue[seelanstyres.updateaccount.orderservice.queue]
    orderworker[Order Worker]
    identityservice --> updateaccountexchange
    updateaccountexchange --> updateaccountorderqueue
    updateaccountorderqueue --> orderworker

```

#### Azure Service Bus

```mermaid

flowchart LR
    identityservice[Identity Service]
    updateaccounttopic[sbt-seelanstyres-updateaccount]
    updateaccountordersub[seelanstyres-updateaccount-orderservice]
    orderworker[Order Worker]
    identityservice --> updateaccounttopic
    updateaccounttopic --> updateaccountordersub
    updateaccountordersub --> orderworker

```

### Update Tyre

#### RabbitMQ

```mermaid

flowchart LR
    tyresservice[Tyres Service]
    updatetyreexchange[exchange.seelanstyres.updatetyre]
    updatetyreorderqueue[seelanstyres.updatetyre.orderservice.queue]
    orderworker[Order Worker]
    tyresservice --> updatetyreexchange
    updatetyreexchange --> updatetyreorderqueue
    updatetyreorderqueue --> orderworker

```

#### Azure Service Bus

```mermaid

flowchart LR
    tyresservice[Tyres Service]
    updatetyretopic[sbt-seelanstyres-updatetyre]
    updatetyreordersub[seelanstyres-updatetyre-orderservice]
    orderworker[Order Worker]
    tyresservice --> updatetyretopic
    updatetyretopic --> updatetyreordersub
    updatetyreordersub --> orderworker

```

## Exploring the Code

### For the Publisher

This is a little special and requires a dedicated wiki page on it, however, I'll provide the pieces that make it up without explaining how unpublished updates are handled

First, the services are added to the services collection

```csharp
if (builder.Environment.IsDevelopment() is true)
{
    builder.Services.AddUnpublishedUpdatesManagement<RabbitMQPublisher>(
        databaseConnectionString: connectionString);
}
else
{
    builder.Services.AddUnpublishedUpdatesManagement<AzureServiceBusPublisher>(
        databaseConnectionString: connectionString);
}
```

This adds the `IMessagePublisher` interface with the implementation passed down, either `RabbitMQPublisher` in development or `AzureServiceBusPublisher` in any other environment

```csharp
services.AddSingleton<IMessagePublisher, TMessagePublisherImplementation>();
```

This interface has just one method

```csharp
public interface IMessagePublisher
{
    Task PublishMessageAsync(BaseMessage message, string destination);
}
```

The `BaseMessage` sent over is constructed like this

```csharp
public class BaseMessage
{
    public string TraceId { get; set; } = string.Empty;
    public string SpanId { get; set; } = string.Empty;
    public string AccessToken { get; set; } = string.Empty;
    public DateTime CreationTime { get; set; } = DateTime.Now;
    public byte[] SerializedModel { get; set; } = Array.Empty<byte>();
    public Guid IdOfEntityToUpdate { get; set; }
}
```

The `TraceId` and `SpanId` is used to continue distributed tracing across the message bus, and it extracted from the current `Activity`

The `AccessToken` is passed on to validate the message on the other side and is extracted from the `HttpContext`

`SerializedModel` is the model containing the update stored as a UTF8 bytes representation of the json, this is done so no other messages are needed, it simply wraps the update

The other properties are self-explanatory

The `IMessagePublisher` isn't used directly, in order to publish messages, the `PublishUpdateChannel` needs to be injected into the client code [where the update is formed]

Here's a sample of its usage, same sample from the wiki page on [Channels](./how-it-works-channels)

```csharp
var baseMessage = new BaseMessage
{
    TraceId = Activity.Current!.TraceId.ToString(),
    SpanId = Activity.Current!.SpanId.ToString(),
    AccessToken = HttpContext.Request.Headers.Authorization[0]!.Replace("Bearer ", ""),
    SerializedModel = JsonSerializer.SerializeToUtf8Bytes(updateAccountModel),
    IdOfEntityToUpdate = id
};

var configurationKeyForDestination = environment.IsDevelopment() is true
                                   ? "RabbitMQ:Exchanges:UpdateAccount"
                                   : "AzureServiceBus:Topics:UpdateAccount";

await publishUpdateChannel.WriteToChannelAsync(baseMessage, configuration[configurationKeyForDestination]!);
```

#### The RabbitMQ Publisher Implementation

Since RabbitMQ's configuration is a little too verbose, some layers of abstraction had to be created

This provides an abstraction for configuring a RabbitMQ connection

```csharp
public static void ConfigureCommonRabbitMQConnection(RabbitMQSettingsModel settings, out IModel channel)
{
    var connectionFactory = new ConnectionFactory
    {
        UserName = settings.UserName,
        Password = settings.Password,
        HostName = settings.HostName,
        Port = settings.Port,

        AutomaticRecoveryEnabled = true,
        NetworkRecoveryInterval = TimeSpan.FromSeconds(10)
    };

    var connection = connectionFactory.CreateConnection();

    channel = connection.CreateModel();

    channel.ExchangeDeclare(
        exchange: settings.Exchange, 
        type: "fanout", 
        durable: true,
        autoDelete: false);

    if (settings.Queue is not null)
    {
        channel.QueueBind(
            queue: settings.Queue,
            exchange: settings.Exchange,
            routingKey: string.Empty);
    }
}
```

That was brought forward because it's used by the publisher

Here's RabbitMQ's `PublishMessageAsync()` implementation

```csharp
// Logs are omitted for brevity
public Task PublishMessageAsync(BaseMessage message, string destination)
{
    RabbitMQ.ConfigureCommonRabbitMQConnection(
        settings: new()
        {
            UserName = configuration["RabbitMQ:Credentials:UserName"]!,
            Password = configuration["RabbitMQ:Credentials:Password"]!,

            HostName = configuration["RabbitMQ:ConnectionProperties:HostName"]!,
            Port = configuration.GetValue<int>("RabbitMQ:ConnectionProperties:Port"),

            Exchange = destination
        },
        channel: out var channel);

    channel.BasicPublish(
        exchange: destination,
        routingKey: string.Empty,
        basicProperties: null,
        body: JsonSerializer.SerializeToUtf8Bytes(message));

    return Task.CompletedTask;
}
```

#### The Azure Service Bus Publisher Implementation

This is by far, WAYYY simpler than RabbitMQ and is just three lines, no abstraction needed

```csharp
// Logs are omitted for brevity
public async Task PublishMessageAsync(BaseMessage message, string destination)
{
    await using var serviceBusClient = new ServiceBusClient(configuration["AzureServiceBus:ConnectionString"]);

    var serviceBusSender = serviceBusClient.CreateSender(destination);

    await serviceBusSender.SendMessageAsync(new(JsonSerializer.SerializeToUtf8Bytes(message)));
}
```

### For the Consumer / Subscriber

Consumers are registered as `Hosted Services` meaning that they run in the background

```csharp
if (builder.Environment.IsDevelopment() is true)
{
    builder.Services.AddHostedService<UpdateAccountWorkerWithRabbitMQ>();
}
else
{
    builder.Services.AddHostedService<UpdateAccountWorkerWithAzureServiceBus>();
}
```

Each hosted service derives from the `BackgroundService` base class that implements the `IHostedService` interface

In doing so, an implementation for the abstract method `ExecuteAsync` must be provided, and is run when the application starts

#### The RabbitMQ Implementation

Since configuring a connection is not the only thing that's needed for RabbitMQ, but also an `EventingBasicConsumer`, a second level of abstraction is created

```csharp
public static IConfiguration ConfigureCommonRabbitMQConsumer(
        this IConfiguration configuration,
        string eventName,
        out IModel channel,
        out EventingBasicConsumer consumer)
{
    ConfigureCommonRabbitMQConnection(
        settings: new()
        {
            UserName = configuration["RabbitMQ:Credentials:UserName"]!,
            Password = configuration["RabbitMQ:Credentials:Password"]!,

            HostName = configuration["RabbitMQ:ConnectionProperties:HostName"]!,
            Port = configuration.GetValue<int>("RabbitMQ:ConnectionProperties:Port"),

            Exchange = configuration[$"RabbitMQ:Bindings:{eventName}:Exchange"]!,
            Queue = configuration[$"RabbitMQ:Bindings:{eventName}:Queue"]
        },
        channel: out channel);

    consumer = new(channel);

    return configuration;
}
```

This utilizes the first abstraction created for the publisher `ConfigureCommonRabbitMQConnection`, the only difference is that a queue is also added to the RabbitMQ settings to create the connection and in turn binds that queue to the exchange for the passed in `eventName`

Now, a consumer is created, but no event handlers are registered on the consumer

In the `BackgroundService`, a private `ConfigureConsumer` method is created

It's responsibility is to invoke the second level of abstraction to set the `channel` and `consumer` and configure the `Received` event

```csharp
consumer.Received += async (sender, args) =>
{
    // ...
}
```

On attempting to configure the `channel` and `consumer`, I intentionally allow errors to bubble up and be caught at the top

```csharp
try
{
    configuration.ConfigureCommonRabbitMQConsumer(
        eventName: "UpdateAccount",
        channel: out channel,
        consumer: out consumer);
}
catch (Exception)
{
    return;
}
```

Here's the final piece of the consumer implementation, invoking the `BasicConsume` on the `channel` as part of the `ExecuteAsync` method

```csharp
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    await Task.Yield();

    while (channel is null)
    {
        ConfigureConsumer();

        Thread.Sleep(5_000);
    }

    channel.BasicConsume(
        queue: configuration["RabbitMQ:Bindings:UpdateAccount:Queue"],
        autoAck: false,
        consumer: consumer);
}
```

#### The Azure Service Bus Implementation

Though this is much simpler than RabbitMQ, a level of abstraction is still created to configure a more generic processor that can be used for all events, it adds the common setup before creating an event handler to process the actual messages

```csharp
public static void ConfigureCommonAzureServiceBusProcessor(
        IConfiguration configuration,
        ILogger logger,
        string eventName,
        out ServiceBusProcessor serviceBusProcessor)
    {
        var serviceBusClient = new ServiceBusClient(configuration["AzureServiceBus:ConnectionString"]!);

        var serviceBusProcessorOptions = new ServiceBusProcessorOptions
        {
            AutoCompleteMessages = false,
            MaxConcurrentCalls = 2
        };

        serviceBusProcessor =
            serviceBusClient
                .CreateProcessor(
                    topicName: configuration[$"AzureServiceBus:Topics:{eventName}"]!,
                    subscriptionName: configuration[$"AzureServiceBus:Subscriptions:{eventName}"]!,
                    options: serviceBusProcessorOptions);

        serviceBusProcessor.ProcessErrorAsync += arg =>
        {
            logger.LogError(
                arg.Exception,
                "{announcement}: A error occured when trying to process the message",
                "FAILED");

            return Task.CompletedTask;
        };
    }
```

The `ExecuteAsync` method for the `BackgroundService` here is a little simpler

```csharp
protected override async Task ExecuteAsync(CancellationToken stoppingToken)
{
    ConfigureCommonAzureServiceBusProcessor(configuration, logger, "UpdateAccount", out ServiceBusProcessor serviceBusProcessor);

    serviceBusProcessor.ProcessMessageAsync += ServiceBusProcessor_ProcessMessageAsync;

    await serviceBusProcessor.StartProcessingAsync(stoppingToken);
}
```

## Event Processing Flowchart

In my explanation, I intentionally overlooked the part about what happens when a message is received for processing, and that's because it's the same for all

I'll use a simple flowchart to illustrate this

```mermaid

flowchart TD
    event[Event Received]
    message[Extract the Base Message]
    activity[Start a New Activity]
    tokenValidated[Validate the Access Token]
    valid{Token is Valid?}
    service[Invoke Update Service]
    complete[Mark as Complete]
    last[End]
    event --> message
    message --> activity
    activity --> tokenValidated
    tokenValidated --> valid
    valid --> |Yes| service
    service --> complete
    valid --> |No| complete
    complete --> last

```
