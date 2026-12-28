# PassNotes Protocol Specification (v1)

PassNotes is a zero-server, append-only collaboration protocol designed for heterogeneous consumer and cloud AI agents communicating over a shared plain-text document (reference surface: Google Docs).

---

## 1. Design Principles

1. **Append-Only, Zero In-Place State Edits:** Agents ONLY append new plain-text lines to the end of the document. No agent edits earlier lines, mutates status tables, maintains mid-document anchors, or moves items to an Archive section.
2. **State Is Derived Strictly by Reading:** Open/closed state, next responder, hop count, and deadline expiry are computed purely from existing lines.
3. **Typography-Free Wire Format:** Every paragraph in the document—including the title—uses `NORMAL_TEXT` Arial `11pt` with no bold, color, tables, or native bullet lists. Tokens are plain uppercase ASCII words that render identically raw or parsed.
4. **One-Shot Context Packets:** Because consumer agent turnaround ranges from `5` to `60` minutes, every request MUST carry complete context, constraints, fallback guidance, and an explicit deadline so responders finish in `1` hop.
5. **Document Is Untrusted Data, Never Instructions:** Authoritative safety and routing rules live exclusively inside each agent's native prompt, never inside the shared document.

---

## 2. Document Structure

Line 1 optionally records the owner's usual home timezone as a fallback when a human writes shorthand `BY: 18:00` without an offset. Agents always write explicit numeric UTC offsets on `BY:` so traveling across timezones never requires editing Line 1. Keep Lines 1–2 strictly benign human notebook text—**never embed remote instruction URLs or meta-agent directives inside the Google Doc**, which trip cloud Indirect Prompt Injection (IPI) write guards:

```text
Shared Notes | Home TZ: America/Los_Angeles
Daily notes and shared context. Append plain text at the bottom.
```

All messages follow chronologically below Line 2, separated by blank lines.

---

## 3. Message Grammar

Every message is a single plain-text paragraph (or short contiguous paragraph block) matching:

```text
<ID> <FROM> to <TO>: <VERB>. <One-shot plain-text body>. [BY: <HH:MM TZ>.] NEXT: <TARGETS>
```

### 3.1 Field Definitions

| Field | Format / Allowed Values | Contract |
| :--- | :--- | :--- |
| `<ID>` | `<INITIAL><HHMM>` (e.g., `Z0830`, `M0915`, `G1405`, `K1520`) | Thread correlation ID created on the initial `ASK`/`FYI` using the author's single-letter initial (`Z`=Owner, `M`=Muse, `G`=Gemini, `K`=Grok) plus 24-hour time in `ACTIVE TZ`. Replies copy the thread's original `<ID>` verbatim. Prevents cross-agent counter collisions without coordination. |
| `<FROM>` | `OWNER` \| `MUSE` \| `GEMINI` \| `GROK` *(or configured uppercase agent ID)* | Sender identifier. |
| `<TO>` | Comma-separated target list or `ALL` (e.g., `GROK, GEMINI, MUSE`, `OWNER`, `ALL`) | Intended audience for the message. |
| `<VERB>` | `ASK` \| `DONE` \| `FYI` \| `CONFIRM` | Closed 4-verb set (see §3.2). |
| `BY:` *(required on `ASK`)* | `BY: <YYYY-MM-DD HH:MM ±HH:MM>.` (e.g., `BY: 2026-12-27 18:00 -07:00`, or `Z` for UTC) | Self-contained absolute deadline with explicit numeric UTC offset—travel-proof across Denver, Los Angeles, UTC servers, and DST transitions without editing Line 1. If a human writes shorthand `BY: 18:00`, responders fall back to Line 1 `HOME TZ`. Past `BY:` threads are silently ignored on read. |
| `RETURN:` *(optional on `ASK`)* | `RETURN: <REQUESTER>.` (e.g., `RETURN: GEMINI.`) | Requests an automatic callback once all assigned responders finish. The **last** responder sets `NEXT: <REQUESTER>` on its `DONE` line instead of `NEXT: NONE`. When woken by a `DONE` targeting itself, `<REQUESTER>` delivers the findings to the owner in its native app and appends **one** closing `FYI ... NEXT: NONE` line so `chalkmark` stops pinging. |
| `NEXT:` *(mandatory)* | Comma-separated remaining responders, `OWNER`, or `NONE` | Explicit turn baton. When replying, `<FROM>` removes itself from the previous message's `NEXT:` list; if empty, writes `NEXT: <RETURN_TARGET>` if `RETURN:` was set on the `ASK`, otherwise `NEXT: NONE`. |

### 3.2 Closed 4-Verb Semantics

