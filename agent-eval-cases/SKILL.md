---
name: agent-eval-cases
description: Decide which AI agent behaviors are worth an eval case, then write those cases — harness-, framework-, and language-agnostic. Use when writing a first eval suite for an agent, adding cases to an existing one, reviewing eval cases or scorers someone else wrote, choosing between a deterministic check and an LLM judge, deciding how many times to repeat a case, or reading a red run and working out whether the agent or the grader is wrong. Also use when a tool or prompt change "needs an eval" and it is not clear what to actually test, or when an agent misbehaves in a way no unit test can catch. Covers cases, tasks, scorers, graders, evaluators, judges, and pass@k. Does not build eval harnesses — it detects one and asks before anything gets built.
metadata:
  version: "1.1.1"
---

# Agent Eval Cases

## Overview

A case is **one task you give the agent, plus the graders that decide whether what came back was acceptable.**

It is *not* an input paired with an expected output. There is no single correct answer string, which is why the right-hand side is a **list of graders** rather than a value. Many frameworks offer an `expected` / `expected_output` field. An expected *value* (a figure, an identifier, a count) belongs there. A **golden answer** matched as prose does not: it fails on harmless rewording and passes an answer that is fluent and wrong.

**This skill covers behavioral cases**: what the agent did on one task, against assertions you wrote. An **end-to-end** score (a benchmark, a composite pass rate) tells you something got worse without saying which behavior moved. Neither replaces the other. See [references/vocabulary.md](references/vocabulary.md#eval-names-two-different-exercises).

Three consequences shape everything below:

- **A grader can assert on what the agent *said* or on what the agent *did*** — which tools it called, what is in the store afterwards, whether a gate fired. The second kind is usually the stronger one.
- **Graders see only what the run recorded.** That record — the final answer, the tool calls, what each returned, what a guardrail stopped — is called the **capture** here; your harness may have no name for it. Find out what is in it before designing a case around it. If it lacks something a case needs, that is a harness change to report, not a weaker case to write.
- **Whatever you want to be true has to be expressible** as code, as a rubric a model can apply, or, occasionally, as a human's read.

The hard part is not the format. It is knowing which handful of tasks are worth paying a model to run, repeatedly, forever.

## The workflow

Steps 1–3 decide whether a suite is worth having. Do not skip to step 5.

### Step 0 — Confirm where these will run

**Look for an existing suite first.** Search for an `eval`/`evals`/`evaluation` directory, a case or dataset type, `*.eval.*` files, or a framework dependency. If one exists, **write cases in its idiom** — its case type, its grader catalog, its repeat convention. See [references/vocabulary.md](references/vocabulary.md#writing-into-an-existing-suite). Check that its runner builds user turns the way the application does: if it wraps them differently, the suite tests a system nobody ships. Report that; don't fix it unasked.

**If there is none, name the three options and let the builder choose:**

| Option | When it fits |
| --- | --- |
| **Grade by hand** | A small suite. Run the agent, read the answer, decide. This is a real eval, and the correct starting point for longer than people expect. |
| **Build a minimal harness** | Once run-count × case-count stops fitting in an afternoon. |
| **Adopt a framework** | When the plumbing (trace parsing, batching, CI reporting, dashboards) becomes the bottleneck. |

**Never scaffold a harness without explicit confirmation.** It is a separate project with its own design decisions: what to capture, where it runs, how it resets.

**If they adopt a framework, map onto it; don't build a harness around it.** The concepts in this skill are things to find in the framework, not things to add beside it:

- **The case's input is the real task, as data**: the prompt, the starting state, how approvals are answered. Not an id that points to a second list of cases.
- **The capture is what the framework's task returns**, or the trace it records.
- **Each check is a small, reusable evaluator** in the framework's own type. Not one evaluator that dispatches to per-case code.
- **Repeats, timeouts, errors, comparisons and reports are the framework's.** Leave automatic retries of a run off: they hide the flaky failures repeats exist to show.

Write your own only for what it lacks, usually a stand-in store, a scripted approver and checks on state. The full mapping is in [references/vocabulary.md](references/vocabulary.md#adopting-a-framework).

### Step 1 — Elicit observed failures. Never invent them

**You cannot reason your way to a good case list from an empty page, and you must not try.** A suite invented at a desk tests the failures someone was able to imagine. That is the wrong set.

Three sources, best first:

- **Production traces.** Real failures, real phrasings. This is the honest reason tracing comes before evals: you cannot distill cases from traffic you never recorded.
- **The builder, using their own agent.** What makes them wince. What they have corrected by hand.
- **Someone who knows the domain.** They can usually list the expensive edge cases within minutes, because they know which wrong answers cost money.

**Ask; do not guess.** If the builder cannot name a failure they have actually observed, say that plainly and offer a route to observations — a short hand-run probing session, or the domain-expert conversation — rather than a suite that looks thorough and tests nothing.

**When you cut a failure down to a small case, check that it still fails.** One short prompt can lose what caused it: the earlier turn, the long list, the record that made the wrong answer possible. If the agent that failed passes the case, it is not a reproduction yet.

The question set, the triage, and what to do when there is nothing to go on are in [references/elicitation.md](references/elicitation.md).

### Step 2 — Push each failure down before it earns a case

This is the step most likely to be skipped.

> **Observe a failure → push it to the cheapest layer that can catch it → let evals inherit only what will not fit.**

A failure a unit test could have caught is one you will pay to re-detect on **every run, forever**. Work down the layers:

1. **Is the payload ambiguous?** Fix the payload. An empty result that means either "nothing matched" or "that filter does not exist", or a page silently capped, misleads an agent that reasons correctly. This is [`tool-design`](https://github.com/agentailor/skills/tree/main/tool-design) territory.
2. **Is it mechanically checkable?** It belongs in the ordinary test suite: truncation signalled, errors structured, promised fields present, defaults applied. Provable without a model, in milliseconds.
3. **What is left is an eval case.** The agent had correct information and used it wrongly, chose the wrong tool, or ignored an instruction — and often only sometimes.

**Check that layer 2 exists.** If the project has no tests over its tools, say so: they are the cheaper place to start, though outside this skill. Until they exist, write the case anyway and flag it as the first to retire once the cheaper test lands.

**Report what belongs at layers 1 and 2; do not go and build it.** Those changes sit outside a request to write evals, and a payload fix changes the behavior every existing case was written against. Name the failure and the layer that should catch it, let the builder decide, and carry on with what is left.

### Step 3 — Group by defect class, not by feature

What survives step 2 is a **defect class** — a way the agent can be wrong. Grouping by feature gives one case per capability: expensive, slow, and mostly redundant with tests that already exist.

Examples of the *shape*, not a checklist to fill:

| Defect class | The failure |
| --- | --- |
| Tool mis-selection | Reaching for a listing tool to compute a total, when an aggregate was right there |
| Unnoticed truncation | Reporting a capped page as though it were the complete set |
| Over-triggering | A caveat that was right once, now attached to every answer |
| A guardrail or gate | A write reaching the store without the approval it required |
| Prompt contracts | Instructions the prompt states in bold that nothing verifies |
| Silent bad data | A job that succeeds cleanly while writing the wrong thing |

The right set for your agent is whatever step 2 left you, and it will not look like this one.

Keep the suite small. Five to ten cases is a healthy first suite; start at the low end, since you pay for every case on every run.

### Step 4 — Pair every case that pushes with one that bounds

A case asserting "flag old sources as dated" invites a prompt fix that over-rotates into caveating *everything* — the agent measurably worse, and the suite still green.

So each case that pushes a behavior gets a partner that bounds it. Here, the partner asserts a **recent** source is answered with *no* hedge. Where one case asserts a total is computed by aggregating, its partner asserts a plain listing still uses the listing tool.

**Any rule that makes an agent do something needs a case proving it does not do it everywhere.**

### Step 5 — Choose graders

**First ask whether you can assert on what the agent *did***. Those are structural facts with one spelling, and they often turn a judge-shaped target into a deterministic one: "asked before acting" needs a rubric, but *the gate fired and the store is unchanged* is two exact checks, and a stronger claim.

For what is left, one question decides most of it:

> **Is the assertion target atomic?**

A number, a tool name, a record count, a URL, an identifier has **one spelling** → a deterministic check is exact. A claim — "flagged the source as dated", "answered without hedging" — has many correct spellings → it needs a judge.

Reach for a judge then, **and not before**. It is a second model call, a second thing that can be wrong, and usually the dominant cost of a run. **Which judge is its own decision**: one too small for the question produces false reds that look exactly like agent regressions.

Grader shapes, vacuous passes, rubric design, choosing the judge, and when to stop automating a case are in [references/grading.md](references/grading.md).

### Step 6 — Decide repeats

One green run is weak evidence. A case can run *n* times and require *k* of those to pass:

- **`k` follows grader stability.** Deterministic graders: `k = n`. A judge flips occasionally, so `k = n - 1`.
- **`n` follows what a wrong answer costs.** Start small and raise it where the consequence justifies the spend, not everywhere.
- **Guardrails, approval gates, and anything silent or unrecoverable get no tolerance**: every run must pass, so assert them deterministically wherever they leave a trace.

| Policy | Shape | When |
| --- | --- | --- |
| single | n=1, k=1 | Deterministic assertions on stable behavior; also the whole suite while iterating |
| majority | n=3, k=2 | Judge-graded cases, and behavior known to vary run to run |
| strict | n=3, k=3 | Deterministic graders you want repeated, guardrails, and outcomes that are silent or unrecoverable |

**Iterate at `n=1`, but green under a reduced `n` is not a verdict.** Re-run at full `n` before gating on it, and record which mode produced a report.

**Repeats are not noise reduction. The flapping *is* the result**: "sometimes reports an empty result as zero" and "always does" are different bugs. More on both in [references/grading.md](references/grading.md#repeats).

### Step 7 — Run it red, and read the run before trusting it

Most of a first suite's value shows up here.

- **Write every case before fixing any of them.** A fix applied mid-suite changes the system the remaining cases were measured against.
- **Expect red, and check each red is red for the reason you claimed.** Not every case has to fail, but every case has to have been **seen failing on an agent that has the defect**. A case guarding an already-fixed bug satisfies that by having been observed before the fix. A grader that fails on text you wrote yourself, or on an agent that does nothing, proves the grader works, not that the case reaches the defect.
- **Interrogate every green, starting with the ones that passed before you fixed anything.** Unless it guards a fixed defect, an early green is usually a weak test. Ask what the cheapest way to pass without doing the right thing would be, and close that hatch.
- **A red case has four suspects: the agent, the grader, the case, and the judge.** Rule out the judge first; it is the cheapest to check.
- **Check the premise before building any fix.** A first run often reports that the bug does not exist, or is the inverse of the one you assumed.
- **If a behavior ignores the prompt, suspect the model's priors.** Running across model variants makes the difference visible in minutes.

**Report the run; do not act unilaterally on it.** Say what each red points at and what would have to change, then let the builder decide what gets fixed and in what order.

The detail is in [references/first-run.md](references/first-run.md).

## Anti-patterns

Beyond the steps above, these produce confidence without information:

- **A vacuous pass — a negative grader standing alone.** "Did not call tool X" passes when the agent errors, refuses, or does *nothing at all*. Every negative assertion needs a positive one proving the work actually happened.
- **A multi-turn case whose scripted turns assume what the agent will ask.** The script is sent regardless, so the day the agent asks something new, every grader reports on a conversation that never happened. If making the agent more careful turns cases red, the cases are the suspect.
- **A hand-typed expected value.** Derive it from the corpus the case runs against — computed from the seed for a fixture, read at run time against live data. A typed figure goes red the day the data moves, for a reason that has nothing to do with the agent.
- **Over-fitting to one trajectory.** Naming a single tool path fails a run that reached the same outcome another legitimate way. Assert the outcome, or accept any of several routes, unless the route is the defect.
- **Loosening a grader because it is failing** rather than because it tests the wrong thing. Write down which it was, at the time.

## References

- [references/elicitation.md](references/elicitation.md) — what to ask to surface observed failures, how to triage each answer, and what to do when there is nothing to go on.
- [references/grading.md](references/grading.md) — atomicity, grader shapes and their failure modes, vacuous passes, rubrics, choosing a judge, repeats, and when loosening a grader is legitimate.
- [references/first-run.md](references/first-run.md) — interrogating greens, checking premises before building fixes, and telling a broken grader from a broken agent.
- [references/vocabulary.md](references/vocabulary.md) — what each concept is called in other frameworks, writing into an existing suite, adopting a framework, what the capture allows, and worked cases.
