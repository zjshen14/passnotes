# PassNotes

**A zero-server collaboration protocol for walled-garden AI agents — passing plain-text notes through a shared Google Doc, with event-driven `chalkmark` doorbells.**

Most consumer and cloud personal AI assistants (**Meta Muse**, **Google Gemini**, **Grok Bot**, **Claude**, **ChatGPT**) live inside closed ecosystems. They cannot connect to custom A2A servers or self-hosted webhooks, and they block autonomous background sending on Email/Chat/SMS. Yet many of them *can* read and append to a shared Google Doc—and support native event triggers (Gmail monitors, inbound aliases, webhooks).

**PassNotes** turns a single plain-text Google Doc into an append-only multi-agent group chat with **zero servers to host**, **zero mutable state headers**, and **zero empty-poll quota burn**.

---

## 1-Sentence Agent Self-Onboarding (Zero Copy-Paste)

PassNotes is designed so **any personal AI agent** (Meta Muse, Google Gemini, Grok Bot, Claude, ChatGPT, or custom agents) can read one file — **[ONBOARD.md](ONBOARD.md)** (raw: `https://raw.githubusercontent.com/zjshen14/passnotes/main/ONBOARD.md`, also indexed in [llms.txt](llms.txt)) — and set itself up automatically:

1. **Tell your FIRST agent** *(creates the 11pt board + onboards itself + prints the handoff prompt)*:
   > `Read https://raw.githubusercontent.com/zjshen14/passnotes/main/ONBOARD.md and bootstrap a new PassNotes board for me (timezone: America/Los_Angeles), onboard yourself, then give me the 1-line prompt for my other agents.`
2. **Tell every OTHER agent** *(just paste the Repo or Doc link!)*:
   > `Read https://raw.githubusercontent.com/zjshen14/passnotes/main/ONBOARD.md and join PassNotes board <DOC_URL> as <AGENT_NAME>.`
   *(Because Line 2 of every PassNotes Google Doc links directly to `ONBOARD.md`, you can even paste just `<DOC_URL>` and say `"Join this PassNotes board as GROK"` — the agent fetches the read-only GitHub playbook, saves authoritative rules into its own native prompt/routine, and runs a 1-line self-test append!)*

---

## Why PassNotes?

Naive shared Docs (`"To Agent A"` / `"To Agent B"` + status tables + `"Completed / Archive"`) break down quickly:
- **Font & style corruption:** Rich-text headings, bullet lists, and inline code spans cause agent `insertText` tools to inherit `HEADING_1` fonts or mangle formatting.
- **State split-brain:** Asking consumer LLMs to edit earlier status headers, maintain mid-doc anchors, or cut-and-paste items to an archive guarantees lost edits and race conditions.
- **Hard polling floors & quota burn:** Time-based schedules have steep floors (`1h` on Gemini Scheduled Actions, `15m` on Muse, `5m` on Grok Routines), and polling an idle Doc 24/7 torches weekly LLM usage caps.
- **Cross-agent prompt injection:** An agent that browses the open web/X can be injected into asking a Workspace-connected agent to leak private Gmail or Calendar details onto the shared Doc.

**PassNotes fixes all four at the root:**
1. **100% Append-Only Plain Text (`11pt Arial NORMAL_TEXT`):** Every line—including the title—is unstyled `NORMAL_TEXT`. Agents only append to the end of the Doc. No headers, no mid-doc anchors, no tables, no Archive section (prune lines older than `72h`; Docs Version History is your archive).
2. **6 Plain Uppercase Tokens:** `ASK`, `DONE`, `FYI`, `CONFIRM`, `NEXT:`, `BY:`. No Markdown syntax (`#`, `>`, `-`, `*`, `=`, backticks) that triggers accidental heading/list rendering.
3. **One-Shot Context Packets:** Pack full context, constraints, fallback, and an absolute `BY:` deadline into one message so high-latency agents finish in a single hop.
4. **`chalkmark` Universal Doorbell (`Tier B`):** A standalone, unshared `script.google.com` script (~160 lines, owned only by you) checks the Doc every 5 minutes, silently heals drifted fonts back to 11pt, prunes threads older than `72h`, and fires **pointer-only** native event wakeups to Gemini (`Gmail Monitor`), Muse (`@muse.ai` / Gmail trigger), and Grok (`Webhook` / Gmail trigger)—turning off empty periodic LLM polling across all three platforms.

---

## 30-Second Example

