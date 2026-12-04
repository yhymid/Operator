# CLAUDE.md - operator-telegram

## Project
Operator Telegram bot: Rust bot (minimal own Bot API client) for /ytdlp downloads and status, served via a local telegram-bot-api. Messages stay Polish. Public repo yhymid/Operator, branch `telegram`.
Flat single package (no workspace): src/, deploy/, scripts/, CHANGELOG.md. Edition 2024, MSRV 1.88. Binary: `operator-telegram`.

## Build, test, lint (CI enforces all three)
```
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
cargo build --release --locked
```

## Run locally
```
cp -n deploy/.env.example .env; edit .env   # .env is git-ignored
cargo run --locked            # see README.md for needed env (ADMIN_IDS numeric, optional ALLOWED_CHAT_IDS)
cargo run --locked -- --version
```

## Branches and flow
- Only two branches: `discord` (default) and `telegram`; no main, no PRs. Old JS version = tag `js-final`.
- This is the `telegram` branch. The other branch (discord) is usually checked out as a git worktree in a sibling folder.
- `src/common/` MUST stay byte-identical on both branches. Change it in its own commit (must compile alone), then run `bash scripts/sync-common.sh` (copies and commits it on the other branch; CI warns on drift). New dependencies of common must be added to the other Cargo.toml by hand.
- Cargo.lock conflict between branches: take `--ours`, then `cargo metadata --offline`. Do not touch Cargo.lock otherwise.
- Remotes: `github` (push here) and `Operator` (a private mirror). NEVER push to the `Operator` remote.
- Push: `git -c credential.helper= -c credential.helper='!gh auth git-credential' push github telegram`.
- Commit identity: `git -c user.name=yhym -c user.email=86289848+yhymid@users.noreply.github.com commit`, plus the Co-Authored-By trailer from the session.
- Before every push: secret scan (tokens, webhook links, server addresses, real Discord/Telegram IDs; placeholders only in .env.example and tests).

## Release and deploy
- Nothing is deployed, tagged or released without the owner's explicit order. "gotuj"/"kontynuuj" = implement, commit and push to this branch; "wdrażaj" = deploy to the server; a release happens only when the owner explicitly asks for it.
- Release = tag `telegram-v<version>`; CI builds, checks `--version`, creates a DRAFT release from the CHANGELOG section (fails without it); the owner publishes it. Never tag on your own. Version/name of the next release is not chosen.
- Keep CHANGELOG.md `## Unreleased` current with every user-visible change. Stats tables in code blocks, English labels.
- Server deploy uses scripts/vps-build.sh and scripts/vps-deploy.sh (restart only when idle; ask the owner before forcing). Details in CLAUDE.local.md.

## Rules
- Rust only, light and fast. No JavaScript.
- Diagnostics (`common/diagnostics.rs`, OPERATOR_DIAGNOSTICS=1) must stay complete; the owner wants more data, never less. A new measurement only needs a `record()` call.
- New behaviour-changing mechanisms get a config switch back to the old way.
- Never read or print .env values; never commit .env, config.json, cookies, state files.
- Drive is noexec: run scripts with `bash script.sh`; set exec bits with `git update-index --chmod=+x`.
- Do not re-propose ideas the owner already rejected: lowering audio quality, HEVC passthrough, lossless (full list incl. Discord/Lavalink-only items in Claude memory `operator-project`).

## Gotchas
- Messages stay Polish. Admins by numeric `ADMIN_IDS` only (`ADMIN_USERNAMES` was removed). Per-user queue 3.
- /ytdlp: same limits and x264 veryfast re-encode as Discord; no AV1 on Telegram until the owner verifies mobile playback; long-poll waits are recorded in seconds, outside the latency table.
- Bot API endpoint: `TELEGRAM_API_ROOT` defaults to api.telegram.org; production uses a local telegram-bot-api server by choice (its secrets live outside the repo, never commit).
- `.env` parsing follows Node dotenv rules via own `common::env` parser (dotenvy choked on unquoted spaces).
- State/config files stay byte-compatible with the old JS format; corrupt state is kept as `.corrupt-<date>`.

## Pointers
- Docs: README.md, CHANGELOG.md, scripts/ops/README.md. More docs (docs/deploy-vps.md, docs/research.md) live on the `discord` branch.
- Claude memory: operator-project, operator-vps-ops, operator-release-policy, operator-history, feedback-working-style.
