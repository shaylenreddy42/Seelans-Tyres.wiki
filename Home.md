# Welcome to the Seelan's Tyres wiki!

Here I go through the system and how it's built, broken down into the following sections in the sidebar:
* Each subsystem and its dependencies
* Covering the most important parts of the system and how it works
* A brief discussion on how I handled breaking down the database
* My Azure DevOps setup
* A few topics that I thought would be important to discuss

This wiki also utilizes [Mermaid Diagrams](https://mermaid.js.org/intro/) where necessary to provide a visual aid alongside certain topics for clarity

## Project List

| Name | TFM | Allocated Port |
| :--: | :-: | :------------: |
| SeelansTyres.Frontends.HealthChecksUI           | net8.0 | 5000 |
| SeelansTyres.Frontends.Mvc                      | net8.0 | 5001 |
| SeelansTyres.FunctionApps.SystemDegradedToggler | net8.0 | 7071 |
| SeelansTyres.Gateways.MvcBff                    | net8.0 | 5050 |
| SeelansTyres.Libraries.Shared                   | net6.0 | N/A  |
| ShaylenReddy42.UnpublishedUpdatesManagement     | net6.0 | N/A  |
| SeelansTyres.Data.AddressData                   | net8.0 | N/A  |
| SeelansTyres.Models.AddressModels               | net8.0 | N/A  |
| SeelansTyres.Services.AddressService            | net8.0 | 5011 |
| SeelansTyres.Workers.AddressWorker              | net8.0 | 5021 |
| SeelansTyres.Models.IdentityModels              | net6.0 | N/A  |
| SeelansTyres.Services.IdentityService           | net6.0 | 5005 |
| SeelansTyres.Data.OrderData                     | net8.0 | N/A  |
| SeelansTyres.Models.OrderModels                 | net8.0 | N/A  |
| SeelansTyres.Services.OrderService              | net8.0 | 5012 |
| SeelansTyres.Workers.OrderWorker                | net8.0 | 5022 |
| SeelansTyres.Models.TyresModels                 | net8.0 | N/A  |
| SeelansTyres.Services.TyresService              | net8.0 | 5013 |