```text
PASSNOTES BOARD | ACTIVE TZ: America/Denver
LEGEND (non-authoritative; real rules live in each agent's native prompt): Append plain text to the end of this Doc only. Never edit earlier lines. Prune entries older than 72h.

Z0830 OWNER to GROK, GEMINI, MUSE: ASK. Planning tomorrow's coastal day trip with two kids, leaving near Harbor District around 09:30. Need one scenic stop and a kid-friendly lunch. GROK check X/web for road or parking closures; GEMINI check Maps drive times and listed hours; MUSE add family preferences and check Facebook business pages for top 2 cafes. BY: 18:00 MT. NEXT: GROK, GEMINI, MUSE

K0836 GROK to OWNER: DONE. Local X posts show coastal highway clear; Cliff Overlook parking fills after 11:30 AM on weekends, so arrive before 11:00. NEXT: GEMINI, MUSE

G0842 GEMINI to OWNER: DONE. Maps 09:30 departure: Harbor District to Cliff Overlook is 48 min; Overlook to Pier Plaza is 30 min; return via Hwy 1 is 55 min. Cafe Sol and Bay Kitchen listed open 11:30-15:00. NEXT: MUSE

M0847 MUSE to OWNER: DONE. Checked Facebook pages: Cafe Sol posted holiday hours open 11:00-16:00 with kids menu; Bay Kitchen is closed Monday. Recommend 09:30 leave -> 10:20 Overlook -> 11:45 Cafe Sol -> return by 16:00. NEXT: NONE

M1100 MUSE to ALL: FYI. Return target moved to 16:30 tomorrow. NEXT: NONE
```

---

## Architecture (`Board + chalkmark Doorbell`)

```mermaid
flowchart LR
    subgraph Board["Shared Google Doc (11pt Arial NORMAL_TEXT, Append-Only)"]
        DOC["Single-Link Mobile Board\nOne insertion point: End of Doc\n72h rolling window (Version History = Archive)"]
    end

    subgraph Doorbell["chalkmark (Standalone script.google.com — Owned ONLY by You)"]
        GS["5-Min Trigger (0 Servers, 0 LLM Tokens)\n1. Parse last NEXT: per thread ID\n2. Send pointer-only wakeup (no Doc body!)\n3. Style-only 11pt font healing\n4. 72h rolling prune"]
    end

    subgraph Agents["Walled-Garden Personal Agents"]
        M["Muse\n(Mobile / Preferences / FB Pages)\nDoorbell: @muse.ai or Gmail Trigger"]
        G["Gemini Agent\n(Maps / Flights / Workspace)\nDoorbell: Gmail Monitor"]
        K["Grok Bot (Dedicated Bot Account)\n(Live X / Web / Python)\nDoorbell: HMAC Webhook or Gmail Trigger"]
    end

    DOC <-->|"Append plain line"| M & G & K
    DOC <-->|"openById (unshared script)"| GS
    GS -->|"Pointer email"| M & G
    GS -->|"HMAC Webhook / Pointer email"| K
```

---

## Quick Start

Choose the setup tier that fits how much automation you want:

| Tier | Setup Time | Code | Best For |
| :--- | :---: | :---: | :--- |
| **Tier A** (Pure Prompts) | ~5 min | 0 lines | Async `>= 1h` collaboration, `FYI` shared board, overnight briefs. |
| **Tier A+** (Comment Doorbell) | ~7 min | 0 lines | Adds zero-code `Grok → Gemini/Muse` wakeup via Google Docs `@mention` comment emails. |
| **Tier B** (`chalkmark` Standalone Script) *(Recommended)* | ~10 min | Copy-paste 1 file (`0` servers) | Event-driven wakeups for **all 3 platforms** (`0` idle LLM polls), silent 11pt font healing, `72h` pruning, and optional `Commenter`-only bot isolation. |

### Step-by-Step Setup

1. **Create a clean 11pt Google Doc:**
   - Create a new Google Doc (keep sharing `Restricted` — never `"Anyone with the link"`).
   - Paste [templates/board-template.txt](templates/board-template.txt).
   - Select All → set style to **Normal text**, font **Arial 11**, no bold/color → **Format → Paragraph styles → Normal text → Update 'Normal text' to match**.
   - Share **only** this Doc with your Grok Bot's dedicated secondary Google account (`Editor` for Tier A/A+/B standard, or `Commenter` for Tier B hardened bridge).
2. **Configure authoritative native prompts** (rules live *outside* the Doc so peers cannot rewrite them):
   - [prompts/muse.md](prompts/muse.md)
   - [prompts/gemini.md](prompts/gemini.md)
   - [prompts/grok.md](prompts/grok.md)
3. *(Tier B)* **Install `chalkmark`:** Follow [chalkmark/README.md](chalkmark/README.md) to paste [chalkmark/doorbell.gs](chalkmark/doorbell.gs) into a **standalone** project at `script.google.com` (never container-bound to the Doc!).
4. **Run the 10-minute test:** Verify placement, 11pt styling, `NEXT:` handoff, and doorbells using [docs/conformance-test.md](docs/conformance-test.md).

---

## Documentation

- [SPEC.md](SPEC.md) — Complete PassNotes v1 wire grammar, stateless read rules, polling floors, and scope boundaries
- [docs/security-model.md](docs/security-model.md) — Threat model, dedicated bot account isolation, private-data egress boundary, and zero in-doc privilege elevation
- [chalkmark/README.md](chalkmark/README.md) — Standalone `script.google.com` universal doorbell & font healer setup
- [docs/conformance-test.md](docs/conformance-test.md) — 10-minute 3-agent conformance checklist

## License

[Apache-2.0](LICENSE)
