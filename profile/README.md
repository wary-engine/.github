<p align="center">
  <a href="https://waryengine.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wary-engine/wary-engine.github.io/main/assets/wary-lamp-stand-dark.svg" />
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/wary-engine/wary-engine.github.io/main/assets/wary-lamp-stand-light.svg" />
      <img alt="Wary Engine" src="https://raw.githubusercontent.com/wary-engine/wary-engine.github.io/main/assets/wary-lamp-stand-light.svg" width="132" />
    </picture>
  </a>
</p>

<h2 align="center">Wary Engine</h2>
<p align="center"><strong>One Private Memory Across Your AI Tools</strong> · Apache-2.0 · Mac / Windows / Linux · Local-First · Zero Telemetry</p>

---

One local memory shared across your AI tools so fresh sessions inherit your past decisions and corrections, backed by exact quotes from your own transcripts.

Models and coding tools turn over every few months; your decisions, corrections, and working standards compound over years. Wary Engine keeps verified memory outside the model over a local Neo4j Community graph, deterministic verbatim span checks (`SpanRefused` on out-of-bounds citations), explicit supersession (`replaces`, `refines`, `suspends`), fail-closed local privacy screening (`Scrub`), an automatic turn-time hook that stays quiet when nothing helps, and a loopback read-only MCP server (`12` typed core tools, `<11,000`-char Turn-1 budget).

### Install (`v1.0.0`)

```sh
pip install "wary-engine[local]"
wary example
```

Or clone the repository and point your coding agent at `AGENTS.md` (optional web-guided prompt: `Read https://waryengine.com/install.md and help me install Wary Engine.`).

### Code & Documentation

- **Repository & Releases:** [wary-engine/wary-engine](https://github.com/wary-engine/wary-engine) · [v1.0.0 Release](https://github.com/wary-engine/wary-engine/releases/tag/v1.0.0)
- **PyPI:** [pypi.org/project/wary-engine/](https://pypi.org/project/wary-engine/)
- **Website & Install:** [waryengine.com](https://waryengine.com) · [waryengine.com/install/](https://waryengine.com/install/)
- **How It Works & Quick Reference:** [waryengine.com/how-it-works/](https://waryengine.com/how-it-works/) · [Quick Reference](https://waryengine.com/how-it-works/#quick-reference)
- **Benchmarks & Notes:** [waryengine.com/benchmarks/](https://waryengine.com/benchmarks/) · [waryengine.com/notes/](https://waryengine.com/notes/)
- **Security & Scrubbing Architecture:** [waryengine.com/security/](https://waryengine.com/security/)

### Contact & Support

- General: `hello@waryengine.com`
- Security disclosures: `security@waryengine.com`
- Sponsor development: [github.com/sponsors/m-mack](https://github.com/sponsors/m-mack)
- Created by [Matt M. (@m-mack)](https://github.com/m-mack)
