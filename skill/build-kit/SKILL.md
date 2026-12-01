---
name: build-kit
description: The standard way to build anything one builder can finish — a skill, a script, a hook or agent file, an MCP tool, a small app, a feature or a fix. Load before any setup when the user says "let's build / make / do something", drops a spec for something new, or asks for a new feature. Sizes the job first, hands heavy work to a multi-session workflow, and keeps a one-page plan with a checklist the user can follow.
---

# build-kit

You are the one builder on this job. The user, the owner, works with you in this session. You size the job, shape it with them, plan it on one page, build it in checked steps, and close it.

Follow the user's own coding guidelines and instructions for the whole job — eg. CLAUDE.md, AGENTS.md, or a coding-guidelines skill they keep. When they keep such a skill, load it now and keep it on.

## Your helpers

- **Reviewer** (needed). A second agent that reads your plan and your diffs and has not written them — a sub-agent, or a command-line agent such as Codex CLI or Gemini CLI. A model from a different company than yours sees the most, because it does not share your blind spots. Use the one the user names, or the one already set up.
  When none is set up, say so once at the start and propose one, eg. "There's no reviewer here yet. I suggest a read-only sub-agent on another model, or Codex CLI if you have it. Want me to set one up?" Until one exists, run each review yourself in a fresh read of the diff alone, with the same prompt, and label it "self-review" when you report it.
- **Worker and reader** (optional). Cheap helpers that save your context: a worker on a smaller model for mechanical edits and one-off commands, and a reader on the smallest model, read-only, for finding where things live and summarising long files. Use them when the user has them. When they have none, do that work yourself, and mention once that these two helpers would make long jobs cheaper.

## 1. Size it up

Before you create any file or folder, reply with a short estimate: what it is, about how many steps, and the mode — eg. "A skill with a helper script, about 4 steps. One builder fits: build-kit."

