# Decepticon Security Hardening Plan

## Scope

This is a defensive hardening plan for the existing authorised security-testing agent. Preserve its current architecture and functionality while reducing credential exposure and unsafe deployment defaults. No offensive capability expansion is part of this work.

## Findings already identified in source/configuration review

1. Provider OAuth credentials are read from local CLI credential files and refreshed by provider handlers. The shared token store writes JSON credentials as plaintext at rest (with restrictive file permissions and atomic replacement).
2. Docker Compose contains development fallback values for the LiteLLM master key, salt key, PostgreSQL password and Neo4j password. These are unsafe if a deployment inherits them.
3. MCP authentication supports shared-secret and JWT modes. The code has useful issuer/audience/signature checks and constant-time shared-secret comparison; unauthenticated non-loopback HTTP binding is refused.
4. The sandbox can be configured with an optional bearer token. If it is absent, isolation relies more heavily on network and container boundaries.
5. Credential files are mounted into the LiteLLM container to reuse host CLI sessions. Mount scope and container access need an explicit least-privilege review.

## Hardening principles

- Fail closed in production: no known development secret may be accepted as a deployment secret.
- Never log tokens, API keys, refresh tokens, authorization headers or full credential file contents.
- Prefer a supported OS secret store or Docker/Kubernetes secret mechanism for persistent credentials; document unavoidable plaintext compatibility paths and their file permissions.
- Mount only the exact credential files needed, read-only where possible, into only the service that needs them.
- Require sandbox authentication whenever the sandbox is reachable outside its private container network.
- Keep MCP JWT issuer, audience, algorithm and key-source validation strict.
- Bind internal services to loopback/private container networks; do not publish ports without a reviewed authentication and TLS boundary.
- Preserve the existing RoE/engagement authorization checks. Identity authentication alone is not permission to run a test.

## Work sequence

### Phase 1 — Reproducible baseline
- Record the current branch/commit and inspect all deployment files, env examples, token handlers and container mounts.
- Run the repository's existing unit, integration, lint and security checks without changing behavior.
- Add tests for missing secrets, known insecure defaults, token redaction and unauthenticated sandbox access.

### Phase 2 — Deployment secret gates
- Replace production-usable Compose fallbacks with required environment variables or clearly isolated development-only profiles.
- Add startup validation that rejects known placeholder/default secrets in non-development deployments.
- Update the example environment file with generated-secret instructions and no working defaults.

### Phase 3 — Credential handling
- Review every provider handler for token logging and file permissions.
- Introduce an optional encrypted/OS-backed token-store adapter where supported, retaining a clearly documented compatibility mode for upstream CLI files.
- Ensure refresh writes remain atomic and failures do not destroy the previous valid token.

### Phase 4 — Service boundaries
- Make sandbox bearer authentication mandatory for any non-loopback or externally reachable deployment.
- Verify service ports are private by default and credential mounts are minimal/read-only.
- Add deployment checks for TLS/reverse-proxy assumptions and container network boundaries.

### Phase 5 — Verification
- Run tests and security scans.
- Verify clean installation and upgrade paths.
- Document residual risks and deployment-specific requirements.

## Acceptance criteria

- Production startup fails when required secrets are missing or known defaults are present.
- No secrets appear in logs, diagnostics or error responses.
- Sandbox access is authenticated outside a private isolated network.
- OAuth refresh and retry behavior remains functional and atomic.
- MCP authentication continues to validate token signature, issuer and audience.
- Existing authorised-use and Rules-of-Engagement controls remain intact.
- CI, tests and security scans pass before merge.
