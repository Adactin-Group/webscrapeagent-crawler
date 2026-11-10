# Threat Model - webscrapeagent-crawler

| Item | Value |
|---|---|
| Owner | <SECURITY_OWNER> (security-reviewers) |
| Risk tier | 2 (Adactin AI Governance Framework) |
| Highest data class | Internal - public web content that may incidentally contain personal data |
| Last reviewed | <YYYY-MM-DD> by <NAME> |
| Method | STRIDE per component, plus AI build-time and RAG-specific threats |

## When this file must be updated

In the **same pull request** whenever a change touches URL fetching, crawled-content
handling, secrets/config, the vector-DB writer, the Dockerfile, infrastructure,
the trigger function, CI workflows or AI-assistant configuration. CI enforces this
(`Threat model updated for sensitive changes`); the author may instead tick
"Threat model: no update needed" and explain why.

## 1. System overview

A scheduled trigger (AWS Lambda or Azure Function) starts an ECS Fargate task.
The task crawls approved sites with Crawl4AI, converts pages to Markdown,
chunks and embeds them, and upserts vectors with source metadata into the vector
database used by downstream RAG agents.

```mermaid
flowchart LR
    subgraph Internet["Untrusted: internet"]
        W[Target websites]
    end
    subgraph Trigger["Trust boundary: scheduler"]
        T[Lambda / Azure Function<br/>scheduled]
    end
    subgraph Task["Trust boundary: ECS task (private subnet)"]
        F[Fetch + URL guard]
        X[Transform + chunk]
        E[Embed client]
        S[Vector-DB writer]
    end
    subgraph Services["Trust boundary: managed services"]
        EP[Embedding API]
        V[(Vector DB)]
        SM[Secrets Manager / Key Vault]
    end
    T -->|RunTask, scoped role| F
    F -->|HTTPS via egress proxy/NAT| W
    F --> X --> E --> S
    E -->|API key from secret| EP
    S -->|Credential from secret| V
    SM -.->|injected at start| Task
```

## 2. Assets and data classification

| Asset | Data class | Where | Who may access |
|---|---|---|---|
| Crawled Markdown and chunks | Internal (may contain personal data) | Vector DB | Crawler writer role; RAG agents read-only |
| Approved site allowlist | Internal | Config (reviewed via PR) | Business owner approves |
| Embedding API key, vector-DB credential | Highly confidential | Secrets Manager / Key Vault | ECS task role only |
| Container image | Internal | Container registry | CI push; ECS pull |
| Source code and pipelines | Internal | GitHub (private) | Teams via CODEOWNERS |

## 3. Actors and trust boundaries

| Actor | Trust | Authenticated by |
|---|---|---|
| Scheduler function | Privileged workload | Cloud identity (IAM role / managed identity), RunTask only |
| ECS task | Privileged workload | Task role, least privilege |
| Target websites | **Untrusted** | - (content may be hostile) |
| Downstream RAG agents | Consumers of stored content | Read-only vector-DB access |
| CI/CD pipeline | Privileged workload | OIDC federation, no stored secrets |
| AI coding assistant | Untrusted actor with developer's local rights | Developer identity; `.claude/settings.json` |

## 4. Entry points

| Entry point | Exposed to | Notes |
|---|---|---|
| Scheduled trigger invocation | Cloud scheduler only | No public endpoint |
| HTTP responses from crawled sites | Internet | Untrusted input: size/time limits, sanitisation |
| Configuration (allowlist, limits) | Repo via PR | Reviewed change only |

## 5. Threat register (STRIDE)

Rating = Likelihood x Impact (H/M/L). Status: Open / Planned / Mitigated / Accepted.

| ID | Component | STRIDE | Threat | L | I | Rating | Mitigation | Status | Owner | Evidence |
|---|---|---|---|---|---|---|---|---|---|---|
| C01 | Fetch | EoP / Info disclosure | **SSRF**: crawler reaches internal or metadata endpoints (169.254.169.254, 127.0.0.1, VPC ranges) via a URL or redirect, leaking task credentials | M | H | High | https-only host allowlist; resolve DNS and block private/loopback/link-local/metadata ranges; re-check every redirect; IMDSv2/task-role scoping; egress via proxy/NAT with allowlist | Planned | | |
| C02 | Transform / Store | Tampering | **RAG poisoning / prompt injection**: hostile page text stored and later followed by an LLM agent | M | H | High | Strip scripts, hidden text and instruction-like content; store source and crawl time; downstream agents treat retrieved text as data | Planned | | |
| C03 | Fetch | DoS | Crawler trap, huge pages or slow responses exhaust the task or cost | M | M | Medium | Caps on pages, depth, size, time; per-host rate limit; task timeout | Planned | | |
| C04 | Fetch | Repudiation / legal | Crawling against robots.txt or site terms | M | M | Medium | robots.txt check, descriptive User-Agent, business-approved allowlist | Planned | | |
| C05 | Store | Info disclosure | Personal data from pages stored and exposed via RAG | M | M | Medium | PII detection/redaction or exclusion rules; retention and deletion policy | Open | | |
| C06 | Config | Info disclosure | Embedding or vector-DB secret in code, image, logs or env dumps | M | H | High | Secrets injected from Secrets Manager/Key Vault; gitleaks + push protection; no secret logging | Mitigated (repo) | | |
| C07 | Store | Tampering / EoP | Writer credential over-privileged (delete/admin on vector DB) | M | H | High | Collection-scoped write-only credential; separate read role for RAG | Planned | | |
| C08 | Container | EoP | Container runs as root or with excess capabilities; vulnerable base image | M | H | High | Non-root user, minimal pinned base image, read-only filesystem where possible, image scanning | Planned | | |
| C09 | Trigger | EoP | Trigger function role can do more than start this task | L | H | Medium | Role limited to ecs:RunTask on one task definition + iam:PassRole for its roles | Planned | | |
| C10 | Supply chain | Tampering | Malicious, typosquatted or AI-hallucinated Python dependency | M | H | High | Pinned versions, pip-audit, Dependency review, human review of new packages | Mitigated (CI) | | |
| C11 | AI assistant | Tampering | AI-generated code brought in unreviewed (hidden behaviour, disabled checks, hard-coded URLs/keys) | M | H | High | One module per OpenSpec change; human review; tests per module; CODEOWNERS on fetch/store/infra | Mitigated (process) | | |
| C12 | CI/CD | Tampering / EoP | Compromised action or workflow injection | L | H | Medium | SHA-pinned GitHub-only actions, read-only token | Mitigated | | |

## 6. AI-specific considerations

**Build time:** the crawler was first generated by Claude Code outside this repo.
Each module is migrated as an untrusted contribution (C11) and must arrive with tests.

**Run time:** the crawler does not call an LLM, but its output feeds LLM agents.
Stored content is therefore a prompt-injection surface (C02) and must be sanitised
and attributable to its source.

## 7. Accepted risks

| ID | Risk | Reason accepted | Approved by | Expires |
|---|---|---|---|---|
| | | | | |

## 8. Review log

| Date | Change | Reviewer |
|---|---|---|
| <YYYY-MM-DD> | Initial crawler threat model | |
