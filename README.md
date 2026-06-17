# Power Platform ALM Toolkit

> **Enterprise-grade ALM framework for Microsoft Power Platform — production-ready CI/CD pipelines, governance templates, and environment strategy for teams that treat low-code like real software.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Power Platform](https://img.shields.io/badge/Power%20Platform-Enterprise-742774)](https://powerplatform.microsoft.com)
[![Azure DevOps](https://img.shields.io/badge/Azure%20DevOps-Pipelines-0078D7)](https://dev.azure.com)

---

## The Problem

Most Power Platform deployments start the same way: a maker builds something useful, it gets adopted, and suddenly it's running a business-critical process — with no source control, no deployment pipeline, no rollback strategy, and no governance guardrails.

By the time the team realizes they need ALM, the environment is too complex to restructure without risk.

This toolkit gives you the ALM foundation from day one — or helps you retrofit it without breaking what's already running.

---

## What's Inside

| Component | Description |
|---|---|
| 🔁 **CI/CD Pipeline Templates** | Azure DevOps YAML pipelines for solution export, build validation, and multi-environment deployment |
| 🏗️ **Environment Strategy** | Dev → Test → UAT → Production environment templates with recommended settings |
| 🔒 **Governance Templates** | DLP policy definitions, environment security group assignments, and connector tier classifications |
| ✅ **Solution Checker Integration** | Automated quality gates that fail the pipeline on critical violations |
| 📦 **Managed Solution Deployment** | Pipeline tasks for managed solution import with dependency handling |
| 🔄 **Rollback Procedures** | Documented rollback strategy and pipeline support for environment recovery |
| 📋 **ALM Runbooks** | Step-by-step operational runbooks for common ALM scenarios |

---

## Who This Is For

- **Power Platform architects** designing enterprise deployment strategies
- **DevOps engineers** integrating Power Platform into existing Azure DevOps pipelines
- **Platform teams** responsible for tenant governance and environment management
- **Enterprise teams** moving from unmanaged to managed solution deployment

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    DEVELOPER ENVIRONMENT                    │
│  Unmanaged solutions · Local development · Feature branches │
└──────────────────────────┬──────────────────────────────────┘
                           │ Export + Unpack
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                     SOURCE CONTROL (Git)                    │
│  Solution components unpacked · PR review · Branch strategy │
└──────────────────────────┬──────────────────────────────────┘
                           │ Build Pipeline
                           ▼
┌─────────────────────────────────────────────────────────────┐
│                     BUILD + VALIDATION                      │
│  Solution checker · Managed solution pack · Artifact store  │
└──────────────────────────┬──────────────────────────────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                ▼
       TEST            UAT            PRODUCTION
   (Auto deploy)   (Auto deploy)   (Manual approval)
```

---

## Quick Start

### Prerequisites

- Azure DevOps organization with a project
- Power Platform Build Tools extension installed ([install here](https://marketplace.visualstudio.com/items?itemName=microsoft-IsvExpTools.PowerPlatform-BuildTools))
- Service principal with Power Platform admin rights
- Three Power Platform environments (Dev, Test, Prod minimum)

### 1. Clone the Toolkit

```bash
git clone https://github.com/menon-varun/powerplatform-alm-toolkit.git
cd powerplatform-alm-toolkit
```

### 2. Configure Your Service Principal

```bash
# Create a service principal for pipeline authentication
az ad sp create-for-rbac --name "PowerPlatform-ALM-SP" \
  --role contributor \
  --scopes /subscriptions/{subscription-id}
```

Store the output credentials as Azure DevOps pipeline variables:
- `PP_CLIENT_ID`
- `PP_CLIENT_SECRET`
- `PP_TENANT_ID`

### 3. Configure Environment URLs

Edit `config/environments.yml` with your environment URLs:

```yaml
environments:
  dev:
    url: https://your-org-dev.crm.dynamics.com
    displayName: Development
  test:
    url: https://your-org-test.crm.dynamics.com
    displayName: Test
  uat:
    url: https://your-org-uat.crm.dynamics.com
    displayName: UAT
  prod:
    url: https://your-org.crm.dynamics.com
    displayName: Production
    requiresApproval: true
```

### 4. Import the Pipeline Templates

Copy the pipeline templates from `/pipelines` into your Azure DevOps project and configure the variable groups referenced in each pipeline.

---

## Pipeline Templates

### `export-solution.yml`
Exports an unmanaged solution from the development environment, unpacks it into source control, and creates a pull request.

### `build-solution.yml`
Packs the unpacked solution into a managed solution artifact, runs the Solution Checker, and fails on critical rule violations.

### `deploy-solution.yml`
Deploys a managed solution artifact to a target environment. Supports auto-deployment to Test/UAT and gated deployment (manual approval) to Production.

### `full-pipeline.yml`
End-to-end pipeline that chains export → build → deploy in a single run. Recommended for teams starting fresh.

---

## Governance Templates

### DLP Policy Structure

```
/governance
  /dlp
    production-policy.json    # Strict — business connectors only
    development-policy.json   # Permissive — allows broader connector use
    connector-tiers.md        # Documented connector classification rationale
  /environments
    environment-settings.json # Recommended environment configuration
    security-groups.md        # AAD group assignments per environment
  /runbooks
    new-environment.md        # How to provision a new environment
    rollback-procedure.md     # How to roll back a failed deployment
    incident-response.md      # What to do when a production deployment breaks
```

---

## Environment Strategy

This toolkit implements a four-environment strategy recommended for enterprise Power Platform deployments:

| Environment | Purpose | Solution Type | Deployment |
|---|---|---|---|
| **Development** | Active development | Unmanaged | Manual |
| **Test** | Automated integration testing | Managed | Auto (on PR merge) |
| **UAT** | Business sign-off | Managed | Auto (on Test pass) |
| **Production** | Live business operations | Managed | Manual approval gate |

---

## Solution Checker Integration

The build pipeline runs the Power Platform Solution Checker automatically on every build. The pipeline is configured to:

- **Fail** on Critical severity violations
- **Warn** on High severity violations
- **Report** all violations as pipeline annotations

To customize violation thresholds, edit `config/solution-checker-config.yml`.

---

## Real-World Usage

This toolkit was developed and battle-tested in an enterprise hospitality environment managing multiple Power Platform solutions across Dynamics 365, SharePoint Online, and Azure integrations — with strict compliance requirements and zero-downtime deployment constraints.

Key outcomes from production use:
- Eliminated uncontrolled production deployments across a multi-solution tenant
- Reduced deployment time from manual multi-hour processes to automated sub-30-minute pipeline runs
- Provided full solution version history and rollback capability for the first time

---

## Roadmap

- [ ] GitHub Actions pipeline equivalents
- [ ] Automated environment provisioning scripts
- [ ] Power Platform CLI integration
- [ ] Solution dependency validation pre-deployment
- [ ] Automated rollback trigger on post-deployment health check failure
- [ ] Multi-geo environment strategy templates

---

## Contributing

Contributions are welcome — particularly from practitioners who have adapted this toolkit for specific industries or deployment scenarios. Please open an issue first to discuss what you'd like to change.

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## License

MIT — free to use, adapt, and distribute with attribution. See [LICENSE](LICENSE) for details.

---

## Author

**Varun Menon**  
Technical Lead & Solution Architect — Microsoft Power Platform, Dynamics 365, Azure  
[GitHub](https://github.com/menon-varun) · [Microsoft Tech Community](https://techcommunity.microsoft.com)

---

*If this toolkit saved you time or helped your team, consider giving it a ⭐ — it helps other Power Platform practitioners find it.*
