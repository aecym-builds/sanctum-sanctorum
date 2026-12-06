# PLAN — Port Sanctum Sanctorum to Telegram Serverless

**Status: SCOPING ONLY — no code written, nothing deployed, live bot untouched.**
Date: 2026-12-06. Bot: @SanctumVaultBot (id 9268547934), owner Telegram ID 7301946219.
Repo (PUBLIC): https://github.com/aecym-builds/sanctum-sanctorum
Current code: Python, `~/workspace/sanctum-sanctorum/` (bot.py 1759 lines, vault.py 1144,
assistant.py 513, ai.py 296, keystore.py 136, config.py 84). Live DB `data/vault.db`
read for this plan READ-ONLY, never modified.

## 0. Sources this plan is grounded in

- Telegram Serverless docs, https://core.telegram.org/bots/serverless — read IN FULL
  Dec 6, 2026 (1718 lines, CLI 0.2.0). Every platform claim below comes from that page,
  plus text searches on it for `cron`, `schedule`, `quota`, `timeout`, `secret`,
  `environment`, `setMyCommands` (results recorded in §2).
- Every Python source file in `~/workspace/sanctum-sanctorum/` — read in full.
- Live `data/vault.db` — read-only queries only (counts, schema, sizes). See §8.

## 1. Verdict — can Sanctum run on Serverless?

**YES, with two features lost/degraded and one security decision Aseem must make.**

