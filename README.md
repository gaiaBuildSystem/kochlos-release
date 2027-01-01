# kochlos: AI shell harness

![kochlos agent shell](kochlosheader.png)

A shell you type into. Every line is classified as a **command** or **natural
language**:

- **Commands** run in a persistent bash (or [zsh or xonsh](#choosing-the-shell-bash-zsh-or-xonsh)) session on a pseudo-terminal, so
  interactive programs (vim, less, top, ssh, sudo prompts, Ctrl+C) work. The
  output is shown live and also captured. When a command fails, the output is
  sent to an AI model, which explains the error and can suggest a fix you can run
  with one keypress.
- **Natural language**, in any human language, is turned into a command by
  the AI, in the syntax of the session's shell. The command is shown first, and runs only if you answer `y` (`e` lets
  you type a corrected version). Its output then goes back to the AI, which
  either suggests the next command (again asking you first) or gives a final
  answer. This repeats until the task is done, you answer `n`, you press Ctrl+C
  during a command, or 12 steps have passed (see `KOCHLOS_MAX_STEPS`). Running a suggested `fix:` continues
  the same way. The AI gets an excerpt of each output; when it needs more, it can
  search a command's full output or read a range of its lines. kochlos answers these
  lookups itself (shown as a dim `⌕` line) without asking you, since nothing runs.
- **Not guessing.** For questions about commands, options, configuration or your
  system, the AI is told to check the installed documentation (`--help`, `man`) or the
  system itself with a command, because the installed version is what counts. For anything
  else it is unsure of (facts, recent releases, unfamiliar errors) it can search the web with
  Brave (see below), which returns the relevant content of the best-matching pages. The result
  is saved like a command's output, so the AI can search it. Searches run without asking and
  show as a `⌕` line.

Written in Zig 0.15 with only the standard library: no libc, and the build is a single static binary.

## Build

```bash
zig build -Doptimize=ReleaseSmall                                 # -> zig-out/bin/kochlos
zig build -Doptimize=ReleaseSmall -Dtarget=aarch64-linux-musl     # 64-bit ARM -> zig-out/bin/kochlos.arm64
zig build -Doptimize=ReleaseSmall -Dtarget=arm-linux-musleabihf   # 32-bit ARM -> zig-out/bin/kochlos.armhf
```

## Configure the AI

The easiest way is from inside kochlos: run `:ai setup`. It asks for the backend
(Claude API, an OpenAI-compatible server, or none), the API key (typed without echo), the base
URL, the model and an optional Brave key, then saves them and switches the AI on at once.
Ctrl+C at any question cancels without changing anything.

| Command | Action |
|---|---|
| `:ai` | show the AI backend and model (and the token usage, with torizon-ai) |
| `:ai setup` | set up the AI step by step and save |
| `:config` | show every setting, where it comes from (`env` or `file`), with keys shown as `********` |
| `:config set NAME [value]` | save one setting; without a value it is asked for (keys without echo) |
| `:config unset NAME` | remove a saved setting |

The settings are saved in `~/.config/kochlos/config` (or `$XDG_CONFIG_HOME/kochlos/config`;
set `KOCHLOS_CONFIG` to use another file), with mode 0600 since it holds API keys. It contains
`NAME=value` lines using the variable names below: `KOCHLOS_AI`, `KOCHLOS_MODEL`,
`KOCHLOS_EFFORT`, `KOCHLOS_LANG`, `KOCHLOS_MAX_CONTEXT`, `ANTHROPIC_API_KEY`, `ANTHROPIC_BASE_URL`,
`OPENAI_BASE_URL`, `OPENAI_API_KEY` and `BRAVE_API_KEY`. You can also edit it by hand
(`#` comments are allowed but `:config` rewrites the file without them).
A variable set in the environment takes precedence over the file. The saved values are read only by
kochlos and are not exported, so the commands you run never see your keys.

The same settings, and a few more, can be given as environment variables:

| Variable | Meaning |
|---|---|
| `KOCHLOS_AI` | `anthropic`, `openai`, `torizon` or `off`. If unset, kochlos uses `torizon` when `KOCHLOS_TORIZON_CREDENTIALS_PATH` is set, `anthropic` when `ANTHROPIC_API_KEY` is set, `openai` when `OPENAI_BASE_URL` is set, otherwise `torizon` when the device is paired with Torizon Cloud (see below), otherwise `off` |
| `KOCHLOS_MODEL` | Model id. Default `claude-opus-5-5` for Anthropic, `local-model` for OpenAI. Ignored for Torizon: the torizon-ai proxy picks the model (shown as `torizon-ai`) |
| `KOCHLOS_EFFORT` | How hard the model thinks: `none`, `low`, `medium` or `high`, for every request. If unset, kochlos picks per request (`none` to tell commands from natural language, `low` for translations, `medium` for error analysis). For OpenAI-compatible servers it sends `reasoning_effort` (and `enable_thinking: false` for `none`), which tames local thinking models such as Qwen3, gpt-oss and DeepSeek-R1. `default` sends no reasoning settings, for servers that reject them |
| `KOCHLOS_LANG` | Language for all model prose (e.g. `English`, `Portuguese`, `French`; full names work more reliably than codes with small models). Applied to natural-language answers and error explanations. If unset, the language comes from your locale (`LC_ALL`, `LC_MESSAGES`, `LANG`), falling back to English. The language you type in does not change it |
| `KOCHLOS_MAX_CONTEXT` | The model's context window in tokens (e.g. `8192` or `8k`). Before each step of a long task, kochlos leaves out the oldest steps in the middle (keeping your request and the newest steps) so the prompt fits, counting about 3 bytes per token and leaving a quarter of the window for the reply. Set it for servers that cut an oversized prompt silently, such as Ollama. If unset, kochlos trims only after the server reports that the prompt is too long, then retries |
| `KOCHLOS_MAX_STEPS` | How many model turns a task may take before kochlos asks whether to go on (also with `:auto on`). Answering `y` gives it the same number again. Default `12`; `-1` never asks, so a task runs until it is done, you answer `n` or press Ctrl+C. Any other value that is not a positive number means the default |
| `ANTHROPIC_API_KEY` | Claude API key |
| `ANTHROPIC_BASE_URL` | Default `https://api.anthropic.com` |
| `OPENAI_BASE_URL` | Any OpenAI-compatible server, for example LM Studio `http://localhost:1234/v1` or Ollama `http://localhost:11434/v1` |
| `OPENAI_API_KEY` | Optional bearer token |
| `KOCHLOS_AUTO_ANALYZE` | `0` disables automatic analysis of failed commands (use `:why` instead; toggle with `:anal on\|off`) |
| `KOCHLOS_AUTO_RUN` | `1` runs the commands the AI proposes without asking first (toggle with `:auto on\|off`). Off by default |
| `KOCHLOS_SHARE_OUTPUT` | `0` stops sending the previous command and its output with natural-language requests (toggle with `:ctx on\|off`) |
| `BRAVE_API_KEY` | Brave Search API key; enables web search. Unset: the AI is told it cannot search and to say when it is not sure |
| `KOCHLOS_THINK` | `0` stops showing the AI's reasoning while it thinks (toggle with `:think on\|off`). On by default |
| `KOCHLOS_WEB` | `0` turns off web search even with a key (toggle with `:web on\|off`) |
| `KOCHLOS_SKILLS_DIR` | your skills folder, default `skills/` next to the config file; the system's is `/usr/share/kochlos/skills` (`KOCHLOS_SYSTEM_SKILLS_DIR`) (see [Skills](#skills)) |
| `KOCHLOS_MCP` | `0` stops the AI from using MCP tools (toggle with `:mcp on\|off`, or save it with `:config set KOCHLOS_MCP 0`); `KOCHLOS_MCP_CONFIG` is the MCP servers file, default `mcp.json` next to the config file |
| `KOCHLOS_SHELL` | The shell the session runs in: `bash` (default), `zsh` or `xonsh`, or a path to one of them. Can be saved with `:config set KOCHLOS_SHELL zsh`; it applies from the next start (see [Choosing the shell](#choosing-the-shell-bash-zsh-or-xonsh)) |
| `KOCHLOS_RC` | bash sessions only: a bash file to source at startup (aliases, functions), default `~/.kochlosrc` (loaded if it exists). Empty: none. `~/.bash_aliases` is always sourced |
| `KOCHLOS_TIMEOUT` | Seconds an AI request or web search may go without any data from the server before kochlos gives up, default `120`. Connecting gives up after 10 seconds (or this, if lower). Ctrl+C cancels a request at any point |
| `KOCHLOS_SUGGEST` | `1` shows history suggestions in gray while typing (toggle with `:suggest on\|off`). Off by default |
| `KOCHLOS_DEBUG` | `1` shows debugging details on screen, such as the arguments of each MCP tool call (without it only the tool's name is shown, unless kochlos asks you to approve the call). Unset or `0`: off |
| `KOCHLOS_LOG` | A file (e.g. `~/kochlos.log`) that each AI step is appended to: backend, model, URL, stop reason, the raw reply, native tool calls the server sent, how the reply was parsed and whether broken JSON was sent back. For debugging replies kochlos gets wrong; nothing is shown on screen. Unset: no log. Can also be set with `:config set KOCHLOS_LOG ~/kochlos.log`. The file may hold command output: it is created with mode 0600 |
| `KOCHLOS_HISTFILE` | History file, default `~/.kochlos_history`. Empty: no history file |

### Torizon Cloud devices

On a device paired with Torizon Cloud, the AI works with no setup, through the torizon-ai
proxy: an OpenAI-compatible server that needs no API key or model, only the device's pairing
credentials.

The credentials are in `/var/sota/import`, which only root can reach (`/var/sota` is `0700`),
while the shell runs as the login user. So the same binary also runs as a small root service,
`kochlos --torizon-agent` (`kochlos-torizon.service`, installed by the PhobOS kochlos recipe).

```mermaid
flowchart LR
    subgraph device["Device (PhobOS)"]
        shell["kochlos shell<br/>login user (phobos)"]
        subgraph root["root only: /var/sota is 0700"]
            agent["kochlos --torizon-agent<br/>kochlos-torizon.service"]
            sota[("/var/sota/import<br/>client.pem, pkey.pem<br/>root.crt, gateway.url")]
        end
    end
    gateway["Torizon gateway<br/>dgw.torizon.io"]
    subgraph server["Server (phobos.dev.br)"]
        proxy["torizon-ai proxy<br/>port 8091"]
        llm["OpenAI-compatible API<br/>UPSTREAM_URL"]
    end

    shell -- "Unix socket /run/kochlos/torizon.sock<br/>GET /pairing, POST /chat/completions" --> agent
    sota -- "reads the keys" --> agent
    agent -- "pairing check, mTLS (curl)" --> gateway
    agent -- "HTTPS, keys as x-torizon-* headers" --> proxy
    proxy -- "checks the keys again (cached 5 min)" --> gateway
    proxy -- "server's Bearer key, device headers removed" --> llm
    proxy -. "reply streamed back (SSE)" .-> agent
    agent -. "reply streamed back" .-> shell

    linkStyle 1,2,3,4 stroke:#d9822b,stroke-width:2px
```

The orange links carry the device keys: they stay with the root agent until it sends them, over
HTTPS, to the proxy. The shell never reads them, and the AI server never receives them.

The agent:

- checks the pairing the same way as `curl --cert client.pem --key pkey.pem --cacert root.crt
  "$(cat gateway.url)/director/targets.json"` (this needs `curl`), and caches the result for
  5 minutes when paired and 30 seconds otherwise;
- listens on `/run/kochlos/torizon.sock` (any local user may connect) and answers
  `GET /pairing`;
- forwards the shell's requests to the proxy with the four credential files as headers, and
  streams the replies back. The proxy checks the credentials against the gateway again before
  it forwards anything. The keys never leave the agent except towards the proxy.

When no AI is configured (no `KOCHLOS_AI`, `ANTHROPIC_API_KEY` or `OPENAI_BASE_URL`), the
shell asks the agent at startup. If the device is paired it uses the `torizon` backend;
otherwise, or with no agent running, the AI stays off. `KOCHLOS_AI=torizon` forces this mode
(and says why it is not available), `KOCHLOS_AI=off` turns it off.

The agent's settings, as environment variables in the unit file:

| Variable | Meaning |
|---|---|
| `TORIZON_AI_URL` | torizon-ai proxy, default `https://phobos.dev.br:8091/v1` |
| `KOCHLOS_TORIZON_SOCK` | Socket path, default `/run/kochlos/torizon.sock` (the shell reads it too) |
| `KOCHLOS_SOTA_DIR` | Credentials directory, default `/var/sota/import` |

### Torizon Cloud account credentials (no paired device)

Without a paired device, the torizon backend can use a Torizon Cloud account instead: set
`KOCHLOS_TORIZON_CREDENTIALS_PATH` (in the environment or with `:ai setup` / `:config set`) to the
account's `credentials.zip`, the folder it was extracted to, or just its `treehub.json` or
`provision.json`. When it is set, the AI calls use it, with no agent.

kochlos reads the zip in memory each time it starts (nothing is extracted) and takes only the
OAuth2 client: client id, client secret and token endpoint, from `treehub.json`, else
`provision.json`. The other entries are not even decompressed; `targets.sec`, the account's update
signing key, never leaves the machine. The three values go straight to the proxy
(`TORIZON_AI_URL`, default `https://phobos.dev.br:8091/v1`) as `x-torizon-oauth-*` headers. The
proxy checks them with the Torizon Cloud login server (an OAuth2 client credentials grant) before
it forwards anything, and keeps neither the secret nor the token. Token usage (`:ai`) is counted
per account.

Examples:

```bash
ANTHROPIC_API_KEY=sk-ant-... ./zig-out/bin/kochlos
OPENAI_BASE_URL=http://localhost:11434/v1 KOCHLOS_MODEL=qwen3:8b ./zig-out/bin/kochlos
```

Replies are streamed. While the AI thinks, the last few lines of its reasoning are shown under
the `… thinking` line, word-wrapped and redrawn as they arrive, and erased when the answer comes (`reasoning_content` or `reasoning` from OpenAI-compatible servers such as LM Studio, vLLM
and Ollama, `<think>` blocks, or Claude's summarized thinking), then "writing the answer".

With the Claude API, kochlos uses effort `low` for classifying and translating, which keeps it fast, and
`medium` for error analysis. It also turns on server-side fallback, so a declined
request is retried on a fallback model instead of failing.

### Web search

kochlos searches the web with Brave's [LLM Context API](https://brave.com/search/api/), which returns the
relevant content of the best-matching pages (text, tables, code) rather than only links. It is one HTTPS
request from kochlos itself: nothing else to install or run. Get a key from the
[Brave Search API dashboard](https://api-dashboard.search.brave.com/app/keys) (your plan must include
LLM Context) and set it:

```bash
export BRAVE_API_KEY=...
```

The search words the AI chooses are sent to Brave. A search returns up to 5 pages and about 4,096 tokens of content.

### External tools (MCP servers)

The AI can call the tools of [MCP](https://modelcontextprotocol.io) servers: issue trackers, databases,
cloud APIs, anything with an MCP server. Add one from inside kochlos:

```
:mcp add github https://api.githubcopilot.com/mcp/ -H 'Authorization: Bearer ${GITHUB_TOKEN}'
:mcp add -e API_KEY=... fs -- npx -y @modelcontextprotocol/server-filesystem /home/me
:mcp add-json time '{"command": "uvx", "args": ["mcp-server-time"]}'
:mcp import ~/.config/Claude/claude_desktop_config.json
```

A URL is a remote server (streamable HTTP, with `-H` headers); anything after `--` is a local server that
kochlos runs as a child process (stdio, with `-e` environment variables). `add-json` takes the JSON
snippet from a server's README as is, and `import` copies the servers of a Claude Desktop, Claude Code
(`.mcp.json`), Cursor or VS Code (`mcp.json`) config. A server starts at once, so you see right away
how many tools it has or why it failed.

Some remote servers want you to sign in (OAuth) instead of giving them a token. Add them by URL alone, for
example Trello:

```
:mcp add trello https://mcp.trello.com/v1
```

kochlos opens your browser, you accept there, and the server starts. Without a browser on the machine (over
SSH, or on a board), open the printed address on another one. Its last page will not load there: paste that
page's address into kochlos and press Enter. The tokens are saved in `mcp-auth.json`, next to `mcp.json`
(mode 0600), and refreshed when they expire. If a sign-in ends, `:mcp login NAME` starts it again.

#### Torizon Cloud

`:mcp torizon` adds the [Torizon Cloud MCP server](https://github.com/torizon/torizon-cloud-mcp), so the AI
can work with your devices, fleets, packages and updates:

1. In Torizon Cloud, open **Settings > Repository > Create API Client**, pick the **API V2** type and copy
   the JSON it shows (`clientId`, `clientSecret` and `tokenEndpoint`).
2. Run `:mcp torizon` and paste it. It is not shown on screen and does not enter the history.

kochlos checks the API client with Torizon Cloud, then saves it in `mcp.json` (mode 0600) as the server
`torizon`. To change the API client, run `:mcp torizon` again; `:mcp remove torizon` removes it. The client
ID and secret are sent to the MCP server (`torizon.app.br`) with each request. To cut its access, delete the
API client in Torizon Cloud.

#### Commands and settings

| Command | Action |
|---|---|
| `:mcp` | list the servers, their state and their number of tools |
| `:mcp torizon` | add [Torizon Cloud](#torizon-cloud), or change its API client |
| `:mcp tools [NAME]` | list the tools |
| `:mcp show SERVER.TOOL` | print a tool's description and arguments, as the AI gets them (long ones are cut) |
| `:mcp describe NAME TEXT` | say what the server is for, to help the AI pick its tools (no text: remove it) |
| `:mcp remove NAME` | remove a server |
| `:mcp login NAME`, `:mcp logout NAME` | sign in to a remote server with the browser (OAuth) / delete that sign-in from this machine |
| `:mcp enable NAME`, `:mcp disable NAME` | start it again / keep it off without removing it |
| `:mcp restart [NAME]` | restart one or all (a failed server stays off until then) |
| `:mcp on\|off` | let the AI use the tools or not (`KOCHLOS_MCP=0`, in the environment or saved with `:config set`, starts with it off) |

The servers come from two files, both in the usual `{"mcpServers": {...}}` format:

- `/usr/share/kochlos/mcp.json`: the system's servers, shipped with the OS image. kochlos never writes
  this file. `KOCHLOS_SYSTEM_MCP_CONFIG` picks another file.
- `~/.config/kochlos/mcp.json`: your servers, next to the config file, mode 0600.
  `KOCHLOS_MCP_CONFIG` picks another file. `:mcp add` and the other `:mcp` commands only write this file,
  and you can also edit it by hand:

```json
{
  "mcpServers": {
    "fs": { "command": "npx", "args": ["-y", "@modelcontextprotocol/server-filesystem", "/home/me"] },
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/",
      "headers": { "Authorization": "Bearer ${GITHUB_TOKEN}" },
      "description": "our company's GitHub: repos, issues and PRs of the team",
      "confirm": ["create_issue", "merge_pull_request"]
    }
  }
}
```

`:mcp` shows which file each server comes from (`system`, `yours`, or `yours*` for your changes to a
system server).

- **Replacing a system server:** a server of yours with the same name as a system server, and with a
  `command` or `url`, replaces it completely.
- **Changing a system server:** an entry of yours with neither a `command` nor a `url` changes only the
  settings it lists. For a system server, `:mcp disable` and `:mcp describe` write such an entry, for
  example `"fs": {"disabled": true}`.
- **Removing:** `:mcp remove` deletes only your entry, and the system's is used again. A system server
  cannot be removed; `:mcp disable` turns it off for you.
- **Secrets:** the system file is readable by every user, so do not put tokens in it. Use `${VAR}`
  references instead, which are filled in from each user's environment.

- `${VAR}` and `${VAR:-default}` in `command`, `args`, `env`, `url` and `headers` come from the
  environment, so tokens need not be written in the file.
- The AI is shown each tool (`server.tool`, its description and arguments), grouped by server, and
  picks one when its description covers the request, before a web search or a command. Each server's
  group also has your `description` of it (`:mcp describe`), which weighs most, and the `instructions`
  the server sends when it starts. When the AI searches the web for something a server should answer,
  describe the server. It calls a tool by replying
  `{"tool": "github.get_issue", "arguments": {...}}`. A tool runs in its server, not in your shell,
  so calls run without asking; each is shown as `⚙ server.tool {arguments}`. You are asked first
  (`Call it? [y/N/a(ll)]`) only for the tools the server marks destructive (`destructiveHint`) and those
  the server's `confirm` lists (`["*"]`: all of them), unless `:auto` is on. `autoApprove` lists tools
  that never ask, even destructive ones. The result is saved as a step the AI can search, like a command's output.
- Servers start with the first natural-language request (all at once), then keep running until kochlos
  exits. A local server runs in its own process group, so Ctrl+C at the prompt does not kill it; Ctrl+C
  during a call cancels the call. Its stderr is kept only to say why it failed.
- Not supported: the old HTTP+SSE transport (use the server's streamable HTTP URL, often ending in
  `/mcp`), OAuth sign-in where the login server does not let new programs register (pass a token as a
  header), and MCP prompts, resources and sampling.
- Every tool adds to the system prompt. With small local models, keep only the servers you need
  (`:mcp disable NAME`).

### Skills

A skill is a set of instructions you save for one kind of task, such as how to deploy to your boards or
how your team formats a report. The AI follows a skill when a request fits it. Skills come from two
folders:

- `/usr/share/kochlos/skills/`: the system's skills, shipped with the OS image.
  `KOCHLOS_SYSTEM_SKILLS_DIR` picks another folder.
- `~/.config/kochlos/skills/`: your own skills, next to the config file. `KOCHLOS_SKILLS_DIR` picks
  another folder.

If one of your skills has the same name as a system skill, yours replaces it. Each skill is a folder with
a `SKILL.md` (the Agent Skills layout), or a single `<name>.md` file:

```
~/.config/kochlos/skills/
  deploy-torizon/
    SKILL.md        the instructions
    reference.md    more files the instructions can point to
  disk-report.md
```

`SKILL.md` starts with a front matter that names the skill and says when to use it:

```markdown
---
name: deploy-torizon
description: Build and deploy an app to a Torizon device with torizoncore-builder.
---
# Steps
1. ...
```

Without a front matter, the name comes from the folder or file name, and the description is the first
line of text.

- `:skills` lists the skills and shows which folder each one comes from. `:skills show NAME` prints one. `:ctx show all` shows them in the
  system prompt.
- Every skill's instructions go in the system prompt of every request, so the AI always has them.
  It follows the skill that fits the request, even when the request does not name it.
- A skill's other files are listed under it with their full paths, but their contents are not sent.
  The AI reads one when the instructions call for it, by replying `{"skill": "<name>", "file": "<path>"}`.
  This runs without asking you and is shown as `✦ skill <name>: <file>`. Only files inside the skill's
  folder can be read this way.
- Skill instructions can take up to 48 KB of the system prompt. Skills past that limit are listed by
  name and description only, and the AI loads one (`{"skill": "<name>"}`) when its description fits.
  With small local models, keep skills short.
- Both folders are read again for each request, so a new or edited skill applies at once, with no restart.

## Use

```
~/project ❯ ls /nope                      # command: runs, fails, AI explains
✗ exit 2
  │ The directory /nope does not exist ...
  fix: ls /
  Run it? [y/N/a(ll)]
~/project ❯ show disk usage of this folder # natural language
◆ Shows the size of each item in the current directory
  $ du -sh ./*
  Run it? [y/N/e(dit)/a(ll)]
```

- `!cmd` always runs the line as a command; `?text` always treats it as natural language.
- `:why` asks the AI about the last command's output, even if the command succeeded.
- `:auto on|off` runs the commands the AI proposes (natural-language steps and `fix:` lines) without asking first; Ctrl+C on a running command still stops the task. Off by default. `:anal on|off` turns automatic error analysis on or off. `:ctx on|off` controls whether the last command and its output (the whole of it if short, otherwise the lines matching your question plus the end) go along with natural-language requests, so you can ask "which of these is the biggest?" or "fix that". `:ctx show` prints the message a request would send right now (the earlier exchanges, the last command and its output); `:ctx show <request>` shows it for that request, since the lines kept from a long output depend on it, and `:ctx show all` adds the system prompt. `:web on|off` allows or stops web searches. `:think on|off` shows or hides the AI's reasoning while it thinks. `:suggest on|off` shows or hides history suggestions while typing. `:clear` forgets the session context (the recent requests and answers sent along with new ones, and the last command), for when you change topic. `:ai` shows the backend. `:config` shows or changes the saved AI settings (see [Configure the AI](#configure-the-ai)). `:mcp` manages the MCP servers whose tools the AI may call (see [External tools](#external-tools-mcp-servers)). `:update` installs the latest release (see [Update](#update)). `:help` lists everything.
- `exit`, `:quit` or Ctrl+D leaves. `exit N` makes kochlos exit with code N.
- When you answer `e` to a suggested command, it is put on the prompt for you to edit. Answering `a`
  runs it and the rest of that request's commands without asking; the next request asks again.

### Choosing the shell: bash, zsh or xonsh

Commands run in bash by default; `KOCHLOS_SHELL` picks zsh or xonsh instead. A value that is none of
the three falls back to bash, with a warning.

#### zsh

Set `KOCHLOS_SHELL=zsh` (in the environment, or with
`:config set KOCHLOS_SHELL zsh`) to run commands in zsh. A path works too
(`KOCHLOS_SHELL=/usr/local/bin/zsh`). The banner then shows `shell: zsh`. In a zsh session:

- Lines are zsh: its syntax, options and globbing apply, and what you define stays for the rest of
  the session.
- zsh reads the files an interactive zsh reads, in the same order: `/etc/zshenv` and `~/.zshenv`, then
  for a login session (`-l`, or argv[0] starting with `-`) `zprofile`, then `zshrc`, then for a login session
  `zlogin`, and `zlogout` when the session ends. The user files are in `$ZDOTDIR` (default `$HOME`), the
  system ones in `/etc/zsh` or `/etc`. zsh is not interactive here, so a `.zshrc` that needs the line
  editor (prompt themes, key bindings) may print warnings. Those parts have no effect anyway, since
  kochlos draws the prompt and edits the line. `~/.kochlosrc` and `~/.bash_aliases` are bash files and
  are not read.
- Tab completes commands (also after `sudo`, `env`, `nohup` and the like), file names, directories after
  `cd`, `$VARIABLES` and `~user`. zsh's own completion system needs the line editor, so command-specific
  completions (`git che`) are not available yet.
- The AI is told the shell is zsh and where its syntax differs from bash.
- If zsh is missing or does not start, kochlos says so and uses bash.

#### xonsh

Set `KOCHLOS_SHELL=xonsh` (in the environment, or with
`:config set KOCHLOS_SHELL xonsh`) to run commands in [xonsh](https://xon.sh). A path
works too (`KOCHLOS_SHELL=~/.local/bin/xonsh`). The banner then shows `shell: xonsh`. In a
xonsh session:

- Lines are xonsh: shell commands and Python both work, and variables, aliases and
  functions you define stay for the rest of the session (`x = 21`, then `print(x * 2)`).
- xonsh reads its usual rc files at startup (`$XONSHRC` and `$XONSHRC_DIR`: `/etc/xonsh/xonshrc`,
  `~/.config/xonsh/rc.xsh`, `~/.xonshrc`, the `rc.d` folders). `~/.kochlosrc` and `~/.bash_aliases` are
  bash files and are not read. A slow rc file makes kochlos start slowly, as it would make xonsh.
- A login session (`-l`, or argv[0] starting with `-`) first runs `/etc/profile` and `~/.profile`
  in bash and takes the environment they leave (`PATH` and so on), so the system's login setup still
  applies. `~/.bash_logout` is not run.
- Tab completion comes from xonsh's own completer, as in xonsh itself.
- The AI is told the shell is xonsh and writes its commands in xonsh syntax.
- If xonsh is missing or does not start, kochlos says so and uses bash.

Only the prompt uses the chosen shell. `kochlos -c`, scripts and piped input still go to bash (see
below), because `ssh host cmd`, `scp` and `rsync` run the login shell that way and expect POSIX syntax.

### Arguments: a drop-in for bash

kochlos only starts its prompt when it is run as an interactive shell: with no arguments on a
terminal, or with just `-i`, `-l`/`--login` (or `-il`). A login shell (`-l`, or an argv[0] starting
with `-` as `login` and `sshd` use) first reads `/etc/profile` and the first of `~/.bash_profile`,
`~/.bash_login`, `~/.profile`, as `bash -l` does. `kochlos --version` prints kochlos's version
(set at build time with `-Dversion=`, `git describe` by default); use `bash --version` for bash's.

Every other invocation is replaced by bash with the same arguments, so programs that run
`$SHELL` get exactly what they expect:

```bash
kochlos -c 'echo hi'        # = bash -c 'echo hi'
kochlos script.sh a b       # = bash script.sh a b
echo 'ls' | kochlos         # stdin is not a terminal: = bash
```

That makes it safe as a login shell (`chsh -s /path/to/kochlos`, after adding it to
`/etc/shells`): `ssh host cmd`, `scp`, editor remote helpers and `make` keep working. Use
`kochlos -i` to get the prompt even when stdin is not a terminal. Also, for a login shell:

- If kochlos cannot start its shell session, or crashes, it restores the terminal and replaces
  itself with plain bash (a login bash if it was one), so the session goes on.
- An AI server that is down or stalls cannot freeze the prompt (see `KOCHLOS_TIMEOUT`).
- When the terminal closes or the connection drops (SIGHUP), or on SIGTERM, kochlos hangs up
  the shell session and the command it runs, and removes its output files.
- A login bash session runs `~/.bash_logout` when it ends: `exit`, Ctrl+D, `:quit` or a hangup.

### Update

`:update` installs the latest release from
[kochlos-release](https://github.com/gaiaBuildSystem/kochlos-release/releases). Each release is
tagged with the commit hash it was built from, the same hash `kochlos --version` prints, so
kochlos can tell whether a newer one exists. It then:

1. downloads the binary for this CPU (`kochlos.amd64`, `kochlos.arm64`, `kochlos.riscv64`) and
   checks it against the sha256 digest GitHub publishes for it;
2. writes it next to the running binary as `<binary>.new` and runs it once with `--version`, so
   a binary that does not start never replaces your login shell;
3. renames the running binary to `<binary>.old` and the new one into its place.

Restart the terminal to use the new version (the running session keeps the old one). To go back,
move `<binary>.old` over `<binary>`. A build that is not a published release (`-dirty`, `dev`, or
an unreleased commit) may be newer than the latest release, so kochlos asks before replacing it.
If kochlos cannot write next to its binary (`/usr/local/bin`, say), it saves the new one in
`$TMPDIR` (default `/tmp`) and prints the `sudo` commands that install it.

### Line editing and history

The prompt has its own line editor with the usual readline (emacs) keys:

| Keys | Action |
|---|---|
| Left/Right, Ctrl+B/F | move one character |
| Ctrl+Left/Right, Alt+B/F | move one word |
| Home/End, Ctrl+A/E | start/end of line |
| Up/Down, Ctrl+P/N | previous/next history entry; with text typed, only entries starting with it |
| Right, End, Ctrl+F/E | at the end of the line, accept the gray suggestion |
| Ctrl+Right, Alt+F | at the end of the line, accept the next word of the suggestion |
| Ctrl+R | search the history backwards (Ctrl+R again for older matches, Ctrl+G cancels) |
| Tab | complete; with several matches, opens a menu to pick one (see below) |
| Backspace, Delete, Ctrl+D | delete a character (Ctrl+D on an empty line leaves) |
| Ctrl+K, Ctrl+U, Ctrl+W, Alt+D | cut to end of line, to start, the word before, the word after |
| Ctrl+Y | paste the last cut text |
| Ctrl+L | clear the screen |
| Ctrl+C | discard the line |

History is saved in `~/.kochlos_history` (the last 1000 lines; set `KOCHLOS_HISTFILE` to
use another file, or to an empty value to keep history in memory only). Commands you
run from an AI suggestion are added too. Lines starting with a space are not saved.

Commands that may carry a credential never enter the history, in memory or on disk:
`:mcp add`, `:mcp add-json`, `:mcp torizon` and `:config set` of an API key with its value. Any that an older
version saved are removed from the file when kochlos starts.

Up/Down step through only the entries starting with what you typed (each command once,
newest first).

While you type a kochlos `:command`, the rest of it is shown in gray after the cursor
(`:sug` shows `gest`): what Tab would insert, or the part all the matches share.

With history suggestions on (`:suggest on`, or `KOCHLOS_SUGGEST=1` in the
environment or saved with `:config set KOCHLOS_SUGGEST 1`), the latest history entry that
starts with the line is shown in gray instead, like PowerShell's PSReadLine
or fish: Right or End accepts it, Ctrl+Right/Alt+F one word of it, and anything else just
keeps typing. They are off by default because they put old commands on the screen without
being asked, a token or password you once typed included.

### Tab completion

Tab completes like bash does: commands, file names, `$VARIABLES`, `~user`, and
the arguments of any command that has a bash completion (`git che`, `systemctl sta`,
`ssh -o Conn`, `tar --directory=`). The completions come from the bash session, which
loads [bash-completion](https://github.com/scop/bash-completion) the first time you
press Tab if it is installed (`/usr/share/bash-completion/bash_completion`). Completions
defined with `complete` in `~/.bash_aliases` or `~/.kochlosrc` work too. File names with
spaces or quotes are escaped, or quoted the way you started (`"My Do` + Tab gives
`"My Documents/`).

When there are several matches, Tab inserts what they have in common and opens a
menu below the line: Tab or Down selects the next match, Shift+Tab or Up the previous
one, Right/Left move a column. The selected match is put into the line and highlighted
in the menu. Enter takes it, Esc (or Ctrl+G) goes back to what you typed, and any other
key closes the menu and goes on editing (so `/` after a directory continues into it).
Long menus scroll. Descriptions that some completions provide (docker, gh, kubectl,
podman and other cobra-based tools) are shown next to the matches but not inserted.

In a zsh session completion is simpler: see [Choosing the shell](#choosing-the-shell-bash-zsh-or-xonsh).
In a xonsh session the matches come from xonsh's completer, already quoted the way xonsh quotes them.
Matches that start with what you typed are listed first; xonsh's looser matches are only listed when
there are none.

After `:`, Tab completes kochlos's own commands. Lines starting with `?`
are not completed.

### How a line is classified

1. If the first word is not an alias, function, builtin or program in the shell (`type -t`; in
   zsh, `whence -w`; in xonsh, an alias, program, Python keyword or Python name), the line is natural language. This also catches typos such as `gti status`, which the AI corrects.
2. If it is a known command and the line has flags, pipes, redirections, `$`
   and so on, or three words or fewer, it is a command.
3. Otherwise, for example `find all the big files in my home`, the AI decides. kochlos never asks the AI
   about lines starting with `echo`, `printf` or `git`.

## How it works

bash runs as a child process with its commands coming from a pipe, so it stays
non-interactive and never prints its own prompt. Its stdout and stderr go to a PTY.
Each command runs as `eval "$cmd" 0</dev/tty`, so it gets the PTY as stdin too. When the
command finishes, bash writes its exit code and working directory to a separate control
pipe (fd 3), so kochlos knows exactly when a command is done. Output never needs to be
scanned for markers. At the prompt, kochlos's own line editor (`src/editor.zig`) reads keys in raw
mode. Tab sends the words around the cursor to bash (as `COMP_WORDS`, `COMP_CWORD`, `COMP_LINE`,
`COMP_POINT`), which runs the command's completion function and returns the candidates on the
control pipe (`src/complete.zig`). Each command's full output is also written to a file in a private
directory (`$XDG_RUNTIME_DIR/kochlos-<pid>`, else `$TMPDIR` or `/tmp`; up to 256 MiB per
command). The AI's lookups read these files (`src/inspect.zig`). Web searches (`src/brave.zig`) are a GET to
`api.search.brave.com/res/v1/llm/context`; the result is turned into plain text and written to the same directory
as a new step. A task's files are
deleted when it ends, and the directory when kochlos exits. While a command runs, kochlos keeps the terminal in raw mode and forwards keystrokes to it. Window resizes are passed on to the PTY.

zsh is run the same way (`zsh -s`, with the same command wrapper); what differs between the two shells
(startup files, the command lookup, tab completion, what the AI is told) is in `src/dialect.zig`,
`src/shell.zig` and `src/complete.zig`.

xonsh reads all of its input before it runs any of it, so it cannot be fed commands that way.
For a xonsh session kochlos starts `xonsh --no-rc -c` with a small driver
([`src/xonsh_driver.py`](src/xonsh_driver.py)) that runs inside xonsh. It reads length-prefixed requests
from the pipe (start up, run a command, what is this word, complete this line), runs each command with
`execx` and the PTY as its stdin, and answers on the same control pipe in the same format.

## Limitations

- A slow completion function (for example one that queries a remote host) blocks the prompt until it
  finishes. Ctrl+C does not interrupt it.
- Double-width characters (CJK, most emoji) can misplace the cursor while editing.
- Anything you type while a command is still running goes to that command, as
  keystrokes. In a normal shell it would wait and appear at the next prompt.
- Ctrl+Z is disabled, because the shell has no job control here and a stopped command would hang the session.
- Your `~/.bashrc` is not loaded, because most `.bashrc` files exit early in non-interactive shells. Put
  aliases in `~/.kochlosrc` or `~/.bash_aliases`.
