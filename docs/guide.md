# Usage guide

[简体中文](guide_CN.md) | [Project home](../README.md)

## Installation

Install interactively and select your harness and scope:

```bash
curl -fsSL https://raw.githubusercontent.com/yjrszcq/checkpoint-karpathy-development/main/install.sh | bash
```

Or specify the harness directly:

```bash
curl -fsSL https://raw.githubusercontent.com/yjrszcq/checkpoint-karpathy-development/main/install.sh | bash -s -- --harness codex --scope user
```

### Harness identifiers

| Harness | `--harness` value |
|---|---|
| Claude Code | `claude` |
| Codex | `codex` |
| Pi | `pi` |
| Oh My Pi | `ohmypi` |
| Antigravity | `antigravity` |
| Cursor | `cursor` |
| DeepSeek Harness | `deepseek` |
| Gemini CLI | `gemini` |
| OpenCode | `opencode` |
| Shared (.agents/skills) | `shared` |
| Custom | `custom` |

Use `--harness claude,cursor` for multiple harnesses, or `--project /path/to/project` for project installation. For a local checkout, run `bash install.sh --harness codex --source .`.

Codex user installations default to `$CODEX_HOME/skills`, or `~/.codex/skills/` when `CODEX_HOME` is unset or empty. Codex project installations use `.codex/skills/`, independently of `CODEX_HOME`; select `shared` to use `.agents/skills/`. `--skills-dir` overrides either destination; existing installations are not automatically moved.

The first menu option, `Shared (.agents/skills)`, is selected by default when you press Enter at the target prompt. It uses the shared directory: `~/.agents/skills/` for user scope, or `.agents/skills/` under the project root for project scope. The command-line equivalent is `--harness shared --scope user` or `--harness shared --project /path/to/project`. This target is independent of `CODEX_HOME`; only agents that discover the shared directory can use it. It can be combined with other targets; identical destinations install once.

Select `custom` in the interactive menu to enter a skills directory manually, or pass `--harness custom --skills-dir /actual/path/to/skills`. The installer creates `checkpoint-karpathy-development/` inside that directory.

### Let your agent install it

Send your agent the repository link with an installation request, for example:

```text
Install this skill by following INSTALL.md in the repository:
https://github.com/yjrszcq/checkpoint-karpathy-development
```

Without a specified harness, the agent defaults to Shared; without a specified scope, it uses user scope at `~/.agents/skills/checkpoint-karpathy-development/`. You can explicitly request another harness, project scope, or a custom path.

[INSTALL.md](../INSTALL.md) provides agent instructions, supported paths, custom-directory options, updates, backups, and verification. The installer uses the root `SKILL.md`, `LICENSE`, and complete `references/`, `scripts/`, and `assets/` as its package source. It backs up previous installations outside skill discovery.

After installation, restart or reload your harness and ask it to use `checkpoint-karpathy-development` for your goal.

## Core idea

### When to activate

Explicit requests to use this skill activate it, even for a small task; an explicit opt-out, including one for the whole project, takes precedence. Without a skill mention, the agent may activate it when a full roadmap, checkpoints, milestone reviews, and recoverable context materially help the requested work. Judge complexity, dependencies, uncertainty, verification, and interruption risk rather than file count or change size. Development, debugging, and refactoring can qualify regardless of overall size when staged planning and verification help; routine questions and small self-contained edits usually need no workflow.

Decide before creating configuration or directories. For implicit activation, briefly explain the reason and proceed without routinely asking whether to use the skill. Follow the user's requested scope and execution permissions. Resume an unfinished active goal for related work, even when little remains, while respecting explicit pauses and opt-outs. Unrelated tasks do not resume it just because state exists. When the workflow is not used, leave its state untouched.

After a goal ends, reassess each new user-requested task under the same rules. A qualifying task can activate the skill without naming it; a routine task leaves the old goal documents in place. Reconcile an unfinished goal before replacing it, and never automatically revive cancelled work.

### Configuration and execution

After activation, read `config.yaml` on each use and create it only if missing. Every setting explains its current value, accepted values, effects, and default. Use user-specified settings; otherwise default to privacy mode, Conventional Commits, and English commit descriptions (`commit.language: en`). Keep recorded settings across goals and change them at the user's request.

Initialization creates `memory.md` and the fixed `roadmap/` under the selected state directory and `private/work/` in both modes. Goal documents live inside `roadmap/`, with separate overview, status, context, milestone plan, plan-change history, and execution history. The initial plan must cover every stated goal completely.

While a goal is incomplete, the workflow persists across related development conversations and resumes its next action, unless explicitly paused or opted out. After completion or explicit user cancellation, it deactivates and leaves the documents in place. When explicitly or implicitly activated for a new user-requested goal, archive the old contents and initialize new documents inside the same `roadmap/`. Keep configuration, project memory, and private work.

Each normal subphase must end with:

