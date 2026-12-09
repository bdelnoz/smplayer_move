<!--
DOCUMENT INFORMATION
Document Name: SPECIFICATIONS.md
Author: Bruno Delnoz
Email: bruno.delnoz.chatgpt@pm.me
Version: v1.0.0
Date / Time: 2026-11-12 21:08
Project: smplayer_move
Short description: Initial implementation scope
-->

# smplayer_move — Initial Task Specification

## Purpose
Implement a reusable hotkey-driven **copy current video** action integrated with SMPlayer on Kali XFCE.

## Scope
First release v1.0.0: local video copy, configurable destination, shortcut setup, feedback, docs and tests. It must work with SMPlayer paused or playing.

## Existing verified behavior
Only repository bootstrap output is supplied. An earlier inline prototype attempted to parse MPV/MPlayer child process arguments but was not validated on the user's system; treat it as an unverified prototype, not a safe baseline.

## Functional requirements
1. Identify the currently loaded video (not a playlist selection and not the last process with a media-looking argument).
2. Resolve local `file://` URI paths carefully; reject HTTP, HTTPS and other remote schemes.
3. Require an existing readable regular source file.
4. `--dest_dir PATH` determines the destination; persistent configured default can be `~/Videos/TRI`.
5. `--simulate` prints intended source, destination, selection method and conflicts without copying.
6. `--exec` copies the currently loaded source, including when paused.
7. Copy to a temporary file in target directory and atomically publish without overwriting; preserve metadata where feasible; clean temporary files after error.
8. Show success/failure notifications when desktop notification service is available, and always return a meaningful exit status.
9. Fail closed on multiple candidate SMPlayer windows without a trustworthy active-instance selector.
10. Provide CLI `--help`, `--changelog`, `--prerequis`; without arguments print help; support an optional diagnostic command.
11. Provide a local XFCE shortcut installer which checks existing shortcut conflicts before changes; default binding `Ctrl+Shift+C`.
12. No root privileges and no Git operations.

## Non-functional requirements
Standard-library Python where feasible, readable comments, versioned headers, append-only internal changelogs, idempotent installation, filenames with spaces and Unicode, no data loss, predictable errors.

## Inputs
SMPlayer active session, video file path obtained from an accurately verified interface, optional target folder and user invocation.

## Outputs
Unique destination copy, notification, CLI result, optional diagnostics and local logs.

## Files and directories concerned
New: `smplayer_move.py`, `install_shortcut.sh`, `tests/test_smplayer_move.py`, `README.md`, `INSTALL.md`, `WHY.md`, `CHANGELOG.md`. Four specification files delivered in specification-first stage. Existing `.gitignore` preserved.

## Interfaces and commands
- `python3 smplayer_move.py --prerequis`
- `python3 smplayer_move.py --simulate --dest_dir "$HOME/Videos/TRI"`
- `python3 smplayer_move.py --exec --dest_dir "$HOME/Videos/TRI"`
- `python3 smplayer_move.py --changelog`
- `./install_shortcut.sh --simulate` / `--install` / `--prerequis` / `--changelog`

## Constraints and safety rules
No data deletion; no overwrites, no automatic shortcut takeover, no Git or remote write, no editing protected governance files. If reliable SMPlayer source introspection is absent, fail safely and report it rather than copying a guessed file.

## Validation and acceptance criteria
1. Install on Kali XFCE without modifying system packages unexpectedly.
2. Playing file copied correctly; paused file copied correctly.
3. Duplicate basename does not overwrite previous copy.
4. Copy error is explicit and source remains unchanged.
5. Playlist changes do not result in copying a stale or next video.
6. CLI tests pass and manual XFCE shortcut test passes on user's machine.
7. No-argument command displays structured help.

## Out-of-scope items
Move/delete, thumbnail UI, editing video, playlist curation, cloud uploads, Git commit/push.

## Implementation gate
SOLO SCRIPTING specification-first workflow: these specifications are proposed, not approved. No application implementation or installation is represented as completed. User acceptance (`GO`) authorizes implementation.

## Changelog
### v1.0.0 — 2026-11-12 21:08
- ADDED: Initial task specification for copy-current-video automation.
