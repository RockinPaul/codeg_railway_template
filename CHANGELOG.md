# Changelog

## 2026-12-02 — codeg 0.50.2

- `codeg` runs `xintaofei/codeg:0.50.2` (was 0.45.0), five minor releases: the Harness Engineering
  page (MCP servers, skills and SRN Harness plugins, moved out of Settings), per-conversation model
  and reasoning settings, a personal assistant activity panel, fuller token statistics, and agent
  updates (Claude Code ACP 0.110, Codex ACP 2.10, OpenCode, Kimi Code, Antigravity CLI and others).
  Fixed: `codeg-server` no longer stops accepting connections when a workspace folder sits on a slow
  network mount.
- Upstream's `Dockerfile` and compose file are unchanged, and no existing `CODEG_*` variable changed.
  New ones are optional: `CODEG_PUBLIC_URL` and `CODEG_SRN_*` configure SRN account sign-in in
  Codeg Web, which stays off until the server instance is registered.

### Upgrading an existing deployment

Nothing to change; the token stays the same. **Back up `/data` first** if you rely on its history:
on first start `codeg` applies seven forward-only database migrations (SRN web sign-in,
conversation selector state, the personal assistant tables and indexes, model provider protocols).
