# Local Ollama LLM from Old Laptop

Run [Ollama](https://ollama.com) on an old laptop and use it from [OpenCode](https://opencode.ai) on your main laptop, over a private [NetBird](https://netbird.io) network.

> **Status:** The remote connection works. Using a small local model as a delegated code-review subagent **did not work reliably**. See [Results](#results).

## Contents

- [How it works](#how-it-works)
- [Requirements](#requirements)
- [Setup](#setup)
- [Reviewer subagent (experimental)](#reviewer-subagent-experimental)
- [Results](#results)
- [Troubleshooting](#troubleshooting)
- [Security](#security)
- [Uninstall](#uninstall)

## How it works

```mermaid
flowchart LR
    A["Main laptop<br/>OpenCode, project, tests"]
    subgraph Old["Old laptop"]
        B["Windows Firewall<br/>Allow main client only"]
        C["Port proxy<br/>SERVER_IP:11434"]
        D["Ollama<br/>127.0.0.1:11434"]
        B --> C --> D
    end
    A -->|"NetBird / TCP 11434"| B
```

Your project files and test execution stay on the main laptop. Prompts, including any code OpenCode puts in them, are sent to the old laptop, which runs the model.

## Requirements

| | Main laptop | Old laptop (server) |
|---|---|---|
| OS | Windows 11 | Windows 11 |
| Software | NetBird, OpenCode | NetBird, Ollama |
| Tested hardware | Not recorded | i5-6300U (2 cores, 4 threads), 16 GB RAM, Intel HD 520 |

Tested with OpenCode 2.2.5 and NetBird 0.85.1 (December 2026). Other versions may behave differently.

## Setup

In the commands below, replace these placeholders with your own values:

| Placeholder | Meaning |
|---|---|
| `SERVER_IP` | NetBird IP of the old laptop |
| `CLIENT_IP` | NetBird IP of the main laptop |

### 1. Connect both laptops with NetBird

Install NetBird on both laptops and sign in to the same account. Turning on two-factor authentication is recommended. Check that both show as online, and note their NetBird IPs.

### 2. Restrict access in NetBird

In the NetBird dashboard:

1. Create a group `llm-server` and add the old laptop.
2. Create a group `trusted-clients` and add the main laptop.
3. Create a policy: source `trusted-clients`, destination `llm-server`, protocol TCP, port `11434`.

The policy only restricts access if no broader policy also allows it. The tested setup disabled the `Default` policy. **Check what your other devices depend on before you disable it.**

**Things to keep in mind regarding NetBird:**
- NetBird policies are allow policies, not firewall-style allow/deny rules with priority.
- A broad policy that allows all peers can undermine the intended restriction.
- The intended policy should be unidirectional: trusted-clients → llm-server, TCP port 11434.
- Keep the Windows Firewall rule as a second restriction, allowing only the main laptop's NetBird IP.

### 3. Install Ollama and pull a model (old laptop)

```powershell
ollama pull qwen2.5-coder:0.5b
ollama list
```

The experiment also used `huihui_ai/gemma-4-abliterated:e2b` and `:e4b`. These are community models with safety refusals removed, so choose an official model if you don't need that.

### 4. Keep Ollama on localhost (old laptop)

In PowerShell **as Administrator**:

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_HOST", "127.0.0.1:11434", "Machine")
```

Quit Ollama from the system tray and start it again (or reboot), then check:

```powershell
Get-NetTCPConnection -LocalPort 11434 -State Listen | Select-Object LocalAddress, LocalPort, State
Invoke-RestMethod http://127.0.0.1:11434/api/tags
```

The listener on port 11434 should be `127.0.0.1`.

### 5. Increase the context length (old laptop)

> This step was **not part of the original test**.

Ollama [defaults to a 4k context](https://docs.ollama.com/context-length) with less than 24 GiB of VRAM and recommends at least 16,000 tokens or 32,000 for coding tools. A small context can break agent tool use.

```powershell
[Environment]::SetEnvironmentVariable("OLLAMA_CONTEXT_LENGTH", "16000", "Machine")
```

Restart Ollama, send a request, and run `ollama ps` to check the `CONTEXT` column. A larger context uses more memory and can be slower. A model may also support less than 32,000. On a 16 GB machine you may need a smaller value.

### 6. Forward the NetBird address to Ollama (old laptop)

As Administrator:

```powershell
netsh interface portproxy add v4tov4 listenaddress=SERVER_IP listenport=11434 connectaddress=127.0.0.1 connectport=11434
netsh interface portproxy show all
```

### 7. Add a firewall rule (old laptop)

As Administrator:

```powershell
New-NetFirewallRule `
  -DisplayName "Ollama-NetBird-Client-Only" `
  -Direction Inbound `
  -Action Allow `
  -Protocol TCP `
  -LocalAddress SERVER_IP `
  -LocalPort 11434 `
  -RemoteAddress CLIENT_IP `
  -Profile Any
```

### 8. Test the connection (main laptop)

```powershell
Test-NetConnection SERVER_IP -Port 11434
Invoke-RestMethod http://SERVER_IP:11434/api/tags
```

The second command should list the models on the old laptop.

### 9. Configure OpenCode (main laptop)

Back up your config if you already have one:

```powershell
Copy-Item "$HOME\.config\opencode\opencode.json" "$HOME\.config\opencode\opencode.json.backup"
```

Merge this into `%USERPROFILE%\.config\opencode\opencode.json`. Don't replace your existing settings.

```json
{
  "providers": {
    "ollama": {
      "settings": {
        "baseURL": "http://SERVER_IP:11434/v1"
      }
    }
  }
}
```

Then run `opencode models`, start OpenCode, and pick your Ollama model in the model selector. In 2.2.5, `opencode --model` was not accepted. OpenCode 1.x uses a [different config format](https://opencode.ai/v1/docs/providers.md).

## Reviewer subagent (experimental)

The goal was for the main agent to delegate review and testing to a custom subagent, `ponytail-reviewer`, running `ollama/qwen2.5-coder:0.5b`. It lives at `%USERPROFILE%\.config\opencode\agents\ponytail-reviewer.md`. The agent file itself is not included in this guide.

It was instructed to:

- Read source files and look for bugs and missing edge cases
- Create or extend tests, only in test files
- Run approved test commands and report the real output
- Never edit production code, overwrite or delete tests, install dependencies, change configuration, commit, or push

Permissions: read and search allowed; `.env` files denied (`.env.example` allowed); test-file edits allowed; shell and external directories ask first.

A write permission on test files does not stop existing tests from being overwritten. Enforce that with tool or filesystem restrictions, or review each change. Automatic invocation after implementation (requested through `AGENTS.md`) was never verified.

The configured model was Qwen2.5-Coder 0.5B, but the exported delegated-session log did not independently identify the runtime model used by the reviewer child session. The configured model and the model actually used during execution should not be treated as independently verified facts.

### Test it in stages

1. A read-only task
2. Creating one new test file
3. Running one approved test command

After each stage, check the session export to confirm the **subagent**, not the main agent, made the tool calls.

### Test case

```python
def calculate_discount(price, percentage):
    if price < 0:
        raise ValueError("Price cannot be negative")
    return price * (1 - percentage / 100)
```

The bug: `percentage` is never validated. If the valid range is 0 to 100, a good reviewer should write tests like these. They **fail on the code above** until it is fixed.

```python
import unittest
from calculator import calculate_discount

class TestCalculateDiscount(unittest.TestCase):
    def test_valid_discount(self):
        self.assertAlmostEqual(calculate_discount(100, 20), 80.0)

    def test_negative_percentage_is_rejected(self):
        with self.assertRaises(ValueError):
            calculate_discount(100, -1)

    def test_percentage_above_100_is_rejected(self):
        with self.assertRaises(ValueError):
            calculate_discount(100, 101)

if __name__ == "__main__":
    unittest.main()
```

```powershell
python -m unittest -v
```

## Results

| Test | Outcome |
|---|---|
| Remote Ollama API over NetBird | Worked |
| `ponytail-reviewer` subagent | **Failed:** returned malformed or echoed text instead of using tools. The main agent wrote and ran 10 tests itself. |
| Gemma 4 E2B used directly as the `build` agent | Read, wrote, and ran tests (3 passed), but two tests asserted the buggy behavior as correct |

Performance on the old laptop (CPU only):

| Measure | Value |
|---|---|
| E4B speed, direct API, short prompt | 6.33 tokens/s |
| E2B speed, direct API, short prompt | 10.73 tokens/s |
| E2B OpenCode session | About 10 min 11 s |
| CPU and RAM during inference | 100% CPU, about 12–13 GB RAM |
| Network latency | About 2.87 ms |

This hardware suits background experiments, not interactive code review.

## Troubleshooting

| Problem | What to check |
|---|---|
| Peer offline | Both laptops are connected to NetBird |
| Port 11434 unreachable | NetBird policy, firewall IPs, `netsh interface portproxy show all` |
| Stops working after a reboot | Ollama is running, the IP Helper service (`iphlpsvc`) is running, the NetBird IP is unchanged |
| Port opens but API fails | `Invoke-RestMethod http://127.0.0.1:11434/api/tags` on the old laptop; use the IP address, not the NetBird hostname |
| Model missing in OpenCode | `baseURL` ends in `/v1`; model appears in `ollama list` |
| Reviewer echoes commands or returns garbled text | Context length (step 5); try a different tool-capable model |
| Very slow | `ollama ps`, Task Manager; use a smaller model or context |
| Tests pass but the bug remains | Tests must require invalid input to be rejected |

## Security

- Don't set `OLLAMA_HOST` to `0.0.0.0` as a shortcut. The Ollama API has no built-in authentication.
- Keep the NetBird policy and firewall rule limited to one client and one port.
- Review model-generated commands before running them.
- Never commit API keys, real IPs, or session exports containing private data.

## Uninstall

On the old laptop, as Administrator:

```powershell
netsh interface portproxy delete v4tov4 listenaddress=SERVER_IP listenport=11434
Remove-NetFirewallRule -DisplayName "Ollama-NetBird-Client-Only"
```
