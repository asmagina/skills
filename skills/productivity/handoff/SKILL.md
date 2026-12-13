---
name: handoff
description: Compact the current conversation into a handoff document for another agent to pick up.
argument-hint: "What will the next session be used for?"
---

Write a handoff document so a fresh agent can continue the work. Build it from the chat transcript file
(`~/.claude/projects/<project>/<session id>.jsonl`, every message of the chat), NEVER from your own memory of the chat:
after a compaction your memory of the early hours is a machine summary, and before it your memory favours the last hour
(2026-12-13: a handoff written from memory dropped the problems of the first two hours and put the agent's proposals first;
user: «Почему хендов пишется по памяти агента только? ... у нас же чат пишется история буквально»).
Your memory may only add what the transcript cannot hold: paths and states you checked on disk (state the check).

## Steps

1. Cut the transcript into slices: `~/.dotfiles/bin/chat-slices` (current session; prints one line per slice).
   A chat that continues an earlier handoff: also slice the session named in that handoff's `creator_session`.
2. Read every slice. Over 2 slices: one reader subagent per slice, all in one message. Each reader returns:
   - her problems: what she says is wrong, her words verbatim, time;
   - her orders, decisions with her reason, rejections, corrections, questions: verbatim, time;
   - findings: claim, number, the file or command that produced it, or "no command shown";
   - which script, arguments and output file produced each number (search the shell commands of the transcript).
   A `user:` line that starts with "This session is being continued" is the compaction summary: agent text, not her words.
3. Rank the problems yourself, from the slices: the ones she named as main or confirmed come first, in her order; a later
   message of hers wins over an earlier one. Never rank by what the agent worked on last. Never ask her to retell the tasks
   or to set the priorities, and never make the next agent ask her: the chat already holds them (user, 2026-12-13: «теперь
   агент должен сам задавать мне вопросы, чтобы я ... сама пересказывала задачи и выставляла приоритеты»).
   Use the `prioritization` skill to order the problems and her open questions: her words decide first; where she gave no
   order, ICE section 2 with Impact = how much it blocks her main problem, Confidence = how much is measured, Ease = how
   close it is to an answer. The ranking decides the order of the document, it is not written into it.
4. Write the document in this order:
   1. Per problem, in her plain words digested by you (no raw dictated quotes for the next agent to re-parse): what it is,
      a table of what was measured with the exact script, its arguments and its output file per row, then what is not known.
      One block before the problems gives the shared run command (container, code checkout, PYTHONPATH, common arguments).
   2. Her questions and orders not yet done. A done order is left out.
   No agent proposals, no plan, no ICE table of experiments, no "suggested skills": the writer's context is full, its
   proposals are worse than the next agent's, and the next agent picks its own skills and steps (user, 2026-12-13: «Вместо
   нормального суммирования ты мне записала предложение»; «Не пиши мне предложения, какие скилы юзать»).
   No general "where things are" list: each path sits in the row it belongs to (user: «Опять написала максимально общим видом»).
   Only open work goes in. No "settled" section, no list of done changes, no answered questions: what is set lives in the
   code, `decisions.md` and memory, and it does not change (user, 2026-12-13: «Зачем ты пишешь решенное моими словами? Это
   хуйня, которая уже просто выставлена и она не меняется»). A rejection that the next agent would otherwise propose again
   goes into memory, not into the handoff.
5. Audit with the `doc-fidelity` agent. Its brief names the slices as sources and asks also: is a problem she named missing
   or demoted, is an agent proposal shown as her question or decision, is a guess shown as measured. Apply every finding.

## Rules

- Save it into `<repo>/.handoffs/`. On a machine with the work vault, that path is a symlink to `<vault>/<repo-name>/.handoffs/`,
  shared by every worktree of the repo, and git ignores it. If the repo has no `.handoffs` link yet, run
  `~/.dotfiles/bin/handoffs-to-vault <repo>` first. Without a vault, use `docs/.session_logs/handoffs/`. Name the file
  `YYYY-MM-DD-<short-slug>.md`, frontmatter with `creator_session`, the date, the branch and the task.
- NEVER write it to /tmp, /var/tmp or a harness scratchpad directory: the user cannot see those paths and tmpreaper deletes them.
- Every decision states its reason: her reasoning quoted from the chat (search the slices for it, not only the sentence that
  gave the order), or "agent choice, no reason from her: copied from <source>". Never a bare "(user)", "as <run>" or
  "as <paper>" (2026-12-12: the deformable offsets' 0.1 x lr went from note to note as "as ACT37", nobody could find why).
- Prioritize the problem, not the bookkeeping. One key number per problem, with its file. Leave out run-by-run comparisons,
  run status ("still training: not checked") and which run is slightly better, unless she asked about that run
  (user, 2026-12-13: «пишешь про ACT53 от ACT54, как будто это принципиально важно»).
- Every number names its file or command. A number with no command in the chat is marked "no command shown".
- Do not duplicate content of other artifacts (specs, ADRs, commits, earlier handoffs): reference them by path, copy the reason in one line.
- Redact secrets and personal data.
- If the user passed arguments, they say what the next session focuses on: rank by them.
