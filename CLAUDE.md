# CLAUDE.md

Twenty is an open-source CRM — an Nx / Yarn 4 monorepo. Main packages: `twenty-front` (React 18, Jotai, Linaria, Vite), `twenty-server` (NestJS, TypeORM, PostgreSQL, Redis, GraphQL), `twenty-shared` (isomorphic types/utils), `twenty-ui`, `twenty-sdk` (application definitions and runtime), `twenty-cli` (standalone CLI), `twenty-e2e-testing` (Playwright).

Match the surrounding code — the adjacent files in the directory you are editing beat any written rule, including for file naming, which varies by area. For product UI usage, `DESIGN.md` takes precedence over older screens; code remains the source of truth for values and component APIs.

## House rules

Where this repo differs from your defaults:

- Short-form `//` comments, never JSDoc blocks; comment only WHY (a constraint the code cannot express, still true for a reader who never saw your change), never WHAT.
- Types over interfaces (except when extending third-party interfaces); string literals over enums (except GraphQL enums); no `any`; descriptive generics (`TData`, not `T`).
- Named exports only. Functional components only.
- Prefer event handlers over `useEffect` for state updates.
- No abbreviations in names (`fieldMetadata`, not `fm`); constants in SCREAMING_SNAKE_CASE; component props types suffixed `Props`.
- Use existing guards and helpers before writing your own: `isDefined`, `isNonEmptyArray`, `isPlainObject`, … from `twenty-shared/utils`; `isNonEmptyString`, `isString`, `isNull`, `isObject`, … from `@sniptt/guards`. Reimplementing an existing util is the most common AI-authored defect here.
- Lingui for user-facing strings, `doNotTranslate()` from `twenty-shared/i18n` for text that must stay as written (error diagnostics, protocol tokens); Linaria (zero-runtime, styled-components pattern) for twenty-front styling.
- Before building or changing UI in `twenty-front` or `twenty-ui`, read `DESIGN.md` at the repo root.
- For Twenty product concepts, consult `packages/twenty-ui/src/icon/icon-dictionary.md` and use the canonical icon.
- Import icons from `twenty-ui/icon`, never directly from `@tabler/icons-react`; action and status concepts should use their action or status icons.
- Test behavior, not implementation: query by user-visible text/roles, `@testing-library/user-event` for interactions.

## Comment sparingly

Most code is self-explanatory and a comment on it is just noise — cognitive overhead to read and maintenance debt to keep accurate. Only comment code that is genuinely unintuitive or complex: a non-obvious why , a workaround, a subtle invariant, a deliberate deviation from the obvious approach. Do not narrate what the code does — the code already says that. When a comment truly earns its place, keep it as terse as possible. This overrides matching the surrounding file's comment density. Write lean even in a verbose file.

Two or three lines, and a hard ceiling of five. "Terse" is not relative: much of this repo predates the rule and carries paragraph-length comments, so a file you are editing is not evidence of the standard — it is usually the thing the rule exists to stop spreading. If the why will not fit in five lines, the explanation belongs in a module docstring, a README or an ADR, and the comment is one line pointing there.

The same ceiling applies to a comment's neighbours: do not restate one fact in the Dockerfile, the manifest and the code that reads it. Put it once, where a reader hits it first, and let the others be silent.

Docstrings carry the what and the design; they are not exempt from terseness, but they are the right home for anything a comment is too small to hold.

## Commands

```bash
bash packages/twenty-utils/setup-dev-env.sh   # Postgres/Redis + DB init; only for tasks needing a running app
yarn start                                    # front + server + worker

npx jest path/to/file.spec.ts --config=packages/<pkg>/jest.config.mjs   # single test file (preferred)
npx vitest run --root packages/twenty-ui --project unit <file>          # twenty-ui runs on vitest, not jest
npx nx test twenty-server                     # package unit tests (same for twenty-front, ...)
npx nx run twenty-server:test:integration:with-db-reset
npx nx storybook:build twenty-front && npx nx storybook:test twenty-front

npx nx lint:diff-with-main twenty-server      # diff-based lint (fast; add --configuration=fix); run with typecheck after changes
npx nx fmt <pkg>                              # format
npx nx build twenty-shared                    # required before building/testing packages that depend on it
npx nx database:reset twenty-server
npx nx run twenty-front:graphql:generate      # after GraphQL schema changes (--configuration=metadata for metadata schema)
```

