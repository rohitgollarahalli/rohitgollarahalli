# Rohit Gollarahalli

**Senior Software Engineer & Tech Lead · Toronto, Canada**

I build small, sharp developer tools — single binaries over clusters, clear docs
over clever code, and things you can actually run in five minutes. Currently
working across **Go, Rust, and Python**, with a focus on security and tooling for
the **Model Context Protocol (MCP)** ecosystem.

![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)

---

### 🔭 What I'm building

#### [mcpx](https://github.com/rohitgollarahalli/mcpx)

[![Stars](https://img.shields.io/github/stars/rohitgollarahalli/mcpx?style=social)](https://github.com/rohitgollarahalli/mcpx)
[![Release](https://img.shields.io/github/v/release/rohitgollarahalli/mcpx?sort=semver)](https://github.com/rohitgollarahalli/mcpx/releases/latest)

A lightweight **MCP security gateway and scanner** in Go. One binary, one YAML file, no
Kubernetes. It sits in front of your MCP servers and adds auth (including OAuth 2.1), rate
limiting, tool-level policy, audit logging, and tool-integrity pinning that defends against
rug-pull tool mutation ([CVE-2025-54136](https://nvd.nist.gov/vuln/detail/CVE-2025-54136)).

- **Policy fails closed.** If a request can't be read, it is rejected rather than waved
  through, with inspection on or off.
- **`mcpx scan`** checks the MCP servers already set up in Claude Desktop, Claude Code,
  Cursor, VS Code and others for tool poisoning, and can write SARIF for GitHub code scanning.
- **Size limits.** Caps on reply size, SSE event size and tools per server, so one
  misbehaving server can't flood the gateway.
- **Hardened releases.** Release archives get an SPDX SBOM, a keyless cosign signature on
  the checksums and a build provenance attestation.

Try it: `curl -fsSL https://raw.githubusercontent.com/rohitgollarahalli/mcpx/main/install.sh | sh && mcpx scan`

#### [Lisa](https://github.com/rohitgollarahalli/lisa)

[![Stars](https://img.shields.io/github/stars/rohitgollarahalli/lisa?style=social)](https://github.com/rohitgollarahalli/lisa)
[![Release](https://img.shields.io/github/v/release/rohitgollarahalli/lisa?sort=semver)](https://github.com/rohitgollarahalli/lisa/releases/latest)

A **private, offline chatbot that helps you assess your mental health**, in Python. It
runs the short questionnaires doctors use for depression and anxiety (PHQ-9 and GAD-7) and
gives you a score with plain-language next steps. Every message goes through a
crisis-language safety screen that shows helplines for your country. Results can be kept in
an encrypted local history, and `lisa report` turns them into a printable summary to take
to a doctor. It can use a local LLM through Ollama, and nothing leaves your computer.
Lisa is a screening aid, not a diagnosis.

Try it: `git clone https://github.com/rohitgollarahalli/lisa.git && cd lisa && pip install . && lisa chat`

**Also:** [querywise](https://github.com/rohitgollarahalli/querywise), an AI-powered terminal
database client in Rust that runs fully offline with Ollama, and
[claude-skills](https://github.com/rohitgollarahalli/claude-skills), a curated set of Agent
Skills for software engineering and product work.

### 🌱 Open source

- **[cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner)** — security scanner for AI agent skills. Made SARIF output emit scan-root-relative artifact URIs ([#118](https://github.com/cisco-ai-defense/skill-scanner/pull/118)), taught the recursive scanner to discover symlinked skill directories ([#128](https://github.com/cisco-ai-defense/skill-scanner/pull/128)), and fixed a never-converging dataflow fixpoint that hung behavioral scans on large files — ~40× faster, with truncated analysis surfaced instead of silently passing ([#130](https://github.com/cisco-ai-defense/skill-scanner/pull/130)).
- **[stylelint/stylelint #8468](https://github.com/stylelint/stylelint/pull/8468)** — fixed `custom-property-pattern` false negatives for `@property` preludes.

### 📫 Reach me

[LinkedIn](https://www.linkedin.com/in/rohitgollarahalli/) · [rohit.gollarahalli@gmail.com](mailto:rohit.gollarahalli@gmail.com)
