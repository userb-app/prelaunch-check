# The 10 checks

For each check: what to look for, how to decide, and a fix prompt template. Adapt the search to the stack you mapped. Use grep/ripgrep across the repo, excluding `node_modules`, `.next`, `dist`, `build` and lockfiles.

---

## 1. Users can't see each other's data

The leak AI builders miss most: every logged-in user can read (or edit) every other user's rows.

**Supabase** (`supabase/migrations/*.sql`, or `schema.sql`):
- List every `create table` in the `public` schema. For each one, find `alter table … enable row level security`. A table without it is ❌ if it holds user data.
- For each `create policy`, read the `using (…)` and `with check (…)`:
  - `using (true)` on `select`, `update` or `delete` of a table with user data → ❌ (everyone sees everything).
  - `using (auth.role() = 'authenticated')` alone → ❌ (any logged-in user sees all rows).
  - Good: `using (auth.uid() = user_id)` or a membership check (`exists (select 1 from members m where m.org_id = t.org_id and m.user_id = auth.uid())`).
  - `using (true)` on a policy `to authenticated` is the one built-in scanners miss: a policy exists, so the advisor is green, but every signed-in user reads every row → ❌.
  - `insert` policies need `with check (auth.uid() = user_id)`, or users can create rows in someone else's name.
  - `update` policies need **both** `using (…)` and `with check (…)`. With `using (auth.uid() = user_id)` alone, a user can rewrite `user_id` / `owner_id` / `tenant_id` on their own row and move it into someone else's account → ❌.
- New tables are the usual miss: tables created by later migrations or raw SQL don't get RLS turned on automatically (the dashboard does it, SQL doesn't). Check every `create table`, including the newest migrations → ❌ for each one without `enable row level security`.
- Views: a `create view` over private tables without `security_invoker = true` runs as its owner and bypasses RLS → ❌. Same for materialized views exposed through the API.
- `security definer` functions bypass RLS. The AI often writes one to "fix" a permission error, which hides the error by skipping the rules. For each one:
  - it's callable at `/rest/v1/rpc/<name>`: `EXECUTE` is granted to `public` by default, so check for `revoke execute on function <name> from public, anon;` (revoking from `anon` alone isn't enough) → ❌ if missing and it touches private data;
  - it must check `auth.uid()` inside before returning or changing rows → ❌ if it doesn't;
  - it should `set search_path = ''` → mention if missing.

**Firebase** (`firestore.rules`): `allow read, write: if true;` or `if request.auth != null;` on user collections → ❌. Good: `if request.auth.uid == resource.data.ownerId` (and `request.resource.data.ownerId` on writes).

**Own API / server code**: routes that load a record by id (`/api/invoices/[id]`, `getNote(id)`) must also filter by the current user or their org. A query by id alone → ❌.

If migrations aren't in the repo (common with Lovable/Bolt), mark ❓ and tell the user: Supabase dashboard → Authentication → Policies, look for tables marked "RLS disabled" and policies whose expression is `true`.

Reading the policies is not proof. Always add to "Check by hand": sign in as two test users in two browsers, copy an id from user A's URL or network tab, and request it as user B, then with no session. Do the same for every view and every `/rpc/` function, not only the tables.

Fix prompt template:
> In `<table>` the <select/update/delete> policy allows <every user / everyone>. Change it so each user can only <read/edit> rows where `user_id = auth.uid()` (or rows of an org they belong to via `<members table>`). Keep the app working for the owner. Show me the SQL migration before applying it.

---

## 2. Private pages are locked on the server, not just hidden

