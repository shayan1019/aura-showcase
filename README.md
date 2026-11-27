# AURA — Local AI Agent Terminal (Sanitized Engineering Showcase)

**Local-first AI coding agent · llama.cpp / GGUF · Terminal UI · Permission-gated tools**

[Architecture](#architecture) · [Engineering contribution](#engineering-contribution) · [Related open-source project: EOS](https://github.com/shayan1019/engineering-os) · [Engineering portfolio](https://github.com/shayan1019)

Explore a local coding-agent architecture with Ask / Plan / Build modes, persistent sessions and a local inference daemon. Documentation showcase only; private source and model weights are not available here.

![AURA](assets/aura-hero.png)

> A private local-first coding-agent terminal presented as a public, architecture-first engineering case study.

AURA is a terminal-based coding agent that runs entirely against a local LLM (llama.cpp/GGUF) rather than a cloud API. This showcase demonstrates the agent-architecture, tool-orchestration, and runtime engineering behind it, without publishing the actual source implementation, prompts, or session data.

## Engineering contribution

- **Agent modes**: Ask (read-only Q&A), Plan (structured implementation planning), and Build (tool-executing implementation) as distinct operating modes with different permission surfaces.
- **Permission-gated tool execution**: file, shell, and web tools are only invoked through an explicit permission gate — the agent cannot silently write files, run commands, or hit the network.
- **Local daemon runtime**: the CLI launches and manages a background llama.cpp server process that persists across sessions, exposing an OpenAI-compatible local REST endpoint with streaming responses — the TUI attaches to it rather than re-loading the model per request.
- **Persistent session/memory state**: conversation sessions, undo/redo history, and long-term memory notes are stored locally and survive restarts.
- **Full-screen and inline TUI**: a Rich/prompt-toolkit based terminal interface with RTL-aware rendering.
- **pytest QA discipline**: an automated test suite covers agent core behavior, daemon lifecycle, streaming, and RTL rendering.

## Public boundary

This is a sanitized showcase, not the production source. It deliberately excludes the actual agent implementation, system prompts, tool-execution internals, permission-policy logic, session/memory data, and the local model weights. What's documented here is the architecture and engineering approach, not the code.

## Architecture

```mermaid
flowchart LR
    CLI[CLI / TUI] --> Orchestrator[Agent orchestrator]
    Orchestrator -->|Ask / Plan / Build| Modes[Mode router]
    Orchestrator --> Gate[Permission gate]
    Gate --> Tools[File / shell / web tools]
    Orchestrator --> Daemon[Local llama.cpp daemon]
    Daemon -->|OpenAI-compatible REST, streaming| Model[Local GGUF model]
    Orchestrator --> Session[Persistent session / memory store]
```

## Technology

Python, llama.cpp/GGUF, Rich, prompt-toolkit, pytest.

## QA approach

The private project validates agent-core behavior, daemon start/stop lifecycle, streaming response handling, and RTL text rendering through an automated pytest suite. This showcase does not include the test suite itself, only the fact that one exists and what it covers.

## Visual overview

![AURA architecture](assets/aura-architecture.png)

## Demo

No screenshots are included yet — this section is reserved for a future terminal-session recording or screenshot once one is captured and reviewed for anything session/path-specific before publishing.

## Explore and give feedback

This is a public engineering showcase, not an installable product. If you find the architecture useful, consider starring the repository. Questions and non-sensitive feedback are welcome through [GitHub Issues](https://github.com/shayan1019/aura-showcase/issues). Please do not request or post private operational data.

## License

MIT for the documentation in this repository. The private AURA implementation is not licensed or included.
