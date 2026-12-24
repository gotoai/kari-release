---
sidebar_position: 9.5
slug: /changelog
title: Changelog
description: What was added, changed and fixed in each Kari release.
toc_max_heading_level: 2
---

# Changelog

What changed in each Kari release, newest first.
Kari is built on [goose](https://github.com/aaif-goose/goose) v1.47.0.

## v0.7.7 {#v0.7.7}

Release date to be announced

Opus 5.6 and Sonnet 5.6 with the Claude subscription, and models shown by name and version. Models can also be chosen again after a subscription's agent is updated.

### Changed

- **With the Claude subscription, `opus` now runs Opus 5.6 and `sonnet` runs Sonnet 5.6** (both were 5.5). Chats set to one of them, and your default model if it is one of them, move to the new version once the Claude agent is updated. To stay on 5.5, choose "Opus 5.5" or "Sonnet 5.5" in the model list.
- **The Claude subscription's models are shown by name and version**, such as "Opus 5.6", in the model picker, under the chat input and among your recent models. The picker also shows the model's ID in small text under the name.
- With the Claude subscription, you can now choose earlier versions from the list too, such as Opus 5.5 and Sonnet 5.5.
  - To get a list that includes earlier versions, Kari starts Claude Code once, separately from your chats, each time it refreshes the list. Claude Code then makes its own start-up connections to Anthropic, including telemetry. These connections stay off for chats, as before.
  - Kari refreshes the list when you open a Claude chat and the last refresh was more than a day ago, when you switch a chat's provider to the Claude subscription, after the agent is updated, and when you open the provider's card in Settings.
- The Claude subscription runs a newer Claude Code, and the ChatGPT subscription a newer Codex.
- The information on each model's context window and output limit has been updated, and now covers Claude Opus 5.6 and Sonnet 5.6.

### Fixed

- **Updating a subscription's agent emptied its model list**, which could stay empty until you opened the provider in Settings again. The list now stays during an update and is refreshed when the update finishes. The upgrade to v0.7.7 itself is the one exception: the list is empty until the agent update finishes.
- **A chat opened before an agent update could not change its model afterwards.** If the agent update is not done yet, Kari now says so.

## v0.7.6 {#v0.7.6}

December 17, 2026

Kari can now upgrade itself. This starts with v0.7.6, so if you are on v0.7.5 or earlier, download and install v0.7.6 as before.

### New

- **Kari upgrades itself** (macOS, Windows, and the Linux `.deb`): when a new version is out, a red "New x.y.z" appears beside "Kari" in the tab bar. Its menu downloads the new version and, once it is ready, installs it. Installing restarts Kari, with your chats, settings and sign-ins kept.
- Kari installs a new version only when you choose to.
- On Linux, installing asks for the administrator password.
- **Settings ▸ App ▸ Kari Upgrade** has a new **Automatic Download** switch (on by default). When it is on, a new version is downloaded in the background; installing it is still up to you.

### Changed

- A new version is announced in the tab bar instead of a dialog at launch.
- The Claude subscription runs a newer Claude Code, and the ChatGPT subscription a newer Codex.
- Updating a subscription's adapter shows its progress in the dialog. The download continues if you close the dialog, and its progress shows beside "Kari" in the tab bar and on the provider's card in Settings. A notification says when the update is done or has failed.
- **Newer models run with their proper context and output limits.** The information on each model's context window and output limit has been updated.

### Removed

- **Model costs are no longer shown.** The session cost under the chat input is replaced by token counts (sent ↑, received ↓). A message's usage no longer shows a cost, and the **Cost Tracking** switch in Settings ▸ App is gone. Token counts, speed and context use are shown as before. For questions about model costs, please contact the provider of the model you use.

### Fixed

- Kari's bundled Python wrote files (`__pycache__`) into the installed app.

## v0.7.5 {#v0.7.5}

November 28, 2026

A folder for each chat, file links in chats, more Python libraries included, and support for Windows Smart App Control.

### New

- **A folder for each chat**: a chat started without choosing a folder (or with the home folder) works in a new folder of its own, `Documents/Kari/<date-time>/`, and the agent saves the files it creates there. A chat started in a folder you choose works as before.
- **File links in chats**: clicking a link to a local file (`file:///…`) opens the file in a tab, the same way opening it from the Explorer does.
- Right-clicking a link in a chat offers **Copy Link**.
- **More Python libraries included**: scipy, statsmodels, scikit-learn, shapely, pikepdf (Windows and Linux only), kaleido and others come with Kari, ready offline with nothing to download.
- **iPhone photos (.heic / .heif)** open in the Explorer's image viewer, the right way up. The agent can read them too.

### Changed

- The Claude subscription runs a newer Claude Code: **Opus** now runs Opus 5.5, and **Fable** runs Fable 5.2.
- The ChatGPT subscription runs a newer Codex, adding GPT-6.2 Sol, GPT-6.2 Astra and the GPT-6.1 models.
- A subscription set up under an earlier Kari is updated after a prompt at launch, which downloads the new adapter in the background. Your sign-in and selected model carry over.
- The Windows installer is 273 MB, and Kari takes about 1.2 GB once installed.
- paramiko, pyarrow, h5py, pyreadstat and opencv-python-headless are no longer installed without asking. The agent can still install them after you approve. Parquet files are read and written by the bundled DuckDB.

### Fixed

- **On Windows PCs with Smart App Control turned on, Kari's Python features (reading spreadsheets and PDFs, Web Fetch, Data Collections and others) failed.** Every program file Kari installs is now signed by GotoAI. Packages the agent downloads later are not covered.
- Asking about the browser tab on screen could be answered about another tab, or as if no tab were open.
- A PDF opened in a browser tab showed only a dark, empty page.
- Choosing Fable 5.2 with the Claude subscription failed with an error.

## v0.7.4 {#v0.7.4}

November 6, 2026

Agent Desks, which work requests through without a person in the loop.

### New

- **[Agent Desks](./agentdesk/introduction.md)**: requests sent through a web form are worked one by one as tickets by an AI agent, and the answer and any files go back to the requester by email and from a download page. Agent Desks sit in the navigation panel under Data Collections. A desk has a request form composer, its own AI provider, MCP servers and skills, reception hours, a Desk Scheduler and a Monitor Console, and its settings export to and import from a `.dsk` file.
- **Python packages as MCP servers**: the MCP server form has a new type, **Python Package (STDIO)**. Give a package name from pypi.org or choose a local `.whl` file to install it. **Python extension packages** on the Extensions page lists and removes the installed packages.
- **Export and import a Data Collection**: its scripts, column descriptions, charts and a copy of each data file go into one `.dcl` file.
- **Delete all local data** (Settings ▸ App): removes settings, conversations, API keys, Data Collections, the Python environment and more, so the next launch starts as a fresh installation. Your own files are not touched.
- **MCP servers are checked before saving**: adding or editing a server connects to it first and saves only if it answers. The form shows the server's name, version and instructions, and lists where it departs from the format Kari recommends.
- Columns in Data Collection tables can be resized by dragging.

### Changed

- **Extensions and MCP Servers are now two pages.** Extensions lists what comes with Kari; servers you add are on **MCP Servers** in the navigation panel.
- The model dialog is now **Change AI Provider and Model**.
- On/off switches look the same throughout: green when on, grey when off.
- The ChatGPT subscription card reads **OpenAI ChatGPT Subscription (Plus / Pro)**, and a Codex sign-in kept in the system keychain is recognised.
- Python packages are always installed from pypi.org, whatever your own pip settings (`pip.conf`, `PIP_*` variables) say.
- On macOS and Linux, stopping a shell command also ends the programs it left running in the background.
- The ChatGPT subscription now passes your MCP servers' instructions to the agent too.
- Names of MCP servers you add are limited to 1–64 characters of ASCII letters, digits, `_`, `-`, `.` and `/`, since ChatGPT cannot use a server whose name has Japanese characters or spaces.

### Fixed

- Pressing Enter to confirm a Japanese input conversion no longer saves a half-typed name (renaming chats and Data Collections, naming files in the Explorer, and elsewhere).
- Pasting or dropping an image into the chat box, and voice dictation, failed.
- With goose also installed, Kari and goose overwrote each other's API keys. Kari copies the keys over at its first launch, so none has to be entered again.

## v0.7.3 and earlier (pre-releases) {#v0.7.3}

September 25, 2026 (v0.7.0) – October 15, 2026 (v0.7.3)

The main features delivered in the pre-releases from v0.7.0 to v0.7.3.

### Main features

- **Kari of its own**: built on goose, renamed Kari with a new icon (a wild goose in Japanese woodblock style), and versioned independently of goose.
- **Explorer**: the first item in the navigation panel, showing the working folder as a tree.
- **File viewers**: Excel (.xlsx / .xlsm), Word (.docx), PowerPoint (.pptx), HTML and Markdown open in tabs. CSV and TSV files can be edited as a grid, and text files are edited with highlighting for 143 languages.
- **Python and Web Fetch**: Kari comes with Python 3.13 and packages for data and document work, among them pandas, matplotlib, DuckDB, openpyxl, python-docx and python-pptx, so scripts run without installing anything. Japanese text in charts renders correctly. Web Fetch reads a web page or PDF at a URL as text. The agent installs other packages as needed; one outside Kari's list needs your approval first.
- **[Data Collections](/aidataanalysis)**: add CSV, Excel and SQLite files, extract their tables with AI Analysis, and analyse them with dataflows (tables derived by a Python script) and charts. Your original files are never changed.
- **Terminal**: File ▸ New Terminal opens a shell beside your chats. Kari's assistant cannot see into a terminal or type into one.
- **Window recording**: File ▸ Start Recording... records the Kari window as an MP4 video without sound.
- **The agent can ask you to decide**: when a decision is needed, the agent shows the situation and the choices in a card and waits for your answer.
- **Thinking effort for subscriptions**: choose the model's thinking level with the Claude and ChatGPT subscriptions.
- **New-version notice**: at startup Kari tells you when a newer version exists. The check sends the installation's ID, version and licence tier. Kari does not update itself.
- Input history in the chat box (Up / Down keys), **Save as…** for a message, **Save session as…**, **Delete session…**, and **Save Link As…** in browser tabs.
- The menu bar in Japanese, and **Kari Document Site...** in the Help menu.
- The computer stays awake while the agent is working (closing a laptop's lid still sleeps it).

### Main changes

- Links in chat messages open in a Kari browser tab.
- Escape stops the running turn; what you have typed is kept.
- Recipes, Skills, Extensions, Session History and the like open as dialogs over the chat.
- Only one Kari runs at a time.
- goose's usage telemetry is removed.
- When Claude or ChatGPT rejects a sign-in, Kari holds messages back until you sign in again from Kari.

### Main fixes

- On Windows, Web Fetch and Python mishandled Japanese text. Python now opens files as UTF-8, so reading a Shift-JIS CSV needs `encoding="cp932"`.
- The slide viewer draws decks set in Meiryo, shapes on layouts and masters, and shapes inside groups correctly.
- Clicking a "task finished" notification reliably brings Kari forward.
