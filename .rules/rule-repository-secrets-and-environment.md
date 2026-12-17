# Environment variables and secret protection

This rule applies to frontend projects, Node.js backends, full-stack applications,
SSR applications, serverless applications, and direct integrations with cloud
platforms.

The goal is to prevent private credentials, tokens, and account files from being
committed, included in browser bundles, or sent to the client.

## 1. Classify the value

Every value must fit one of these categories:

### 1.1 Public identifier

Examples: project ID, domain, bucket name, API URL, public OAuth client ID,
application ID, and analytics ID.

Identifiers are not authentication credentials. They may appear in frontend
code and repositories, but they must still be restricted through the provider's
authorization rules, quotas, and origin controls.

### 1.2 Public client configuration

Examples: browser API keys, public keys, anonymous keys, and client keys.

These values must not be described as secrets. A browser can expose them through
JavaScript, bundles, DevTools, or network traffic.

Use public client keys only when the provider supports restrictions such as
allowed domains, origins, products, quotas, or access rules. Limit their scope
and permissions to the minimum required.

For example, Firebase web configuration identifies a project. It does not replace
Firebase Authentication, Security Rules, or App Check.

### 1.3 Private secret

Examples: passwords, access tokens, refresh tokens, private keys, client secrets,
service account JSON files, signing keys, webhook secrets, cookie secrets,
database passwords, and administrator credentials.

Private secrets must never be:

- stored in frontend code;
- committed to version control;
- included in JavaScript bundles;
- placed in HTML or CSS;
- included in `dist`, `.next`, `.nuxt`, `build`, or equivalent artifacts;
- sent as URL parameters;
- written to logs or analytics;
- included in tests, examples, screenshots, issues, or tickets;
- generated in `Dockerfile` arguments or public build variables.

### 1.4 Sensitive data

Examples: personal documents, financial data, health data, email addresses,
phone numbers, and children's data.

Environment variables do not replace encryption, authorization, retention
controls, or access minimization.

## 2. Apply the rule by architecture

### 2.1 Frontend-only application

The application runs entirely in the browser and has no server-owned
authentication or API proxy.

The frontend may use:

- public identifiers;
- public keys;
- browser-specific client keys;
- anonymous keys protected by provider policies;
- public OAuth clients using PKCE when supported.

The frontend must never use:

- client secrets;
- service accounts;
- private keys;
- refresh tokens;
- administrator keys;
- credentials with unrestricted access.

Recommended protections:

- allowed-domain or origin restrictions;
- quotas and rate limits;
- provider-side authorization rules;
- Authentication and per-user permissions;
- App Check or an equivalent mechanism;
- storage rules or policies;
- CSP and security headers;
- separate development and production environments;
- minimum required scope and permissions.

Database and storage rules are part of the security implementation. A valid
frontend key does not grant access when provider policies are configured
correctly.

### 2.2 Frontend with a dedicated backend

The frontend may call the backend, but must not call APIs that require a private
secret directly.

The backend is responsible for:

- authentication and authorization;
- input validation;
- calls to external APIs;
- proxying APIs that require secrets;
- issuing short-lived signed data;
- limiting uploads and generating signed URLs;
- validating webhooks;
- logging without sensitive values.

The frontend may receive session identifiers, short-lived access tokens, or
temporary data intended for the browser. Token storage and lifecycle must be
designed explicitly.

Recommended session protections:

- use secure cookies with `HttpOnly`, `Secure`, and an appropriate `SameSite`;
- restrict CORS to trusted frontend origins;
- add CSRF protection for cookie-based authentication;
- validate OAuth origins and callbacks;
- use short-lived access tokens;
- rotate refresh tokens;
- revoke sessions on logout;
- never store private secrets in `localStorage`;
- avoid storing sensitive data in the browser whenever alternatives exist.

### 2.3 Node.js backend

Node.js may receive secrets from the runtime environment. `.env` files are only
an injection mechanism for local or process configuration; they do not make a
credential private.

The backend may use:

- `process.env`;
- variables supplied by hosting providers;
- platform secret managers;
- workload identity or identity providers;
- temporary credentials obtained through metadata identity or OIDC;
- mounted key files in controlled environments.

At startup, validate required variables and fail clearly when they are missing.
Do not expose the complete environment object to logs or responses.

