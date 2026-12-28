- [x] I added **one file** at `data/plugins/xingsheng6__dsh-kylin-notifier.yml` — that single file is the whole submission.
- [x] My repo's `package.json` declares **`dsh.bundle`** (`dsh.bundle.patch: ./cordis.patch.yml`, plus `dsh.client` for the browser half).
- [x] My repo is at least **1 day old** — created 2026-11-26.
- [x] `category: notify` — it raises desktop notifications.
- [x] Description states what the plugin does, no superlatives.
- [ ] My repo has the `dsh-plugin` topic.

The plugin sends a desktop notification when a DSH conversation completes, needs approval, or asks a question, on Kylin Linux (银河麒麟). Two renderers: a self-drawn macOS-style card (theme, position, entrance animation, dwell time, 17 selectable sounds with in-page audition) or the native freedesktop notification centre. Clicking a notification jumps back to the exact session via a deep link; the jump uses fixed probe ports (17873–17877) so it survives service restarts without any port-file negotiation. The settings page ships one-click diagnostics export (audit ledger + service log + journald slice + renderer log as a single .tar.gz). Published on npm as `dsh-kylin-notifier` (v1.3.4), repository field points back here. Screenshots and a 128px PNG icon are declared in the repo's own `screenshots.json`.
