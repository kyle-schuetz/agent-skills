---
name: spec-driven-development
description: Creates specs before coding. Use when starting a new project, feature, or significant change and no specification exists yet. Use when drafting a PRD or requirements document with objectives and scope, or when requirements are unclear, ambiguous, or only exist as a vague idea. Use when a single requirement spans several independently testable capabilities and needs decomposing into a capability map of modules before specifying.
---

# Spec-Driven Development

## Overview

Write a structured specification before writing any code. The spec is the shared source of truth between you and the human engineer — it defines what we're building, why, and how we'll know it's done. Code without a spec is guessing.

## When to Use

- Starting a new project or feature
- Requirements are ambiguous or incomplete
- The change touches multiple files or modules
- You're about to make an architectural decision
- The task would take more than 30 minutes to implement

**When NOT to use:** Single-line fixes, typo corrections, or changes where requirements are unambiguous and self-contained.

## The Gated Workflow

Spec-driven development has four phases, preceded by a scope check (Phase 0) that activates only when one request bundles several independently testable capabilities. Do not advance to the next phase until the current one is validated.

```
SPECIFY ──→ PLAN ──→ TASKS ──→ IMPLEMENT
   │          │        │
   ▼          ▼        ▼
 Human      Human    Human
 reviews    reviews  reviews
```

After the human approves the plan and the task file, the agent implements every phase to the end without asking for review between phases.

The agent still stops and asks the human for:
- any change to what the approved spec, plan, or task file says, such as a requirement, its scope, or a task added or removed. Recording starting commits and ticking checkboxes are not changes.
- architecture or design decisions the spec and plan do not settle, such as a new module, a new dependency, or a change to an interface or data model.
- anything the spec lists under 'Ask first'.
- actions that need the human's approval by rule: vendor downloads, writes to production data, container actions, and merges into the `main` branch.

### Review Readiness Hooks

The evidence-based review tool reads the spec, the task files, and the test reports exactly. A document that looks right can still stop the review at setup or during the run. The checks below run the review tool's own parser and setup code (`scripts/review-readiness.py`, run in the tool's environment).

**Commit gate.** A phase that creates the spec or the task file ends only when that file is committed. The project's Git pre-commit hook (`scripts/pre-commit`) runs both `review-readiness.py staged` and `code-rules staged` on every commit. Both must pass. `code-rules` checks added lines and paths against the shared code rules. The readiness check refuses the commit when:
- a staged spec does not parse as review setup parses it, or a `Verification:` line cannot be read. A spec is any `SPEC*.md` file, or any file a task file links;
- a staged task file, or a task file that links a staged spec, breaks a review setup rule (the `plan` rules below), including after a spec change removes a requirement a task lists. A task file is any `TASKS*.md` file, or any file with a `**Spec:**` line and a `## Phase` heading;
- a staged task file breaks the task template of `planning-and-task-breakdown`: a task lists more than 5 files under `**Files likely touched:**` (each backticked name counts, and a bullet with none counts as one), or a phase other than the last is not followed by a `## Checkpoint:` heading before the next `## Phase` heading;
- a staged plan breaks the plan template of `planning-and-task-breakdown`: the `## Overview`, `## Architecture Decisions`, `## Task List`, `## Risks and Mitigations` and `## Open Questions` headings are missing or out of order, Overview, Architecture Decisions or Open Questions is empty, Task List does not link the task file, or Risks and Mitigations has no `| Risk | Impact | Mitigation |` table. Other headings may appear anywhere. A plan is any `PLAN*.md` file;
- a staged Python test file (`test_*.py`, `*_test.py`, `conftest.py`, or any `.py` file under a `tests/` or `test/` folder) adds a `parametrize`, a `class Test`, a skip, an xfail, or a line that reads code or document text: `inspect.getsource`, `hasattr(`, or a module's `__file__` read. A test checks behavior, not that a name or text is present or missing.
- a staged `.rs` file adds `#[ignore`, an `rstest` or `test_case` attribute or import, or `include_str!`. Rust unit tests live in `src/` files, so every `.rs` file is checked.

Files the commit does not touch are not checked. A refused commit means the phase has not ended. Fix the file and commit again.

**Where the files live.** The spec, plan and task file of one piece of work live together in one folder under `docs/specs/`: `docs/specs/[work]/SPEC-[name].md`, `docs/specs/[work]/PLAN-[name].md` and `docs/specs/[work]/TASKS-[name].md`, with the same `[name]` in all three. The hook checks files by these names, and the `plan` stage finds the plan by its task file's `[name]`.

Before Phase 1 writes anything, check that the hook is installed:

```
ls -l "$(git rev-parse --git-common-dir)/hooks/pre-commit"
```

It must be a link to `/home/kyleschuetz/.agents/skills/spec-driven-development/scripts/pre-commit`. If it is missing, install it:

```
ln -s /home/kyleschuetz/.agents/skills/spec-driven-development/scripts/pre-commit "$(git rev-parse --git-common-dir)/hooks/pre-commit"
```

If another pre-commit hook is already there, stop and ask the human. Never commit with `--no-verify`, and never remove, replace, or edit the hook.

The commands below run the same checks by hand, plus the named-test runs that a commit does not do:

| Gate | When | Command, run from the project checkout |
|---|---|---|
| Specify | After the spec is committed, before asking for approval | `. ~/.config/uwsm/env.d/40-parallax && uv run --project /home/kyleschuetz/parallax parallax check-spec <spec file> --commit HEAD` (see Spec gate in Phase 1) |
| Plan and Tasks | After the spec, plan, and task file are committed, from a clean checkout | `uv run --project /home/kyleschuetz/evidence-based-review python /home/kyleschuetz/.agents/skills/spec-driven-development/scripts/review-readiness.py plan --task-file <task file>...` |
| Implement | After each task's work is committed | `uv run --project /home/kyleschuetz/evidence-based-review python /home/kyleschuetz/.agents/skills/spec-driven-development/scripts/review-readiness.py review task "<task file>#Task <n>" --candidate HEAD --task-file <task file>...` |
| Handoff to review | Before saying the work is ready for review, with the arguments the review will get | `uv run --project /home/kyleschuetz/evidence-based-review python /home/kyleschuetz/.agents/skills/spec-driven-development/scripts/review-readiness.py review <level> [<target>] --candidate <ref> --task-file <task file>...` |

Add `--worktree <path>` when running from another directory. `review` takes the same arguments as `evidence-based-review review`.

**Expected output:** for the readiness script, one `PASS` line per check, then `READY`, exit code 0. Any `FAIL` line ends with `NOT READY` and exit code 1; the lines under it are the review tool's own message. `parallax check-spec` prints nothing and exits 0 when the spec passes, and prints each reason and exits 1 when it fails.

**Rules:**
- Never ask for approval of a spec, plan, or task file that is not committed. Every approval request includes the hook's full output, which names the commit. For a spec, it includes the `parallax check-spec` command, the full commit ID and the exit code.
- Do not finish a gate, mark a task done, or say anything is ready for review without running its hook and pasting its full output in your message.
- Only `READY` passes a readiness gate, and only exit code 0 from `parallax check-spec` passes the Specify gate. Fix the document or code and run the hook again. Never edit the review tool, parallax or this script to get a pass.
- Record every approval the human gives with `parallax approve` (see Record the approval in Phase 1). Never write `approvals.toml` by hand.
- The `review` stage runs the named tests, so it takes as long as the review's checks.