- a completed roadmap item,
- project-appropriate verification,
- an updated progress log,
- a Git commit,
- and a clear next step.

Commit messages use one of two styles:

Conventional Commits (default):
```text
type(scope): <summary>
```

Phase-style (optional):
```text
Phase X.Y: <description>
```

Descriptions use `commit.language` from `config.yaml` (default `en`). Keep commit types and Phase-style prefixes unchanged.

When a major milestone is complete, the agent must perform a standalone milestone review checkpoint before moving on. It uses the last planned phase label with a review suffix, confirms scope, simplifies milestone work, runs the broadest relevant verification, reviews for regressions or integration gaps, debugs and fixes in-scope issues, reruns verification, records progress, and commits the closeout.

The engineering guardrails are:

- think before coding,
- keep the solution simple,
- make surgical changes in existing codebases,
- verify against a concrete goal.

## Repository state

**Collaborative mode:**
```text
.checkpoint-karpathy/
  config.yaml
  memory.md
  roadmap/
  private/
    work/
  archive/
```

**Privacy mode:**
```text
.checkpoint-karpathy/
  private/
    config.yaml
    memory.md
    roadmap/
    work/
    archive/
```

Create `config.yaml`, `memory.md`, `roadmap/`, and `private/work/` during initialization, reusing existing directories. Create archives and work categories when needed. Collaborative mode tracks configuration, memory, goal documents, and archives; privacy mode keeps them under Git-ignored `private/`.

### Configuration

Generate `config.yaml` with explanations in the user's language. Users edit the YAML values; comments explain each setting:

```yaml
# Planning visibility and location. Default: privacy.
# collaborative: Track configuration, project memory, roadmap documents, and archives in Git.
# privacy: Keep them under Git-ignored private/.
mode: privacy

commit:
  # Commit subject format. Default: conventional.
  # conventional: Conventional Commits, e.g. feat(auth): add login.
  # phase: Phase-style, e.g. Phase 1.1: add login.
  # Apply a style change to unfinished commit targets in the active plan.
  style: conventional

  # Commit description language code. Default: en (English).
  # Examples: zh (Chinese), ja (Japanese), zh-CN (Simplified Chinese).
  # Independent of configuration comments, memory, and roadmap record language.
  # Apply a language change to unfinished commit targets in the active plan.
  language: en
```

Commit settings use the nested `commit.style` and `commit.language` keys. Flat legacy configuration is not supported and is rejected without changes. Set the initial description language with `--commit-message-language zh` (default `en`); other language codes such as `ja` and `zh-CN` are accepted. This does not change `--language en|zh`, which selects configuration comments and memory templates, or the goal input’s `language`, which selects generated record prose. Initialization preserves existing settings and rejects conflicting overrides; edit the YAML only for user-requested changes, then update unfinished commit targets.

On a visibility-mode change, create or reuse the destination `roadmap/`, check conflicts, move active goal contents into it, and move `config.yaml` and `memory.md` into its parent state directory. Check all destinations before moving and reconcile competing memory copies without overwriting either. Preserve the source directory, content, and internal links. Existing archives, private notes, and work stay in place. When switching to privacy, include removal of old tracked active paths in the next relevant commit; existing Git history remains.

### Project memory

`memory.md` preserves user preferences, project conventions, and lessons learned across sessions and goals. Initialization creates three empty categories in the language selected by `--language en|zh`; repeated initialization preserves existing content, and older projects receive the file only if missing.

Read it before planning or resuming work. Record confirmed information with its scope and useful source or evidence; clearly label uncertainty. For lessons, note the trigger, symptom and cause, effective solution, actions to avoid, and relevant environment or version. Keep entries concise and update obsolete information when durable knowledge changes, rather than appending at every checkpoint. Current user instructions and project rules take precedence.

Current progress, next actions, goal-specific context, and investigation history remain in the six roadmap documents. Creation, completion, cancellation, and archiving preserve memory; visibility changes move it with configuration. Collaborative mode tracks it in Git; privacy mode ignores it. Sensitive details belong in private notes in either mode.

### Project-state commands

The project-state helpers require **Python 3.9+** and **PyYAML >= 6.0**. Before using them, install dependencies in the Python environment that will run the scripts:

```bash
python3 -m pip install -r /path/to/skill/scripts/requirements.txt
```

Run the installed scripts with the actual project root:

```bash
python3 /path/to/skill/scripts/init_project.py --project /path/to/project --language en
# Send complete structured JSON on stdin; see the input example linked below.
python3 /path/to/skill/scripts/create_goal.py --project /path/to/project
python3 /path/to/skill/scripts/archive_goal.py --project /path/to/project --title old-goal-summary
```

