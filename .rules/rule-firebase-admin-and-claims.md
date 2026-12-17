# Firebase and Firebase Admin operational rule

This rule applies to Firebase configuration, Firebase Authentication, Realtime
Database, Security Rules, Admin SDK scripts, custom claims, emulator workflows,
and administrative credentials.

It is mandatory for Claude, Cursor, Microsoft Copilot, and all other agents
working in this repository.

## 1. Architecture boundary

This Angular project is a browser application. It must never contain a Firebase
service account key, private key, client secret, refresh token, administrator
access token, or unrestricted Firebase Admin credential.

The browser may use only public Firebase web configuration:

- `apiKey`;
- `authDomain`;
- `projectId`;
- `storageBucket`;
- `messagingSenderId`;
- `appId`;
- public App Check configuration where required.

These values identify the Firebase project. They do not grant administrative
access by themselves.

Administrative operations must be performed through provider authorization,
Firebase Security Rules, Firebase Authentication, server-side trusted code, or
controlled scripts executed outside the browser.

## 2. `grant-admin-claim.cjs`

The file
`src/app/core/firebase/scripts/grant-admin-claim.cjs`
is a local administrative utility. It is not application UI, not a browser
module, and not a reusable Angular service.

Purpose:

- read a Firebase Authentication UID from the command line;
- read `VITE_FIREBASE_PROJECT_ID` from `.env.local`;
- initialize Firebase Admin using Application Default Credentials;
- obtain the target Firebase user;
- merge and preserve existing custom claims;
- set `admin: true`;
- verify that the execution finished for the intended project.

The script exists because Custom Claims are the only recommended administrative
mechanism that can be assigned by Firebase Admin outside browser code. It must
not grant privileges by modifying localStorage, Angular environment objects,
frontend state, or application defaults.

The script must not be:

- imported by Angular components;
- bundled by Angular;
- included in browser assets;
- copied into `src/app/features`;
- executed in a route, guard, component, or service;
- used by an unauthenticated endpoint;
- used by a browser-visible function.

## 3. Required location

The script must remain in:

```text
src/app/core/firebase/scripts/grant-admin-claim.cjs
```

The script may use:

- `package.json` script entry;
- server-only Node.js dependencies;
- `.env.local` for the public project ID;
- environment variables provided to the Node.js process;
- Application Default Credentials;
- an external service-account JSON file outside the repository.

The script must not contain a hard-coded private key or project credential.

## 4. Firebase Admin credentials

Firebase Admin credentials are private secrets.

For example, a service-account credential follows this generic pattern and must
remain outside the repository:

```text
<external-directory>/<firebase-project>-firebase-adminsdk-<identifier>.json
```

The exact filename may contain the project and `firebase-adminsdk`, but the file
content must not be committed, copied into Angular environment files, exposed
through `VITE_*`, written into frontend JavaScript, uploaded to Hosting,
included in screenshots, or sent through chat, tickets, issues, or logs.

Preferred credential sources:

1. Google Application Default Credentials;
2. workload identity or federated identity;
3. `GOOGLE_APPLICATION_CREDENTIALS` pointing to an external credential file;
4. a platform secret manager;
5. environment variables injected only into a trusted server or local shell.

Do not use Firebase Admin SDK or a service-account key in browser code.

## 5. Using the credential locally

Set the credential path only in the local PowerShell session:

```powershell
$env:GOOGLE_APPLICATION_CREDENTIALS =
  "<external-service-account-key-path>"
```

Create or confirm `.env.local` with only the public project identifier:

```env
VITE_FIREBASE_PROJECT_ID=<firebase-project-id>
```

Execute the claim script from the project root:

```powershell
npm run admin:grant -- "<firebase-auth-uid>"
```

Example package script:

```json
{
  "scripts": {
    "admin:grant": "node src/app/core/firebase/scripts/grant-admin-claim.cjs"
  },
  "devDependencies": {
    "firebase-admin": "^14"
  }
}
```

Before execution, verify:

- the UID belongs to the intended Firebase user;
- the project ID belongs to the intended environment;
- the credential is active and least-privileged;
- no terminal output contains private key content;
- no browser process or frontend build is involved.

After success, the user must sign out and sign in again to obtain a refreshed
ID token containing the new claim.

## 6. Claim authorization model

The script assigns:

```text
admin: true
```

The application and Firebase Security Rules must verify authorization server-side
or through the persisted profile and Firebase claims. The claim must not be trusted
solely because a frontend state or DOM element presents an admin link.

Frontend behavior may use the claim to improve navigation, but provider rules
remain the security boundary.

## 7. Repository protection

Ignore service-account JSON and private-key files:

```gitignore
.env
.env.*
!.env.example
!.env.sample
src/assets/env.local.js
src/environments/*.local.ts
*firebase-adminsdk*.json
*service-account*.json
*.pem
*.p12
**/*.secret.*
```

Never add these files to Git, source maps, Angular assets, Hosting output,
screenshots, tickets, tests, or documentation.

## 8. Security Rules

Firebase Realtime Database, Firestore, Storage, and callable functions must verify
authorization independently.

Rules must:

- reject unauthenticated access;
- enforce `auth.uid` for per-user data;
- validate admin status using the persisted role, custom claim, or an audited
  server-side mechanism;
- prevent a student or untrusted frontend state from changing roles or claims;
- preserve `createdAt`, `createdBy`, `updatedAt`, and `updatedBy` when required;
- minimize every administrative read and write.

Never grant broad database access only because the browser loads a public Firebase
configuration.

## 9. Credential exposure response

If a service-account key is exposed:

1. revoke or delete the key in Google Cloud immediately;
2. create a replacement credential only if needed;
3. rotate the affected Firebase/GCP credentials;
4. inspect Firebase Authentication logs and GCP audit logs;
5. remove the key from the current repository and deployed artifacts;
6. inspect Git history, branches, releases, caches, and public copies;
7. follow the repository history-remediation confirmation workflow;
8. use a secret-scanning and credential-alerting process.

Deleting a file in a later commit does not remove it from Git history.

Do not rewrite Git history without explicit confirmation following the
repository-secrets rule.

## 10. Agent implementation requirements

When an agent modifies Firebase integration:

- classify every value as public identifier, public client config, private secret,
  or sensitive data;
- keep private credentials outside `src/`;
- keep Firebase Admin SDK code outside Angular browser components;
- keep the claim script server/local-only;
- never include the JSON key content in source code or documentation;
- never place secrets in `VITE_*`, `NEXT_PUBLIC_*`, `NUXT_PUBLIC_*`,
  `environment.ts`, `environment.prod.ts`, HTML, CSS, or bundles;
- update `.gitignore`, environment examples, Security Rules, and documentation;
- validate the Firebase project and UID before execution;
- fail closed when credentials or project IDs are missing;
- never execute a destructive history rewrite without explicit confirmation.
