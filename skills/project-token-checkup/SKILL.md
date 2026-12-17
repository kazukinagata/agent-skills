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

1. **Project instructions and schedules** (the project settings tool): which of the step 4 rules are missing and still fit the project's situation? Does any scheduled task run more often than its job needs?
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

Do not recommend the whole list blindly. Recommend only the rules that are missing, that fit the project's current situation, and that the right session does not already have.

**4-1. Pick the candidates by situation.** Each rule below says who it is for and when it applies. Drop a rule whose condition is not true now (for example, skip the Slack rule when no chat app is connected or watched).

| Rule | For | Applies when |
| --- | --- | --- |
| Report progress on the checklist. Reply only with a result, a blocker, or a question. | threads | threads post progress replies |
| Keep MEMORY.md as an index only; write details in separate files. | threads and coordinator | MEMORY.md holds details |
| Watch the PRs you open. Do not reply on CI passes or minor comments; quietly fix and push what you can, and reply only when the user needs to decide something. | threads | threads open PRs |
| Always stop watching a PR once it is merged or closed. | threads | threads open PRs |
| When a thread's conversation has grown heavy, hand its PR watch to a new, light thread. | threads | PR-watching threads run long |
| Do not reuse a thread that has been idle for over an hour; start a new one. | coordinator | threads are reused over a long time |
| Do not watch chat apps such as Slack continuously. Pick up messages with a scheduled check at set times, and report only when there is a reply. | coordinator | a chat app is connected or watched |

**4-2. Check for overlap before proposing.** A session may already hold a rule that the project instructions lack (built-in rules, memory, its own instructions). Ask both sides, in one message each:

- ask a thread session (message one active thread) which candidate rules for "threads" it already follows;
- check the coordinator's own rules for the candidates marked "coordinator" (and, where you are the coordinator, say which ones you already follow).

Treat a rule as covered only when the session names it in substance. If a reply is missing, do not assume it is covered; mark it "unconfirmed" and keep it in the proposal. Remove the confirmed overlaps and say which ones you removed and why. A half-covered rule stays, narrowed to the missing part (for example, keep "stop watching once merged or closed" when the thread already follows "do not reply on CI passes").

Also skip any rule the project instructions already cover in substance, and check project memory for a bridging copy of the same rule (it may already be written there as a temporary stand-in).

**4-3. Write the rules.** Write them in the language the instructions already use. Label each rule by who it is for if the instructions have no such sections. Keep every existing line and only append. The user's existing rules may encode decisions you cannot see.

### 5. Report

Keep it short:

- problems found and what you fixed
- what the user should decide (connectors, settings)
- the rules you added, and the ones you left out because a session already has them, the situation does not need them, or they were already in the instructions
