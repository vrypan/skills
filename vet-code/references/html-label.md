# Optional HTML Security Label

Use this add-on **only** when the user asks for an HTML security label, or when the host environment supports rendering HTML visuals/previews and a visual summary adds value. The Markdown report and table in [SKILL.md](../SKILL.md) remain the primary output and source of truth.

## Design Goals

Style the card after a privacy/security nutrition label (Apple App Privacy / Google Play Data Safety), anchored to the **README-vs-code** principle:

- **Self-contained & zero-JS:** Inline CSS only, no `<script>`, no external fonts, images, or network requests. Use native `<details>`/`<summary>` if expandable evidence is helpful.
- **XSS-safe:** Always HTML-escape all untrusted strings pulled from the reviewed target (repo name, README claim, file paths, symbols, snippets) before inserting them into the HTML.
- **Portable light/dark:** Semantic CSS variables with `prefers-color-scheme: dark` support and clean print borders.
- **Compact & scannable:** Max-width `680px`, clear visual hierarchy, high-contrast pills, and monospace chips for commits and `file:line` evidence.

## Grading & Row Rules

- **Core rows:** Include only categories relevant to the language/ecosystem (`Install / Auto-exec`, `Network`, `Filesystem`, `Subprocess`, `Dynamic exec`, `Credentials / Env`, `Persistence`, `Obfuscation`, `Dependencies`).
- **Extended rows (on hit only):** Add rows for extended categories (`Prompt injection`, `Credential-store access`, `I/O capture`, `Time / Logic gate`, `Covert exfiltration`, etc.) only when applicable or triggered.
- **Pill grades:**
  - **Green (`pill-ok`):** `Match` — matches claimed scope, or none found.
  - **Amber (`pill-warn`):** `Broader` — exceeds narrow claim, but disclosed/benign.
  - **Red (`pill-bad`):** `Finding` — undisclosed or contradicts the claim.
