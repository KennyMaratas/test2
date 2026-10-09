# AI Leveling Accelerator — Program Summary

**Participant:** Kentward Maratas · **Track:** Developers · **Program:** 4 weeks, Sep 10 – Oct 23, 2026

A 4-week sprint to move from **Level 2** (AI as an occasional lookup tool) to
**sustained, validated Level 3** (AI as a daily engineering partner whose output
is always checked). Each week ends in a **Gate**, reviewed by a Track Coach,
and a missed gate is never carried into the next week.

Level 3, as Week 1 defined it:

| Trait | Meaning |
| --- | --- |
| Collaborative partner | Real conversations run 10+ turns, not one-shot lookups |
| Full context up front | Paste the real artifact (stack trace, file, diff), not a description |
| Systematic validation | A documented check, every time (the Week 2 checklist) |
| Embedded in daily work | Shown through the tracker, not timesheets |
| Tool breadth | 2–3 tools in active use |

**Tools I used:** GPT 5.6 Sol and GLM 3.0 (through OpenCode), and Claude Code (Claude Opus).

**One codebase ran through the whole program:** *Low Up!*, a freelancer
follow-up reminder MVP I specified in Week 1. Each week's activities were done
on it, so every finding builds on the previous one. That thread is the core of
my story for the Week 4 interview.

---

## Week 1 — Shared Foundation: Daily Use, Full Context, Tool Breadth

### What it's about
Build the daily AI habit and prove three things on real work:
1. **Multi-turn beats one-shot.** Run the same task as a 10+ turn conversation and as one prompt, then compare.
2. **Full context beats a summary.** Same question, with and without the real artifact.
3. **Cross-check across tools.** Run the same task through a second tool and compare.

Gate: 5 same-day log entries, the comparisons, ≥2 tools, a verbal walkthrough, and a video summary.

### What I did
- **Generated the MVP idea** with GPT (3 turns): Low Up!, a freelancer follow-up tracker with Free/Pro plans, mocked integrations, and Zod validation standards. → `Week_1/mvp-prompt-output.md`
- **Activity 1, 12-turn vs one-shot:** built Low Up! twice with GPT 5.6 Sol.
  - The **12-turn build** (`10-turn-app`) produced 55 well-separated files with Tailwind, Server Actions, validation on both sides, and a declinable mock card.
  - The **one-shot build** (`oneshot-app`) worked but **silently skipped Tailwind**, crammed the UI into one 267-line file, and invented a template limit nobody asked for.
- **Activity 2, context provision:** asked "What are the Monetizations?" in a fresh session vs in the session that built the app.
  - The no-context answer read the code and cited lines.
  - The with-context answer was faster but **claimed "recurring reminders" as a Pro feature that was never built**. It answered from the spec in memory, not from the code.
- **Activity 3, tool cross-check:** the same one-shot spec through GLM 3.0. GLM built 46 files across 9 routes and covered requirements GPT dropped. GPT was faster and cheaper per session ($0.38 vs $0.88), though GLM is cheaper per token.

### What I learned
- **Multi-turn gives control.** Each turn can be reviewed; a one-shot drops or changes requirements *without saying so*.
- **"With context" can mean "with stale context".** A session that remembers the spec can confidently describe what was *planned* instead of what was *built*. Answers should come from the code.
- **A second tool exposes what the first one quietly skipped.** I only noticed the missing Tailwind because GLM included it.

### How I can use it
- Use multi-turn, phased prompts for anything I'll keep and extend; one-shot only for throwaway prototypes.
- When asking AI about a codebase, point it at the code, not at the conversation that wrote it.
- For important builds or reviews, run a second tool and look at where they disagree.

---

## Week 2 — Shared Foundation: Validation and Failure-Hunting

### What it's about
Install the **AI-Output Validation Checklist** as a habit, and get used to AI being wrong:

> **Source → Scope → Spec → Cross-check → Run → Log**

1. **Activity 1:** run all 6 checks on a real AI-generated artifact.
2. **Activity 2:** document a real case where AI was wrong: the exact output, what was true, how I caught it.
3. **Activity 3:** a pre-acceptance check. Before running anything high-stakes, ask *"What exactly will this do, and to what?"*

