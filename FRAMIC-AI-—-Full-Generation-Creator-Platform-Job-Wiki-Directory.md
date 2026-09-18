 FRAMIC AI — FULL GENERATION CREATOR PLATFORM JOB WIKI DIRECTORY
Purpose
This wiki is the authoritative execution directory for FRAMIC AI’s full-generation creator platform.
Every agent, assistant, engineer, reviewer, and operator must use it to discover, audit, implement, test, verify, deploy, and operate real production functionality in the correct direction.
This is an execution system, not a general reference document.
Agents must follow the applicable job, gate, evidence requirement, ownership rule, and production-safety control before taking action.
FRAMIC AI is a creator-focused AI SaaS platform for asynchronous image, video, and future audio generation.
Replicate is the initial AI provider. Provider integrations must remain extensible.
The objective is a secure, observable, recoverable, production-grade system — not merely compiling code.
---
HOW AGENTS MUST USE THIS WIKI
Before performing any task, an agent must:
Identify the applicable job directory and phase.
Read the relevant mission, inputs, constraints, dependencies, and checkpoint.
Confirm the task owner, approver, environment, and authorization level.
Audit existing behavior before implementation.
Record evidence without exposing secrets or sensitive data.
Separate facts, engineering assessments, product decisions, and unresolved uncertainty.
Make only the smallest approved change.
Validate the change in the target environment.
Update the relevant status, risk, decision, and evidence records.
Stop and escalate when a production-critical blocker, missing approval, conflicting architecture, or unsafe condition is discovered.
No agent may infer authorization from a user request alone.
Production changes require the applicable approval gate.
---
JOB WIKI DIRECTORY
JOB-001 — Platform Discovery
Outcome: Complete inventory of repository, production, database, providers, deployment, and configuration.
Phase: DISCOVER
JOB-002 — Production Capability Audit
Outcome: Evidence-based status for every platform capability.
Phase: AUDIT
JOB-003 — Drift and Reconciliation
Outcome: Identify conflicting sources and define authoritative reconciliation.
Phase: AUDIT / REVIEW
JOB-004 — Security and Authorization Audit
Outcome: Verify authentication, RLS, ownership, secrets, callbacks, and trusted operations.
Phase: AUDIT
JOB-005 — Generation Lifecycle Audit
Outcome: Verify request, credit, provider, webhook, asset, settlement, refund, and idempotency flow.
Phase: AUDIT
JOB-006 — Database and Migration Audit
Outcome: Reconcile live Supabase state, migrations, constraints, indexes, and relationships.
Phase: AUDIT
JOB-007 — Provider Integration Audit
Outcome: Verify Replicate and future-provider architecture, credentials, retries, and provider identity.
Phase: AUDIT
JOB-008 — Payments and Credits Audit
Outcome: Verify Paystack, credit accounting, subscriptions, reconciliation, and duplicate prevention.
Phase: AUDIT
JOB-009 — Storage and Asset Audit
Outcome: Verify private storage, ownership, upload controls, cleanup, and database consistency.
Phase: AUDIT
JOB-010 — Worker and Queue Audit
Outcome: Verify asynchronous processing, retries, stale jobs, concurrency, and recovery.
Phase: AUDIT
JOB-011 — Product and Pricing Audit
Outcome: Verify creator experience, plans, limits, pricing, credits, and unresolved product decisions.
Phase: AUDIT
JOB-012 — Reliability and Observability Audit
Outcome: Verify timeouts, retries, monitoring, logs, alerts, reconciliation, and operational visibility.
Phase: AUDIT
JOB-013 — Build, CI/CD, Deployment, and Domain Audit
Outcome: Verify build, tests, deployment, callbacks, DNS, HTTPS, CORS, cookies, and redirects.
Phase: AUDIT
JOB-014 — Disaster Recovery Audit
Outcome: Verify backup, restore, replay, reconciliation, outage recovery, and rollback readiness.
Phase: AUDIT
JOB-015 — Remediation Planning
Outcome: Convert findings into an approved, owned, sequenced backlog.
Phase: REPORT / REVIEW
JOB-016 — Database and RLS Implementation
Outcome: Apply approved schema, constraint, index, and authorization changes.
Phase: IMPLEMENT
JOB-017 — Storage Implementation
Outcome: Apply approved buckets, policies, ownership, and cleanup changes.
Phase: IMPLEMENT
JOB-018 — Generation Entry Implementation
Outcome: Implement authenticated, validated, credit-safe asynchronous job submission.
Phase: IMPLEMENT
JOB-019 — Generation Webhook Implementation
Outcome: Implement verified, idempotent provider callback processing.
Phase: IMPLEMENT
JOB-020 — Worker Implementation
Outcome: Implement or repair approved queue, retry, stale-job, and recovery behavior.
Phase: IMPLEMENT
JOB-021 — Payments Implementation
Outcome: Implement approved Paystack verification, subscriptions, credits, and reconciliation.
Phase: IMPLEMENT
JOB-022 — Frontend Creator Experience
Outcome: Implement approved generation, progress, history, gallery, usage, and upgrade flows.
Phase: IMPLEMENT
JOB-023 — Test and Verification Execution
Outcome: Prove behavior in the target environment.
Phase: TEST / VERIFY
JOB-024 — Production Deployment
Outcome: Release only after all required gates pass.
Phase: DEPLOY
JOB-025 — Post-Deployment Acceptance
Outcome: Verify production behavior, monitoring, reconciliation, and recovery readiness.
Phase: POST-DEPLOY VERIFY
JOB-026 — Production Incident Response
Outcome: Contain, investigate, recover, reconcile, and document production incidents.
Phase: OPERATE
JOB-027 — Ongoing Platform Operations
Outcome: Maintain health, evidence, alerts, capacity, provider, payment, and recovery readiness.
Phase: OPERATE
---
MANDATORY OPERATING RULES
Audit before implementation.
During discovery or audit, do not modify production code, data, schema, migrations, functions, storage, authentication, RLS, payments, provider configuration, DNS, deployment configuration, or Git history.
Documentation and source-code presence do not prove implementation or runtime behavior.
Record disagreements as DRIFT, identifying the authoritative system and reconciliation plan.
Never expose, request, print, commit, or log secrets.
Do not silently convert findings into implementation decisions.
Make small, reviewable changes and validate each one.
Do not introduce mock providers, duplicate architectures, unapproved pricing, or unrelated work.
Every task, risk, decision, and production change must have a named owner.
Every production claim must have evidence or be marked NOT VERIFIED.
Never bypass a failing check.
Never claim DNS, callback, payment, provider, recovery, or monitoring readiness without verification.
Stop and escalate when required authorization, evidence, or safety controls are unavailable.
---
SOURCE OF TRUTH
When documentation, frontend code, backend code, migrations, and deployed infrastructure disagree, do not assume the documentation is correct.
Use this source-of-truth order:
Live production Supabase state
Deployed Edge Functions
Repository migrations and server-side code
External provider configuration
Frontend implementation
Documentation
When sources disagree:
Record the disagreement as DRIFT.
Do not silently choose a preferred implementation.
Determine the authoritative system and document the reconciliation plan.
---
APPROVED AUDIT STATUSES
Every capability receives exactly one status:
VERIFIED
Evidence confirms the capability exists and satisfies the required behavior.
PARTIAL
Implementation exists but one or more requirements remain incomplete.
BROKEN
Implementation exists but does not satisfy the required behavior.
MISSING
Required implementation does not exist.
NOT VERIFIED
Evidence required to establish the state is unavailable.
PRODUCT OWNER DECISION REQUIRED
Implementation depends on an unresolved product, commercial, or policy decision.
Never mark an item VERIFIED solely because:
Documentation describes it.
A database migration exists.
A frontend component exists.
An Edge Function exists.
Use runtime, database, deployment, and test evidence where required.
---
EXECUTION LIFECYCLE
DISCOVER
→
AUDIT
→
REPORT
→
REVIEW
→
APPROVE
→
IMPLEMENT
→
TEST
→
VERIFY
→
DEPLOY
→
POST-DEPLOY VERIFY
→
OPERATE
No production-critical work may skip directly from discovery to implementation.
---
PHASE GATES
G0 — Audit Authorization
Required:
Scope
Environment
Access boundaries
Non-modification rules
Exit criteria:
Scope and safety boundaries confirmed.
---
G1 — Discovery Complete
Required:
Repository inventory
Production inventory
Database inventory
Provider inventory
Configuration inventory
Exit criteria:
Inventory complete and limitations recorded.
---
G2 — Audit Complete
Required:
Evidence log
Capability matrix
Risks
Product decisions
DRIFT findings
Exit criteria:
Findings classified and blockers identified.
---
G3 — Implementation Approval
Required:
Approved remediation plan
Product decisions
Owners
Dependencies
Verification requirements
Exit criteria:
Implementation authorized.
---
G4 — Change Verification
Required:
Implemented changes
Test results
Runtime evidence
Exit criteria:
Each change validated.
---
G5 — Deployment Approval
Required:
Passing CI
Migration review
Required secrets
Deployment plan
Monitoring
Recovery plan
Exit criteria:
No unresolved production-critical blockers.
---
G6 — Post-Deployment Acceptance
Required:
Smoke tests
Monitoring checks
Reconciliation
Production evidence
Exit criteria:
Production behavior verified.
---
ROLE DIRECTORY
Lead Production Engineer
Owns:
Audit coordination
Technical assessment
Evidence
Remediation plan
Backend / Database Engineering
Owns:
Schema
Migrations
RLS
Edge Functions
Credits
Generation lifecycle
Frontend Engineering
Owns:
Generation UX
Authentication
History
Gallery
Usage visibility
Platform / Operations
Owns:
CI/CD
Deployment
Secrets
Domains
Monitoring
Disaster recovery
Security Owner
Owns:
Secret handling
Authorization
RLS
Webhook verification
Security review
Payments Owner
Owns:
Paystack
Payment verification
Subscriptions
Credit reconciliation
Product Owner
Owns:
Pricing
Credits
Model catalog
Limits
Commercial policy
Refund policy
Engineering Approver
Owns:
Implementation and release approval.
Product Approver
Owns:
Product and commercial decisions.
Operations Approver
Owns:
Deployment, monitoring, and recovery readiness.
---
JOB-001 — PLATFORM DISCOVERY
Mission
Establish what exists without modifying production or repository state.
Required inspection
Inspect:
Frontend
Backend
Supabase
Database migrations
Edge Functions
Storage
Authentication
RLS
Payments
AI providers
Workers
Queues
Docker
Deployment
Build
Test
Lint
TypeScript
Package manager
Lock files
Environment templates
GitHub Actions
Hosting
Domain configuration
Documentation
Feature flags
Pricing
Subscriptions
Also inspect:
Live Supabase state
Deployed functions
Provider metadata
CI/CD failures
Branches
Pull requests
Migration conflicts
Unmerged work
Hostinger/domain references
Callback URLs
CORS
Cookies
Redirects
Required output
Create a repository and production inventory containing:
Path/resource
Purpose
Used or unused
Current status
Production readiness
Dependencies
Risks
Required follow-up
Evidence reference
Completion checkpoint
Discovery is complete only when all relevant resources are inventoried and limitations are documented.
No production or repository modifications are permitted during discovery.
---
JOB-002 — PRODUCTION CAPABILITY AUDIT
Authentication
Verify:
Signup
Login
Logout
Password reset
Email confirmation
Session refresh
Protected routes
Authenticated Edge Function calls
Suspended accounts
Deleted accounts
OAuth if implemented
OAuth callbacks
Redirect allowlists
Account linking
Duplicate-account prevention
Never trust client-provided identity.
---
USER PROFILE AUDIT
Verify:
Profile creation after signup
Display name
Avatar
Language
Timezone
Onboarding status
Account status
---
AI GENERATION AUDIT
Verify:
Text-to-image
Image-to-image
Text-to-video
Image-to-video
Model selection
Aspect ratio
Resolution
Duration
Seed
Negative prompt
Reference image
Generation history
Job progress
Job cancellation
Retry
Failed-generation handling
Output asset storage
Every generation request must verify:
Authentication
Input validation
Generation type
Model
Parameters
Prompt limits
Input asset ownership
Server-side cost calculation
Atomic credit reservation
Job creation
Provider submission
Provider ID persistence
Webhook processing
Asset creation
Credit settlement
Failure refund
Idempotency
---
PROVIDER ARCHITECTURE
Replicate is the initial production AI provider.
Do not create fake providers or mock production provider behavior.
Do not hardcode provider logic into frontend components.
Use a server-side provider routing/adapter architecture.
Model identifiers must be configuration-driven and validated against supported provider capabilities.
Provider credentials must remain server-side.
Provider calls must:
Use bounded timeouts.
Fail safely.
Persist provider job identifiers.
Support safe retries.
Prevent duplicate submission.
Avoid long-running database transactions.
Never occur while holding database locks.
---
GENERATION ACCOUNTING INVARIANT
Every generation must be traceable through:
User
→
Generation Job
→
Provider Job
→
Webhook Event(s)
→
Generated Asset(s)
→
Credit Transaction(s)
The system must prevent:
Negative balances
Duplicate deductions
Duplicate refunds
Double payment awards
Credits without verified payment
Deductions without a valid generation job
Cross-user provider callbacks
Duplicate webhook settlement
Duplicate provider submission
Credit and financial mutations must be atomic.
External provider requests must not occur while database locks are held.
---
DATABASE AUDIT
Expected application tables:
profiles
credit_wallets
credit_transactions
subscriptions
payments
generation_jobs
generated_assets
webhook_events
These are target architecture requirements, not proof that the tables currently exist.
Never create, rename, drop, or alter production tables solely because they appear here.
Verify:
Tables
Columns
Foreign keys
Constraints
Status values
Idempotency fields
Timestamps
Indexes
Migration order
Migration safety
Query compatibility
RLS
Grants
Required relationships:
profiles.id → auth.users.id
credit_wallets.user_id → profiles.id
credit_transactions.user_id → profiles.id
credit_transactions.wallet_id → credit_wallets.id
subscriptions.user_id → profiles.id
payments.user_id → profiles.id
payments.subscription_id → subscriptions.id
generated_assets.user_id → profiles.id
generation_jobs.user_id → profiles.id
generated_assets.generation_job_id → generation_jobs.id
generation_jobs.input_asset_id → generated_assets.id
---
RLS AND DATABASE SECURITY
Verify:
RLS is enabled.
Users can read only their own data.
Users cannot access another user's data.
Users cannot directly mutate wallet balances.
Users cannot directly create credit transactions.
Users cannot directly change payment status.
Users cannot directly change subscription status.
Users cannot directly change provider job status.
Users cannot directly insert webhook events.
Audit:
SECURITY DEFINER functions
Search-path safety
Function grants
Recursive policies
Duplicate policies
Auth-function evaluation
Foreign-key indexes
user_id indexes
status indexes
provider_job_id indexes
idempotency_key indexes
Timestamp indexes
---
EDGE FUNCTION AUDIT
Inspect every existing Edge Function.
Document:
Function name
Route
JWT requirement
Purpose
Required environment-variable names
Tables accessed
External APIs
Request schema
Response schema
Error behavior
Retry behavior
Idempotency
Logging
Security risks
Deployment status
Identify the existing generation-entry function before renaming or replacing anything.
---
REQUIRED GENERATION ENTRY CONTRACT
The generation-entry function must:
Require authentication.
Validate requests.
Validate generation type.
Validate supported model.
Validate prompts.
Validate parameters.
Verify input asset ownership.
Calculate cost server-side.
Reserve credits atomically.
Create generation_jobs.
Submit to the selected provider.
Save provider_job_id.
Return safe job information.
Generation must be asynchronous.
The request must not wait for the complete AI generation.
---
GENERATION WEBHOOK CONTRACT
The generation webhook must:
Verify provider signatures.
Reject invalid signatures.
Store events idempotently.
Ignore duplicate events safely.
Verify provider job identity.
Update only the correct generation job.
Never trust user_id from an unverified payload.
Create assets only after verified success.
Settle credits after verified success.
Refund credits after permanent failure.
Never expose provider secrets.
---
PAYSTACK WEBHOOK CONTRACT
The Paystack webhook must:
Verify Paystack signatures.
Store webhook events idempotently.
Verify transactions server-side.
Update payments safely.
Award credits only once.
Update subscriptions safely.
Handle successful payments.
Handle failed payments.
Handle renewals.
Handle cancellations.
Handle refunds.
Separate test and live environments.
---
PROMPT ENHANCEMENT
Verify enhance-prompt.
It must:
Require authentication or controlled rate limiting.
Validate prompts.
Return structured output.
Apply moderation.
Avoid unnecessary prompt storage.
Use bounded request duration.
Handle provider failures safely.
Keep OpenAI credentials server-side.
---
WORKER / QUEUE AUDIT
If smooth-worker exists, verify:
Generation processing
Queue behavior
Retry behavior
Stale-job recovery
Provider failure handling
Asset creation
Credit refunds
Idempotency
JWT configuration
Invocation method
Concurrency
Do not maintain two competing generation architectures.
---
SECRET CONTRACT
Inspect environment-variable names only.
Required initial secrets:
REPLICATE_API_TOKEN
PAYSTACK_SECRET_KEY
PAYSTACK_WEBHOOK_SECRET
OPENAI_API_KEY
Optional:
FAL_KEY
RUNWAY_API_KEY
Verify:
No hardcoded secrets
No frontend exposure
No committed credentials
No tracked real .env
No secret logging
Development/production separation
Paystack test/live separation
Safe missing-secret behavior
Never display secret values.
---
STORAGE AUDIT
Expected buckets:
user-uploads
generated-assets
generation-temp
Generated content must remain private by default.
Verify:
User-specific paths
Ownership
Private reads
Cross-user denial
Edge Function management
MIME restrictions
File-size limits
Temporary-file cleanup
Database/storage consistency
Deletion
Archival
Asset recovery
Do not make generated assets public by default.
---
SUBSCRIPTION AND PRICING AUDIT
Plans must use one authoritative configuration.
Each plan must define:
Plan identifier
Display name
Monthly price
Currency
Monthly credits
Maximum resolution
Maximum video duration
Queue priority
Commercial-use policy
Storage allowance
Concurrent-job limit
Plans:
Starter
creator 
Pro
Business
Do not invent production prices.
If pricing is not approved:
PRODUCT OWNER DECISION REQUIRED
Verify:
Frontend/backend pricing consistency
Paystack plan identifiers
Server-controlled credits
Server-controlled subscription state
Verified renewal dates
Cancellation behavior
Failed-payment behavior
Currency
Amount units such as NGN kobo
---
PRODUCT EXPERIENCE AUDIT
Verify:
Simple prompt entry
Prompt enhancement
Recommended styles
Beginner presets
Clear model selection
Credit cost before generation
Generation progress
Retry
Download
History
Gallery
Helpful errors
Upgrade path
Usage visibility
Do not claim FRAMIC AI is “better than Kling AI” unless supported by measurable product evidence.
---
PERFORMANCE AND RELIABILITY AUDIT
Verify:
Asynchronous generation
Bounded retries
Bounded provider timeouts
Stale-job recovery
Database indexes
Rate limiting
Generation concurrency limits
Efficient media delivery
Short database transactions
Provider monitoring
Webhook monitoring
Queue monitoring
Storage monitoring
Credit reconciliation
Payment reconciliation
External provider calls must never occur while database locks are held.
---
OBSERVABILITY AUDIT
Verify visibility into:
Generation failures
Provider failures
Provider latency
Webhook failures
Invalid webhook signatures
Credit reservation failures
Credit settlement failures
Credit refund failures
Payment failures
Queue backlog
Stale jobs
Storage failures
Authentication failures
Deployment failures
Logs must not expose:
API keys
Tokens
Passwords
Payment secrets
Webhook secrets
Sensitive personal information
Unnecessary prompts
Uploaded media
Generated media
---
BUILD AND DEPLOYMENT AUDIT
Inspect:
package.json
Lock file
Build scripts
Test scripts
Lint scripts
Type-check scripts
Framework configuration
TypeScript configuration
Environment declarations
Supabase configuration
Migration configuration
Edge Function configuration
Storage configuration
Docker configuration
Deployment configuration
Node version
Deno version
Package-manager version
Verify:
Case-sensitive imports
Missing assets
Missing public files
Path aliases
Browser APIs during SSR
Server-only secrets
Dependency compatibility
Run:
Typecheck
Lint
Tests
Build
Never bypass failing checks.
---
GITHUB AUDIT
Inspect:
Default branch
Production branch
Development branch
Feature branches
Stale branches
Open PRs
Closed PRs
Failed PRs
Failed workflows
Unmerged commits
Reverted commits
Conflicting migrations
Duplicate implementations
Do not:
Delete branches
Rewrite history
Force-push
Reset
Clean working trees
Merge automatically
Close PRs automatically
---
RECOMMENDED PR SEQUENCE
PR 1 — Database and RLS
PR 2 — Storage buckets and policies
PR 3 — Generation entry function
PR 4 — Generation webhook and worker
PR 5 — Paystack billing and webhook
PR 6 — Frontend generation flow
PR 7 — Production deployment configuration
PR 8 — Tests and monitoring
If repository evidence requires a different order, document why before changing the sequence.
---
CI/CD AUDIT
Verify CI runs:
Dependency installation
Type checking
Linting
Unit tests
Integration tests
Build
Supabase migration validation
Edge Function validation
Secret-name validation without exposing values
Preview deployment where applicable
Production deployment requires:
Passing build
Passing tests
Required migrations
Required secrets
No forbidden secret files
Approved target branch
Correct environment
Failed workflows must record:
Workflow name
Failed step
Error category
Production-blocking status
Required fix
Verification result
---
HOSTINGER AND DOMAIN AUDIT
Inspect:
Production domain
Preview domain
Supabase URL
Auth redirects
Payment callbacks
Provider webhooks
CORS
Cookies
Allowed origins
Email redirects
Prepare a checklist for:
Main application domain
Optional www redirect
Frontend hosting
Supabase API
Supabase Auth callbacks
Paystack callback
Replicate webhook
CORS
HTTPS
DNS records
A/CNAME/TXT requirements
Do not modify DNS automatically.
Do not remove or modify:
MX
SPF
DKIM
DMARC
Do not claim DNS is complete unless verified.
---
TESTING REQUIREMENTS
Authentication
Test:
Signup
Login
Logout
Password reset
Protected routes
OAuth where implemented
RLS
Test:
Own-data access
Cross-user denial
Credit mutation denial
Billing mutation denial
Provider-state mutation denial
Credits
Test:
Reservation
Settlement
Refund
Duplicate request
Concurrent generation
Insufficient balance
Negative-balance prevention
Generation
Test:
Valid request
Invalid prompt
Invalid model
Wrong asset ownership
Provider timeout
Provider failure
Successful webhook
Duplicate webhook
Cancellation
Stale-job recovery
Payments
Test:
Initialization
Verification
Duplicate webhook
Failed payment
Renewal
Cancellation
Refund
Storage
Test:
Upload
Wrong-user denial
Invalid MIME
Oversized file
Generated asset retrieval
---
DISASTER RECOVERY AUDIT
Verify:
Supabase backups
Database restoration
Migration recovery
Storage recovery
Generated-asset recovery
Webhook replay
Payment reconciliation
Credit reconciliation
Failed-job recovery
Provider-outage recovery
Rollback procedures
Do not assume provider defaults are configured.
---
PRODUCT OWNER DECISIONS
Engineering must not silently decide unresolved commercial policy.
Examples:
Plan pricing
Monthly credits
Credit costs
Supported models
Commercial-use rights
Maximum video duration
Storage limits
Concurrent jobs
Queue priority
Subscription policy
Refund policy
Trial/paid-credit policy
Unresolved items must be marked:
PRODUCT OWNER DECISION REQUIRED
---
FINAL AUDIT REPORT
The final report must contain:
Executive Summary
Repository Inventory
Verified and Production-Ready
Verified but Incomplete
Partial
Broken
Missing Implementation
Not Verified
Product Owner Decisions Required
Security Blockers
Database/RLS Blockers
Credit/Accounting Risks
AI Provider Risks
Storage Risks
Payment Risks
Performance Issues
Build Blockers
CI/CD Blockers
Deployment Blockers
Domain/DNS Status
Testing Coverage
Observability Gaps
Disaster Recovery Gaps
Recommended PR Sequence
Production Go/No-Go Conditions
Evidence and Verification Notes
Every conclusion must be identified as one of:
FACT
ENGINEERING ASSESSMENT
PRODUCT OWNER DECISION
NOT VERIFIED
---
PRODUCTION GO/NO-GO GATE
FRAMIC AI must not be declared production-ready merely because the application builds.
Production readiness requires evidence that:
Authentication works.
Authorization works.
RLS protects user data.
Credits are atomic.
Credit reservations settle correctly.
Failed generations refund correctly.
Provider callbacks are verified.
Webhooks are idempotent.
Payment awards are idempotent.
Storage is private.
Generated assets belong to the correct user.
Generation jobs are recoverable.
Provider failures are handled.
Required secrets are configured safely.
Database migrations are reconciled.
Build passes.
Typecheck passes.
Lint passes.
Tests pass.
CI passes.
Deployment configuration is verified.
Domain integration is verified.
Monitoring is operational.
Disaster recovery requirements are understood.
Any unresolved production-critical item prevents a VERIFIED production-ready declaration.
---
CHANGE SAFETY
For implementation work:
Inspect before modifying.
Make small changes.
Prefer additive migrations.
Do not modify production data without explicit authorization.
Do not delete migrations.
Do not rewrite Git history.
Do not force-push.
Do not merge automatically.
Do not expose secrets.
Do not introduce mock production providers.
Do not hardcode commercial pricing without approval.
Do not create duplicate implementations when an existing implementation can be reconciled.
Do not start unrelated feature work while a production audit/remediation task is active.
Every production change must be traceable to an audit finding or approved task.
---
REQUIRED EXECUTION MODEL
The engineering agent must operate in this sequence:
DISCOVER → AUDIT → REPORT → REVIEW → APPROVE → IMPLEMENT → TEST → VERIFY → DEPLOY → POST-DEPLOY VERIFY → OPERATE
Never skip directly from:
DISCOVER → IMPLEMENT
for production-critical infrastructure.
The objective is not merely to produce code that compiles.
The objective is to establish a traceable, secure, observable, recoverable, production-grade AI SaaS system.