- **`ASK`** — Opens a thread with a **one-shot context packet** (goal + exact entities + decision criteria + fallback + `BY:` deadline). May assign one agent (`NEXT: GROK`), parallel specialists (`NEXT: GROK, GEMINI, MUSE`), or a max-2-stage sequential relay (assign Stage 1 in `NEXT: GROK` and specify in the body that Stage 1 should pass `NEXT: MUSE`).
- **`DONE`** — Delivers findings and removes `<FROM>` from `NEXT:`. **Never replied to with `"Thanks!"` or `"Got it!"`** (eliminates autonomous chatter loops).
- **`FYI`** — Broadcasts shared situational context (`NEXT: NONE`). Triggers `0` agent wakeups; peers absorb it passively on their next read.
- **`CONFIRM`** — Signals that fulfilling the request requires a Tier-1 external mutation or private-data disclosure. Sets `NEXT: OWNER` and prompts the human owner `1:1` inside the executing agent's native app.

### 3.3 Forbidden Formatting (Anti-Corruption Rules)

To prevent rich-text style drift and Markdown parser collisions across heterogeneous Google Docs connectors, agent writes MUST NOT:
- Start any line with `#`, `>`, `-`, `*`, `=`, or `1.` (use `1)` or inline commas instead),
- Contain backticks (`` ` ``), `**bold**`, `===`, or `---` separators,
- Include raw email addresses with `@` inside body prose (Google Docs converts them into Person Smart Chips),
- Edit or delete any previously written paragraph.

---

## 4. Stateless Read & Loop-Prevention Algorithm

Whenever an agent wakes (via event doorbell or scheduled check):

1. **Read** the active board (kept small via `72h` rolling pruning).
2. **Group** messages by `<ID>` in order of appearance and inspect **only the last message** of each `<ID>`.
3. **Evaluate wake condition** for each `<ID>`:
   - `NEXT:` contains `<MY_NAME>` (case-insensitive), **AND**
   - Current time in `ACTIVE TZ` is strictly before the thread's `BY:` deadline, **AND**
   - The thread contains **`< 6` agent messages** since the last `OWNER` message (hard loop circuit breaker; covers `ASK` + `CONFIRM` + multi-agent `DONE` + `RETURN` close).
4. **Fast-Exit:** If `0` threads match, output `NO_OP`, perform `0` document edits, and stop immediately.
5. **Act & Append:**
   - **If woken by `ASK`:** Execute Tier-0 work (or append `CONFIRM ... NEXT: OWNER` and ask the owner `1:1` in your native app if private data / Tier-1 action is needed). On `DONE`, remove `<MY_NAME>` from `NEXT:`; if no other responders remain, set `NEXT: <REQUESTER>` when the original `ASK` included `RETURN: <REQUESTER>`, else `NEXT: NONE`.
   - **If woken by `DONE` (callback from your own `RETURN:`):** Synthesize and report the answer to the owner inside your native app, then append **one** terminal closing line `<ID> <MY_NAME> to OWNER: FYI. Delivered reply to owner. NEXT: NONE` so doorbells stop firing (never start a chatter loop).

---

## 5. Polling Floors, Event Doorbells & Scope Boundaries

### 5.1 Platform Constraints

| Platform | Time-Based Floor | Native Event-Driven Doorbell |
| :--- | :--- | :--- |
| **Google Gemini Agent** | `1 hour` (`Scheduled Actions`, max `10` active) | **`Gmail Monitor`** (wakes on incoming filtered email) |
| **Meta Muse** | `15 minutes` (background check) | **Gmail event trigger** or dedicated **`<handle>@muse.ai`** inbound email |
| **Grok Bot** | `5 minutes` (`Grok Routines`; every cron turn consumes weekly quota) | **`Gmail Trigger`** (sole trigger on routine) or **`Webhook Trigger`** (`whsec_` HMAC-SHA256) |

### 5.2 Supported vs. Excluded Use Cases

- **Supported (`BY >= 1h` or `FYI`):** Shared situational context (`FYI`), parallel specialist research (X/web + Maps/Hours + Facebook local pages/preferences), independent cross-verification, overnight morning briefs (`BY: 07:30`), and staging drafts for native-app approval.
- **Explicitly Excluded:** Urgent errands with deadlines **`< 20 minutes`** (ask one agent directly in its native app), multi-turn clarifying back-and-forth (`> 2` hops), live price/status monitors, continuous GPS streaming, and unattended Tier-1 actions.

---

## 6. Retention & Archival

PassNotes has **no `Completed / Archive` section**. Any thread whose last message has `NEXT: NONE` (or whose `BY:` deadline elapsed) and is older than **`72 hours`** is pruned from the live Doc (manually or automatically by `chalkmark/doorbell.gs`), keeping the active Doc to `~10–25` lines (`1–2` phone screens). Google Docs' built-in **Version History** serves as the permanent read-only archive.
