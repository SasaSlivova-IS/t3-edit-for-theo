<img src="assets/icon.svg" width="64" height="64" alt="">

# Captains, project managers, and a Needs you list for thread groups

**EXPERIMENTAL. Built on thread groups, so it does nothing unless Settings → Labs → Thread groups is on.**

Thread groups show which threads belong together. They don't show who's in charge. When one thread fans out into ten, every question from those ten lands on you, and the thread that started the work can't answer for them. Nothing tells you which thread runs the show either.

This change gives groups a chain of command. A thread can **captain** one or more groups, one thread can **manage** each project, and every thread that waits on you is listed at the top of the sidebar under **Needs you**. Agents learn their place through the channels T3 Code already uses, with no new prompt files. There are no database migrations.

The code is on the `captains` branch in [`t3code/`](t3code), based on `v0.1.17-nightly.20261219.6451`.

<img src="assets/screenshots/sidebar.png" alt="Sidebar: Needs you at the top, split into Project manager, Captains and Workers, then the project manager seat, then two captains on top of their groups." width="300">

## What you can do

- **Make a thread captain.** Drag a group onto a thread that isn't in a group, and the thread becomes its captain. Drag more groups onto it, or onto its card, to give it several. Or right-click the thread and open **Captain of ▸**, which also works for a member of the group.
- **Make a thread project manager.** Pick **Assign as project manager**, or drag the thread onto its seat above the thread list. Only a thread in that project can take its seat.
- **Take a role away.** Pull a captain's card out of its block. Or use **Remove as captain** or **Remove as project manager** in the thread's menu. A captain also stops being one once every thread in the groups it leads is settled; settling or unsettling later doesn't bring the role back.
- **Turn roles off.** Settings → Labs → Thread groups → **Captains and project managers**. Off makes every captain and manager an ordinary thread and stops anything from taking a role. Turning it back on brings none of them back.

  <img src="assets/screenshots/labs.png" alt="Settings, Labs: Thread groups switched on, and nested under it, Captains and project managers switched on" width="620">
- **Undo it.** Press Cmd+Z (Ctrl+Z on Windows) within five seconds of a drag. Undo puts back a reorder, a group join or leave, a moved captain block, or a role taken by drag. A thread that left its group to take a role goes back into it.
- **See who leads what.** A captain's card sits on top of its groups, and the card and groups read as one block. The card shows an anchor, a dot in each group's color, and `Groups · Threads`. The manager wears a crown in a warm outline.
- **Move a block.** Grab the first group's title, and the captain moves with all its groups. Drop that title on another thread to hand all of them over. Blocks can't be split by dropping something between their groups.
- **See who led what.** Hover the anchor or crown. The card lists what the thread leads now, what it led before and for how long, and how many threads it launched and messages it sent as captain. A thread that gave up its role keeps a gray mark. A thread that was captain once and manager later shows both.
- **See what needs you.** **Needs you** at the top of the sidebar lists every thread that asks you something (a question or an approval) and every reply an agent chose to report to you. A question row opens the thread; a report row opens the reply it reported. Cmd+Shift+U (Ctrl+Shift+U) jumps to the next one.
- **Answer questions where they're asked.** When an agent asks a question, the box with its options shows in the response, at the point it asked, as well as above the composer. The chat scrolls you to it, and to each next question.
- **Ask an agent.** `t3_thread_promote` makes a thread captain of a group or project manager. Agents only promote when you ask, or when the work they lead needs it.

Nothing becomes a captain on its own. A group has one captain and a project one manager. Taking a role takes it from whoever held it, and their history keeps the record.

<img src="assets/screenshots/captain-blocks.png" alt="The manager seat with Acme web manager in a warm outline, then Lead the checkout redesign with an anchor, leading Page speed and Checkout flow as one block." width="300">

<img src="assets/screenshots/thread-menu.png" alt="Thread menu with Captain of open, listing Checkout flow and Page speed, and Assign as project manager below it" width="500">

<img src="assets/screenshots/role-card.png" alt="Role card for Lead the checkout redesign: currently leads Checkout flow and Page speed, with its history and how many threads it launched and messages it sent" width="340">

## Needs you

**Needs you** sits at the top of the sidebar whenever something waits on you, with a count. It lists two kinds of rows:

- **Asks** fill by themselves: every thread with an open question box (A, B, C, D…) or an approval. A row leaves the list once you answer.
- **Reports** follow a rule you set in **Settings → Threads → Agent reports**: Off (the default), Finished work, Finished work and blockers, or Custom with your own words. Each project can override it. Agents read the rule at the start of each turn, and when their final reply fits it they call `t3_report_to_user` with `finished` (the work is done) or `state` (where it stands). They write nothing extra: the row is that turn's reply, marked **Done** or **Update**.
  - Clicking it opens the chat at that reply and highlights its first words, even when later turns have pushed it far up.
  - It stays until you write in that thread or dismiss it with the × on the row. Opening the thread doesn't clear it, and neither does a later turn that an agent or a scheduled check starts.
  - Subagents don't report; their parent thread does.

