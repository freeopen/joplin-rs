# joplin-rs

A Joplin client written in Rust:

1. **E2EE sync, WebDAV only** - syncs a Joplin vault to/from a WebDAV sync
   target, encrypting and decrypting end-to-end-encrypted content (password
   master key).
2. **Notes you can edit** - browse, edit and organize notes in a GUI with
   Markdown rendering and editing, or use the CLI.

## Why joplin-rs

Joplin is my favorite daily note-taking tool, but the official client kept
raising its macOS requirements. My old MacBook cannot run anything newer than
macOS Big Sur, so recent official builds will not install on it; and after
downgrading to the last compatible Joplin release, it could no longer sync
properly with newer Joplin versions.

joplin-rs is a from-scratch Rust client built for exactly this situation:

1. **Compatibility first** - the primary goal is to run well on macOS Big Sur
   and other hardware/OS combinations the official client has dropped.
2. **Roadmap** - today: two-way E2EE sync, browsing, note editing and
   attachment upload; next: more editors.
3. **Design philosophy** - fast, just-enough features, wide device
   compatibility.

## What works

- WebDAV two-way sync (PROPFIND/GET/PUT/DELETE, basicDelta algorithm like
  Joplin): downloads remote changes with a timestamp context, uploads local
  edits/creations (encrypted for E2EE vaults), physically deletes remote files
  for locally-deleted items, and refuses mass deletion with a 90% fail-safe.
  Conflicting notes are merged three-way against the last synced version:
  non-overlapping edits merge automatically and upload the result, while
  overlapping edits leave Git-style `<<<<<<< LOCAL` / `>>>>>>> REMOTE` markers
  in the local note and block its upload until the markers are removed. Notes
  without a usable common ancestor (and oversized/locked notes) fall back to a
  Joplin-style conflict copy. Non-note items keep the remote version.