## Gotchas

- **`twenty-shared/dist` is per-branch state nothing tracks.** After switching branches or editing `twenty-shared`, run `npx nx build twenty-shared --skip-nx-cache` before trusting any typecheck or test failure in a dependent package.
- **Nx caching can serve a stale pass.** To verify a fix, run `npx tsgo -p tsconfig.json --noEmit` in the package directly rather than `nx typecheck`.
- **Do not commit translation catalogs unless translations are the task.** `lingui extract`/`compile` regenerate `packages/twenty-server/src/engine/core-modules/i18n/locales/*.po` and `locales/generated/*` with thousands of lines of churn as a side effect of touching any `msg` string. The i18n pipeline maintains them; leave them out of your commit.
- **Commit messages must not carry AI attribution.** CI rejects commits containing `@anthropic.com` co-author trailers or "Generated with Claude Code" lines.
- **Upgrade commands** (`packages/twenty-server/src/database/commands/upgrade-version-command/`): add or edit files only under the current `TWENTY_CURRENT_VERSION` directory, with a real epoch-ms timestamp strictly greater than every existing one in that directory — CI enforces both, and the upgrade cursor silently skips a command that sorts before an already-applied one. Instance commands implement `up` and `down`; workspace commands only implement `runOnWorkspace`, since nothing ever runs a `down` on them. Never rewrite committed command logic. Keep command-only helpers and constants in the version folder, never in runtime modules, and never make runtime code branch on migration state. See `packages/twenty-server/docs/UPGRADE_COMMANDS.md`.
- **A workspace upgrade command runs once per workspace (~6k on cloud) on the prod writer.** Never query `information_schema` or `pg_class` by schema alone; see "Keeping workspace commands cheap" in `UPGRADE_COMMANDS.md`.
- **Entity file changes need a generated instance command**: `npx nx run twenty-server:database:migrate:generate --name <name> --type <fast|slow>` (slow = adds a data-backfill step).
- A read-only Postgres MCP server is configured in `.mcp.json` for inspecting workspace data, metadata, and migration results. Writes go through the CLI commands above.
- E2E login: click "Continue with Email" and use the prefilled credentials.

## Fork Apocode2025/twenty: Apotheken-Einsatz

Dieser Fork wird für den internen Betrieb in einer Apotheke vorbereitet. Es geht um personenbezogene und Gesundheitsdaten (DSGVO Art. 9). Datenschutz hat Vorrang vor allen anderen Regeln in dieser Datei.

### Datenschutz-Regeln (verbindlich)

- Niemals echte Personen-, Patienten-, Kunden- oder Mitarbeiterdaten anlegen, in Tests/Seeds/Fixtures verwenden oder committen. Nur synthetische Testdaten, z. B. `max.mustermann@example.com`.
- Keine Secrets, Passwörter, Tokens, Schlüssel oder echten Hostnamen/IPs ins Repo, auch nicht in `.env.example`, Doku oder Commit-Messages. Platzhalter wie `replace_me` verwenden.
- Keine Dumps, Uploads, Logs oder Screenshots mit echten Daten einchecken (`.gitignore` deckt `.env.*`, Schlüssel, Dumps, `.local-storage/`, `/uploads/`, lokale DBs ab).
- Keine Issues, PRs oder Kommentare im Upstream-Projekt (twentyhq/twenty). PRs nur an den Fork: `gh pr create --repo Apocode2025/twenty --base main`. Ohne `--repo` zielt `gh` auf Upstream.
- Nicht direkt auf `main` pushen; immer über Branch + PR.
- Keinen Code einbauen, der Daten an Dritte sendet (Telemetrie, externe CDNs/Fonts, Logo-Dienste, Tracking). Neue ausgehende Verbindungen müssen per Konfiguration abschaltbar sein und hier dokumentiert werden.
- Keine personenbezogenen Daten loggen (keine E-Mails, Namen, Record-Inhalte in `logger.log`).
- Secret-Scan: `.github/workflows/secret-scan.yml` (gitleaks) läuft bei Push und PR. Funde nie per `gitleaks:allow` wegdrücken, sondern Secret entfernen und rotieren.

### Setup in diesem Container (getestet)