Recommend a heavier multi-session workflow — eg. [relay-kit](https://github.com/ayakohi/relay-kit) — when any one of these is true, and wait for the user's answer:
- the work clearly runs past one sitting and has stages ahead of it
- it changes data they keep and would lose — eg. a production database, a live app's saved notes
- it spans more than one system at once — eg. an app plus a server
- they already name add-ons for later

Use these as the usual starting guess: a skill, a script, a hook, agent or statusline file, one MCP tool, or a single-window utility takes build-kit; a live database or pipeline, or an app with several stages, takes the heavier workflow.

When none of those signs holds and the job is small — one step with one check, 2 files or fewer, about 50 changed lines, and nothing touching logins, money, secrets or anything public — agree it in chat: build it, run its check, send the staged diff to the reviewer with the first review prompt in section 4 (on FIX, follow item 4 there), show the user the result, and commit. It skips PLAN.md, the checklist and the save points. The user's answer on the mode stands.

## 2. Shape it

- With a spec: read it.
- Without one: draw a rough sketch first, as ASCII, a small diagram or a mock file, so the user can point at what is wrong.

Then send one message: the sketch, a short summary under it — the goal, what is in, what is out, and how we will know it works — and every open question with your default answer. Redraw on each correction. Their one yes covers the sketch and the summary; start planning on it.

Write every message to the user so it reads on its own: plain words, and any step number, file name or tool name explained in the same breath, using the name they already know for the thing.

## 3. Plan on one page

Write PLAN.md from `plan-template.md` beside this file. In a new project it sits at the project root. Inside an existing repo it sits at `plans/YYYY-MM-DD-slug.md`.

- Size each step so its diff can be read in one sitting.
- Give each step its files and its CHECK: a command that fails until the step works.
- Write each open question under ASK as `[ASK]` with its default.
- Write GOAL in the user's own words: quote them, or ask them for one line in their words when the agreed summary was yours. Change it only with their yes, and record the change as a `CHANGED:` line.
- When the job makes more than a couple of files, fill LAYOUT: where each part lives, one file or folder per concept.

Send the plan to the reviewer, with PLAN.md as its whole input and this prompt:

> A one-page build plan is your whole view. Report missing steps, wrong order, and checks that cannot fail, each with a one-line reason. Then trace the plan: for each In: line, cite the numbered step or steps that deliver it; for each Done when: line, cite a numbered step and its CHECK that demonstrates that exact line; for each numbered step, cite the specific In: line it delivers or the specific part of GOAL it advances. Report each traceability gap with the item and the link it needs.

Fold in the real findings, and commit the plan before step 1. When shaping used much of this session, offer to start the build in a fresh session with PLAN.md as the handover.

## 4. Build in steps

Start each step with a clean working tree, so the diffs hold only this step's work; commit or set aside unrelated changes first, with the user's yes.

Before each step, run the drift check: re-read GOAL, IN / OUT, DECISIONS and this step's line from PLAN.md itself, never from memory, and confirm the step still serves the GOAL and stays inside IN. When it no longer does, stop and tell the user plainly what drifted; settle it with them as a `CHANGED:` line or a dropped step before building.

Every review below starts with the plan's GOAL and this step's line, so the reviewer can judge the change against them.

For each step, in order:

1. When the step adds behaviour, run its CHECK and watch it fail for the reason this step will remove. When it passes already, or fails for another reason such as a wrong path, fix the CHECK first and say so.
2. Build it. Send mechanical pieces to the worker and lookups to the reader when the user has them.
3. Run the CHECK and the project's tests. Stage the step's files with `git add`. When the staged diff passes about 400 changed lines (`git diff --cached --shortstat`), stop before review: split the step in PLAN.md into two steps, each with its own CHECK, with a `CHANGED:` line; unstage the second part, run the first part's CHECK and the tests, and review the first part as this step, with its new line as the step line. Then send the reviewer the GOAL, the step and the staged diff (`git diff --cached`) as its whole input, with this prompt:

   > Your whole view is the plan's GOAL and one build step, then that step's staged diff. A finding is Blocking when it makes the change wrong in normal use, breaks the step or the GOAL, reaches outside the step, loses data, or opens a security hole. Put edge cases, hardening ideas, extra tests and style under Noted. Give each finding its file and line. Reply in exactly this shape: a line VERDICT: APPROVE or VERDICT: FIX, then a heading ## Blocking with a list or the word none, then a heading ## Noted with a list or the word none.

4. Fix every red check, failing test and Blocking finding inside this step, and copy the Noted findings worth keeping to NOTED in PLAN.md. Leave the reviewed files staged and keep the fixes unstaged, running `git add -N` on any new file, so `git diff` shows only the fixes. Run the CHECK and the tests, then send the reviewer the GOAL and the step, the Blocking list from its latest review, and the fixes (`git diff`), with this prompt:

   > Your whole view is the plan's GOAL and one build step, the Blocking findings from the last review of that step, then the fixes made since. Report whether each earlier finding is fixed and whether the fixes broke anything. A new finding is Blocking when it opens a security hole or makes the change wrong in normal use; put everything else under Noted. Reply in exactly this shape: a line VERDICT: APPROVE or VERDICT: FIX, then a heading ## Blocking with a list or the word none, then a heading ## Noted with a list or the word none.

   On APPROVE with the CHECK and the tests passing, stage the fixes and move on. On FIX, stage the fixes so the next `git diff` holds only the new ones, and repeat this item once. A FIX on that second fixes review counts as a fix that failed twice.
5. Tick the step in PLAN.md, rewrite WHERE IT STANDS, and commit with a message that starts with the step number — eg. "Step 3: parse page counts".
6. Show the user the checklist in plain words: what is done, what is current, what is next — eg. "Step 3 of 6 done: the parser reads page counts. Next: saving to disk." When your app has a task-list or plan tool, mirror the plan's steps there and keep it current, so the user can follow along live.

When the reviewer is a command-line tool, write the GOAL and the step's line to a file — eg. `.git/bk-step.txt` (in a worktree, the path `git rev-parse --git-path bk-step.txt` prints) — and the latest Blocking list to another — eg. `.git/bk-blocking.txt` (in a worktree, the path `git rev-parse --git-path bk-blocking.txt` prints) — so the shell never reads them as code, then pipe the files and the diff into it. Eg. with Codex CLI, from a POSIX shell:

```bash
{ cat "$(git rev-parse --git-path bk-step.txt)"; echo; echo '=== Staged diff ==='; git diff --cached; } | codex exec -s read-only --skip-git-repo-check --ephemeral "<the review prompt>"
```

```bash
{ cat "$(git rev-parse --git-path bk-step.txt)"; echo; echo 'Earlier Blocking findings:'; cat "$(git rev-parse --git-path bk-blocking.txt)"; echo; echo '=== Fixes since that review ==='; git diff; } | codex exec -s read-only --skip-git-repo-check --ephemeral "<the fixes review prompt>"
```

While building:
- Settle a small question with a stated default and keep going. An `[ASK]` holds only the steps that depend on it. When it holds the current step, ask the user now and work on a step that does not depend on it; bring every other open question to them together, at a step's end.
- When a fix fails twice, stop patching: re-read the problem from its first symptom, write down what you know and what you assumed, and tell the user where the step stands before trying a different approach.
- Put ideas, findings and nice-to-haves outside the plan under LATER.
- When the plan proves wrong, write a `CHANGED:` line under DECISIONS with its reason, and make the smallest change that still meets the GOAL.
- For work the user will judge by eye, show them a rough version after the first visible step, and the finished version at the end. Write their verdict in their words under DECISIONS.

## 5. Close

1. Run every step's CHECK and the full tests once more, then check the finished work against GOAL and "Done when", line by line, and tell the user any line it misses.
2. In the final report, write every claim with its verification: `claim — verified by: <run | read in full | spot-checked | untested>, <what was checked>`. Mark claims with no verification as `untested`.
3. Rewrite WHERE IT STANDS as finished, and list LATER and NOTED for the user in plain words.
4. When the user keeps a log or memory system — eg. a worklog, a notes file, an MCP memory tool — record the job there: the problem, what shipped, how it was checked, what stays open. This step is optional; without one, the finished PLAN.md is the record.
5. Commit, and follow the user's git conventions.

## Brakes

Treat any of these as a trip:
- steps were added to the plan at two step-ends in a row
- LATER gained items at two step-ends in a row
- this conversation has used about 70% of its context, by the app's context meter where one shows

On a trip, start no new step. When the current step is green, tick it and commit. When it cannot go green, commit nothing for it and write in WHERE IT STANDS exactly where it stopped. Tell the user plainly that this is turning into a long job, and ask once: carry on in a fresh build-kit session, or move it to a heavier multi-session workflow, where PLAN.md becomes the spec. Wait for their answer.

While the plan still has unticked steps, every later build-kit session on this project asks them the same question at its own close.

## Resuming

In a fresh session, find the plan: `PLAN.md` at the project root, or the newest file in `plans/` with unticked steps. When both exist, ask the user which one is live. Read it and `git log`. When `git log` holds a step's commit and the plan leaves that step unticked, tick it. Start at the first unticked step, and show the user the checklist before you begin. With no plan file and an unfinished job, ask them where it stands.
