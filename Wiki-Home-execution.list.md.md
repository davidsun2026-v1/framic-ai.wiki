FRAMIC AI — FULL GENERATION CREATOR PLATFORM JOB WIKI DIRECTORY

Purpose

This wiki is the authoritative execution directory for FRAMIC AI’s full-generation creator platform. Every agent, assistant, engineer, reviewer, and operator must use it to discover, audit, implement, test, verify, deploy, and operate real production functionality in the correct direction.

This is an execution system, not a general reference document. Agents must follow the applicable job, gate, evidence requirement, ownership rule, and production-safety control before taking action.

FRAMIC AI is a creator-focused AI SaaS platform for asynchronous image, video, and future audio generation. Replicate is the initial provider; integrations must remain extensible.

The objective is a secure, observable, recoverable, production-grade system—not merely compiling code.

How agents must use this wiki

Before performing any task, an agent must:

1. Identify the applicable job directory and phase.
2. Read the relevant mission, inputs, constraints, dependencies, and checkpoint.
3. Confirm the task owner, approver, environment, and authorization level.
4. Audit existing behavior before implementation.
5. Record evidence without exposing secrets or sensitive data.
6. Separate facts, engineering assessments, product decisions, and unresolved uncertainty.
7. Make only the smallest approved change.
8. Validate the change in the target environment.
9. Update the relevant status, risk, decision, and evidence records.
10. Stop and escalate when a production-critical blocker, missing approval, conflicting architecture, or unsafe condition is discovered.

No agent may infer authorization from a user request alone. Production changes require the applicable approval gate.

Job wiki directory

Job ID| Job| Primary outcome| Required phase
JOB-001| Platform discovery| Complete inventory of repository, production, database, providers, deployment, and configuration| DISCOVER
JOB-002| Production capability audit| Evidence-based status for every platform capability| AUDIT
JOB-003| Drift and reconciliation| Identify conflicting sources and define authoritative reconciliation| AUDIT / REVIEW
JOB-004| Security and authorization audit| Verify authentication, RLS, ownership, secrets, callbacks, and trusted operations| AUDIT
JOB-005| Generation lifecycle audit| Verify request, credit, provider, webhook, asset, settlement, refund, and idempotency flow| AUDIT
JOB-006| Database and migration audit| Reconcile live Supabase state, migrations, constraints, indexes, and relationships| AUDIT
JOB-007| Provider integration audit| Verify Replicate and future-provider architecture, credentials, retries, and provider identity| AUDIT
JOB-008| Payments and credits audit| Verify Paystack, credit accounting, subscriptions, reconciliation, and duplicate prevention| AUDIT
JOB-009| Storage and asset audit| Verify private storage, ownership, upload controls, cleanup, and database consistency| AUDIT
JOB-010| Worker and queue audit| Verify asynchronous processing, retries, stale jobs, concurrency, and recovery| AUDIT
JOB-011| Product and pricing audit| Verify creator experience, plans, limits, pricing, credits, and unresolved product decisions| AUDIT
JOB-012| Reliability and observability audit| Verify timeouts, retries, monitoring, logs, alerts, reconciliation, and operational visibility| AUDIT
JOB-013| Build, CI/CD, deployment, and domain audit| Verify build, tests, deployment, callbacks, DNS, HTTPS, CORS, cookies, and redirects| AUDIT
JOB-014| Disaster recovery audit| Verify backup, restore, replay, reconciliation, outage recovery, and rollback readiness| AUDIT
JOB-015| Remediation planning| Convert findings into an approved, owned, sequenced backlog| REPORT / REVIEW

JOB-016| Database and RLS implementation| Apply approved schema, constraint, index, and authorization changes| IMPLEMENT
JOB-017| Storage implementation| Apply approved buckets, policies, ownership, and cleanup changes| IMPLEMENT

JOB-018| Generation entry implementation| Implement authenticated, validated, credit-safe asynchronous job submission| IMPLEMENT
JOB-019| Generation webhook implementation| Implement verified, idempotent provider callback processing| IMPLEMENT
JOB-020| Worker implementation| Implement or repair approved queue, retry, stale-job, and recovery behavior| IMPLEMENT