The rows are split by who is waiting, each part in its own color: the **Project manager** (crown, warm), **Captains** (anchor, blue), and **Workers**, every other thread. A worker in a group shows a dot in the group's color and the group's name. In each part, asks come before reports, oldest first.

<img src="assets/screenshots/needs-you.png" alt="Needs you with 7 items. Project manager: Acme web manager, Update. Captains: API reference pass, Input. Workers: Payment form validation with a violet dot for Checkout flow, Fix the login redirect, Release notes for 2.4, Rebuild the search index, and Migrate the docs theme with an amber dot for Docs migration." width="300">

The filter button next to the count opens a menu with checkboxes. Under **Who**, tick any of Project manager, Captains and Workers; under **Kind**, Asks and Reports. **Everyone** and **All kinds** tick every box again. While something is unticked, a line under the heading says what is shown, with **Clear**. The choice is remembered.

<img src="assets/screenshots/needs-you-filter.png" alt="The filter menu: under Who, Project manager and Captains are ticked and Workers is not; under Kind, Asks and Reports are both ticked. Each line has a count." width="300">

<img src="assets/screenshots/agent-reports.png" alt="Settings, Threads: Agent reports set to Finished work and blockers" width="620">

![After clicking the Release notes for 2.4 report: the chat opens on that reply with its first word, Done, highlighted, and the report stays in the list](assets/screenshots/report-jump.png)

Each row shows the thread, its project when more than one is in view, and how long it has waited. The status on the right uses the same word, icon and color as the thread's own row: **Input** for a question, **Approval**, **Done** for finished work, and **Update** for a state report.

- It follows the sidebar's project filter, so it shows the projects you're looking at.
- It follows the sidebar's search too: while you search, it lists only the threads the search finds.
- Click the heading to fold it.
- Cmd+Shift+U (Ctrl+Shift+U on Windows and Linux) opens the next thread that needs you, after the one you're in. Command palette → **Go to the thread that needs you longest** does the same from anywhere.
- Nothing is copied. The list reads each thread's own state, so it can't go stale.
- Ask the project manager "what needs me?": its `project_status` lists every thread that waits on you.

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
| `t3_report_to_user` | Any thread, when its project's Agent reports setting is on | Puts this turn's final reply under Needs you → Reports, as finished work or a state update. No text of its own. |
| `project_status` | Managers | Each captain, its groups, how many threads work or wait on you, groups with no captain, and every thread that waits on you. |
| `t3_thread_promote` | Any thread | Makes a thread captain of a group or project manager. A thread whose role ended does not take it back unless you ask. |

There is no Inbox tool. An earlier version had an Inbox page that captains and managers posted to; it was replaced by Needs you, which reads each thread's own state instead of keeping copies.

A thread learns its role in four places T3 Code already had:

- **Session instructions** get one line: a turn that opens with a `[T3 Code: …]` line puts the thread in a team, and without that line it has no role.
- **Each turn and each steer** opens with that line, naming the groups it leads (by their current names) or the captain it works for.
- **Launch results** say where the new thread landed, and how to lead it if it landed in a group with no captain.
- **A steering note** reaches a busy thread when it gains or loses a role mid-turn.

When a worker asks a question, its captain gets a pointer to it, queued after its current run, and the pointer is withdrawn once the question is answered.

