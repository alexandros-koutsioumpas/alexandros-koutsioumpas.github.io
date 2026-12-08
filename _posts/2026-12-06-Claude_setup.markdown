---
layout: post
title:  "Local Claude code setup on a Mac with 32GB+ RAM"
date:   2026-12-06 08:00:20 +0200
categories: jekyll update
---


After playing around with of _claude code_ using *local* LLMs like _Qwen3.8_ and _Qwen3-coder_ on different MacBooks and MacMinis I came up with a setup that works reliably for small projects. For sensitive data inference or for tests and experiments where you do not want to burn tokens and provided that you are not in a hurry it is pretty useful! I describe the setup in detail below.


Install _Ollama_

```bash
curl -fsSL https://ollama.com/install.sh | sh
```

and pull _Qwen3.8-27B_ (mlx version for faster inference)

```bash
ollama pull qwen3.8:27b-mlx
```

Then install _claude code_

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Set some important _Ollama_ environement variables (note that we set the context length to 128k, this can be reduced or increased depending on available unified memory).

```bash
export OLLAMA_FLASH_ATTENTION=1
export OLLAMA_KV_CACHE=q8_0
export OLLAMA_CONTEXT_LENGTH=131072
```

Then create a file named "settings.json" in the directory where you actually going to work, with the following contents:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "http://localhost:11434",
    "ANTHROPIC_AUTH_TOKEN": "ollama",
    "ANTHROPIC_API_KEY": "",
    "ANTHROPIC_MODEL": "qwen3.8:27b-mlx",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "qwen3.8:27b-mlx",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "qwen3.8:27b-mlx",
    "ANTHROPIC_DEFAULT_FABLE_MODEL": "qwen3.8:27b-mlx",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "qwen3.8:27b-mlx",
    "ANTHROPIC_CODE_SUBAGENT_MODEL": "qwen3.8:27b-mlx",
    "CLAUDE_CODE_MAX_CONTENT_TOKENS": "131072",
    "CLAUDE_CODE_AUTO_COMPACT_WINDOW": "131072",
    "CLAUDE_CODE_EFFORT_LEVEL": "low",
    "CLAUDE_CODE_ATTRIBUTION_HEADER": "0",
    "CLAUDE_CODE_ENBALE_TELEMETRY": "0",
    "CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC": "1",
    "API_TIMEOUT_MS": "1800000",
    "CLAUDE_STREAM_IDLE_TIMEOUT_MS": "1800000",
    "API_FORCE_IDLE_TIMEOUT": "0"
  }
}
```

Note that if you change the _Ollama_ context window you need to also modify the relevant value in the "settings.json" file.

Then launch "claude code"

```bash
claude --settings settings.json
```

**Notes**

- Sometimes in _auto mode_ bash classifier times-out. Behavior is more stable when _auto mode_ is disabled.

- With 128k context window the unified memory never exceeds 28-30GB, thus inference goes smoothly on 48GB unified memory machines.

- As an example, a single prompt request for a 3-body simulation Python code took ~45 minutes to complete on an M4 Pro with 48GB of RAM.

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">Slow Monday.. playing around with Claude, the three-body problem and Scriabin... https://t.co/Ma4Ut8kXd4</p>&mdash; Alexandros Koutsioumpas (@a_koutsioubas) <a href="https://x.com/a_koutsioubas/status/2127387083509772600?ref_src=twsrc%5Etfw">November 30, 2026</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

- On machines with less unified memory one may try to use quantized models available in *Ollama* model library, however the quality of generated code and overall responses falls dramatically after some point.