- Find admin and private routes: `/admin`, `/dashboard`, `/settings`, `/crm`, `/billing`, anything named `admin`, `internal`, `staff`.
- Hidden in the menu is not protected. Look for a **server-side** check: Next.js `middleware.ts`, a server component/layout that redirects without a session, a route handler that returns 401/403, an Edge Function that verifies the JWT.
- A check only inside a client component (`useEffect(() => { if (!user) router.push('/login') })`) → ❌: the page and its data requests still load for anyone.
- Admin pages: the check must verify the **role** on the server (a column read on the server, a custom claim, an allow-list), not just "is logged in". `if (user.email === 'me@…')` in client code → ❌.
- API routes and server actions used by those pages need the same check.
- Endpoints meant only for machines (cron jobs, webhooks, internal tasks) must reject requests without their secret. A check like `if (process.env.CRON_SECRET && header !== process.env.CRON_SECRET)` lets everyone in when the variable is missing → ❌. It must fail closed: no secret configured = refuse.
- Internal tools that live in the same app (a CRM, a leads list, an admin export) are the most common miss: the middleware matcher often covers `/app` or `/dashboard` but not `/crm` or `/api/crm`. List every top-level route folder and confirm each one is either public on purpose or protected.

Fix prompt template:
> `<route>` is only protected in the browser. Add a server-side check in `<middleware.ts / the layout / the route handler>` so a request without a session gets redirected to /login (pages) or 401 (API), and only users with role `admin` can open `/admin`. The data behind it must also be refused without a session.

---

## 3. Free accounts can't reach paid features

- Find where the plan lives (`plan`, `tier`, `is_pro`, `subscription_status`, `credits` columns or user metadata).
- Who can write it? If users can update their own row in that table (an RLS `update` policy with `auth.uid() = id` and no column restriction), a user can set `plan = 'pro'` or `role = 'admin'` from the browser → ❌. This is a **grant** problem, not a policy problem: the policy looks correct and the advisors are green. Good: `revoke update on <table> from authenticated; grant update (full_name, avatar_url, …) on <table> to authenticated;` (only the columns users may edit), with plan/role written only by the server or the payment webhook (service role), or kept in a separate table users can't write.
- Same for `role`, `is_admin`, `credits`, `trial_ends_at`, `org_id`: any column that grants power must not be in the user-editable list.
- Premium **fields** hidden only on screen: the UI doesn't show them to free users, but the query still selects them (`select('*')`, or a table free users can read in full). RLS limits rows, not columns, so anyone calling the API directly gets them → ❌. Good: premium data in its own table with a plan check in its policy, a column-level `grant select (…)`, or a server route / RPC that returns only what the plan allows.
- Supabase `user_metadata` is editable by the user → plan stored there is ❌. (`app_metadata` is server-only, fine.)
- Paid features gated only in the UI (`{isPro && <Button/>}`) while the API route or Edge Function does the work without checking the plan → ❌.
- Usage limits (credits, "5 per day") counted in the browser or localStorage → ❌.
- Limits checked in server code but not in the database → ❌ when the browser can also write that table directly (Supabase/Firebase with the public key). Example: a server action refuses the 4th client on the free plan, but the `insert` policy on `clients` only checks `user_id = auth.uid()`, so calling the Supabase API directly creates as many as you want. The limit must live where every write passes: an RLS `with check`, a trigger, or no direct `insert` policy (writes only through the server).

Fix prompt template:
> Users can change their own plan / reach `<paid feature>` without paying because `<reason>`. Move the plan check to the server in `<route/function>` and make `<plan column>` writable only by the server (the payment webhook). Free users should get a clear "upgrade" response, not an error.

---

## 4. No secret keys in the browser

Search the whole repo (not only `.env`) for these patterns. Report file:line and the first 6 characters only.

| Pattern | What it is |
|---|---|
| `service_role`, `SUPABASE_SERVICE_ROLE`, `sb_secret_` | Supabase admin key: bypasses all RLS |
| `sk_live_`, `sk_test_`, `rk_live_` | Stripe secret / restricted keys |
| `sk-` followed by 20+ chars, `sk-proj-`, `sk-ant-` | OpenAI / Anthropic keys |
| `pdl_live_apikey_`, `pdl_sdbx_apikey_` | Paddle API keys |
| `re_` followed by 20+ chars (in Resend code) | Resend API key |
| `AKIA[0-9A-Z]{16}` | AWS access key |
| `-----BEGIN PRIVATE KEY-----` | Private key (e.g. Firebase admin) |

