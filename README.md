<img src="assets/icon.svg" width="64" height="64" alt="">

# Captains, project managers, and an Inbox for thread groups

**EXPERIMENTAL. Built on thread groups, so it does nothing unless Settings → Labs → Thread groups is on.**

Thread groups show which threads belong together. They don't show who's in charge. When one thread fans out into ten, every question from those ten lands on you, and the thread that started the work can't answer for them. Nothing tells you which thread runs the show either.

This change gives groups a chain of command. A thread can **captain** one or more groups, one thread can **manage** each project, and what actually needs you lands in one **Inbox**. Agents learn their place through the channels T3 Code already uses, with no new prompt files. There are no database migrations.

The code is on the `captains` branch in [`t3code/`](t3code), based on `v0.1.17-nightly.20261218.6418`.

<img src="assets/screenshots/sidebar.png" alt="Sidebar with the project manager seat under the Inbox, then a captain card for 2 group Captain sitting on top of its group, Pong test B, followed by loose threads." width="300">

## What you can do

- **Make a thread captain.** Drag a group onto a thread that isn't in a group, and the thread becomes its captain. Drag more groups onto it, or onto its card, to give it several. Or right-click the thread and open **Captain of ▸**, which also works for a member of the group.
- **Make a thread project manager.** Pick **Assign as project manager**, or drag the thread onto the seat under the Inbox. Only a thread in that project can take its seat.
- **Take a role away.** Pull a captain's card out of its block. Or use **Remove as captain** or **Remove as project manager** in the thread's menu.
- **Undo it.** Press Cmd+Z (Ctrl+Z on Windows) within five seconds of a drag. Undo puts back a reorder, a group join or leave, a moved captain block, or a role taken by drag. A thread that left its group to take a role goes back into it.
- **See who leads what.** A captain's card sits on top of its groups, and the card and groups read as one block. The card shows an anchor, a dot in each group's color, and `Groups · Threads`. The manager wears a crown in a warm outline.
- **Move a block.** Grab the first group's title, and the captain moves with all its groups. Drop that title on another thread to hand all of them over. Blocks can't be split by dropping something between their groups.
- **See who led what.** Hover the anchor or crown. The card lists what the thread leads now, what it led before and for how long, and how many threads it launched and messages it sent as captain. A thread that gave up its role keeps a gray mark. A thread that was captain once and manager later shows both.
- **Answer from one place.** Captains and managers post decisions, blockers, and results to review to the **Inbox** page. Search it, filter by open or done, by who posted it, by kind, and by project, then reply, pick a choice, or dismiss. A worker's question links straight to the thread that asked it.
- **Answer questions where they're asked.** When an agent asks a question, the box with its options shows in the response, at the point it asked, as well as above the composer. The chat scrolls you to it, and to each next question.
- **Ask an agent.** `t3_thread_promote` makes a thread captain of a group or project manager. Agents only promote when you ask, or when the work they lead needs it.

Nothing becomes a captain on its own. A group has one captain and a project one manager. Taking a role takes it from whoever held it, and their history keeps the record.

<img src="assets/screenshots/captain-blocks.png" alt="With group tint on: 2 group Captain leads Pong test B and Parallel pong tests in one tinted block, single group captain leads Subagent pong test in another, and Past Captain sits below as a loose thread with a gray anchor." width="320">

![Thread menu with Captain of open, listing three groups, and Assign as project manager below it](assets/screenshots/thread-menu.png)

![Role card for 2 group Captain: currently leads Pong test B, and its history lists earlier captaincies with how long each lasted](assets/screenshots/role-card.png)

## The Inbox

![Inbox page with search, the All filter, From everyone, Every kind and Sort. Two answered decisions from 2 group Captain are listed under the project.](assets/screenshots/inbox.png)

The sidebar's **Inbox** opens a page built like Issues and Pull requests. Items are grouped by project. Click one to open it in place: read the body, pick a choice or type a reply (Enter sends), dismiss it, or jump to the thread. A reply goes to the poster as a message.

- **Open** is what still needs you. **Done** keeps what you answered or dismissed, with the start of your reply.
- A poster keeps one open message: posting again updates it. Each worker question it surfaces stays its own item until answered.
- The filters live in the URL and are remembered between visits. Command palette → **Open Inbox** gets you there too.

## Questions in the chat

