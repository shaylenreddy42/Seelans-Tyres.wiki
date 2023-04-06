# Ocelot

Ocelot ??

The MvcBff 😂

Ocelot is the API gateway behind it

[Ocelot's documentation](https://ocelot.readthedocs.io/en/latest/index.html) is [of course] on point, but I'll provide some code snippets showing how it's configured in app settings

Usually, using Ocelot as an API gateway is quite difficult, however, ConfigurationSubstitutor makes that a breeze

There's two json objects that belong solely to Ocelot, everything else is there to make configuration of the routes easier

```json
{
    "GlobalConfiguration": {
        "BaseUrl": "..."
    },
    "Routes": [
        {
            "DownstreamPathTemplate": "/api/endpoint",
            "DownstreamScheme": "http",
            "DownstreamHostAndPorts": [
                    {
                        "Host": "localhost",
                        "Port": 80,
                    }
                ],
            "UpstreamPathTemplate": "/endpoint",
            "UpstreamHttpMethod": [ "Put", "Delete" ]
        }
    ]
}
```

Here's the services object in my app settings

```json
{
    "Services": {
        "AddressService": {
            "Scheme": "$(envAddressServiceScheme ?? http)",
            "Host": "$(envAddressServiceHost ?? localhost)",
            "Port": "$(envAddressServicePort ?? 5011)"
        },
        "CustomerService": {
            "Scheme": "$(envCustomerServiceScheme ?? http)",
            "Host": "$(envCustomerServiceHost ?? localhost)",
            "Port": "$(envCustomerServicePort ?? 5005)"
        },
        "OrderService": {
            "Scheme": "$(envOrderServiceScheme ?? http)",
            "Host": "$(envOrderServiceHost ?? localhost)",
            "Port": "$(envOrderServicePort ?? 5012)"
        },
        "TyresService": {
            "Scheme": "$(envTyresServiceScheme ?? http)",
            "Host": "$(envTyresServiceHost ?? localhost)",
            "Port": "$(envTyresServicePort ?? 5013)"
        }
    }
}
```

It's done this way in order to match how Ocelot would like to use it

Having the services configured like `http://localhost:5011` would mean that I probably would've given up on this solution a long time ago 😂 because this invites a world full of pain

Here's a sample route that's been configured [after substitution]

```json
{
    "Routes": [
        {
            "DownstreamPathTemplate": "/api/customers/{customerId}/addresses",
            "DownstreamScheme": "http",
            "DownstreamHostAndPorts": [
                {
                    "Host": "localhost",
                    "Port": "5011"
                }
            ],
            "UpstreamPathTemplate": "/addressservice/api/customers/{customerId}/addresses",
            "UpstreamHttpMethod": [ "Get", "Post" ],
            "AuthenticationOptions": {
                "AuthenticationProviderKey": "SeelansTyresMvcBffAuthenticationScheme"
            },
            "DelegatingHandlers": [
                "AddressServiceDelegatingHandler"
            ]
        }
    ]
}
```

`DelegatingHandlers` is explained along with how token exchange works [here](./how-it-works-token-exchange)

Don't worry too much about the `AuthenticationOptions`, it'll be discussed in a later wiki page dedicated to JWT authentication

## Example 

Scenario: GET all addresses for customer 00000000-0000-0000-0000-000000000000

### Request

Upstream: GET `http://localhost:5050/addressservice/api/customers/00000000-0000-0000-0000-000000000000/addresses`

Downstream: [Forwarded] GET `http://localhost:5011/api/customers/00000000-0000-0000-0000-000000000000/addresses`

### Sequence Diagram

```mermaid

sequenceDiagram
    participant mvc as Mvc Frontend
    participant mvcbff as Mvc Backend-For-Frontend
    participant addressservice as Address Service
    mvc ->> mvcbff: Makes GET request
    mvcbff ->> addressservice: Forwards downstream
    addressservice -->> mvcbff: 200 OK
    mvcbff -->> mvc: 200 OK

```
