---
name: project-token-checkup
description: Diagnose token usage in a Claude project (the coordinator plus its threads), fix what can be fixed safely, and add missing usage rules to the project instructions. Use when the user asks to check, audit, or reduce token usage, cost, or usage limits in a Claude project, or says the project feels expensive or burns through limits.
license: MIT
---

# Project token checkup

## How a project spends tokens

Use these mechanics to judge what is wasteful. Exact costs depend on the environment and change over time, so reason from the mechanics, not from fixed numbers.

- Every session pays a fixed startup cost: the tool, connector, and skill definitions it loads. More connectors and tools mean a higher cost on every wake.
- Idle and resolved threads cost nothing until something wakes them. Many old threads do not make each wake more expensive.
- A thread rereads its whole conversation each time it wakes. After a long pause (about an hour) the prompt cache expires and the reread costs much more. Long-lived threads get more expensive with every wake.
- Each reply a thread posts also wakes the coordinator, which pays its own startup cost. Checklist updates do not wake it. Chatty threads roughly double their cost.
- A thread watching a PR wakes on every CI run, review, and comment, and every reply it posts then wakes the coordinator too.
- Memory: every session reads the memory index (MEMORY.md), not the other files. A bloated index taxes every wake.
- Automatic compaction only kicks in near the context limit, so a long thread stays expensive until then.
- Sessions can be woken by schedules, one-off timers, URL watches, and PR subscriptions. Chat apps such as Slack usually have no event trigger, so a scheduled check is the way to pick up their messages.

## Steps

### 1. Diagnose

Read the following and mark each item "OK" or "needs action".

1. **Project instructions and schedules** (the project settings tool): do the instructions contain the standard rules in step 4? Does any scheduled task run more often than its job needs?
2. **Threads** (list threads, including their pull requests):
   - threads reused for a long time, with long conversations
   - threads still watching PRs that are merged or closed
   - threads that post progress replies instead of using a checklist (read a few to check)
3. **Memory**: the size of MEMORY.md, and whether details are written in the index instead of in separate files.
4. **Monitoring**:
   - PR watches left on threads whose conversations have grown heavy
   - PR-watching threads that reply on every CI pass or minor comment
   - chat apps watched continuously instead of by a scheduled check; scheduled checks that run too often or report even when nothing new arrived
5. **Connectors**: connectors that go unused, or that duplicate each other (for example, the same service connected twice under different names or environments).

### 2. Fix what you safely can

- Resolve threads whose work is done. Leave any thread that is still waiting on a review, an answer, or a merge.
- Ask threads with unneeded PR watches to unsubscribe.
- For heavy threads that watch a PR, suggest handing the watch to a new, light thread.
- If MEMORY.md is long, move the details into separate files and keep only pointers in the index. Do not delete other lines.
- For threads reused over a long time, suggest continuing the work in a new thread.

### 3. Leave to the user

Removing connectors and changing project settings affect everything in the project. Propose them with a reason; do not do them yourself.

### 4. Add missing rules to the project instructions

Standard rules:

- Report progress on the checklist. Reply only with a result, a blocker, or a question.
- Do not reuse a thread that has been idle for over an hour; start a new one.
- Keep MEMORY.md as an index only; write details in separate files.
- Watch the PRs you open. Do not reply on CI passes or minor comments; quietly fix and push what you can, and reply only when the user needs to decide something.
- Always stop watching a PR once it is merged or closed.
- When a thread's conversation has grown heavy, hand its PR watch to a new, light thread.
- Do not watch chat apps such as Slack continuously. Pick up messages with a scheduled check at set times, and report only when there is a reply.

Write the rules in the language the instructions already use. Skip any rule they already cover in substance. When adding, keep every existing line and only append. The user's existing rules may encode decisions you cannot see.

### 5. Report

Keep it short:

- problems found and what you fixed
- what the user should decide (connectors, settings)
- the rules you added
