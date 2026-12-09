# Scalekit Auth.js example: Next.js → Scalekit SSO

A Next.js app that signs a user in with Scalekit SSO through Auth.js (next-auth). Scalekit handles login, so the app does not store a Scalekit token of its own.

**Apps:** this app · **Scalekit:** SSO, sessions

## Run it with your agent

Paste this into your coding agent (Claude Code, Codex, Cursor…). It clones the repo if you haven't:

```text
Run the Scalekit example at https://github.com/scalekit-developers/scalekit-authjs-example.
If the current folder isn't this example in a clone of that repo, run
`git clone https://github.com/scalekit-developers/scalekit-authjs-example.git` and `cd scalekit-authjs-example`.
Then install Scalekit's setup skill there with
`npx skills add scalekit-inc/authstack --skill setup-saaskit`,
and follow "How to run this example" in that folder's AGENTS.md.
```

Your agent asks you to paste your Scalekit API credentials into `.env` yourself, so they never pass through the chat.

**Expected result:** open http://localhost:3000 and use Sign In. The browser goes to your environment's authorize URL. Sign in with any `@example.com` address, complete Scalekit's SSO simulator, and the header shows the signed-in user. The dashboard Redirect URI is `http://localhost:3000/auth/callback/scalekit`.

Your agent reads [`AGENTS.md`](AGENTS.md) for the connections, env vars, expected output, safe-first-run rules and gotchas.

## Prerequisites

- Node.js 20+ and [pnpm](https://pnpm.io)
- A [Scalekit](https://scalekit.com) account

## Run it yourself

Clone the repo:

```bash
git clone https://github.com/scalekit-developers/scalekit-authjs-example.git
cd scalekit-authjs-example
```

1. In the Scalekit dashboard, open **Developers → Settings → API Credentials** and copy the environment URL, client ID and client secret. Under **Authentication → Redirect URLs**, add `http://localhost:3000/auth/callback/scalekit`.
2. `cp .env.example .env`. Paste the three Scalekit values. Generate `AUTH_SECRET` with `npx auth secret` and paste that too. `AUTH_SCALEKIT_CONNECTION_ID` is optional (Organizations → your org → Connections, a `conn_…` id). Each variable has a one-line comment.
3. Install and run:

   ```bash
   pnpm install
   pnpm dev
   ```

4. Open http://localhost:3000 and click **Sign In**.

## How it works

| Step | What happens | Where |
|---|---|---|
| 1 | Sign In calls Auth.js `signIn` for the Scalekit provider | `components/auth-components.tsx`, `auth.ts` |
| 2 | Auth.js redirects to the environment's authorize URL with scope `openid email profile` | `providers/scalekit.ts` |
| 3 | Scalekit redirects to `/auth/callback/scalekit`. Auth.js stores a JWT session | `basePath: "/auth"` |

`providers/scalekit.ts` is a local copy of the Scalekit Auth.js provider, the same shape as [nextauthjs/next-auth#13392](https://github.com/nextauthjs/next-auth/pull/13392). When that provider ships in `next-auth`, delete the file and import `Scalekit` from `next-auth/providers/scalekit` in `auth.ts`.

## Troubleshooting

| Symptom | Fix |
|---|---|
| `redirect_uri` mismatch | The dashboard URL must be `http://localhost:3000/auth/callback/scalekit` |
| Missing secret | Set `AUTH_SECRET` in `.env` (`npx auth secret`) |
| Sign-in does not leave localhost | `SCALEKIT_ENVIRONMENT_URL` is the OIDC issuer. Auth.js loads `/.well-known/openid-configuration` from it |

## Files

`auth.ts` (Auth.js config) · `providers/scalekit.ts` (OIDC provider) · `.env.example` · `app/auth/[...nextauth]/route.ts`

Auth.js: `next-auth` beta. No Scalekit Node SDK in this repo.