What each stage checks:
- `plan`: at `HEAD` of a clean checkout, every task file and its spec are committed and parse; every phase has tasks; every task lists requirements that exist in the spec, with readable `Verification:` lines; every recorded starting commit is a bare 40-character commit ID in `HEAD`'s history, and the first task's starting commit comes before every other task's starting commit. A task that has not started may have an empty starting commit. Then each task file follows the task template, and the plan named after it exists and follows the plan template, by the commit gate's rules above.
- `staged`: what the pre-commit hook runs on the commit being made.
- `review`: the review tool's setup (`scope.review_scope`) with no exceptions, including a starting commit for every task in scope. Then each requirement's check, run by the review tool's own code as the review runs it: in a temporary worktree at the candidate, the project's `setup` commands, the `build` and `test` commands declared for the test file's type in `[tool.evidence-based-review]` (pytest for `.py` when none is declared), or, in a Cargo project, the built-in nextest run for a `.rs` test file, and the report matched to each named test. A named test passes only when it is in the report exactly once and passed; missing, failed, skipped, or matched more than once fails. The project's `teardown` commands run at the end. Then `git grep` at the candidate finds no `parametrize`, `^class Test`, skip, xfail, or read of code or document text (the commit gate's patterns) in any tracked Python test file, and no `#[ignore`, `rstest` or `test_case` attribute or import, or `include_str!` in any tracked `.rs` file. This also catches what a commit made with `--no-verify` let in. Then the checkout is still clean.

### Phase 0: Scope Check

Most requests describe one capability. If this one does, skip this phase and go straight to Specify — Phase 0 exists for the exception, not the rule, and it puts no hierarchy on single-capability features.

**Detection.** Decompose before specifying when a single requirement bundles several independently testable capabilities:

- The requirement names distinct capabilities with their own consumers or data (e.g. identity, billing, notifications, reporting)
- Acceptance criteria cluster into groups that could ship and be verified separately
- One capability could be cut or replaced without rewriting the others' requirements

**Propose a capability map before writing any spec.** Small and reviewable — a module table plus a build order, not a project plan:

```markdown
# Capability Map: [Initiative Name]

| Module id | Responsibility | Depends on |
|---|---|---|
| identity | Accounts, sessions, SSO | — |
| billing | Plans, invoices, payments | identity |
| notifications | Email and webhook fan-out | identity |
| reporting | Usage dashboards | billing, notifications |

Build order: identity → billing, notifications → reporting
```

- **Stable module ids.** Kebab-case, chosen once, never renamed mid-initiative. Specs, plans, and downstream commands select work by these ids instead of guessing which spec is active.
- **Dependency direction, no cycles.** Arrows point one way. If two modules each need the other, they are one module.
- **Interfaces live at the boundary.** The map records that `billing` depends on `identity`; the contract between them belongs in the provider module's spec (see `api-and-interface-design` for designing it).

**The map is gated like every phase.** The human reviews module boundaries, dependency direction, and build order before any module spec is written. Getting the map wrong is expensive; reviewing ten lines is not.

**Then recurse per module.** Run Specify → Plan → Tasks → Implement for each module in dependency order. Each module gets its own spec, scoped to that module's objective, boundaries, and success criteria. Save the approved map as `docs/specs/[work]/CAPABILITY-MAP.md` and each module's spec, plan and task file beside it, with the module id as `[name]` — the map, not filename guessing, is the index of what exists.

### Phase 1: Specify

Start with a high-level vision. Ask the human clarifying questions until requirements are concrete.

Any worker that investigates the code for the spec or the plan, such as a survey of the code a spec cites, a question about current behavior, or the facts behind a draft, runs as a claim-check investigation run (`claim-check run --kind investigate`, see the `claim-check` skill). Research into web docs or APIs does not. The coordinator writes into the spec only what claim-check accepted, or what Kyle settles.

**Surface assumptions immediately.** Before writing any spec content, list what you're assuming:

```
ASSUMPTIONS I'M MAKING:
1. This is a web application (not native mobile)
2. Authentication uses session-based cookies (not JWT)
3. The database is PostgreSQL (based on existing Prisma schema)
4. We're targeting modern browsers only (no IE11)
→ Correct me now or I'll proceed with these.
```

Don't silently fill in ambiguous requirements. The spec's entire purpose is to surface misunderstandings *before* code gets written — assumptions are the most dangerous form of misunderstanding.

**Write a spec document covering these five core areas:**

1. **Objective** — What are we building and why? Who is the user? What does success look like?

2. **Commands** — Full executable commands with flags, not just tool names.
   ```
   Build: npm run build
   Test: npm test -- --coverage
   Lint: npm run lint --fix
   Dev: npm run dev
   ```

3. **Project Structure** — The files the work creates or changes, each with what the work does there and the requirement that builds it.
   ```
   src/lib/search.ts        → the search function        # built here: R1.1
   tests/search.test.ts     → tests of the search        # built here: R1.1
   ```

4. **Testing Strategy** — What framework, where tests live, coverage expectations, which test levels for which concerns.

5. **Boundaries** — Three-tier system:
   - **Always do:** Run the tests for the code that changed before commits, follow naming conventions, validate inputs
   - **Ask first:** Database schema changes, adding dependencies, changing CI config
   - **Never do:** Commit secrets, edit vendor directories, remove failing tests without approval

A spec has no Code Style section. A project's style rules are rows of the rule table in its `AGENTS.md`, each with what enforces it. Put a choice that holds for this work only, such as how its logic is kept apart from I/O, under `## Decisions`.

**The spec form.** `parallax check-spec` checks every spec before the human reads it: each requirement is one EARS sentence, each fact has a key and is proven by an investigation run, every other sentence carries its kind in a form that code reads, each command has a probe that gives its required result, and the spec's TLA+ model passes TLC. Two specs pass it and are the examples to copy: `/home/kyleschuetz/parallax/docs/specs/parallax/SPEC-spec-gate.md` and `/home/kyleschuetz/parallax/docs/specs/parallax/SPEC-lifecycle.md`, with `probes.toml`, `probes/` and `models/` beside them. Read both before writing a spec.

**Spec template:**

````markdown
# Spec: [Project/Feature Name]

## Objective
[What we're building and why. Who uses it. What success looks like. Each sentence cites a requirement ID, a fact key or a decision number, such as (R1.1), (FA1) or (decision 2).]

## Facts
- **FA1** ([repository]): [One statement about what exists today, proven by that repository's committed files.]

## Requirements
- **R1.1:** When [trigger], the [system name] shall [response].
  Verification: `test_name` in `tests/test_file.py`.
- **R1.2:** If [unwanted condition], then the [system name] shall [response].
  Verification: `test_other_name` in `tests/test_file.py`.

## Decisions
[The design choices the human made, numbered. A choice that rests on a fact cites its key, such as (FA1).]

## Tech Stack
- [Tool and version]: FA1, probe [probe-name]

## Commands
```
Test:  [full test command]            # probe: [probe-name]
Run:   [command this spec builds]     # built here: R1.1
```

## Project Structure
```
[path]  → [what the work does there]     # built here: R1.1
[path]  → [a file described as it exists]  # fact: FA1
```

## Testing Strategy
[Framework, test locations, coverage requirements, test levels]

## Boundaries
- Always: [...]
- Ask first: [...]
- Never: [...]

## Success Criteria
[How we'll know this is done — specific, testable conditions. Each sentence cites a requirement ID, a fact key or a decision number.]

## Open Questions
[Anything unresolved that needs human input]
````

**Facts.** A fact is a statement about something that already exists and can be checked: existing code, a tool's behavior or version, a document, a measurement. A requirement, a design decision or a plan is not a fact.

- Every fact is a list item of `## Facts` in the form `- **<KEY>** (<repository>): <text>`. `<repository>` names the repository whose committed files prove the fact.
- The project's own name is `[project] name` in its root `pyproject.toml`. A project with a root `Cargo.toml` declares its name with the `name` key of its parallax table, such as `name = "azazel"` under `[workspace.metadata.parallax]`. Any other repository needs an entry in the `repositories` table of the project's parallax table, such as `claim-check = "~/claim-check"` under `[tool.parallax.repositories]`. Its local copy must have no uncommitted changes, and its facts are proven at the commit that copy has checked out.
- A fact states what exists, never what is absent. `check-spec` fails a fact that holds "not", "no", "nothing", "never", "none", "without", "cannot", "neither", "nor", "lacks", "absent", "missing" or a word ending in "n't". A code span or a double-quoted text is not read. State the mechanism the code has, such as "reads any path with `git show`".
- The rest of the spec refers to a fact by its key, such as "(FA4)".
- A fact about an outside tool, a document or a measurement needs its evidence committed in the work folder: a run of the installed tool or its source by file and line, a saved primary source with its exact quote, or a measuring command with its output. The fact names the evidence file, because the investigation run proves a fact only from committed files.

**Every sentence carries its kind.** Code, never a model, decides what kind each sentence of a spec is. `check-spec` fails a sentence whose kind it cannot read.

- The choice sections are `## Decisions`, `## Testing Strategy`, `## Boundaries` and `## Open Questions`. They hold the human's choices, made or still open, and their sentences need no citation. A choice that rests on a fact cites its key.
- Every other sentence of a paragraph or list item, in any section and before the first heading, cites a fact key of the spec, a requirement ID of the spec, or a decision number, such as "(FA1)", "(R1.1)", "R1.1 to R1.4" or "(decision 3)". A sentence that cites none fails. An ID inside a code span or a double-quoted text is not read. A sentence ends at a period, so a label such as "V0." is its own sentence; write "V0:" instead.
- A requirement, a keyed fact and a Tech Stack entry each hold one paragraph. A second paragraph, a nested list or a code block inside one fails.
- A code block stands only in `## Commands`, `## Project Structure` and the choice sections. Anywhere else it fails.
- Each line of a fenced block in `## Project Structure` ends with `# built here: <requirement ID>` for a file the work creates or changes, or `# fact: <fact key>` for a file described as it exists. The mark stays the same before and after the work is built.

**Tech Stack and Commands.** Each `## Tech Stack` list item ends with `: ` and then the fact keys and `probe <name>` entries that back it, separated by commas. Each line of a fenced block in `## Commands` ends with `# probe: <name>` for an outside command, or `# built here: <requirement ID>` for a command this spec builds. Write commands in fenced blocks, never in indented blocks.

**Probes.** A probe runs one outside command and checks its result. The probes of every spec in a work folder are the entries of `docs/specs/[work]/probes.toml`:

```toml
[[probe]]
name = "uv-runs-pytest"
command = ["uv", "run", "pytest", "--version"]
exit = 0
contains = ["pytest"]
```

`command` is a list of words, run without a shell. `exit` is the required exit code. Each `contains` line must be in the command's output. `dir`, when given, is the folder under the work folder where the command runs, and it holds the probe's sample files, such as `probes/[probe-name]/`. Without `dir`, the command runs in the work folder. `{env:NAME}` in a command word is filled from the environment variable `NAME`. Every probe runs on the committed files, at `check-spec` and again at `parallax approve`.

**Model.** Every spec has one TLA+ model, `docs/specs/[work]/models/<name>.tla` with `<name>.cfg`, where `<name>` is the spec's file name without `SPEC-` and `.md`, with each hyphen replaced by an underscore. The model holds the state the requirements create, every event that changes it, in any order, and the invariants the requirements guarantee. Check it in a scratch copy of the `models` folder with `java -cp "$TLA2TOOLS" tlc2.TLC -noGenerateSpecTE -metadir <scratch> -workers auto <name>.tla`. Before you rely on a passing model, break one rule in the scratch copy and confirm TLC reports a violated invariant.

**Requirements format.** List every requirement under one `## Requirements` heading, with how it is verified. Tasks and reviews refer to requirements by ID.

```markdown
## Requirements

- **R1.1:** The `review` command shall accept the levels `task`, `phase` and `full_work`.
  Verification: `test_review_accepts_the_three_levels` in `tests/test_scope.py`.
- **R1.2:** If the level is not an accepted level, then the `review` command shall stop and name the level.
  Verification: `test_unknown_level_stops` in `tests/test_scope.py`.
```

- Requirements are the `- **<ID>:**` items under the `## Requirements` heading. An ID is a letter followed by letters, digits, dots, or hyphens.
- Each requirement is one EARS sentence that states one behavior, with its own ID and its own `Verification:` line. `check-spec` fails a requirement that breaks any rule below.
  - The order is: zero or more `While <state>,` or `Where <feature>,` clauses, then at most one `When <trigger>,` or `If <condition>, then` clause, then the system name, `shall`, and the response.
  - Use When for a call, If ... then for a refusal, an error or a failed result, While for a state during the call, and Where for an optional feature.
  - A requirement has exactly one "shall" and is one sentence. Several responses are joined by "and", and one test checks them all.
  - The response is positive. It holds no "not", "no", "nothing" or "never", and no "when", "while" or "if". A condition may hold a negation.
  - A condition holds no "or" and no list of values. Each alternative is its own requirement with its own test. Define a set of values once, in its own requirement, and refer to it by name in conditions, as R1.1 and R1.2 above do.
  - A code span or a double-quoted text is never read as a keyword.
  - A requirement that cannot fit these rules is unclear. Bring it to the human.
- The spec has exactly one `## Requirements` heading. Every non-blank line under it is either an item line or an indented continuation line of the item above. Introductory prose, notes, and tables go in another section. Any heading, including a `###` subheading, ends the section, so items under it are not read.
- The text runs to the `Verification:` line, an indented continuation line. The verification runs to the next item or heading. Both must be present.
- Every requirement is verified inside the project under test. Name tests for lasting behavior, and a command for a one-time change, such as a deletion, a rename or a move.
  - Tests: the `Verification:` line names one or more tests as backticked identifiers, and one test file as a backticked path with its suffix, relative to the repository root. On a line whose test file is `.rs`, every backticked identifier is a test name, so the line holds no other backticked identifier. On any other line, a test name starts with `test` or `Test`. The project must declare a test command for that file type in `[tool.evidence-based-review]` in `pyproject.toml`; only `.py` has a default (pytest). A Cargo project has `Cargo.toml` at the repository root. It declares its commands in `[package.metadata.evidence-based-review]` in that file, or in `[workspace.metadata.evidence-based-review]` when that file has no `[package]` table (a workspace). `.rs` has the built-in nextest runner: the test file is named by its path from the repository root, and within the folder of the nearest `Cargo.toml` above it that has a `[package]` table, it is `tests/<name>.rs` or a library file under `src/`, not `src/main.rs` or a file under `src/bin/`. It contains no other backticked span with a dot in it, because the review reads every such span as a test file.
  - Command: the `Verification:` line is one command, written command `<shell text>`, with no other backticked span. The review runs it with `sh -c` at the review's baseline and at the commit, each in its own clean worktree. It passes only when it fails at the baseline and passes at the commit, so it must fail before the change and pass after it. It reads only the worktree and prints what it checks; quiet flags such as `grep -q` are not used. A reviewer explains what the difference between the two runs proves. A command checks the requirement once, during the review, so it is never used for behavior that must keep holding.
  - A `diff`, a manual check, or a check outside the repository is not a verification.
- In a `.py` file, a named test is one plain module-level function, run once. Never parametrize it, put it in a test class, give it a parametrized fixture, or skip or xfail it. The review runs the test file and matches the name to exactly one JUnit test case by exact name. `name[param]` never matches. `Class::name` is not read as a test name, and one method name in two classes matches several cases, which stops the review. A skipped test also stops it. Kyle's rule for his projects: no parametrized tests and no test classes at all.
- In a `.rs` file, a named test is one plain `#[test]` function named for the behavior it checks, such as `only_common_stock_is_a_candidate`, with no required prefix. Never mark it `#[ignore]` or generate it with a macro such as `rstest` or `test_case`. The review runs only that file's tests with `cargo nextest run --retries 0` and matches the name to the last part of exactly one test path. An ignored test stops the review.
- A named test checks behavior. It never checks that a name or text is present or missing by reading code or documents (`inspect.getsource`, `hasattr`, a module's `__file__`). A one-time removal or rename is verified with a command.
- A real run is acceptance evidence for a task, not a requirement. Put its expected result in the task's acceptance criteria.
- An install is a release step, not a requirement.
- IDs are unique within the spec and are never renumbered.
- Format examples inside code fences are not read as requirements.
- Every spec uses this format, in every project. Do not substitute another spec tool's format.

**Reframe instructions as success criteria.** When receiving vague requirements, translate them into concrete conditions:

```
REQUIREMENT: "Make the dashboard faster"

REFRAMED SUCCESS CRITERIA:
- Dashboard LCP < 2.5s on 4G connection
- Initial data load completes in < 500ms
- No layout shift during load (CLS < 0.1)
→ Are these the right targets?
```

This lets you loop, retry, and problem-solve toward a clear goal rather than guessing what "faster" means.

**Requirement check.** Before you commit the spec for approval, read each requirement against its `Verification:` line. Rewrite a requirement whose text claims more than its check proves, uses an open-ended or future-facing phrase (such as "the packages the notebooks import" or "all callers"), or depends on a dependency's or another tool's behavior. Its text states only what its test or command proves, about this project's own code or files. A command proves a one-time change only, such as a deletion, a rename or a move. Behavior that must keep holding needs a test. Setup that is not the project's own logic, such as installed packages or a tool's configuration line, is acceptance evidence for a task, not a requirement. When you ask for approval, show the human one line per requirement: what its text claims, and what its check proves. The hook checks format only, never this.

Test behavior through the entry point the requirement names. If it describes a notebook cell, run the public loader from a cell. Calling its helper directly does not prove the cell works.

For a requirement that limits work, assert how much work the operation actually did on a known input. For example, check files read and rows scanned on a stored sample. A query can return the correct rows while scanning every file.

**Spec gate.** Commit the spec together with its `probes.toml`, its probe sample files and its model; the pre-commit hook checks the commit. Push the branch. Then run, from the project checkout, in the background:

```
. ~/.config/uwsm/env.d/40-parallax && uv run --project /home/kyleschuetz/parallax parallax check-spec docs/specs/[work]/SPEC-[name].md --commit HEAD
```

The first part sets `TLA2TOOLS`, which names the TLC jar. `check-spec` checks the spec as committed, in this order, and stops after the first check that gives a reason: the requirement and fact forms, the EARS rules and the form of every other sentence, the facts, the probes, the model. For the facts it starts one claim-check investigation run in each repository the facts name, so a run takes from half a minute to several minutes. It prints each reason and exits 1 when the spec fails, and prints nothing and exits 0 when it passes. Fix the spec, commit, and run it again; a result belongs to one commit.

Every run saves its result in the commit's git note under `refs/notes/parallax` and pushes the notes to `origin`, a failing result too. Run it only on a spec written in this form.

Only after exit code 0, ask the human to approve the spec at that commit. After any requested change, commit again and run `check-spec` again before asking again.

**Record the approval.** When the human approves the spec, record the approval with his words exactly as he wrote them:

```
. ~/.config/uwsm/env.d/40-parallax && uv run --project /home/kyleschuetz/parallax parallax approve spec --files docs/specs/[work]/SPEC-[name].md --commit <approved commit> --words "<the human's words>"
```

Quote the words for the shell with `shlex.quote`. `parallax approve` refuses, with exit code 2 and the reason, a spec that has no passing `check-spec` result at that commit. It reruns the spec's probes and proves the facts about other repositories again, then appends the approval to `docs/specs/[work]/approvals.toml` and commits that file alone, so nothing else may be staged. Record the approval of the plan and the task file the same way, with the phase `plan` and both files after `--files`.

**Specs written before this form.** Leave a spec that predates this form as it is. When a change to it is needed, bring the whole spec to this form in that change, with its facts, probes and model, because `parallax approve` refuses a spec without a passing `check-spec` result. In that change, move the rules of its Code Style section that hold for the whole project to the rule table of the project's `AGENTS.md`, and the choices of that one work to `## Decisions`.

### Phase 2: Plan

With the validated spec, generate a technical implementation plan:

1. Identify the major components and their dependencies
2. Determine the implementation order (what must be built first)
3. Note risks and mitigation strategies
4. Identify what can be built in parallel vs. what must be sequential
5. Define verification checkpoints between phases

> Follow `planning-and-task-breakdown` for the dependency-graph mapping and vertical-slicing mechanics behind these steps; it is the canonical source. The bullets above are a lightweight summary; if they ever diverge, `planning-and-task-breakdown` takes precedence.
>
> **Output convention:** Save the plan as `docs/specs/[work]/PLAN-[name].md` and the task list as `docs/specs/[work]/TASKS-[name].md`, beside the spec (see Where the files live). A tracker may mirror the task file but does not replace it. Downstream commands (`/build`, etc.) expect these paths.

The plan should be reviewable: the human should be able to read it and say "yes, that's the right approach" or "no, change X."

### Phase 3: Tasks

Break the plan into discrete, implementable tasks:

- Each task should be completable in a single focused session
- Each task has explicit acceptance criteria
- Each task includes a verification step (test, build, manual check)
- Tasks are ordered by dependency, not by perceived importance
- No task lists more than 5 files likely touched

> Follow `planning-and-task-breakdown` for the full task-sizing and dependency-ordering mechanics; it is the canonical source. The template below is a lightweight inline form; if they ever diverge, `planning-and-task-breakdown` takes precedence.

**Task template:**
```markdown
**Spec:** [SPEC-[name].md](SPEC-[name].md)

## Phase [N]: [Title]

### Task [N]: [Description]

**Requirements:** [Spec requirement IDs, e.g. R1, R3]
**Starting commit:** [Full ID of HEAD when the task starts. Empty until then.]

**Acceptance criteria:**
- [ ] [What must be true when done]

**Verification:**
- [ ] [How to confirm: test command, build, manual check]

**Files likely touched:**
- [Which files will be touched]
```

The task file rules are in `planning-and-task-breakdown` (Step 4). The one that fails most often: `**Starting commit:**` is the bare 40-character ID, with no backticks or other text.

**Plan and Tasks hook.** Commit the spec, plan, and task file. From a clean checkout, run `uv run --project /home/kyleschuetz/evidence-based-review python /home/kyleschuetz/.agents/skills/spec-driven-development/scripts/review-readiness.py plan --task-file <task file>...` and paste its output. It must end with `READY` before you ask the human to approve the tasks, at the commit the output names. After any requested change, commit again and run the hook again before asking again. When the human approves, record it with `parallax approve plan` (see Record the approval in Phase 1).

### Phase 4: Implement

The agent running this workflow is the coordinator. It does not implement tasks itself. It runs each task as a claim-check implementation run (`claim-check run --kind implement`, see the `claim-check` skill) on the task's own clean worktree and branch. The task file it writes for the run gives the task, only the spec sections and source files the task needs (`skills/context-engineering/SKILL.md`, `context-engineering`), and Kyle's decisions that bear on it. It tells the worker to follow `skills/incremental-implementation/SKILL.md` (`incremental-implementation`) and `skills/test-driven-development/SKILL.md` (`test-driven-development`), record the starting commit, and commit its work. Tasks that do not depend on each other run in parallel, one run each. The coordinator answers a worker's question with `claim-check answer` only when a source settles it, and brings every other question to Kyle. When a run ends with exit 0, the coordinator reviews the diff against the spec text, runs the per-task hook, and merges the branch. For supported changes, `claim-check` mutates changed code and reruns the tests. If a mutation survives, report which change the tests failed to detect. A run that ends with exit 4 is not merged. The coordinator shows Kyle what claim-check could not accept.

After each task merges into the work branch, the coordinator verifies that the work branch contains the task branch tip (`git merge-base --is-ancestor <task-branch> <work-branch>`), that no worker or review still uses the task worktree, and that it holds no local work to preserve, including untracked or ignored files. If any check fails or cannot be confirmed, leave the worktree and branch in place and report the path and reason. Otherwise, from the work branch’s worktree, run `git worktree remove <task-worktree>` and, only if removal succeeds, `git branch -d <task-branch>`. Report any failure. Never force either operation or wait for a merge into `main` to start cleanup.

Tasks, checkpoints, and merges of a task branch into the work branch run only the tests for the code that changed. The full test suite runs once, after the full-work evidence-based review and never before it, as the final quality gate before the work branch merges into the `main` branch. Finishing implementation does not start it.

Write each named verification test as one plain function whose single run proves its requirement (see Requirements format).

**Implement hook, per task.** Record the task's starting commit before its work, commit the work, then run `uv run --project /home/kyleschuetz/evidence-based-review python /home/kyleschuetz/.agents/skills/spec-driven-development/scripts/review-readiness.py review task "<task file>#Task <n>" --candidate HEAD --task-file <task file>...` and paste its output. The task is not done until it ends with `READY`.

**Handoff hook.** Before saying work is ready for review, or starting `evidence-based-review review`, run the `review` stage with the exact level, target, candidate, and task files the review will get, and paste its output. It must end with `READY`.

## Keeping the Spec Alive

The spec is a living document, not a one-time artifact:

- **Update when decisions change** — If you discover the data model needs to change, update the spec first, then implement.
- **Update when scope changes** — Features added or cut should be reflected in the spec.
- **Check and approve every change** — A change to an approved spec is committed, passes `parallax check-spec` at the new commit, and is approved and recorded again.
- **Commit the spec** — The spec belongs in version control alongside the code.
- **Reference the spec in PRs** — Link back to the spec section that each PR implements.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "This is simple, I don't need a spec" | Simple tasks don't need *long* specs, but they still need acceptance criteria. A two-line spec is fine. |
| "I'll write the spec after I code it" | That's documentation, not specification. The spec's value is in forcing clarity *before* code. |
| "The spec will slow us down" | A 15-minute spec prevents hours of rework. Waterfall in 15 minutes beats debugging in 15 hours. |
| "Requirements will change anyway" | That's why the spec is a living document. An outdated spec is still better than no spec. |
| "The user knows what they want" | Even clear requests have implicit assumptions. The spec surfaces those assumptions. |
| "It's one big feature; splitting it is overhead" | If acceptance criteria cluster into independently testable groups, a monolithic spec forces every downstream task to reason over the whole contract. A ten-line capability map is the cheap alternative. |
| "I read the spec and task file; the format is right" | Reading is not checking. Three reviews failed at setup or mid-run on formats that looked right. Run the hook and paste its output. |
| "The test is parametrized, but the base name is the one in the spec" | The review matches the exact name to one test case. `name[param]` never matches. Write one plain function. |
| "I'll decompose during planning" | Planning slices tasks within a spec. By then the oversized artifact already exists — module boundaries and dependency direction must be decided before the spec is written, not after. |

## Red Flags

- Starting to write code without any written requirements
- Asking "should I just start building?" before clarifying what "done" means
- Implementing features not mentioned in any spec or task list
- Making architectural decisions without documenting them
- Saying a spec, task, or piece of work is done or ready for review without pasted hook output that ends with `READY`
- A commit made with `--no-verify`, or a project with no readiness pre-commit hook
- Asking for approval of a spec that `parallax check-spec` has not passed at that commit, or an approval that `parallax approve` did not record
- A statement about existing code, a tool or a measurement outside `## Facts` with no fact key, or a fact written inside a choice section without its key
- A named verification test that is parametrized, inside a test class, or skipped
- Skipping the spec because "it's obvious what to build"
- One spec whose requirements span several independently testable capabilities
- Module boundaries or build order decided implicitly during implementation because no capability map was approved up front

## Verification

Before proceeding to implementation, confirm:

- [ ] The spec covers all five core areas
- [ ] The human has reviewed and approved the spec
- [ ] Success criteria are specific and testable
- [ ] Every requirement has a stable ID and a `Verification:` line under `## Requirements` that names its tests and one test file in this project, of a type the project has a test command for, or, for a one-time change, one command
- [ ] The project's pre-commit hook is the link to `scripts/pre-commit`, and the spec and task file were committed through it
- [ ] Each requirement's text claims only what its check proves, and the approval request listed claim and check per requirement
- [ ] Every requirement is one EARS sentence, every fact has a key in `## Facts`, every other sentence outside the choice sections cites a key, an ID or a decision number, every Project Structure line has its mark, every command has a probe, and the spec has its TLA+ model
- [ ] `parallax check-spec` exited 0 at the commit the human approved
- [ ] Each approval is recorded with `parallax approve`, with the human's words exactly
- [ ] The Plan and Tasks hook output is pasted and ends with `READY`
- [ ] Boundaries (Always/Ask First/Never) are defined
- [ ] The spec is saved to a file in the repository
- [ ] If the request bundles several independently testable capabilities, a capability map (module ids, dependency direction, build order) was approved before any module spec was written
- [ ] Every module spec traces to a module id in the approved map