Gate: ≥1 concrete AI-wrong case, and the checklist followed from memory.

### What I did
- **Activity 1, checklist on the snooze feature:** typecheck, lint and build all passed. Spec + Run found that "snooze to a later date" was compared against the **old due date, not today**, so an overdue follow-up (due Sep 14) could be "snoozed" to Sep 15 and **stay overdue**. Scope + Cross-check also found that the "server validation" didn't guard anything, because the real update ran in the browser. → `Week_2/week2_act1_validation_checklist.md`
- **Activity 2, AI-wrong case:** the Pro plan advertised **4 features; only 1 existed**. "Recurring reminders" and "Follow-up history" had no code at all, and "Unlimited templates" wasn't Pro-only, since Free had no template limit either. The build passed and the AI's own audit turn left it in place. → `Week_2/week2_act2_ai_error_case.md`
- **Activity 3, pre-acceptance check:** before removing the false features from the payment screens, I asked "to what?" and found the app had **no git undo** (58 uncommitted paths), and that the edit would quietly make my Week 1 write-ups out of date. I made a SHA-256-verified backup, applied the fix, and verified the diff, grep, typecheck, lint, build and the prerendered page. → `Week_2/week2_act3_pre_acceptance.md`

### What I learned
- **A green build isn't correct behavior.** Both real bugs passed typecheck, lint and build. Only checking against the spec and *running* the behavior found them.
- **AI writes confident claims about features it never built**, especially in copy and summaries. Every customer-facing claim needs to be traced to the code that delivers it.
- **"Can I undo this?" is part of "what will this do?"** The most valuable thing the pre-acceptance check found wasn't in the code; it was the missing rollback.

### How I can use it
- Run the six checks on AI output before accepting it, especially **Spec** (does it do what was asked?) and **Run** (does it actually work?).
- Before any destructive or customer-facing change, state what it touches and how to undo it. Back up first if there's no version control.
- Treat AI-written docs and summaries as claims to verify, not facts.

---

## Week 3 — Developer Core Skills: Debugging, Refactoring, Testing, Rapid Learning

### What it's about
Turn the shared habits into developer skill, with the validation checklist used on every session:
1. **Debugging with context:** full context, 10+ turns, compared with a one-shot attempt on the same bug.
2. **Refactor with rationale:** push back on AI's reasoning **at least twice per suggestion**; keep, change or reject; run what you keep.
3. **Test generation + rapid tech learning:** an executed edge-case suite, plus a new library feature learned and used the same day.

