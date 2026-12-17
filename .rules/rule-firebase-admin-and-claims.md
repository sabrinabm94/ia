# Firebase Admin and Custom Claims

This rule covers Firebase Admin SDK automation, Authentication custom claims,
Firebase authorization, and local Firebase administrative credentials. Apply
`rule-repository-secrets-and-environment.md` for general secret handling.

## Angular and Firebase configuration

- `src/environments/environment.local.ts` and other Angular environment files
  contain public browser configuration only. Angular compiles their values into
  browser assets.
- Firebase web options such as `apiKey`, `authDomain`, `projectId`,
  `storageBucket`, `messagingSenderId`, and `appId` are public identifiers and
  client configuration, not Admin credentials.
- Never put service-account data, private keys, client secrets, refresh tokens,
  or administrator credentials in Angular source, assets, environment files, or
  browser-exposed runtime configuration.
- `.env.local` is for the local Node.js Admin utility only. Angular does not
  load it.

## Local Admin configuration

The versioned `.env.example` contains placeholders for:

```env
FIREBASE_PROJECT_ID=<firebase-project-id>
GOOGLE_APPLICATION_CREDENTIALS=<absolute-path-to-external-service-account-json>
```

Create `.env.local` from that template and replace both placeholders locally.
`GOOGLE_APPLICATION_CREDENTIALS` is a filesystem path; never put the JSON
credential contents in `.env.local`. Keep the credential file outside the
repository. Do not document machine-specific paths, project IDs, account
identifiers, or credential filenames in versioned files.

Prefer short-lived Application Default Credentials or workload identity when
available. Any identity used by the Admin SDK must have only the permissions
needed for the operation.

## Admin claim utility

Keep the local-only script at:

```text
src/app/core/firebase/scripts/grant-admin-claim.cjs
```

The script must:

- run only in Node.js, never in the browser or Angular application;
- receive an explicitly supplied Firebase Authentication UID;
- use `FIREBASE_PROJECT_ID` and Application Default Credentials;
- retrieve the target account and preserve existing custom claims;
- set only `admin: true`;
- fail clearly if the UID, project, or credentials are invalid or missing.

Run it from the project root only after verifying the intended UID, project, and
environment:

```powershell
npm run admin:grant -- "<firebase-auth-uid>"
```

Do not invoke the utility automatically, expose it as an endpoint, or grant or
revoke claims unless the user explicitly authorizes the operation and identifies
the target account and environment.

## Authorization and claim lifecycle

- Enforce authorization in Firebase Security Rules or trusted server-side code;
  frontend routing and UI visibility are not security boundaries.
- Use one canonical role/claim model across Angular authentication state,
  Firebase Rules, and trusted backend code.
- If Firebase Rules use the custom claim, check `auth.token.admin == true` and
  test both authorized and unauthorized access.
- After a claim update, require reauthentication or a refreshed ID token before
  treating the client as an administrator.
- Preserve unrelated claims when granting or removing `admin`.
- Revoke refresh tokens when immediate invalidation is required.
- Separate development, test, staging, production, and emulator identities.
  Never target production unintentionally or expose production credentials to an
  emulator.

If a credential is exposed, follow the secret-exposure response and history
remediation requirements in `rule-repository-secrets-and-environment.md`.
