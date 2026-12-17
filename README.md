# Pre-launch check

**A skill that reviews your AI-built app's code before real users touch it.**

Built your app with Lovable, Bolt, Cursor, v0, Replit or Claude Code? The AI made the screens you asked for. What it often misses is what you didn't ask for: who can see what, what works without a login, and what a curious user can reach directly.

Ask your AI *"check my app before launch"* and it goes through 10 checks on your code and gives you a table like this:

| # | Check | Result | Where |
|---|-------|--------|-------|
| 1 | Users can't see each other's data | ❌ | supabase/migrations/0003_notes.sql:12 |
| 2 | Private pages locked on the server | ✅ | middleware.ts:8 |
| 4 | No secret keys in the browser | ❌ | src/lib/ai.ts:3 (`sk-pro…`) |
| 7 | Sign-up emails will arrive | ❓ | Check Supabase → Authentication → SMTP |

Every ❌ comes with a fix prompt you can paste back into your AI builder.

## Example: a real run

We ran it on a small demo CRM (Next.js + Supabase) that has three bugs on purpose. With no hints, it found all three:

```
## Pre-launch check: Cartera

Next.js 15 (server components + server actions) + Supabase (auth + 3 tables in migrations), no payments or storage code.

| # | Check                                         | Result | Where                                                        |
|---|-----------------------------------------------|--------|--------------------------------------------------------------|
| 1 | Users can't see each other's data             | ❌     | supabase/migrations/20261101000000_clientes.sql:12-13       |
| 2 | Private pages locked on the server            | ✅     | app/page.tsx:17, app/reportes/page.tsx:12                    |
| 3 | Free accounts can't reach paid features       | ❌     | app/reportes/page.tsx:12 (no plan check); clientes.sql:14-15 |
| 4 | No secret keys in the browser                 | ✅     | only the public URL and anon key                             |
| 5 | Public database key only opens public tables  | ❌     | clientes.sql:13 + open sign-up                               |
| 6 | Private files in private storage              | n/a    | no storage                                                   |
| 7 | Sign-up and reset emails will arrive          | ❓     | supabase/config.toml:238 (custom SMTP commented out)         |
| 8 | Email links point to the real domain          | ❓     | supabase/config.toml:160 (127.0.0.1, local values)           |
| 9 | Payments confirmed by the server              | n/a    | no payment code yet                                          |
| 10| Secrets not committed or downloadable         | ✅     | .env* ignored, only .env.example tracked                     |

### Fix first

**Users can't see each other's data (#1, #5)**: the select policy on `clients` is
`using (true)`, so every signed-in user sees every other user's clients. Sign-up is
open, so anyone can create an account and read the whole table with the public key.
Fix prompt:
> In supabase/migrations/20261101000000_clientes.sql the select policy "Clients: select"
> uses `using (true)`. Add a new migration that drops it and creates one so each user
> can only read rows where `user_id = auth.uid()`. Show me the SQL before applying it.

**Free accounts can't reach paid features (#3)**: /reportes is a Pro feature but only
hidden in the menu; the page checks the session, not the plan. The 3-client limit is
only checked in the server action, while the insert policy lets a free user add as many
clients as they want by calling the Supabase API directly.
Fix prompt:
> In app/reportes/page.tsx, read the user's plan on the server and send free users to
> /planes. Then enforce the 3-client limit in the database (insert policy or a before
> insert trigger), not only in lib/actions.ts. Show me the SQL before applying it.
```

## The 10 checks

1. **Users can't see each other's data**: Supabase RLS policies, Firebase rules, API routes that load by id
2. **Private pages are locked on the server**, not just hidden in the menu
3. **Free accounts can't reach paid features**, and users can't edit their own plan
4. **No secret keys in the browser**: `service_role`, `sb_secret_`, `sk_live_`, OpenAI keys…
5. **The public database key only opens public tables**
6. **Private files are in private storage**: invoices, IDs, CVs
7. **Sign-up and reset emails will actually arrive**: no test sender at launch
8. **Email links point to your real domain**, not localhost or a preview URL
9. **Payments are confirmed by the server**: verified webhooks, not the success page
10. **Secrets aren't committed or downloadable**: `.env` in git or in `public/`

Details, what counts as a fail and the fix prompts: [`references/checks.md`](skills/prelaunch-check/references/checks.md).

## Safe by design

- **Read-only.** It doesn't edit, install, migrate or deploy anything. At the end it offers fixes and applies them only if you say yes, one at a time.
- **Never prints your keys.** Only the file, the line and the first 6 characters.
- **Doesn't touch production.** It reads your code. No requests to your live app, database or payment provider.
- **Says "can't tell" instead of guessing** when the answer lives in a dashboard setting outside your repo.

## Install