Do not place secrets in frontend bundles, Docker build arguments, source code,
or public build variables. If a container requires a secret, use the orchestration
platform's secret mechanism or a secure mount. Do not use `ARG` or `ENV` for the
real secret value.

### 2.4 SSR and server-rendered applications

Next.js, Angular SSR, Nuxt, Remix, and similar frameworks execute code on the
server and send other code to the browser.

Only server code may access:

- private secrets;
- service accounts;
- private keys;
- administrator SDK credentials;
- client secrets;
- refresh tokens;
- database URLs containing credentials.

A framework prefix does not protect a secret. Public variables are still visible
to end users.

Common conventions:

- Next.js: `NEXT_PUBLIC_*` is included in the browser. Use server-only variables
  for private configuration.
- Vite: `VITE_*` is included in the browser. Never place a secret in a `VITE_*`
  variable.
- Angular: use environments and build-time replacements. Never put private
  credentials in Angular environment files.
- Nuxt: `NUXT_PUBLIC_*` is exposed to the client. Private values belong in server
  runtime configuration.

### 2.5 Serverless and managed platforms

Use secrets from the platform runtime for serverless deployments, including
Vercel, Firebase, AWS, Azure, and GCP.

Prefer these sources, in order:

1. workload identity or OIDC;
2. the platform secret manager;
3. environment variables configured in deployment settings;
4. ignored local files;
5. versioned configuration files containing only public values.

Never place service account JSON or private keys in public variables, build
variables, or frontend environment files.

For serverless deployments:

- separate secrets by environment;
- revoke old values after rotation;
- apply least privilege to runtime identities;
- protect administrative endpoints;
- enable audit and access logs;
- restrict CORS and require authorization.

### 2.6 Managed services such as Firebase and Supabase

For Firebase-specific administrative automation, credential handling, claims,
Security Rules, App Check, and Firebase Admin SDK usage, apply
`rule-firebase-admin-and-claims.md` as an additional mandatory rule.

The frontend may use provider-provided public keys and project configuration,
provided authorization is enforced by the provider's backend policies.

For Firebase:

- configure Firebase Authentication;
- apply Firestore, Realtime Database, and Storage Security Rules;
- use App Check where appropriate;
- never publish service accounts or private keys;
- treat web configuration as project identification, not a secret.

For Supabase:

- use the anon/public key only with Row Level Security enabled;
- never use the service-role key in the browser;
- define policies by operation and user;
- separate schemas and roles when appropriate.

For every managed provider:

- assume that public keys are visible;
- enforce access through policies, user sessions, or tokens;
- restrict provider domains, APIs, endpoints, and quotas;
- never enforce administration only in frontend code.

## 3. Environment file conventions

Names below are conventions; they do not guarantee security.

### 3.1 Angular

- `src/environments/environment.ts`: default configuration;
- `src/environments/environment.sample.ts`: versioned template without real values;
- `src/environments/environment.local.ts`: ignored local configuration;
- `src/environments/environment.production.ts`: public production configuration.

`angular.json` may replace environment files during builds. Any value in these
files is compiled into browser code.

Example `.gitignore` entries:

```gitignore
.env
.env.*
!.env.example
!.env.sample
src/environments/*.local.ts
**/*.secret.*
**/*secret*.js
```

Real local files must not be committed.

### 3.2 Vite, React, and Vue

Common files:

- `.env`;
- `.env.local`;
- `.env.development`;
- `.env.production`;
- `.env.example`;
- `.env.sample`.

In Vite, only `VITE_*` variables are exposed to the browser. In other frameworks,
follow the framework's official public-variable convention.

```gitignore
.env
.env.*
!.env.example
!.env.sample
!.env.test
```

Example and sample files must contain names or placeholders, never real values.

### 3.3 Node.js, Next.js, and full-stack projects

Common files:

- `.env`;
- `.env.local`;
- `.env.development`;
- `.env.production`;
- `.env.test`;
- `.env.example`;
- `.env.sample`.

Rules:

- ignore `.env.local`;
- do not commit production secrets;
- use the deployment platform or secret manager for secrets;
- keep `.env.example` complete but non-sensitive;
- expose variables to the browser only through the framework's documented
  public-variable mechanism.

### 3.4 Other conventions

Projects may use:

