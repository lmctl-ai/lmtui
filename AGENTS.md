# AGENTS.md

lmtui (formerly tuiauto) runs an interactive terminal program, shows what is on its screen, and types into it, from a script or an AI agent, without touching the desktop, keyboard or mouse. This repository holds only the public documentation and release notes. Closed source: the source code is not published here; public use is a free preview (README.md). The old names (tuiauto, lmctl-ai/tuiauto, tuiauto-* assets) keep working until the owner retires them: do not remove them from the README.

## Relationships

```repo-map
repo: lmctl-ai/lmtui
# No main relationships documented in this repository.
```

## Layout

- `README.md`: install instructions, platform table, quick start and the command table.
- `THIRD_PARTY_NOTICES.md`: notices of the bundled Terminus Font (used by `tuiauto screenshot`) and Microsoft ConPTY (Windows zip). They must stay.
- `LICENSE`: the proprietary preview license (owner, 2026-12-20). Do not change it.

## Build and test

Nothing to build or test here; the repo has no code. Binaries are published as release archives (Linux x64/arm64, macOS arm64, Windows x64) with `SHA256SUMS`.

## Rules for agents

- Edit documentation only. Keep the README command table and the quick start accurate; do not invent flags that the README does not list.
- Keep the stated platform requirements (for example Linux glibc 2.28 or newer) in step with what the README already says.
- Never commit secrets or tokens. No force-push. Docs-only commits should carry `[skip ci]`.

## Where to start

Read `README.md`.