- **Hardening row:** Below a subtle divider (`Present` in green, `None noted` in neutral, or `Missing` in red only for security-sensitive projects).
- **Reliability note (optional):** Neutral callout distinct from the malice verdict (e.g., author's "experimental / may lose data" warning).
- **Verdict banner:** Colored to match the worst row present (`verdict-ok`, `verdict-warn`, or `verdict-bad`), with a one-line reason and recommended next step.

## Reference Template

Adapt this template directly (replace placeholders, drop unused rows/callouts, and escape all repo-sourced text):

```html
<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Security Label — {{NAME}}</title>
<style>
  :root {
    --bg-page: #f6f8fa;
    --bg-card: #ffffff;
    --bg-subtle: #f6f8fa;
    --text-primary: #1f2328;
    --text-muted: #59636e;
    --border-subtle: #d0d7de;
    --border-strong: #1f2328;

    --bg-ok: #dafbe1;
    --text-ok: #116329;
    --border-ok: #82e596;

    --bg-warn: #fff8c5;
    --text-warn: #9a6700;
    --border-warn: #eac54f;

    --bg-bad: #ffebe9;
    --text-bad: #cf222e;
    --border-bad: #ffaba8;

    --bg-info: #ddf4ff;
    --text-info: #0969da;
    --border-info: #80ccff;
  }

  @media (prefers-color-scheme: dark) {
    :root {
      --bg-page: #010409;
      --bg-card: #0d1117;
      --bg-subtle: #161b22;
      --text-primary: #e6edf3;
      --text-muted: #8b949e;
      --border-subtle: #30363d;
      --border-strong: #e6edf3;

      --bg-ok: #12261e;
      --text-ok: #3fb950;
      --border-ok: #238636;

      --bg-warn: #2b2109;
      --text-warn: #d29922;
      --border-warn: #9e6a03;

      --bg-bad: #331317;
      --text-bad: #f85149;
      --border-bad: #da3633;

      --bg-info: #0c2d6b;
      --text-info: #58a6ff;
      --border-info: #1f6feb;
    }
  }

  * { box-sizing: border-box; }
  body {
    margin: 0;
    padding: 20px;
    background: var(--bg-page);
    color: var(--text-primary);
    font: 14px/1.45 -apple-system, BlinkMacSystemFont, "Segoe UI", Helvetica, Arial, sans-serif;
  }
  .label {
    max-width: 680px;
    margin: 0 auto;
    background: var(--bg-card);
    border: 1px solid var(--border-subtle);
    border-radius: 12px;
    overflow: hidden;
  }
  .header {
    padding: 18px 20px 14px;
    border-bottom: 3px solid var(--border-strong);
  }
  .kicker {
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.08em;
    text-transform: uppercase;
    color: var(--text-muted);
    margin: 0 0 4px;
  }
  .title-row {
    display: flex;
    flex-wrap: wrap;
    align-items: baseline;
    justify-content: space-between;
    gap: 8px;
  }
  .title-row h1 {
    margin: 0;
    font-size: 20px;
    line-height: 1.2;
  }
  .meta {
    display: flex;
    flex-wrap: wrap;
    gap: 6px;
    font-size: 12px;
    color: var(--text-muted);
  }
  .chip {
    font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
    font-size: 11.5px;
    padding: 1px 6px;
    border-radius: 5px;
    background: var(--bg-subtle);
    border: 1px solid var(--border-subtle);
    color: var(--text-primary);
  }
  .claim {
    margin: 12px 0 0;
    padding: 10px 12px;
    background: var(--bg-subtle);
    border-left: 3px solid var(--border-strong);
    border-radius: 0 6px 6px 0;
    font-size: 13px;
  }
  .claim strong { font-size: 11px; text-transform: uppercase; letter-spacing: 0.05em; color: var(--text-muted); display: block; margin-bottom: 2px; }

  .rows { list-style: none; margin: 0; padding: 0; }
  .row {
    display: grid;
    grid-template-columns: minmax(135px, 165px) 92px 1fr;
    gap: 10px;
    align-items: start;
    padding: 10px 20px;
    border-bottom: 1px solid var(--border-subtle);
  }
  .row.divider-top { border-top: 2px solid var(--border-subtle); }
  .cat { font-weight: 600; }
  .note { color: var(--text-muted); font-size: 13px; }
  .note code { font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace; font-size: 12px; color: var(--text-primary); }

  .pill {
    display: inline-flex;
    align-items: center;
    justify-content: center;
    gap: 5px;
    font-size: 11.5px;
    font-weight: 700;
    padding: 2px 8px;
    border-radius: 999px;
    border: 1px solid transparent;
    white-space: nowrap;
  }
  .pill::before { content: ""; width: 6px; height: 6px; border-radius: 50%; background: currentColor; }
  .pill-ok   { background: var(--bg-ok);   color: var(--text-ok);   border-color: var(--border-ok); }
  .pill-warn { background: var(--bg-warn); color: var(--text-warn); border-color: var(--border-warn); }
  .pill-bad  { background: var(--bg-bad);  color: var(--text-bad);  border-color: var(--border-bad); }
  .pill-info { background: var(--bg-info); color: var(--text-info); border-color: var(--border-info); }

  details.evidence { margin-top: 4px; font-size: 12.5px; }
  details.evidence summary { cursor: pointer; color: var(--text-primary); font-weight: 500; }
  details.evidence p { margin: 4px 0 0; color: var(--text-muted); }

  .reliability {
    margin: 12px 20px;
    padding: 9px 12px;
    border-radius: 8px;
    background: var(--bg-info);
    border: 1px solid var(--border-info);
    color: var(--text-info);
    font-size: 12.5px;
  }

  .verdict {
    padding: 14px 20px;
    border-top: 1px solid var(--border-subtle);
  }
  .verdict-ok   { background: var(--bg-ok);   color: var(--text-ok); }
  .verdict-warn { background: var(--bg-warn); color: var(--text-warn); }
  .verdict-bad  { background: var(--bg-bad);  color: var(--text-bad); }
  .verdict-title { font-weight: 700; font-size: 15px; margin: 0 0 2px; }
  .verdict-sub { margin: 0; font-size: 13px; opacity: 0.92; }

  @media (max-width: 540px) {
    .row { grid-template-columns: 1fr auto; }
    .row .note { grid-column: 1 / -1; }
  }
  @media print {
    body { background: #fff; padding: 0; }
    .label { border-color: #000; }
  }
</style>
</head>
<body>
  <article class="label" aria-label="Code Security Review Label">
    <header class="header">
      <p class="kicker">Code Security Label</p>
      <div class="title-row">
        <h1>{{NAME}}</h1>
        <div class="meta">
          <span class="chip">{{COMMIT_OR_TAG}}</span>
          <span class="chip">{{ARTIFACT_TYPE}}</span>
          <span>{{DATE}}</span>
        </div>
      </div>
      <div class="claim">
        <strong>Stated Purpose</strong>
        {{ONE_SENTENCE_CLAIM}}
      </div>
    </header>

    <ul class="rows">
      <li class="row">
        <span class="cat">Install / Auto-exec</span>
        <span class="pill pill-ok">Match</span>
        <span class="note">No lifecycle scripts, build hooks, or IDE auto-exec configs found.</span>
      </li>
      <li class="row">
        <span class="cat">Network</span>
        <span class="pill pill-warn">Broader</span>
        <span class="note">
          Checks GitHub Releases for updates (disclosed in README).
          <details class="evidence">
            <summary>Evidence</summary>
            <p><code>src/update.ts:42</code> — GET to <code>api.github.com</code>; disableable via <code>--no-update-check</code>.</p>
          </details>
        </span>
      </li>
      <li class="row divider-top">
        <span class="cat">Hardening</span>
        <span class="pill pill-ok">Present</span>
        <span class="note">Atomic file writes; strips setuid/setgid bits; rejects path traversal.</span>
      </li>
    </ul>

    <!-- Include only if the author notes experimental/data-loss risks -->
    <div class="reliability">
      <strong>Reliability note (non-malice):</strong> {{RELIABILITY_NOTE}}
    </div>

    <footer class="verdict verdict-warn">
      <p class="verdict-title">Verdict: {{VERDICT}} — {{ONE_LINE_REASON}}</p>
      <p class="verdict-sub"><strong>Next step:</strong> {{RECOMMENDED_NEXT_STEP}}</p>
    </footer>
  </article>
</body>
</html>
```
