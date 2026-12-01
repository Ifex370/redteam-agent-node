# SynapDome AT console integration handoff

Date: 1 December 2026

## Objective and current status

SynapDome already has a console at https://qa-app.synapdome.com with Assets, Identities & Teams, Findings, Reports and other security modules. Integrate SynapDome AT into this existing console, behind its authentication, rather than delivering another standalone customer dashboard.

This document records the agreed integration requirements. It is not confirmation that the integration or security controls below have been implemented. The QA dashboard, asset inventory and asset detail drawer were inspected through the UI; backend authorization and tenant isolation were not verified. Developers must confirm current source code, deployed versions and API contracts before implementation.

## Required user experience

- Add an Assessments entry within the existing console navigation.
- Let users start assessments from assets or from the Assessments page, and retain the association with the selected assets.
- Render SynapDome AT chat and session progress inside the console workspace.
- For mobile assessments, include the interactive Android emulator alongside chat. Preserve the working Linux emulator integration; do not replace it with the local Mac configuration.
- Send assessment findings into the existing Findings module and reports into Reports, with links back to their assessment and assets.
- Keep uploaded APKs, previous reports, screenshots and other evidence associated with their tenant and session.
- Exclude the Burp/browser extension from this handoff and implementation scope.

## Proposed integration architecture

```mermaid
flowchart TD
    User[Authenticated user] --> Console[Existing SynapDome console]
    Console --> API[SynapDome backend: tenant and role authorization]
    API --> Sessions[Assessment and session service]
    Sessions --> Worker[Isolated assessment worker]
    Worker --> Tools[Approved scanners and Android runtime]
    Worker --> Artifacts[Tenant and session artifact storage]
    Sessions --> Events[Authorized progress and emulator streams]
    Events --> Console
    Artifacts --> Ingest[Findings and report ingestion]
    Ingest --> Modules[Existing Assets, Findings and Reports modules]
```

The diagram is a target design, not a statement of current isolation. Embedding the UI alone does not provide authorization or worker isolation.

## Authentication and ownership

- Reuse the console's identity provider and sign-in flow. The backend must validate identity, tenant membership and role; it must not trust a tenant ID supplied by chat or the browser alone.
- Authorize every assessment, session, artifact, report, tool action and streaming connection against its owner and organization.
- Connect emulator streams through authenticated, authorized routes. Do not expose ADB, Frida or worker management endpoints directly to customers.
- Do not put long-lived service credentials into iframe URLs, browser storage or agent prompts.
- Decide with the frontend team whether to integrate components directly or use a protected embedded route. Document origin, cookie and streaming requirements for the chosen approach.

## Data contracts to agree with the console team

These are required contract topics, not existing endpoint or field names:

| Area | Information and behaviour to agree |
| --- | --- |
| Assessment | Tenant, creator, asset references, approved targets, assessment type, lifecycle and cancellation |
| Session | Assessment reference, display name, server-generated identifier, progress and archive/delete behaviour |
| Findings | Stable identifiers, asset mapping, severity, evidence references, deduplication and update behaviour |
| Reports | Assessment reference, completion state, report version and authorized download |
| Artifacts | Tenant/session ownership, safe filenames, content type, size limits, retention and access checks |
| Streams | Session authorization, reconnect behaviour, expiry, cancellation and emulator interaction permissions |

Recommended report format: keep `report.md` for readable output and a versioned `report.json` for reliable ingestion. Store images separately under `evidence/`, referenced using relative artifact paths or authorized artifact IDs. The backend should resolve access; reports should not expose host filesystem paths.

## Execution and storage boundaries

- Use separate, disposable execution environments for assessments. Restrict their network access to approved targets and necessary services.
- Prevent access to the console host, other tenants, management networks and cloud instance credentials.
- Keep platform credentials outside assessment workers; supply narrowly scoped, temporary credentials only when required.
- Enforce tenant/session storage boundaries in trusted backend code and the execution environment. A fixed working directory such as `/home/ubuntu` is not a security boundary against shell commands.
- Provide resource limits, audit records outside workers, cancellation and an operator kill switch.
- Preserve existing artifacts when changing storage or lifecycle behaviour. Explicitly document whether deletion removes session records, artifacts or both, and define retention.

## Developer deliverables

1. Confirm the console frontend/backend repositories and map the existing authentication, Assets, Findings and Reports models.
2. Produce concrete API and event schemas, including authorization checks, error handling and findings ingestion.
3. Implement an assessment-to-session flow inside the console, preserving the Linux mobile experience.
4. Document deployment configuration, private service connectivity, artifact storage and emulator streaming without including secrets.
5. Provide migration and rollback steps and a checklist distinguishing implemented, tested and outstanding items.

## Acceptance checks

- A signed-in, authorized user can create an assessment and open its session inside the console.
- Another tenant cannot read, change or stream that assessment, including by substituting identifiers or artifact paths.
- Findings map to the correct existing assets; repeated ingestion does not create duplicates.
- Reports and images appear in the existing modules and remain access-controlled.
- A mobile session shows an interactive emulator; ADB and Frida remain private.
- Cancellation stops the associated work; reconnecting does not create duplicate jobs.
- Malicious prompts cannot read host secrets, access another tenant or reach management networks.
- Sign-out or revoked access prevents subsequent API and streaming access according to a documented expiry/revocation policy.

## Existing implementation references

- [Repository](https://github.com/Ifex370/redteam-agent-node)
- [Red team architecture](redteam-architecture.md)
- [Deployment instructions](redteam-deployment.md)
- [Scanner inventory](redteam-scanners.md)
- [Session storage](session-storage.md)

These references contain the existing implementation context. This handoff defines how that work should fit into the main console; it does not claim that every target capability is already available.
