# CLAUDE.md - operator-discord

## Project
Operator Discord bot: Rust (twilight 0.18) bot with own Lavalink v4 client for music, /ytdlp downloads, AutoMod, logs, verification. English-only. Public repo yhymid/Operator, branch `discord` (default).
Flat single package (no workspace): src/, deploy/, scripts/, CHANGELOG.md. Edition 2024, MSRV 1.88. Binary: `operator-discord`.

## Build, test, lint (CI enforces all three)
```
cargo fmt --all --check
cargo clippy --workspace --all-targets --locked -- -D warnings
cargo test --workspace --locked
cargo build --release --locked
```

## Run locally
```
cp -n deploy/.env.example .env; edit .env   # .env, config.json, cache/, logs/, .local-lavalink/ are git-ignored
cargo run --locked -- run        # or: cargo run --locked -- doctor
cargo run --locked -- commands sync --guild=<id>   # commands also sync on start (PUT overwrites)
cargo run --locked -- --version  # embeds git commit
```

## Branches and flow
- Only two branches: `discord` (default) and `telegram`; no main, no PRs. Old JS version = tag `js-final`.
- This is the `discord` branch. The other branch (telegram) is usually checked out as a git worktree in a sibling folder.
- `src/common/` MUST stay byte-identical on both branches. Change it in its own commit (must compile alone), then run `bash scripts/sync-common.sh` (copies and commits it on the other branch; CI warns on drift). New dependencies of common must be added to the other Cargo.toml by hand.
- Cargo.lock conflict between branches: take `--ours`, then `cargo metadata --offline`. Do not touch Cargo.lock otherwise.
- Remotes: `github` (push here) and `Operator` (a private mirror). NEVER push to the `Operator` remote.
- Push: `git -c credential.helper= -c credential.helper='!gh auth git-credential' push github discord`.
- Commit identity: `git -c user.name=yhym -c user.email=86289848+yhymid@users.noreply.github.com commit`, plus the Co-Authored-By trailer from the session.
- Before every push: secret scan (tokens, webhook links, server addresses, real Discord/Telegram IDs; placeholders only in .env.example and tests).

## Release and deploy
- Nothing is deployed, tagged or released without the owner's explicit order. "gotuj"/"kontynuuj" = implement, commit and push to this branch; "wdrażaj" = deploy to the server; a release happens only when the owner explicitly asks for it.
- Release = tag `discord-v<version>`; CI builds, checks `--version`, creates a DRAFT release from the CHANGELOG section (fails without it); the owner publishes it. Never tag on your own. Version/name of the next release is not chosen.
- Keep CHANGELOG.md `## Unreleased` current with every user-visible change. Stats tables in code blocks, English labels.
- Server deploy uses scripts/vps-build.sh and scripts/vps-deploy.sh (restart only when idle; ask the owner before forcing). Details in CLAUDE.local.md.

## Rules
- Rust only, light and fast; Lavalink/Java plugins are the accepted exception. No JavaScript.
- Diagnostics (`common/diagnostics.rs`, OPERATOR_DIAGNOSTICS=1) must stay complete; the owner wants more data, never less. A new measurement only needs a `record()` call.
- New behaviour-changing mechanisms get a config switch back to the old way.
- Never read or print .env values; never commit .env, config.json, cookies, state files.
- Drive is noexec: run scripts with `bash script.sh`; set exec bits with `git update-index --chmod=+x`.
- Do not re-propose rejected ideas: lavalink-rs swap, multiple Lavalink nodes, lowering opus quality, HEVC passthrough, lossless, Docker yt-cipher, improving /play matching.

## Gotchas
- Discord is English-only (user decision). Slash command groups: owner-only (cookies/update/sync/servers/presence/restart/dm, OWNER_IDS) vs admin (default_member_permissions). Subcommands, not `mode:` options (only /loop keeps `mode`; a test guards it).
- Music uses Lavalink (separate Java process, 127.0.0.1); `youtubePlaylistLoadLimit` must stay 100; never set `-Djava.net.preferIPv6Addresses`.
- /ytdlp duration filter must be `duration <=? 1800` (other forms break all downloads). Re-encode is H.264 x264 veryfast CRF 18.
- /cookies never echoes content; SSRF guard `common/net.rs ensure_public_host` must stay on every outbound user URL.
- `.env` parsing follows Node dotenv rules via own `common::env` parser (dotenvy choked on unquoted spaces).
- State/config files stay byte-compatible with the old JS format; corrupt state is kept as `.corrupt-<date>`.

## Pointers
- Docs: README.md, CHANGELOG.md, docs/deploy-vps.md, docs/research.md (research backlog), scripts/ops/README.md, commands.json (slash command list).
- Claude memory: operator-project, operator-vps-ops, operator-release-policy, operator-history, feedback-working-style.