Gate: a 3-stage Track Coach review (AI completeness check → coach's manual pass → verdict) and a Loom walkthrough of the process.

### What I did
- **Activity 1, debugging:** a real Low Up! bug where **editing only a note silently reactivated a completed follow-up** (`completed: true` → `false`). Root cause: a Zod create-time `.default(false)` leaking into the `.partial()` update schema. The **one-shot found the right fix**; the **10-turn session turned it into evidence**. It confirmed the bug against the installed Zod, found that even an empty patch triggered it, traced the downstream effects on the plan limit and reminders, rejected two tempting workarounds, and produced a regression matrix. → `Week_3/week3_act1_multi-turn-writeup.md`
- **Activity 2, refactor:** asked for two refactors of the template form. After two rounds of pushback on each, I **rejected one** (a schema/type consolidation that added coupling) and **narrowed the other** to a small explicit field-mapping function. A fresh review session cross-checked the plan. Lint, build and typecheck passed. → `Week_3/week3_act2_refactor-writeup.md`
- **Activity 3, tests + learning:** a Vitest suite for the reminder service, 14/14 passing with 100% line and 96.29% branch coverage. Running and reviewing it found **a cross-user reminder leak** (another user's private notes could land in someone's email), **wrong singular grammar the test was protecting**, and **a weak sorting assertion**. Separately, I learned **Vitest fake timers** the same day to make date-dependent behavior deterministic. → `Week_3/week3_act3_writeup.md`, `Week_3/week3_act3_tech-learning-demo.md`

### What I learned
- **One-shot is good for triage; multi-turn is for confidence.** The one-shot was right this time, but only the multi-turn work proved it and showed the blast radius.
- **AI refactors over-engineer by default.** Pushback made the final change smaller and easier to justify. The value was in what got *rejected*.
- **Generated tests can lock in bugs.** A test that asserts the current output can protect wrong behavior (the grammar case). Tests have to be reviewed for what they assume, not just run.
- **Time is a dependency.** Anything that reads "now" needs a controllable clock to be testable.

### How I can use it
- Debugging: paste the ticket, the trace and the related files; one-shot for a quick hypothesis, multi-turn before changing anything shared.
- Refactors: ask for a small number of options, challenge each one twice, and run what I keep.
- Tests: review generated assertions as critically as generated code, include ownership and boundary cases, and fake the clock for date logic.

---

## Week 4 — Shared Reassessment: Reusable Asset, Dry Run, Strict-Mode Leveling

### What it's about
Prove Level 3 is a habit, not a one-off:
1. **Activity 1, reusable asset:** turn something I've rebuilt from scratch more than once into a template others can use, tested on a **second, different real task**.
2. **Activity 2, dry run:** a mock Level 3 interview with my facilitator, using the real Interview Guide (book Oct 5–16).
3. **Activity 3, formal reassessment:** the real Strict-mode interview (Oct 12–23).

Program Gate: re-assessed at **Level 3 with Medium+ confidence**, with **both** Workflow Integration and Validation ≥3, and the checklist visible in my tracker across Weeks 2–4.

**Strict-mode hard rules:**
1. No named example → capped at Level 2.
2. Final level is the **minimum** of Workflow Integration and Validation.
3. Contradictions → Low confidence and −1 level.
4. Tools must be described in use, not just named.
5. Red-flag phrases like "AI has never been wrong" → confidence floored at Low.

### What I did (Activity 1 — done; Activities 2–3 — pending)
- **Built the ASP.NET Web API Scaffold Kit:**
  - `AGENTS.md`: the conventions an AI agent must follow.
  - A slot-based scaffold prompt.
  - A **9-point acceptance check**, with a script that runs it.
- **Task 1, Low Up! follow-ups API:** moved the Free-plan limit, the snooze rule from Week 2 and ownership checks to the server. 13 tests, including a regression test for the Week 2 snooze bug. The acceptance check then found a problem **in the kit itself**: check 7 ("bad config fails at startup") had **passed for the wrong reason**, because the app wasn't loading its config at all. I fixed the script so that check only counts after a clean start.
- **Task 2, Low Up! daily reminder digest:** a background job at a set local time in a configured time zone, with email behind an interface and at most one digest per user per day. I froze the kit first and used it **unedited**. The tests caught a configuration crash a clean build didn't show. Result: 14/14 tests, 9/9 checks, live smoke test. Afterwards I added 28 lines to `AGENTS.md` for the five things the kit hadn't covered.
- → `Week_4/Activity_1/week4_act1_reusable_asset.md`

### What I learned
- **A checklist can pass for the wrong reason.** A check is only as good as what it actually proves. Check 7 needed a "does it start with good config?" condition before its result meant anything.
- **Testing on a genuinely different task is what makes an asset reusable.** Task 2 (scheduled, time-zone-aware, outbound email) found five gaps Task 1 (request-driven) never would have.
- **Writing decisions down once beats re-typing them in every prompt.** It's also what makes the AI's output checkable.

### How I can use it
- Start every new ASP.NET API from the kit, and don't accept the scaffold until `acceptance-check.sh` prints *ALL 9 CHECKS PASSED*.
- Apply the same pattern to other stacks: conventions file + slot prompt + automated "done when" check.

---

## Across the Four Weeks

### The arc
| Week | Habit added | The finding that proved it mattered |
| --- | --- | --- |
| 1 | Multi-turn, full context, a second tool | The one-shot silently skipped Tailwind; the with-context session described an unbuilt feature |
| 2 | Validate before trusting | Snooze compared against the wrong "today"; 3 of 4 Pro features didn't exist |
| 3 | Push back, run, review the tests | A cross-user reminder leak; a test protecting wrong grammar |
| 4 | Make it repeatable | An acceptance check passing for the wrong reason; a config crash caught by tests |

### The biggest lessons
1. **Looking correct is not being correct.** Every significant bug in this program passed the build. What caught them was checking against the spec, running the behavior, or a second opinion.
2. **AI is most dangerous when it's confident about something it didn't do:** an unbuilt feature, a check that passed for the wrong reason, a test asserting the bug.
3. **Context is the input that matters most.** The real artifact, the real code, the real constraints. Stale or summarized context produces confident wrong answers.
4. **Pushback and "to what?" are cheap.** Two rounds of challenge and one blast-radius question prevented over-engineering and an unrecoverable edit.
5. **Habits only count when they're repeatable.** That's why Week 4 turns the checklist into an automated acceptance check.

### How I'll use this day to day
- **Before prompting:** paste the real artifact and state the constraints, or give the agent a conventions file such as `AGENTS.md`.
- **While working:** go multi-turn on anything I'll keep, and push back on the reasoning, not just the output.
- **Before accepting:** Source, Scope, Spec, Cross-check, Run, Log. Trace every claim to code.
- **Before anything destructive:** say what it touches and how to undo it.
- **When something repeats:** turn it into a reusable asset with a "done when" check.

---

## Named Examples for the Strict-Mode Interview

Hard Rule 1 caps any claim without a specific example at Level 2, and Rule 2
takes the **lower** of these two scores. Here's evidence for each.

**Workflow Integration** (AI in real, daily, multi-turn work, with tools in use):
- **Week 1:** a 12-turn phased build of Low Up! in OpenCode (GPT 5.6 Sol) vs a one-shot build. The one-shot silently skipped Tailwind.
- **Week 1:** the same spec through GLM 3.0 as a cross-check. GLM covered requirements GPT dropped.
- **Week 3:** a 10-turn full-context debugging session on the `completed: true → false` bug (Zod `.default()` leaking into `.partial()`).
- **Week 3:** learned Vitest fake timers the same day and used them in the suite.
- **Week 4:** the ASP.NET Scaffold Kit, built and used with Claude Code on two Low Up! services.

**Validation** (systematic checking, with AI-wrong cases caught):
- **Week 2:** the snooze bug. An overdue item could be "snoozed" into the past; caught by Spec + Run, despite a green build.
- **Week 2:** the Pro plan advertised 4 features and 1 existed; caught by tracing each claim to code.
- **Week 2:** the pre-acceptance check found there was no git undo; SHA-256-verified backup before the edit.
- **Week 3:** test review found a cross-user reminder leak and a test protecting wrong grammar.
- **Week 4:** acceptance check 7 passing for the wrong reason; fixed so it proves what it claims.

**Avoid (Rule 5):** never say "AI has never been wrong". This program is a list of times it was.

---

## Where Everything Lives

| Week | Folder | Key files |
| --- | --- | --- |
| 1 | `Week_1/` | `week1_daily_log.md`, `act_1_10turn.md`, `act_1_oneshot.md`, `week1_act2_comparison.md`, `week1_act3_findings.md`; apps: `10-turn-app/`, `oneshot-app/`, `one-shot-glm/` |
| 2 | `Week_2/` | `week2_daily_log.md`, `week2_act1_validation_checklist.md`, `week2_act2_ai_error_case.md`, `week2_act3_pre_acceptance.md`, `wk2-output-template.xlsx`, `act3_backup/` |
| 3 | `Week_3/` | `week_3_daily_log.md`, `week3_act1_multi-turn-writeup.md`, `week3_act2_refactor-writeup.md`, `week3_act3_writeup.md`, `week3_act3_tech-learning-demo.md`, `LEARNINGS.md`; apps: `activity1-app/` to `activity3-app/` |
| 4 | `Week_4/` | `week4_daily_log.md`, `wk4-output-template.xlsx`, `Activity_1/week4_act1_reusable_asset.md`, `Activity_1/aspnet-api-scaffold-kit/` |

### Still to do
- **Week 4, Activity 2:** book and run the dry-run interview (booking window closes **Oct 16**).
- **Week 4, Activity 3:** sit the Strict-mode reassessment (Oct 12–23).
- **Week 4, Activity 1:** add the ASP.NET APIs I've set up at work to the "rebuilt more than once" field (marked ✏️).
- **All weeks:** upload outputs to the Google Drive folder, skipping `bin/`, `obj/` and `node_modules/`.
