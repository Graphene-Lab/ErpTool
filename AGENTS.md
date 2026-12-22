# ErpTool — notes for coding agents

> Read this file first. Respect [CONTRIBUTING.md](CONTRIBUTING.md): its rules apply to every change.
> This repo is one tool plugin of the AIOffice solution: it is compiled on
> its own and loaded by the hosts from `Tools/ErpTool/` at runtime.

## What this is

Control of the AI-ERP (WebVella fork): discover the data model, run EQL queries, create, update
and delete records, manage many-to-many relations — over the ERP's JWT-secured REST API.

## Read before you edit

| If you touch… | Read first |
|---|---|
| any change | [CONTRIBUTING.md](CONTRIBUTING.md) — the rules developers must respect; the agent must follow them |
| anything | [PLUGIN-GUARDRAILS](../AIOrchestrator/docs-dev/PLUGIN-GUARDRAILS.md) — the contract shared by the 12 plugins; the file lives in the sibling AIOrchestrator repo (private), reachable from the solution checkout |
| the operation surface (what the agent may do) | [SCOPE.md](SCOPE.md) |
| a tool method or its XML docs | [AGENT_TOOLS_GUIDE](../AIOrchestrator/API/AGENT_TOOLS_GUIDE.md) |
| the tool checklist | [CHECKLIST_COMPLIANCE.md](CHECKLIST_COMPLIANCE.md) |

## Non-negotiables

1. The class derives from `BaseAgentTool` and keeps `[ToolPurpose(ToolPurpose.BusinessData)]`.
2. Public methods and their XML docs **are** the agent's surface: no public method without docs,
   and a public method is never renamed (the model calls it by that name).
3. AnyCPU, no `RuntimeIdentifier`, `GenerateDocumentationFile` stays on.
4. The plugin folder never carries `AIOrchestrator.dll`; no state is written into `Tools/`.
5. Every operation goes through the ERP's REST API on the server side: the plugin is a client, it
   never touches the database. Check `SCOPE.md` before widening what the agent can do — writes go
   through the ERP's own managers, so hooks and per-entity permissions still apply.
6. A new metadata goes in a class attribute (or a `virtual` member with a default) — never an
   `abstract` member: the dlls already shipped must keep loading.

## Where things are

- `ErpTool.cs` — the tool class; its public methods are what the model can call
- `ErpTool.Harness/`, `ErpTool.Tests/`, `ErpAgent.LiveTest/` — nested projects, excluded from the
  library compile; the LiveTest talks to a running ERP
- `SCOPE.md` — which ERP operations are in scope and which are deliberately out

## Shipping

Publishes a GitHub release zip **and** a NuGet package. AIOffice builds it into `Tools/ErpTool` on
every dev build; AgentBridge does not fetch it.

Publish the `v*` tag (GitHub Release zip) before any host release that must ship it: hosts take
the latest published zip at build time and the updater replaces `Tools/ErpTool/` with it.
