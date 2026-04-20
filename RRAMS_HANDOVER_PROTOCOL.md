# 🏛️ RRAMS Intelligence Platform: Strategic Handover Protocol

This document serves as the **Lead Architect's Manual** for the evolved HIMS RRAMS Intelligence Suite. The platform has been elevated to a Self-Learning, Conversational Agentic Infrastructure.

---

## 1. System Core Architecture (V2)

The platform follows a **Clean De-coupled Architecture** designed for horizontal scale and vendor neutrality.

### 🧩 Key Components
- **Conversational Agent (Angular 21):** A GPT-style research interface utilizing RxJS-driven orchestration streams.
- **Master Intelligence Kernel (.NET 9):** Implements the `AIOrchestrator` pattern with multi-stage processing (Intent -> Context -> SQL -> Briefing).
- **Vendor-Neutral Inference Layer:** The `ILlmProviderService` abstracts the AI model. It currently routes to a local Ollama instance but is ready for Cloud API injection.

---

## 2. Multi-Cloud AI Scaling (The API Key)

The system is ready to transition from local testing to **Production Cloud AI** (OpenAI GPT-4o, Gemini 1.5, etc.) without code changes.

### 🔑 How to Level-Up the Intelligence
1. **Acquire Key:** Purchase an API key from your preferred provider.
2. **Update Config:** Open `appsettings.json` or `appsettings.Development.json`.
3. **Set Value:**
   ```json
   "Ollama": {
     "ApiKey": "YOUR_CLOUD_KEY_HERE"
   }
 }
 ```
4. **Architectural Note:** In a production environment, implement a new version of `ILlmProviderService` (e.g., `OpenAiProviderService`) to handle the specific JSON payload of that vendor. All business logic will remain identical.

---

## 3. The Self-Evolution Engine (Ground-Truth Learning)

The platform is designed to get smarter with every use.

### 🧠 Managing the Knowledge Base
- **Source File:** `services/src/Hims.TextToSql.Api/domain-knowledge.json`
- **Verification:** When a user clicks the "Verify Pattern" (Checkmark) in the UI, the query-to-SQL mapping is archived here.
- **Effect:** The `PromptService` automatically loads these "Ground Truth" examples into the AI's short-term memory during the next generation, ensuring perfection on similar future queries.

---

## 4. Strategic Maintenance & Seasonal Kernels

The **Seasonal Reasoning** is handled by the `MaintenanceAdvisor.cs` service.

- **Summer:** Heuristics focused on pavement bleeding and high-temp fatigue.
- **Monsoon:** Heuristics focused on drainage overflow and pothole seepage.
- **Winter:** Heuristics focused on contraction cracking and seal integrity.

> [!TIP]
> To update seasonal logic, modify the `SynthesizeStrategicAdvice` method in `MaintenanceAdvisor.cs`. No UI changes are required.

---

## 5. Deployment & Production Readiness

### 🏗️ Build Protocol
```powershell
# Backend
cd services/src/Hims.TextToSql.Api
dotnet publish -c Release

# Frontend
cd ui
npm run build
```

### 🔒 Security Assurance
- **Read-Only Enforced:** All SQL is parsed via `Microsoft.SqlServer.TransactSql.ScriptDom`. If a statement contains `UPDATE`, `DELETE`, or `DROP`, the system will abort.
- **No Secrets in Frontend:** All AI orchestration and key management are strictly server-side.

---

**Protocol Finalized: April 2026**
*Author: Antigravity AI Engineering Suite*
