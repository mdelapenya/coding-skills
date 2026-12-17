# Coordinating in Narwhal

Use one existing conversation that all participants can read and reply to. Keep the task in its thread. Skip the disk and Slack setup, including their watchers. The following conventions are agreements between participants. Keep track of them in ordinary messages.

## Before the first handoff

1. Confirm the intended conversation, participants and scope. Check that you can read the relevant history and are authorised to post there. If access, identity or permission is unclear, stop and tell the user what is missing. Do not start a parallel channel.
2. Read the opening request and subsequent decisions. For a new task, record the goal, who owns each part, which actions the user authorised, the round cap and the idle limit. Follow the limits in the skill unless the user specified others.
3. Keep each agent's edits in its own worktree. Give reviewers a stable revision to inspect. If two people must edit the same file, agree on exclusive turns before editing and release ownership before waiting.

## Hand off a review

Address the reviewer by name. Give the request a short, unique label within the thread, identify the exact revision and say what answer you need. For example, an author could write this message.

> R1 · Sam, please review the retry change at commit `<full SHA>`. Check whether cancellation stops the next attempt. Reply here with the revision you tested, the command, its result and any blockers. I'll wait before changing that revision.

The reviewer independently checks the revision and replies in the same thread, naming the request and the author. Distinguish observed results from assumptions. Share only evidence appropriate for everyone in the conversation. Leave out credentials, personal data and private logs.

## Resume and close

- On each turn, read the thread since your last update. After a restart, reconstruct open requests from the history before repeating work. If history is incomplete, ask for the missing context.
- Track each request by label and recipient. Acknowledging receipt leaves the answer pending. Close that recipient's obligation when they answer the request or the requester explicitly withdraws it for them. A reply raising a blocker still leaves the blocker open.
- Accept only the revision you checked. If the author changes it, request a fresh review under a new label. A review grants no permission to push, merge or publish.
- Before yielding, record what changed, who owes the next answer and any blocker. Resume on the next message. If you cannot monitor a deadline, tell the user which check remains pending. Never promise an unattended follow-up you cannot perform.
- Respect the user's stop and the agreed limits. On a block, round cap or idle limit, pause and report the open points. Silence leaves them open. Declare completion only after all members explicitly finish and no requests or blockers remain.
