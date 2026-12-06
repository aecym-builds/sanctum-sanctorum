# Handoff — Sanctum Sanctorum → Telegram Serverless

Bot: @SanctumVaultBot (id 9268547934), owner Telegram ID 7301946219.
Repo (PUBLIC): https://github.com/aecym-builds/sanctum-sanctorum
Full build plan: PLAN.md in this folder (`~/workspace/sanctum-serverless/PLAN.md`).

## State — what exists

- **Live bot (Python, STOPPED since Nov 16, 2026):** `~/workspace/sanctum-sanctorum/`
  — bot.py (1759 lines), vault.py (1144), assistant.py (513), ai.py (296),
  keystore.py (136), config.py (84). Long polling, systemd service (stopped).
  14 offline pytest files in `tests/`. Requirements:
  `python-telegram-bot[job-queue]>=21,<22`, `cryptography>=42,<52`.
- **Live data (read-only for this plan):** `data/vault.db` — 7 users, 5 files,
  3 notes, 3 links, 0 banned, **0 users with a linked Gemini key**, all 5 files
  stored by Telegram file_id (0 legacy on-disk records; `data/*/ `dirs empty).
  1 file >50 MB (largest 260 MB), 2 files >20 MB. `data/key_secret` exists
  (32 bytes, mode 0600) but no stored keys depend on it.
- **Platform (verified Dec 6, 2026):** Telegram Serverless, docs
  https://core.telegram.org/bots/serverless — JS only, V8 isolate, one SDK,
  no npm packages. `tgcloud/` (handlers/, endpoints/, lib/, schema.js).
  Deploy `npx tgcloud push` + `npx tgcloud migrate`. BotFather → bot →
  Serverless ON → CLI access token `app<id>:<secret>`. Built-in SQLite DB
  (table DSL + migrations). Full Bot API via `api`. Upload ≤50 MB/file
  (10 MB photo); download via getFile ≤20 MB. Outbound `fetch`, response
  capped 30 MB. Platform manages the webhook.
