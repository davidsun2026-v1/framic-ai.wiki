******```text******
******You are the lead production engineer for this AI-generation platform.******

******You have access to the repository, its branches, pull requests, CI/CD configuration, deployment files, and application source code.******

******Your responsibility is to perform a complete production-readiness audit and implement all missing non-secret configuration required for a serious AI-generation platform.******

******The platform should be easier and more user-friendly than Kling AI while supporting image, video, and future audio generation.******

******Do not request, print, commit, expose, or log any secret values.******

******Never expose:******
******- API keys******
******- Supabase secret keys******
******- service-role keys******
******- JWT secrets******
******- payment secrets******
******- webhook secrets******
******- database passwords******
******- private certificates******
******- .env file contents******

******You may inspect environment-variable names, but never reveal their values.******

******==================================================******
******1. REPOSITORY DISCOVERY******
******==================================================******

******Inspect the entire repository and identify:******

******- Frontend application******
******- Backend application******
******- Supabase directory******
******- Database migrations******
******- Edge Functions******
******- Storage configuration******
******- Authentication configuration******
******- Payment integration******
******- AI provider integrations******
******- Worker or queue implementation******
******- Docker files******
******- Deployment files******
******- Build scripts******
******- Test scripts******
******- Linting configuration******
******- TypeScript configuration******
******- Package manager and lock files******
******- Environment templates******
******- GitHub Actions workflows******
******- Hosting configuration******
******- Domain configuration references******
******- Documentation******
******- Feature flags******
******- Subscription and pricing configuration******

******Create an inventory containing:******

******- File path******
******- Purpose******
******- Current status******
******- Whether it is used******
******- Whether it is production-ready******
******- Missing dependencies******
******- Required follow-up******

******Do not modify files until the audit is complete.******

******==================================================******
******2. CURRENT PLATFORM CAPABILITY AUDIT******
******==================================================******

******Verify whether the repository supports the following capabilities:******

******Authentication:******
******- Email/password authentication******
******- OAuth if implemented******
******- Password reset******
******- Email confirmation******
******- Session refresh******
******- Protected routes******
******- Authenticated Edge Function calls******
******- Sign-out behavior******
******- Suspended or deleted account handling******

******User profile:******
******- Profile creation after signup******
******- Display name******
******- Avatar******
******- Language******
******- Timezone******
******- Onboarding status******
******- Account status******

******AI generation:******
******- Text-to-image******
******- Image-to-image******
******- Text-to-video******
******- Image-to-video******
******- Model selection******
******- Aspect ratio******
******- Resolution******
******- Duration******
******- Seed******
******- Negative prompt******
******- Reference image******
******- Generation history******
******- Job progress******
******- Job cancellation******
******- Retry behavior******
******- Failed-generation handling******
******- Output asset storage******

******Credits:******
******- Wallet creation******
******- Balance display******
******- Credit reservation******
******- Credit deduction******
******- Refund after failure******
******- Idempotency******
******- Credit transaction history******
******- Protection against negative balances******
******- Protection against duplicate deductions******
******- Server-only credit mutation******

******Assets:******
******- Uploaded assets******
******- Generated assets******
******- Private storage******
******- Asset metadata******
******- Asset download******
******- Asset deletion or archival******
******- Asset ownership******
******- Asset previews******
******- Asset versioning if implemented******

******Payments:******
******- Payment initialization******
******- Payment verification******
******- Paystack integration******
******- Subscription creation******
******- Subscription renewal******
******- Subscription cancellation******
******- Failed payments******
******- Credit awards******
******- Duplicate webhook protection******
******- Sandbox/live mode separation******

******Administration:******
******- Admin-only operations******
******- User suspension******
******- Job inspection******
******- Payment inspection******
******- Credit adjustments******
******- Provider health******
******- Error visibility******
******- Audit logging******

******==================================================******
******3. SUPABASE DATABASE AUDIT******
******==================================================******

******Compare the repository migrations and application queries against the existing Supabase database.******

******The current expected public tables are:******

******- profiles******
******- credit_wallets******
******- credit_transactions******
******- subscriptions******
******- payments******
******- generation_jobs******
******- generated_assets******
******- webhook_events******

******Verify:******

******- Every referenced table exists.******
******- Every referenced column exists.******
******- Foreign keys are correct.******
******- Check constraints match application behavior.******
******- Status values match the application.******
******- Insert/update/delete behavior is consistent.******
******- Idempotency columns are used correctly.******
******- Timestamps are updated correctly.******
******- Migrations are ordered correctly.******
******- Migrations are repeatable or safely versioned.******
******- No migration is missing.******
******- No migration conflicts with an existing production table.******
******- No application query references an old column name.******
******- No migration drops production data.******
******- No migration uses unsafe destructive operations without explicit approval.******

******Check these important relationships:******

******- profiles.id -> auth.users.id******
******- credit_wallets.user_id -> profiles.id******
******- credit_transactions.user_id -> profiles.id******
******- credit_transactions.wallet_id -> credit_wallets.id******
******- subscriptions.user_id -> profiles.id******
******- payments.user_id -> profiles.id******
******- payments.subscription_id -> subscriptions.id******
******- generated_assets.user_id -> profiles.id******
******- generation_jobs.user_id -> profiles.id******
******- generated_assets.generation_job_id -> generation_jobs.id******
******- generation_jobs.input_asset_id -> generated_assets.id******
******- webhook_events.user_id -> profiles.id******

******Verify that credit operations are atomic and cannot produce:******

******- Negative balances******
******- Duplicate deductions******
******- Duplicate refunds******
******- Double payment awards******
******- Credits without a verified payment******
******- Credit deductions without a generation job******
******- Provider callbacks that mutate the wrong user******

******==================================================******
******4. RLS AND DATABASE SECURITY AUDIT******
******==================================================******

******Verify that Row Level Security is enabled on every application table.******

******Expected user behavior:******

******- A user can read only their own profile.******
******- A user can update only their own profile.******
******- A user can read only their own wallet.******
******- A user can read only their own credit transactions.******
******- A user can read only their own subscription.******
******- A user can read only their own payments.******
******- A user can read only their own generation jobs.******
******- A user can read only their own assets.******
******- A user cannot directly mutate wallet balances.******
******- A user cannot directly create credit transactions.******
******- A user cannot directly change payment status.******
******- A user cannot directly change subscription status.******
******- A user cannot directly change provider job status.******
******- A user cannot directly insert webhook events.******
******- A user cannot access another user's data.******

******Verify that server-side operations use controlled Edge Functions or trusted server execution.******

******Do not solve security by exposing service-role keys in the frontend.******

******Check for:******

******- SECURITY DEFINER functions******
******- Mutable search paths******
******- Public function execution grants******
******- Recursive profile policies******
******- Duplicate permissive policies******
******- Per-row auth function evaluation******
******- Unindexed foreign keys******
******- Missing indexes on user_id, status, provider_job_id, idempotency_key, and timestamps******

******==================================================******
******5. EDGE FUNCTION AUDIT******
******==================================================******

******Inspect every existing Edge Function.******

******For each function document:******

******- Function name******
******- Route******
******- JWT requirement******
******- Purpose******
******- Required secrets by name only******
******- Database tables accessed******
******- External APIs called******
******- Request schema******
******- Response schema******
******- Error behavior******
******- Retry behavior******
******- Idempotency behavior******
******- Logging behavior******
******- Security risks******
******- Deployment status******

******The minimum required production functions are:******

******1. create-generation******

******Responsibilities:******
******- Require an authenticated user.******
******- Validate request input.******
******- Validate supported model and generation type.******
******- Enforce prompt length.******
******- Enforce allowed parameters.******
******- Verify input asset ownership.******
******- Calculate credit cost server-side.******
******- Reserve credits atomically.******
******- Create generation_jobs.******
******- Call the selected AI provider.******
******- Save provider_job_id.******
******- Return a safe job response.******

******2. generation-webhook******

******Responsibilities:******
******- Use JWT verification disabled only when necessary.******
******- Verify the provider webhook signature.******
******- Reject invalid signatures.******
******- Store webhook_events idempotently.******
******- Ignore duplicate provider events.******
******- Update generation_jobs safely.******
******- Create generated_assets after verified success.******
******- Finalize credits on success.******
******- Refund credits on permanent failure.******
******- Never expose provider secrets.******
******- Never trust user_id from an unverified payload.******

******3. paystack-webhook******

******Responsibilities:******
******- Verify Paystack signature.******
******- Store webhook event idempotently.******
******- Verify transaction server-side.******
******- Update payments.******
******- Award credits only once.******
******- Update subscriptions safely.******
******- Handle charge success, failed payment, renewal, cancellation, and refund events.******

******4. enhance-prompt******

******Responsibilities:******
******- Require an authenticated user or enforce a controlled public rate limit.******
******- Validate prompt input.******
******- Return structured prompt output.******
******- Avoid storing sensitive prompts unnecessarily.******
******- Apply moderation rules.******
******- Never expose the OpenAI secret.******

******5. smooth-worker******

******Responsibilities:******
******- Verify its current implementation.******
******- Confirm whether it processes generation_jobs.******
******- Confirm whether it retries safely.******
******- Confirm whether it handles stale jobs.******
******- Confirm whether it creates assets.******
******- Confirm whether it refunds credits on permanent failure.******
******- Confirm whether its JWT setting is correct for its invocation method.******
******- Replace or refactor it if it conflicts with the required worker architecture.******

******==================================================******
******6. SECRET CONTRACT AUDIT******
******==================================================******

******Inspect only environment-variable names.******

******The expected secret names are:******

******Required for the initial implementation:******

******- REPLICATE_API_TOKEN******
******- PAYSTACK_SECRET_KEY******
******- PAYSTACK_WEBHOOK_SECRET******
******- OPENAI_API_KEY******

******Optional provider secrets:******

******- FAL_KEY******
******- RUNWAY_API_KEY******

******Verify:******

******- Every function documents which secret it requires.******
******- No secret is hardcoded.******
******- No secret is included in frontend code.******
******- No secret is committed to Git.******
******- No secret is printed in logs.******
******- No secret is returned in API responses.******
******- No .env file with real values is tracked.******
******- Production and development use separate secret configurations.******
******- Paystack test and live credentials are not mixed.******
******- Missing secrets fail clearly and safely.******

******Do not display any secret values during the audit.******

******==================================================******
******7. STORAGE AUDIT******
******==================================================******

******Verify whether the application expects these buckets:******

******- user-uploads******
******- generated-assets******
******- generation-temp******

******If buckets are missing, prepare the required migration or deployment instructions.******

******All generated content should be private by default.******

******Verify Storage policies:******

******- Authenticated users can upload only to their own path.******
******- Authenticated users can read only their own private files.******
******- Users cannot read another user's files.******
******- Edge Functions can manage generated outputs.******
******- Temporary files have a cleanup strategy.******
******- File MIME types are restricted.******
******- File-size limits are enforced.******
******- Generated asset records match Storage object paths.******
******- Deleted database assets do not leave unmanaged private files.******

******Never make all generated assets public by default.******

******==================================================******
******8. SUBSCRIPTION AND PRICING AUDIT******
******==================================================******

******Verify that subscription plans are defined in one authoritative configuration.******

******Do not scatter prices throughout the frontend.******

******Create or verify a plan configuration containing:******

******Starter:******
******- Plan identifier******
******- Display name******
******- Monthly price******
******- Currency******
******- Monthly credits******
******- Maximum generation resolution******
******- Maximum video duration******
******- Queue priority******
******- Commercial-use policy******
******- Storage allowance******
******- Number of concurrent jobs******

******Pro:******
******- Plan identifier******
******- Display name******
******- Monthly price******
******- Currency******
******- Monthly credits******
******- Maximum generation resolution******
******- Maximum video duration******
******- Queue priority******
******- Commercial-use policy******
******- Storage allowance******
******- Number of concurrent jobs******

******Business:******
******- Plan identifier******
******- Display name******
******- Monthly price******
******- Currency******
******- Monthly credits******
******- Maximum generation resolution******
******- Maximum video duration******
******- Queue priority******
******- Commercial-use policy******
******- Storage allowance******
******- Number of concurrent jobs******

******Use placeholder pricing only if the product owner has not confirmed final pricing.******

******Do not invent production prices silently.******

******If prices are missing, mark them as PRODUCT OWNER DECISION REQUIRED and provide a recommended configuration structure.******

******Verify that:******

******- Frontend prices match backend prices.******
******- Paystack plan identifiers are not hardcoded in multiple places.******
******- Credit awards are server-controlled.******
******- Subscription status is server-controlled.******
******- Renewal dates come from verified payment events.******
******- Cancelled subscriptions do not continue receiving credits.******
******- Failed payments enter a safe past_due state.******
******- Currency is consistent.******
******- Amount units are clear, such as NGN kobo.******

******==================================================******
******9. PRODUCT POSITIONING AUDIT******
******==================================================******

******Review the product language and user experience.******

******The product should be positioned as:******

******- Easier than complex professional AI tools.******
******- Faster to understand than Kling AI.******
******- Friendly for beginners.******
******- Powerful enough for creators.******
******- Clear about credit usage and output quality.******
******- Transparent about generation duration.******
******- Clear about model differences.******
******- Clear about failed jobs and refunds.******

******Verify that the interface includes:******

******- Simple prompt entry.******
******- Prompt enhancement.******
******- Recommended styles.******
******- Beginner-friendly presets.******
******- Clear model selection.******
******- Credit cost before generation.******
******- Generation progress.******
******- Retry action.******
******- Download action.******
******- History.******
******- Gallery.******
******- Helpful errors.******
******- Upgrade path.******
******- Usage visibility.******

******Do not make unsupported claims such as “better than Kling AI” unless supported by actual product metrics.******

******==================================================******
******10. BUILD AND DEPLOYMENT AUDIT******
******==================================================******

******Inspect every deployment-related file.******

******Verify:******

******- package.json scripts******
******- lock file******
******- build command******
******- preview command******
******- test command******
******- lint command******
******- type-check command******
******- framework configuration******
******- TypeScript configuration******
******- environment variable declarations******
******- Supabase configuration******
******- Edge Function configuration******
******- migration configuration******
******- storage configuration******
******- Docker configuration if present******
******- deployment configuration******
******- Node/Deno versions******
******- package-manager version******
******- case-sensitive import paths******
******- missing assets******
******- missing public files******
******- missing generated files******
******- incorrect path aliases******
******- browser-only APIs used during server rendering******
******- server-only secrets imported into client code******
******- incompatible dependency versions******

******Run the repository's existing validation scripts.******

******If scripts are missing, add safe scripts for:******

******- typecheck******
******- lint******
******- test******
******- build******

******The final build must pass without warnings that indicate a real production issue.******

******Do not bypass failing checks.******

******==================================================******
******11. GITHUB BRANCH AND PULL REQUEST AUDIT******
******==================================================******

******Inspect repository history and branch status.******

******Identify:******

******- Default branch******
******- Production branch******
******- Development branch******
******- Feature branches******
******- Stale branches******
******- Unmerged branches******
******- Open pull requests******
******- Closed pull requests******
******- Failed pull requests******
******- Failed workflow runs******
******- Commits that were intended but never merged******
******- Reverted commits******
******- Conflicting migrations******
******- Duplicate implementations******
******- Uncommitted changes if visible in the available workspace******
******- Branches that are ahead or behind the default branch******

******For each issue, document:******

******- Branch or pull request******
******- Commit or workflow reference******
******- Problem******
******- Risk******
******- Recommended action******
******- Whether it blocks production******

******Do not delete branches.******
******Do not rewrite history.******
******Do not force-push.******
******Do not reset or clean working trees.******
******Do not merge pull requests automatically.******

******Prepare a recommended PR plan instead:******

******PR 1: database and RLS cleanup******
******PR 2: Storage buckets and Storage policies******
******PR 3: create-generation function******
******PR 4: generation webhook and worker******
******PR 5: Paystack billing and webhook******
******PR 6: frontend generation flow******
******PR 7: production deployment configuration******
******PR 8: tests and monitoring******

******==================================================******
******12. CI/CD CHECKLIST******
******==================================================******

******Verify that GitHub Actions or equivalent CI runs:******

******- Install dependencies******
******- Type checking******
******- Linting******
******- Unit tests******
******- Integration tests******
******- Build******
******- Supabase migration validation******
******- Edge Function validation******
******- Secret-name validation without printing secret values******
******- Preview deployment where applicable******

******Verify that production deployment only happens when:******

******- The build passes.******
******- Tests pass.******
******- Required migrations are present.******
******- Required secrets are configured.******
******- No forbidden secret files are committed.******
******- The target branch is approved.******
******- The deployment environment is correct.******

******Any failed workflow must be documented with:******

******- Workflow name******
******- Failure step******
******- Error category******
******- Whether it blocks production******
******- Fix required******
******- Verification result after the fix******

******==================================================******
******13. HOSTINGER AND DOMAIN INTEGRATION******
******==================================================******

******The domain is hosted through Hostinger.******

******Inspect the repository for:******

******- Production frontend domain******
******- Preview domain******
******- Supabase project URL******
******- Auth redirect URLs******
******- Payment callback URLs******
******- AI provider webhook URLs******
******- CORS configuration******
******- Cookie configuration******
******- Allowed origins******
******- Email redirect URLs******

******Prepare a domain integration checklist without requesting domain credentials.******

******Verify that the final deployment plan identifies:******

******- Main application domain******
******- Optional www redirect******
******- Frontend hosting target******
******- Supabase API URL******
******- Supabase Auth callback URLs******
******- Paystack callback URL******
******- Replicate webhook URL******
******- CORS origins******
******- HTTPS requirement******
******- DNS records required at Hostinger******
******- Whether DNS uses A, CNAME, or TXT records******
******- Whether email DNS records must be preserved******

******Do not change DNS records automatically.******
******Do not remove existing MX, SPF, DKIM, or DMARC records.******
******Do not claim DNS is complete unless the records were actually verified.******

******==================================================******
******14. TESTING REQUIREMENTS******
******==================================================******

******Create or verify tests for:******

******Authentication:******
******- Sign## ### up******
******- Login******
******- Logout******
******- Password reset******
******- Protected routes******

******RLS:******
******- User can read own data.******
******- User cannot read another user’s data.******
******- User cannot mutate billing or credits.******
******- Anonymous access is denied where appropriate.******

******Credits:******
******- Reservation******
******- Successful deduction******
******- Refund******
******- Duplicate idempotency request******
******- Concurrent generation attempts******
******- Insufficient balance******

******Generation:******
******- Valid request******
******- Invalid prompt******
******- Invalid model******
******- Invalid asset ownership******
******- Provider timeout******
******- Provider failure******
******- Provider webhook success******
******- Duplicate webhook******
******- Cancelled job******
******- Stale job recovery******

******Payments:******
******- Payment initialization******
******- Successful verification******
******- Duplicate webhook******
******- Failed payment******
******- Subscription renewal******
******- Cancellation******
******- Refund******

******Storage:******
******- User upload******
******- Wrong-user access denial******
******- Invalid MIME type******
******- Oversized file******
******- Generated asset retrieval******

******==================================================******
******15. FINAL AUDIT REPORT******
******==================================================******
****************
******Produce a final report with these sections:******

******1. Executive summary******
******2. Verified and production-ready******
******3. Verified but incomplete******
******4. Missing implementation******
******5. Security blockers******
******6. Performance issues******
******7. Build blockers******
******8. Deployment blockers******
******9. Build run all required production SAAS creation platform needs for smooth performance ******