### Claude Code (terminal or editor extension)

In the Claude Code CLI or the VS Code / JetBrains extension:

```
/plugin marketplace add userb-app/prelaunch-check
/plugin install prelaunch-check@userb
```

Or copy the folder by hand: put [`skills/prelaunch-check`](skills/prelaunch-check) in `~/.claude/skills/` (all your projects) or in `.claude/skills/` inside your project.

Then ask: *"check my app before launch"*.

### Claude.ai and the Claude app (web, desktop, Claude Code on the web)

The `/plugin` commands above only work in the terminal. In the Claude app, upload the skill instead:

1. Download [`dist/prelaunch-check.zip`](https://github.com/userb-app/prelaunch-check/raw/main/dist/prelaunch-check.zip).
2. Settings → Capabilities → Skills → Upload skill, and pick the zip.
3. Open a chat or a Claude Code session on your repo and ask: *"check my app before launch"*.

### Cursor

Copy [`cursor/prelaunch-check.mdc`](cursor/prelaunch-check.mdc) to `.cursor/rules/` in your project, then ask in chat: *"@prelaunch-check review my app before launch"*.

### Any other AI agent

Paste the contents of [`cursor/prelaunch-check.mdc`](cursor/prelaunch-check.mdc) into the chat along with *"follow these instructions on my repo"*.

## What a code review can't see

A code review reads the repo. It can't see:

- **What's actually deployed**: env vars in your hosting dashboard, policies changed in the Supabase dashboard, a different branch.
- **How the live app behaves with two real accounts**: one user opening another user's item by its address, a signed-out visitor typing `/admin`.
- **What visitors get**: broken buttons, screens that don't fit a phone, errors in the console.

For that, [UserB](https://userb.app/?utm_source=prelaunch-check&utm_medium=github) tests your live app from the outside. The free check opens every page on 11 screen sizes and taps the buttons. The paid audit also signs in with two test accounts to check whether one can see the other's data.

## Guides

Each check has a longer, plain-language guide:

- [10 checks before real users touch your AI-built app](https://userb.app/en/guides/pre-launch-checklist-ai-built-app)
- [Supabase: users can see other users' data](https://userb.app/en/guides/supabase-users-see-other-users-data)
- [Lovable admin page without login](https://userb.app/en/guides/lovable-admin-page-without-login)
- [Is the Supabase anon key safe?](https://userb.app/en/guides/is-supabase-anon-key-safe)
- [Free users can access paid features](https://userb.app/en/guides/free-users-access-paid-features)
- [Supabase service_role key in the browser](https://userb.app/en/guides/supabase-service-role-key-in-browser)

## Contributing

Found a false positive, or a leak pattern that's missing? Open an issue or a pull request.

## License

MIT

## Run the crash test yourself (open source)

The engine behind UserB's crash test is open source: [userb-app/crash-test](https://github.com/userb-app/crash-test) (AGPL-3.0). Run it from your machine or your CI:

```bash
npx playwright install chromium
npx @userb/crash-test https://my-app.lovable.app
```

## UserB Crash Lab connector for Claude

UserB also runs a remote MCP connector, so Claude can crash-test a published app for you and bring back what to fix.

- **Server URL:** `https://userb.app/api/mcp` (Streamable HTTP, no account or sign-in needed)
- **Add it in Claude:** Settings → Connectors → Add custom connector → paste the URL.
- **Try:** "Crash-test https://my-app.lovable.app before I launch it."

| Tool | What it does |
|---|---|
| `crash_test(url, language?)` | Starts a free crash test of a public web app and returns a `check_id`. Takes about 2–5 minutes. |
| `get_report(check_id, language?, include_prompts?)` | Returns the dents found, how each area held up, what to fix first with a suggested prompt for your AI builder, and a link to the full report with screenshots. `include_prompts: false` gives a shorter summary. |

**What it tests:** the app on 12 phone, tablet and desktop screens; every button, menu and search box; broken pages, errors and links; and what anyone can see from outside (secret keys in browser code, private pages open without sign-in, public files).

**Safe on production:** read-only. It never submits forms, sends POST requests, signs in or changes data. Secret keys it finds are never shown, only flagged. It only tests public addresses (no localhost or private IPs).

**Troubleshooting:** if a test can't finish, the app didn't load in time or showed a bot-protection screen (Cloudflare, Vercel): make sure the address is public, or test a preview address. If `get_report` says it's still running, wait about a minute and ask again.

**Limits:** up to 3 tests per site per day (a test from the last 24 hours is reused) and a daily cap for the connector.

**Privacy:** [userb.app/en/privacy](https://userb.app/en/privacy) · **Terms:** [userb.app/en/terms](https://userb.app/en/terms) · **Support:** hola@userb.app
