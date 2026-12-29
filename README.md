# Company Template (AIOS)

A scaffold for mounting a company's venture context — and optional company-specific infrastructure — into an [AIOS](https://github.com/The-AIOS/aios) vault.

## Use

This repo is **a template, not a runtime**. To use it:

1. **From an AIOS operator's perspective:** in your `~/aios` Claude session, run:

   ```
   /aios:company --create
   ```

   The `/aios:company` command clones this template, walks you through filling in the 13 context files (interview-driven), pushes to your new company repo (typically `{your-org}/{your-company}-context`), and registers it in your `USER.md`.

2. **Mounting a company that already exists** (you got an invite from a teammate):

   ```
   /aios:company --mount {url}
   ```

## What's inside

### `context/` — the 13 context files

The structure a company's knowledge ships in. Layered by purpose:

**Layer 1 — Identity:**
- `about_venture.md` — mission, history, what the company does
- `positioning.md` — category, narrative, worthy rivals
- `personas.md` — who it serves
- `primitives.md` — core technical/conceptual IP
- `origin-story.md` — why the company exists, and what it learned the hard way

**Layer 2 — Operations:**
- `gtm.md` — go-to-market motion
- `offerings.md` — products / services catalog
- `pricing.md` — pricing model + tiers
- `culture.md` — values, decision frameworks, rituals
- `market.md` — competitive landscape, macro forces, where things are going

**Layer 3 — Brand + Voice:**
- `voice.md` — **required.** How the company speaks. Every session writing in its name reads it
- `design.md` — visual design system (Google's design.md format). The deck and content agents read its tokens
- `brand.md` — URL pointers to logos / fonts / palette / asset library

When an operator runs `/aios:company --sync {your-company}`, these files land at `vault/00 - notes/context/ventures/{your-company}/` in their vault.

### `CLAUDE.md` — Claude operating manual (root-level)

How Claude should act when working in this company's context: voice, tradeoff rules, escalation triggers, communication boundaries. It lands beside the context files, at `vault/00 - notes/context/ventures/{your-company}/CLAUDE.md`. Composes with each operator's personal `INTENT.md` (operator-side autonomy levels + company-side operating principles).

### Optional infra folders (top-level)

Beyond context, a company can distribute **its own infra** to operators who mount it. When `/aios:company --sync` runs, these land at namespaced paths in the operator's vault:

| Folder | Lands at (operator's vault) | Use case |
|---|---|---|
| `agents/` | `agents/{your-company}/` | Company-specific agents (e.g. `acme-board-prep`, `acme-onboarding`) |
| `plugins/<plugin>/` | `plugins/{your-company}/<plugin>/` | Company-distributed Claude Code plugins — self-contained bundles of slash commands + plugin-scoped agents/skills/hooks/MCPs |
| `hooks/` | `hooks/{your-company}/` | Company-specific event hooks. **Copied, not switched on:** each person decides (see [`hooks/README.md`](./hooks/README.md)) |
| `mcps/` | `mcps/{your-company}/` | Company-specific MCP servers (e.g. your CRM or billing). **Copied, not connected:** each person signs in with their own account (see [`mcps/README.md`](./mcps/README.md)) |
| `skills/` | `skills/{your-company}/` | Company-specific Agent Skills |
| `templates/` | `templates/{your-company}/` | Company-specific templates (proposal, contract, deck shapes) |

Each folder starts as a scaffold with a placeholder README. Add company-specific content when you have it; leave empty if you don't (operators just won't get anything in those namespaces).

### Optional addons in `context/`

Scaffolded as commented-out, uncomment to activate:

- `coding-practices.md` — engineering standards, code review philosophy, commit conventions
- `tools-we-use.md` — internal stack reference
- `repos.md` — pointer list of company repos with 1-line descriptions

## Naming convention

Name the repo `{your-org}/{your-company}-context`, for example `acme/acme-context`. `/aios:company --create` uses this by default, and `--mount` reads the company's short name from it. A repo with another name works too: the short name is then read from `agents/onboarding-{your-company}.md`.

## License

**Two things, two answers** — and which repo you're looking at decides where the GPL text lives:

- **The template scaffolding** (layout, CI, READMEs, the onboarding-agent and context templates as shipped) — **GPL-2.0-or-later**.
- **Your company's context** (filled-in `context/`, your agents, brand, pricing, positioning, personas) — **yours**, licensed however you choose or not at all. Not GPL. Not ours to license.

**In this repo (the template):** the GPL text is the root `LICENSE`, because this repo genuinely *is* GPL-2.0-or-later framework infra. The `.aios-template-repo` marker file is what says so.

**In a repo scaffolded by `/aios:company --create`:** that marker is removed and the GPL text moves to **`LICENSE-TEMPLATE`**. A root `LICENSE` is read as "this whole repository is under these terms" — true for the template, wrong for a repo whose substance is your private business context. Moving it rather than deleting it keeps the scaffolding you received licensed and attributed, while freeing the root `LICENSE` slot for your company's own choice.

CI enforces whichever of the two applies, so a scaffolded repo can be both correct and green — it previously could not be. Full reasoning: [`NOTICE`](./NOTICE) and the framework's `LICENSE-AUDIT.md` § 4.

> This describes how the template is shipped; it isn't legal advice. If the boundary matters commercially, have counsel look at it.

## See also

- [The-AIOS/aios](https://github.com/The-AIOS/aios) — the AIOS framework this template plugs into
- `plugins/aios/commands/company.md` (in The-AIOS/aios) — the canonical `/aios:company` command reference
