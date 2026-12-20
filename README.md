# claude-run

Run Claude Code against Anthropic's cloud API or a local Ollama model, either
directly or inside a Docker container for filesystem isolation.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) (for `--sandbox`)
- [Ollama](https://ollama.com/) running locally (for `--api local`)
- [Claude Code](https://claude.com/claude-code) installed (`npm install -g @anthropic-ai/claude-code`)

## Setup (new machine)

```bash
git clone <this-repo> claude-run
cd claude-run
./setup.sh
```

`setup.sh` is idempotent (safe to re-run) and handles:
- Checking Docker/Claude Code are installed and Docker is running
- Installing Ollama via Homebrew if it's missing (or pointing you to the
  manual installer if Homebrew isn't available)
- Setting Ollama's performance env vars via `launchctl setenv`
  (`OLLAMA_FLASH_ATTENTION`, `OLLAMA_KV_CACHE_TYPE`, `OLLAMA_KEEP_ALIVE`) and
  restarting Ollama so they take effect. A LaunchAgent
  (`~/Library/LaunchAgents/com.claude-run.ollama-env.plist`) sets them again at
  every login, so they survive reboots. Check them with
  `launchctl getenv OLLAMA_FLASH_ATTENTION`.
- Optionally raising the GPU memory limit (`iogpu.wired_limit_mb`) to total RAM
  minus 8 GB, for models too large for the macOS default. Needs sudo. A
  LaunchDaemon (`/Library/LaunchDaemons/com.claude-run.gpu-wired-limit.plist`)
  sets it again at every boot.
- Detecting a host UID mismatch against the Dockerfile and offering to fix it
- Building the `claude-run` image (**required on every machine**:
  Docker images aren't portable through git, only the Dockerfile is. Each
  machine builds its own image from it.)
- Adding a `source` line to `~/.zshrc` (once; the script checks first)
- Optionally pulling the default `qwen3-coder` Ollama model

After it finishes: `source ~/.zshrc` (or open a new terminal), then try
`claude --api local`.

### Manual setup (if you'd rather not run the script)

1. Install Ollama: `brew install --cask ollama`, or download from
   [ollama.com](https://ollama.com/download).
2. Set performance env vars and restart Ollama so they take effect:
   ```bash
   launchctl setenv OLLAMA_FLASH_ATTENTION 1
   launchctl setenv OLLAMA_KV_CACHE_TYPE q8_0
   launchctl setenv OLLAMA_KEEP_ALIVE 60m
   osascript -e 'quit app "Ollama"'
   open -a Ollama
   ```
3. Check your host UID (`id -u`); if it's not `501`, edit the `useradd -u 501`
   line in `Dockerfile` to match.
4. `docker build -t claude-run .`
5. Add `source /path/to/claude-run.zsh` to `~/.zshrc`, then
   `source ~/.zshrc`.
6. `ollama pull qwen3-coder`

## Usage

```bash
claude                                              # cloud (Anthropic)
claude --sandbox                                    # cloud, Docker-isolated, bypass permissions
claude --api local                                  # llama.cpp (qwen3-coder), --bare + --exclude-dynamic-system-prompt-sections
claude --api local --model qwen2.5-coder:14b         # llama.cpp, different model
claude --api local --sandbox                        # llama.cpp, Docker-isolated, --bare + --exclude-dynamic-system-prompt-sections + bypass permissions
claude --api deepseek                               # external API (DeepSeek), needs $DEEPSEEK_API_KEY
claude --api deepseek --sandbox                     # external API, Docker-isolated, bypass permissions
claude --api kimi                                   # external API (Kimi k3, 1M), needs $KIMI_API_KEY
claude --api kimi-k2.7                              # external API (Kimi k2.7-code, 256K); needs Thinking ON (Tab)
```

`--api <backend>` picks where requests go; `--sandbox` is orthogonal and adds
Docker isolation to any of them. All native `claude` flags (`--resume`,
`--permission-mode <mode>`, etc.) pass through normally, e.g.:
```bash
claude --sandbox --resume
claude --api local --permission-mode plan
```

### Flags and defaults

| Flag | Effect | Default |
|---|---|---|
| `--api <backend>` | Pick where requests go: `local` (llama.cpp or Ollama) or a hosted provider (`deepseek`, `kimi`, `kimi-k2.7`). See below | cloud (Anthropic) |
| `--local` | Same as `--api local` | n/a |
| `--engine <name>` | Local model server under `--api local`: `llamacpp` or `ollama`. Errors with any other `--api` | `llamacpp` |
| `--sandbox` | Run inside the `claude-run` Docker container | off |
| `--model <name>` | Model to use (sets the local model under `--api local`; overrides the primary model under a hosted `--api`) | `qwen3-coder` |
| `--no-bare` | Disable `--bare` (skips tool calls to run faster). See below | n/a |
| `--no-exclude-dynamic-system-prompt-sections` | Disable `--exclude-dynamic-system-prompt-sections` (drops dynamic prompt sections). See below | n/a |
| `--no-skip-permissions` | Disable `--dangerously-skip-permissions`. See below | n/a |

**`--bare` (Claude Code's minimal-tools mode) is on by default whenever
`--api local` is used** (`claude --api local` and `claude --api local --sandbox`),
since local models are much slower once Claude Code's full tool schema is loaded.
Opt out with `--no-bare` if you want tools available on a local model:
```bash
claude --api local --no-bare
claude --api local --sandbox --no-bare
```

**With `--engine ollama`, Ollama unloads the model when `claude` exits.** The wrapper runs
`ollama stop <model>` on exit, so the model's memory (about 45 GB for
`qwen3-coder` at a 262144 context) is freed at once instead of after
`OLLAMA_KEEP_ALIVE`. Another session that uses the same model keeps working:
Ollama loads it again on that session's next request. If the shell dies
without exiting normally, `OLLAMA_KEEP_ALIVE` still unloads it later.

**`--exclude-dynamic-system-prompt-sections` is on by default whenever
`--api local` is used** (`claude --api local` and `claude --api local --sandbox`),
dropping the dynamic (per-run) sections of Claude Code's system prompt to keep
the prompt smaller for local models. Opt out with
`--no-exclude-dynamic-system-prompt-sections`:
```bash
claude --api local --no-exclude-dynamic-system-prompt-sections
claude --api local --sandbox --no-exclude-dynamic-system-prompt-sections
```

**`--dangerously-skip-permissions` is on by default whenever `--sandbox` is
used** (`claude --sandbox` and `claude --api <backend> --sandbox`), since the
Docker container provides a real filesystem boundary that makes bypass mode
reasonable there. It is **not** applied to `--api local` without `--sandbox` (no
container boundary, so normal permission prompting still applies). Opt out with
`--no-skip-permissions`:
```bash
claude --sandbox --no-skip-permissions
claude --api local --sandbox --no-skip-permissions
```

**Default permission mode / plan mode:** use the native `--permission-mode`
flag (accepts `default`, `acceptEdits`, `plan`, `bypassPermissions`), e.g.
`claude --api local --permission-mode plan`. This can conflict with
`--dangerously-skip-permissions` in a sandboxed mode. If both are present,
skip-permissions takes precedence.

### llama.cpp (the default `--api local` engine)

`--api local` sends requests to llama.cpp's `llama-server` by default. Use
`--engine ollama` to send them to Ollama instead. The `--bare` and
`--exclude-dynamic-system-prompt-sections` defaults apply to both engines.
Ollama is still used to download models (`ollama pull`).

```bash
claude --local
claude --local --model qwen2.5-coder:14b
claude --local --engine ollama
```

**Server lifetime.** If a `llama-server` you started yourself is running, the
wrapper uses it and leaves it running. Otherwise it starts one in the
background and stops it when `claude` exits. If you close the terminal window
instead, a watcher stops the server within about 5 seconds. Startup waits
until the model is loaded (several seconds; longer on a cold disk). Server
output goes to `~/.cache/claude-run/llama-server.log`.

Two sessions share one server. If the session that started the server exits
first, the other session loses its server.

**Model.** The wrapper loads the GGUF file that Ollama downloaded for
`--model` (default `qwen3-coder`). It reads Ollama's manifest files directly,
so Ollama does not need to be running. Before it starts the server, it runs
`ollama stop <model>` so the model is not held in memory twice.

**Port and context.** The wrapper asks macOS which port the server listens
on, because the default changed between llama.cpp versions (8080, then 9931).
It reads the context window from `/props` and passes it to Claude Code as
`CLAUDE_CODE_MAX_CONTEXT_TOKENS`.

**Overrides** (only used when the wrapper starts the server):

| Variable | Default |
|---|---|
| `CLAUDE_RUN_LLAMA_SERVER` | `~/Documents/llama.cpp/build/bin/llama-server`, or `llama-server` on `PATH` (for example from `brew install llama.cpp`) if that file is missing |
| `CLAUDE_RUN_LLAMACPP_MODEL` | the Ollama GGUF for `--model` |
| `CLAUDE_RUN_LLAMACPP_CONTEXT` | `65536` |

To run the server yourself instead (for example, to watch its log live):
```bash
~/Documents/llama.cpp/build/bin/llama-server \
  -m ~/.ollama/models/blobs/sha256-<digest> --jinja -c 65536 -fa on --alias qwen3-coder
```

This needs `curl`, `jq`, and `lsof`.

### External APIs (hosted `--api` backends)

Besides `local` (covered above), `--api` can route Claude Code to a
hosted Anthropic-compatible API. Each backend's environment is set inline per
invocation and never exported, so backends never leak into each other or into a
later plain `claude`.

Known hosted providers: **`deepseek`**, **`kimi`**, **`kimi-k2.7`**. Each errors
if its key env var is unset.

**DeepSeek.** Set your key first (get it from the
[DeepSeek Platform](https://platform.deepseek.com/)):
```bash
export DEEPSEEK_API_KEY=sk-...   # in ~/.zshrc or a secrets file
```
Then:
```bash
claude --api deepseek                          # starts on Pro
claude --api deepseek --model deepseek-v4-flash # start on a different model
claude --api deepseek --sandbox                # same, Docker-isolated (bypass permissions on)
```
In-session, `/model` flips models live: the **Opus** alias is Pro, the
**Sonnet** alias is Flash. Both are ~1M-context models, and the wrapper declares
that to Claude Code so it doesn't assume 200K.

**Kimi (Moonshot).** Set your key first (get it from the
[Kimi Open Platform](https://platform.moonshot.ai/)):
```bash
export KIMI_API_KEY=sk-...
```
Two presets, split by model context window. Each declares its real window to
Claude Code (1M for k3, 256K for k2.7) so compaction is sized correctly:
```bash
claude --api kimi         # kimi-k3, 1M context; thinking on by default, works out of the box
claude --api kimi-k2.7    # kimi-k2.7-code, 256K context
```
Under `kimi-k2.7`, `/model` flips models live: the **Opus** alias is
`kimi-k2.7-code` (quality), the **Sonnet** alias is `kimi-k2.7-code-highspeed`
(about 5-6x faster output). `kimi` (k3) is a single model.

**`kimi-k2.7` needs Thinking ON.** Press Tab in Claude Code to turn Thinking on
before working. With thinking off, both k2.7 models reject requests. `kimi`
(k3) has thinking on by default and needs no extra step.

**Switching models in-session.** The endpoint is fixed for the whole session:
every request goes to the backend you launched with, and you cannot reach real
Anthropic models mid-session (quit and run plain `claude` for those). `/model`
only reselects among the provider models mapped above. You cannot switch across
context-window sizes mid-session (Kimi k3 vs k2.7), because the assumed context
window is one value per session; use a different `--api` preset for that.

`--bare` and `--exclude-dynamic-system-prompt-sections` apply only to
`--api local` (they are local-model tweaks), not to hosted providers.
`--dangerously-skip-permissions` still follows the usual rule: on by default
only when `--sandbox` is present.

**Reasoning effort.** Hosted backends launch at `--effort xhigh`, a *soft*
default: change it for the session with `/effort`, or change the launch default
with `$CLAUDE_RUN_EFFORT`. (The wrapper uses the `--effort` flag, not
`CLAUDE_CODE_EFFORT_LEVEL`, because that env var would lock `/effort` out.)
`--api local` sets no effort default.

**Context window.** For each backend the wrapper sets
`CLAUDE_CODE_MAX_CONTEXT_TOKENS` so Claude Code uses the model's real window
instead of assuming 200K for these unrecognized model names. For `--api local`
with llama.cpp, the wrapper reads it from the server. With `--engine ollama`
the value is `$CLAUDE_RUN_LOCAL_CONTEXT` (default `262144`); set it to what your
Ollama actually serves (`ollama ps` shows the loaded context).

**Adding a hosted provider:** edit the `case "$api_provider"` block in
`claude-run.zsh`. Each provider sets a base URL, the name of the env
var holding its key, and its model names.

### First run of `--sandbox`

The first time you run `claude --sandbox` on a machine, it will prompt you to
log in (the container can't access credentials stored in macOS Keychain, only
what's in `~/.claude.json` on disk). Complete the login flow once; subsequent
runs from directories where you've already authenticated should not require
re-login within the same container's lifetime, but note this setup uses
`--rm` (ephemeral containers), so **you may need to log in again per fresh
container** depending on where your session state actually persists. See the
"Known limitations" section below.

## Known limitations

- **`--sandbox` UID coupling:** the Docker image's `agent` user is built with
  a hardcoded UID (default `501`) to match typical macOS single-user setups.
  If you're on a machine with a different primary UID, update the Dockerfile
  before building, or `~/.claude`/`~/.claude.json` mounts may show ownership
  mismatches.
- **Login persistence:** full session credentials for `--sandbox` mode may not
  be fully captured by `~/.claude.json` alone (some auth state may live in
  macOS Keychain, which isn't mountable into a Linux container). If you hit
  repeated login prompts, consider running a **named, non-`--rm` container**
  for `--sandbox` mode instead, so login state persists across runs:
  ```bash
  docker run -it --name claude-run-persistent -v "$(pwd)":/work claude-run
  # later:
  docker start -ai claude-run-persistent
  ```
  Trade-off: a persistent named container is tied to the directory it was
  first created in.
- **`--model` is meaningful with `--api`.** Under `--api local` it picks the
  Ollama model; under a hosted `--api` it overrides the provider's primary
  model. Passing it in plain cloud or `--sandbox`-only mode is silently ignored.
- **`--bare` and `--dangerously-skip-permissions` have different defaults per
  mode.** See the flags table under Usage. When unsure what an invocation will
  run, read the `case "$api_provider"` block in the function source.