- ❌ if any of these is: in a file that ends up in the browser (client components, `src/` of a Vite/CRA app, anything not server-only), in an env var with a public prefix (`NEXT_PUBLIC_`, `VITE_`, `EXPO_PUBLIC_`, `REACT_APP_`), or hard-coded anywhere in the repo.
- The Supabase **anon / publishable** key (`sb_publishable_`, or a JWT whose role is `anon`) and Stripe **publishable** key (`pk_live_`) are meant to be public. Not a finding on their own (see check 5).
- Calls to OpenAI/Anthropic/etc. made directly from the browser always expose the key → ❌; they belong in a server route or Edge Function.

Fix prompt template:
> The `<key type>` is exposed in `<file>` (it ships to the browser). Move every use of it to the server (`<API route / Edge Function>`), read it from a server-only env var without a public prefix, and tell me to rotate the key in the `<provider>` dashboard because the old one must be treated as leaked.

---

## 5. The public database key only opens public tables

With Supabase/Firebase the browser talks to the database directly with a public key. That's fine only if rules block everything private.

- Combine checks 1 and 4: list tables that are read from client code (`supabase.from('<table>')` in browser files). Each one must have RLS on and owner-scoped policies.
- Tables that should be public (blog posts, public profiles, pricing) can have `using (true)` on `select` only. `insert/update/delete` open to `anon` → ❌.
- Grants: `grant all on … to anon` with RLS off → ❌.
- Storage of contact forms / waitlists: `anon` insert is fine, `anon` select is ❌ (anyone can download every email).

Fix prompt template:
> `<table>` can be <read/written> by anyone holding the public anon key. Enable RLS on it and add policies so `anon` can only <what's needed, e.g. insert into waitlist> and signed-in users only see their own rows.

---

## 6. Private files are in private storage

- Supabase: look for `storage.buckets` inserts / `createBucket(…, { public: true })`, and `getPublicUrl(` calls. Firebase: `storage.rules` with `allow read: if true`.
- ❌ if a public bucket stores private uploads: invoices, IDs, CVs/resumes, contracts, medical or financial documents, private photos, exports.
- A private bucket can still be listed: a `select` policy on `storage.objects` with only `using (bucket_id = '<bucket>')` lets any signed-in user (or anon, if it's `to public`) list and download every file in it → ❌.
- Good: private bucket + `createSignedUrl(…, expiresIn)` + storage policies scoped to the owner's folder (`(storage.foldername(name))[1] = auth.uid()::text`).
- Predictable paths (`/invoices/1.pdf`, `/uploads/<email>.pdf`) in a public bucket are especially bad.

Fix prompt template:
> `<bucket>` is public but stores `<what>`. Make it private, serve files with signed URLs that expire, and add storage policies so each user can only read and write files under their own folder. Update the places that call `getPublicUrl`.

---

## 7. Sign-up and reset emails will actually arrive

- Find how auth emails are sent. Supabase's built-in SMTP is for testing: a few emails per hour, not for launch → ❌ if there's no custom SMTP configured (look in `supabase/config.toml` for `[auth.email.smtp]`, or mark ❓ and say: Supabase → Authentication → Emails → SMTP settings).
- Transactional email code (Resend, SendGrid, Postmark): the `from` address should be on a domain the user owns, not `onboarding@resend.dev` or similar test senders → ❌.

Fix prompt template:
> Auth emails go through `<built-in / test sender>`, which has low limits and lands in spam. Set up `<provider>` with my domain `<domain>` and use it for sign-up, magic link and password reset emails.

---

## 8. Email links point to the real domain

- Search for `localhost`, `127.0.0.1`, `*.vercel.app` / `*.lovable.app` / `*.netlify.app` preview URLs in: `emailRedirectTo`, `redirectTo`, `site_url`, `NEXT_PUBLIC_SITE_URL`, `additional_redirect_urls` in `supabase/config.toml`, OAuth callback settings.
- ❌ if production code builds links from a hard-coded localhost/preview URL. ❓ for dashboard settings (Supabase → Authentication → URL Configuration; Google/GitHub OAuth consoles).
- Supabase's `site_url` is left on its default (`http://localhost:3000`) far more often than people think, and it's what confirmation links fall back to. Common after connecting a custom domain: the app moves, the auth settings still point to the old preview address, and sign-up and reset links go nowhere. Always add this to "Check by hand" if `site_url` isn't set in `supabase/config.toml` for production.
- Prefer `window.location.origin` or an env var set per environment.

Fix prompt template:
> Confirmation and reset emails link to `<wrong URL>`. Build redirect URLs from `<env var / window.location.origin>` and list my production domain in the auth provider's allowed redirect URLs.

---

## 9. Payments are confirmed by the server

- Find the success path after checkout. ❌ if the plan or credits change because the browser reached `/success`, read `?session_id=`, or called an API that trusts a client-sent `plan`/`amount`.
- Find the webhook handler. It must verify the signature:
  - Stripe: `stripe.webhooks.constructEvent(rawBody, sig, secret)` (raw body, not parsed JSON).
  - Paddle: `paddle.webhooks.unmarshal(...)` or HMAC check of `Paddle-Signature`.
  - Lemon Squeezy: HMAC of `X-Signature`.
- No webhook, or a webhook that doesn't verify → ❌. This includes Supabase Edge Functions used as webhooks: they're usually deployed with `--no-verify-jwt` so the provider can call them, which means anyone can call them too, and only the signature check stands between a forged `checkout.session.completed` and a free upgrade.
- Price or amount sent from the client into checkout creation → ❌ (use a server-side price id).
- Idempotency: processing the same event twice shouldn't double credits (nice to have; mention, don't fail).

