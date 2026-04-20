# RRAMS Intelligence Platform — Enterprise Architecture Audit
**Benchmark Standard:** Enterprise Text-to-SQL Platform (Market Standard)
**Audit Date:** April 2026
**Scope:** Backend (.NET 8), Frontend (Angular), AI Orchestration, Security, DevOps

---

## Executive Summary

The RRAMS Intelligence Platform has a **solid Clean Architecture foundation** with a well-structured layered design. However, it has **critical issues** that must be resolved before it can be considered production-grade. The most urgent issue is an **architectural design flaw** that is the root cause of the `[Pilot Roads]` hallucination problem you have been experiencing.

---

## 🔴 CRITICAL ISSUES (Must Fix — Root Cause of Hallucination)

### 1. Schema Discovery is Overriding Your Manifesto
**File:** `SchemaContextProvider.cs`, `appsettings.json`
**Problem:** `"EnableRuntimeDiscovery": true` tells the system to query `INFORMATION_SCHEMA.TABLES` from your **live database** and inject whatever it finds into the prompt. Your `HIMSERP` database contains a table called `[Pilot Roads]`. The system is discovering it at runtime and giving it to the AI as a valid table — which is why you keep seeing it, no matter how many times you blacklist it in the prompt. The prompt blacklist cannot win against a dynamic schema injection that happens after the prompt is built.

**Fix:** Disable runtime schema discovery or whitelist only specific tables.
```json
// appsettings.json
"Schema": {
  "EnableRuntimeDiscovery": false,
  "MaxDiscoveredTables": 5,
  "MaxColumnsPerTable": 20
}
```

### 2. OpenAI API Key Exposed in Source Code
**File:** `appsettings.json` Line 26
**Problem:** Your live OpenAI API key (`sk-proj-lD...`) is committed directly in the config file. This is a **critical security vulnerability**. If this file is pushed to GitHub, your key will be compromised immediately.
```json
// CURRENT (Dangerous)
"ApiKey": "sk-proj-lDuxihr..."

// REQUIRED (Secure)
"ApiKey": "" // Use Environment Variables / Azure Key Vault
```

### 3. SQL Server Credentials Exposed in Source Code
**File:** `appsettings.json` Line 40
**Problem:** Database credentials (`sa` / `Satra@123`) are hardcoded in plain text. This is a production security violation.

### 4. AIOrchestratorService is Monolithic (29KB)
**File:** `AIOrchestratorService.cs` (29,206 bytes, ~519 lines)
**Problem:** This single file contains Intent Detection, Blueprint Matching, Parameter Extraction, Hard-Wired gateways, SQL Validation, Result Evaluation, and Response Building. This violates the Single Responsibility Principle and makes it impossible to unit test, maintain, or extend cleanly.

---

## 🟠 REQUIRED UPGRADES (For Production Readiness)

### 5. Hard-Wired Gateway is Not Scalable
**File:** `AIOrchestratorService.cs` Lines 60–200
**Problem:** You currently have 15+ `if (userQuery.Contains(...))` checks hard-coded in C#. Every new query intent requires a developer to write code. This will not scale.

**Market-Standard Solution:** The hard-wired gateway should be **data-driven** using a JSON configuration file ("Blueprint Rules Engine") where keyword-to-SQL mappings are defined without touching source code.

```json
// Proposed: gateway-rules.json
{
  "rules": [
    {
      "id": "MDR-01",
      "keywords": ["MDR", "Major District Road"],
      "sql": "SELECT Road_id, Road_Name, Start_km, End_km, Total_Length_km FROM Roads WHERE Road_Class = 'MDR'"
    }
  ]
}
```

### 6. `domain-knowledge.json` Has No Schema Validation
**File:** `KnowledgeBaseService.cs`, `FileQueryLearningStore.cs`
**Problem:** The system saves "successful" queries to a flat JSON file with zero validation. Hallucinated SQL (like `[Pilot Roads]`) was being saved and recycled — this is what caused the "memory pollution" problem. There is no schema validation or blacklist filter on what gets saved.

**Fix:** Add a validation guard before saving. Check that the SQL contains only approved table names.

### 7. No API Versioning
**File:** `Controllers/`
**Problem:** Your API endpoints have no version prefix (e.g., `/api/v1/query`). This means any future breaking change will break all clients immediately.

**Fix:** Add `[ApiVersion("1.0")]` and route prefix `/api/v1/`.

### 8. No Rate Limiting
**File:** `Program.cs`
**Problem:** Your API has no rate limiting. A single bad request loop could send thousands of calls to OpenAI, costing you money and causing service outage.

**Fix:** Add `builder.Services.AddRateLimiter()` in `Program.cs`.

### 9. Test Coverage is Near Zero
**File:** `Hims.TextToSql.Tests.Unit/`
**Problem:** You have 2 test files. One is an empty `UnitTest1.cs`. The only real test is `QueryValidatorServiceTests.cs`. The **OrchestratorService**, **PromptService**, **BlueprintMatcher**, and **LlmProviderService** have zero test coverage. This means every code change is a "trust exercise."

