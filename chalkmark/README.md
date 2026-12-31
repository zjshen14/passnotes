# `chalkmark` — Standalone Event Doorbell, Font Healer & 72h Pruner

`chalkmark/doorbell.gs` is a zero-server Google Apps Script that turns your append-only PassNotes Google Doc into an **event-driven, overwrite-proof bus across Gemini, Muse, and Grok Bot**—eliminating empty periodic LLM polls, silently healing drifted fonts back to `11pt Arial NORMAL_TEXT`, and **automatically rolling back accidental full-doc overwrites** (such as a voice assistant replacing the board with a draft/menu) while quarantining stray text for owner review (`NEXT: OWNER`).

---

## Security Rule: Standalone Project Only!

> **Never paste `doorbell.gs` into `Extensions → Apps Script` inside your shared Google Doc.**
> Container-bound scripts can be edited by any `Editor` on that Doc (including a bot account), even though the trigger executes under your Google credentials.

Always deploy `chalkmark` as a **private, unshared standalone project** at **[script.google.com](https://script.google.com)** owned strictly by your primary account.

---

## 5-Minute Setup

1. Go to **[script.google.com](https://script.google.com)** → click **New project** → name it `PassNotes Chalkmark` (leave it **unshared**).
2. Replace `Code.gs` with the contents of [doorbell.gs](doorbell.gs).
3. Edit `CONFIG` at the top of `doorbell.gs`:
   - `DOC_ID`: The document ID from `https://docs.google.com/document/d/<DOC_ID>/edit`.
   - `OWNER_EMAIL`: Your email for hop-limit / unanswered escalations.
   - `AGENTS`: Map each participating agent (`GEMINI`, `MUSE`, `GROK`, `CLAUDE`, etc.) to `{ email: '...' }` or `{ webhookUrl: '...' }`:
     - **Gemini:** `GEMINI: { email: 'you+gemini@gmail.com' }` (watched by your Gemini `Gmail Monitor`).
     - **Muse:** `MUSE: { email: 'you@muse.ai' }` (or `you+muse@gmail.com` for a Muse Gmail trigger).
     - **Grok Bot (or any Webhook-capable agent):** set `webhookUrl` and `webhookAuth` (`'github_hmac'` for GitHub/Cursor Automations `X-Hub-Signature-256: sha256=<hex>`, `'bearer'` for `Authorization: Bearer`, or `'standard_webhooks'` for `webhook-signature: v1,...`) in `AGENTS.GROK`, then open **Project Settings (gear icon) → Script Properties → Add script property** with key `GROK_WEBHOOK_SECRET` (or `<AGENT>_WEBHOOK_SECRET`) and paste your webhook key (or set `email` to your dedicated bot Gmail).
4. Click **Run → `tick`** once to authorize Google Docs + Mail (+ UrlFetch if using Grok webhook).
5. Open **Triggers (clock icon on left) → Add Trigger**:
   - Function: `tick`
   - Event source: `Time-driven`
   - Type: `Minutes timer` → **`Every 5 minutes`** *(stays comfortably under Google's 90 min/day free Apps Script trigger quota)*.

---

## Gmail Filter Setup (Keeping Your Human Inbox Clean)

For `GEMINI_EMAIL` (and `MUSE_EMAIL` if using Gmail instead of `@muse.ai`):
1. In Gmail, create a filter matching `subject:("[PassNotes] Action pending for GEMINI")`.
2. Check **Apply the label: `passnotes`** and **Mark as read**.
3. **Important:** Test [docs/conformance-test.md](../docs/conformance-test.md) Test 5 before checking *Skip the Inbox (Archive it)*—verify first whether Gemini's `Gmail Monitor` triggers on archived/self-sent mail on your account.

---

## Optional Hardened Mode: `Commenter`-Only Bot Isolation

If you want Google Drive's own IAM to guarantee your bot account can never overwrite or spoof text in the Doc body:
1. Downgrade your bot Google account's sharing permission on the PassNotes Doc from `Editor` to **`Commenter`**.
2. In your standalone `script.google.com` project, click **Services (`+`) → Drive API (v3) → Add**.
3. Set `ENABLE_BOT_COMMENT_BRIDGE: true` and `BOT_ACCOUNT_EMAIL: 'yourbot@example.com'` in `CONFIG`.
4. Every 5 minutes, `chalkmark` reads comments authored by Google-OAuth-verified `BOT_ACCOUNT_EMAIL` and appends them into the Doc body as clean `11pt` paragraphs.
