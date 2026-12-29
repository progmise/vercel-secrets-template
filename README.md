# vercel-secrets-template

Template repo for **Secrets components** on the progmise platform — per-environment
secret declaration repos. Declares which secret env
vars exist per environment; deploying a version resolves each name from the
platform credential store (Supabase Vault) and upserts it as a `sensitive`
environment variable on the target Vercel project. No application code —
and **no secret values ever live here**.

## Layout

```
secrets/
  cert/secrets-cert.yaml      # declared secret names for 'cert'
  pre/secrets-pre.yaml
  pro/secrets-pro.yaml
version.txt                   # release version (semver, bumped per release)
.github/workflows/            # thin callers → reusable-workflows sec-* @v1
```

One folder per manifest environment (`secrets/<env>/secrets-<env>.yaml`).
Each file declares the component it configures plus a names-only list:

```yaml
application: my-api          # component these secrets configure
secrets:
  - name: APIGEE_TOKEN_CLIENT_SECRET
  - name: REDIS_PASSWORD
```

`application` must be identical in every env file — it scopes which
credential-store entry the deploy resolves.

## Where the values live

Secret values are loaded through the dashboard's **Seguridad** view into
Supabase Vault under the applicativo key `<APP>__<ENV>` (env-var-normalized
application name, env uppercased — e.g. `MY_API__PRO`). The value is a
`{NAME: value}` map holding one entry per declared name. The deploy
workflow reads it server-side via `SUPABASE_URL` +
`SUPABASE_SERVICE_ROLE_KEY` and pipes the values straight into the Vercel
upsert — they are never committed, logged, or returned to the browser.

Environment access is role-gated: `developer` members can load `cert` and
`pre` values; `pro` requires `technical-lead` or `product-owner`.

## How it deploys

`deploy.yml` (manual dispatch or via the app-model orchestrator) takes
`version`, `environment`, `ci_id` and `project`. The orchestrator derives
`project` from the manifest's `infrastructures[].properties.project` — the
Vercel project this component feeds. `sec-deploy` then:

- resolves every declared name from the credential store — a missing value
  **fails the deploy** (load it in Seguridad first);
- upserts each as a `sensitive` env var (write-only, masked in Vercel);
- `pro` → Vercel target `production`; any other env → `preview`.

## Rules

- **Never commit secret values** — the declaration files list names only.
  `sec-config.py validate` rejects any `value:`/`key:` entries.
- Keep the name set identical across all env files (CI enforces parity).
- On any change, cut a release (`release.yml`) and bump the component's
  `version` in the app-model OAM — its PR validates the tag exists.

## Flow

Seguridad view → values into the credential store. Separately: PR → `ci.yml`
(declaration validation) → merge → `release.yml` (tag + GitHub Release —
version lives in `version.txt`) → `deploy.yml` / orchestrator dispatches per
`ci_id` → secrets upserted into the target Vercel project.

Registering a secrets component in the app-model OAM looks like:

```yaml
  - name: loans-api-secrets
    repo: progmise/loans-api-secrets
    version: "0.1.0"
    type: secrets               # no docker image — the deployable unit is secrets/
    needs: []                 # env bindings live in this repo's .deploy/cd/{env}/cd.yml
  - name: loans-api
    ...
    needs: [loans-api-secrets]  # secrets land before the app deploys
```

Required repo secrets/vars: `VERCEL_TOKEN` + `SUPABASE_SERVICE_ROLE_KEY`
(secrets), `VERCEL_ORG_ID` + `SUPABASE_URL` (vars).