![A Claude question with three questions. The box with Color 1/3 and its options shows under the agent's sentence in the response, and the same box shows above the composer.](assets/screenshots/question-inline.png)

The box in the response and the one above the composer are the same box. Picking an option in either one moves both to the next question, and your answer goes back to the agent as the tool's result. If you scroll away and answer in the composer, the chat brings you back to the box.

![After answering in the composer, the chat scrolled back to the box, now on Season 3/3](assets/screenshots/question-led-back.png)

## What agents see

Every thread sees the role tools while Thread groups is on, so a thread promoted mid-session can use them right away. The handlers refuse anyone without the role and say what to do instead.

| Tool | For | What it does |
| --- | --- | --- |
| `ask_captain` | Workers in a captained group | Asks the captain instead of stopping for you. Only when blocked or when the choice affects another worker. |
| `answer_worker` | Captains | Answers a worker in one of its groups, as a message in that thread. |
| `inform_manager` | Captains | Adds a note to the manager's record: a decision, a scope change, a cross-group blocker, a group finished. Not progress. |
| `message_important_inbox` | Captains, managers | Posts to your Inbox. A captain surfaces questions from its own groups, a manager from its project. |
| `read_inbox` | Captains, managers | Lists the project's open Inbox items and whether each linked question still waits. |
| `project_status` | Managers | Each captain, its groups, how many threads work or wait on you, groups with no captain, and open Inbox items. |
| `t3_thread_promote` | Any thread | Makes a thread captain of a group or project manager. A thread whose role ended does not take it back unless you ask. |

A thread learns its role in four places T3 Code already had:

- **Session instructions** get one line: a turn that opens with a `[T3 Code: …]` line puts the thread in a team, and without that line it has no role.
- **Each turn and each steer** opens with that line, naming the groups it leads (by their current names) or the captain it works for.
- **Launch results** say where the new thread landed, and how to lead it if it landed in a group with no captain.
- **A steering note** reaches a busy thread when it gains or loses a role mid-turn.

When a worker asks a question, its captain gets a pointer to it, queued after its current run, and the pointer is withdrawn once the question is answered.

## Where launched threads go

| Who launches | Where the new threads go |
| --- | --- |
| A thread with no group | One new group per turn, so a turn's launches land together. The launcher stays outside it, ready to lead it. |
| A captain of one group | Into that group. |
| A captain of several groups | Nowhere. The result says so, and the captain moves the thread with `t3_thread_group`. |
| A regular member of a group | Into its own group. |

A group every member has left doesn't count, so a captain whose other group emptied out keeps filling the live one.

## Changes to how groups already behave

- **Dropping a group on a thread makes the thread its captain.** Dropping a thread on a group's title or between its threads still adds it to the group.
- **A captain or manager is never in a group.** Taking a role takes the thread out of its group, unpins it, and un-settles it.
- **Leads keep their own place.** Pin and Snooze are hidden for captains and managers, and group-wide pin, snooze and settle pass them by. Settle a lead directly to step it away. Auto-settle skips leads.
- **Working threads leave their group for Working**, like settled threads, and keep a chip with the group's name and color that leads back to it. The group heading shows `⟳ working · total`.
- **The group menu has no Captain list.** Captains are chosen from the thread, so the menu doesn't have to list every thread.
- **Forks, handoffs and moves don't copy a role.** A role has one holder.

![Mid-drag: 2 group Captain's card and Pong test B lift together toward the top while the other groups make room](assets/screenshots/block-drag.png)

## How it works

- **Roles are fields on the thread.** `role`, `captainOf`, `inbox` and `roleHistory` are optional fields in the thread's payload JSON, so there's no migration and old rows read fine.
- **New commands.** `thread.role.set`, `thread.captain.set`, `thread.captain.tally`, `thread.inbox.post` and `thread.inbox.resolve`. They emit the existing `thread.tags-updated` event, so older clients still decode them. An older server rejects them, and the client shows an error.
- **Thread groups off means roles rest.** Role commands are refused, no question is forwarded, and no role line is added. Nothing is deleted, so turning groups back on restores everything.
- **One holder per role.** When a thread takes a role, a reactor retires every earlier holder, including archived and settled ones, and closes their history records. Ties go to the later thread.
- **One reactor.** `CaptainQuestionReactor` forwards worker questions, withdraws pointers, steers a running thread when its role changes, and retires earlier holders. It uses the existing `message.dispatch` with `queue_after_active` and `steer_active`.
- **The Inbox stays light.** Every client gets every thread's inbox, so a resolved item keeps its title and the first 280 characters of the reply, not its body. Each thread keeps 20 resolved items.
- **Drag is one model.** The captain card renders inside its first group's heading, so the list measures them together. That heading carries the captain's other groups in the drop resolver, the sorting strategy and the collision check.
- **Undo reuses T3 Code's thread undo.** Moves and role drops register with the same Cmd+Z notice as settle, snooze and unpin.

## Not in this change

- No mobile support: mobile shows no roles, no Inbox and no seat, and its Working list loses the way back to the group. One mobile thread-list test still expects the old Working behavior.
- New copy isn't translated, and `docs/user/thread-sidebar.md` still describes the old Working behavior.
- Captains don't work across linked machines.
- A reply from the Inbox reaches the agent as a new message, not as the result of the call that asked. Questions asked with the agent's own question tool do come back as tool results.
- A captain's groups can't be reordered among themselves.
- The role evals have only been dry-run against real models.
- The agent-context budget grew: 322 bytes of instructions and 3.6 KB of tool list.
- The branch needs a rebase onto the current nightly before real use.

## Verification

- **The real app on a MacBook Air**, in a dev instance with its own home directory, driven by headless Chromium:
  - **Inbox:** two decisions posted by a captain (real Claude runs), answered, then filtered and searched.
  - **Questions:** a three-question `AskUserQuestion`, answered in the response, in the composer after scrolling away, and in the response again. Both boxes stayed in step, and the agent replied with all three answers.
  - **Dragging:** one captain block dragged above another, a captain's card used as the handle, a loose thread dropped into a group, and a heading pulled past the last group. Cmd+Z restored the exact previous order each time.
  - Every screenshot here is from those runs.
- **Reviewed by five Sonnet 5.5 subagents.** One each covered server lifecycle, MCP tools and subagents, sidebar actions, the Inbox and questions, and cross-surface gaps. The fixes above came out of that review.
- **Checks.** `vp check` on the whole workspace passes: format, lint, types and the Effect rules.
- **Tests.**
  - Sidebar: 99 (logic, drag, pointer, motion and browser).
  - Timeline: 80 logic and 89 browser tests (question box, timeline, chat view).
  - Undo: 9.
  - Server: launch placement, forks, turn start and the worker, plus the agent-context budget test with the new sizes recorded.
  - Client shell: 23.

Tests kept: the rewritten thread groups section of `linkOrigin.test.ts`, the role eval cases, and the recorded budget in `agentContextBudget.json`.

Created with Claude Opus 5.5 in Claude Code.
