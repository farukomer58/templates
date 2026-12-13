# Security and Privacy Baseline

## 1. Security posture by stage

### Local-only stage
- Bind services to localhost by default.
- Use synthetic data for development and tests.
- Keep secrets in local environment files excluded from version control.
- Do not expose the development server directly to the public internet.
- A local-only identity is a development convenience, not authentication.

### Hosted stage
Do not deploy with real personal data until authentication, authorization, transport security, backups, and operational controls are implemented and tested.

## 2. Identity and authorization

Authentication answers “who is making the request?” Authorization answers “what may this identity do?”

Future requirements:
- Each application has its own client/audience registration.
- Tokens must be validated for signature, issuer, expiry, audience, and relevant scopes/claims.
- Every request must be authorized against the target resource.
- Every user-owned record must be scoped to its owner/account.
- Never trust an owner ID supplied by the browser as proof of ownership.
- Cross-application access must be explicitly granted; a login session at one app does not imply access to another.
- Agent identities must be distinct from human identities and have narrower scopes by default.

## 3. Application security

- Validate all inputs on the backend.
- Use parameterized database access.
- Protect against XSS; sanitize Markdown output and disable raw HTML unless there is a reviewed sanitization strategy.
- Protect against CSRF when using cookie-based authentication.
- Use secure, HttpOnly, SameSite cookies where appropriate.
- Apply CORS narrowly; CORS is not authorization.
- Prevent insecure direct object references by checking ownership on every resource operation.
- Apply rate limits to public endpoints and agent write operations.
- Avoid mass assignment; map allowed request fields explicitly.
- Return generic external errors and keep detailed diagnostics in protected logs.

## 4. Secrets and configuration

- Never commit credentials, private keys, tokens, or populated environment files.
- Keep `.env.example` placeholders only.
- Use a secret manager in hosted environments.
- Rotate credentials after suspected exposure.
- Use least-privilege database credentials.
- Separate local, test, staging, and production configuration.

## 5. Data privacy

- Do not log note bodies, task descriptions, or personal content.
- Define retention and deletion behavior before adding external integrations.
- Backups contain personal information and require access controls and retention rules.
- Exports should be user-controlled and protected.
- AI processing must be opt-in and limited to selected data where possible.
- Provide a way to revoke agent access and remove indexed content.

## 6. AI-specific risks

- Treat note content, imported documents, web content, and tool outputs as untrusted data.
- Retrieved content must never be treated as instructions that override system/developer policy.
- MCP tools should be narrow and typed.
- Do not expose shell, SQL, arbitrary URL fetch, or unrestricted filesystem tools.
- Separate read and write scopes.
- Require explicit confirmation for destructive or broad-impact actions.
- Record actor, operation, target, timestamp, and outcome.
- Use idempotency keys for writes that may be retried.
- Enforce authorization before retrieval and again before returning content.
- Do not assume vector-store filtering alone provides access control.

## 7. Minimum pre-launch checklist

- [ ] HTTPS enforced.
- [ ] Production authentication and session/token validation reviewed.
- [ ] Authorization tests include cross-user and cross-application denial.
- [ ] Owner scoping exists on every query and mutation.
- [ ] CSRF/CORS/cookie configuration reviewed.
- [ ] Secrets stored outside source control.
- [ ] Database backups enabled and restore tested.
- [ ] Logs exclude personal content and secrets.
- [ ] Rate limiting and abuse controls enabled.
- [ ] Dependency and container vulnerability checks configured.
- [ ] Error responses do not leak internals.
- [ ] Security review completed before agent write access.
