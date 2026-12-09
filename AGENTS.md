# AGENTS.md: Scalekit Auth.js example (scalekit-authjs-example)

Next.js app that signs users in with Scalekit SSO through Auth.js (next-auth): the Sign In button starts the Scalekit OIDC provider, and the header shows the session. Entry point: `auth.ts`.

## How to run this example
1. Install Scalekit's setup skill: `npx skills add scalekit-inc/authstack --skill setup-saaskit`, then read `.agents/skills/setup-saaskit/SKILL.md`. This example's code is complete, so the skill's part is the dashboard: where the API credentials live, and how to set up the redirect URI below. Step 2 is how the credentials reach `.env`.
   Done when: `.agents/skills/setup-saaskit/SKILL.md` exists.
2. Run `cp .env.example .env`. The developer pastes the three `SCALEKIT_` values into `.env` themselves. Ask them for the other values in the env table, and write those in.
   Done when: `diff <(grep '^SCALEKIT_' .env.example) <(grep '^SCALEKIT_' .env) | grep -c '^>'` prints 3 (all three changed from the samples) and every required variable has a value. These commands print counts only; values stay in `.env`.
3. The developer adds the Redirect URI below under Authentication → Redirect URLs in the Scalekit dashboard.
   Done when: they confirm it is saved.
4. Run the "Setup and run" commands, then open the login page.
   Done when: the output matches "Expected output". Give the developer the test login below.

When a run fails, give the developer the printed message and its next step. Fixes belong in their dashboard or `.env`; the code stays as cloned.

## Scalekit setup
| Setting | Value |
|---|---|
| Redirect URI | `http://localhost:3000/auth/callback/scalekit` |
| Login request | `POST http://localhost:3000/auth/signin/scalekit callbackUrl=http://localhost:3000` |
| Scopes | `openid email profile` |
| Test login | In a development environment, sign in with any `@example.com` email address. Scalekit's Test Organization sends it to the SSO simulator; fill in the form and submit |

No extra organization or SSO connection. `AUTH_SCALEKIT_CONNECTION_ID` is optional: when set, `providers/scalekit.ts` adds `connection_id` on the authorize URL. Auth.js `basePath` is `/auth`, so the callback path is `/auth/callback/scalekit`. Scopes are `openid email profile` in that provider.

## Env vars (`cp .env.example .env`)
| Name | Where to get it | Required |
|---|---|---|
| `SCALEKIT_ENVIRONMENT_URL`, `SCALEKIT_CLIENT_ID`, `SCALEKIT_CLIENT_SECRET` | app.scalekit.com → Developers → Settings → API Credentials. The developer pastes these. The environment URL is the OIDC issuer | yes |
| `AUTH_SECRET` | Auth.js session secret. Generate with `npx auth secret` and paste it | yes |
| `AUTH_SCALEKIT_CONNECTION_ID` | Optional connection id (`conn_…`) from Organizations → your org → Connections | no |
| `AUTH_DEBUG` | Set to `1` for Auth.js debug logs | no |
| `AUTH_KV_REST_API_URL`, `AUTH_KV_REST_API_TOKEN` | Vercel KV, only when `VERCEL` is set | no |
| `THIRD_PARTY_API_EXAMPLE_BACKEND` | Backend for the catch-all proxy. The route has a default | no |

## Setup and run (from this folder)
```bash
pnpm install
pnpm dev
```

## Expected output
Next.js prints a ready line for http://localhost:3000. Click Sign In. That button is a server action and skips the CSRF check. After the simulator login, the header shows the signed-in user.

No single request without a cookie reaches `/oauth/authorize`. `GET /auth/signin/scalekit` is 302 to `/auth/error` (UnknownAction). The login request above, with no cookie, is 302 to `/auth/signin?error=MissingCSRF`. The same POST after `GET /auth/csrf`, sending that cookie, is 302 to `/oauth/authorize`.

## Scalekit calls
Auth.js OIDC provider in `providers/scalekit.ts` (issuer, client id, client secret, scope `openid email profile`). No `@scalekit-sdk/node` calls. The provider file is a local copy until Auth.js ships one.

## How to adapt
- Add a scope: change `scope` in `providers/scalekit.ts`.
- Force a connection: set `AUTH_SCALEKIT_CONNECTION_ID`. To force an organization, pass `organizationId` into `Scalekit({...})` in `auth.ts` (`organization_id` on the authorize URL).

## Gotchas
- `redirect_uri` mismatch: the Redirect URI in `.env` must match the dashboard entry exactly, including the port and path.
- The Redirect URI is fixed by `basePath: "/auth"` in `auth.ts`: `http://localhost:3000/auth/callback/scalekit`. It is not an env var.
- Next.js reads `.env`. This repo's sample file is `.env.example`, not `.env.local.example`.
- Replace `AUTH_SECRET` before you rely on the session. The sample is a placeholder.
