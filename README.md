# teacher-sab

### A portable AI teacher that helps knowledge stick.

`teacher-sab` brings a structured teaching loop to any AI harness: probe what
you know, build a dependency-aware lesson, check understanding as you go, and
keep the memory of every session in plain Markdown.

<p>
  <a href="https://www.npmjs.com/package/teacher-sab"><img src="https://img.shields.io/npm/v/teacher-sab?color=CB3837&logo=npm&logoColor=white" alt="npm version"></a>
  <a href="https://github.com/K1NGS1LVER/teacher_sab/blob/main/LICENSE"><img src="https://img.shields.io/github/license/K1NGS1LVER/teacher_sab?color=2ea44f" alt="MIT license"></a>
  <a href="https://github.com/K1NGS1LVER/teacher_sab"><img src="https://img.shields.io/github/stars/K1NGS1LVER/teacher_sab?style=flat&logo=github" alt="GitHub stars"></a>
  <a href="https://www.npmjs.com/package/teacher-sab"><img src="https://img.shields.io/npm/dm/teacher-sab?color=CB3837&logo=npm&logoColor=white" alt="npm weekly downloads"></a>
</p>

> A fork of [amosblomqvist/learn](https://github.com/amosblomqvist/learn).
> The teaching philosophy comes from the original project; this fork makes the
> system portable across modern AI tools and keeps its session memory in files.

## Why this exists

Most AI explanations optimize for getting an answer out. This system optimizes
for building a connected mental model:

- **Working foundations first** — establish the prerequisite facts, including
  the conditions and boundaries that make them useful, before building on top.
- **Discoverable reasoning** — show how each idea follows from the previous one
  instead of presenting arbitrary facts.
- **Retrieval over recognition** — probe first, quiz during the lesson, and use
  free recall to strengthen what was learned.
- **Practice that is checked, not assigned** — deeper sessions end with one
  novel-variant task and task-level feedback on the attempt, rather than
  ungraded homework nobody verifies.
- **Decodable quizzes** — every quiz check has one explicit target, a
  self-contained requested output, and parallel options; malformed or
  ambiguous items are regenerated before they reach the learner.
- **Continuity across sessions** — save the plan, transcript, learned graph,
  misses, and review queue so the next session can pick up where you stopped.
- **Adaptive mastery** — use the smallest useful probe, match checks to the
  target, fade scaffolding as performance stabilizes, and separate immediate
  success from delayed-transfer evidence.

## Quick start

Install into the current project:

```bash
npx teacher-sab -a universal -d . -y
```

Quiz checks are plain chat, but they are not improvised: the teach skill
requires one answerable target per item, splits compound questions, and checks
that no option repeats the question or contains its explanation. If a generated
item fails that gate, the teacher regenerates it before displaying it.

Then start your AI harness in that directory and say:

> Use the `teach` skill. Read `LEARNER.md` first. Teach me Docker.

Or ask it to coach you through building something:

> Use the `teach` skill. Don't write code. Mentor me through building a small agent service.

The installer adds the skill, creates a learner profile template, and prepares
`study-artifacts/` for session memory. Edit `LEARNER.md` once so the teacher
knows your background, pace, preferences, and constraints.

<details>
<summary><strong>Interactive installation</strong></summary>

```bash
npx teacher-sab
```

Choose one or more harnesses, the target directory, and copy or symlink mode.
Use `-y` for a non-interactive install; it defaults to all harnesses.

</details>

## How a session works

```text
LEARNER.md
    │
    ▼
warm-up ──► probe ──► approve plan ──► teach one node at a time
    ▲                                      │
    └──── review queue ◄── close ◄── quiz / free recall / transfer task
```

Every lesson follows the same shape:

1. Read the learner profile and any existing study artifacts.
2. Run a short retrieval warm-up from the review queue.
3. Probe the learner's current understanding.
4. Research and propose a dependency-aware plan.
5. Teach one node at a time, motivating each step and checking it immediately.
6. Close with free recall, one checked transfer task in deeper modes, misses,
   and dated reviews.

For a large domain such as Docker, course mode creates a hub and keeps its
numbered session artifacts together:

```text
study-artifacts/
├── index.md
├── docker.md
└── docker/
    ├── 01-foundations.md
    └── 02-images-and-containers.md
```

Atomic topics remain a single file such as
`study-artifacts/network-basics.md`. Course folders use exact normalized topic
slugs; existing artifacts are preserved rather than fuzzy-matched or migrated.
Multiple-choice logs stay compact: the artifact keeps the question and learner's
answer, not the numbered answer options.

## Active courses — teach from a repo, directory, or public course

Point the teacher at existing course material and it will guide you through it
using the same probe → plan → teach loop:

- **Local directory or cloned repo** — run
  `npx course-import <directory>` to produce a bounded, deterministic
  `CourseSnapshot` (source order, hashes, license evidence, skipped secrets,
  budgets). Then ask the teacher to start the course.
- **Public GitHub repository** — run
  `npx course-github <https://github.com/owner/repo>` for a commit-pinned
  snapshot. Use `/tree/<ref>` or `--commit` to pin a branch or revision, and
  `--token` for authenticated rate limits. Remote URLs are redacted; never run
  imported repository code.
- **Static public website** — run `npx course-web <http(s) URL>` for a
  same-origin crawl. Only text/html pages are imported, robots.txt is honored,
  redirects must stay same-origin, and page/depth/byte budgets apply. Pass
  `--allow-private-host` only for loopback fixtures during testing.
- **Refreshing a course** — re-run the same import command, then
  `npx course-refresh <old-snapshot.json> <new-snapshot.json>` to get a
  revision manifest (unchanged / changed / added / removed). The teacher keeps
  existing study artifacts, marks changed documents stale for re-check, and
  flags subtopics whose documents were removed as orphaned.

Both commands read text documents only (`.md`, `.txt`, `.html`), enforce file
and byte budgets, and never execute what they import. The teacher shows the
import summary, confirms the course boundary with you, decomposes the material
with your input, and cites documents by snapshot path in the course hub.

## Build mode - you build, it coaches

Say "don't write code" and the teacher stops producing code entirely. It hands
you a stage ladder, states what evidence proves each stage, and inspects what
you built: your prediction versus the real output, which layer the bug lives in,
and one question that exposes the gap in your model.

- **Nothing to paste.** No code, commands, config, or pseudocode. The ban lifts
  only when you name a specific item, then resumes on its own.
- **An expertise level before stage one.** Beginner, intermediate, or advanced
  with the stack. It sizes the explanations, not the curriculum: a beginner gets
  every prerequisite explained from zero, in bullets, so the chat alone is enough
  to understand the stage. Advanced gets one line per concept and no definitions.
- **Standalone build-along skill.** Build coaching is installed as `build-along`
  alongside `teach`, so build requests can route directly to its narrower contract.
  `build` remains available as a deprecated compatibility alias.
- **One capability per stage.** Each stage ends runnable, and each one rewrites
  part of the last, so the project stacks instead of sprawling.
- **A gate before the next stage.** It runs, you explain it in your own words,
  you broke it deliberately and diagnosed the failure, and you recalled an
  earlier stage.
- **The ladder is the guide.** It is saved to `study-artifacts/` with a progress
  checklist, so "continue my studies" resumes at the next stage.
- **A cut list before stage one.** Every feature you imagine is challenged: does
  the core flow break without it, and would it change what the project proves?
  Whatever fails goes on a written list, with the stage where it can return as an
  expansion pack.
- **Design principles, not fixes.** Bare minimum first, black-box modules, thin
  interfaces, one data flow per feature, and commodity pieces bought rather than
  built. The teacher asks about each one and fixes none of them for you.
- **A swap test before you call it modular.** "Replace the sandbox with different
  isolation. Which files change?" If the answer is more than one module, the
  boundaries are wrong.

A default ladder for a cloud-native agent project ships in
`skills/teach/references/build-mode.md`, from a loop that carries its own
messages through tools, a sandbox decision, one end-to-end data flow, managed
persistence, modularizing, concurrent sandboxes, and optional multi-agent work up
to cloud native and operations. For any other project the teacher builds the
ladder from your goal and asks you to approve it first.

## Works with your harness

| Harness | Project install |
| --- | --- |
| Universal standard | `.agents/skills/` |
| opencode | `.opencode/skills/` |
| Claude Code | `.claude/skills/` |
| Codex | `.agents/skills/` |
| Kilo Code | `.kilo/skills/` |
| Cursor | `.cursor/rules/` |
| Antigravity | `.agents/skills/` |
| Hermes | `.hermes/skills/` |
| pi / pi code | `.pi/skills/` |
| oh-my-pi | `.omp/skills/` |
| aider | `.agents/skills/` |
| Cline | `.cline/skills/` |
| Plain chat | Paste the skill and learner profile |

The universal install is usually enough:

```bash
npx teacher-sab -a universal -d . -y
```

List all choices and flags:

```bash
npx teacher-sab --help
```

<details>
<summary><strong>Manual universal install</strong></summary>

```bash
mkdir -p .agents/skills
cp -r /path/to/teacher_sab/skills/teach .agents/skills/
cp -r /path/to/teacher_sab/skills/build-along .agents/skills/
cp -r /path/to/teacher_sab/skills/build .agents/skills/build
cp -r /path/to/teacher_sab/skills/visualize .agents/skills/
cp /path/to/teacher_sab/LEARNER.template.md LEARNER.md
```

Restart your harness if it caches skills at startup.

</details>

## What gets installed

| Path | Purpose | Required |
| --- | --- | :---: |
| `skills/teach/SKILL.md` | Teaching philosophy, probe→plan→teach loop, course mode, logging rules | Yes |
| `skills/teach/references/examples.md` | Worked examples for quiz construction, worked-example fading, concreteness fading, confidence grading, intensity scaling | No |
| `skills/teach/references/build-mode.md` | Build-mode default ladder, rules for building another ladder, journal template, worked exchange | No |
| `skills/build-along/SKILL.md` | Standalone learner-authored build coaching contract | Yes |
| `skills/build-along/references/ladder.md` | Build-mode stage ladder and inspection checks | No |
| `skills/build/SKILL.md` | Deprecated compatibility alias for `build-along` | Yes |
| `LEARNER.md` | Your editable learner profile (now includes default intensity) | Yes |
| `skills/visualize/SKILL.md` | Rules for useful Mermaid, SVG, or ASCII visuals | No |
| `agents/researcher.md` | Accuracy-checking subagent brief | No |
| `agents/mermaid-maker.md` | Mermaid diagram subagent brief | No |
| `agents/svg-maker.md` | Geometry diagram subagent brief | No |
| `study-artifacts/` | Session logs, graphs, review queues, and index | Generated |

## CLI reference

```text
Usage: npx teacher-sab [options]

-a, --agents <list>   Harness names or numbers, separated by spaces or commas
-d, --dir <path>      Installation target (default: current directory)
-l, --link            Symlink instead of copying package files
-y, --yes             Skip prompts; install all harnesses with defaults
-h, --help            Show help
-v, --version         Show version
```

Harness numbers:

`1 opencode` · `2 claude` · `3 codex` · `4 kilo` · `5 cursor` · `6 agy` ·
`7 hermes` · `8 pi` · `9 universal` · `10 chat` · `11 pi-code` ·
`12 oh-my-pi` · `13 aider` · `14 cline`

## Updating an existing install

The installer copies files; it does not auto-update. When a new version ships,
re-run it in each directory you installed into — it overwrites the skill files
and leaves `LEARNER.md` and `study-artifacts/` untouched:

```bash
cd <installed-project>          # or ~ for global installs
npx teacher-sab@latest -a universal -d . -y   # pick your original harnesses here
```

`npm` caches `npx` invocations; `@latest` forces a fresh download. Re-run once
per install target (once for `~/` global installs, once per project).

Then pick the new rules up where the harness caches them:

| Harness | Action |
| --- | --- |
| Most (Claude Code, opencode, Hermes, pi, aider, Cline…) | Start a new session |
| Codex | Restart Codex |
| Kilo Code | Run `/reload`, then start a session |
| Cursor | Nothing — `.mdc` rules re-read next message |
| Plain chat | Nothing — files are read live |

To see which version your installed copy already contains:

```bash
npx teacher-sab -v
```

## Continue your studies

You do not need to remember the last topic:

> Use the teach skill. Continue my studies.

The teacher reads `study-artifacts/index.md`, checks due reviews and unfinished
courses, then proposes the next session instead of silently starting somewhere
new.

## Change the learner

Edit `LEARNER.md` to change the teaching experience:

- background and existing knowledge
- preferred pace and Socratic versus expository style
- subjects and practical constraints
- energy and session-length preferences

To hand the system to someone else:

```bash
cp LEARNER.md another-learner.md
cp LEARNER.template.md LEARNER.md
```

## Differences from upstream

This fork keeps the pedagogy and removes the pi-only extension dependency:

- quizzes run as plain numbered chat questions instead of TUI popups
- logs use portable Markdown instead of an Obsidian-specific md-log
- visuals degrade to Mermaid or ASCII when a renderer is unavailable
- installer and skill files work across multiple AI harnesses

For the original pi extensions, use the
[upstream project](https://github.com/amosblomqvist/learn).

## Contributing

The core teaching rules live in
[`skills/teach/SKILL.md`](skills/teach/SKILL.md). Changes to the quiz contract,
logging format, or pedagogy should be documented there first so every harness
gets the same behavior.

The skill uses progressive disclosure: the main `SKILL.md` stays under 500
lines, and detailed worked examples live in
`skills/teach/references/examples.md` (quiz construction, worked-example
fading, concreteness fading, confidence grading, intensity scaling).

## License and attribution

This fork is released under the [MIT License](LICENSE). The teaching pedagogy
inside `skills/` — the two teaching principles, the probe → plan → teach loop,
the quiz construction rules, and the visualization discipline — was written by
the original owner of [amosblomqvist/learn](https://github.com/amosblomqvist/learn),
which ships without a license of its own. The MIT grant covers **this fork's
work only**: the installer (`setup.sh`, `bin/`), the packaging shape, and the
improvements documented in [IMPROVEMENTS.md](IMPROVEMENTS.md).

If you distribute or teach the pedagogy itself, credit amosblomqvist/learn,
not this fork's MIT license.
