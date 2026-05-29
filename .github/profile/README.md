<div align="center">
<img src="logo.svg" alt="GlobiGuard" width="120" height="120" style="border-radius: 12px; margin: 20px 0;">

# GlobiGuard

**Open-source AI governance and trusted access workflows**

[![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)](#)
[![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](#)
[![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)](#)
[![Java](https://img.shields.io/badge/Java-ED8B00?logo=java&logoColor=white)](#)
[![.NET](https://img.shields.io/badge/.NET-512BD4?logo=dotnet&logoColor=white)](#)
[![PHP](https://img.shields.io/badge/PHP-777BB4?logo=php&logoColor=white)](#)
[![Ruby](https://img.shields.io/badge/Ruby-CC342D?logo=ruby&logoColor=white)](#)

[![Apache 2.0 License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
[![NVIDIA Inception](https://img.shields.io/badge/NVIDIA-Inception-76B900)](https://www.nvidia.com/en-us/startups/)
[![Zero Dependencies](https://img.shields.io/badge/Zero-Dependencies-success)](docs/)

---

**Enterprise-grade governance primitives designed for production systems that demand security, auditability, and human oversight.**

For high-stakes decisions, approval workflows, and compliance-driven access control—GlobiGuard provides zero-dependency SDKs across all platforms to make trusted access workflows a first-class concern in your codebase.

</div>

---

## 🚀 What We Build

### **Zero-Dependency SDKs** 
Cross-platform runtimes (TypeScript, Python, Go, Java, .NET, PHP, Ruby) with **no external runtime dependencies**. Integration is secure, auditable, and maintainable.

### **Trusted Webhook Infrastructure**
Cryptographically signed webhooks with Ed25519 verification, replay protection, and raw-body integrity—reliable event delivery you can verify locally.

### **Offline Authorization Verification**
Entitlement manifests signed with Ed25519 let customer deployments verify access decisions without hitting our infrastructure. Compliance by default.

### **Governed Action Helpers**
Built-in correlation IDs, idempotency keys, approval polling, and bootstrap helpers keep your application logic clean while meeting governance contracts.

---

## 📦 Open Source SDKs

| Runtime | Repository | Package | Version | Status |
|---------|---|---|---|---|
| 🐍 **Python** | [`globiguard-python`](https://github.com/globiguard/globiguard-python) | [`globiguard`](https://pypi.org/project/globiguard) | v0.1.0+ | ✅ Active |
| 🐹 **Go** | [`globiguard-go`](https://github.com/globiguard/globiguard-go) | [`github.com/globiguard/globiguard-go`](https://pkg.go.dev/github.com/globiguard/globiguard-go) | v0.1.0+ | ✅ Active |
| 📘 **TypeScript** | [`globiguard-open`](https://github.com/globiguard/globiguard-open) | [`@globiguard/sdk`](https://www.npmjs.com/package/@globiguard/sdk) | v0.1.0+ | ✅ Active |
| 📙 **JavaScript** | [`globiguard-js`](https://github.com/globiguard/globiguard-js) | [`@globiguard/js`](https://www.npmjs.com/package/@globiguard/js) | v0.1.0+ | ✅ Active |
| ⚙️ **.NET** | [`globiguard-dotnet`](https://github.com/globiguard/globiguard-dotnet) | [`GlobiGuard`](https://www.nuget.org/packages/GlobiGuard) | v0.1.0+ | ✅ Active |
| ☕ **Java** | [`globiguard-java`](https://github.com/globiguard/globiguard-java) | [`com.globiguard:globiguard`](https://central.sonatype.com/artifact/com.globiguard/globiguard) | v0.1.0+ | ✅ Active |
| 🐘 **PHP** | [`globiguard-php`](https://github.com/globiguard/globiguard-php) | [`globiguard/globiguard`](https://packagist.org/packages/globiguard/globiguard) | v0.1.0+ | ✅ Active |
| 💎 **Ruby** | [`globiguard-ruby`](https://github.com/globiguard/globiguard-ruby) | [`globiguard`](https://rubygems.org/gems/globiguard) | v0.1.0+ | ✅ Active |

---

## ⚡ Quick Start

<details open>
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
        token="sk_...",
        environment="sandbox"
    )
)

# Authorize an action
decision = client.governed_actions.authorize_action_or_throw({
    "action": "data_export",
    "actor": "user_456",
    "resource": "dataset_789"
})
```
</details>

<details>
<summary><b>Go</b></summary>

```bash
go get github.com/globiguard/globiguard-go
```

```go
client, _ := globiguard.NewServerClient(globiguard.ClientConfig{
    Environment: globiguard.EnvironmentSandbox,
    Services: map[string]string{"controlPlane": "https://api.globiguard.com"},
    Credential: globiguard.SecretCredential("proj_123", "ggsk_...", globiguard.EnvironmentSandbox),
})

decision, _ := client.GovernedActions.AuthorizeActionOrThrow(ctx, map[string]interface{}{
    "action": "data_export",
    "actor": "user_456",
})
```
</details>

<details>
<summary><b>TypeScript / JavaScript</b></summary>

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
<summary><b>More languages...</b></summary>

See repository READMEs for Java, .NET, PHP, and Ruby quick-start examples.
</details>

---

## 🛡️ Core Principles

| Principle | Why It Matters |
|-----------|---|
| **🔒 Security First** | No hidden telemetry, safe defaults, explicit credential handling, built for compliance. |
| **📦 Zero Dependencies** | Fewer supply-chain risks. Simpler audits. Easier maintenance. |
| **🤝 Clear Contracts** | Identical wire protocols across languages. No surprises when switching runtimes. |
| **⚙️ Production Ready** | Tested, documented, with built-in safeguards for webhooks, offline verification, and error handling. |
| **💙 Developer Respect** | Small APIs, runnable examples, transparent error messages, clear documentation. |

---

## 📚 Resources

- **[GlobiGuard.com](https://globiguard.com)** — Product, documentation, and getting started  
- **[API Reference](https://globiguard.com/docs/api)** — Complete SDK and wire protocol documentation  
- **[Security Policy](https://globiguard.com/security)** — Vulnerability disclosure, security best practices  
- **[Contributing](CONTRIBUTING.md)** — Build guides, design principles, contribution workflow  

---

## 🤝 Community & Support

- **[Issues & Discussions](https://github.com/globiguard)** — File bugs, ask questions, propose features in relevant SDK repos  
- **[Security Advisories](https://github.com/globiguard/.github/security/advisories)** — Report vulnerabilities privately  
- **[Email Support](mailto:support@globiguard.com)** — Questions or partnership inquiries  

---

## 📋 Features at a Glance

✅ **Webhook Delivery** — HMAC-SHA256 signed, Ed25519 entitlements, replay protection  
✅ **Offline Verification** — Local entitlement validation without server calls  
✅ **Correlation IDs** — Built-in request tracing for audit trails  
✅ **Idempotency Keys** — Safe, retryable action handling  
✅ **Approval Polling** — Non-blocking governance workflows  
✅ **Error Handling** — Clear, actionable error types across all SDKs  
✅ **Path Safety** — Constant-time comparisons, safe URL normalization  
✅ **Bootstrap Helpers** — Streamlined credential initialization  

---

## 💡 About

GlobiGuard is built by a team focused on **governance, compliance, and trusted access workflows**.

We are honored to be part of the **[NVIDIA Inception Program](https://www.nvidia.com/en-us/startups/)**, supporting innovative applications of AI governance infrastructure.

**Collaborate with us.** Open source is how we build security infrastructure that teams can trust. We welcome contributions, partnerships, and feedback from the community.

---

<div align="center">

**[🌐 Visit GlobiGuard](https://globiguard.com)** · **[📚 Documentation](https://globiguard.com/docs)** · **[🐙 GitHub](https://github.com/globiguard)** · **[💼 NVIDIA Inception](https://www.nvidia.com/en-us/startups/)**

---

*Governance as Code. Trust by Default.*

</div>