Fix prompt template:
> The plan is updated from `<browser path>` instead of the payment webhook. Add a webhook route that verifies `<provider>`'s signature with the raw body, updates the plan only there, and ignores events it already processed. The success page should only show a message.

---

## 10. Secrets aren't committed or downloadable

- `.env`, `.env.local`, `.env.production`, `serviceAccountKey.json`, `*.pem` tracked in git (`git ls-files | grep -E '\.env|serviceAccount|\.pem$'`) → ❌.
- `.gitignore` missing `.env*` → ❌ (warn even if nothing is committed yet).
- Files inside `public/` or `static/` are served to everyone: any `.env`, backup, `.sql` dump or JSON with keys there → ❌.
- Secrets with a fallback value in code: `process.env.AUTH_SECRET ?? "dev-secret"`, `|| "changeme"`, or a default JWT/session secret. If the env var is missing in production, sessions are signed with a value that is public in the repo, so anyone can forge a login → ❌ (fail closed: throw if the secret is missing in production). If the code is fine but you can't see the deployed env vars, mark ❓ and tell the user where to confirm them.
- Production source maps (`productionBrowserSourceMaps: true`, `build.sourcemap: true` in Vite) publish the original source → mention as a note, not a ❌, unless secrets are in it.

Fix prompt template:
> `<file>` with secrets is committed to the repo. Remove it from git (keep it locally), add `.env*` to `.gitignore`, and list which keys inside it I need to rotate.

---

## Also worth a look (not one of the 10, mention as a note)

- **Mock data hiding broken queries.** The AI often wraps a fetch in `try/catch` (or `if (!data?.length)`) and falls back to hardcoded sample arrays. The screen looks perfect in preview because the real query is failing. Search for hardcoded sample/demo/mock arrays next to database calls in production code, and suggest showing an empty state or an error instead.
- **Public forms without limits.** A waitlist, contact or sign-up form that writes straight to the database (an `anon` insert policy, or an open API route) with no rate limit, CAPTCHA or honeypot field gets filled by bots within days of launch. Validation in the browser is only UX: the server or the policy has to check the data again.
- **Saves that only look saved.** Client code that calls `supabase.from(…).insert/update/upsert(…)` and shows a success message without checking the returned `error`. When an RLS policy or a storage rule rejects the write, the user sees "Saved!" and nothing is stored. Search for inserts/updates whose result isn't checked, and suggest showing the error instead of the toast.
