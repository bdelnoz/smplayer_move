<!--
DOCUMENT INFORMATION
Document Name: SPECIFICATIONS_GLOBAL.md
Author: Bruno Delnoz
Email: bruno.delnoz.chatgpt@pm.me
Version: v1.0.0
Date / Time: 2026-11-12 21:08
Project: smplayer_move
Short description: Global repository baseline
-->

# smplayer_move — Global Specification

## Purpose
Provide a safe, keyboard-driven video sorting tool for Kali Linux XFCE and SMPlayer. Copy the file currently loaded by SMPlayer to a configurable target directory, including while playback is paused.

## Global scope
A versioned local CLI application, its optional XFCE global shortcut installer, its test suite, and repository documentation. It operates on local, regular media files only.

## Stable verified repository behavior
The user reported a local Git repository at `/mnt/data2_78g/Security/scripts/Projects_multimedia/smplayer_move`, with branch `main` and a public remote `https://github.com/bdelnoz/smplayer_move`. The user removed the automatically created `README.md`. These facts derive from terminal output, not from direct repository access. No existing application source code was verified.

## Repository architecture
- `smplayer_move.py`: CLI entry point and copy operation.
- `install_shortcut.sh`: optional XFCE keyboard binding installation/removal.
- `tests/test_smplayer_move.py`: unit tests for resolver and copy logic.
- Root documentation: `README.md`, `CHANGELOG.md`, `INSTALL.md`, `WHY.md` and four specification files.
- `.gitignore`: existing file is preserved, never overwritten without reviewing its contents.

## Global functional requirements
1. Identify the exact local video loaded in SMPlayer, not a random file in the playlist.
2. Support playing and paused states equivalently.
3. Copy the source to a configurable directory without affecting playback or source.
4. Never overwrite an existing destination; use unique suffixes or atomic exclusive creation.
5. Distinguish missing player, ambiguous player instances, unresolvable sources, network URLs and copy errors.
6. Support a configurable shortcut with default `Ctrl+Shift+C` and preserve preexisting conflicting bindings.
7. Provide user feedback through desktop notifications and CLI exit codes.
8. Support `--help`, `--changelog`, `--prerequis`, `--simulate`, `--exec` and `--dest_dir` where appropriate.

## Global non-functional requirements
- Python 3 standard library for copying; no root privileges required.
- Linux only; Kali Rolling XFCE as deployment target.
- Robust handling of spaces, Unicode and shell metacharacters in paths.
- No use of process argument heuristics as a guaranteed identification mechanism.
- Use SMPlayer's active playback backend interface if reliable access is available; verify the correct source with real Kali/SMPlayer tests before release.
- Do not copy from a file that may be modified during the operation without warning.
- Log operations without exposing secrets or full private paths to public files.

## Global inputs
Running SMPlayer session, current playable local media file, target directory, optional CLI and environment configuration.

## Global outputs
A separate media file with preserved content and optionally metadata, notification of the result, meaningful exit status, optional local logs.

## Global files and directories
The repository is independent of install location. The video target is a user-configured path, initially `~/Videos/TRI` for backward compatibility with the earlier discussion. Install only to user-scoped locations such as `~/.local/bin` when requested.

## Global interfaces and commands
`smplayer_move.py --help`, `--prerequis`, `--simulate --dest_dir PATH`, `--exec --dest_dir PATH`, `--changelog`. A shortcut installer provides separate install/check/uninstall actions and must not overwrite an existing XFCE mapping silently.

## Global constraints and safety rules
- Never delete or move the original in v1.
- Never overwrite a different destination file.
- Do not change Git branches or push to GitHub automatically.
- Do not change AGENTS.md, CLAUDE.md, their links, or the existing `.gitignore`.
- No secret files or external uploads.
- For multiple instances, refuse ambiguities instead of selecting the highest PID.

## Global validation and acceptance criteria
- An SMPlayer video can be copied while playing and paused.
- Paused copy uses the same media selection.
- Same-named destinations remain unchanged.
- URLs, missing files, ambiguous instances and permissions fail safely.
- No interruption to playback.
- Tests cover filenames with Unicode, spaces and special characters.
- Shortcut preexisting binding remains intact until the user explicitly approves changes.

## Task-scoped specification boundary
Detailed behavior, release options, and the implementation mechanism belong to `SPECIFICATIONS.md`. This global baseline may be amended only with a versioned specification change.

## Out-of-scope items
Deletion, renaming, moving, transcoding, metadata tagging, cloud synchronization, remote media download, Git operations.

## Changelog
### v1.0.0 — 2026-11-12 21:08
- ADDED: Initial global specification for the SMPlayer video sorting repository.
