---
name: visual-md
description: SLASH-COMMAND-ONLY. Invoke ONLY when the user explicitly types the literal `/visual-md` slash command. Renders a Markdown file into a polished dark-mode HTML page (Linear/Vercel aesthetic) for stakeholder/client consumption. Aggressively strips technical content — code blocks, file paths, directory trees, shell commands, schemas, env vars, backticked technical terms — and rewrites them into business-grade prose. Preserves goals, decisions, numbers, dates, costs, comparisons, and rationale. Output is a self-contained `.visual.html` saved next to the source MD. Never auto-trigger on phrases like "make this pretty," "render this," or a bare .md filename.
---

# Visual MD

Render a Markdown file into an executive-grade HTML page. The goal is a doc a non-technical stakeholder can read without seeing any code, paths, or implementation jargon.

## When to invoke

**Slash-command only.** Run when the user literally types `/visual-md <path-to-file.md>`. That is the sole trigger.

Do NOT invoke on:
- Casual asks like "make this pretty" or "render this MD"
- A bare `.md` filename pasted with a question
- "Show me a visual version of X" without the explicit slash command
- Any prior history of having rendered visuals in this conversation

## Workflow

When invoked, follow these steps exactly:

1. **Read the source MD** at the path provided.
2. **Decide the document's spine** — title, subtitle, key sections, stand-out numbers/dates/costs, and the overall narrative arc.
3. **Filter aggressively** (see Filter Rules below). Anything technical gets either stripped or rewritten in business prose.
4. **Generate self-contained HTML** using the template + section patterns below.
5. **Save** as `<source-dir>/<source-name>.visual.html` (same dir as source, swap `.md` → `.visual.html`).
6. **Report** the output path to the user. Do NOT open or describe the file content — just point to it.

## Filter Rules (aggressive)

**Strip entirely:**
- Fenced code blocks (```...```)
- Indented code blocks (4+ spaces)
- Inline backticks containing: file paths, function names, env vars, CLI commands, JSON keys, schema fields
- Directory trees (drawn with `├─` `└─` `│` characters)
- Shell commands and example invocations
- API endpoints (URLs containing `/api/`, `/v1/`, etc.)
- "How to install", "Setup", "Requirements", "Dependencies" sections — unless the user/reader needs to act on them
- Implementation notes labeled "Technical", "Boundary-only", etc.

**Rewrite, don't strip** (translate technical → business):

| Technical phrasing | Business rewrite |
|---|---|
| `python3 tools/scrape_instagram.py` | "the scraping pipeline" |
| `data/posts.csv` (17 columns) | "a structured dataset" |
| `apify/instagram-scraper` actor | "an external scraping service" |
| `POST /api/v1/feed/user/...` | "querying the platform's content feed" |
| `WATCH_YTDLP_COOKIES_FROM_BROWSER=chrome` | "with authenticated browser sessions" |
| `flatten_post()` → `write_csv()` | "transform raw output into an analyzable format" |
| HTTP 200 / 429 / exit code | "succeeded" / "throttled" / "completed" |

**Keep verbatim (these are the WHY, not HOW):**
- Goals, non-goals, scope decisions
- Costs in USD ($0.40, $0.0023/result)
- Time estimates (3-5 min, ~10 min)
- Counts (175 posts, 90 videos, 47 carousels)
- Dates and date ranges
- Trade-off discussions
- Outcome metrics

## HTML Template

Use this CSS verbatim (do not abbreviate or modify). The template establishes the Linear/Vercel-inspired dark aesthetic the user prefers — modern sans, rounded corners, espaçado, accent color for emphasis.

