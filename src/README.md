# Source Code

Application source code will be added here only after the relevant specifications and implementation plan are reviewed.

The initial implementation is expected to contain independently runnable .NET services. Exact service names and project layout will be finalized in the architecture and service specifications.


The planned source layout will include:
- Independently deployable core banking services.
- ApiGateway for YARP routing.
- AIAssistantService, a .NET 10 API that integrates OpenAI and acts as an MCP client.
- SmartBankMCPServer, a .NET 10 ASP.NET Core service using the official MCP C# SDK. It exposes a narrow, authenticated, read-only tool surface over existing domain APIs and does not access service databases directly.
- BuildingBlocks for carefully selected cross-cutting technical components; domain logic remains inside its owning service.

The MCP server is an AI integration adapter, not an additional banking system of record. The exact project boundaries and dependencies will be finalized in the approved implementation plan before code is created.
