# DevSecOps CI/CD Platform — Reference Pipeline

A reference **DevSecOps** delivery pipeline that bakes security and policy into CI/CD for
cloud infrastructure and containerized workloads — IaC scanning, SAST/secret detection,
container image scanning, policy-as-code gates, and signed, auditable deployments.

> Reference pipeline / patterns. Pair with the landing-zone and Terraform-modules repos.

## Shift-left security
```
 commit ─► CI ─────────────────────────────────────────────► CD ─► deploy
            │                                                  │
   ┌────────┼─────────────────────────────────┐     ┌─────────┼─────────┐
   │ secrets scan (gitleaks)                   │     │ policy gate (OPA/  │
   │ SAST (semgrep)                            │     │   Conftest)        │
   │ IaC scan (checkov / tfsec)                │     │ plan review + approval
   │ container scan (trivy)                    │     │ signed deploy (cosign)
   │ SBOM (syft)                               │     │ runtime guardrails
   └───────────────────────────────────────────┘     └────────────────────┘
```

## What's included

| Stage | Tool (reference) | Gate |
|-------|------------------|------|
| Secret detection | gitleaks | block on any finding |
| SAST | semgrep | block on high severity |
| IaC security | checkov / tfsec | block on critical misconfig |
| Container scan | trivy | block on CRITICAL CVEs |
| SBOM | syft | publish artifact |
| Policy-as-code | OPA / Conftest | deny non-compliant plans |
| Supply chain | cosign | sign & verify images |

## Repo layout
```
.
├── .github/workflows/   # CI (security) + CD (gated deploy)
├── policy/              # OPA/Rego policy-as-code
├── pipelines/           # reusable pipeline templates
└── docs/                # SLO/SLI, release governance notes
```

## Operating model (SRE-aligned)
- Every change is **traceable** (signed commits → signed images → audit log).
- **Least-privilege** OIDC federation to the cloud (no long-lived CI keys).
- Deployments gated by **policy-as-code**; rollbacks are first-class.
- Reliability via **SLO/SLI** definitions and error-budget-driven release decisions.

---
Maintained by **Rajiv Das Gupta** — Cloud & Platform Architecture Leader · DevSecOps / SRE ·
[linkedin.com/in/rajiv-dg-cloud](https://www.linkedin.com/in/rajiv-dg-cloud/)
