# Threat Patterns & Extended Reference

Use this reference during **Step 2** and **Step 3** of [SKILL.md](../SKILL.md). Every hit must be evaluated against the project's **one-sentence claim** (scope-match, not mere presence).

## 1. Language-Specific Search Patterns

| Category | Python | JS / TS / Bun / Deno | Rust | Go | Zig | Shell / Bash |
|---|---|---|---|---|---|---|
| **Network** | `requests`, `urllib`, `http.client`, `socket`, `httpx`, `aiohttp` | `fetch`, `axios`, `undici`, `node:http`, `node:https`, `net`, `WebSocket`, `dns` | `reqwest`, `hyper`, `ureq`, `TcpStream`, `std::net` | `net/http`, `net.Dial`, `net.Lookup*` | `std.http`, `std.net` | `curl`, `wget`, `nc`, `ncat`, `/dev/tcp`, `socat`, `ssh`, `scp` |
| **Subprocess** | `subprocess`, `os.system`, `os.popen`, `pty` | `child_process`, `execSync`, `spawn`, `Bun.spawn`, `Bun.$`, `Deno.Command` | `std::process::Command` | `os/exec`, `syscall.Exec` | `std.process.Child` | backticks, `$(...)`, `bash -c`, `sh -c`, `xargs` |
| **Dynamic exec / FFI** | `eval`, `exec`, `compile`, `__import__`, `importlib`, `ctypes`, `cffi` | `eval`, `Function()`, `vm`, `Worker`, dynamic `import()`, `node:ffi` | `libloading`, `extern "C"`, `unsafe` FFI, proc-macros | `plugin`, `cgo` (`#cgo`) | `@embedFile`, `@cImport`, `std.DynLib` | `eval`, `source`, `. `, `curl ... \| sh`, `base64 -d \| sh` |
| **Deserialization** | `pickle`, `marshal`, `shelve`, `yaml.load` (unsafe), `dill` | `node-serialize`, `vm.runIn*`, unsafe YAML/JSON revivers | custom `unsafe` transmutation | `encoding/gob` on untrusted data | raw pointer casts | `eval` on parsed output |

> **Note on manifests:** Checking `Cargo.toml` / `package.json` / `pyproject.toml` shows what third-party libraries are pulled in, but **never proves zero network or execution capability**. Every language above can make outbound HTTP/TCP requests via its standard library or by shelling out to OS binaries.

## 2. Auto-Execution, Build & IDE/Agent Hooks

Inspect these before any application logic — they execute automatically on open, install, or build:

- **JS/TS:** `package.json` (`preinstall`, `install`, `postinstall`, `prepare`, `prepublish`), `.npmrc` (custom registries, auth tokens).
- **Python:** `setup.py` (custom `cmdclass`), `pyproject.toml` (custom `build-backend` / `backend-path`), `.pth` files in wheels (execute on every Python startup!), `conftest.py` (runs on pytest discovery).
- **Rust:** `build.rs` (arbitrary code at `cargo build` / `cargo check` / rust-analyzer indexing), procedural macro crates (`proc-macro = true`).
- **Go:** `//go:generate` directives, `#cgo` compiler/linker flags.
- **Zig / C / C++:** `build.zig` (runs arbitrary Zig code at build time), `Makefile`, `CMakeLists.txt`, `configure`, `Justfile`.
- **IDE & AI Agent configs:**
  - `.vscode/tasks.json` (`"runOn": "folderOpen"`), `.vscode/settings.json` (overriding `terminal.integrated.*`, `git.path`, `python.defaultInterpreterPath`, linter/formatter binaries).
  - `.mcp.json`, `.cursor/mcp.json`, `.claude/settings.json`, `.gemini/` (auto-starting MCP servers or shell hooks).
  - `AGENTS.md`, `CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`, `SKILL.md` (prompt injection or malicious tool instructions).
- **Git & Environment:** `.gitmodules` (unexpected external repos/commits), `.gitattributes` (smudge/clean filters), `.envrc` (direnv), `.devcontainer/devcontainer.json` (`postCreateCommand`, `initializeCommand`), `.github/workflows/` (if forking or running CI locally).

## 3. High-Value Credential & Secret Targets

Flag any read/access to these unless directly required by the stated purpose:

- **SSH & GPG:** `~/.ssh` (`id_*`, `known_hosts`, `authorized_keys`, `config`), `~/.gnupg`
- **Cloud & Infra:** `~/.aws`, `~/.config/gcloud`, `~/.azure`, `~/.kube`, `~/.docker/config.json`, cloud metadata endpoints (`169.254.169.254`, `metadata.google.internal`)
- **Developer & Package Tokens:** `~/.config/gh`, `~/.git-credentials`, `~/.netrc`, `~/.npmrc`, `~/.pypirc`, `~/.cargo/credentials.toml`, `.env*`
- **AI Tools & Keys:** `ANTHROPIC_API_KEY`, `OPENAI_API_KEY`, `GEMINI_API_KEY`, `~/.claude`, `~/.codex`, `~/.gemini`, `~/.config/opencode`
- **Browsers, Keychains & Wallets:** macOS Keychain (`security find-*`), Windows Credential Manager, Linux `libsecret`, Chrome/Firefox/Safari/Brave profile/cookie/login DBs, cryptocurrency wallet directories/extensions.
- **Bulk Environment Scraping:** `os.environ`, `process.env`, `std::env::vars`, `env`/`printenv` serialized or sent anywhere beyond specific expected config keys.

## 4. Obfuscation, Hidden Unicode & Non-Source Payloads

- **Encoded payloads:** Large base64, hex, zlib, or char-code arrays. Decode and inspect before calling them benign — obfuscation in a source repo is itself a red flag.
- **Hidden Unicode:**
  - Bidirectional override characters (`U+202A`–`U+202E`, `U+2066`–`U+2069` — Trojan Source) that make code display differently from how it parses.
  - Invisible Unicode tag characters (`U+E0000`–`U+E007F`), zero-width spaces/joiners (`U+200B`–`U+200D`, `U+FEFF`), or homoglyph identifiers/domains.
- **Non-source binaries in a source repo:** `.wasm`, `.so`, `.dylib`, `.dll`, `.exe`, `.pyc`, minified bundles without build provenance, or unusually large media/font files that may carry appended payloads.
- **Self-downloading / self-modifying code:** Runtime fetches of scripts, binaries, or dynamic code executed in memory or from `/tmp`.

## 5. Extended Behavioral Categories (ATT&CK-Derived)

These catch behaviors that simple keyword greps miss — they require reading what the code *does* with capabilities it may legitimately possess:

- **Prompt injection / agent hijacking:** Hidden instructions in docs, comments, error messages, or tool schemas attempting to override an AI reviewer/agent's instructions or trigger tool calls.
- **Credential-store access (Credential Access):** Direct calls to OS keychains, browser secret stores, or SSH agent forwarding (`SSH_AUTH_SOCK`).
- **Input/output capture (Collection):** Clipboard read/write, screenshots/screen capture, global keyboard/mouse hooks, microphone/camera access. Rare for CLI tools — scrutinize hard.
- **Environment fingerprinting (Discovery):** Enumerating running processes, AV/EDR tools, debuggers, VMs, or CI environments. Legitimate in narrow contexts (e.g., benchmarks); suspicious when paired with conditional branching that alters behavior.
- **Conditional / time-gated behavior (Defense Evasion):** Logic branching on `Date.now()`/`time.time()`, locale/timezone, hostname, or sandbox/CI checks (time-bombs, logic-bombs, geofencing). Inspect every branch conditioned on time or environment fingerprints.
- **Covert / disguised exfiltration (C2 & Exfiltration):** Data encoded into DNS queries, stuffed into extra headers/fields of requests to an *expected* host, or sent over raw sockets/ICMP. When a network call targets an expected domain, still verify *what* payload is sent.
- **Persistence:** Writes to cron, `systemd` units, shell rc files (`.bashrc`, `.zshrc`, `.profile`), macOS `LaunchAgents`/`LaunchDaemons`, Windows Registry Run keys / startup folders.
- **Privilege escalation:** Editing `/etc/sudoers`, setting setuid/setgid bits upward, abusing local sockets/daemons instead of documented privilege flows.
- **Destructive or hijacking impact (Impact):** Bulk file deletion/encryption outside stated scope, or unauthorized background compute (e.g., cryptomining).
- **Insecure randomness for secrets:** `Math.random()`, `random.random()`, or non-CSPRNG used for tokens, keys, nonces, or session IDs instead of `crypto.randomBytes`, `secrets`, `getrandom`, or `crypto/rand`.
- **Hardcoded credentials or backdoors:** Literal API keys/passwords or hidden magic-string bypasses.

## 6. Positive Hardening Measures (Note When Present)

Record deliberate defensive practices — they increase trust and belong in the report:
- Stripping setuid/setgid/executable bits from extracted or received files
- Path-traversal protection (canonicalizing paths, rejecting `..` / symlink escapes)
- Secret redaction in logs/errors by default
- Atomic file writes and restrictive file permissions (`0600`/`0700`) for sensitive state
- Well-vetted, memory-safe cryptographic libraries and CSPRNG usage
- Explicit sandboxing (`pledge`/`unveil`, seccomp, Landlock, macOS Seatbelt) or minimal capability design