The same per-turn line carries your report rule. While Agent reports is on for the thread's project, every turn opens with `[T3 Code: report this turn's final reply … when this applies: <your rule> …]`. That reaches every provider, and it names the tool, so agents whose tools load on demand know to load it.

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
- **Working threads leave their group for Working**, like settled threads. Working shows them under the same group headings as Active, and each section folds its headings on its own. A group's heading in Active shows `◌ working · total`, with the same dashed circle T3 Code uses for a working thread.
- **The group menu has no Captain list.** Captains are chosen from the thread, so the menu doesn't have to list every thread.
- **Forks, handoffs, moves and subagents don't copy a role**, or a report. A role has one holder. A subagent that picked one up before this was fixed loses it when the server starts.

![Mid-drag: 2 group Captain's card and Pong test B lift together toward the top while the other groups make room](assets/screenshots/block-drag.png)

## How it works

- **Roles are fields on the thread.** `role`, `captainOf` and `roleHistory` are optional fields in the thread's payload JSON, so there's no migration and old rows read fine.
- **New commands.** `thread.role.set`, `thread.captain.set`, `thread.captain.tally`, and for reports `thread.report.flag`, `thread.report.locate` and `thread.report.clear`. They emit the existing `thread.tags-updated` event, so older clients still decode them. An older server rejects them, and the client shows an error.
- **Reports are fields on the thread too.** `reportedRunId`, `reportKind`, `reportedAt`, `reportedMessageId` and `reportQuote`. The client decides from them, and from when you last wrote in the thread, whether a report still shows.
- **Thread groups off means roles rest.** Role commands are refused, no question is forwarded, and no role line is added. Nothing is deleted, so turning groups back on restores everything.
- **Roles off means roles end.** Turning off Captains and project managers ends every role, archived threads included, and refuses new ones. Removing a role still works while Thread groups is off, so that sweep can run.
- **One holder per role.** When a thread takes a role, a reactor retires every earlier holder, including archived and settled ones, and closes their history records. Ties go to the later thread.
- **One reactor.** `CaptainQuestionReactor` forwards worker questions, withdraws pointers, steers a running thread when its role changes, retires earlier holders, ends the captaincy of groups that have fully settled, ends every role when roles are switched off, and points a report at its reply once the reported turn finishes. It uses the existing `message.dispatch` with `queue_after_active` and `steer_active`.
- **Drag is one model.** The captain card renders inside its first group's heading, so the list measures them together. That heading carries the captain's other groups in the drop resolver, the sorting strategy and the collision check.
- **Undo reuses T3 Code's thread undo.** Moves and role drops register with the same Cmd+Z notice as settle, snooze and unpin.

## The Captains app

The fork builds as its own desktop app, **T3 Code (Captains)**, which installs beside a stock T3 Code. A build is a Captains build when its version ends in `.captains`.

- It has its own bundle ID on macOS and its own install folder on Windows (`Programs\t3code-captains`), so it never replaces the stock app.
- It keeps its saved credentials in its own keychain entry, `t3code-captains Safe Storage`. Sharing the stock app's entry made macOS ask for your password on every launch, and froze the app when that dialog was out of sight.
- It leaves the `t3` command to the stock app.
- It shares the stock app's data folder, `~/.t3`. Run only one of the two at a time. The fork's server upgrades that database to the version of the stock nightly it's based on, so an older stock app can't open it until it updates.
- Windows builds are made on Windows; Wine isn't needed.

## Not in this change

- No mobile support: mobile shows no roles, no Needs you list and no seat, and its Working list loses the way back to the group. One mobile thread-list test still expects the old Working behavior.
- New copy isn't translated, and `docs/user/thread-sidebar.md` still describes the old Working behavior.
- Captains don't work across linked machines.
- A captain's groups can't be reordered among themselves.
- The role evals have only been dry-run against real models, and no eval checks how agents follow a report rule.
- A report row shows no preview of its reply; the thread summary doesn't carry message text.
- The agent-context budget grew: 322 bytes of instructions and 3.6 KB of tool list, measured on 6444. The report line adds to every turn while Agent reports is on.

## Verification

- **The real app on a MacBook Air**, in a dev instance with its own home directory, driven by headless Chromium:
  - **Questions:** a three-question `AskUserQuestion`, answered in the response, in the composer after scrolling away, and in the response again. Both boxes stayed in step, and the agent replied with all three answers.
  - **Dragging:** one captain block dragged above another, a captain's card used as the handle, a loose thread dropped into a group, and a heading pulled past the last group. Cmd+Z restored the exact previous order each time.
  - The question and drag screenshots are from those runs.
- **A fresh dev instance on the Linux server** with throwaway projects, threads on the free Replay provider, and headless Chromium: the sidebar, Needs you, the report jump, the thread menu, the role card and the settings screenshots.
- **Reviewed by five Sonnet 5.5 subagents.** One each covered server lifecycle, MCP tools and subagents, sidebar actions, the Inbox and questions, and cross-surface gaps. The fixes above came out of that review. Two more argued for a richer Inbox and for none at all; Needs you came out of that.
- **In daily use** on a Linux server, a Windows PC and two Macs, all on the Captains build.
- **Checks.** `vp check` on the whole workspace passes: format, lint, types and the Effect rules.
- **Tests.**
  - Sidebar: 99 (logic, drag, pointer, motion and browser).
  - Timeline: 80 logic and 89 browser tests (question box, timeline, chat view).
  - Undo: 9.
  - Server: launch placement, forks, turn start and the worker, plus the agent-context budget test with the new sizes recorded.
  - Client shell: 23.
  - Needs you and reports: when a report shows and clears, the per-project report line, and the reply quote.
  - Subagents start without their parent's role or report.

Tests kept: the rewritten thread groups section of `linkOrigin.test.ts`, the role eval cases, and the recorded budget in `agentContextBudget.json`.

Created with Claude Opus 5.5 in Claude Code.
