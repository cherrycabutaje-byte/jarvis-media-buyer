<!-- BEGIN:nextjs-agent-rules -->
# This is NOT the Next.js you know

This version has breaking changes — APIs, conventions, and file structure may all differ from your training data. Read the relevant guide in `node_modules/next/dist/docs/` before writing any code. Heed deprecation notices.
<!-- END:nextjs-agent-rules -->

## JarvisLogic product and development rules

- Keep this repository as the sole active application and preserve the existing Supabase project. Obtain CTO approval for architectural rewrites, replacement systems, and schema changes.
- Build JarvisLogic as a human-led, AI-powered digital marketing agency first. Move to self-service SaaS after agency workflows have been proven. Keep Media Buyer as a specialized module.
- Use one workspace per client subject to security qualification. Pages by Cherry and Quiz & Learn are internal pilots. Enforce client data isolation in server authorization, database policies, storage, and worker jobs.
- Require human review before external publication. Record approval against the exact revision and invalidate it after material changes. Keep client approval, publication permission, and ad execution authorization distinct.
- Report simulated provider results as simulated. Record genuine publication only with evidence from the provider. Report only sourced analytics and identify missing measurements.
- External publication and advertising spend require explicit authorization. Preserve all budget and execution safeguards and keep STRATEGY_NOT_YET_SAFE_TO_SELECT in force until the CTO separately qualifies paid execution.
- Protect secrets and client data. Keep credentials server-side and out of logs, fixtures, and reports. Respect privacy, consent, and retention requirements.
- Validate meaningful end-to-end workflows and count duplicate test coverage once. Report what actually ran and identify external dependencies and unverified behavior.
- Stop for CTO review before staging, committing, or pushing unless the owner explicitly authorizes that step after review.
