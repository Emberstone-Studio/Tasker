# Tasker

Tasker is a kanban board and run queue for AI coding agents inside VS Code. Plan tasks, put them in order, and let Claude Code, Codex, GitHub Copilot, Antigravity, or local models (Ollama or vLLM via OpenCode) work through them. Pipelines and a review loop check the work before it reaches you, and the whole run stays visible in your editor.

![The Tasker board with the queue running: task #1 in progress, three more waiting in Ready, and the chat docked on the right with its tuning menu open](img/tasker-1.5-board.png)

## What Tasker does

- **Kanban task board** — organize work as Backlog, Ready, In Progress, In Review, and Done.
- **Send tasks to agents** — start ready tasks from the board or from chat.
- **Run queue** — the Ready column is the queue: its order is the run order, and it runs sequentially, or in parallel with Pro.
- **Roles** — use built-in Researcher, Coder, Designer, Reviewer, Writer, and Tasker roles, or create your own.
- **Pipelines** — run a task through multiple roles in order, such as Researcher → Coder → Reviewer.
- **Review loop** — let the Reviewer send work back for another round until it approves.
- **Live progress** — see agent activity, current step, status changes, questions, and final output on each card.
- **Pause and resume** — pause a running task without losing its work, and resume it where it stopped.
- **Your review** — accept completed work by moving it to Done, or comment and send it back to Ready.
- **Chat panel** — ask about the board, create or update tasks, answer agent questions, and approve sensitive actions.

## Requirements

- VS Code 1.74 or newer.
- To run tasks, at least one coding agent installed and signed in: Claude Code, Codex, GitHub Copilot, Antigravity, or OpenCode with Ollama or vLLM.

Tasker can still be used as a personal project task board without running agents.

## Free and Pro

Tasker is free to install and use.

- **Free** runs tasks one at a time with the agent you choose, in one open Tasker workspace at a time.
- **Pro** adds a different model for each role or task, automatic fallback to another model, chat with each role directly, parallel runs, and several Tasker workspaces open at once.

[Get Tasker Pro](https://emberstone-studio.com/tasker/)

## Install

### From the Marketplace

1. Open the VS Code Extensions view.
2. Search for **Tasker Emberstone**.
3. Install the extension from **Emberstone Studio**.
4. Reload VS Code if prompted.

### From a VSIX

1. Download `Tasker.zip` from the [latest release](https://github.com/Emberstone-Studio/Tasker/releases/latest) and unzip it.
2. In VS Code, open **Extensions → ... → Install from VSIX...**.
3. Select the `tasker-X.X.X.vsix` file from the unzipped folder.
4. Reload VS Code if prompted.

## Start Tasker

Open a folder or workspace in VS Code, then use one of these options:

- Click the **Tasker** robot in the status bar, then **Open in VS Code** or **Open in Browser**. The same menu stops Tasker.
- Run **Tasker: Open Board** from the command palette.

<img src="img/tasker-1.5-status-bar-menu.png" alt="The Tasker status bar menu: Open in VS Code, Open in Browser and Stop Server, above the robot icon in the status bar">

The first time you open Tasker in a workspace, it creates a `.tasker/` folder there for your tasks, chats and roles.

### First-run setup

The first time, Tasker opens a short setup to connect an agent such as Claude Code or Codex. Every role starts on that agent's default model, and you can change any of them later in the **Agents** tab. If you skip setup, chat and task runs show a reminder until an agent is connected.

## Basic workflow

1. Create tasks in **Backlog** or **Ready**.
2. Add clear task descriptions; these become the agent instructions.
3. Choose a role, model, priority, label, epic, or pipeline if needed.
4. Order **Ready** the way you want the work to run, then press **Run** on its run bar.
5. Watch progress on the board while agents work.
6. Review completed tasks in **In Review**.
7. Move accepted work to **Done**, or comment and move it back to **Ready**.

### Run queue

The **Ready** column is the run queue, and its order is the run order:

- Cards under **Queued** carry their queue number. Drag them, or use the keyboard, to reorder.
- **Not queued** keeps a task in Ready without running it. Use ⊖ and **+ Queue** to move tasks between the two.
- The run bar at the top of Ready shows progress and holds **Run**, **Sequential** or **Parallel** (Pro), **Pause** and **Stop**.
- **Pause** stops the running task but keeps it In Progress with its work; **Resume** picks it up where it left off, then carries on with the queue. **Stop** ends the run and returns the task to Ready.
- If your order looks wrong for what the tasks contain, Tasker proposes a new order and waits for you to approve or dismiss it.
- While a run is going, the header shows its progress and the task running now, even when the board is out of view. Click it to open the same queue as a dropdown from any tab.

<img src="img/tasker-1.5-run-queue.png" width="400" alt="The Run queue dropdown under the header button: task #1 running with a progress bar, and three queued tasks below it with their run order, Run buttons and reorder arrows">

### Watch Live

Open a running task and its **Watch Live** tab follows the agent's plan and output as it works. To run one task outside the queue, use **Run Now** in its detail view or the ▶ button on its Ready card.

![A running task's detail view on the Watch Live tab, with the agent's plan and its output streaming](img/tasker-1.5-watch-live.png)

### Pipelines

Pipelines let one task move through multiple roles automatically. For example:

1. Researcher gathers context.
2. Coder implements the change.
3. Reviewer checks the result.

Each step receives the prior step's output, and the task moves to **In Review** after the final step.

#### Review loop

Turn on **Review loop** in a task's options to have the Reviewer check the work at the end (Tasker adds a Reviewer step if the pipeline doesn't have one). If the reviewer requests changes, the task goes back to its first step with the feedback, and nothing queued after it starts until the loop ends. If the reviewer still hasn't approved after 3 rounds (configurable), the task moves to In Review marked **Not approved** and the queue waits for your decision.

## Chat panel

On the board, the Tasker robot in the header opens chat. Drag it to a board edge to dock chat as a pane, or anywhere else to open it as a window. A badge on the robot counts anything that needs you, and right-clicking it gives a quick menu with placement, Restart and Shut down.

Chat is your assistant for the workspace and the lead that hands work to the other roles. Use it to:

- Ask what is happening on the board.
- Create, update, or summarize tasks.
- Answer questions agents ask while they work.
- Read summaries of finished runs.
- Approve or deny sensitive actions such as commits, PRs, or release steps when requested.

Replies can include formatted text and tables. Chats are saved with the workspace, so Tasker remembers earlier conversations. The settings button under the message box sets reply length and effort, and with Pro lets you talk to any role directly.

<p>
  <img src="img/tasker-1.5-chat-greeting.png" width="400" alt="The chat window opened from the header robot, showing its greeting">
  <img src="img/tasker-1.5-chat-table.png" width="400" alt="The chat window answering a question with a table">
</p>

> **Tip:**
> For larger changes, start in the chat panel before creating cards manually. Tell Tasker what you want to accomplish and ask it to break the work into tasks in a proposed run order. Review the plan, adjust anything that looks wrong, then run the queue.

### Voice and audio

Tasker can listen and speak, entirely on your machine:

- **Dictation** — speak instead of typing (Whisper).
- **Read aloud** — hear replies spoken (Piper voices).
- Uses your graphics card to speed this up when it can.

Voice never leaves your machine. Tasker downloads the voice files the first time you use them.

## Agents and models

The **Agents** tab has three sections:

- **Roles** — the kind of work an agent does, such as Coder or Reviewer, and which model it uses.
- **Drivers** — the coding agents Tasker runs: Claude Code, Codex, Antigravity, GitHub Copilot, or local models through OpenCode.
- **Models** — every model your connected drivers offer, local and cloud.

![The Agents tab: Role cards with their assigned models, Driver cards for Claude, Codex, Antigravity, Copilot and OpenCode, and the Models catalog](img/tasker-1.5-agents.png)

### Local Models with OpenCode

To use models you run yourself, install [OpenCode](https://opencode.ai/) and start Ollama or vLLM with a model that supports tool use. Then press **Validate & connect** on the **Local Models · OpenCode** card.

The model can run on the same machine or another one. Either way, the agent reads and edits files on the machine running Tasker. Tasker asks you to confirm before it uses a server on your network or the internet, and running a model locally does not on its own keep everything offline.

## Performance

The **Performance** tab shows how your agents are doing over time: how much work gets done, how often it passes review, how long each role takes, and how work flows between roles.

![The Performance tab: work status, pass and re-do rates, weekly throughput, how long each role takes, a task-flow chart between roles, and a table of tasks with tokens and last output](img/tasker-1.5-performance.png)

## Privacy and permissions

Your board lives in your workspace, and you decide what agents are allowed to do.

- Tasks, chats and roles are stored in `.tasker/` in your workspace.
- Tasker's settings and saved keys are stored in your user folder, not the workspace.
- You can allow or block agents reading files, editing files, running terminal commands, using the web, using MCP tools and connected services, and handing work to other agents.
- Voice always runs on your machine.

> **Important:**
> Tasker runs real coding agents that change your files. Check which agents and permissions are set up before using it on a sensitive repository.

## Commands

Tasker contributes these VS Code commands:

| Command | Purpose |
|---|---|
| **Tasker: Open Board** | Open the Tasker board in VS Code |
| **Tasker: Open in Browser** | Open the board in your browser |
| **Tasker: Start Server** | Start the Tasker server in the current workspace |
| **Tasker: Stop Server** | Stop the Tasker server in the current workspace |

## Data locations

| Location | Purpose |
|---|---|
| `.tasker/chats/` | Your chats in this workspace |
| `.tasker/roles/` | Your roles and what each one has learned about the project |
| `.tasker/tasks/` | Your tasks and their attachments |
| `~/.tasker/models/` | Details of the models you have connected |
| `~/.tasker/workspaces/` | Agent run logs and other files Tasker needs while running, kept per workspace |
| `~/.tasker/settings.json` | Tasker's settings, including agent permissions |
| `~/.tasker/whisper/` | Downloaded voice dictation files |
| `~/.tasker/piper/` | Downloaded read-aloud voices |

The `.tasker/` folder is plain text, so you can read it, back it up, or commit it with your project. The **Commit Tasker to Git** setting is on by default: it lets Git see that folder, but Tasker never makes commits for you. Turn it off and Git ignores `.tasker/` entirely. Run logs and other files under `~/.tasker/` are never part of your repository.

---

*Patent Pending — US Application 64/076,775 · © 2026 [Emberstone Studio](https://emberstone-studio.com/)*
