# customer-exec-summary skill

An agent skill that builds customer-facing executive slide decks and standalone or paired **Short** (human-first visual) and **Detailed** (structured reference) executive summary slides from source materials. It enforces topic-anchored action titles, answer-first framing, customer-safe evidence (with internal substantiation in a separate evidence log), no internal tooling or pricing mechanics on slides, and a clear customer next step. **Update** mode revises existing branded decks.

It complements [offer-writer](https://github.com/CSPDevLabs/offer-writer-skill): use `offer-writer` for RFP responses, statements of work, proposals, and offer emails; use `customer-exec-summary` for executive briefing decks and customer-facing pitch slides that must be safe to forward without a presenter.

**One directory, one skill.** `SKILL.md` is what an agent loads. This README is for people.

The writing rules are in [`SKILL.md`](SKILL.md). See [`LICENSE.txt`](LICENSE.txt) for the package notice.

## Install from GitHub

Node.js is required for `npx`.

```bash
npx skills add CSPDevLabs/customer-exec-summary-skill --skill customer-exec-summary
```

List the skill before installing:

```bash
npx skills add CSPDevLabs/customer-exec-summary-skill --list
```

Use the skill once, without installing it:

```bash
npx skills use CSPDevLabs/customer-exec-summary-skill --skill customer-exec-summary
```

### Cursor

Install into the current project. The skills CLI writes Cursor project skills to `.agents/skills/customer-exec-summary/`.

```bash
npx skills add CSPDevLabs/customer-exec-summary-skill --skill customer-exec-summary -a cursor -y
```

Install for every project on this machine. The CLI writes that copy to `~/.cursor/skills/customer-exec-summary/`.

```bash
npx skills add CSPDevLabs/customer-exec-summary-skill --skill customer-exec-summary -g -a cursor -y
```

A manual copy works too. Keep the directory name `customer-exec-summary`. Cursor reads these locations:

- Project: `.cursor/skills/customer-exec-summary/` or `.agents/skills/customer-exec-summary/`
- User: `~/.cursor/skills/customer-exec-summary/`

### Other agents

Pass `-a` with the agent name from the [skills CLI agent list](https://github.com/vercel-labs/skills), or omit `-a` and pick an agent in the prompt.

```bash
npx skills add CSPDevLabs/customer-exec-summary-skill --skill customer-exec-summary -a claude-code -y
```

A private repository uses the same command. Git, the GitHub CLI, or SSH must already be allowed to clone it.

## Use

Ask in normal language for a customer executive summary, customer deck, executive briefing, sales presentation, commercial proposal deck, or an update to an existing customer-facing `.pptx`. Specify **Reader Persona**, **Summary Depth** (`Short`, `Detailed`, or `Both`), and **Customer Next Step** when you know them.

Name the skill when you want it explicitly:

```text
Use the customer-exec-summary skill. Draft a Short executive summary slide for IP/MPLS design services; persona is Head of Network Architecture.
```

Default output is clean Markdown. When you ask for slides, the agent applies the deck to presentation files. It always delivers an internal evidence log as a separate Markdown file, never embedded in the customer deck. Missing facts are marked *to confirm* or *TBD*, not invented. Project conventions in `CLAUDE.md` or `AGENTS.md` take precedence.

For multi-slide decks, the skill defaults to **Two-Step** mode: confirm slide titles and storyline first, then draft bodies. For one or two slides on an existing topic, it defaults to **Single-Pass**.

## Layout

```text
SKILL.md     # agent instructions; higher rules win on a conflict
README.md    # install and use, for people
LICENSE.txt  # Apache License 2.0
```