**Fix:** Minimum required test coverage for production: 70%.

### 10. Session Memory Leaks (In-Memory Storage)
**File:** `SessionMemoryService.cs`
**Problem:** Session histories are stored in-memory. When the backend restarts, all session context is lost. Under multi-user load, this will cause memory growth.

**Fix:** Persist session history to the SQL Server `UserQueryHistory` table you already have, or activate Redis (which is already configured but disabled).

### 11. `GetAwaiter().GetResult()` Anti-Pattern
**File:** `PromptService.cs` Lines 21–23
**Problem:** Blocking async calls inside a synchronous method causes thread pool starvation under load. This is a known .NET performance anti-pattern.
```csharp
// BAD (Current)
var examples = knowledgeBase.GetRelevantExamplesAsync(...).GetAwaiter().GetResult();

// REQUIRED
// Make BuildSqlGenerationPrompt async
var examples = await knowledgeBase.GetRelevantExamplesAsync(...);
```

### 12. CORS is Too Permissive for Production
**File:** `appsettings.json`, `Program.cs`
**Problem:** `"AllowedHosts": "*"` allows requests from any host. In production, this should be restricted to your specific domain.

---

## 🟡 OPTIONAL UPGRADES (Nice to Have)

### 13. No Health Check Endpoint
**Market Standard:** All production APIs expose `/health` and `/health/ready` endpoints for load balancers and monitoring systems. Add `builder.Services.AddHealthChecks()`.

### 14. No Structured Correlation IDs
You have Serilog logging (good), but no **Correlation ID** middleware. This means you cannot trace a single user request across all log entries.

### 15. No Docker Support
No `Dockerfile` or `docker-compose.yml` exists. This limits deployment options.

### 16. Blueprint Library Has No Admin UI
Your `grounding-query-library.json` must be manually edited in VS Code. A simple admin panel (even a separate page) to add/edit/delete blueprints without touching files would dramatically improve maintainability.

### 17. AI Provider Fallback
Currently, if OpenAI is down, the system fails completely. A Fallback chain (OpenAI → Gemini → Ollama) would give you 99.9% uptime for AI features.

---

## ✅ WHAT IS GOOD (Do NOT Change)

| Feature | Assessment |
|---|---|
| **Clean Architecture** (Domain / Application / Infrastructure / API) | ✅ Excellent |
| **Hybrid Execution Model** (Blueprint → Gateway → AI) | ✅ Correct market approach |
| **Multi-Provider AI Support** (OpenAI / Gemini / Ollama) | ✅ Industry standard |
| **Redis Cache Integration** (configured, ready to activate) | ✅ Well-architected |
| **Serilog File Logging** | ✅ Solid |
| **Result Evaluation Pipeline** | ✅ Good pattern |
| **Visualization Service** (chart type detection) | ✅ Value-add feature |
| **Angular Signals** (reactive history filter) | ✅ Modern pattern |
| **SQL Injection Protection** (SELECT-only validator) | ✅ Essential and correct |
| **QueryLearning / RAG pattern** (concept) | ✅ Correct approach (needs validation guard) |

---

## 🎯 Prioritized Action Plan

| Priority | Action | Impact | Effort |
|---|---|---|---|
| **P0 — Immediate** | Disable `EnableRuntimeDiscovery` | Kills `[Pilot Roads]` hallucination PERMANENTLY | 2 mins |
| **P0 — Immediate** | Move API key & DB password to env variables | Critical security fix | 30 mins |
| **P1 — This Week** | Add SQL validation before saving to `domain-knowledge.json` | Prevents memory pollution | 2 hours |
| **P1 — This Week** | Make `PromptService.BuildSqlGenerationPrompt` async | Performance fix | 1 hour |
| **P1 — This Week** | Add API versioning `/api/v1/` | Breaking change prevention | 1 hour |
| **P2 — This Month** | Refactor `AIOrchestratorService` into sub-services | Maintainability | 1 day |
| **P2 — This Month** | Add rate limiting | Cost & security | 2 hours |
| **P2 — This Month** | Write unit tests for Orchestrator & PromptService | Quality | 2 days |
| **P3 — Future** | Data-driven Gateway Rules Engine | Scalability | 1 day |
| **P3 — Future** | Health check endpoints + Docker | Deployment readiness | 4 hours |
| **P3 — Future** | Blueprint Admin UI | Operational efficiency | 2 days |

---

## 🔑 The Single Most Important Fix

> **Set `"EnableRuntimeDiscovery": false` in `appsettings.json` immediately.**
>
> This one change will permanently stop the `[Pilot Roads]` hallucination. The system is discovering your entire `HIMSERP` database at runtime and feeding it to the AI. Your blacklists in the prompt cannot stop what the schema provider injects after the prompt is built. Disabling discovery forces the system to rely exclusively on your hard-coded schema manifesto.
