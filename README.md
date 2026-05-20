# visual-md

A [Claude skill](https://docs.anthropic.com) that renders a Markdown file into a polished dark-mode HTML page for stakeholder / client consumption. Aggressively strips technical content (code blocks, file paths, directory trees, shell commands, schemas, env vars, backticked technical terms) and rewrites it into business-grade prose. Preserves goals, decisions, numbers, dates, costs, comparisons, and rationale.

Output is a self-contained `.visual.html` file saved next to the source MD — no external CSS, no JS, opens in any browser.

## Aesthetic

Linear / Vercel / Stripe-inspired dark UI: modern sans, rounded corners, generous spacing, accent color for emphasis. Hero block dominant, stat cards for punchy numbers, goal/non-goal panels, comparison tables, callouts.

## Install

```bash
git clone https://github.com/leosgf-cyber/visual-md-skill ~/.claude/skills/visual-md
```

For Claude Desktop or Claude Agent SDK apps, clone into whatever folder that environment loads skills from.

## Usage

Slash-command only — never auto-triggers:

```
/visual-md docs/specs/2026-05-20-feature-design.md
```

After it runs, open the `.visual.html` next to the source MD.

## When to use it

You have a Markdown spec / design doc / project brief written for engineers and you want a version that:

- A non-technical stakeholder can read without seeing any code
- A client can review without parsing directory layouts or schemas
- A creative team can use as a kickoff brief without the technical noise

The skill keeps the **why** (goals, scope, decisions, numbers, dates) and drops the **how** (paths, commands, schemas, env vars).

## What gets stripped

- Fenced and indented code blocks
- Directory trees drawn with `├─` `└─` characters
- Shell commands and example invocations
- API endpoints and HTTP method signatures
- File paths, function names, env var names, JSON keys inside backticks
- "How to install / Setup / Requirements / Dependencies" sections
- Implementation-detail subsections

## What gets translated

| Technical phrasing | Business rewrite |
|---|---|
| `python3 tools/scrape.py` | "the scraping pipeline" |
| `data/posts.csv` (17 columns) | "a structured dataset" |
| `apify/instagram-scraper` actor | "an external scraping service" |
| `POST /api/v1/feed/user/...` | "querying the platform's content feed" |

## What stays verbatim

- Goals, non-goals, scope decisions
- Costs in USD, time estimates, counts, dates
- Trade-off discussions
- Outcome metrics
- The narrative arc of the document

## Requirements

- Claude Code (or any environment that loads skills from `~/.claude/skills/`)
- Modern browser to view the output

No external dependencies. The skill is a single `SKILL.md` containing the CSS template and instructions inline.

## License

MIT — see [LICENSE](LICENSE).
