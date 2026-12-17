# Mandatory Angular frontend directory architecture

This rule defines where every new component, page, model, enum, constant,
utility, and helper file must be created in this project.

## Root structure

Keep the following structure under `src/app/`:

```text
src/app/
  const/
  core/
  features/
  shared/
  app.component.ts
  app.component.html
  app.component.css
  app.config.ts
  app.routes.ts
```

Do not create application files at the root of a directory that already has a
defined responsibility.

## `const/`

Place application-wide shared constants in `src/app/const/`:

- routes;
- storage keys;
- Firebase paths;
- limits and default values;
- reusable static values, IDs, and durations.

Use English names and export constants from specific files. Re-export related
groups through `index.ts`.

Do not place interface text, models, functions, or mutable configuration in
`const/`.

## `core/`

Place shared application infrastructure in `src/app/core/`:

- data access services;
- initialization and configuration;
- authentication;
- external integrations;
- application-wide technical rules;
- singleton services using `providedIn: 'root'`.

Do not move components, pages, interface text, or models into `core/` without a
technical requirement.

## `shared/models/`

Place all interfaces, types, enums, type aliases, and shared contracts in
`src/app/shared/models/`.

Create one file per model or closely related group:

```text
shared/models/
  academic-user.model.ts
  assessment.model.ts
  exercise.model.ts
  user-status.enum.ts
  index.ts
```

Rules:

- interfaces and types must not remain scattered inside components;
- enums must not be replaced by duplicated unions when they represent real states
  or categories;
- reusable enums, interfaces, and types must be exported through `index.ts`;
- feature-only models may remain in `features/{feature}/models/`;
- models used by two or more features must be placed in `shared/models/`.

## `shared/utils/`

Place reusable functions in `src/app/shared/utils/`.

Use one file per responsibility:

```text
shared/utils/
  date-of-birth.utils.ts
  navigation-access.utils.ts
  rich-text.utils.ts
  track-by.utils.ts
```

Do not create global helpers inside components or services for reusable logic.
Feature-only functions may remain in `features/{feature}/`, but must follow the
same one-responsibility file pattern.

## `shared/components/`

Place components reused across the system in `src/app/shared/components/`.

Every reusable component must have its own folder, including small components:

```text
shared/components/
  app-button/
    app-button.component.ts
    app-button.component.html
    app-button.component.css
  page-shell/
    page-shell.component.ts
    page-shell.component.html
    page-shell.component.css
```

Reusable components must be standalone and separated into:

- `.component.ts`: imports, class, and dependencies;
- `.component.html`: template;
- `.component.css`: component-specific styles;
- `.component.spec.ts`: tests when required.

Do not leave `app-button.component.ts`, `.html`, and `.css` directly under
`shared/components/`.

Do not place a component used by only one page in `shared/components/`. Place it
under `features/{feature}/templates/` instead.

## `features/`

Each feature represents a functional domain and may contain:

```text
features/{feature}/
  pages/
  templates/
  models/
  services/
  utils/
  guards/
```

Create only the directories required by the feature.

### `features/{feature}/pages/`

Place every route-connected screen component in
`features/{feature}/pages/`.

Each page must have its own folder:

```text
features/admin/pages/
  admin-users-page/
    admin-users-page.component.ts
    admin-users-page.component.html
    admin-users-page.component.css
    admin-users-page.component.spec.ts
```

Examples include dashboards, modules, login pages, registration pages,
administrative review pages, and journals.

Do not create administrative components or pages directly under
`features/admin/`. Place them under `features/admin/pages/`.

### `features/{feature}/templates/`

Place reusable sections inside a feature under
`features/{feature}/templates/`.

Each reusable template must have its own folder:

```text
features/auth/templates/
  auth-form-panel/
    auth-form-panel.component.ts
    auth-form-panel.component.html
    auth-form-panel.component.css
```

Suitable contents include:

- feature-specific shells;
- forms reused by multiple pages in the feature;
- feature-specific dialogs and modals;
- feature-specific navigation components.

Move fragments used by two or more features to `shared/components/`.

## Components

Every new Angular component must be standalone.

Every component must have:

- its own folder;
- a file name matching the folder name;
- an external template;
- external styles;
- dedicated copy text files when interface copy is extensive.

Use `templateUrl` and `styleUrl`.

Creating components with `template: \`...\`` or `styles: [...]` is prohibited.

Do not combine layout, navigation, data access, persistence, and form
responsibilities inside one monolithic page. Split them into smaller components
under `templates/` or `shared/components/` when needed.

## Interface copy

Place extensive or repeated interface text in dedicated `.copy.ts` files within
the feature or component.

Do not scatter maintenance text literals across templates.

## Project documentation

Technical documentation must remain in `docs/` at the project root.

`docs/` must contain documentation for usage, architecture, configuration,
development, deployment, and maintenance. Do not place operational documents
under `src/app/`, feature directories, or components.

When creating or changing a feature, flow, integration, persisted model, route,
or relevant technical rule, update or create the corresponding documentation in
`docs/`. Documentation must be concise and include, when applicable:

- feature objective;
- usage flow;
- file structure;
- related routes;
- models and contracts;
- external integrations;
- required configuration;
- execution and validation steps;
- security limitations and considerations.

Reuse existing Markdown files in `docs/` before creating new documents. Do not
duplicate documentation across separate files.
