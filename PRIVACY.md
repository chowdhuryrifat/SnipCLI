# Privacy Policy for SnipCLI

**Last Updated:** December 14, 2026

SnipCLI (`snip`) is an offline, local-only command-line code snippet manager written in C++17 with zero external runtime dependencies. SnipCLI does not collect, transmit, or share any personal information or telemetry.

---

## 1. What Data Is Stored Locally

SnipCLI persists **only** the code snippets and metadata that you explicitly add using `snip add` (either inline via `--code` / `-c` or imported from a local file you specify via `--file` / `-f`). Each record in the local JSON database contains solely the following fields:

- `id` — Sequential numeric identifier assigned locally (`1..N`).
- `title` — Snippet title provided by the user.
- `language` — Programming language identifier provided by the user (for example, `cpp`, `python`).
- `code` — Source code text provided by the user.
- `tags` — Array of category tag strings provided by the user (`[]` when omitted).
- `createdAt` — ISO 8601 creation timestamp generated from the local system clock.
- `updatedAt` — ISO 8601 modification timestamp generated from the local system clock.

SnipCLI does **not** collect names, email addresses, account credentials, hardware or device identifiers, IP addresses, geolocation, command history, analytics, or crash dumps. Personal data is present in the local database only if you choose to type or import it into a snippet yourself.

SnipCLI stores `snippets.json` as unencrypted, plain-text UTF-8 JSON so that you can inspect, back up, or version-control your snippets directly. Do not store passwords, API keys, or other secrets in plain-text snippets unless the underlying disk or directory is protected by operating-system encryption.

---

## 2. Where Data Is Stored Locally

### Default Storage Path
When `SNIPCLI_STORAGE_PATH` is not set, SnipCLI resolves the snippet database path using the current user's environment:

- **Windows:** `%APPDATA%\SnipCLI\snippets.json` (for example, `C:\Users\<username>\AppData\Roaming\SnipCLI\snippets.json`)
- **Linux & macOS:** `$HOME/.snipcli/snippets.json` (`~/.snipcli/snippets.json`)

If the parent directory does not exist when a storage operation runs, SnipCLI creates it automatically.

### Custom Storage Path Override (`SNIPCLI_STORAGE_PATH`)
Setting the `SNIPCLI_STORAGE_PATH` environment variable to a non-empty file path overrides the default location on all platforms. SnipCLI reads and writes snippets exclusively at that configured path.

### Lock File and Atomic Write Temporary File
- **Advisory Lock File (`<storage-path>.lock`):** During write operations (`snip add` and `snip delete`), SnipCLI creates and locks a sibling file named `<resolved-storage-path>.lock` (for example, `%APPDATA%\SnipCLI\snippets.json.lock` or `~/.snipcli/snippets.json.lock`) using operating-system file locks (`LockFileEx` on Windows, `flock` on POSIX). Lock acquisition polling is bounded by `SNIPCLI_LOCK_TIMEOUT_MS` (default `10000` ms). The `.lock` file is empty (`0` bytes) and never contains snippet content or personal information.
- **Transient Temporary File:** When saving updates, SnipCLI writes the serialized JSON to a temporary sibling file in the same parent directory (`.<filename>.tmp.<ticks>_<seq>`, created with owner-only `0600` mode on POSIX) and atomically replaces the target storage file (`MoveFileExW` on Windows, `rename` on POSIX). If a write fails before replacement, the temporary file is removed automatically.

### Environment Variables Read Locally
SnipCLI reads only four environment variables in-process and never transmits their values:
- `SNIPCLI_STORAGE_PATH` — Custom snippet storage file path.
- `APPDATA` (Windows) / `HOME` (Linux & macOS) — Fallback base directory for the default storage path.
- `SNIPCLI_LOCK_TIMEOUT_MS` — Maximum wait time in milliseconds to acquire the advisory file lock.
- `NO_COLOR` — Disables ANSI color escape codes on terminal output when non-empty.

---

## 3. Network Transmission

**None.** SnipCLI performs zero network activity:

- No telemetry, usage analytics, or crash reporting.
- No automatic update checks or license phone-home calls.
- No cloud sync, external APIs, background services, or daemons.
- No networking libraries or socket APIs are linked into the `snip` binary.

---

## 4. Output and Export Behavior

All read and export commands — `snip list`, `snip get`, `snip search`, and `snip stats` — emit output **exclusively to standard output (`stdout`)**, while error messages are written to **standard error (`stderr`)**:

- **Markdown output (`--format markdown` or `--format md`):** Writes GitHub-Flavored Markdown tables, statistics, or fenced code blocks directly to `stdout`.
- **Raw code output (`snip get --code-only` or `-c`):** Writes the stored snippet `code` byte-for-byte directly to `stdout` without headers or metadata.

SnipCLI does not create export files on disk automatically, does not read or modify the system clipboard directly, and does not send output anywhere else. Exported data only reaches another file or program (such as a clipboard utility or compiler) when you explicitly redirect or pipe `stdout` in your shell (for example, `snip get --title "Dijkstra" --code-only > solution.cpp`).

---

## 5. Data Retention and Deletion

All snippet data remains on your local filesystem under your sole control until you delete it:

- **Delete individual snippets via CLI:** Run `snip delete --id <id>`, `snip delete --title "<title>"`, or `snip delete "<query>"`. Deletion immediately rewrites `snippets.json` via atomic file replacement without keeping hidden backups or soft-deleted copies.
- **Delete all stored data directly:** Remove the storage file and sibling `.lock` file (or delete the parent directory) at any time:
  - **Windows (default):** Delete `%APPDATA%\SnipCLI\snippets.json` and `%APPDATA%\SnipCLI\snippets.json.lock` (or remove the `%APPDATA%\SnipCLI` folder). Note that uninstalling the `snip` executable (for example, via `winget uninstall ChowdhuryRifat.SnipCLI`) removes the binary; deleting `%APPDATA%\SnipCLI` removes all locally stored snippets.
  - **Linux & macOS (default):** Delete `~/.snipcli/snippets.json` and `~/.snipcli/snippets.json.lock` (or remove `~/.snipcli`).
  - **Custom path (`SNIPCLI_STORAGE_PATH`):** Delete the file at `SNIPCLI_STORAGE_PATH` and `<SNIPCLI_STORAGE_PATH>.lock`.

---

## 6. Contact

For questions about this privacy policy or SnipCLI's data handling, open an issue at [github.com/chowdhuryrifat/SnipCLI/issues](https://github.com/chowdhuryrifat/SnipCLI/issues) or contact `67093774+chowdhuryrifat@users.noreply.github.com`.