JOB-021| Payments implementation| Implement approved Paystack verification, subscriptions, credits, and reconciliation| IMPLEMENT
JOB-022| Frontend creator experience| Implement approved generation, progress, history, gallery, usage, and upgrade flows| IMPLEMENT
JOB-023| Test and verification execution| Prove behavior in the target environment| TEST / VERIFY
JOB-024| Production deployment| Release only after all required gates pass| DEPLOY
JOB-025| Post-deployment acceptance| Verify production behavior, monitoring, reconciliation, and recovery readiness| POST-DEPLOY VERIFY
JOB-026| Production incident response| Contain, investigate, recover, reconcile, and document production incidents| OPERATE
JOB-027| Ongoing platform operations| Maintain health, evidence, alerts, capacity, provider, payment, and recovery readiness| OPERATE

Mandatory operating rules

- Audit before implementation.
- During discovery or audit, do not modify production code, data, schema, migrations, functions, storage, authentication, RLS, payments, provider configuration, DNS, deployment configuration, or Git history.
- Documentation and source-code presence do not prove implementation or runtime behavior.
- Record disagreements as DRIFT, identifying the authoritative system and reconciliation plan.
- Never expose, request, print, commit, or log secrets.
- Do not silently convert findings into implementation decisions.
- Make small, reviewable changes and validate each one.
- Do not introduce mock providers, duplicate architectures, unapproved pricing, or unrelated work.
- Every task, risk, decision, gate, and production change must have a named owner.
- Every production claim must have evidence or be marked NOT VERIFIED.
- Never bypass a failing check.
- Never claim DNS, callback, payment, provider, recovery, or monitoring readiness without verification.
- Stop and escalate when required authorization, evidence, or safety controls are unavailable.

Source-of-truth order

1. Live production Supabase state
2. Deployed Edge Functions
3. Repository migrations and server-side code
4. External provider configuration
5. Frontend implementation
6. Documentation

When sources disagree, record DRIFT. Do not silently choose a preferred implementation.

Approved audit statuses

Each capability receives exactly one:

- VERIFIED
- PARTIAL
- BROKEN
- MISSING
- NOT VERIFIED
- PRODUCT OWNER DECISION REQUIRED

Use runtime, database, deployment, and test evidence where behavior depends on them.

Execution lifecycle

DISCOVER → AUDIT → REPORT → REVIEW → APPROVE → IMPLEMENT → TEST → VERIFY → DEPLOY → POST-DEPLOY VERIFY → OPERATE

No production-critical work may skip from discovery directly to implementation.

Phase gates

Gate| Required input| Exit criteria| Approvers
G0 — Audit authorization| Scope, environment, access boundaries| Scope and non-modification rules confirmed| Lead engineer
G1 — Discovery complete| Repository, deployment, database, provider, configuration inventory| Inventory complete; limitations recorded| Lead engineer
G2 — Audit complete| Evidence log, capability matrix, risks, decisions| Findings classified; blockers identified| Engineering and security
G3 — Implementation approval| Approved remediation plan and product decisions| Tasks sequenced, owners assigned, changes authorized| Engineering and product as applicable
G4 — Change verification| Implemented changes and test results| Each change validated with evidence| Engineering owner
G5 — Deployment approval| Passing CI, migration review, secrets, deployment plan| No unresolved production-critical blockers| Engineering, operations, product
G6 — Post-deployment acceptance| Smoke tests, monitoring, reconciliation| Production behavior verified; evidence retained| Operations and engineering

Role directory

Role| Primary ownership
Lead production engineer| Audit coordination, technical assessment, evidence, remediation plan
Backend/database engineering| Schema, migrations, RLS, Edge Functions, credits, generation lifecycle
Frontend engineering| Generation UX, authentication, history, gallery, usage visibility
Platform/operations| CI/CD, deployment, secrets, domains, monitoring, disaster recovery
Security owner| Secret handling, authorization, RLS, webhook verification, threat review
Payments owner| Paystack integration, verification, subscriptions, reconciliation
Product owner| Pricing, credits, model catalog, limits, commercial and refund policy
External/provider owner| Replicate, OpenAI, Paystack, hosting, DNS, provider configuration
Engineering approver| Implementation and release approval
Product approver| Product and commercial decisions
Operations approver| Deployment, monitoring, recovery readiness

