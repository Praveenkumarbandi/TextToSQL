# HIMS Text-to-SQL

Natural language to SQL application for SQL Server with Angular frontend and .NET backend.

### 📚 RRAMS Intelligence Suite
- **[RRAMS Platform Capability Report](docs/RRAMS_PLATFORM_GUIDE.md)**: Detailed overview of Forecasting, Mapping, and Health Scoring.
- **[High-Level Design (HLD)](docs/HLD.md)**: System architecture and the 3-Phase Intelligence lifecycle.
- **[Low-Level Design (LLD)](docs/LLD.md)**: Technical service definitions and forensic scoring logic.
- **[Architecture V2 RRAMS](docs/ARCHITECTURE_V2_RRAMS.md)**: Consolidated technical blueprint for the V2 release.
- [Architecture Hub](docs/architecture.md): Master technical references and diagrams.

### Backend (`services/src`)

- .NET 9 (`net9.0`)
- ASP.NET Core Web API
- Clean Architecture style layering:
  - `Hims.TextToSql.Api`
  - `Hims.TextToSql.Application`
  - `Hims.TextToSql.Infrastructure`
  - `Hims.TextToSql.Domain`
- FluentValidation
- Serilog
- Dapper + `Microsoft.Data.SqlClient`
- Redis cache integration (optional)
- Ollama local LLM integration

### Frontend (`ui`)

- Angular 21
- Standalone components + OnPush change detection
- RxJS reactive request flow
- `chart.js` + `ng2-charts` for visualization

## Architecture Summary

High-level execution flow:

1. User submits natural language query from Angular UI.
2. API endpoint `POST /api/query/execute` receives request.
3. Application handler orchestrates:
   - input validation
   - cache lookup
   - schema context generation
   - SQL generation via Ollama
   - SQL safety validation/normalization
   - SQL execution against SQL Server
   - response shaping for table/chart rendering
4. UI renders metadata, SQL (current behavior), table, or chart.

Detailed architecture and diagrams:

- `docs/architecture.md`
- `docs/architecture-compliance-checklist.md`
- `docs/cleanup-checklist.md`
- `docs/mcp-adoption-plan.md`
- `docs/training-and-table-selection-runbook.md`

## Repository Structure

```text
TextToSQL/
├── services/
│   └── src/
│       ├── Hims.TextToSql.Api/
│       ├── Hims.TextToSql.Application/
│       ├── Hims.TextToSql.Domain/
│       └── Hims.TextToSql.Infrastructure/
├── mcp/
│   └── hims-text-to-sql/   (stdio MCP server → calls API)
├── ui/
│   ├── src/
│   └── scripts/
├── docs/
├── scripts/
└── HimsTextToSql.slnx
```

## Prerequisites

- .NET SDK 9
- Node.js + npm
- SQL Server instance reachable by API
- Ollama running locally (`http://localhost:11434`)
- Optional: Redis (`localhost:6379`)

## Run the Application

### 1) Start backend API

```powershell
dotnet restore .\HimsTextToSql.slnx
dotnet run --project .\services\src\Hims.TextToSql.Api\Hims.TextToSql.Api.csproj --urls http://localhost:5080
```

### 2) Start frontend UI

```powershell
cd .\ui
npm install
npm start
```

Frontend default URL: `http://localhost:4200`  
Backend default URL: `http://localhost:5080`

## Build Commands

### Backend

```powershell
dotnet restore .\HimsTextToSql.slnx
dotnet build .\HimsTextToSql.slnx -c Release --no-restore
```

### Frontend

```powershell
cd .\ui
npm run build
```

## Configuration

Primary configuration files:

- `services/src/Hims.TextToSql.Api/appsettings.json`
- `services/src/Hims.TextToSql.Api/appsettings.Development.json`
- `ui/src/environments/environment.ts`
- `ui/src/environments/environment.development.ts`

Key backend settings:

- `SqlServer:ConnectionString`
- `SqlServer:CommandTimeoutSeconds`
- `SqlServer:MaxRows`
- `Ollama:BaseUrl`
- `Ollama:Model`
- `Ollama:Examples` (optional NL->SQL examples for few-shot prompting)
- `Ollama:ExamplesFile` (external query library JSON loaded at startup)
- `Ollama:MaxExamplesInPrompt`
- `QueryLearning:Enabled`
- `QueryLearning:OutputFile` (JSONL log of successful query executions)
- `TableCatalog:CatalogFile` (business keyword to table grounding file)
- `Redis:Enabled`
- `McpTools:ExposeGeneratedSqlByDefault`
- `Schema:EnableRuntimeDiscovery`
- `Cors:AllowedOrigins`

## API Example

Primary endpoint:

- `POST /api/query/execute`

MCP-style tool endpoints:

- `POST /api/mcp/text-to-sql/run`
- `POST /api/mcp/text-to-sql/schema` (schema context for LLM / MCP `get_schema`)
- `POST /api/mcp/text-to-sql/generate`
- `POST /api/mcp/text-to-sql/validate`
- `POST /api/mcp/text-to-sql/execute`
- `POST /api/mcp/text-to-sql/grounding` (debug table selection)

Real MCP (stdio) server (for Cursor and other MCP clients): `mcp/hims-text-to-sql/` — see `mcp/hims-text-to-sql/README.md`.

Request:

```json
{
  "query": "Show all bridges with condition less than 3"
}
```

Response shape:

```json
{
  "sql": "SELECT TOP 100 BridgeId, BridgeCode, BridgeName, ConditionScore FROM dbo.Bridges WHERE ConditionScore < 3",
  "columns": ["BridgeId", "BridgeCode", "BridgeName", "ConditionScore"],
  "data": [],
  "isChart": false,
  "chartType": null,
  "visualization": {
    "visualizationType": "Table",
    "categoryColumn": null,
    "valueColumn": null,
    "dataPoints": []
  },
  "rowCount": 0,
  "durationMs": 0,
  "cached": false
}
```

## Current Limitations

- The query endpoint currently assumes trusted network usage and does not yet enforce full authn/authz.
- SQL guardrails are primarily normalization and rule-based checks; not parser/AST-policy enforced.
- Runtime schema discovery can expose broad metadata scope if not constrained by configuration.
- Automated test coverage is still limited and should be expanded for critical paths.
- New query domains require either curated schema updates or relevant few-shot examples.
- Placeholder templates like `@District`, `@Road_id`, and `@Section_id` must have values in user input; otherwise the API returns a validation message.
- Default external query library location: `services/src/Hims.TextToSql.Api/query-library.json`.

## Roadmap Priorities

1. Add authentication and authorization for `POST /api/query/execute`.
2. Introduce strict data-access allow-list controls for schema discovery and query targets.
3. Add parser-backed SQL validation/policy checks.
4. Expand backend and frontend automated tests and enforce CI quality gates.
5. Add production-safe response controls (for example, optional suppression of generated SQL text).

## Generated Outputs and Cleanup

Generated folders/files are not source-of-truth:

- `artifacts/`, `**/bin/`, `**/obj/`, `ui/dist/`, `ui/.angular/`, `*.log`, `*.binlog`

Cleanup command:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\clean-generated.ps1
```

Optional (also remove `ui/node_modules`):

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\clean-generated.ps1 -IncludeNodeModules
```

Run grounding regression checks:

```powershell
powershell -ExecutionPolicy Bypass -File .\scripts\run-grounding-regression.ps1
```

## Troubleshooting

- **API fails to connect to database**
  - Verify `SqlServer:ConnectionString` in `services/src/Hims.TextToSql.Api/appsettings.json`.
- **SQL generation fails**
  - Ensure Ollama is running and `Ollama:BaseUrl` is reachable.
  - Confirm selected `Ollama:Model` is installed locally.
- **UI cannot call API**
  - Verify API is running on `http://localhost:5080`.
  - Verify CORS origins include UI host in `Cors:AllowedOrigins`.
