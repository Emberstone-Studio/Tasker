<img src="img/tasker.png" width="120" alt="The Tasker robot icon">

# Tasker

**A kanban board for your AI coding agents, inside VS Code.**

Plan the work as tasks, put them in order, and let Claude Code, Codex, GitHub Copilot, Antigravity or a local model work through them one after another. Reviewers check each result before it reaches you, and you can follow every run live, from your editor or your phone.

- **[Install from the VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=emberstone.tasker-ai)**
- **[Install from Open VSX](https://open-vsx.org/extension/emberstone/tasker-ai)**
- **[Get Tasker Pro](https://emberstone-studio.com/tasker/)**

<img src="img/store/tasker-1.5-board.png" width="830" alt="Tasker: a kanban board for your AI coding agents, inside VS Code. A laptop shows the board with the run queue going: task #1 in progress on its second review round, three more tasks queued in Ready, and the chat docked on the right. The Tasker robot stands in front of the laptop">

- **Queue it and walk away.** Order the Ready column and press Run. Tasker works down the list.
- **Every agent you already use.** Claude Code, Codex, Copilot, Antigravity, and Ollama or vLLM through OpenCode.
- **Checked before you see it.** A Reviewer sends work back with notes until it passes.
- **Nothing hidden.** Watch an agent's plan and output as it works.
- **All your projects, anywhere.** One Hub for every project, on your desktop or your phone.
- **Your machine, your data.** Boards are plain files in your project, and voice never leaves your computer.

## Run queue

The Ready column is your run queue: its order is the run order. Press **Run** and Tasker works through it, one task at a time or several in **Parallel** (Pro). **Pause** keeps a task's work so **Resume** picks up where it stopped, and you can drag tasks to reorder the queue while it runs. The header shows the queue from any tab.

<img src="img/store/tasker-1.5-run-queue.png" width="830" alt="Line up the work and let it run. Order the Ready column, press Run, and Tasker does the rest. A laptop shows the board, with the header's run queue dropdown enlarged beside it: Sequential, Pause and Stop at the top, task #1 running with a progress bar, and three queued tasks below it with their run order, reorder arrows and Run buttons">

[More about the run queue](https://emberstone-studio.com/tasker/docs/run-queue)

## Roles, drivers and models

Give each kind of work a **Role**: Researcher, Coder, Designer, Reviewer, Writer, or one you make yourself. Connect the coding agents you already have as **Drivers**: Claude Code, Codex, GitHub Copilot, Antigravity, or local models through OpenCode. Then pick a **Model** for each Role from everything your drivers offer.

<img src="img/store/tasker-1.5-agents.png" width="830" alt="The right agent for every job. A role for every task, with the agents you already use. A laptop shows the Agents tab, with two parts enlarged: the Coder Role card on Sonnet 5 working on a task, and the Claude, Codex and Antigravity Driver cards, all connected">

[Roles](https://emberstone-studio.com/tasker/docs/roles) · [Models and drivers](https://emberstone-studio.com/tasker/docs/models-and-drivers) · [Local models with OpenCode](https://emberstone-studio.com/tasker/docs/local-models-with-opencode)

## Pipelines and the review loop

Pick Roles in order to build a pipeline, such as Coder then Reviewer. Each step gets the last one's output. Turn on the **Review loop** and the Reviewer sends the task back to the Coder with its notes until it approves. If it still hasn't approved after the limit you set (3 by default), the task lands in In Review marked **Not approved**, and the queue waits for you.

<img src="img/store/tasker-1.5-pipeline.png" width="830" alt="Reviewed before it reaches you. Set up one-click reviewer pipelines that validate all work before handing it back to you. A laptop shows a task's detail view, with the dialog enlarged: the pipeline picker lists Coder as step 1 and Reviewer as step 2, and the pill row shows Coder → Reviewer and Review loop · max 3">

[Pipelines and the review loop](https://emberstone-studio.com/tasker/docs/pipelines-and-review-loop)

## Watch Live

Open a running task and **Watch Live** follows the agent's plan, its tool calls and its output as they happen. No guessing whether it's stuck or still working.

<img src="img/store/tasker-1.5-watch-live.png" width="830" alt="See exactly what an agent is doing: its plan, its tool calls and its output, as they happen. A laptop shows a running task's Watch Live tab, with two parts enlarged: the agent's four-step plan with two steps done, and its live output listing each tool it used">

[Watch Live](https://emberstone-studio.com/tasker/docs/watch-live)

## Chat and the prompt library

Chat is the lead assistant for your workspace. Ask what's happening, have it break a feature into tasks in a sensible order, answer questions agents ask, and approve commits or pull requests when they're ready. The prompt library keeps the requests you make often one click away, and with Pro you can talk to any Role directly.

<img src="img/store/tasker-1.5-chat.png" width="830" alt="Ask, plan, and hand off from the chat. One-click prompt library and agent switching. Chat with multiple agents in the same thread. A laptop shows the chat docked on the right, with two menus enlarged: the prompt library with built-in prompts such as Give me a status report and Create a pull request, and the tuning menu with a Role list from Tasker to Writer and Length and Effort sliders">

[Chat](https://emberstone-studio.com/tasker/docs/chat) · [Prompt library](https://emberstone-studio.com/tasker/docs/prompt-library)

## Project Hub

The Project Hub (Pro) shows every Tasker project on your computer: what's running, what's queued, what's waiting for review, and how much got done this week. Run, pause and reorder any project's queue without switching windows.

<img src="img/store/tasker-1.5-hub.png" width="830" alt="Every project in one place. See what is running and what needs your attention across all your projects. A laptop shows the Hub, with totals across four projects, pass and re-do rates, done per project, a throughput chart and a card per project, beside a phone showing two of the project cards: Field Notes with its queue idle and four tasks, and Basecamp Site offline with one task ready">

[Project Hub](https://emberstone-studio.com/tasker/docs/project-hub)

## Remote access

Pair your phone once and open your boards and the Hub from anywhere (Pro). You choose the connection: VS Code port forwarding, Tailscale or your home network. Only devices you pair and allow can get in, and no Emberstone server is in the path. VS Code's relay can read board traffic in transit, so use Tailscale if that matters to you.

<img src="img/store/tasker-1.5-phone.png" width="830" alt="Check in on the go. All your boards, accessible from any of your devices. A phone shows the board's Ready column, with the run bar at Running #1 with Sequential, Pause and Stop, and three queued tasks">

[Remote access](https://emberstone-studio.com/tasker/docs/remote-access)

## Usage and quota

The usage ring in the header shows how much of each provider's limit you've used, one arc per provider. Click it for every limit, when it resets, and a link to the provider's usage page.

<img src="img/store/tasker-1.5-usage.png" width="830" alt="Know how much quota you have left: every provider's limits, and when each one resets. A laptop shows the board, with the usage popover enlarged beside it: Claude session limit 78% used, resetting in 2 hours; weekly limits for Claude and Codex; and a local Ollama model that reports no quota">

[Usage and quota](https://emberstone-studio.com/tasker/docs/usage-and-quota)

## Metrics

The Metrics tab shows how much work gets done each day, how often it passes review the first time, how often it has to be redone, how long each Role takes, and how work flows between Roles.

<img src="img/store/tasker-1.5-metrics.png" width="830" alt="Measure how well it's going: pass rates, re-dos, throughput and time per Role. A laptop shows the Metrics tab with work status, pass and re-do rates, throughput, time per Role, a task-flow chart and a task table, with work status and quality enlarged: 71% pass rate and 33% re-do rate">

## Voice

Dictate to chat and have replies read aloud. Speech recognition (Whisper) and voices (Piper) run on your computer after a one-time download of the voice files. They use your graphics card when they can, and audio never leaves your machine.

<img src="img/store/tasker-1.5-voice.png" width="830" alt="Talk instead of type. Conversational dictation and read-aloud that never leave your computer. A laptop shows Settings, with the voice section enlarged: Conversation turned on with the English speech model and a voice installed, and Hardware acceleration on with the Vulkan accelerator installed">

[Voice](https://emberstone-studio.com/tasker/docs/voice)

## Free and Pro

Tasker is free to install and use. Pro adds more agents at once, more control over models, and more places to work from. Try Pro free for 14 days, no card needed. Pro is a subscription, billed monthly or yearly for each person, and you can cancel at any time.

| | Free | Pro |
|---|:---:|:---:|
| Board, run queue, Watch Live, Metrics, usage ring and voice | ✓ | ✓ |
| Chat with Tasker and the prompt library | ✓ | ✓ |
| Models | One model for every task, from a subscription agent (Claude Code, Codex, Copilot, Antigravity) or a local model | Any connected model, including paid API providers |
| A different model for each Role or task | | ✓ |
| Tasker picks the model for each task | | ✓ |
| Run queued tasks | One at a time | One at a time or in Parallel |
| Agents hand work to other agents | | ✓ |
| Chat directly with any Role | | ✓ |
| Projects open at once | One | As many as you like |
| Project Hub | | ✓ |
| Remote access from your phone or another computer | | ✓ |

If Pro ends, Tasker goes back to Free and keeps your tasks, Roles and settings. Pro choices pause and come back when you renew.

[Get Tasker Pro](https://emberstone-studio.com/tasker/) · [Free and Pro in detail](https://emberstone-studio.com/tasker/docs/pro-features)

## Get started

You need VS Code 1.74 or newer. To run tasks, install and sign in to at least one coding agent: Claude Code, Codex, GitHub Copilot, Antigravity, or OpenCode with Ollama or vLLM. Without one, Tasker still works as a task board.

1. Install **Tasker** by Emberstone Studio from the [VS Code Marketplace](https://marketplace.visualstudio.com/items?itemName=emberstone.tasker-ai) or [Open VSX](https://open-vsx.org/extension/emberstone/tasker-ai) (for VS Code forks such as Cursor and VSCodium), or from a VSIX on the [releases page](https://github.com/Emberstone-Studio/Tasker/releases/latest).
2. Open a folder, then click the **Tasker** robot in the status bar and choose **Open in VS Code**.
3. Connect an agent in the short setup that opens the first time.
4. Add a task to **Ready** and press **Run**.

<img src="img/tasker-1.5-status-bar-menu.png" alt="The Tasker status bar menu: Open in VS Code, Open in Browser and Stop Server, above the robot icon in the status bar">

[Read the full guide](https://emberstone-studio.com/tasker/docs/)

## Privacy

Your tasks, chats and roles are plain files in your project's `.tasker/` folder, and voice never leaves your computer. You choose what agents may read, edit, run and connect to. [Permissions](https://emberstone-studio.com/tasker/docs/settings#permissions) · [Where Tasker keeps your data](https://emberstone-studio.com/tasker/docs/data-locations)

To count active installs, Tasker sends one anonymous ping a day: a random ID, the Tasker version, editor, operating system, plan and which extension gallery your editor uses. No personal or project data is included. Nothing is sent while your editor's telemetry is off or while `tasker.usageReporting` is off, in VS Code Settings or the board's **Settings › About**; turning it off also deletes the ID. In editors built on VS Code, such as Cursor and Antigravity, use Tasker's setting to opt out reliably.

[Privacy policy](https://emberstone-studio.com/tasker/docs/privacy-policy) · [Terms of service](https://emberstone-studio.com/tasker/docs/terms-of-service)

> **Important:** Tasker runs real coding agents that change your files. Check which agents and permissions are set up before using it on a sensitive repository.

---

Tasker for VS Code is an Emberstone Studio AI agent task board. It is not affiliated with the Android automation application of the same name.

*Patent Pending — US Application 64/076,775 · © 2026 [Emberstone Studio](https://emberstone-studio.com/)*
