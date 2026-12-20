# config

Workstation setup and tool configuration for my Ubuntu machine. `setup.sh` bootstraps a fresh install and then links the config files in this repo into the places each tool expects them, so one clone keeps the system, the editor and the agent CLIs in sync.

`AGENTS.md` holds the global instructions I give every agent, and the script links it into the global instruction locations for Copilot, OpenCode, Antigravity, T3 Code, Codex, Cline, Devin and the universal `~/.agents` directory. `skills.json` is the registry of global skill packages installed with `bunx skills add`, and the tool configs live next to it: `gemini/config/mcp_config.json` for Antigravity, `opencode.jsonc` for OpenCode, `zed/` for the Zed editor, and `codex/config.toml`, `copilot/mcp-config.json` and `kiro/settings/mcp.json` for the Codex, Copilot and Kiro CLIs.

## Usage

Run the full bootstrap on Ubuntu 26.04+ (AMD64):

```bash
./setup.sh
```

Two narrower modes are useful when the machine is already set up:

```bash
./setup.sh --symlinks-only   # only link AGENTS.md and tool configs
./setup.sh --skills-only     # only install global skills from skills.json
```

Re-running is safe. Packages already installed are skipped, and a link that already points at the right file is left alone, while a real file in the way is backed up before being replaced.
