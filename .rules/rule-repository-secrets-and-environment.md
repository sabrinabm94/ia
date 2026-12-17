# Repository Secrets and Environment Configuration

This rule applies to frontend, backend, full-stack, SSR, serverless, and
cloud-provider integrations.

## Value classification

Classify each configuration value before storing or exposing it:

- **Public identifier:** project IDs, domains, bucket names, API URLs, and
  application IDs. These identify resources but do not grant authority.
- **Public client configuration:** browser API keys and public client IDs.
  Assume users can read them from browser code and network requests; apply
  provider-side restrictions, quotas, and authorization.
- **Private secret:** passwords, tokens, private keys, service-account files,
  client secrets, signing keys, webhook secrets, and administrator credentials.
- **Sensitive data:** personal, financial, health, or similarly restricted
  information. Environment variables do not replace access controls or
  protection requirements.

## Storage by application boundary

### Browser applications

- Include only public identifiers and client configuration in browser code.
- Do not include private secrets in source code, environment files, HTML, CSS,
  assets, source maps, build output, or runtime configuration served to users.
- Enforce access through provider policies, authenticated sessions, and
  server-side authorization; frontend checks are not a security boundary.
- Treat framework public-variable prefixes as a publication mechanism, not a
  secret store.

### Angular applications

- `src/environments/*.ts` values are compiled into browser code.
- Keep versioned samples such as `environment.sample.ts` placeholder-only.
- Keep developer-specific configuration in ignored `*.local.ts` files and
  restrict those files to public frontend values.
- `.env.local` is not loaded by Angular CLI. Use it only for a trusted local
  Node.js process when a script explicitly reads it.
- Never place service-account credentials or `GOOGLE_APPLICATION_CREDENTIALS`
  in Angular environment files, assets, or client-visible runtime configuration.

### Server-side applications

- Load private values only in trusted server processes using the platform
  secret manager, workload identity, deployment configuration, or ignored local
  files.
- Validate required variables at startup and fail clearly when they are absent.
- Do not log full environment objects, credentials, or tokens.
- Do not pass real secrets through public build variables, Docker build
  arguments, responses, URLs, analytics, or browser storage.

For Firebase Admin SDK, custom claims, and Firebase-specific credential rules,
also apply `rule-firebase-admin-and-claims.md`.

## Samples and local files

- Commit `.env.example` or `.env.sample` with variable names and placeholders
  only.
- Ignore real `.env.local`, local environment files, private keys, and service
  account files.
- A sample must never contain a real path, project-specific identifier,
  credential filename, secret, personal identifier, or working private
  credential.
- Document which process consumes each file. A file being named `.env` does not
  make its values private or cause a framework to load it automatically.
- Keep development, test, staging, and production configuration separate.

## Repository and deployment safeguards

- Maintain `.gitignore` protections for local configuration and credential
  files.
- Use secret scanning and review changes involving environment configuration.
- Use least-privilege deployment identities and separate credentials by
  environment.
- Prefer short-lived identity federation or managed secret stores over
  downloaded long-lived keys.
- Rotate or revoke exposed credentials immediately; deleting a file in a later
  commit does not invalidate a credential or remove it from repository history.

## Secret exposure and history remediation

If a secret is exposed:

1. Revoke or rotate it and invalidate derived sessions or tokens.
2. Remove it from the current tree and inspect branches, releases, caches, and
   deployed artifacts.
3. Investigate access logs and rotate related credentials.
4. Fix repository ignore rules, deployment processes, and secret scanning.

Do not rewrite Git history without explicit user confirmation. Before a
history-rewriting operation, explain the affected commits and branches, the
collaboration impact, and the required recovery steps. History cleanup does not
replace credential rotation.
