<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="assets/banner-light.svg">
  <img alt="Rohit Gollarahalli. Senior Software Engineer & Tech Lead, Toronto, Canada." src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://www.linkedin.com/in/rohitgollarahalli/">LinkedIn</a> ·
  <a href="https://x.com/sedZeplinn">X</a> ·
  <a href="mailto:rohit.gollarahalli@gmail.com">rohit.gollarahalli@gmail.com</a>
</p>

I build small, sharp developer tools: single binaries over clusters, clear docs over
clever code, and things you can actually run in five minutes. I work across **Go, Rust
and Python**, with a focus on security and tooling for the **Model Context Protocol (MCP)**
ecosystem.

![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)
![Rust](https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

## Featured projects

<table>
<tr>
<td width="50%" valign="top">

### [mcpx](https://github.com/rohitgollarahalli/mcpx)

[![Stars](https://img.shields.io/github/stars/rohitgollarahalli/mcpx?style=flat-square&label=stars)](https://github.com/rohitgollarahalli/mcpx/stargazers)
[![Release](https://img.shields.io/github/v/release/rohitgollarahalli/mcpx?sort=semver&style=flat-square)](https://github.com/rohitgollarahalli/mcpx/releases/latest)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white)

**A lightweight MCP security gateway and scanner. One binary, one YAML file, no Kubernetes.**
It sits in front of your MCP servers and adds auth (including OAuth 2.1), rate limiting,
tool-level policy, audit logging, size limits and tool-integrity pinning against rug-pull
tool mutation ([CVE-2025-54136](https://nvd.nist.gov/vuln/detail/CVE-2025-54136)).

- **Policy fails closed.** A request it can't read is rejected, with inspection on or off.
- **`mcpx scan`** checks the MCP servers already set up in Claude Desktop, Claude Code,
  Cursor, VS Code and others for tool poisoning, and can write SARIF for GitHub code scanning.
- **Hardened releases.** SPDX SBOM, keyless cosign signature on the checksums, and a build
  provenance attestation.

**Try it**

```sh
curl -fsSL https://raw.githubusercontent.com/\
rohitgollarahalli/mcpx/main/install.sh | sh
mcpx scan
```

</td>
<td width="50%" valign="top">

### [Lisa](https://github.com/rohitgollarahalli/lisa)

[![Stars](https://img.shields.io/github/stars/rohitgollarahalli/lisa?style=flat-square&label=stars)](https://github.com/rohitgollarahalli/lisa/stargazers)
[![Release](https://img.shields.io/github/v/release/rohitgollarahalli/lisa?sort=semver&style=flat-square)](https://github.com/rohitgollarahalli/lisa/releases/latest)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

**A private, offline chatbot that helps you assess your mental health.**
It can use a local LLM through Ollama, and nothing leaves your computer.

- **Standard screening.** Runs PHQ-9 and GAD-7, the short questionnaires doctors use for
  depression and anxiety, and gives a score with plain-language next steps.
- **Safety first.** Every message goes through a crisis-language screen that shows
  helplines for your country.
- **Yours to keep.** Results can go in an encrypted local history, and `lisa report` turns
  them into a printable summary to take to a doctor.

*Lisa is a screening aid, not a diagnosis.*

**Try it**

```sh
git clone https://github.com/\
rohitgollarahalli/lisa.git
cd lisa && pip install . && lisa chat
```

</td>
</tr>
</table>

**Also:** [querywise](https://github.com/rohitgollarahalli/querywise), an AI-powered terminal
database client in Rust that runs fully offline with Ollama, and
[claude-skills](https://github.com/rohitgollarahalli/claude-skills), a curated set of Agent
Skills for software engineering and product work.

## Open source contributions

**[cisco-ai-defense/skill-scanner](https://github.com/cisco-ai-defense/skill-scanner)**, a security scanner for AI agent skills

- Made SARIF output emit scan-root-relative artifact URIs ([#118](https://github.com/cisco-ai-defense/skill-scanner/pull/118))
- Taught the recursive scanner to discover symlinked skill directories ([#128](https://github.com/cisco-ai-defense/skill-scanner/pull/128))
- Fixed a never-converging dataflow fixpoint that hung behavioral scans on large files: ~40× faster, with truncated analysis surfaced instead of silently passing ([#130](https://github.com/cisco-ai-defense/skill-scanner/pull/130))

**[stylelint/stylelint](https://github.com/stylelint/stylelint)**, the CSS linter

- Fixed `custom-property-pattern` false negatives for `@property` preludes ([#8468](https://github.com/stylelint/stylelint/pull/8468))

## Contact

[LinkedIn](https://www.linkedin.com/in/rohitgollarahalli/) ·
[X](https://x.com/sedZeplinn) ·
[rohit.gollarahalli@gmail.com](mailto:rohit.gollarahalli@gmail.com)
