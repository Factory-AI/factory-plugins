# AgentMemory

AgentMemory saves useful project context and retrieves it in later coding sessions. The plugin includes 18 skills, lifecycle hooks, and MCP tools for saving, searching, and managing memory.

## Setup

Use a current Droid CLI with `git-subdir` support, Node.js 20 or newer, npm and Git. Start the server in a separate terminal and leave it running.

```bash
npx -y @agentmemory/agentmemory@0.9.40
```

Install the plugin in a second terminal.

```bash
droid plugin marketplace add https://github.com/Factory-AI/factory-plugins
droid plugin install agentmemory@factory-plugins
```

Start a new Droid session. Ask it to save a project preference, then retrieve that preference in another session using the memory tools.

The default server address is `http://localhost:3111`. Set `AGENTMEMORY_URL` before starting Droid to use another server. Loopback connections discover the local daemon credential automatically. For a remote server, use HTTPS and supply `AGENTMEMORY_SECRET` through the environment. Never put credentials in the plugin manifest.

## What is installed

This catalog pins the [AgentMemory 0.9.40 plugin](https://github.com/rohitg00/agentmemory/tree/43a6748da1d8237b271fe6263e18e6311bc77198/plugin). Droid loads its skills, hooks and MCP configuration through Claude Code plugin compatibility. The plugin includes a prebuilt Node.js bridge.

The bridge lists the tools enabled on your server. If the server is unavailable, tool calls report the failure without writing to a separate store.

## Data and support

Hooks send prompts and tool activity to the configured AgentMemory server. Local capture queues may retain events while that server is unavailable. Use the memory governance tools to inspect or delete saved data. Review [AgentMemory's documentation](https://github.com/rohitg00/agentmemory#readme) before enabling capture.

[Source and license](https://github.com/rohitg00/agentmemory) · [Support](https://github.com/rohitg00/agentmemory/issues)
