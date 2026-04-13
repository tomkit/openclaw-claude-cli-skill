---
name: claude-cli-provider
description: Configure OpenClaw to use Claude Code CLI as its LLM provider, routing all agent calls through a Claude subscription instead of the Anthropic API. Use when setting up OpenClaw with Claude subscription auth, calling openclaw agent from scripts, or debugging claude-cli backend issues.
homepage: https://github.com/openclaw/openclaw
metadata:
  {
    "openclaw":
      {
        "emoji": "🔑",
        "requires":
          {
            "anyBins": ["claude", "openclaw"],
          },
      },
  }
---

# Claude CLI Provider for OpenClaw

Route OpenClaw agent calls through the Claude Code CLI (`claude -p`) using your Claude subscription. Zero API credits.

## When to Use

- Setting up OpenClaw to use a Claude subscription instead of API key billing
- Calling `openclaw agent` from TypeScript/Node.js automation scripts
- Debugging "Not logged in", empty output, or hanging process issues with the claude-cli backend

## Setup

### 1. Set the model

```bash
openclaw config set agents.defaults.model.primary "claude-cli/claude-sonnet-4-6"
openclaw gateway restart
```

Available: `claude-cli/claude-sonnet-4-6`, `claude-cli/claude-opus-4-6`, `claude-cli/claude-haiku-4-5`

### 2. Verify

```bash
openclaw models list
# → claude-cli/claude-sonnet-4-6  text+image  195k  default,configured

openclaw agent --local --session-id "test" --message "say hello"
# → responds via subscription, no API key needed
```

### 3. Increase watchdog timeout (optional)

The claude-cli backend kills the agent if no stdout is produced for 10 minutes. For long-running research tasks:

```bash
openclaw config set agents.defaults.cliBackends '{"claude-cli":{"command":"claude","reliability":{"watchdog":{"fresh":{"noOutputTimeoutMs":1800000}}}}}'
openclaw gateway restart
```

## Required Source Fix

The claude-cli backend leaves MCP handles open after the agent completes, preventing Node from exiting. Apply this one-line fix:

**File:** `src/commands/agent-via-gateway.ts`

```ts
// Find this block:
if (opts.local === true) {
    return await agentCommand(localOpts, runtime, deps);
}

// Replace with:
if (opts.local === true) {
    await agentCommand(localOpts, runtime, deps);
    process.exit(0);
}
```

Then rebuild: `pnpm run build && openclaw gateway restart`

## Calling from TypeScript

The claude-cli backend outputs to **stderr**, not stdout. Use `spawnSync` and combine both streams:

```ts
import { spawnSync } from "child_process";

function runAgent(prompt: string, cwd: string): any {
  const result = spawnSync("openclaw", [
    "agent", "--local", "--json", "--thinking", "medium",
    "--session-id", `task-${Date.now()}`,
    "--message", prompt,
  ], {
    cwd,
    encoding: "utf-8",
    timeout: 15 * 60 * 1000,
    maxBuffer: 50 * 1024 * 1024,
    stdio: ["pipe", "pipe", "pipe"],
  });

  if (result.error) throw result.error;

  // CRITICAL: combine stdout + stderr
  const raw = (result.stdout || "") + (result.stderr || "");

  // Strip ANSI color codes
  const cleaned = raw.replace(/\x1b\[[0-9;]*m/g, "");

  // Extract JSON envelope
  const jsonStart = cleaned.indexOf("{");
  if (jsonStart === -1) throw new Error(`No JSON in output (${raw.length} bytes)`);
  return JSON.parse(cleaned.slice(jsonStart));
}
```

### Response envelope

```json
{
  "payloads": [
    { "text": "Agent response text", "mediaUrl": null }
  ],
  "meta": {
    "durationMs": 12345,
    "agentMeta": {
      "provider": "claude-cli",
      "model": "claude-sonnet-4-6",
      "usage": { "input": 100, "output": 500, "cacheRead": 50000 }
    }
  }
}
```

### Why not execFileSync?

`execFileSync` only captures stdout. The claude-cli backend writes the JSON envelope to stderr. Using `execFileSync` returns an empty string.

### Why strip ANSI?

The output starts with colored log lines like `[agent/cli-backend] cli exec: provider=claude-cli`. These must be removed before `JSON.parse` can find the envelope.

## Automated Environments

When running from launchd, cron, or CI, set the `USER` environment variable. Without it, Claude Code cannot resolve its auth session:

```
USER=your-username
HOME=/Users/your-username
PATH=/Users/your-username/.local/bin:/opt/homebrew/bin:/usr/local/bin:/usr/bin:/bin
```

## Gotchas

| Symptom | Cause | Fix |
|---------|-------|-----|
| "Not logged in" | Missing `USER` env var | Set `USER` in environment |
| Empty agent output | Using `execFileSync` | Use `spawnSync`, combine stdout+stderr |
| JSON parse fails | ANSI codes in output | Strip with `.replace(/\x1b\[[0-9;]*m/g, "")` |
| Process hangs forever | MCP handles prevent exit | Apply `process.exit(0)` fix |
| "No output for 600s" killed | Watchdog timeout | Increase `noOutputTimeoutMs` in config |
