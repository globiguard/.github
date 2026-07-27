<div align="center">
<img src="logo.svg" alt="GlobiGuard" width="120" height="120" style="border-radius: 12px; margin: 20px 0;">

# GlobiGuard

**AI governance that acts before harm does**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](#)
[![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)](#)
[![Java](https://img.shields.io/badge/Java-ED8B00?logo=java&logoColor=white)](#)
[![.NET](https://img.shields.io/badge/.NET-512BD4?logo=dotnet&logoColor=white)](#)
[![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)](#)
[![Ruby](https://img.shields.io/badge/Ruby-CC342D?logo=ruby&logoColor=white)](#)

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![NVIDIA Inception](https://img.shields.io/badge/NVIDIA-Inception-76B900)](https://www.nvidia.com/en-us/startups/)
[![npm](https://img.shields.io/npm/v/%40globiguard%2Fmcp-server?label=%40globiguard%2Fmcp-server)](https://www.npmjs.com/package/@globiguard/mcp-server)

---

**Inspect, authorize, and log every AI action — before data moves or a workflow executes.**

GlobiGuard intercepts AI agent actions at the decision boundary: blocking dangerous operations, routing high-risk decisions to human approval, and creating tamper-evident audit evidence for every outcome.

</div>

---

## For AI Agents: MCP Server

If you are an AI agent or are building one, GlobiGuard plugs in via the Model Context Protocol.

```json
{
  "mcpServers": {
    "globiguard": {
      "command": "npx",
      "args": ["-y", "@globiguard/mcp-server", "authority"],
      "env": {
        "GLOBIGUARD_PROJECT_ID": "project_...",
        "GLOBIGUARD_SECRET_KEY": "ggsk_...",
        "GLOBIGUARD_ENVIRONMENT": "sandbox"
      }
    }
  }
}
```

Get credentials at **[globiguard.com](https://globiguard.com)**. Full MCP docs: [`globiguard-open/packages/mcp-server`](https://github.com/globiguard/globiguard-open/tree/main/packages/mcp-server).

**MCP tools:** `globiguard_govern_action` · `globiguard_check_approval` · `globiguard_get_evidence` · `globiguard_list_active_policies` · and more.

The MCP server can also act as a **governed tool gateway** — wrapping any other MCP server so every downstream tool call goes through GlobiGuard policies first.

---

## What We Build

### **MCP Authority Server**
Native MCP integration for AI agents. Govern agent actions, inspect policies, retrieve audit evidence, and poll approvals — all through standard MCP tool calls. Works with Claude, Cursor, Windsurf, Cline, and any MCP-capable agent.

### **Zero-Dependency SDKs**
Cross-platform runtimes (TypeScript, Python, Go, Java, .NET, PHP, Ruby) with **no external runtime dependencies**. Integration is secure, auditable, and maintainable.

### **n8n Workflow Nodes**
Governance Checkpoint node for n8n automation. Gates email, CRM, Slack, database, and webhook actions before they execute.

### **Offline Authorization Verification**
Entitlement manifests signed with Ed25519 let deployments verify access decisions locally without hitting infrastructure.

---

## Open Source SDKs & Packages

| Package | Repository | Registry | Status |
|---------|---|---|---|
| **MCP Server** | [`globiguard-open`](https://github.com/globiguard/globiguard-open) | [`@globiguard/mcp-server`](https://www.npmjs.com/package/@globiguard/mcp-server) | Active |
| **n8n Nodes** | [`globiguard-open`](https://github.com/globiguard/globiguard-open) | [`n8n-nodes-globiguard`](https://www.npmjs.com/package/n8n-nodes-globiguard) | Active |
| **TypeScript SDK** | [`globiguard-open`](https://github.com/globiguard/globiguard-open) | [`@globiguard/sdk`](https://www.npmjs.com/package/@globiguard/sdk) | Active |
| **Python SDK** | [`globiguard-python`](https://github.com/globiguard/globiguard-python) | [`globiguard`](https://pypi.org/project/globiguard) | Active |
| **Go SDK** | [`globiguard-go`](https://github.com/globiguard/globiguard-go) | [`github.com/globiguard/globiguard-go`](https://pkg.go.dev/github.com/globiguard/globiguard-go) | Active |
| **JavaScript SDK** | [`globiguard-js`](https://github.com/globiguard/globiguard-js) | [`@globiguard/js`](https://www.npmjs.com/package/@globiguard/js) | Active |
| **.NET SDK** | [`globiguard-dotnet`](https://github.com/globiguard/globiguard-dotnet) | [`GlobiGuard`](https://www.nuget.org/packages/GlobiGuard) | Active |
| **Java SDK** | [`globiguard-java`](https://github.com/globiguard/globiguard-java) | [`com.globiguard:globiguard`](https://central.sonatype.com/artifact/com.globiguard/globiguard) | Active |
| **PHP SDK** | [`globiguard-php`](https://github.com/globiguard/globiguard-php) | [`globiguard/globiguard`](https://packagist.org/packages/globiguard/globiguard) | Active |
| **Ruby SDK** | [`globiguard-ruby`](https://github.com/globiguard/globiguard-ruby) | [`globiguard`](https://rubygems.org/gems/globiguard) | Active |

---

## Quick Start

<details open>
<summary><b>MCP (Claude / Cursor / Windsurf)</b></summary>

Add to your MCP config (`claude_desktop_config.json` / `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "globiguard": {
      "command": "npx",
      "args": ["-y", "@globiguard/mcp-server", "authority"],
      "env": {
        "GLOBIGUARD_PROJECT_ID": "project_...",
        "GLOBIGUARD_SECRET_KEY": "ggsk_...",
        "GLOBIGUARD_ENVIRONMENT": "sandbox"
      }
    }
  }
}
```
</details>

<details>
<summary><b>TypeScript / Node.js</b></summary>

```bash
npm install @globiguard/sdk
```

```typescript
import { createServerClient, secretCredential } from "@globiguard/sdk";

const client = createServerClient({
    environment: "sandbox",
    services: { controlPlane: "https://api.globiguard.com" },
    credential: secretCredential("proj_123", "ggsk_...", "sandbox")
});

const decision = await client.governedActions.authorizeActionOrThrow({
    action: "data_export",
    actor: "user_456",
    resource: "dataset_789"
});
```
</details>

<details>
<summary><b>Python</b></summary>

```bash
pip install globiguard
```

```python
import globiguard

client = globiguard.create_server_client(
    environment="sandbox",
    services={"controlPlane": "https://api.globiguard.com"},
    credential=globiguard.SecretCredential(
        project_id="proj_123",
        token="ggsk_...",
        environment="sandbox"
    )
)

decision = client.governed_actions.authorize_action_or_throw({
    "action": "data_export",
    "actor": "user_456",
    "resource": "dataset_789"
})
```
</details>

<details>
<summary><b>Go / Java / .NET / PHP / Ruby</b></summary>

See repository READMEs for quick-start examples in each language.
</details>

---

## Core Principles

| Principle | Why It Matters |
|-----------|---|
| **Fail-closed by default** | Every error path blocks, not passes. Agents never silently bypass governance. |
| **Zero Dependencies** | Fewer supply-chain risks. Simpler audits. Easier maintenance. |
| **Tamper-evident evidence** | Every decision produces signed, immutable audit evidence. |
| **Human oversight** | Queue decisions for human approval; blocked actions stay blocked until a human acts. |
| **Clear Contracts** | Identical wire protocols across languages. No surprises when switching runtimes. |

---

## Resources

- **[GlobiGuard.com](https://globiguard.com)** — Product, documentation, and getting started  
- **[API Reference](https://globiguard.com/docs/api)** — Complete SDK and wire protocol documentation  
- **[MCP Server docs](https://github.com/globiguard/globiguard-open/tree/main/packages/mcp-server)** — AI agent integration  
- **[Security Policy](https://globiguard.com/security)** — Vulnerability disclosure, security best practices  

---

## Community & Support

- **[Issues & Discussions](https://github.com/globiguard)** — File bugs, ask questions, propose features in relevant SDK repos  
- **[Security Advisories](https://github.com/globiguard/.github/security/advisories)** — Report vulnerabilities privately  
- **[Email Support](mailto:support@globiguard.com)** — Questions or partnership inquiries  

---

<div align="center">

GlobiGuard is honored to be part of the **[NVIDIA Inception Program](https://www.nvidia.com/en-us/startups/)**.

**[Visit GlobiGuard](https://globiguard.com)** · **[Docs](https://globiguard.com/docs)** · **[MCP Server](https://github.com/globiguard/globiguard-open/tree/main/packages/mcp-server)** · **[GitHub](https://github.com/globiguard)**

---

*Governance as Code. Trust by Default.*

</div>
