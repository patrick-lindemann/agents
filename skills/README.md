# Skills

Skills for planning, implementing, reviewing and explaining work in the user's projects.
The concept is `specs/skills/task.md`.

## User-invoked

Only the user starts these: `/<name>` in Claude Code, `$<name>` in Codex,
`/skill:<name>` in Pi.

| Skill | What it does |
|---|---|
| `spec` | Plan work as a small, medium or big spec in `specs/`: check the code, interview, record the decisions. The size is an argument or chosen by the agent. |
| `workplan` | Optional: split an approved medium or big spec into work packages for the user to approve first. |
| `implement` | Implement an approved spec, or a stage of a big one, without asking, from its workplan or from packages it drafts itself; one review per stage, then decision prompts and a report. |
| `revise` | Turn the user's review notes on agent-written code into fixes and lasting rules. |
| `explain` | Explain an answer, spec, plan, code, research or session in plain technical English. |
| `handover` | Give the session as a prompt in the chat that a fresh agent can continue from; `file` also saves it. |
| `spike` | Try a design as a throwaway patch and measure it. |
| `release` | Prepare a release: version, changelog, checks and commit, then the release pull request or the push and tag commands. |
| `review-structure` | Strict review of the structure and practice of a codebase or folder, with proposed rules. |
| `setup` | Align a project's `AGENTS.md`, `CLAUDE.md` and tool settings with the shared rules; on a project already set up, bring them up to date. |

## Model-invoked

The user, the model or another skill starts these.

| Skill | What it does |
|---|---|
| `review-code` | Thermo-nuclear review of a code change: one reviewer for correctness and security, one for structure. |
| `review-spec` | Harsh, independent review of a spec, workplan, benchmark, report or research by one reviewer. |
| `research` | Research papers, released code and documentation, cited, with a recommendation. |
| `save` | Save the current report, review, research or discussion to a file in `specs/`, when the user asks. |

## Conventions shared by all skills

The skills run in Claude Code, Codex and Pi. They name no tool of one harness; the
tables below map their words to each harness.

- **Rules.** The rules are in `~/agents/rules/`, one folder per context:
  `shared/common.md` loads in every session, the other files when a matching file is
  read or edited: `shared/code.md` for any code, `python/common.md` for Python,
  `python/tests.md` for its tests (see "Installation"). The skills point at a rule by
  file and section and do not change the rules.
- **Files** go into the project's `specs/`, which is usually git-ignored and exists only
  in the main checkout. A skill's templates are in `~/agents/skills/<skill>/templates/`.
- **Harness words.** What a skill says, and what it is in each harness:

  | The skills say | Claude Code | Codex | Pi |
  |---|---|---|---|
  | the question tool | AskUserQuestion | none: numbered questions in text | `ask_user_question` |
  | run the skill "x" | the Skill tool | read `~/agents/skills/x/SKILL.md` and follow it | read `~/agents/skills/x/SKILL.md` and follow it |
  | start a `role` subagent | the Agent tool, `subagent_type: role` | spawn the custom agent `role` | the `subagent` tool, `agent: role` |
  | the user runs `/x` | `/x` | `$x` | `/skill:x` |

- **Models.** A subagent role names a model alias (`alias/strong`, `alias/balanced`,
  `alias/fast`) and an effort, not a
  model. By default every role runs on the session's model at its effort, so the repository
  names no model and needs no update when the models change. Pi passes
  the alias on to `pi-model-aliases`. To pin an alias on Claude or Codex on one
  machine, write the git-ignored `models.local.json` and run `install.py`:
  `{"claude": {"alias/fast": "haiku"}}`. An alias without an entry stays on the session's
  model.
- **Roles.** The skills name their subagents by role. Each role is one file in
  `~/agents/roles/` with a model, an effort and tool groups; `scripts/install.py` turns it
  into an agent definition per harness:

  | Role | Used by | Model | Effort | Tools |
  |---|---|---|---|---|
  | `reviewer-strong` | `review-code`, `review-spec`, `review-structure`, and the stage review in `implement` | `alias/strong` | high | read, search, commands, web; no edits |
  | `implementer` | `implement` | `alias/strong` | medium | all |
  | `fact-finder` | `spec`, any skill | `alias/balanced` | medium | read, search |
  | `locator` | any skill | `alias/fast` | low | read, search |
  | `paper-reader` | `research` | `alias/balanced` | medium | read, search, commands, web |
  | `code-checker` | `research` | `alias/strong` | high | read, search, commands, web |

  Codex has no tool list per agent: a role without edits is told to change no file, and
  runs in the parent's sandbox. In Pi, a role with web tools runs in the background by
  default, since only a background subagent loads the installed `pi-web-access`.
