RetireSimple was designed with extensibility and flexibility in mind, allowing developers to alter to the functionality as they see fit. This provides many options on how RetireSimple can be used and what can be updated to meet your needs as a user/developer.

# Integrating RetireSimple

These are the primary ways that we support integrating RetireSimple into your own solution. For more information about what API methods we provide, see the [API Documentation section](API-Docs-Home) for more information.

## Option 1: As a Library

RetireSimple's Engine is written and deployed as a .NET Class Library, meaning that anywhere you use .NET (or can use via Language Interop or other functionality) you can use the `RetireSimple.Engine` NuGet Package. There is a defined "API Layer" that performs most of the common operations on the various datatypes used by the engine, and also manages the storage of such information via Entity Framework.

### Entity Framework Configuration + Caveats

RetireSimple uses [Entity Framework Migrations](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/?) to create and manage the database schema used to store investment data. For simplicity, the migrations are currently configured for a SQLite database using the EF SQLite provider. While you can easily switch the EF Provider used in the `EngineDBContext` class, you may need to update the migrations for the new database target. Support for multiple provider migrations may be implemented in the future, but for now the [EF Migrations Guide](https://learn.microsoft.com/en-us/ef/core/managing-schemas/migrations/providers) will help with altering migrations for your needs.

The use of SQLite as a provider also introduce the following caveats that you should be cognizant of:

- Since SQLite uses files instead of a network socket to connect and perform DB operations, this means that applications that require operating in a sandbox (such as macOS) will require additional permissions/exclusions to properly operate. This is a contributing factor for [Issue #165] and macOS support in general.
- The use of SQLite also means that all Engine API calls perform **synchronous** database access given the underlying SQLite API used by the Entity Framework Provider (`Microsoft.Data.Sqlite`) does not support asynchronous I/O operations. Here is the section in the [Microsoft Documentation](https://learn.microsoft.com/en-us/dotnet/standard/data/sqlite/async) noting this.

## Option 2: As a Web API

Because we prototyped RetireSimple as a web application, we created a backend project to wrap around the engine's functionality, thus allowing it to be invoked through HTTP/REST requests. Currently, the `RetireSimple.Backend` project serves as a backbone for using RetireSimple as an API, but it should be noted that it is practically just a wrapper around the APIs provided by `RetireSimple.Engine`.

If you choose to use `RetireSimple.Backend` or it's code as a reference, there is some important information you should be aware of:

- A significant amount of the ASP.NET configuration is unconventional as it is intended for a local machine deployment, and ***SHOULD NOT BE EXPECTED TO COMMUNICATE WITH THE INTERNET***. We detail this and the respective rationale in the [Threat Model](Threat-Model), but here are some things you should be aware of:
  - Because of the local-only deployment scheme and the cost for a proper SSL Certificate, we ***Disable HTTPS*** by default. This is better practice than using a self-signed certificate or using HTTPS without a certificate, and we don't see a need to secure requests that are staying local to a machine.
  - The current backend/frontend configuration assumes that (in production) the Backend hosts the Frontend Files via static files. If you plan on using a separate host for the Frontend, you will likely need to configure CORS. [See the ASP.NET documentation for more details](https://learn.microsoft.com/en-us/aspnet/core/security/cors?view=aspnetcore-7.0)
- The Web API uses the Entity Framework configuration specified at the Engine level, thus the [EF configuration and caveats](#entity-framework-configuration--caveats) detailed under Option 1 are still relevant.

# Extending RetireSimple

One of the core focuses of RetireSimple was its ability to be flexible while having a fairly solid core to work under. We use the notion of "modules" and detail how you can implement your own in the following Wiki Pages:

- [Investment Types](Investment-Modules)
- [Investment Analysis](Analysis-Modules)
- [Investment Vehicle Types](Investment-Vehicle-Module)

If you want to extend RetireSimple and continue to use the provided frontend, this is also worth a read:

- [Frontend Extensions](Frontend-Extension-Documentation)
