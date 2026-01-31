Below is everything consolidated into ONE single README.md file — complete, linear, no external references, no omissions. You can paste this directly into a repo and you’re done.

# Exposing Ollama (Port 11434) on GPU Pod and Connecting to OpenClaw

This README documents the full process of exposing **Ollama running on port `11434`** on a GPU machine and configuring **OpenClaw** to use it via an OpenAI-compatible API.

⚠️ WARNING  
This setup exposes Ollama publicly. It is intended for testing, demos, or controlled environments only. There is no authentication on Ollama by default.

---

## Environment Overview

- GPU Pod (e.g., RunPod)
- Ollama running on GPU
- OpenClaw installed
- Telegram channel enabled (optional)
- Root or sudo access

---

## Step 1: Expose Required Ports When Creating the Pod

When starting the GPU Pod, expose the following ports:

- `11434` → Ollama
- `18789` → OpenClaw Gateway

Without exposing these ports at the Pod level, external access will not work.

---

## Step 2: Bind Ollama to All Network Interfaces

By default, Ollama binds to `127.0.0.1`.  
To make it accessible externally, bind it to `0.0.0.0`.

### Temporary (current shell session)

```bash
OLLAMA_HOST=0.0.0.0:11434 ollama serve

Permanent (recommended)
export OLLAMA_HOST=0.0.0.0:11434
ollama serve


Ollama will now listen on all interfaces.

Step 3: Update System Packages (Recommended)
apt-get update && apt-get upgrade -y

Step 4: OpenClaw Gateway Commands
Check gateway status
openclaw gateway status

Run OpenClaw gateway
openclaw gateway run --port 18789 --verbose

Restart gateway if needed
openclaw gateway restart

Step 5: Verify OpenClaw Installation
Check overall OpenClaw status
openclaw status

List available channel capabilities
openclaw channels capabilities

Step 6: Approve Telegram Bot Pairing (Optional)

If using Telegram, approve the bot using the pairing code shown by OpenClaw:

openclaw pairing approve telegram GAYMWVRE


Replace GAYMWVRE with the latest pairing code generated in your terminal.

Step 7: Configure OpenClaw to Use Ollama
Open the OpenClaw configuration file
nano /root/.openclaw/openclaw.json

Full Ollama Provider Configuration Example
{
  "models": {
    "providers": {
      "ollama": {
        "baseUrl": "https://ei23d0uh869t4o-11434.proxy.runpod.net/v1",
        "apiKey": "ollama-local",
        "api": "openai-completions",
        "models": [
          {
            "id": "gpt-oss:20b",
            "name": "gpt-oss:20b",
            "reasoning": true,
            "input": ["text"],
            "contextWindow": 32768,
            "maxTokens": 32768,
            "cost": {
              "input": 0,
              "output": 0,
              "cacheRead": 0,
              "cacheWrite": 0
            }
          }
        ]
      }
    }
  }
}

Important Notes

Do not use localhost or 127.0.0.1

Always use the RunPod proxy URL

/v1 is required for OpenAI-compatible APIs

Step 8: Restart OpenClaw After Configuration Changes
openclaw gateway restart

Common Issues & Pitfalls

Port 11434 not exposed at Pod startup → Ollama unreachable

OLLAMA_HOST not set to 0.0.0.0 → external access fails

Using localhost in baseUrl → OpenClaw cannot reach Ollama

Forgetting to restart OpenClaw after config changes

Ollama has no authentication (public exposure risk)

Final Result

Ollama is running on GPU

Ollama is publicly accessible on port 11434

OpenClaw is connected via OpenAI-compatible API

Telegram bot (if enabled) can now interact with Ollama