- **Without subagents.** Where a harness cannot start subagents, the coordinating agent
  does the subagent steps itself, in sequence, and its report says that the reviewers
  were not independent. Where a subagent cannot be continued, a new one is started with
  the earlier findings.
- **Invocation.** A skill starts another, model-invoked skill with "run the skill …". A
  user-invoked skill is never started this way; the skill tells the user to run it.

## Installation

On a new machine, clone the repository and run its install script once; it needs
Python 3.10 or newer:

```sh
git clone git@github.com:patrick-lindemann/agents.git ~/agents && ~/agents/scripts/install.py
```

The script installs `post-merge` and `post-rewrite` hooks in the checkout that run it
again after every pull, `git pull --rebase` included. Run it by hand after adding or removing a skill or a role, or after changing a
role or the frontmatter of a skill. The skills always go into `~/.agents/skills/`. The rest goes to each harness that is installed, that is whose
command is on `PATH` or whose config directory exists, or to those given with
`--harness claude,codex,pi`; a harness that is not installed is skipped, and its
directory is not created:

| | Claude Code | Codex | Pi |
|---|---|---|---|
| Skills | `~/.claude/skills/` | `~/.agents/skills/` | `~/.agents/skills/` |
| Roles | `~/.claude/agents/*.md` | `~/.codex/agents/*.toml` | `~/.pi/agent/agents/*.md` |
| Rules | `~/.claude/rules/agents` | hooks in `~/.codex/hooks.json` | `~/.pi/agent/extensions/agents-rules`, from `~/.claude/rules/agents` |

It also links `~/agents` to the checkout, so the skills find the rules and templates
wherever it is. Rules need no install step after an edit: every harness reads them from
the checkout.

How rules load:
- **Claude Code** loads `~/.claude/rules/` natively, subfolders included: a rule without
  `paths:` at the start of a session, one with `paths:` when a matching file is read or
  edited. Globs match the path relative to the working directory.
- **Pi** reads the same folder, and `.claude/rules/` of the project, through the
  extension `adapters/pi/extensions/rules`, as Claude Code does: the rules without `paths:` go into
  the system prompt, and the first read, write, edit or bash command on a matching file
  gets the matching rules appended to its result. Nothing is blocked and nothing is
  shown in the terminal. A write or edit that ran before its rules were loaded is checked
  against them afterwards. Pi subagents load the extension through
  `subagentOnlyExtensions` in their role file.
- **Codex** runs `adapters/codex/hooks/rules_hook.py`: `SessionStart` and `SubagentStart` give
  the rules without `paths:`; `PreToolUse` blocks the first `apply_patch` or shell
  command on a matching file and puts its rules into the context (`additionalContext`, up
  to 12,000 tokens per hook in `hooks.json`; a block reason would be cut at about 2,500).
  Run `/hooks` in Codex once to trust the hooks; until then Codex loads no rules.
- After a compaction, each harness delivers the rules again on the next match.
- Rules load only for files inside the working directory. Throwaway scripts go to a
  scratch directory outside the project (`shared/common.md`, section Shell), so they load no language
  rules.
- A shell command counts when it names the file: as an argument that exists, or, in
  Codex, as the target of `>`. A path built at run time (`$dir/a.py`), or a file a script
  writes, is not seen.

The frontmatter of `SKILL.md` is the only place for a skill's metadata. A user-invoked
skill carries `disable-model-invocation: true`, which Claude Code and Pi read, and
`metadata.short-description` is the short text of Codex's skill list. Codex reads the
invocation policy only from `agents/openai.yaml`, so `install.py` generates that file
with `policy.allow_implicit_invocation: false` for each user-invoked skill. The file is
committed, so that a fresh clone is right before the first install; commit it when the
script changes it.