Das Repo verlangt Node `^26.5.1` (`.nvmrc`: 26.13.1); mit Node 22 bricht `yarn install` ab. Corepack erreicht `repo.yarnpkg.com` hier nicht, daher das eingecheckte Yarn nutzen:

```bash
export PATH=/opt/node26/bin:$PATH NX_NO_CLOUD=true NX_TUI=false
node .yarn/releases/yarn-4.18.1.cjs install --immutable   # ca. 1 min
npx nx build twenty-shared --skip-nx-cache
npx nx test twenty-shared                                  # 384 Suites / 3656 Tests, ca. 35 s
npx jest <pfad>.spec.ts --config=packages/twenty-server/jest.config.mjs   # einzelner Server-Test, ohne DB
```

Integrationstests und `yarn start` brauchen Postgres/Redis (`packages/twenty-utils/setup-dev-env.sh`) und sind hier nicht eingerichtet.

### Datenschutz-Konfiguration (Server und Worker)

Alle Variablen: `packages/twenty-server/src/engine/core-modules/twenty-config/config-variables.ts`. Die Docker-Compose-Datei reicht die meisten davon nicht durch; unter `environment:` von `server` und `worker` ergänzen.

| Variable | Default | Für Apotheke | Warum |
|---|---|---|---|
| `TELEMETRY_ENABLED` | `true` | `false` | Sendet bei jeder Registrierung E-Mail, Vor- und Nachname, Server-URL an `twenty-telemetry.com` |
| `ALLOW_REQUESTS_TO_TWENTY_ICONS` | `true` | `false` | Browser lädt Logos zu Kunden-Domains von `twenty-icons.com`. `WorkspaceAccentColorPreview.tsx` ignoriert das Flag (nur Einstellungsseite) |
| `MARKETPLACE_CATALOG_SYNC_CRON_ENABLED` | `true` | `false` | Cron ruft `registry.npmjs.org` / `unpkg.com` ab (`APP_REGISTRY_URL`, `APP_REGISTRY_CDN_URL`) |
| `LOG_LEVELS` | `log,error,warn,performance` | `error,warn` | Weniger Inhalt in Logs |
| `EMAIL_DRIVER` | `LOGGER` | `SMTP` (eigener Server) | Sonst landen Einladungs- und Reset-Links im Log |
| `IS_EMAIL_VERIFICATION_REQUIRED` | `false` | `true` | |
| `IS_WORKSPACE_CREATION_LIMITED_TO_SERVER_ADMINS` | `true` | `true` lassen | Dev-`.env.example` setzt `false` |
| `SENTRY_DSN`, `SENTRY_FRONT_DSN`, `CLICKHOUSE_URL`, `ENTERPRISE_KEY`, `CAPTCHA_DRIVER`, KI-API-Keys | leer | leer lassen | Sentry, Analytics, Lizenz-Ping an twenty.com (mit Admin-E-Mail), Captcha bei Google/Cloudflare, Daten an KI-Anbieter |
| `SUPPORT_DRIVER` | `NONE` | `NONE` | Sonst Chat-Widget von frontapp.com |
| `EXCEPTION_HANDLER_DRIVER` | `CONSOLE` | `CONSOLE` | |

Nicht per Konfiguration abschaltbar: KI-Modellkatalog und Provider-Logos von `models.dev` (KI-Provider-Verwaltung im Admin-Panel und Provider-Icons im Frontend). Daher zusätzlich Egress-Firewall mit Default-Deny; nur eigenen SMTP/IMAP freigeben.

Weitere Defaults mit Risiko:
- `packages/twenty-docker/docker-compose.yml` fällt auf `PG_DATABASE_PASSWORD=postgres` zurück, nutzt `TAG=latest` und bindet Port 3000 auf allen Interfaces. Passwort und `ENCRYPTION_KEY` zufällig setzen, Image-Version pinnen, Port nur an localhost/Reverse-Proxy binden.
- `packages/twenty-server/.env.example` ist nur für Entwicklung (`APP_SECRET=replace_me...`, `postgres:postgres`, `SIGN_IN_PREFILLED=true`, `NODE_ENV=development`).
- `workspace:seed:dev` legt Demo-Nutzer mit bekanntem Passwort an; nie gegen eine produktive DB ausführen.
