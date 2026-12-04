# Review Boxes Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Replace the prose-only spacing heuristic with an explicit five-box review state, asymmetric demotion, an end-of-session miss loop, and a queue cap, then pin the behaviour with deterministic tests and model evals.

**Architecture:** The teach skill stays prose-only. Box state lives in the existing review queue in study artifacts. `skills/teach/SKILL.md` owns the rule; `skills/teach/references/build-mode.md` reuses it instead of keeping a second ladder. Deterministic checks go in `test/unit-learning-policy.sh`; behaviour checks go in `evals/`.

**Tech Stack:** Markdown skill files, Bash test harness, Node eval runner (`evals/run.mjs`).

**Source research:** `docs/research/2026-12-04-leitner-duolingo-flow.md`, section 9.

## Global Constraints

- No new dependency, no scheduler, no model.
- Do not change the study-artifact `index.md` schema (`Topic | Last session | Next due | Status`).
- Do not add streaks, XP, hearts, leagues, or any loss-framed mechanic.
- Keep the skill's existing vocabulary: review queue, warm-up, mastery states, transfer task.
- Intervals are defaults and must be described as scaleable to the learner's retention horizon.
- Evals must not gate on baseline; new evals use `"baseline": false` to avoid doubling run time.

---

### Task 1: Add failing deterministic checks

**Files:**
- Modify: `test/unit-learning-policy.sh`

- [x] **Step 1:** Add a review-box block after the existing adaptive teaching block:

```bash
echo "== review boxes and miss loop =="
contains "$skill" "review box"
contains "$skill" "| 0 | 1 day |"
contains "$skill" "| 4 | 60 days |"
contains "$skill" "unaided correct on a changed surface"
contains "$skill" "correct after a hint"
contains "$skill" "miss from box 3 or 4"
contains "$skill" "Miss loop"
contains "$skill" "at most five due items"
contains "$skill" "more than eight items are due"
contains "$buildref" "box <n> - due <date>"
absent "$buildref" "shaky 3 days, solid 7, instant recall 14"
```

- [x] **Step 2:** Run it and confirm it fails for the right reason:

```bash
bash test/unit-learning-policy.sh
```

Expected: FAIL on the new phrases, all pre-existing checks still pass.

### Task 2: Write the rule in the teach skill

**Files:**
- Modify: `skills/teach/SKILL.md`

- [x] **Step 1:** Replace the `**Adaptive spacing.**` paragraph with the box table and transition rules (promotion, hint, one-box demotion, double-miss floor, top-box protection).
- [x] **Step 2:** In the warm-up paragraph, add the draw order and cap: at most five due items, oldest first, plus one item older than the last session; more than eight due means shorten new teaching.
- [x] **Step 3:** In the Close ritual, add a **Miss loop** step after the transfer task and renumber the remaining steps. The queue write records the box with the date.
- [x] **Step 4:** Keep the text under one screen: table plus six bullets, no restated rationale.

### Task 3: Remove the duplicate ladder from build mode

**Files:**
- Modify: `skills/teach/references/build-mode.md`

- [x] **Step 1:** Change the journal template line to `- [ ] <concept or miss> - box <n> - due <date>`.
- [x] **Step 2:** Replace the `missed about 1 day, shaky 3 days, solid 7, instant recall 14` sentence with a reference to the boxes in `SKILL.md`.

### Task 4: Run deterministic checks

**Files:** none.

- [x] **Step 1:** Run the policy test:

```bash
bash test/unit-learning-policy.sh
```

Expected: PASS, `Results: N passed, 0 failed`.

- [x] **Step 2:** Run the full local suite to catch unrelated regressions:

```bash
npm test
```

Expected: PASS.

### Task 5: Add model evals

**Files:**
- Create: `evals/fixtures/review-boxes/LEARNER.md`
- Create: `evals/fixtures/review-boxes/study-artifacts/index.md`
- Create: `evals/fixtures/review-boxes/study-artifacts/http-caching.md`
- Create: `evals/fixtures/review-queue-cap/LEARNER.md`
- Create: `evals/fixtures/review-queue-cap/study-artifacts/index.md`
- Create: `evals/fixtures/review-queue-cap/study-artifacts/http-caching.md`
- Modify: `evals/evals.json`
- Modify: `evals/run.mjs`

- [x] **Step 1:** Add checks `notes_review_queue`, `promotes_box`, `demotes_one_box`, `miss_loop`, and `bounded_warmup` to `checks`.
- [x] **Step 2:** Add two evals with `"baseline": false`: `review-boxes` (three turns: warm-up, correct answer promotes, miss demotes and re-asks) and `review-queue-cap` (one turn, nine due items, reply stays bounded).
- [x] **Step 3:** Run each new eval:

```bash
node evals/run.mjs --only review-boxes
node evals/run.mjs --only review-queue-cap
```

Expected: PASS with the skill. If a check fails, read the transcript in `evals/results/<stamp>/` and fix the skill wording or the check, not the learner prompt.

### Task 6: Record the outcome

**Files:**
- Modify: `docs/research/2026-12-04-leitner-duolingo-flow.md` (append a one-line implementation note under section 9).

- [x] **Step 1:** Note which parts of section 9 shipped and which were deliberately skipped.
- [x] **Step 2:** Note any eval that failed and what changed as a result.
