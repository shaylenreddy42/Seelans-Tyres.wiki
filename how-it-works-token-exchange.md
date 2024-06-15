# Token Exchange

The token exchange grant type `urn:ietf:params:oauth:grant-type:token-exchange`, is an extension to IdentityServer4 as it isn't supported by default

This means that your own implementation has to be provided for it

As mentioned when I initially added token exchange to the solution, Kevin Dockx' implementation is used

This line adds the custom grant validator to IdentityServer4

```csharp
builder.Services.AddIdentityServer()
    .AddExtensionGrantValidator<TokenExchangeExtensionGrantValidator>()
```

The full implementation for it can be viewed [here](https://github.com/ShaylenReddy42/Seelans-Tyres/blob/master/src/Services/IdentityServiceSolution/SeelansTyres.Services.IdentityService/Services/TokenExchangeExtensionGrantValidator.cs)

A few validations have to pass in order to meet the specification for a token exchange, and is handled via a 2D array containing a `bool` indicating the validation failure condition and a `string` for the validation error message

```csharp
public string GrantType => "urn:ietf:params:oauth:grant-type:token-exchange";
private static string AccessTokenType => "urn:ietf:params:oauth:token-type:access_token";

object[,] validationArray =
{
    { requestedGrant != GrantType,                 "Invalid grant"                        },
    { string.IsNullOrWhiteSpace(subjectToken),     "Subject token missing"                },
    { string.IsNullOrWhiteSpace(subjectTokenType), "Subject token type missing"           },
    { subjectTokenType != AccessTokenType,         "Subject token type invalid"           },
    { tokenValidationResult.IsError,               "Subject token invalid"                },
    { subjectClaim is null,                        "Subject token must contain sub value" }
};
```

Once the validation is completed, a new access token is created and issued to the client

## IdentityServer4 Config for the WebBff Client

The client is only allowed to use the token exchange grant type / flow

```csharp
public static List<Client> Clients => new()
{
    new Client
    {
        ClientId = Configuration!["Clients:SeelansTyresWebBffClient:ClientId"],
        ClientName = "Seelan's Tyres Mvc Bff to Downstream",
        ClientSecrets = { new Secret(Configuration!["Clients:SeelansTyresWebBffClient:ClientSecret"].Sha256()) },
        AllowedGrantTypes = { "urn:ietf:params:oauth:grant-type:token-exchange" },
        AllowedScopes =
        {
            "openid", "profile", "role",
            "AddressService.fullaccess",
            "CustomerService.fullaccess",
            "OrderService.fullaccess",
            "TyresService.fullaccess"
        }
    }
};
```

## The Token Exchange Logic

The token exchange service is configured as a strongly-typed http client with a base address pointing to the identity service

```csharp
builder.Services.AddHttpClient<ITokenExchangeService, TokenExchangeService>(client =>
{
    client.BaseAddress = new Uri(builder.Configuration["IdentityServer"]!);
    client.DefaultRequestHeaders.Accept.Add(new(Application.Json));
})
    .AddCommonResiliencyPolicies<TokenExchangeService>(builder.Services);
```

The full implementation is [here](https://github.com/ShaylenReddy42/Seelans-Tyres/blob/master/src/Gateways/WebBffSolution/SeelansTyres.Gateways.WebBff/Services/TokenExchangeService.cs)

After extracting the incoming access token and getting the discovery document from IdentityServer4, the token exchange request is formed and sent

```csharp
var tokenResponse = await client.RequestTokenExchangeTokenAsync(new TokenExchangeTokenRequest
{
    Address = discoveryDocument.TokenEndpoint,
    SubjectTokenType = "urn:ietf:params:oauth:token-type:access_token",
    SubjectToken = incomingAccessToken,
    Scope = $"openid profile role {additionalScopes}",
    ClientId = configuration["ClientCredentials:ClientId"],
    ClientSecret = configuration["ClientCredentials:ClientSecret"]
});
```

The resulting access token is extracted from the token response and wrapped in an AuthenticationHeaderValue

```csharp
return new AuthenticationHeaderValue("Bearer", tokenResponse.AccessToken);
```

## The Use of Delegating Handlers

Now, what I've discussed thus far is great, however, there's one piece of the solution that's missing, and that is how exactly the token exchange service is even invoked

Now delegating handlers come into play

In a previous wiki page about [how Ocelot works](./how-it-works-ocelot), I skipped over the `DelegatingHandlers` app setting

Let's bring it back for context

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
                "AuthenticationProviderKey": "SeelansTyresWebBffAuthenticationScheme"
            },
            "DelegatingHandlers": [
                "AddressServiceDelegatingHandler"
            ]
        }
    ]
}
```

The responsibility of a delegating handler is to intercept an outgoing request before it's sent in order to add extra logic prior

In this example, the `AddressServiceDelegatingHandler` is used and it's full implementation is [here](https://github.com/ShaylenReddy42/Seelans-Tyres/blob/master/src/Gateways/WebBffSolution/SeelansTyres.Gateways.WebBff/DelegatingHandlers/AddressServiceDelegatingHandler.cs) and has just a few lines of code to indicate which additional api scopes to request in the token exchange and basically, to just invoke the token exchange service

```csharp
var additionalScopes = "AddressService.fullaccess";
        
request.Headers.Authorization = await tokenExchangeService.PerformTokenExchangeAsync(request, additionalScopes);
        
return await base.SendAsync(request, cancellationToken);
```

Each delegating handler is registered as a scoped service, meaning it exists for the lifetime of a request

```csharp
builder.Services.AddScoped<AddressServiceDelegatingHandler>();
```

It's also added to Ocelot as a delegating handler to provide that link between its configuration in app settings and the delegating handler implementation

```csharp
builder.Services.AddOcelot()
    .AddDelegatingHandler<AddressServiceDelegatingHandler>();
```

## Example

This is the same example used to explain Ocelot

Scenario: GET all addresses for customer 00000000-0000-0000-0000-000000000000

### Request

Upstream: GET `http://localhost:5050/addressservice/api/customers/00000000-0000-0000-0000-000000000000/addresses`

Downstream: [Forwarded] GET `http://localhost:5011/api/customers/00000000-0000-0000-0000-000000000000/addresses`

### Sequence Diagram

```mermaid

sequenceDiagram
    participant mvc as Mvc Frontend
    participant webbff as Web Backend-For-Frontend
    participant identityservice as Identity Service
    participant addressservice as Address Service
    mvc ->> webbff: Makes GET request
    webbff ->> webbff: Extracts incoming access token
    webbff ->> identityservice: Makes token exchange request
    identityservice ->> identityservice: Validates the request
    identityservice -->> webbff: Issues new access token with 'AddressService' as audience
    webbff ->> addressservice: Forwards GET request downstream
    addressservice -->> webbff: 200 OK
    webbff -->> mvc: 200 OK

```

This diagram skips over JWT authentication due to it not contributing to how the token exchange flow works

NOTE: A token sample for the exchanged token is provided along with how jwt authentication works [here](./how-it-works-jwt-authentication)
