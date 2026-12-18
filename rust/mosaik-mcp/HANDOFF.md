# mosaik-mcp: where it stands (2026-12-16). Internal note: don't commit or publish it.

## Vision
An MCP server + CLI (Rust, on Mosaik's omnicore engine) that gives any AI agent the user's
messaging: WhatsApp, Instagram, Messenger, Telegram, Signal, Discord, Snapchat, TikTok, LinkedIn,
RCS, SMS. Read, reply, **call** (the flagship), automate. Runs locally: no server reads the
messages, no telemetry. The goal is to undercut the paid inbox and automation SaaS tools.
MCP first: it's quicker to sell than the Android app, and it pays for it.

Posture: users do what they want with their own accounts. Every safety default can be switched
off. The only thing that can't be bypassed is the licence check on paid features.

Distribution: `npx mosaik-mcp setup`, a /mcp page on the current site, the same GitHub repo (one
place for the stars), support on Discord (discord.gg/Nzz67Vp6ZQ).

## Done (nothing committed: don't commit without the user's go-ahead, and no Claude/AI attribution)
- **Tools**: 30, with read-only, destructive, idempotent and openWorld annotations, and profiles
  `--tools read|chat|calls|full`.
- **Safety**:
  - `panic` / `resume` (the stop switch);
  - send limits per network and account (`limits`, `--no-limits`);
  - other people's text wrapped in `<external>`, plus a prompt-injection warning;
  - incoming triggers can't call, broadcast or delete;
  - an AI call hangs up on its own (after 5 min, or 20 s without a voice);
  - human confirmation through MCP elicitation (auto, strict or off).
- **HTTP**: `http` (Streamable HTTP at /mcp, REST at /v1/tools), scoped tokens (`token create`)
  and an audit log.
- **Automations**:
  - 8 templates;
  - `test` a rule without sending anything;
  - Rhai scripts that receive `message`;
  - timed rules (`at`), webhooks for n8n, Make or Zapier;
  - examples/n8n (2 workflows).
- **Commands**:
  - `doctor`;
  - `setup [--yes]`: simple or advanced; adds it to Claude Code, Codex, Claude Desktop, Cursor
    and Windsurf;
  - `upgrade`, `activate`, and the `plan` tool: Stripe checkout through the licence Worker
    (`/checkout`, `/claim`), with a poll that turns the plan on by itself once paid.
- **Packaging**:
  - `packaging/mcpb` and tools/pack-mcpb.py;
  - `packaging/npm`: a wrapper that downloads the binary from the GitHub release, checks its
    SHA-256 and caches it;
  - tools/build-release.sh (`dist` profile, fat LTO).
- **README**: responsibility and no-telemetry notes, Discord link.
- **tools/tour.sh**: a guided tour that sends nothing (verified OK).
- **Tests**: `cargo test` gave 27 unit + 3 integration tests passing, before browser.rs.

## In progress or not finished
1. **src/browser.rs**: browser sign-in for the cookie networks (Messenger, LinkedIn…). It opens
   Chrome with a temporary profile on the real login page, reads the cookies over CDP (a WebSocket
   written by hand), then closes Chrome and deletes the profile. `main.rs` (`web_login`) calls
   `browser::login(...)`. The file changed on disk during the work (another session): re-read it,
   compile, test. Wire it into MCP `login_start` as well: today only the CLI uses it.
2. **Telegram**: the binary has to be built with `lab/secrets/telegram-app.env` sourced
   (TELEGRAM_API_ID/HASH via option_env!), otherwise it fails with "no Telegram API ID". The
   unlocked build (target/unlocked) was rebuilt with it; target/debug may not have been. The
   `mosaik-test` MCP server running in Claude Code runs target/debug: reconnect it after the
   rebuild.
3. **Calls**:
   - `listen` right after `say` returns audio that was already buffered (a short "hello"): it
     should only listen to what comes after.
   - Test again with Papa on WhatsApp (allowed by the user), with the 19 s melody
     (scratchpad melody.wav, regenerate it): measure the time to connect, the sound received,
     dropouts.
   - The silence hang-up (20 s) can cut a melody if the other person doesn't speak.
4. **Release workflow**: GitHub Actions `.github/workflows/mcp.yml` isn't written yet:
   - matrix linux-x64/arm64, darwin-x64/arm64, win32-x64;
   - secrets PREMIUM_ENV, RELEASE_ENV, TELEGRAM_APP_ENV, as in desktop.yml;
   - `tools/fetch-refs.sh` first;
   - a draft release tagged `mcp-v<version>` with the `.gz` and `.mcpb` files;
   - then fill `packaging/npm/checksums.json` and publish to npm.
5. **Site**: the /mcp page on site/ (plus llms.txt and the sitemap).
6. **Terms and privacy**: a simple MCP paragraph in /terms and /privacy (licence Worker).
7. **Docs**: SKILL.md and README for automations templates/test/script/at, setup, upgrade, browser
   sign-in.

## Live tests (lab data: /home/kotazi/mosaik/lab/mcp-test)
- Connected: WhatsApp (D@ni€l), Instagram (danielll_gnd_10000).
- To do: Telegram (after the rebuild), Messenger (browser sign-in), Instagram messages, reels and
  calls.
- Test messages only to test accounts or Signal Note to Self; calling real people only with the
  user's go-ahead. Test media: a plain coloured screen with a short description.
- Remove the "prix" and "reels" automation rules left in the lab data after testing.
- Payment can only be tested with a release build (`tools/build-release.sh`, licence server); the
  dev build has none.

## Rules
- Never extract or enter cookies, passwords, codes or keys for the user: browser sign-in is how
  that's handled.
- Disk ~13 GB free: `CARGO_INCREMENTAL=0`; target/ is regenerable.

## Audit to do
Review against `rust/mosaik-mcp`:
- http.rs and access.rs: tokens, constant-time comparison, scopes;
- guard.rs: limits, injection, the stop switch;
- server.rs: grant checks, elicitation, the premium error;
- browser.rs: local CDP only, the profile deleted;
- the npm wrapper: SHA-256 checked before running.
