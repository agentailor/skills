# Changelog

Changes to each skill, newest first. Skills are versioned separately; the [README](README.md#versioning) says what each kind of bump means.

## agent-eval-cases

### 1.1.1 — 2026-12-28

- `SKILL.md` is about a third shorter: repetition between the steps and the anti-patterns is gone, and the reasoning behind repeats moved to `references/grading.md`. No rule changed.
- `references/grading.md`: the judge grader code is now a list of the decisions it held, and the human-grader example is shorter.

### 1.1.0 — 2026-12-28

- New guidance for adopting an eval framework: map cases, graders, repeats and reports onto it instead of building a harness around it. In step 0, and in full in `references/vocabulary.md`.
- A minimized case must still fail on the agent that produced the failure, with what usually has to stay in it (`references/elicitation.md`).
- The bar for trusting a case is now that it was seen failing on an agent that has the defect. A grader failing on a written answer, or a case failing on an agent that does nothing, doesn't count (`references/first-run.md`).

### 1.0.0 — 2026-12-28

First versioned release.

## agent-memory-design

### 1.0.0 — 2026-12-28

First versioned release.

## agent-prompt-engineering

### 1.0.0 — 2026-12-28

First versioned release.

## tool-design

### 1.1.0 — 2026-12-28

- New "Tools With Effects" section and `references/effects.md`: making a tool that sends, pays, deletes or notifies safe to call twice, and reporting an unknown outcome.
- New "Safe to repeat" checklist item, and a failure mode: a timeout reported as an error.
- Two example tests for tools with effects in `references/testing.md`.
- The description also triggers when a tool did something twice.

### 1.0.0 — 2026-12-28

First versioned release.