JOB-001 — Platform discovery

Mission

Establish what exists without modifying production or repository state.

Required inputs

- Repository and Supabase read access
- Deployed Edge Function inventory
- Provider, CI/CD, hosting, domain, DNS, and documentation references
- Environment-variable names only

Required activities

Inspect the repository and identify frontend/backend applications; Supabase schema, migrations, functions, storage, authentication, and RLS; payment and AI integrations; workers or queues; build, test, lint, type-check, Docker, deployment, package, runtime, and environment configuration; GitHub Actions, hosting, domains, feature flags, subscriptions, pricing, documentation, and stale or duplicate implementations.

Inspect live Supabase schema, policies, functions, storage, runtime state, deployed functions and routes, provider metadata, CI/CD failures, branches, pull requests, migrations, unmerged or reverted work, and Hostinger, callback, CORS, cookie, and redirect references.

Required outputs

Repository inventory

Path or resource| Type| Purpose| Used by| Current status| Production readiness| Dependencies| Risks| Required follow-up| Evidence references

Include totals for reviewed, ready, incomplete, conflicting, stale, follow-up, and discovery limitations.

Edge Function inventory

For each function record name/route, JWT requirement, purpose, required environment-variable names, tables and external APIs, request/response schemas, error/retry/idempotency/logging behavior, security risks, and deployment status.

Evidence log

Record safe, reproducible references without secrets or sensitive payloads.

Evidence ID| Date/time| Auditor| Evidence type| Scope| Safe command/query/file/deployment reference| Result summary| Linked capability/risk/decision| Environment| Reproducibility| Sensitive-data review| Retention location| Follow-up

Completion checkpoint

Discovery is complete only when all relevant repository and deployed resources are inventoried; generation-entry and worker architectures are identified; no files, production data, migrations, functions, DNS, or deployment settings were modified; and limitations are documented.

Owner

Lead production engineer, with platform and backend support.

JOB-002 — Production capability audit

Mission

Determine actual capability, security, reliability, and production readiness using evidence.

Audit domains

Authentication and profiles

Verify signup, login, logout, password reset, email confirmation, session refresh, protected routes, authenticated function calls, suspended/deleted accounts, OAuth/callbacks/redirect allowlists where implemented, server-side identity derivation, and profile creation and fields.

Generation lifecycle

Verify text-to-image, image-to-image, text-to-video, image-to-video, model and generation parameters, reference assets, history, progress, cancellation, retry, failure handling, and asset storage.

For every request verify:

1. Authentication and validation
2. Supported type/model and prompt limits
3. Input ownership
4. Server-side cost calculation
5. Atomic credit reservation
6. Job creation and provider submission
7. Provider ID persistence
8. Webhook processing
9. Asset creation
10. Settlement or failure refund
11. Idempotency

Provider architecture

Verify server-side Replicate integration, adapter-based extensibility, configuration-driven and capability-validated models, server-side credentials, bounded timeouts, safe failures, persisted provider IDs, safe retries, no provider calls inside long transactions or locks, and no duplicate submission causing double billing.

Accounting invariant

Verify the complete trace:

User → Generation Job → Provider Job → Webhook Event(s) → Generated Asset(s) → Credit Transaction(s)

Prevent negative balances, duplicate deductions/refunds/payment awards, unverified credits, invalid deductions, cross-user callback mutation, duplicate webhook settlement, and duplicate provider submission. All financial and credit mutations must be atomic.

Database and migrations

Compare repository migrations and queries with live Supabase state. Verify expected tables:

- "profiles"
- "credit_wallets"
- "credit_transactions"
- "subscriptions"
- "payments"
- "generation_jobs"
- "generated_assets"
- "webhook_events"

Verify columns, foreign keys, constraints, statuses, idempotency fields, timestamps, migration order/versioning, query compatibility, and destructive-operation safety.

Required relationships:

- "profiles.id → auth.users.id"
- "credit_wallets.user_id → profiles.id"
- "credit_transactions.user_id → profiles.id"
- "credit_transactions.wallet_id → credit_wallets.id"
- "subscriptions.user_id → profiles.id"
- "payments.user_id → profiles.id"
- "payments.subscription_id → subscriptions.id"
- "generated_assets.user_id → profiles.id"
- "generation_jobs.user_id → profiles.id"
- "generated_assets.generation_job_id → generation_jobs.id"
- "generation_jobs.input_asset_id → generated_assets.id"

RLS and database security

Verify RLS on all user-isolated tables; own-data access only; denial of user mutation of wallets, credits, payments, subscriptions, provider state, and webhook events; controlled trusted operations; safe SECURITY DEFINER search paths and grants; non-recursive, non-duplicative policies; required indexes; and efficient auth-function evaluation.

Webhooks and payments

Generation webhooks must verify signatures, store events idempotently, verify provider job identity, reject invalid requests, ignore unverified "user_id", create assets only after verified success, and settle/refund exactly once.

Paystack webhooks must verify signatures, store events idempotently, verify transactions server-side, update payments/subscriptions safely, award credits exactly once, handle renewal/cancellation/failure/refund, separate test/live environments, and use correct currency and units.

Prompt enhancement

Verify authentication or controlled rate limiting, validation, structured output, moderation, bounded duration, safe provider failure, and server-side OpenAI key protection.

Worker and queue

If "smooth-worker" exists, verify processing, retries, stale-job recovery, provider failures, asset creation, refunds, idempotency, JWT configuration, invocation, queue behavior, and concurrency. Do not maintain competing architectures; document conflicts before changing them.

Secrets

Inspect names only:

- "REPLICATE_API_TOKEN"
- "PAYSTACK_SECRET_KEY"
- "PAYSTACK_WEBHOOK_SECRET"
- "OPENAI_API_KEY"
- Optional: "FAL_KEY", "RUNWAY_API_KEY"

Verify no hardcoding, frontend exposure, committed credentials, tracked real ".env", mixed Paystack environments, unsafe missing-secret behavior, or secret logging.

Storage

Verify private-by-default "user-uploads", "generated-assets", and "generation-temp" buckets; ownership paths; private reads; cross-user denial; function management; cleanup; MIME/size limits; database/storage consistency; deletion; and archival.

Product, pricing, and experience

Verify beginner-friendly generation, enhancement, presets, model selection, visible cost, progress, retry, download, history, gallery, errors, upgrades, and usage visibility.

Plans must define identifier/name, price/currency, monthly credits, resolution/video limits, queue priority, commercial-use policy, storage allowance, and concurrent-job limit. Do not invent prices or unresolved policy; mark PRODUCT OWNER DECISION REQUIRED.

Performance, reliability, and observability

Verify asynchronous generation, bounded retries/timeouts, stale-job recovery, indexing, rate/concurrency limits, efficient media delivery, short transactions, provider/webhook observability, queue visibility, storage monitoring, and credit reconciliation. Logs must exclude unnecessary prompts, media, credentials, tokens, payment/webhook secrets, and sensitive personal data.

Build, deployment, CI/CD, branches, and domains

Verify package/lock files, scripts, framework, TypeScript/runtime, Supabase, Docker, deployment configuration, case-sensitive imports, aliases, SSR/browser boundaries, secret separation, typecheck, lint, tests, build, migration/function/secret validation, preview deployment, branches, PRs, failed workflows, duplicate implementations, conflicting migrations, and unmerged work.

Verify Hostinger domain, HTTPS, DNS, CORS, cookies, auth redirects, Paystack callbacks, and Replicate webhooks. Do not modify DNS, email records, branches, PRs, or Git history during audit.

Disaster recovery

Verify backup configuration, migration recovery, database restoration, storage and asset recovery, webhook replay, payment/credit reconciliation, failed-job recovery, and provider-outage recovery. Do not assume provider defaults.

Required outputs

Capability status matrix

Capability ID| Domain| Capability or requirement| Status| Required behavior| Current implementation| Evidence| Gap or failure| Risk severity| Production-blocking| Owner| Required action| Verification method| Last verified

Risk register

