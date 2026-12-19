# Project Formica

**An emergent ant-colony strategy game, built by one product manager directing AI coding agents.**

![Formica in motion](media/formica.gif)

*Foragers carrying sugar home along their trail, then a rival raid hitting the colony's entrance.*

---

## What it is

Formica is a real-time strategy sim where you are the colony's will. You steer one ant directly and set the colony's policy. Most of what happens on screen *emerges* from thousands of ants following simple rules: pheromone trails, hunger, alarm, rest.

- **Two worlds per colony:** the surface, where ants forage, hunt and fight, and the nest underground, where they dig chambers, raise brood and store food.
- **A rival colony** of the same species, run by an AI that can only use the player's own controls. It grows, contests the border and raids when it judges itself strong enough.
- **Designed from real ant biology:** trail recruitment, castes, raids that go for brood and food, a queen who retreats when her nest is overrun, the dead becoming protein.
- **Design pillars:** emergence over scripts; readable chaos (the player can always see *why*); two levels of agency (one ant and the whole colony); no dead time.

## What works today (December 2026)

- Foraging by pheromone trails, with day and night rhythms, rain, fog of war and scouting.
- A dug, living nest: chambers by purpose, brood stages, food stores, an infirmary, rest in halls by night.
- Combat: alarm pheromone, ants latching on face to face, wounds, soldiers and guards.
- The **Call**: the player's ant lays one lasting recruit trail. Ants follow it to its end and act on what they find there: food to carry, enemies to fight, a rival entrance to raid. Hold the call and the column gathers on you.
- Raids both ways: the rival scouts your nest, leads columns in, searches room by room, and falls back when it is losing.
- Runs at 60 fps with 2,000 ants, on desktop and on an Android phone (Galaxy S23).

## Screenshots

| | |
|---|---|
| ![Foraging](media/01-foraging.png) | ![A fight at the entrance](media/02-fight.png) |
| *Foragers carrying sugar home along their trail, between the rocks* | *Rival raiders (orange) fighting the colony's defenders at its entrance* |
| ![Alarm](media/03-alarm.png) | ![The nest](media/04-nest.png) |
| *The same fight in the alarm view: the red cloud is the alarm pheromone that calls defenders* | *The nest underground: chambers by purpose, brood, stores and traffic* |
| ![The raid's road](media/05-raid-map.png) | ![Raid report](media/06-raid-card.png) |
| *The pheromone view: the rival's raid column (orange) marching on the player's nest* | *When a raid lands, the game shows the signs that came before it, seen and unseen* |

## My role

I am a product manager, not a game programmer. On Formica I own everything a PM owns, and I direct AI agents to do the engineering:

- **Vision and design:** pillars, systems, the biology research, every call on what the player gets.
- **Roadmap and scoping:** milestones sized to one agent session, each with a measurable proof.
- **Playtesting:** I play every build that changes how the game feels. My notes become the next decisions.
- **Quality bar:** guardrails the agents must prove before a milestone closes, and the rule that nothing the player already has is taken away without my approval.

The code is written entirely by AI agents. My job is to decide what to build, write it down precisely enough that an agent can build it, and judge whether it worked.

## How I build it with AI

I run the planning myself, with two AI planning partners, Claude and Codex, so that every design call and every review gets two different points of view. Builder agents do the engineering.

```
 Me + planning partners             Builder agents (Claude Code)
 (Claude and Codex)
 ──────────────────────             ────────────────────────────
 design sessions, decisions,        one milestone prompt per session:
 milestone prompts, reviews,        code, tests, proof, report,
 playtests; I make every call       a commit per step
```

**The loop:**

1. **Playtest.** I play and write down what breaks or feels wrong.
2. **Decide.** Every design call becomes a numbered decision (`D-xxx`), with what was decided and why, logged together with the design document and the roadmap. There are about 500 so far.
3. **Prompt.** With my planning partners I turn decisions into a milestone prompt: goal, steps, the tests that must fail first, scope (what may and may not change), the proof, and which agent and model should run it.
4. **Build.** A fresh agent session runs the prompt, commits each step and writes a report: what it built, its numbers, any check it loosened and why, decisions it made alone, and anything that needs my OK.
5. **Review.** I review the report with my planning partners (test changes, new decisions, anything flagged for me); when they disagree, that is usually where the real decision is. Codex also runs independent code reviews.
6. **Prove and tag.** A cheaper model runs the long soak proofs; the milestone is tagged only if every guardrail passes.

**The rules that make delegation safe:**

- **Tests and a behaviour baseline replace code review.** The simulation is deterministic. Fixed scenarios are hashed, so any change in behaviour is visible and has to be named against a decision.
- **Guardrails, not vanity marks.** A proof gates on what matters in play: colonies survive, nothing jams, nothing gets stuck. A number that misses its mark becomes a fix only if it shows in play.
- **Nothing the player has is removed without me.** Agents may add and refine; they may not take away a control, a rule or a screen element on their own.
- **The right model for the job.** The strongest model for hard design and behaviour builds, a regular one for gameplay work, a light one for proofs and mechanical tasks, within a weekly usage budget.
- **State lives in files, not in chat.** A shared handoff, the decision log and the reports let any new session, planning or building, Claude or Codex, pick up where the last one stopped.

## Product decisions, from playtest to build

A few examples of how a playtest note became a decision and then shipped:

- **The Call kept breaking up.** In play, my raids dispersed before reaching the enemy. The cause: every follower re-laid the trail along its own path, so the trail forked. The decision was one lasting trail laid only by the caller. Two later playtests refined it: a cut call is continued from where it stopped, with the fresher scent winning, and a held call keeps the column gathered on you.
- **Ants resting in tunnels choked the nest.** Real ants rest in chambers, not passages. Rest moved to halls only, every colony digs halls, and each returning ant commits to one hall, so crowds stop swinging between near and far rooms.
- **A single ant made the enemy queen hide.** Standing in the rival's nest stopped her laying eggs: an exploit, not a raid. Now she hides only when five or more intruders are inside.
- **Readability.** Rival ants were hard to follow zoomed out, so they got rimmed markers, a minimum size and a brief fade when they leave sight. The dead are drawn by caste and kind.

## By the numbers (December 2026)

| | |
|---|---|
| Time in development | ~6 weeks (since November 2026) |
| Commits | 800+ |
| Milestones closed and tagged | 36 |
| Logged design decisions | ~500 |
| Agent build reports | ~50 |
| Automated test files | ~150 (≈680 fast tests, 70 long simulation tests) |
| Simulation and game code | ~36,000 lines of TypeScript, all agent-written |

## Tech

TypeScript and PixiJS in the browser. The simulation runs deterministically in a Web Worker, so every game can be replayed exactly. Electron is used for the desktop build. Proofs run long seeded soak games (300,000 ticks each) across many seeds, plus a benchmark and automated screenshot checks.

## What's next

A meta layer: a map of zones, each posing one problem to solve (a contested food source, disease, a rival to evict), with rewards and an upgrade tree. Then more species, environment and events, and polish toward a Steam release.

---

**Eduardo Follador** · Product Manager · [linkedin.com/in/eduardofollador](https://www.linkedin.com/in/eduardofollador)