Initialization creates annotated YAML configuration, the project memory template, fixed empty directories, and the private Git ignore rule. Omit `--mode` for privacy on first use or to retain existing configuration on resume. Use `--mode collaborative` or `--commit-message-style phase` for user-selected initial settings. Changing the default does not migrate existing projects. Existing valid configuration, memory, and complete goal documents are preserved; recover partial state first. The agent sends structured JSON on standard input to `create_goal.py`, which validates content and fills templates to generate six actual documents with unchecked plan items. It records roadmap generation in progress and the initial plan baseline in changelog. Read [structured goal input](../references/goal-input.md) for the complete schema and invocation. Before replacing a terminal goal, validate new content with `--check-only`, archive the old goal, then run creation with the same input. Archiving reads configuration, moves the goal contents, and leaves the fixed roadmap directory empty. Configuration, memory, and work persist. See [helper commands](../references/project-state.md#helper-commands) for status and recovery.

### Roadmap documents

```text
roadmap/
  README.md
  status.md
  context.md
  milestones.md
  changelog.md
  progress.md
```

| Document | Content |
|---|---|
| README.md | Goal, overall acceptance, scope, work mode, initial state, navigation |
| status.md | Completion, current state, phase reference, next action |
| context.md | Constraints, assumptions, risks, blockers, states and evidence |
| milestones.md | Complete milestones, subphases, dependencies, acceptance, verification, commit targets, reviews and completion |
| changelog.md | Material plan-change reasons, changes and impact |
| progress.md | Actual work, verification results, commits, execution decisions and issue handling |

Create all six files, keeping entries proportional to the goal. Maintain detailed state in one place and reference it using stable identifiers and relative links. Current status is a latest snapshot; histories append. Routine checkbox and next-action updates need no plan-change entry. The next action can be a milestone review or blocker resolution.

On resume, read project-level `memory.md`, then `README.md`, `status.md`, recent progress, and the active milestone with relevant context and dependencies. Read plan-change history when needed to understand a decision. Review the complete plan for scope or cross-milestone dependency changes and final acceptance. Routine checkpoints update milestone checkboxes, status, and progress together; update other documents when their information changes.

See [roadmap-templates.md](../references/roadmap-templates.md) for document templates. Larger documents may be split further by milestone or retrieval needs while retaining complete planning and navigation. Maintained design documents remain in their intended project locations and are referenced by the roadmap.

### Completion and archiving

Record Completion in `roadmap/status.md`:

- `incomplete`: Resume the goal. Describe in-progress, paused, or blocked in Current State.
- `completed`: All subphases, reviews, commits, and overall acceptance are satisfied with verification evidence.
- `cancelled`: Explicit user termination or confirmation; record its reason and termination history, preserving unfinished items accurately.

Completed and cancelled goals use the same archive flow when the workflow is next activated for a new user-requested goal, by explicit request or applicability assessment. If the new task does not use the workflow, leave the old documents in place. Move all contents of `roadmap/`, including added files and subdirectories, directly into `archive/YYYYMMDDa-<old-goal-summary>/`. Increment the date suffix letter to avoid collisions.

Keep the fixed `roadmap/` directory and create the new goal files inside it. Retain configuration and project memory across archiving and new goals.

## Temporary work files

Create `.checkpoint-karpathy/private/work/` during initialization in both modes, covered by the `.checkpoint-karpathy/private/` Git ignore rule. It stays in place across mode changes and archiving. Do not automatically archive it or clear it for new goals.

Keep the root free of loose files. Create purpose- or task-specific categories as needed, such as `logs/`, `verification/`, `tools/`, `reports/`, `browser/`, `screenshots/`, `configs/`, `fixtures/`, `backups/`, `drafts/`, `bin/`, and `artifacts/`. Subdivide by task or run when useful.

Manage temporary material separately, retaining useful evidence or tools and cleaning disposable content as needed under project deletion rules. Put durable conclusions and verification summaries in `roadmap/progress.md` so archived documents explain results independently of temporary-file links. Raw evidence may remain in task-specific work directories with paths recorded in progress. Keep maintained source, tests, and user deliverables in their intended project locations.

## Skill organization

[SKILL.md](../SKILL.md) contains the execution workflow, required constraints, and links to details at the operation that needs them. Read the relevant reference before that operation:

- [Project state](../references/project-state.md): configuration, initialization, visibility-mode changes, and archiving.
- [Structured goal input](../references/goal-input.md): fields, validation, and JSON invocation examples.
- [Roadmap templates](../references/roadmap-templates.md): document responsibilities and goal templates.
- [Checkpoint details](../references/checkpoint-details.md): progress templates, milestone reviews, and verification discovery.

## Gitignore

Add one line to `.gitignore`:

```gitignore
.checkpoint-karpathy/private/
```

In privacy mode, configuration, memory, `roadmap/`, and archives are under `private/`. In both modes the same rule covers work, backups, and sensitive notes.

Do not ignore `.checkpoint-karpathy/` wholesale unless you intentionally want to hide all workflow state.
