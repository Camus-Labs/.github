# Security Policy

This policy applies to every Camus Labs repository that does not publish its own. A repository may extend it with
stack-specific guidance.

## Reporting a vulnerability

- Do **not** open a public issue for a security vulnerability.
- Report privately by email to [support@camuslabs.io](mailto:support@camuslabs.io).
- Include reproduction steps, affected versions, and impact. We will acknowledge responsible disclosure and,
  with your permission, credit reporters.

## Security best practices

### Authentication & secrets

- **Never commit secrets**: keep API keys, tokens, signing keys, and connection strings out of version control.
- **Use secret management**: store production secrets in a managed secret store (Azure Key Vault,
  AWS Secrets Manager, GitHub Actions secrets), never in source or plain config files.
- **Prefer short-lived credentials**: use OIDC / workload identity federation over long-lived keys where possible.
- **Rotate credentials**: regularly rotate keys, certificates, and passwords.

### Repository hygiene

- Keep `.env` and `*.local` files out of git — they are ignored by default in `.gitignore`.
- Never commit concrete identifiers (tenant, subscription, object, or client IDs).
- Pin GitHub Actions and dependencies to specific versions.
- Enable **Dependabot alerts** in **Settings → Code security** for vulnerability notifications. Leave automated
  version-update and security-update PRs disabled unless a repository opts in with its own `.github/dependabot.yml`.
- Require pull requests and code-owner review for all changes to `main`.

### Deployment

- Enforce least privilege for all service principals and CI credentials.
- Keep runtimes and dependencies up to date.
- Enable required status checks and branch protection on `main`.

## Security updates

We communicate security-relevant changes through GitHub releases, tags, and `CHANGELOG.md` entries under the
`Security` subsection.