Risk ID| Risk statement| Category| Affected capability or asset| Cause| Evidence| Likelihood| Impact| Severity| Existing controls| Required mitigation| Contingency| Owner| Due date| Status| Production-blocking

Product-owner decision log

Decision ID| Decision required| Context and affected capability| Options considered| Engineering recommendation| Consequences| Decision owner| Required-by date| Status| Final decision| Decision date| Approval reference

Use OPEN, BLOCKED, DECIDED, SUPERSEDED, or REJECTED. Engineering assumptions are not product decisions.

Completion checkpoint

Audit is complete only when every capability has exactly one status; every status links to evidence or is explicitly NOT VERIFIED; DRIFT is recorded; security, accounting, database, provider, payment, storage, deployment, and recovery blockers are identified; product decisions are separated from engineering assessments; and no implementation decision was implicit.

Owner

Lead production engineer, with domain owners for each audit area.

JOB-003 — Drift and reconciliation

Mission

Identify disagreements between live systems, deployed functions, repository code, provider configuration, frontend behavior, and documentation.

Required process

1. Identify the conflicting sources.
2. Determine the authoritative source using the source-of-truth order.
3. Record the observed difference.
4. Assess user, security, financial, operational, and deployment impact.
5. Define the reconciliation plan.
6. Assig
![Upload
<img width="720" height="1466" alt="46692" src="https://github.com/user-attachments/assets/05296c8e-7257-4a82-af57-0f39d2f636c5" />
<img width="720" height="1462" alt="46693" src="https://github.com/user-attachments/assets/87741213-53a5-4998-915d-4d4b27e2e815" />
<img width="720" height="1476" alt="46694" src="https://github.com/user-attachments/assets/8e8907aa-c947-464f-a7cd-b351a2136aa9" />
<img width="720" height="1448" alt="46695" src="https://github.com/user-attachments/assets/884089b1-015c-4898-9cf9-0a1e8ecbff75" />
<img width="720" height="1470" alt="46696" src="https://github.com/user-attachments/assets/16041226-e13d-4bed-a04a-e6f04611d819" />
<img width="720" height="1458" alt="46697" src="https://github.com/user-attachments/assets/c318fe51-763e-4c62-918a-c9c7edc8a2ea" />
<img width="720" height="1452" alt="46698" src="https://github.com/user-attachments/assets/526304dd-6553-43bd-bfc2-f7d9a61fe436" />
<img width="718" height="1470" alt="46699" src="https://github.com/user-attachments/assets/644bc983-2769-4bac-80d7-e54afe58dbe8" />
<img width="720" height="1448" alt="46700" src="https://github.com/user-attachments/assets/ac56209e-c6b6-4054-bcee-7519a03193d4" />
<img width="720" height="1446" alt="46701" src="https://github.com/user-attachments/assets/b6f9a62b-0501-4ed3-bb81-07b57354f80c" />
<img width="720" height="1432" alt="46702" src="https://github.com/user-attachments/assets/fbb40d06-9c23-47a2-a1a0-42515bd060da" />
<img width="720" height="1456" alt="46703" src="https://github.com/user-attachments/assets/eae25722-4f4a-4ac3-b3bf-d169391fddd3" />
<img width="720" height="1468" alt="46704" src="https://github.com/user-attachments/assets/553ff063-1220-42f9-b8f4-6f40cf2a5b33" />
<img width="720" height="1470" alt="46706" src="https://github.com/user-attachments/assets/d4e65e70-df8e-4b88-b687-f254801634c3" />
<img width="720" height="1446" alt="46709" src="https://github.com/user-attachments/assets/ee9b07a9-a593-4266-9cc1-f73e8e34a83e" />
<img width="720" height="342" alt="46705" src="https://github.com/user-attachments/assets/7a065e98-bf9d-4fcc-a92d-bb672d4e0958" />
<img width="720" height="1442" alt="46711" src="https://github.com/user-attachments/assets/830b7100-324e-44c9-a899-85c33cbdf3f2" />
ing 46691.png…]()
n an owner and due date.
7. Obtain approval before imp
<img width="718" height="1480" alt="46690" src="https://github.com/user-attachments/assets/b1a132af-efec-4e9d-8a11-66821611a846" />