| Feature | Verdict | Note |
|---|---|---|
| Vault: save / /get / /list / /search / /delete / /stats / categories | ✅ YES | All DB + Bot API; file_id re-send and forward both work |
| Notes, links, bare-link save | ✅ YES | Pure DB + text |
| /start fresh choice, /clear confirm, all inline buttons | ✅ YES | One `callback_query.js` router |
| /admin, /users, /ban, /unban, private-chat-only rule | ✅ YES | Same guards, `api.getChat` for names |
| /chat (owner, Gemini) | ✅ YES | `fetch` to Gemini REST, same models |
| /analyse — text files | ✅ YES | `getFileContent` (≤20 MB) + fetch |
| /analyse — PDFs | ⚠️ MAYBE | pdftotext is a system binary — does NOT exist here. Needs a pure-JS PDF text extractor (unproven) or is dropped. See §9.1 |
| /setkey, /delkey, /mykey (per-user keys) | ⚠️ BLOCKED on one question | Keys must be encrypted at rest. No Node `crypto`, no env/secrets store in the docs. Must probe whether WebCrypto (`crypto.subtle`) exists at runtime; if not, pure-JS AES or plaintext-in-DB (Aseem's call). See §7 |
| /chat multi-turn history | ⚠️ NEEDS WORK | Today it is an in-memory dict — isolates are stateless, it will NOT survive. Must move to a `chat_history` DB table |
| /remind (timed reminders) | ❌ LOST as timed delivery | No scheduler/cron anywhere in the docs (verified: zero matches). JobQueue `run_once` is in-memory and has no serverless equivalent. Degraded mode possible: store + deliver late on next user message. See §9.3 |
| /ask, plain chat, jokes | ✅ YES | Pure-JS port; joke rotation + clock need DB/explicit IST (see §9.4) |
| Owner Gemini key | ⚠️ SAME as /setkey | No env store on the platform; must live in the DB (see §7) |
| Command menus (default 11 + owner menu) | ✅ YES | `api.setMyCommands` (full Bot API); set once via `tgcloud run` |

**Biggest risks (top 3):**
1. **Secrets have no home.** The docs describe NO environment variables or secrets
   store for code (only `TGCLOUD_TOKEN` for the CLI itself). The owner's Gemini key
   and users' linked keys must live in the cloud DB. How they are encrypted at rest
   depends on a runtime probe (`crypto.subtle`? `DecompressionStream`?) that has
   not been run yet. Until that probe lands, the security design is undecided —
   and the fallback (plaintext keys in the DB) is a real downgrade from today's
   Fernet encryption. Do NOT start the port before the probe.
2. **/analyse for PDFs may die.** PDF text extraction today is `pdftotext`, a
   system binary. There is no subprocess, no filesystem, no npm on Serverless.
   A pure-JS extractor has to be written (or PDFs dropped from /analyse).
   This is the largest single chunk of new code in the port.
3. **No scheduler, no stated limits.** Reminders are lost as timed delivery.
   The docs state NO per-invocation time limit, NO database size cap, NO
   invocation quota, NO price. The port must be load-tested live (20 MB
   /analyse, 50 MB /get, a week of real use) before the old bot is retired —
   and the old Python bot must stay deployable as the rollback.

## 2. Platform facts (verified from the docs, Dec 6, 2026)

- **Runtime:** plain JavaScript modules in a V8 isolate. One SDK (`sdk`,
  `sdk/db`, `sdk/api`, `sdk/fetch`). **No npm packages, no filesystem,
  no subprocess, no network except `sdk` fetch.** Imports: relative paths
  with `.js`, or `sdk*` only. `Buffer` does not exist (`Uint8Array` instead).
- **Layout** (all under `tgcloud/`): `handlers/` flat (one file per Telegram
  update type — `message.js`, `callback_query.js`, …), `endpoints/` flat
  (Mini App only — Sanctum needs none), `lib/` nested allowed (shared code),
  `schema.js` (one file, all tables). Only `.js` files under those four
  locations deploy. `.tgcloud/` holds CLI state, git-ignored.
- **Handlers:** default export called with the unwrapped update payload
  (`message.js` gets the `Message`, `callback_query.js` gets the
  `CallbackQuery`); second arg `ctx` carries the raw `Update`. An update
  type with no handler file is ignored. `npx tgcloud add handlers/<type>`
  scaffolds.
- **Bot API:** `api.<method>(params)` — the ENTIRE Bot API, no SDK update
  needed; responses unwrapped (`result` directly); failures throw
  `BotApiError` (`.code`, `.description`, `.method`, `.parameters`).
  So `sendMessage`, `sendDocument`, `sendPhoto`, `sendVideo`, `sendAudio`,
  `sendVoice`, `forwardMessage`, `editMessageText`, `answerCallbackQuery`,
  `getChat`, `setMyCommands` all work.
- **Files:** upload via `InputFile(bytes, name, {type})` — **≤50 MB/file,
  ≤10 MB/photo**. Download via `api.getFileContent(file_id)` (whole file)
  or `api.getFileStream(file_id)` — **both capped at 20 MB** (Bot API
  `getFile` limit). Passing a `file_id` string to a send method re-sends
  without bytes (standard Bot API behaviour).
- **HTTP:** `fetch` (web-like), `res.json()` / `res.text()` / streaming
  `res.body`. **Total response capped at 30 MB** (streaming does not raise
  it). `fetch.body.json/form/text`, `FormData`, `InputFile` bodies supported.
- **Database:** SQLite-backed, Drizzle-like DSL (`table`, `integer`, `text`,
  `real`, `numeric`, `blob`, `boolean`, `json`, indexes, checks, `sql` tag).
  Query builder: `select/insert/update/delete`, `eq/and/or/like/inArray`,
  `count/sum/avg/min/max`, `limit/offset`, `.all()/.get()/.values()`,
  `.returning()`, `onConflictDoUpdate`, `db.$count`, raw SQL
  (`db.run/db.all/db.get/db.values`). **NO foreign keys** — `.references()`
  throws; enforce integrity in code. Every query is async.
- **Migrations:** `push` deploys code and NEVER touches the DB; `migrate`
  applies schema changes after review (safe / warning / manual /
  undocumented). Drops need `.deprecated()` first. Type changes are manual
  (raw SQL). Flags: `--dry-run`, `--safe`, `--yes`, `--local`.
- **Deploy/test:** `npx tgcloud push` (atomic batch), `npx tgcloud status`,
  `diff`, `fetch`, `pull`, `reset`, `webhook` (inspect/re-sync the
  platform-managed webhook), `run <module> '<JSON5 payload>' [--ctx …]`
  (execute on the platform WITHOUT deploying — the fast test loop).
  Optimistic concurrency: a stale `push` is rejected, `pull` first.
- **Auth:** BotFather → bot → Serverless → ON, then CLI access token
  `app<id>:<secret>` (SEPARATE from the bot token). `npx tgcloud login`
  stores it in `.tgcloud/credentials` (git-ignored). CI: `TGCLOUD_TOKEN`
  env var. The CLI never prompts mid-command.
- **BotFather on-the-go:** handlers/library/schema/DB can also be edited
  from BotFather on the phone; same cloud project, `pull` to sync locally.
- **Verified ABSENT from the docs** (text search, whole page):
  `cron` — 0 matches. `schedule` — 0 matches. `quota` — 0 matches.
  `timeout` — 0 matches. `secret` — only the CLI token. `environment` —
  only `TGCLOUD_TOKEN` and "non-interactive environment". `setMyCommands`
  — 0 matches (works anyway: "every current — and future — Bot API method").
  No pricing, no per-invocation time limit, no DB size cap, no invocation
  quota stated anywhere on the page.
- **Scaffold also ships** `AGENTS.md` + `docs/tgcloud-sdk.md` — the builder
  MUST read both after scaffolding; they may state limits the web page does not.

## 3. Current bot inventory (verified in code)

Entry: `bot.py` `build_app()` (long polling, `Update.ALL_TYPES`) + `main()`.
`config.py`: env vars `TELEGRAM_BOT_TOKEN`, `OWNER_ID`, optional
`GEMINI_API_KEY` (owner only), `SANCTUM_KEY_SECRET`; `MAX_SEND_BYTES`
50 MB; `MAX_ANALYSE_DOWNLOAD_BYTES` 20 MB; `PAGE_SIZE` 10.
`requirements.txt`: `python-telegram-bot[job-queue]>=21,<22`,
`cryptography>=42,<52`. No google SDK — Gemini via REST + httpx.

Commands (all in `build_app()` — this is the complete surface):
`/start` (returning-user Keep/Start-fresh choice), `/help`, `/list`,
`/files`, `/images`, `/videos`, `/audio`, `/docs`, `/apps`,
`/clear` (confirm), `/search`, `/get`, `/delete`, `/stats`,
`/note`, `/notes`, `/delnote`, `/links`, `/dellink`,
`/analyse`, `/remind`, `/ask`, `/chat` (owner only),
`/setkey`, `/delkey`, `/mykey`, `/admin`, `/users`, `/ban`, `/unban`,
file-save on any document/photo/video/audio/voice message,
plain-text (bare URL → save link, else in-character reply),
unknown-command fallback. Error handler logs ids only, never message text.

Callbacks (all in `callback_query.js` on the port):
`start:keep|fresh`, `fresh:yes|no`, `list:<page>`, `cat:<key>:<page>`,
`clear:yes|no`, `links:<page>`.

Guards (must be re-implemented in BOTH handlers): private-chat-only
(`chat.type === 'private'`, else refuse); `ensure_user` on first contact;
banned → polite refusal; `touch_user` (last_seen timestamp only, never
message content). Owner check `user_id === OWNER_ID` (7301946219).

## 4. Module map — Python → tgcloud JS

| Python | tgcloud JS | Notes |
|---|---|---|
| `config.py` | `lib/config.js` | Constants only — NO secrets in code. `OWNER_ID = 7301946219`, limits, page size, model names. Bot token not needed (platform injects `api` auth). |
| `keystore.py` (Fernet, PBKDF2 200k, salt `sanctum-key-vault-v1`) | `lib/keystore.js` | **Blocked on probe (§7).** Fernet itself is AES-128-CBC+HMAC — no Node `crypto` available. Either WebCrypto (`crypto.subtle`, unverified) or a vendored pure-JS AES. The PBKDF2 iteration count and salt must be re-implemented or the derivation changes (old tokens are unreadable anyway — none exist, §8). |
| `vault.py` — Store (SQLite) | `lib/vault.js` | Same methods, same SQL, via the `db` builder + raw SQL where the builder is awkward (see §5). Keep per-user scoping: every query takes `user_id`. |
| `vault.py` — helpers (`classify_category`, `human_size`, `safe_filename`, `_escape_like`, `_parse_id_arg`) | `lib/util.js` | Pure functions, direct port. `APP_ARCHIVE_EXTENSIONS`, `CATEGORIES`, `CATEGORY_LABELS` move verbatim. |
| `ai.py` (Gemini REST) | `lib/ai.js` | `fetch` to `https://generativelanguage.googleapis.com/v1beta/models/<model>:generateContent`, key in `x-goog-api-key` header (never in URL). Same models: primary `gemini-3.5-flash-lite`, fallback `gemini-3.5-flash`. Same 12 000-char clip, same error mapping (404 → fallback model; 429 → quota reply; 401/403 → key reply). No httpx timeout equivalent is documented — note the unknown. |
| `assistant.py` — `/ask`, chitchat, jokes, arithmetic | `lib/assistant.js` | Rule tables port verbatim. Arithmetic: NO `eval()` — port the AST-walk as a small recursive-descent parser in JS (same caps: 4096-bit result, 200-char expression). Jokes: rotation index must move to the DB (module state does not persist). Date/time: explicit IST (UTC+5:30), not server local time (unknown on the platform). |
| `assistant.py` — reminders | `lib/reminders.js` + `reminders` table | Timed delivery is LOST (§9.3). Degraded mode only: store row, deliver late when the user next messages. |
| `bot.py` — command handlers | `handlers/message.js` | All commands + file-save + plain-text + unknown-command. One file, routed on `message.text` / attachments. |
| `bot.py` — callback handlers | `handlers/callback_query.js` | One router on `callback_query.data` prefix (`start:`, `fresh:`, `list:`, `cat:`, `clear:`, `links:`). Must `answerCallbackQuery` first, then check private chat + ban, then edit. |
| `bot.py` — menus | one-off `tgcloud run` of `lib/setup.js` | `api.setMyCommands` default menu (11 essentials) + owner-scoped menu (11 + `/chat` + 4 admin). No polling `post_init` on serverless. |
| `bot.py` — `main()` / polling / systemd service | — (deleted) | Platform owns the webhook. The VM service stays only as the rollback. |
| `tests/` (14 offline pytest files) | — (no direct equivalent) | Serverless has no test runner. Verification is `tgcloud run` + live test messages from a second account (§12). Port the most valuable assertions as `run` payloads, not as a suite. |
| `ensure-running.sh`, `sanctum-sanctorum.service`, `Dockerfile` | — (deleted) | No server to keep alive. |

## 5. Schema map — live SQLite → tgcloud `schema.js`

Live DB tables (verified read-only Dec 6): `files`, `notes`, `links`, `users`.
No `reminders` table exists (reminders were JobQueue-only, in-memory).

| Live table.column | tgcloud DSL | Notes |
|---|---|---|
| `users.user_id` INTEGER PK | `integer('user_id').primaryKey()` | Telegram user id. |
| `users.api_key` TEXT DEFAULT '' | `text('api_key').notNull().default('')` | Fernet token today; on the port, whatever `lib/keystore.js` produces (see §7). **Live value: 0 users have a key — nothing to migrate.** |
| `users.is_banned` INTEGER DEFAULT 0 | `boolean('is_banned').default(false)` | |
| `users.created_at` INTEGER | `integer('created_at', {mode:'timestamp'})` | Unix seconds; keep as plain integer seconds to match existing values exactly. Prefer `integer()` without mode for epoch fields, so migrated values round-trip unchanged. |
| `users.last_seen` INTEGER DEFAULT 0 | `integer('last_seen').notNull().default(0)` | 0 = never tracked. |
| `files.id` INTEGER PK AUTOINCREMENT | `integer('id').primaryKey({autoIncrement:true})` | Internal row id, never shown to users. |
| `files.user_id` INTEGER | `integer('user_id').notNull()` | No FK (platform forbids them); enforce in code. |
| `files.user_num` INTEGER | `integer('user_num').notNull()` | Per-user #1, #2… — MUST be preserved exactly on migration (users type these numbers). |
| `files.filename` TEXT | `text('filename').notNull()` | |
| `files.stored_name` TEXT DEFAULT '' | `text('stored_name').notNull().default('')` | Legacy disk name; live DB has no disk records, but keep the column for compatibility. |
| `files.category` TEXT | `text('category').notNull()` | `documents/photos/videos/audio/apps`. |
| `files.file_type` TEXT | `text('file_type').notNull()` | `document/photo/video/audio/voice`. |
| `files.size` INTEGER DEFAULT 0 | `integer('size').notNull().default(0)` | |
| `files.file_id` TEXT | `text('file_id').notNull()` | Telegram file_id (same as `telegram_file_id` today — see below). |
| `files.caption` TEXT DEFAULT '' | `text('caption').notNull().default('')` | Searchable. |
| `files.created_at` INTEGER | `integer('created_at').notNull()` | Unix seconds. |
| `files.telegram_file_id` TEXT DEFAULT '' | `text('telegram_file_id').notNull().default('')` | **This is the live column; `file_id` duplicates it (same value).** Port: keep ONE column — `telegram_file_id` — and drop `file_id` (or keep both and write both; simplest is one). Migration must copy the value once. |
| `files.source_chat_id` INTEGER NULL | `integer('source_chat_id')` | Needed to forward >50 MB files. |
| `files.source_message_id` INTEGER NULL | `integer('source_message_id')` | Same. |
| `notes.id` INTEGER PK AUTOINCREMENT | `integer('id').primaryKey({autoIncrement:true})` | **Note ids are GLOBAL, not per-user** (`/note <id>` takes the global id). Preserve exact ids on migration. |
| `notes.user_id` INTEGER | `integer('user_id').notNull()` | |
| `notes.text` TEXT | `text('text').notNull()` | |
| `notes.created_at` INTEGER | `integer('created_at').notNull()` | |
| `links.id` INTEGER PK AUTOINCREMENT | `integer('id').primaryKey({autoIncrement:true})` | Global ids, preserve exactly. |
| `links.user_id` INTEGER | `integer('user_id')` | Nullable in live schema; port as notNull (all rows have one). |
| `links.url` TEXT | `text('url').notNull()` | |
| `links.title` TEXT DEFAULT '' | `text('title').notNull().default('')` | |
| `links.created_at` INTEGER | `integer('created_at').notNull()` | |
| — (new) `settings.key` / `settings.value` | `text('key').primaryKey()`, `text('value')` | **New table.** Holds the owner's Gemini key (encrypted — see §7) and runtime flags (joke index, menus-set flag). One row per key. |
| — (new) `chat_history` | `id` autoIncrement PK, `user_id`, `role` text, `text`, `created_at` | **New table.** Replaces ai.py's in-memory `_HISTORY` (last 10 messages/user, ~5 exchanges). Prune to 10 rows per user on insert. |
| — (new) `reminders` | `id` autoIncrement PK, `user_id`, `chat_id`, `text`, `due_at`, `created_at` | **New table, only for the degraded reminder mode (§9.3).** No live data to migrate. |

Indexes to re-declare in `schema.js` (extras callback): `idx_files_user
(user_id, created_at)`, `idx_files_filename (filename)`,
`idx_files_category (category)`, `idx_notes_user (user_id, created_at)`,
`idx_notes_text (text)`, `idx_links_user (user_id, created_at)`,
`idx_links_url (url)`, plus `idx_chat_history_user (user_id, created_at)`,
`idx_reminders_due (due_at)`.

Uniqueness: the live DB has NO unique constraint on
`(user_id, telegram_file_id)` — dedupe is enforced in code
(`find_by_telegram_file_id` + migration-time `dedupe_files`). Keep it
that way; add `uniqueIndex('uidx_files_user_fileid').on(t.userId, t.telegramFileId)`
only if the builder supports it cleanly AND the migration is verified empty
of duplicates (live DB is clean — verified: 5 files, no dupes).

## 6. Repo home — recommendation

**`serverless/` folder inside the existing repo `aecym-builds/sanctum-sanctorum`.**
NOT a new repo.

Why: one project, one README, one issue tracker; the Python bot stays in
the same repo as the reference implementation AND the rollback target; the
tgcloud project is self-contained (`serverless/tgcloud/`,
`serverless/tgcloud.jsonc`, `serverless/package.json`, `serverless/AGENTS.md`,
`serverless/docs/`) and deploys independently — `push` only uploads
`tgcloud/`, nothing else. The public-repo rule still holds: secrets live
in the cloud DB, never in files; `.tgcloud/` is git-ignored and must be
added to `.gitignore` (check the scaffold does it; if not, add it by hand).
A new repo would split history, duplicate docs, and buy nothing — the
port IS the same bot.

Layout:
```
sanctum-sanctorum/
  bot.py, vault.py, ai.py, assistant.py, keystore.py, config.py   # Python, kept
  tests/                                                            # Python, kept
  data/                                                             # live DB stays on the VM until cutover
  serverless/
    tgcloud/
      schema.js
      handlers/message.js
      handlers/callback_query.js
      lib/config.js, lib/util.js, lib/vault.js, lib/keystore.js,
          lib/ai.js, lib/assistant.js, lib/reminders.js, lib/setup.js
    tgcloud.jsonc
    package.json
    AGENTS.md
    docs/tgcloud-sdk.md        # from scaffold — READ IT
    .tgcloud/                  # git-ignored, CLI token lives here
```

## 7. Secrets — where they live on Serverless (the hard part)

The docs describe **no** environment variables or secrets store for bot
code. The ONLY secret mechanism is the CLI access token
(`.tgcloud/credentials`, git-ignored). So:

| Secret | Today (VM) | On Serverless |
|---|---|---|
| Bot token | `.env` `TELEGRAM_BOT_TOKEN` | NOT NEEDED in code — the platform injects `api` auth. Never write it anywhere in the port. |
| CLI access token `app<id>:<secret>` | n/a | BotFather → Serverless → CLI Access. `npx tgcloud login` → `.tgcloud/credentials`. Aseem keeps the token in AntiGem **Private Space** (never in chat, never in the repo, never in MEMORY). Only Aseem holds it; the build agent types it once at login. |
| Owner Gemini key (`GEMINI_API_KEY`) | `.env` on the VM | **DB `settings` table** (key `owner_gemini_key`). Set once via a one-off `tgcloud run` of `lib/setup.js` with the key passed as the run payload (it travels to the platform, is written to the DB, never lands in the repo). After that, rotate by re-running setup. The `.env` value on the VM stays as the backup until cutover is proven. |
| Per-user linked keys (`/setkey`) | Fernet-encrypted in `users.api_key` (keystore.py, secret = `SANCTUM_KEY_SECRET` env or `data/key_secret` file) | **DB `users.api_key`**, encrypted by `lib/keystore.js`. **Live migration impact: ZERO — no user currently has a linked key** (verified: 0 rows with a non-empty `api_key`). The `data/key_secret` file (32 bytes, mode 0600) has no stored keys depending on it, so a fresh secret is safe — but it must be generated and stored where? Same problem: it would live in the `settings` table next to the data it protects. |
| Fernet master secret | env var or `data/key_secret` file (0600) | **Unresolved — see probe.** The VM model (secret in a 0600 file, separate from the DB) has no equivalent on the platform. |

**The encryption question (decide before writing `lib/keystore.js`):**
- Runtime probe (step 0 of the build): `tgcloud run` a probe module that
  reports `typeof crypto`, `typeof crypto.subtle`,
  `typeof DecompressionStream`, `typeof TextDecoder`, `typeof fetch`,
  `typeof atob`/`btoa`. The docs never mention any of these.
- If `crypto.subtle` exists: implement AES-GCM + PBKDF2 (or a SHA-256 KDF)
  in `lib/keystore.js`, with the master secret in `settings` (generated
  once via `lib/setup.js`, stored as a base64 string). Keys stay encrypted
  at rest; the master secret's protection is "only the bot owner can reach
  the DB" (CLI token + BotFather) — weaker than the VM's separate 0600
  file, and Aseem must be told that plainly.
- If `crypto.subtle` does NOT exist: options are (a) vendor a pure-JS AES
  implementation into `lib/` (real work, ~300–500 lines, must be audited —
  do NOT hand-roll crypto lightly), or (b) store keys in plaintext in the
  per-bot cloud DB and say so honestly. **Option (b) is Aseem's explicit
  call, never the builder's default.** The DB is per-bot on Telegram infra,
  not publicly readable — but it is still a downgrade from Fernet, and the
  repo being public makes "no secret in the repo" the one hard rule.
- Never log a key, never echo a key back (`/mykey` reports linked/not-linked
  only — same as today), never put a key in a URL (Gemini key goes in the
  `x-goog-api-key` header, same as `ai.py`).

## 8. Data migration — live `vault.db` → cloud DB

Live state (read-only queries, Dec 6, 2026): **7 users, 5 files, 3 notes,
3 links, 0 banned, 0 linked keys, 0 legacy on-disk records** (all 5 files
are by-reference; `data/documents|photos|videos|audio|apps/` are all
empty). 1 file >50 MB (largest 260 MB), 2 files >20 MB. This is a TINY
migration — a hand-checked JSON dump, not a pipeline.

Steps:
1. **Backup first:** `cp data/vault.db data/vault.db.pre-serverless-backup`
   on the VM. The live DB is NEVER written by the migration; the Python
   bot keeps working from it until cutover.
2. **Export (VM, one-off script, not part of the bot):** dump `users`,
   `files`, `notes`, `links` to one JSON file with EXACT values:
   all ids, `user_num`, `telegram_file_id`, `source_chat_id`,
   `source_message_id`, `created_at` epochs, `caption`, `is_banned`,
   `last_seen`, `api_key` (empty for all 7 users today — assert that).
   Verify row counts (7/5/3/3) before and after.
3. **Import (cloud):** there is NO bulk-import CLI command (`migrate`
   applies schema only). Import via a one-off `tgcloud run` of
   `lib/setup.js` with the JSON as the run payload — 5 files is far below
   any sane payload size, but confirm the payload is accepted; if `run`
   rejects large args, split per table. Use `insert(...).values([...])`
   batches + `onConflictDoNothing` (or pre-check emptiness) so a re-run
   never duplicates. Preserve `id` values explicitly (note/link ids are
   user-visible) and `user_num` exactly.
4. **Verify:** after import, run read-only checks via `tgcloud run`
   (count rows per table, spot-check one file row: filename, user_num,
   telegram_file_id, source ids). Compare against the JSON.
5. **Cutover order (see §10):** import happens AFTER `push`+`migrate`
   and BEFORE the webhook goes live, while the old bot is stopped — so no
   message can arrive between import and go-live and create a row the
   cloud DB lacks. Any message that arrives during the window is queued
   by Telegram on the webhook and processed after deploy.
6. **What does NOT migrate:** `data/key_secret` (no stored keys depend on
   it — see §7); on-disk files (none exist); JobQueue reminders (none
   persisted — they were in-memory only); chat history (in-memory only);
   joke index (in-memory only).

## 9. Feature-by-feature notes

### 9.1 /analyse — the PDF problem
- Text files: works. `api.getFileContent(file_id)` (≤20 MB — same cap the
  bot already enforces), decode UTF-8, refuse on NUL bytes (binary),
  clip to 12 000 chars, Gemini summary. Identical behaviour to today.
- **PDFs: pdftotext does not exist here.** No subprocess, no filesystem,
  no npm. Three options, in order of preference:
  1. **Pure-JS PDF text extractor in `lib/pdf.js`** — parse the PDF
     structure, find text streams, inflate `FlateDecode` streams. Needs
     `DecompressionStream` (probe it in step 0) or a vendored inflate
     implementation. Handles simple text PDFs; scanned PDFs stay
     unreadable (same as today — the bot already replies with metadata
     instead of guessing). This is the biggest new-code item in the port.
  2. **External extraction API via `fetch`** — user file content leaves
     Telegram to a third party. Privacy + cost decision for Aseem; do not
     choose silently.
  3. **Drop PDF analysis** — /analyse answers text files only, PDFs get
     the existing metadata reply. Honest, zero new code.
  Decide after the probe; build text-file /analyse first either way.
- Images: refused before any download or AI call (owner's decision,
  Nov 15, 2026) — keep the refusal verbatim. `analyze_image_with_ai`
  in `ai.py` is already dead code; do NOT port it.
- >20 MB: refused politely with the size (same message as today). 2 live
  files are >20 MB; 1 is >50 MB.

### 9.2 /get — files over 50 MB
- ≤50 MB: `api.sendDocument/sendPhoto/sendVideo/sendAudio/sendVoice`
  with the `telegram_file_id` string — no download, no bytes in the isolate.
- >50 MB: `api.forwardMessage({chat_id, from_chat_id: source_chat_id,
  message_id: source_message_id})` — full Bot API, works. Same caveat as
  today: if the user cleared the chat, the source message is gone and the
  file is unrecoverable; reply with the file-details message (`_large_file_details`).
  The live >50 MB file (260 MB) depends on this path — test it explicitly.
- Record with no `telegram_file_id` (legacy disk): none exist live; reply
  with the "file missing" message rather than crashing.

### 9.3 /remind — timed delivery is lost
- Today: `JobQueue.run_once` (in-memory, per-process). No reminders table.
  Serverless has **no scheduler, no cron, no background execution**
  (verified: zero doc matches). There is no `setTimeout`-style wakeup —
  code runs only when an update arrives.
- **Degraded mode (recommended):** store the reminder in a `reminders`
  table (`due_at` epoch). On EVERY incoming update (message or callback),
  the handler first checks for due reminders for that user and delivers
  any overdue ones ("⏰ Reminder (late — I can only deliver reminders
  when you talk to me now): …"). Honest wording, no pretence of timing.
  The 20-active cap is enforced by counting rows. `/remind` still accepts
  1–10080 minutes.
- **Alternative:** drop /remind entirely and say so in /help. Aseem decides;
  the degraded mode is the default recommendation because the data model
  already exists in the help text and users may rely on it.
- Note: reminders are per-chat (`chat_id`); in private chats
  `chat_id === user_id`, so the table can store both.

### 9.4 /ask, plain chat, jokes, clock
- Chitchat tables, `/ask` rules, arithmetic: direct port. Arithmetic parser
  must be a hand-written recursive-descent parser (no `eval()` in the
  isolate's module scope is guaranteed — and `eval` of user input is
  forbidden regardless). Same caps: 200-char expression, 4096-bit result.
- Joke rotation: `_JOKE_INDEX` is module state today — it resets on every
  invocation on serverless. Store the index in `settings` (`joke_index`)
  and increment per joke, or derive it from a per-user counter. Simplest:
  global `settings.joke_index`.
- Date/time: today uses server local time. On serverless the timezone is
  unknown — compute IST explicitly (UTC + 5:30, fixed offset, same as the
  bot's `IST` constant). Never trust the isolate's local time.
- Plain-text bare-URL save: same regex as `_BARE_URL_RE` / `normalise_url`
  (max 2048 chars, no spaces, http(s) only, trailing punctuation stripped).

### 9.5 Quotas, dedupe, numbering
- All enforceable with DB queries, unchanged: 500 files / 5 GB total /
  30 files per rolling 24 h / 500 notes / 500 links / 20 reminders.
  Daily count is `created_at >= now - 86400`.
- Dedupe on save: `find_by_telegram_file_id` per user → reply "Already in
  your vault as #N". This also makes webhook re-delivery safe (Telegram
  retries a failed update; a re-delivered file save is a no-op reply,
  not a duplicate row).
- `user_num` = `MAX(user_num)+1` for that user, never reused after delete
  (a delete leaves a gap by design). After `/clear` or start-fresh wipe,
  numbering restarts at #1 (table empty → MAX is NULL → 1).
- `/clear` deletes files+notes+links (NOT reminders in the old code —
  decide: the degraded reminders table SHOULD be wiped too, or the user
  keeps getting reminders for a wiped vault; recommend wiping them and
  saying so). Start-fresh wipes files only (notes/links/reminders stay).

### 9.6 Menus, webhook, polling
- `setMyCommands`: default menu = the 11 essentials (start, help, files,
  search, get, stats, note, links, analyse); owner menu adds `/chat` +
  `/admin /users /ban /unban`, scoped to `chat_id = OWNER_ID`. Set once
  via `lib/setup.js` through `tgcloud run` (or lazily on first owner
  /start — prefer the explicit one-off run, it is auditable).
- The platform manages the webhook; `npx tgcloud webhook` shows sync
  state. `allowed_updates` follows the deployed handlers (message +
  callback_query only) — nothing else wakes the bot.
- Long polling, the systemd service, `ensure-running.sh`, the watchdog
  cron: all retired at cutover. The VM keeps the Python code + DB as the
  rollback, stopped.

## 10. Cutover + rollback

1. Announce: tell users nothing changes for them (same bot, same vault).
2. **Stop the old bot first** — `systemctl stop sanctum-sanctorum`
   (it is already stopped since Nov 16, 2026 — verify it is still stopped;
   a running poller + a webhook = 409 conflicts and lost updates).
3. BotFather → @SanctumVaultBot → Serverless ON (Aseem, phone — see HANDOFF.md).
4. `npx tgcloud login` (CLI token from Private Space) → `push` → `migrate`.
5. Import data (§8) → verify counts.
6. `npx tgcloud webhook sync` → confirm "in sync".
7. Set menus via `tgcloud run lib/setup.js`.
8. Live test from Aseem's phone + a second account: /start, send a small
   file, /get it back, /note, /links, /stats, /ask, /chat (owner),
   /analyse on a small .txt, the >50 MB forward path (the 260 MB file),
   a banned-user refusal (test with a throwaway id, then unban).
9. Watch for a day. Then — and only then — the Python bot is retired
   (not deleted).
**Rollback (any failure):** BotFather → Serverless OFF (webhook drops) →
`systemctl start sanctum-sanctorum` → the Python bot resumes polling from
the untouched local `vault.db`. Data written to the cloud DB during the
trial is exported the same way it was imported (via `tgcloud run` dump)
and re-imported to SQLite, or discarded if the trial was short — decide
at the time, do not improvise.

## 11. Build order (small steps — one `push` + verify per step)

0. **Human step (Aseem, phone):** BotFather → @SanctumVaultBot → Serverless
   ON; copy the CLI access token into AntiGem Private Space (never chat,
   never repo). See HANDOFF.md.
1. **Scaffold:** in `sanctum-sanctorum/serverless/` — `npm create @tgcloud/bot .`
   (never overwrites). `npx tgcloud login`. Read the scaffold's `AGENTS.md`
   + `docs/tgcloud-sdk.md` in full. Keep downloads small (mobile data).
2. **Probe (decides §7 and §9.1):** `lib/probe.js` run via `tgcloud run` —
   report `typeof crypto`, `crypto.subtle`, `DecompressionStream`,
   `TextDecoder`, `fetch`, `atob`/`btoa`, and a timed Gemini `fetch`.
   Record the results in HANDOFF.md before writing any port code.
3. **Schema:** `tgcloud/schema.js` (§5) → `push` → `migrate` (empty DB).
   Verify with `tgcloud run` reads.
4. **Store layer:** `lib/util.js` (pure helpers) → `lib/vault.js` (users,
   files, notes, links queries + quotas + dedupe + guards). Test each
   function with `tgcloud run` payloads.
5. **Skeleton bot:** `handlers/message.js` with /start + /help + plain-text
   chitchat only → `push` → live-test. Then add file-save + /get.
6. **Lists:** /list /files /images /videos /audio /docs /apps + search +
   stats + delete + notes + links (+ `callback_query.js` router).
7. **Destructive paths:** /clear + start-fresh, with confirmations.
   Test on a throwaway user, never the owner's vault.
8. **Admin + keys:** /admin /users /ban /unban; /setkey /delkey /mykey +
   `lib/keystore.js` (per the probe decision). Menus via `lib/setup.js`.
9. **AI:** `lib/ai.js` + /chat (owner) + /analyse for TEXT files.
   Then the PDF decision (§9.1).
10. **Local brain:** `lib/assistant.js` (/ask, arithmetic parser, jokes
    via `settings.joke_index`, IST clock) + reminders degraded mode.
11. **Data import + cutover** (§8, §10). **Live verification checklist (§12).**
12. **Handover update:** HANDOFF.md + LEDGER.md after every step; commit +
    push the repo after every step.

## 12. Verification checklist (before calling the port done)

- [ ] Probe results recorded (crypto.subtle? DecompressionStream?).
- [ ] `tgcloud status` clean; `webhook` in sync.
- [ ] Row counts match: 7 users / 5 files / 3 notes / 3 links; one file row
      spot-checked field-by-field against the JSON export.
- [ ] Aseem (owner): /start, save a file, /get it, /note, /links, /stats,
      /ask "how many files do I have?", /chat with the owner key.
- [ ] Second account: own vault isolated (cannot see owner's files);
      /analyse on a small .txt; /setkey + /mykey + /delkey.
- [ ] The 260 MB file: /get forwards the original message.
- [ ] A >20 MB file: /analyse refuses politely.
- [ ] Banned-user refusal (throwaway id, then unban).
- [ ] /remind stores + delivers late on next message (or is removed, per decision).
- [ ] Menus: default 11 in a non-owner chat; owner menu has /chat + admin.
- [ ] No secret in the repo: `git grep` for the bot token, CLI token,
      Gemini keys, `key_secret` — zero hits; `.tgcloud/` git-ignored.
- [ ] Rollback rehearsed once (Serverless OFF → VM bot back, or at least
      the commands written down and checked).

## 13. Open questions (for Aseem, not the builder)

1. **Key storage:** if the probe finds no `crypto.subtle` — pure-JS AES
   (more work) or plaintext keys in the cloud DB (downgrade, your call)?
2. **PDFs in /analyse:** pure-JS extractor (more work), an external
   extraction API (file content leaves Telegram), or drop PDFs?
3. **Reminders:** degraded late-delivery mode, or remove /remind?
4. **/clear and reminders:** wipe due reminders too? (Recommended: yes.)
5. **Old bot:** after a proven week, retire the Python bot or keep it
   warm as a standby? (Recommended: keep the code + DB, service stopped.)
