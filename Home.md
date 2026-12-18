# tdeck-agents docs

Everything past the [README](https://github.com/CavemanMakeDo/tdeck-agents/blob/main/README.md). These pages are mirrored to the
[wiki](https://github.com/CavemanMakeDo/tdeck-agents/wiki) on every merge, so edit them here, in a PR.

| Page | What's in it |
|---|---|
| [Quick start](Quick-Start) | Relay, flashing and pairing, start to finish |
| [Backends](Backends) | Recipes: Ollama, LM Studio, llama.cpp, vLLM, OpenAI, agent APIs, Whisper, Kokoro |
| [Using the deck](Using-the-Deck) | Controls, settings, commands, the SD card |
| [Customizing the relay](Customizing-the-Relay) | Python agents, your own relay, and the safety notes that go with them |
| [Architecture](Architecture) | How the pieces fit: the relay API, pairing, speech, the firmware |
| [Troubleshooting](Troubleshooting) | Symptoms and fixes, including the weird ones |
| [Building from source](Building-from-Source) | PlatformIO, flashing over USB, serial commands, screenshots |
| [Roadmap](Roadmap) | What's next, and where to pitch ideas |

```mermaid
flowchart TD
  A[Install the relay] --> B[tdeck-agents setup]
  B --> C[tdeck-agents run]
  C --> D[Flash the deck in the browser]
  D --> E[Wi-Fi from the web page]
  E --> F[Deck finds the relay over mDNS]
  F --> G[tdeck-agents pair CODE]
  G --> H[Chat and talk]
  F -. different VLAN .-> I[Settings → Relay address]
  I --> G
```
