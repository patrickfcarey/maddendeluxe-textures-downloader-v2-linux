# Handoff

Where this fork stands and what to do next. Rewritten, not appended: the running history is in
[`worker_log.md`](worker_log.md). Read `AGENTS.md` first.

---

## RESUME HERE (2026-11-28)

**Branch `dm4800/dumps-sync/keep-emulator-folders-20261128`: the sync no longer deletes files the
texture pack never put there.** Fix commit `82b2642`, then `319c9e0` merges `upstream/main` (PR #6,
merged upstream on 2026-09-23 as `5dc2736`) so the derive can run. Before the fix a full sync and
the verification scan deleted the emulator's `dumps/` and a player's own `replacements/<folder>/`,
the after-sync cleanup removed hidden files inside `user-customs`, and the quick count counted
those files and kept asking for the full sync. Now a sync removes a file only when it sits in a
folder the pack has or the pack shipped it at the last synced version. RED/GREEN evidence is in the
`worker_log.md` entry of the same date.

**Waiting on the owner:**

1. The upstream pull request. `derive-pr.py prepare --rehearse` is GREEN (it would build
   `dm4800/up-sync-keep-unowned-files` at `c785e49`, 3 files: `README.md`,
   `frontend/components/SyncTab.tsx`, `src-tauri/src/commands/sync.rs`). The real `prepare` (no
   `--rehearse`) was refused by the agent's permission check on 2026-11-28 and was NOT run, so
   there is no ledger row and no publish command yet. Next: run the same `prepare` without
   `--rehearse` from the worktree, with the slug `sync-keep-unowned-files`, the three paths above,
   the title "Sync: only remove files the texture pack put there", and the message and body the
   lane staged (copy them out of the lane's scratch, or rewrite them from the fix commit's message);
   then write the publish command it prints here and run its `--dry-run`.
2. Merging the branch into the fork's `main`.

**Not done:** no build was run on a real install, and no player's texture folder was synced; the
evidence is the unit tests. The frontend was not type-checked (one added argument). The fetch of
the last synced version's file list is network code and has no test.

**PR #6** was merged upstream; the fork's `main` still needs `git merge upstream/main`.

## State (OBSERVED 2026-09-20)

- **Version 2.0.6** is on `upstream/main` (merge `4a7f120`; three README commits after it, tip
  `5af7c1a`). Every earlier Linux bundle should be treated as broken: 2.0.0 and 2.0.1 have the
  blank window and the library leak, 2.0.2 opens no link on SteamOS, 2.0.3 through 2.0.5 were
  test builds and must not ship.
- **All four games build and validate**, `tools/games.py validate --remote` GREEN. The Madden 05
  startup 404 is gone: its texture repo now carries `installer-data.json`.
- **The SteamOS link bug is fixed and confirmed by the owner** on a Valve Steam Machine. Two
  faults, both search order: the bundle's own `xdg-open` ran (no Plasma 6 case, exit 0), and
  `/usr/share` was promoted ahead of the Flatpak exports so a stub "Install Firefox" `.desktop`
  won. Mechanism and evidence: the header of `src-tauri/src/commands/open_external.rs`, and
  `worker_log.md` under 2026-09-19.
- **The app writes `~/textures-downloader-debug.log`**: version, OS, environment (secret-shaped
  names redacted), an opener survey, every opener attempt with the child's own output, and the
  webview console. Ask a user for it. A GitHub token cannot appear in it.
- **Working tree noise:** on this Windows drive every file shows modified from CRLF churn. HEAD
  stores LF. Convert a file to LF before staging it, and stage named files only
  (`git diff --ignore-cr-at-eol --stat HEAD` shows the real changes).

## Machines and paths

- **Build host:** the NAS, `ssh pacarey@192.168.68.185`. Checkout `/tank/builds/maddendeluxe-2.0.2`
  (the name is stale; contents track this fork). Build logs `/tank/builds/build-madden09-<ver>.log`.
  Container `tauri-linux-build:jammy`. The cargo target dir lives inside the checkout; keep it.
- **SteamOS test boxes:** `ssh valve-steam-machine` and `ssh steam-deck`, documented in
  `star-command/captured-reality/starbase/systems/`. Someone may be using the Steam Machine's
  screen (Plex); screenshot with `spectacle -b -n -f` before putting a window on it. Launch a GUI
  app with the session's environment (`/proc/$(pgrep -x plasmashell)/environ`) and act within the
  same SSH session, because the app dies when the session ends. XTEST clicks cannot raise a
  window under KWin; the app's `--diagnose-open` is the headless path.
- **Deliveries:** `C:\Users\root\Downloads\madden09-<ver>\`, never `Public\Downloads`. The owner
  runs builds from a Ventoy USB, `Ventoy/data/madden09-<ver>/`.
- **Commit identity:** Patrick Carey `<patrickfcarey@gmail.com>` as author AND committer, no
  attribution lines.

## Do not

- Push, open a PR, or dispatch CI to get a binary. Build on the NAS; publishing is the owner's.
- Ship anything numbered 2.0.3, 2.0.4 or 2.0.5.
- Run `check-appimage-opener.py` on the WSL box; its glibc is older than the build image and the
  failure is the environment, not the app.
- `pkill` an AppImage: its WebKit helpers SIGBUS when the FUSE mount vanishes.
- Add UI the owner did not ask for. A diagnostic banner was built and removed on 2026-09-20.
- Put a game name into shared source; games live under `games/<id>/`.

## Still owed

- The owner pushes the fork's `main` (command above).
- The mod author merges PR #6; then `git merge upstream/main` on `main`.
- Optional: identify what the rig's `~/madden-linux-test/pr4.AppImage` was built from.
