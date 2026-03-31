# Claude Code Source Code Leak — Deep Research

> 2026-03-31, Anthropic published `@anthropic-ai/claude-code` v2.1.88 to npm with a 59.8 MB source map that fully reconstructed 1,884 TypeScript source files and ~512,000 lines of code — the complete internals of a $2.5B/year production AI agent.

This is a systematic deep research into the leaked source code, covering architecture analysis, security mechanisms, design patterns, and engineering insights for AI agent builders.

## Why This Matters

This isn't gossip or a security incident report. It's a rare window into the **complete engineering of a production-grade AI agent**:

- **Harness Engineering Masterclass** — 512K lines of code, and most of it isn't LLM calls. It's context management, cache engineering, security validation, tool orchestration, and memory integration.
- **Battle-Tested Design Patterns** — Branded types, `DANGEROUS_` prefix self-documentation, input-dependent concurrency safety, `<analysis>` scratchpad for compression quality — patterns proven in production serving enterprise customers.
- **The Frontier is Visible** — KAIROS autonomous mode (daemon + push notifications + GitHub webhooks), AutoDream memory integration (4-phase + 3-layer protection), Swarm multi-agent collaboration — features behind feature flags that reveal Anthropic's bet on the agent future.
- **Anti-Patterns are Equally Valuable** — 5 known CVEs all at boundary/transition points, harness-model over-coupling (Opus 4.6 ranks #33 on its own harness but #5 on alternatives), Anti-Distillation via fake data injection.

## Event Timeline

| Time | Event |
|------|-------|
| 2026-03-31 ~04:23 ET | Solayer Labs intern Chaofan Shou (@shoucccc) discovers and discloses on X |
| Within hours | 512,000 lines of TypeScript mirrored to multiple GitHub repos |
| Same day | Anthropic removes source map, publishes v2.1.89 |
| Same day | Community begins systematic reverse engineering (cablate, sanbuphy, Kuberwastaken, instructkr, etc.) |

## Key Numbers

| Metric | Value |
|--------|-------|
| Leaked files | 1,884 TypeScript files |
| Lines of code | ~512,000 |
| Source map size | 59.8 MB |
| Built-in tools | 36 |
| Built-in agents | 6 |
| Bash security validators | 23 |
| Compile-time feature flags | 82+ |
| Runtime feature flags | ~52 |
| Known CVEs | 5 |
| Annual revenue | ~$2.5B (80% enterprise) |

## Internal Codenames

| Codename | Identity |
|----------|----------|
| Capybara | Claude 4.6 |
| Fennec | Opus 4.6 |
| Numbat | Unreleased model |

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────────┐
│                        User Interface Layer                         │
│  CLI (interactive) │ Agent SDK │ Vertex AI │ KAIROS (autonomous)    │
├─────────────────────────────────────────────────────────────────────┤
│                     System Prompt Assembly                           │
│  17 sections │ Static/Dynamic boundary │ Branded Type safety        │
├─────────────────────────────────────────────────────────────────────┤
│                        Agent Orchestration                           │
│  6 built-in agents │ Coordinator (4-phase) │ Swarm/Teammate system  │
├─────────────────────────────────────────────────────────────────────┤
│                         Tool System                                  │
│  36 tools │ 10-layer pipeline │ Input-dependent concurrency safety  │
├─────────────────────────────────────────────────────────────────────┤
│                        Security Layer                                │
│  7-layer defense │ 23 bash validators │ OS sandbox (bwrap/macOS)    │
├─────────────────────────────────────────────────────────────────────┤
│                    Context & Memory Management                       │
│  3-mode compaction │ Prompt cache engineering │ AutoDream (4-phase)  │
├─────────────────────────────────────────────────────────────────────┤
│                    Message Normalization Pipeline                     │
│  14 steps before every API call                                      │
└─────────────────────────────────────────────────────────────────────┘
```

## Reading Guide

**New here?** Start with the [Reading Guide](docs/00-reading-guide.md) — it has 4 reading paths based on your goals.

| Path | Time | Start With |
|------|------|------------|
| Just the highlights | 10 min | [Key Takeaways](docs/09-key-takeaways.md) → [Hidden Features](docs/08-hidden-features.md) |
| Architecture deep dive | 1-2 hrs | [System Prompt](docs/01-system-prompt.md) → [Tools](docs/03-tool-system.md) → [Agents](docs/02-agent-system.md) → [Context](docs/05-context-management.md) → [Security](docs/04-security.md) |
| Steal design patterns | 30 min | [Source Code Analysis](docs/12-source-code-analysis.md) → [Harness Engineering](docs/07-harness-engineering.md) |
| Security research | 30 min | [Security](docs/04-security.md) → [CVEs](docs/10-security-vulns.md) |

## Documents

### Reading Guide

| File | Content |
|------|---------|
| [00 Reading Guide](docs/00-reading-guide.md) | Reading paths, core discoveries overview, glossary of 25 terms |

### Architecture Analysis

| File | Content |
|------|---------|
| [01 System Prompt](docs/01-system-prompt.md) | 17-section structure, Static/Dynamic boundary, Cache strategy |
| [02 Agent System](docs/02-agent-system.md) | 6 built-in agents, Coordinator Mode, Swarm/Teammate system |
| [03 Tool System](docs/03-tool-system.md) | 36 tools, 10-layer execution pipeline, concurrency safety model |
| [04 Security](docs/04-security.md) | 7-layer defense-in-depth, 23 Bash validators, Permission model |
| [05 Context Management](docs/05-context-management.md) | Compression strategies, Cache engineering, Memory system |
| [06 Feature Flags](docs/06-feature-flags.md) | 82+ compile-time flags, KAIROS Mode, hidden features |
| [07 Harness Engineering](docs/07-harness-engineering.md) | 12 portable design principles, cost model |
| [08 Hidden Features](docs/08-hidden-features.md) | ULTRAPLAN, Buddy System, Anti-Distillation |

### Deep Analysis

| File | Content |
|------|---------|
| [09 Key Takeaways](docs/09-key-takeaways.md) | Most important discoveries and surprising technical findings |
| [10 Security Vulnerabilities](docs/10-security-vulns.md) | 5 known CVEs analysis |
| [11 Community Analysis](docs/11-community.md) | Community response, derivative projects, HN discussion |
| [12 Source Code Analysis](docs/12-source-code-analysis.md) | Deepest technical dive: architecture diagrams, code snippets, 12 design patterns with tradeoffs |

### Sources

| File | Content |
|------|---------|
| [Source Repos](sources/repos.md) | All mirrors and analysis repos |
| [Media Coverage](sources/media.md) | Media reports and technical articles |
| [References](sources/references.md) | Academic papers and technical references |

## Key Design Patterns Worth Stealing

| # | Pattern | What It Does | Where |
|---|---------|-------------|-------|
| 1 | **Branded Type for System Prompt** | `SystemPrompt = readonly string[] & { __brand }` — compile-time prevention of arbitrary string injection | [01](docs/01-system-prompt.md) |
| 2 | **`DANGEROUS_` Prefix** | Self-documenting security-critical functions — forces code review attention | [01](docs/01-system-prompt.md) |
| 3 | **Input-Dependent Concurrency** | `isConcurrencySafe(input)` — not "is this tool safe?" but "is this input + this tool safe?" | [03](docs/03-tool-system.md) |
| 4 | **Static/Dynamic Cache Boundary** | First 7 sections never change → prompt cache hit rate maximized | [01](docs/01-system-prompt.md) |
| 5 | **`<analysis>` Scratchpad** | Forces model to reason before compressing — improves compression quality | [05](docs/05-context-management.md) |
| 6 | **Anti-Tool-Call in Compression** | `NO_TOOLS_PREAMBLE/TRAILER` wrapping — Sonnet 4.6 has 2.79% tool-call-during-compression rate | [05](docs/05-context-management.md) |
| 7 | **Deferred Tool Loading** | Start with name + 1-line desc, load full schema on demand — scales to hundreds of tools | [03](docs/03-tool-system.md) |
| 8 | **Error as Model Context** | Error messages written for model comprehension, not just human debugging | [07](docs/07-harness-engineering.md) |
| 9 | **Permission Provenance** | Record *why* allow/deny, not just the decision — enables auditability | [04](docs/04-security.md) |
| 10 | **Misparsing Validator Priority** | 7 validators detecting `shell-quote` vs bash behavior differences get execution priority over other validators | [04](docs/04-security.md) |
| 11 | **Greedy Batch Strategy** | `partitionToolCalls()` — maximize parallel execution while respecting concurrency safety | [03](docs/03-tool-system.md) |
| 12 | **Sticky Cache Latch** | Once cache breaks, don't fight it — commit to new prefix | [05](docs/05-context-management.md) |

## Best Practices & Use Cases

### For AI Agent Developers

1. **Branded Types at Every Boundary** — Wrap all cross-boundary strings (SystemPrompt, UserMessage, ToolResult) with branded types. Zero runtime cost, compile-time safety against prompt injection.

2. **Design Your Cache Boundary** — Separate system prompt into static (cacheable) and dynamic (per-session) sections. Claude Code's ~70% cache hit rate comes from this deliberate split.

3. **Input-Dependent Tool Safety** — Don't classify tools as "safe" or "unsafe". Evaluate safety per-invocation based on the actual input. `Read("config.json")` is safe; `Read("/etc/shadow")` is not.

4. **Multi-Layer Context Compression** — Don't just truncate. Use staged compression: instant cleanup → media limits → full compaction with analysis scratchpad. Each stage preserves different information.

5. **Feature Flags for Unreleased Capabilities** — Claude Code has 82+ compile-time and ~52 runtime flags. Ship features behind flags, test in production, graduate or kill based on data.

### For Security Engineers

6. **Defense-in-Depth for Agent Commands** — 7 layers from AI policy to OS sandbox. No single layer is trusted alone. Misparsing validators specifically target gaps between parser libraries and actual shell behavior.

7. **Permission as First-Class Architecture** — Not an afterthought. 14-step decision flow, provenance recording, per-tool-per-input granularity. `DANGEROUS_` prefix forces every security-critical path to be self-documenting.

### For Platform Builders

8. **Harness > Model** — Claude Code's architecture proves that harness engineering (tools + context + security + memory) matters more than model capability alone. The same model performs dramatically differently under different harnesses.

9. **Memory is a System, Not a Feature** — AutoDream's 4-phase integration (Orient → Gather → Consolidate → Prune) with 3-layer threshold protection and failure rollback. Memory done right is production infrastructure.

10. **Multi-Agent Coordination is Expensive** — Swarm's mailbox system, permission synchronization, and cleanup mechanism complexity far exceeds single-agent. The 50-message cap was learned from a 36.8 GB disaster. Think carefully before going multi-agent.

## Engineering Insights

From studying 512,000 lines of production code, the most transferable lessons:

1. **Context Engineering > Prompt Engineering** — 6 of 12 design principles directly or indirectly concern cache/context management. The real skill isn't writing better prompts; it's managing what information appears in the context window at the right time.

2. **The Harness-Model Coupling Trap** — Opus 4.6 ranks #33 on SWE-bench using Claude Code's harness, but #5 when paired with alternative harnesses. Over-optimizing for one model creates invisible lock-in.

3. **All 5 CVEs are Boundary Attacks** — Every vulnerability targets transitions between layers (parser gaps, permission boundaries, context switches). Security investment should focus on boundaries, not interiors.

4. **Anti-Distillation is Real** — Injecting fake data into tool schemas and results as commercial defense. Not elegant, but reveals how seriously Anthropic treats model distillation threats.

5. **Autonomous Mode is the Future** — KAIROS (daemon + background sessions + push notifications + GitHub webhooks) is behind a feature flag today, but represents the trajectory: from coding assistant to autonomous digital worker.

## Research Methodology

This research is based on the following sources:

| Source | Role |
|--------|------|
| **[cablate/claude-code-research](https://github.com/cablate/claude-code-research)** | 75 analysis reports — most systematic third-party analysis |
| **[sanbuphy/claude-code-source-code](https://github.com/sanbuphy/claude-code-source-code)** | Only mirror attempting re-compilation |
| **[instructkr/claw-code](https://github.com/instructkr/claw-code)** | Python→Rust clean-room rewrite |
| **Piebald-AI/claude-code-system-prompts** | 137 system prompt version tracking |
| **paddo.dev** | Hidden swarm system analysis |
| **dreadheadio** | Feature flags roadmap reconstruction |
| **HumanLayer** | Harness engineering controlled experiments |
| **Penligent** | Security analysis report |
| **Media** | VentureBeat, CyberNews, soft4fun.net, Tencent News |

## Disclaimer

This research is for educational and technical analysis purposes only. All analysis is based on publicly available information.

## License

This research content is provided as-is for educational purposes.