```html
<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>{{TITLE}}</title>
<style>
  :root {
    --bg: #0a0a0a;
    --surface: #111111;
    --surface-2: #161616;
    --border: #1f1f1f;
    --border-2: #2a2a2a;
    --text: #f5f5f5;
    --text-dim: #a0a0a0;
    --text-mute: #6b6b6b;
    --accent: #d4a574;
    --accent-dim: #8a6f4f;
    --success: #4ade80;
    --warn: #fbbf24;
    --danger: #f87171;
    --radius: 12px;
    --radius-sm: 8px;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: -apple-system, 'SF Pro Text', 'Inter', system-ui, sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.65;
    font-size: 15px;
    -webkit-font-smoothing: antialiased;
  }
  .container { max-width: 820px; margin: 0 auto; padding: 80px 32px 120px; }
  .hero { border-bottom: 1px solid var(--border); padding-bottom: 48px; margin-bottom: 56px; }
  .crumb { font-size: 12px; text-transform: uppercase; letter-spacing: 0.12em; color: var(--accent); font-weight: 600; margin-bottom: 16px; }
  h1 { font-size: 42px; font-weight: 700; letter-spacing: -0.02em; line-height: 1.1; margin-bottom: 20px; }
  .subtitle { font-size: 18px; color: var(--text-dim); line-height: 1.5; max-width: 640px; }
  .meta-row { display: flex; gap: 12px; flex-wrap: wrap; margin-top: 32px; }
  .badge { display: inline-flex; align-items: center; gap: 8px; padding: 6px 12px; background: var(--surface); border: 1px solid var(--border-2); border-radius: 999px; font-size: 13px; color: var(--text-dim); }
  .badge.status { color: var(--warn); border-color: rgba(251, 191, 36, 0.3); background: rgba(251, 191, 36, 0.06); }
  .badge.success { color: var(--success); border-color: rgba(74, 222, 128, 0.3); background: rgba(74, 222, 128, 0.06); }
  .badge .dot { width: 6px; height: 6px; border-radius: 50%; background: currentColor; }
  section { margin-bottom: 56px; }
  h2 { font-size: 24px; font-weight: 600; letter-spacing: -0.01em; margin-bottom: 20px; color: var(--text); }
  h3 { font-size: 16px; font-weight: 600; margin-top: 28px; margin-bottom: 12px; color: var(--text); }
  p { margin-bottom: 14px; color: var(--text-dim); }
  p strong, li strong { color: var(--text); font-weight: 600; }
  ul, ol { padding-left: 0; margin-bottom: 16px; list-style: none; }
  ul li, ol li { position: relative; padding-left: 22px; margin-bottom: 10px; color: var(--text-dim); }
  ul li::before { content: ""; position: absolute; left: 4px; top: 11px; width: 5px; height: 5px; border-radius: 50%; background: var(--accent-dim); }
  ol { counter-reset: list-counter; }
  ol li { counter-increment: list-counter; }
  ol li::before { content: counter(list-counter); position: absolute; left: 0; top: 0; width: 18px; height: 18px; font-size: 11px; font-weight: 600; color: var(--accent); background: rgba(212, 165, 116, 0.1); border-radius: 50%; display: flex; align-items: center; justify-content: center; margin-top: 4px; }
  .stat-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 12px; margin-bottom: 24px; }
  .stat { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius-sm); padding: 18px; }
  .stat .label { font-size: 11px; text-transform: uppercase; letter-spacing: 0.08em; color: var(--text-mute); margin-bottom: 6px; }
  .stat .value { font-size: 20px; font-weight: 600; color: var(--text); }
  .stat .value.accent { color: var(--accent); }
  .table-wrap { border: 1px solid var(--border); border-radius: var(--radius); overflow: hidden; margin-bottom: 16px; }
  table { width: 100%; border-collapse: collapse; font-size: 13px; }
  thead { background: var(--surface); }
  th { text-align: left; padding: 12px 16px; font-weight: 600; color: var(--text); font-size: 12px; text-transform: uppercase; letter-spacing: 0.06em; border-bottom: 1px solid var(--border-2); }
  td { padding: 12px 16px; border-bottom: 1px solid var(--border); color: var(--text-dim); vertical-align: top; }
  tbody tr:last-child td { border-bottom: none; }
  tbody tr:hover { background: var(--surface); }
  .callout { background: var(--surface); border: 1px solid var(--border-2); border-left: 3px solid var(--accent); border-radius: var(--radius-sm); padding: 16px 20px; margin-bottom: 16px; }
  .callout.warn { border-left-color: var(--warn); background: rgba(251, 191, 36, 0.04); }
  .callout.success { border-left-color: var(--success); background: rgba(74, 222, 128, 0.04); }
  .callout .title { font-size: 12px; text-transform: uppercase; letter-spacing: 0.08em; font-weight: 600; color: var(--accent); margin-bottom: 6px; }
  .callout.warn .title { color: var(--warn); }
  .callout.success .title { color: var(--success); }
  .callout p { margin-bottom: 0; }
  .two-col { display: grid; grid-template-columns: 1fr 1fr; gap: 16px; margin-bottom: 16px; }
  @media (max-width: 640px) { .two-col { grid-template-columns: 1fr; } .container { padding: 48px 20px 80px; } h1 { font-size: 32px; } }
  .panel { background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); padding: 22px; }
  .panel h3 { margin-top: 0; display: flex; align-items: center; gap: 8px; }
  .panel.goal h3 { color: var(--success); }
  .panel.nongoal h3 { color: var(--danger); }
  .panel h3 .icon { width: 20px; height: 20px; border-radius: 50%; display: inline-flex; align-items: center; justify-content: center; font-size: 11px; font-weight: 700; }
  .panel.goal h3 .icon { background: rgba(74, 222, 128, 0.15); color: var(--success); }
  .panel.nongoal h3 .icon { background: rgba(248, 113, 113, 0.15); color: var(--danger); }
  .panel ul li::before { background: var(--text-mute); }
  .flow { display: flex; align-items: center; justify-content: center; gap: 16px; padding: 32px 20px; background: var(--surface); border: 1px solid var(--border); border-radius: var(--radius); margin-bottom: 20px; flex-wrap: wrap; }
  .flow-node { background: var(--surface-2); border: 1px solid var(--border-2); border-radius: var(--radius-sm); padding: 14px 18px; text-align: center; min-width: 140px; }
  .flow-node .icon { font-size: 20px; margin-bottom: 6px; display: block; }
  .flow-node .label { font-size: 13px; font-weight: 500; color: var(--text); }
  .flow-node .sub { font-size: 11px; color: var(--text-mute); margin-top: 3px; }
  .flow-arrow { color: var(--accent); font-size: 20px; }
  footer { margin-top: 80px; padding-top: 32px; border-top: 1px solid var(--border); text-align: center; color: var(--text-mute); font-size: 13px; }
  a { color: var(--accent); text-decoration: none; }
  a:hover { text-decoration: underline; }
</style>
</head>
<body>
<div class="container">
  {{BODY}}
</div>
</body>
</html>
```