- E2EE encrypt and decrypt:
  - master keys: `KeyV1` (PBKDF2-HMAC-SHA512 x220k + AES-256-GCM) and the legacy
    `SJCL1a/1b/3/4` password master keys used by real Joplin 1.x/2.x vaults
  - item blobs: `StringV1` (JED01 container, chunked) for both reading and
    writing (uploads use the active master key)
  - resource blobs: `FileV1` (download and upload; attachments are encrypted
    with the active master key on E2EE targets)
  - legacy `SJCL1a/1b/3/4` items (AES-CCM, byte-exact port of sjcl's mode)
  - item payloads encrypted with legacy SJCL (method 1a/1b/3/4) as well as `StringV1`
  - `SJCL`/`SJCL2` (OCB2) and PPK (RSA) master keys are reported as unsupported
    per item instead of failing the sync
- Local storage: SQLite (`items` + `sync_items` + `kv` + `resource_blobs` +
  `resource_fetch_times`)
- CLI: `sync` (two-way), `doctor`, `list`, `show`, `search`, `export`,
  `set-password`
- Encrypted-then-decrypt flow: sync without a password stores items
  encrypted (`pending decryption`); a later sync with the password decrypts
  and replaces them automatically
- Search: multi-word AND search over title+body (CLI `search` and GUI),
  with notebook/tag/todo filters (`--folder`, `--tag`, `--todo`,
  `--completed`), snippets (`--snippets`) and JSON output (`--json`)
- GUI (gpui-kit / Zed GPUI): Notebooks column on the left and Notes column on
  the right (each collapsible, with scrollbars and a highlighted selection),
  full-text search via a `Cmd+Option+F` prompt dialog (matches render in the
  Notes column with snippets, and an active-search bar with a clear button
  appears while a query is applied), in-note find (`Cmd+F`, `Cmd+Shift+F` to
  replace), a note-list right-click menu (new / delete / protect / move),
  Markdown rendering (GFM tables/task lists/code blocks, text selection) with
  decrypted resource images and one preview line per source line (single
  Markdown newlines render as breaks; code blocks and tables are untouched),
  Markdown **editing** with autosave (3s after
  typing, and immediately on blur or when switching notes) toggled with
  `Cmd+E`, create/delete notes and create/rename/delete notebooks (a notebook
  can only be deleted once its notes are), two-way sync with live status,
  rounded macOS Joplin app icon (dock/window) and About via the native
  app-name menu (in-window About on other platforms), optional reading
  password that gates notes marked as protected
- Attachments: insert a file into the open note from the editor with the
  **附件** button (native file picker). The file becomes a Joplin resource,
  is embedded as an image when it is an image, and is uploaded on the next
  sync (encrypted as `FileV1` on E2EE targets). Deleting a resource removes
  both its metadata and `.resource/{id}` blob remotely.

## GUI usage

The GUI restores your last session on launch (last notebook + its most
recently opened note; falls back to the newest note) and syncs on launch.

**Shortcuts** (macOS / Linux+Windows):

| Action | macOS | Linux/Windows |
| --- | --- | --- |
| Toggle notes panel (focus when shown) | `Cmd+B` | `Ctrl+B` |
| Toggle notebooks panel (focus when shown) | `Cmd+Option+B` | `Ctrl+Alt+B` |
| Focus notebooks list | `Cmd+1` | `Ctrl+1` |
| Focus note body | `Cmd+2` | `Ctrl+2` |
| Focus notes list | `Cmd+3` | `Ctrl+3` |
| Quit (syncs pending changes first) | `Cmd+Q` | `Ctrl+Q` |
| Search all notes (title and body) | `Cmd+F` | `Ctrl+F` |
| Find next in the current note (uses the search term) | `Cmd+G` | `Ctrl+G` |
| Find in current note (first match) | `Cmd+Option+F` | `Ctrl+Alt+F` |
| Toggle edit/preview for the open note | `Cmd+E` | `Ctrl+E` |
| Settings | `Cmd+,` | `Ctrl+,` |
| Sync | `Cmd+R` | `Ctrl+R` |
| Hide joplin-rs (macOS) | `Cmd+H` | — |
| Hide other apps (macOS) | `Cmd+Option+H` | — |
| Minimize window (macOS) | `Cmd+M` | — |
| Close window (macOS) | `Cmd+W` | — |

On macOS the app follows the platform convention of staying alive after its
last window closes, and the standard app menu carries Hide / Hide Others /
Show All plus a Window menu (Minimize / Zoom / Close). To bring the window
back, click the Dock icon, or select joplin-rs in the `Cmd+Tab` switcher and
press `Cmd+Option`; a minimized window is restored and a closed one is
recreated (the last session is loaded again).

Showing a panel with its shortcut also focuses it; hiding a focused panel moves
focus back to the note body. With a list focused, `j`/`k` move a single
highlighted row. In the notebooks list `j`/`k` immediately switch notebook,
refresh the notes list and open that notebook's most recent note; `Enter` moves
focus to the notes list. In the notes list `Enter` opens the note and focuses
the body. In preview mode `j`/`k` scroll the body by half a viewport; in edit
mode they move the cursor.

Right-click a note in the Notes column for **New / Delete note / Protect this
note / Move**; protecting a note (or removing its lock) uses the reading
password.

Global shortcuts work immediately after launch (the root view takes focus on
startup).

**Vim editing** is on by default (`vim_mode`); the note editor starts in
NORMAL mode with a mode badge in the header
(NORMAL/INSERT/VISUAL/V-LINE/V-BLOCK, plus the pending command such as `:w`
or `/word`). NORMAL, VISUAL, V-LINE and V-BLOCK show exactly one block cursor;
INSERT keeps the native thin caret. The block is painted by the vendored
gpui-base caret path, blinks with the native caret timer, and inverts the
character underneath (cursor color block, editor-background glyph).

Supported: `Esc`, `i a I A o O`, `h j k l w b 0 $ gg G`, counts (`3j`, `12G`,
`2dd`, `3x`, `d2w`), `Ctrl-f/b/d/u` page and half-page motions, `x dd yy dw d$`,
`p P`, `u`/`Ctrl-r`, `.`, `r{char}` (with count), `/word ?word n N`,
`:w :q :wq :x`, `ZZ`, and substitutions (`:%s/old/new/g`,
`:2,5s/old/new/g`, `:s/old/new[/g]`). Substitute flags: `g` replaces every
match on a line, `i` matches case-insensitively, and `c` asks `y/n/a/q/l`
before each replacement.

Visual modes: `v` (character, includes the cursor character), `V` (line), and
`Ctrl-v` (block; `Ctrl-q` also works where Ctrl-v is paste). All three support
`d`, `y`, `c`, `>`, `<`, `~`, `o` (swap endpoint; block corner in V-BLOCK),
`gv` (restore the last selection), and `iw`/`aw`/`ip`/`ap` text objects.
`V-BLOCK` additionally supports `O` (other corner), `I` (insert at the block's
left edge on every line), `A` (append at the right edge) and `c` (change the
block), using native multi-cursor editing. Block columns use display width
(CJK = 2, Tab = 4). `>`/`<` indent by four spaces (`3>` applies three levels);
the codebase has no global indent setting. Visual `:` pre-fills `:'<,'>`:
`:'<,'>s/old/new/g`, `:'<,'>sort`, and `:'<,'>sort!` (descending) only touch
the selected lines.

It can be turned off in Settings. Macros, named registers, marks, `f/t`, `J`,
`>>/<<`, mouse block selection, and visual `p` replacement remain out of
scope; `j`/`k` move by visual row when soft wrap is active.

**Settings** (`Cmd+,` / toolbar) mirror the CLI config surface — WebDAV
URL/username, WebDAV and E2EE passwords (stored encrypted at rest exactly
like `joplin-rs set-password`), TLS options, and toggles for Vim mode,
sync-on-startup and sync-before-quit.

**Sync lifecycle**: the status bar shows `· N local changes pending` while local
notes have unsynced changes; quitting (menu, `Cmd+Q`, or the window close button
when changes are pending) syncs first when `sync_on_quit` is on, then exits.
On macOS, closing the window with nothing pending leaves the app running, so
the Dock icon / `Cmd+Tab` can bring the window back (see the shortcuts above).

**Conflicts**: when a note changed both locally and remotely, the client merges
the two versions against the last synced copy. Clean merges upload
automatically. Overlapping edits are written into the note with
`<<<<<<< LOCAL` / `=======` / `>>>>>>> REMOTE` markers, the note header and
status bar show the unresolved count, and the note is not uploaded until the
markers are removed (autosave then clears the conflict on the next sync). Notes
without a merge base fall back to a Joplin-style conflict copy.

New `config.toml` keys (all default to `true` when absent): `vim_mode`,
`sync_on_startup`, `sync_on_quit`.

## Build

```
cargo build --release
```

## Versioning and releases

The build version is derived automatically from git (no manual Cargo.toml
bumps):

- Latest tag `vM.I.P`, with `feat`/`fix` commits after it -> the strongest
  level applies exactly once, release-style: `feat` -> minor (patch resets),
  `fix` -> patch, and a `!` (e.g. `feat!:`) -> major (minor and patch reset);
  other commit types do not bump, and no bump at all skips the release
- No version tag yet -> the same bump rules applied over the whole history
  on top of the Cargo.toml version
- Outside a git checkout -> the plain Cargo.toml version

`joplin-rs --version` and the GUI About panel report the same string,
`vX.Y.Z (<commit-hash>)` (the hash is omitted when built outside a git
checkout). The hash is display-only: GitHub Release tags are the plain
`vX.Y.Z` with no hash suffix.

Every push to `master` is built for Linux, Windows and macOS (x64/arm64) and
published as an official GitHub Release; CI creates the matching plain tag
`vM.I.P` on the pushed commit. To mark a milestone manually, push a
tag like `v0.2.0` (prefer bumping minor/major so the new patch base does not
go backwards relative to the automatically accumulated patch number).

Each Release body is generated by `tools/release-notes.sh` from
`git log <previous tag>..<release tag>`: it reports the commit count and
feat/fix/perf/other breakdown, then lists every non-merge commit (excluding
release commits) under its Conventional Commits section with a short-hash link
to GitHub, plus a full comparison link. This means the Release page shows the
complete change set since the previous version, not just a summary.

Release artifacts: Linux and Windows ship both binaries (CLI `joplin-rs` +
GUI `joplin-rs-app`) in `tar.gz` / `zip`. On macOS the `tar.gz` carries the
CLI binary only, and the GUI additionally ships as a DMG containing a
`joplin-rs.app` bundle plus an `Applications` shortcut to `/Applications`
(drag the app onto it; ad-hoc signed, not notarized, so use right-click ->
Open on first launch). To package it locally on a Mac:

```
cargo build --release --target aarch64-apple-darwin
tools/make-dmg.sh --target aarch64-apple-darwin
```

## CLI usage

Create `config.toml` (default location: `~/.joplin/config.toml`):

```toml
webdav_url = "https://example.com/remote.php/dav/files/user/joplin"
username = "user"
password = "webdav-password"        # WebDAV account password
e2ee_password = "e2ee-password"     # optional; master key password (prompted if missing,
                                    # or leave empty + run sync to store items encrypted)
```

### Storing passwords encrypted at rest

Instead of putting a plaintext password in `config.toml`, encrypt it with a
machine-local key:

```
joplin-rs set-password              # prompts twice, no echo
joplin-rs set-password --password '...'   # non-interactive
printf '%s' "$PW" | joplin-rs set-password   # one line from stdin (scripts)
joplin-rs set-password --e2ee       # store the E2EE master-key password instead
```

This writes `password` (or `e2ee_password` with `--e2ee`) as an
`enc:v1:<base64>` value and keeps the random 256-bit key in
`~/.joplin/secret.key` (mode 0600, generated on first use). Both the CLI and
the GUI decrypt it transparently; legacy plaintext values still work. Protect
`secret.key` like the password: anyone with both files can decrypt it, and a
lost key makes the stored passwords unrecoverable.

Then:

```
joplin-rs doctor                  # checks info.json + master key password
JOPLIN_RS_PASSWORD=e2ee-password joplin-rs sync
joplin-rs list                    # or: list --item-type folder / tag
joplin-rs search "hello"          # title/body search
joplin-rs search "meeting notes"  # multi-word AND search
joplin-rs search project --folder <notebook-id> --snippets
joplin-rs search todo --todo --completed   # only completed todos
joplin-rs search xxx --json       # machine-readable output
joplin-rs show <note-id>
joplin-rs export <note-id> --output note.md
```

Data directory (SQLite db): `~/.joplin/` (override with `--data-dir` or
`JOPLIN_RS_DATA_DIR`).

## GUI usage

```
cargo run -p joplin-rs-app
```

Same config file. Press **Sync** to download; click a note to render it.

The GUI renders text with the system UI font (PingFang on macOS) and falls
back through the platform font stack for CJK. Set
`JOPLIN_RS_FONT=/path/to/font.ttf` to force a specific font family.

## Supported sync-target format

Compatible with Joplin's WebDAV target (sync version 3, `info.json`) for both
download and upload. Legacy `.sync/version.txt` targets are not supported.

## Tests

```
cargo test --workspace
```

- `crates/core/tests/crypto_fixtures.rs`: decrypts vectors generated with the
  vendored SJCL from the Joplin repo + node webcrypto
  (`tools/generate_fixtures.js`)
- `crates/core/tests/e2e_sync.rs`: full sync against a fake WebDAV server
  serving a TS-generated encrypted vault; asserts note/folder/tag/resource
  parity, no-op re-sync, deletions, fail-safe and wrong-password behaviour
- `crates/core/tests/upload_sync.rs`: two-way sync against a fake WebDAV
  server - create/edit/rename/delete upload (plaintext and E2EE), a second
  client reproducing the changes, and a remote-changed conflict being skipped
- `crates/core/tests/legacy_sjcl_sync.rs`: full sync of a legacy SJCL vault
  (SJCL4 master key + SJCL1b items)
- `crates/core/tests/plaintext_resource.rs`: unencrypted vault with a binary
  resource must round-trip byte-exact

## Not implemented (yet)

- Sync targets other than WebDAV
- PPK (public/private key) master keys
- OCB2-based legacy encryption (SJCL 1/2)
- Note history / revisions, plugins, note locking