- **WAITLIST — BLOCKED (Dec 6, 2026, 13:03 IST, verified live in BotFather):** Serverless is in beta behind a waitlist. BotFather → @SanctumVaultBot → Serverless shows "Serverless beta" with a "Get access to Serverless" button only — NO on/off toggle, NO CLI access token. Access was requested (button tapped) and the screen now reads "You're on the waitlist — Access is granted gradually. We'll notify you as soon as you're in." THE PORT CANNOT START until Telegram grants access to this account. Do not attempt scaffold/login until the grant notice arrives (it will come to the owner's Telegram; the daily Telegram watch covers it). The "one human step" below becomes live only after the grant.
- **Verified ABSENT from the docs:** no cron/scheduler, no quota, no timeout,
  no env/secrets store for code, no pricing, no DB size cap. (Text searches:
  `cron`, `schedule`, `quota`, `timeout` — 0 matches each.)

## Done

- 2026-12-06: Scoped the port (no code written, nothing deployed, live bot
  and live DB untouched). Read the Serverless docs in full (1718 lines) and
  every Python source file; queried the live DB read-only. Verdict, module
  map, schema map, secrets analysis, migration plan, cutover + rollback,
  and build order are all in PLAN.md.
- 2026-12-06: Got the Telegram Serverless link from Venu Kumar Mutyala
  (@itsvenukumar) via the reel flow (comment "Telegram" → auto-DM → "Send me
  the access" → follow gate → "I'm following ✅" → link). Link resolves to
  https://core.telegram.org/bots/serverless (official docs). Reel-link flow
  saved in MEMORY.md for future reels.

## Next

**THE ONE HUMAN STEP — Aseem must do this on his phone first, before any
build work:**
1. In Telegram, open @BotFather → @SanctumVaultBot → **Serverless** → turn **ON**.
2. In the same screen, **CLI Access** → copy the access token
   (`app<id>:<secret>`).
3. Paste the token into **AntiGem Private Space** (never in chat, never in
   the repo, never in MEMORY). The build agent will ask for it once at
   `npx tgcloud login` time — paste it into the **terminal**, not the chat.

**Then, in order (full detail in PLAN.md §11):**
1. Scaffold in `sanctum-sanctorum/serverless/`: `npm create @tgcloud/bot .`
   (never overwrites). `npx tgcloud login`. **Read the scaffold's `AGENTS.md`
   + `docs/tgcloud-sdk.md` in full.** Keep downloads small (mobile data).
2. **Runtime probe FIRST** (`lib/probe.js` via `tgcloud run`): report
   `typeof crypto`, `crypto.subtle`, `DecompressionStream`, `TextDecoder`,
   `fetch`, `atob`/`btoa`. Record results in this file before writing any
   port code — the probe decides the key-encryption design (§7) and the
   PDF decision (§9.1).
3. `schema.js` (§5) → `push` → `migrate` (empty DB).
4. `lib/util.js` → `lib/vault.js` → skeleton `handlers/message.js`
   (/start, /help, plain-text) → file-save + /get → lists → destructive
   paths → admin + keys → AI (/chat, /analyse text) → /ask + reminders
   (degraded mode).
5. Data import (§8: JSON export from the VM, import via `tgcloud run`,
   verify 7/5/3/3) → cutover (§10: stop old bot, webhook sync, menus,
   live tests) → watch a day → retire Python (code kept, service stopped).

**Exact next command after the human step (in AntiGem terminal, inside
`~/sanctum-sanctorum/serverless/` — clone the repo there first if needed):**
```
npm create @tgcloud/bot .
npx tgcloud login
```
Then read `AGENTS.md` + `docs/tgcloud-sdk.md`, then write the probe.

## Blockers

- **Aseem's human step above** — nothing can start without Serverless ON
  and the CLI token. (Bot is his; the token is his to copy.)
- **Key encryption undecided until the probe** — no Node `crypto`, no env
  store in the docs. If `crypto.subtle` is missing, Aseem must choose:
  pure-JS AES (more work) or plaintext keys in the cloud DB (downgrade).
  Do not write `lib/keystore.js` before this is decided.
- **PDF /analyse undecided until the probe** — `pdftotext` does not exist
  on Serverless. Pure-JS extractor vs external API vs drop PDFs.
- **/remind timed delivery is LOST** — no scheduler exists on the platform.
  Degraded late-delivery mode is the recommendation; Aseem decides.
- **No stated limits** — per-invocation time, DB size, quotas, price are
  all unstated in the docs. Load-test live before retiring the Python bot.
- **FREEZE (Nov 15, 2026):** no bot code updates until Aseem speaks with
  Doom first — the freeze was for the live bot; this port is a new codebase
  in `serverless/`, but the cutover step still needs his explicit go-ahead.

## Decisions

- **Repo home: `serverless/` folder in the existing repo** (not a new repo).
  Python stays as reference + rollback; tgcloud deploys independently.
- **No code written in this scoping pass** — plan + handover only, per the task.
- **Secrets never in the public repo** — bot token not needed in code;
  CLI token in `.tgcloud/` (git-ignored) / Private Space only; owner Gemini
  key + user keys in the cloud DB (encrypted if the probe allows).
- **Migration preserves exact ids** — note/link global ids and per-user
  `user_num` values are user-visible and must survive byte-for-byte.
- **Live DB is never written by the migration** — export to JSON, import to
  the cloud; the Python bot keeps working from the local DB until cutover.
- **Rollback stays possible** — Serverless OFF + `systemctl start
  sanctum-sanctorum` resumes the Python bot from the untouched local DB.
- **/chat stays owner-only; /analyse stays BYOK** — the owner's key is
  never spent on other users. Same rule as today, no exceptions.
- **Images still refused by /analyse** (owner's decision, Nov 15, 2026);
  `analyze_image_with_ai` is dead code and is NOT ported.