## Section Patterns

Compose the body using these reusable patterns. Pick whichever fits each section of the source MD.

**Hero** — every doc opens with this:
```html
<header class="hero">
  <div class="crumb">{{KICKER e.g. "Spec · Phase 1"}}</div>
  <h1>{{TITLE — may use <br> for break}}</h1>
  <p class="subtitle">{{ONE-PARAGRAPH SUMMARY — the elevator pitch}}</p>
  <div class="meta-row">
    <span class="badge status"><span class="dot"></span>{{STATUS e.g. "Design approved"}}</span>
    <span class="badge">{{DATE}}</span>
    <span class="badge">{{PHASE or SCOPE}}</span>
  </div>
</header>
```

**Stats** — for any 2-4 punchy numbers worth highlighting:
```html
<section>
  <div class="stat-grid">
    <div class="stat"><div class="label">{{LABEL}}</div><div class="value accent">{{VALUE}}</div></div>
    <div class="stat"><div class="label">{{LABEL}}</div><div class="value">{{VALUE}}</div></div>
    ...
  </div>
</section>
```

**Goals vs Non-Goals** — when source has both, render as 2-col panels:
```html
<section>
  <h2>Escopo</h2>
  <div class="two-col">
    <div class="panel goal">
      <h3><span class="icon">✓</span> Goal</h3>
      <ul>{{GOAL BULLETS}}</ul>
    </div>
    <div class="panel nongoal">
      <h3><span class="icon">✕</span> Non-Goal</h3>
      <ul>{{NON-GOAL BULLETS}}</ul>
    </div>
  </div>
</section>
```

**Pipeline / Flow** — when source describes a 2-4 step process:
```html
<div class="flow">
  <div class="flow-node"><span class="icon">🔌</span><div class="label">{{STEP 1}}</div><div class="sub">{{HINT}}</div></div>
  <div class="flow-arrow">→</div>
  <div class="flow-node">...</div>
</div>
```
Use icons sparingly (1 per node max). Keep `.sub` business-friendly, never a file path.

**Comparison table** — for trade-off decisions or option grids:
```html
<div class="table-wrap">
  <table>
    <thead><tr><th>{{COL}}</th><th>{{COL}}</th>...</tr></thead>
    <tbody>
      <tr><td>{{...}}</td><td>{{...}}</td></tr>
    </tbody>
  </table>
</div>
```
Drop tables that are pure schema dumps. Keep tables that compare options/approaches/results.

**Callout** — for key warnings, costs, or constraints:
```html
<div class="callout">
  <div class="title">{{LABEL e.g. "Cost & runtime"}}</div>
  <p>{{ONE-SENTENCE PUNCHLINE}}</p>
</div>
```
Variants: `.callout.warn` for warnings, `.callout.success` for confirmations.

**Footer** — close with a single line referencing the source:
```html
<footer>
  {{SOURCE FILENAME WITHOUT PATH}}
</footer>
```

## Decision Rubric

For each block in the source MD:

1. **Is it a code block, tree, or command?** → strip entirely
2. **Is it a schema/field table?** → strip (or condense to a one-sentence summary if load-bearing)
3. **Is it a heading?** → keep, but normalize ("Implementation Notes" → drop; "Approach" → keep)
4. **Is it a bullet list of WHY/WHAT?** → keep as `<ul>`
5. **Is it a bullet list of HOW (paths, commands)?** → either strip or rewrite to prose
6. **Is it a numbered process?** → use Pipeline/Flow if 2-4 steps, else `<ol>`
7. **Is it a trade-off / comparison?** → comparison table
8. **Is it a punchy number?** → promote to a stat card if not already
9. **Is it a callout-worthy single fact?** → callout

If a section is **purely technical** (e.g., "Implementation Notes", "Error handling", "API call pattern"), drop it. Don't try to translate it — it adds noise.

## What to NOT do

- Don't invoke `frontend-design` or any other implementation skill for styling — the CSS template above is fixed.
- Don't auto-open the HTML file (preview panel will handle it if relevant).
- Don't translate every word into Portuguese; if the source mixes EN/PT, preserve the dominant language of the source.
- Don't add new content that isn't in the source. Visualization, not creative writing.
- Don't summarize so aggressively that the doc loses its decisions and rationale. The reader should still know WHAT was decided and WHY.
- Don't reuse this skill within the same response that another invocation just produced — it's user-on-demand, not chained.

## Output

```
<source-dir>/<source-name>.visual.html
```

If `<source-name>.visual.html` already exists, overwrite (the user is iterating).

After writing, report one line to the user:

> Rendered: `<absolute path>`

Nothing else — the user opens the file themselves.