- `config.local.json`;
- `appsettings.Development.json`;
- `secrets.json`;
- Kubernetes-mounted files;
- ignored directories such as `config/local/`;
- variables injected by CI/CD.

Every real local file must be ignored or stored in a secret manager. Versioned
templates may contain names and placeholders only.

## 4. Safe configuration templates

### 4.1 Versioned template

```env
API_BASE_URL=https://api.example.com
PUBLIC_ANALYTICS_ID=
SERVER_API_TOKEN=
```

Frontend example:

```env
VITE_API_BASE_URL=https://api.example.com
VITE_PUBLIC_CLIENT_ID=public-client-id
```

Backend example:

```env
PORT=3000
API_BASE_URL=https://api.example.com
DATABASE_URL=
PRIVATE_API_TOKEN=
WEBHOOK_SECRET=
```

Use empty values or placeholders in templates. Document where to obtain public
values and how deployment secrets are configured.

### 4.2 Local configuration

On macOS or Linux:

```bash
cp .env.example .env.local
```

On Windows PowerShell:

```powershell
Copy-Item .env.example .env.local
```

Do not copy real secret files into other repositories or share them through
chat, tickets, email, screenshots, or issue reports.

## 5. Source-code organization

- centralize environment reads in a configuration module;
- validate required variables at startup;
- separate public and private configuration;
- do not expose entire environment objects to the browser;
- do not add `process.env` to responses or logs;
- never log secrets;
- never use a real secret as a production fallback;
- fail clearly when a required secret is missing;
- use explicit prefixes such as `PUBLIC_*`, `CLIENT_*`, and `SERVER_*`.

Do not attempt to hide a secret in frontend code using:

- Base64;
- obfuscation;
- string concatenation or splitting;
- browser-side encryption;
- private JavaScript variables.

Anything included in a browser bundle can be recovered by a user.

## 6. Repository requirements

Every applicable repository must have:

- `.gitignore` entries for local files and secrets;
- `.env.example` or `.env.sample`;
- documentation separating public and private variables;
- environment separation;
- startup configuration validation;
- scripts that do not print secret values;
- branch and pipeline protection;
- a configuration review before deployment.

Do not commit `node_modules`, build directories, framework caches, coverage,
platform local state, or generated artifacts.

## 7. CI/CD and deployment

The pipeline must:

- use CI/CD secrets or OIDC;
- apply least privilege to deployment and runtime identities;
- separate tokens by environment;
- mask secrets in logs;
- block known secret patterns and run secret scanning;
- prevent private-key and service-account commits;
- validate configuration before publishing;
- prevent artifacts containing known private values;
- rotate any exposed secret.

Secret scanning is a second line of defense and does not replace review.

## 8. Secret exposure response

When a secret is exposed:

1. revoke or rotate it immediately;
2. invalidate related sessions and derived tokens;
3. remove the file or reference from the current tree;
4. inspect forks, branches, releases, caches, and deployed artifacts;
5. investigate access logs and misuse;
6. rotate related credentials;
7. fix `.gitignore`, pipeline, and deployment processes;
8. document the incident according to project policy.

Deleting a file in a later commit does not remove it from Git history.

## 9. Git history remediation

If a secret or sensitive file has been committed, it must be removed from the
current repository state and from Git history when cleanup is required.

Before rewriting Git history, the agent must stop and present a clear
confirmation prompt with exactly the following choice:

- **Yes**: rewrite Git history and perform the selected remediation.
- **No**: do not rewrite Git history.

The agent must not execute any destructive or history-rewriting action without
an explicit **Yes** selection from the user. This includes, but is not limited
to, commands or operations that rewrite, replace, prune, or force-update
branches and repository history.

After confirmation, the agent must clearly explain the impact and coordinate
with all users who share the repository before changing shared GitHub branches,
pull requests, forks, tags, releases, clones, or worktrees. Users may need to
rebase or recreate local branches, force-push an approved replacement branch,
re-clone the repository, or discard stale local copies.

The agent must also:

- identify the files or commits that contain the exposure;
- list the repository history-remediation steps before execution;
- distinguish history cleanup from credential rotation;
- warn that rewriting history does not invalidate the exposed secret;
- warn that deleting a file in a later commit does not remove it from existing
  history;
- verify that published artifacts, releases, forks, caches, and branches do not
  retain the secret;
- document the approved coordination and recovery steps for repository
  collaborators.
