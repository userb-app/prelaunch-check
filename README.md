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

### Claude Code

```
/plugin marketplace add userb-app/prelaunch-check
/plugin install prelaunch-check@userb
```

Or copy the folder by hand: put [`skills/prelaunch-check`](skills/prelaunch-check) in `~/.claude/skills/` (all your projects) or in `.claude/skills/` inside your project.

Then ask: *"check my app before launch"*.

### Claude.ai (web and desktop)

1. Download [`dist/prelaunch-check.zip`](dist/prelaunch-check.zip).
2. Settings → Capabilities → Skills → Upload skill.
3. Upload your code (or connect the repo) and ask: *"check my app before launch"*.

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
