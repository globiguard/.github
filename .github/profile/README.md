# GlobiGuard

**Open-source AI governance and trusted access workflows for enterprise systems.**

GlobiGuard provides zero-dependency SDKs and governance primitives that enable organizations to implement approval-driven access control, audit trails, and compliance workflows at the application layer. Built for production environments where security, auditability, and human oversight matter.

---

## What We Build

**Dependency-Minimal SDKs across all platforms** — TypeScript, Python, Go, Java, .NET, PHP, Ruby, and vanilla JavaScript. Each runtime maintains zero external dependencies, making integration secure and maintainable.

**Trusted Webhook Infrastructure** — Cryptographically signed webhook delivery with replay protection and raw-body verification for reliable event handling.

**Offline Authorization Verification** — Entitlement manifests signed with Ed25519 enable customer-controlled deployments to verify access decisions without runtime calls to our infrastructure.

**Governed Action Helpers** — Built-in correlation IDs, idempotency keys, approval polling, and bootstrap helpers keep your application logic clean while maintaining compliance contracts.

---

## Open Source SDKs

| Runtime | Repository | Package Manager | Status |
|---------|---|---|---|
| **Python** | [globiguard-python](https://github.com/globiguard/globiguard-python) | PyPI: `globiguard` | Active |
| **Go** | [globiguard-go](https://github.com/globiguard/globiguard-go) | go.pkg: `github.com/globiguard/globiguard-go` | Active |
| **TypeScript/JavaScript** | [globiguard-open](https://github.com/globiguard/globiguard-open/tree/main/packages) | npm: `@globiguard/sdk`, `@globiguard/react` | Active |
| **Vanilla JavaScript** | [globiguard-js](https://github.com/globiguard/globiguard-js) | npm: `@globiguard/js` | Active |
| **.NET** | [globiguard-dotnet](https://github.com/globiguard/globiguard-dotnet) | NuGet: `GlobiGuard` | Active |
| **Java** | [globiguard-java](https://github.com/globiguard/globiguard-java) | Maven: `com.globiguard:globiguard` | Active |
| **PHP** | [globiguard-php](https://github.com/globiguard/globiguard-php) | Composer: `globiguard/globiguard` | Active |
| **Ruby** | [globiguard-ruby](https://github.com/globiguard/globiguard-ruby) | RubyGems: `globiguard` | Active |

---

## Key Features

- **Zero External Runtime Dependencies** — Security and supply-chain integrity by design.
- **Production-Grade Wire Protocol** — Compatible across all SDKs; safe paths, constant-time comparisons, explicit timeouts.
- **Comprehensive Examples** — Each SDK includes runnable examples and complete test suites.
- **Security Focused** — Built-in credential redaction, raw webhook verification, safe URL normalization.
- **Developer-Friendly** — Clear errors, predictable APIs, typed/statically-checked where language supports it.

---

## Quick Start

### Python
```bash
pip install globiguard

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
decision = client.governed_actions.authorize_action_or_throw({...})
```

### Go
```bash
go get github.com/globiguard/globiguard-go

client, _ := globiguard.NewServerClient(globiguard.ClientConfig{
    Environment: globiguard.EnvironmentSandbox,
    Services: map[string]string{"controlPlane": "https://api.globiguard.com"},
    Credential: globiguard.SecretCredential("proj_123", "ggsk_...", globiguard.EnvironmentSandbox),
})
decision, _ := client.GovernedActions.AuthorizeActionOrThrow(ctx, {...})
```

### JavaScript
```bash
npm install @globiguard/js

import { createServerClient, secretCredential } from "@globiguard/js";
const client = createServerClient({
    environment: "sandbox",
    services: { controlPlane: "https://api.globiguard.com" },
    credential: secretCredential("proj_123", "ggsk_...", "sandbox")
});
const decision = await client.governedActions.authorizeActionOrThrow({...});
```

More examples in each repository.

---

## Philosophy

GlobiGuard SDKs prioritize:

1. **Security First** — No hidden telemetry, safe defaults, explicit credential handling.
2. **Minimal Dependencies** — Zero runtime packages means fewer supply-chain risks and simpler audits.
3. **Clear Contracts** — Identical wire protocols across languages; no surprises when switching runtimes.
4. **Production Ready** — Tested, documented, with built-in safeguards for webhook handling and offline verification.
5. **Developer Respect** — Small APIs, runnable examples, transparent error messages.

---

## Resources

- **[GlobiGuard.com](https://globiguard.com)** — Main product and documentation.
- **[Getting Started Guide](https://globiguard.com/docs)** — Integration walkthrough and API reference.
- **[Security Policy](https://globiguard.com/security)** — Vulnerability disclosure and security practices.
- **[License](LICENSE)** — Apache 2.0 across all open-source projects.

---

## Community & Support

- **Issues & Feature Requests** — File GitHub issues in the relevant SDK repository.
- **Security Concerns** — Report privately via GitHub Security Advisories.
- **Questions?** — Start a discussion in the repository or reach out via [support@globiguard.com](mailto:support@globiguard.com).

---

## About

GlobiGuard is developed by a team focused on governance, compliance, and trusted access workflows. We're part of the **[NVIDIA Inception Program](https://www.nvidia.com/en-us/startups/)**, supporting innovative applications of AI and governance infrastructure.

**Collaborate with us.** We welcome contributions, feedback, and partnerships. Open source is how we build security infrastructure that teams can trust.

---

*GlobiGuard — Governance as Code. Trust by Default.*
