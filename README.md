# Creative Sparring

An adversarial ideation skill for Claude, Cursor, and Codex. It refuses to praise your idea, forces you to frame the problem first, generates 15–25 ideas across deliberately uncomfortable lenses, attacks the ones you pick, and ends with a one-page prototype brief designed to **falsify your riskiest assumption** — not demo your idea.

Works in any language. The skill responds in whatever language you use; frameworks, brief labels, and build prompts stay in English so they hand off cleanly to build tools.

## Install

This skill follows the open **Agent Skills** standard (a folder with a `SKILL.md`), so it works in Claude, Cursor, Codex, and 30+ other agents — same file, different directory.

**Claude.ai** — Settings → Capabilities → Skills → upload the `creative-sparring` folder (or just `SKILL.md`).

**Universal installer** (Claude Code, Cursor, Codex, Copilot, and more):

```bash
npx skills add https://github.com/mondaymetime/creative-sparring
```

**Manual install** — clone and copy into your agent's skills directory:

```bash
git clone https://github.com/mondaymetime/creative-sparring.git

# Claude Code
cp -r creative-sparring ~/.claude/skills/

# Cursor (also reads .claude/skills/ in a project)
cp -r creative-sparring ~/.cursor/skills/

# Codex CLI
cp -r creative-sparring ~/.codex/skills/
```

Then start a session and say something like:

> I have a half-formed idea for a tool that helps freelancers chase invoices. Spar with me.

The skill triggers on brainstorming intent in any language — "what could I build", "stress-test this idea", "幫我發想", "腦力激盪".

## Why this exists

LLMs are sycophantic ideation partners. Ask one to brainstorm and you get three things:

1. **Praise.** "Great idea!" — before any evaluation has happened.
2. **The plausible center.** Ideas that cluster around the obvious, because the model is optimizing for your approval.
3. **A demo, not a test.** If you get to a prototype, it's shaped to show the idea off — it can't fail, so it can't teach you anything.

Creative Sparring inverts the division of labor. The AI's comparative advantages are volume without ego, cross-domain transfer, and honest attack. Yours are problem selection, taste, and the commitment call. The skill enforces that split: it never ranks ideas for you, never picks the winner, and never softens an attack with a reassuring summary.

## The four phases

**Phase 0 — Frame (gated).** No ideas until the problem is stated as: *"[Who] struggles to [progress] when [context], currently coping via [today]."* Jobs-to-be-Done grade framing. If you can't answer *who* and *what progress*, the skill tells you plainly: you need discovery conversations, not ideation — and offers to help design those instead.

**Phase 1 — Diverge.** 15–25 one-line ideas across six forced lenses: straight solves, inversion, constraint variation, domain transfer, perspective multiplication, and a deliberately implausible tail (ideas the model predicts are wrong — marked as such, because that's where transformational fragments hide). You pick 1–3. The model doesn't rank.

**Phase 2 — Attack.** For each pick: a premortem (top 2 causes of death, with mechanisms), Cagan's four risks scored (value / usability / feasibility / viability), the strongest competitor steelmanned — including "do nothing" and "a spreadsheet already does this" — and the one uncomfortable question you've been avoiding. Then a hard stop: **kill, pivot, or proceed?**

**Phase 3 — Bridge.** The surviving idea becomes a prototype brief whose only job is to falsify the riskiest assumption. Every brief includes a falsifiable hypothesis, a numeric success signal testable in 15 minutes with ~5 users, and a **kill criterion** — the result that means stop. The minimum artifact defaults to the cheapest test (landing page, fake door, concierge); code is not automatically the answer. If code *is* the answer, the skill emits a build prompt.

## What a session feels like

Condensed excerpt (illustrative, not a transcript):

> **You:** I want to build a tool that helps freelancers chase overdue invoices. Spar with me.
>
> **Claude:** Before ideas — who, specifically? "Freelancers" is a demographic, not a moment. Which is closer:
> (a) a solo designer owed money by one big client they're scared to annoy,
> (b) a contractor juggling 10+ small invoices who loses track,
> (c) something else?
>
> **You:** (a). They don't chase because the relationship feels fragile.
>
> **Claude:** Frame: *A solo freelancer with one anchor client struggles to get paid on time when chasing feels like it risks the relationship, currently coping by waiting and quietly resenting it.* Confirm?
>
> **You:** Yes.
>
> *…Phase 1 produces 18 ideas across the six lenses; you pick one: an "automated bad cop" that sends firm reminders from a system identity, so the freelancer stays the good cop…*
>
> **Claude (Phase 2):** Premortem, cause of death #1: clients see through the theater — the "system" email obviously comes from a one-person shop, and the passive aggression damages the relationship *more* than a direct ask. Value risk: **High**. Strongest competitor isn't another tool — it's a well-worded email template, free, which solves 80% of this. The uncomfortable question: is the problem the invoice, or that this freelancer avoids hard conversations — and would they even *send* what your tool drafts? Kill, pivot, or proceed?

No praise, no ranking — and the prototype that follows tests whether freelancers actually hit send, not whether the UI looks good.

## The build-prompt insight

Through repeated real sessions, a counterintuitive failure mode emerged: **detailed build prompts produce worse prototype UI than short ones.** A full data model, an enumerated page map, and compliance rules crowd out the build model's design prior — you get generic CRUD-shaped screens, shallowly built everywhere.

The fix, baked into Phase 3:

- **Experience dense, structure sparse.** The prompt spends its detail budget on how the core flow feels — the shortest path from entry, through the core interaction, to a visible outcome — and explicitly starves everything else ("everything outside this flow may be fake"). Fake means non-functional, not unstyled: every screen the test touches must still look like a finished, populated product, or test users react to the jank instead of the idea.
- **A named interaction pattern**, decided during sparring with human judgment — "bottom-sheet triage, Things-style", "inline edit, Linear-style" — never left for the build model to improvise. If no one can name a fitting pattern, that's treated as a usability-risk signal and the session returns to the attack phase.
- **A tool fork.** Self-contained single prompts for Claude artifacts / v0 / Lovable / Bolt (those sessions have no other context — the prompt is the whole world). For Cursor, the skill emits a `DESIGN.md` the session re-reads, because inline instructions decay as a Cursor session grows.

## When NOT to use this

- **You can't say who the user is or what progress they're trying to make.** You need discovery (interviews, observation), not ideation. The skill will tell you this and stop.
- **You've already validated and want to build.** This skill ends at a validation prototype. Scope, constraints, and a step-by-step plan belong in a PRD — the brief even lists which PRD sections it deliberately does not cover.
- **You want encouragement.** It will not praise your idea. That's the point.

## Customization

The default design direction in Phase 3 (system fonts, one accent color, 4px grid, a list of "nevers") encodes one designer's taste. If you maintain your own design tokens or a taste contract, replace the block — the skill asks once if it doesn't know yours.

## License

MIT
