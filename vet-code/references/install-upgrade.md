# Installing & Upgrading `vet-code`

Follow this guide when asked to install, verify, or upgrade the `vet-code` skill.

## 1. Detect Existing or Older Installations

Check all skill directories used on the machine (global and, if applicable, project-local):
- Global: `~/.agents/skills/`, `~/.claude/skills/`, `~/.gemini/skills/`, `~/.cursor/skills/`
- Project-local: `.agents/skills/`, `.claude/skills/`

In each directory that exists, look for:
1. `vet-code/SKILL.md` (current name)
2. Any legacy name listed in `metadata.replaces` in [SKILL.md](../SKILL.md) (currently `code-security-review/SKILL.md`)

### Version Comparison
Read `metadata.version` from both the source `SKILL.md` and each installed `SKILL.md`:
- **No `metadata.version` field** → treat as legacy `1.x` (older than `2.0.0`).
- **Installed `<` source** → upgrade needed.
- **Installed `==` source** → compare files (`diff -rq`) to confirm no drift or missing reference files (`references/threat-patterns.md`, `references/html-label.md`, `references/install-upgrade.md`).
- **Installed `>` source** → stop and warn the user before downgrading.

## 2. Guardrails Before Writing

- **Preserve local customizations:** Before replacing an existing install, run `diff -ru <installed> <source>` (or inspect differences). If the installed copy appears hand-edited rather than a clean older release, show the user what would be overwritten and ask before proceeding.
- **Copy, don't symlink (global installs):** Copy the full `vet-code/` directory into each target skill root instead of symlinking to a dev repo. Sandboxed agents running in other workspaces can read `~/.agents/skills` / `~/.gemini/skills`, but may be blocked from following symlinks into arbitrary development directories.
- **Clean replace, not partial overwrite:** When upgrading, replace the entire `vet-code/` directory (e.g., remove old `vet-code/` then copy the new one) so deleted or renamed files from older versions do not linger.
- **Never silently delete legacy names:** If a legacy directory from `metadata.replaces` (e.g., `code-security-review/`) is found, install `vet-code/` first, verify it, and ask the user before removing the legacy copy (or remove it only if the user explicitly asked for a clean upgrade/migration).

## 3. Upgrade Procedure

1. **Inspect** all existing global/local skill roots for `vet-code` and any `metadata.replaces` names; report installed versions vs. source version (`metadata.version`).
2. **Diff** any existing `vet-code` install against the source to catch local edits.
3. **Install / replace** cleanly into each active skill root (copying `SKILL.md` and the entire `references/` directory):
   ```sh
   rm -rf <target_root>/vet-code
   cp -R <source>/vet-code <target_root>/vet-code
   ```
4. **Verify** every target contains:
   - `SKILL.md` with matching `metadata.version`
   - `references/threat-patterns.md`
   - `references/html-label.md`
   - `references/install-upgrade.md`
5. **Clean up legacy installs** (if present and approved by the user): remove `<target_root>/code-security-review` so agents don't load two overlapping versions of the same skill.

## 4. Maintainer Versioning Rule

When modifying `vet-code`, bump `metadata.version` in [SKILL.md](../SKILL.md) using semver:
- **Patch (`x.y.Z`)**: wording fixes, new grep patterns, minor template tweaks.
- **Minor (`x.Y.0`)**: new audit categories, new reference files, additive workflow steps.
- **Major (`X.0.0`)**: skill rename, breaking output-format changes, or major workflow restructuring.
