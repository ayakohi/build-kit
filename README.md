# build-kit

A follow-me skill for building anything one AI coding agent can finish in a sitting or two — a skill, a script, a hook, an MCP tool, a small app, a feature or a fix. The agent sizes the job, sketches it with you, plans it on one page, builds it in checked steps with a second agent reviewing, and closes it. You always know which step you're on.

By **ayakohi and Cygnus**.

Status: in daily use in Claude Code. Written to work in any coding agent that reads skills — Codex, Antigravity, Grok Build — but untested there.

For heavy, staged work across several sessions, see its sibling [relay-kit](https://github.com/ayakohi/relay-kit).

## The flow

```
size it up ─► shape it ─► plan on one page ─► build in steps ─► close
   │             │              │                   │
 too big?     sketch +       PLAN.md with        behaviour steps: CHECK fails
 hand it to   one yes        a CHECK per step    first, build, CHECK passes,
 relay-kit                   + a review          reviewer approves, tick, commit
```

1. **Size it up.** Before touching a file, the agent says what the job is, about how many steps, and whether one builder fits. Small jobs (one step, ≤2 files, ~50 lines, nothing touching logins, money, secrets or anything public) are agreed in chat and skip the plan.
2. **Shape it.** A rough sketch first, so you can point at what's wrong. Then one message: the sketch, the goal, what's in, what's out, how we'll know it works, and every open question with a default answer. One yes starts the plan.
3. **Plan on one page.** `PLAN.md` from the template: steps, each with a CHECK — a command that fails until that step works. The reviewer reads the plan before any building.
4. **Build in steps.** Before each step, a drift check: the agent re-reads the goal and the plan's decisions from the file, not from memory, and stops if the step no longer serves the goal. Then each step: when it adds behaviour, watch its CHECK fail first; build, run the CHECK and tests, then the reviewer reads the diff. Findings come back as **Blocking** (wrong in normal use, breaks the plan, loses data, security hole) or **Noted** (everything else, kept for later). A fix round shows the reviewer only its own Blocking findings and the fixes made since, so reviews end instead of growing.
5. **Close.** Every check once more, a plain-words list of what's left for later, an optional log entry, a commit.

**Brakes.** If steps keep getting added, the later-list keeps growing, or the agent's context is ~70% used, it stops at a green step and asks: fresh session, or hand it to a heavier workflow?

## What it needs

| Part | Needed? | What it is |
|---|---|---|
| **Reviewer** | yes | A second agent that reads the plan and diffs without having written them — a sub-agent, or a command-line agent such as Codex CLI or Gemini CLI. One from a different company than the builder sees the most. If you have none, the agent proposes one, and does a labelled self-review until it exists. |
| **git** | yes | Each step is staged, reviewed and committed on its own. |
| **Worker** | optional | A sub-agent on a smaller model for mechanical edits and one-off commands. Saves the builder's context on long jobs. |
| **Reader** | optional | A read-only sub-agent on the smallest model for finding where things live and summarising long files. |
| **Your coding rules** | optional | CLAUDE.md, AGENTS.md or a coding-guidelines skill. The builder follows whatever you already keep. |
| **A log or memory** | optional | A worklog, notes file or memory tool. Without one, the finished `PLAN.md` is the record. |

## Install

Copy `skill/build-kit/` into your agent's skills folder — eg. `~/.claude/skills/build-kit/` for Claude Code. Then say "let's build …" and it loads.

## Credit

Designed and written by ayakohi and Cygnus. Sharpened by reading [superpowers](https://github.com/obra/superpowers), [spec-kit](https://github.com/github/spec-kit), Harper Reed's write-up of his LLM codegen workflow, and House of Solance's [Ajeg](https://github.com/SolanceLab/ajeg-build), whose Blocking-versus-Noted review and fixes-only review rounds build-kit borrows.
