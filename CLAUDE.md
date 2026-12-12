<!-- GENERATED FILE — do not edit directly.
     Edit claude-md.yaml in this repo + platform.yaml in parent,
     then run: python3 ../parent/docs/claude-md/generate.py
     Source: docs/claude-md/template.md + platform.yaml + claude-md.yaml -->

# CLAUDE.md

**Name:** casehub-openclaw

## CaseHub Platform Context

**This repo:** CaseHub-to-OpenClaw bridge — webhook and direct-call agent invocation, MCP tools, oversight gates, 1:N agent registry

**CaseHub** is a 31-repo Quarkus/Java platform for accountable multi-agent AI systems.
Four tiers:
- **Foundation:** platform, ledger, work, qhorus, eidos, neocortex, connectors, worker, ras, desiredstate, iot, pages, mosaic
- **Orchestration:** engine
- **Integration:** agency, claudony, workers, openclaw, ops, chat-app, casehub-langchain4j
- **Applications:** aml, clinical, devtown, life, drafthouse, quarkmind, soc, fsitrading, scaffold

This repo sits in the **integration** tier.

**Pre-release discipline:**
- Best design is paramount — APIs can change across repos. No backward compatibility constraints.
- Right work in the right repo. Check platform docs first: does this already exist? Is this the right owner?
- Check decisions against the platform for coherence. Don't reinvent what another repo provides.

**Documentation — read via parent, write locally:**

Read all docs — including this repo's — through parent:
- `../parent/docs/INDEX.md` — start here, links to every repo and topic
- `../parent/docs/brief/PLATFORM-BRIEF.md` — full capability catalog
- `../parent/docs/repos/<name>/` — any repo's guides via submodule
- GitHub fallback: `https://raw.githubusercontent.com/casehubio/parent/main/docs/`

Parent aggregates all 31 repos as submodules under `docs/repos/<name>/`.
That includes this repo — don't follow links back into your own repo
through parent; you're already here.

Parent is READ-ONLY. Never commit or write to parent.

Write guide updates to this repo's local copies:
- `docs/guides/consumer-guide.md`
- `docs/guides/contributor-guide.md`

CI syncs local guides into parent's copies automatically.

---

## Project Type

**Type:** java
**Stack:** Java 21 (on Java 26 JVM), Quarkus 3.39.3

---

## Work Tracking

**Issue tracking:** enabled
**Repository:** casehubio/openclaw

All commits reference an issue — `Refs #N` or `Closes #N`. Before implementation,
check for an active issue. If none, run issue-workflow Phase 1 first.

---

## Routing

| Artifact | Destination | Notes |
|----------|-------------|-------|
| adr | project | `docs/adr/` — promoted at epic close |
| specs | project | `docs/specs/` — promoted at epic close |
| blog | project | `docs/blog/` — promoted at work end |
| plans | workspace | stay permanently |
| design journal | workspace | JOURNAL.md stays permanently |
| snapshots | workspace | stay permanently |
| handover | workspace |  |

---

## Documentation Index

| Topic | Document | Section |
|-------|----------|---------|
| Architecture & hook client | `docs/guides/contributor-guide.md` | §Internal Architecture |
| DirectCallBridge | `docs/guides/contributor-guide.md` | §DirectCallBridge |
| OversightGateService | `docs/guides/contributor-guide.md` | §OversightGateService |
| CaseHub SPI summary | `docs/guides/contributor-guide.md` | §CaseHub SPI Summary |
| Module structure | `docs/guides/consumer-guide.md` | §Module Structure |
| Two invocation modes | `docs/guides/consumer-guide.md` | §Two Invocation Modes |
| Plugin SDK (TypeScript) | `docs/guides/consumer-guide.md` | §Plugin SDK |
| MCP tools & resources | `docs/guides/consumer-guide.md` | §MCP Tools and Resources |
| Agent configuration | `docs/guides/consumer-guide.md` | §Agent Configuration |
| Agent registry (1:N support) | `docs/guides/consumer-guide.md` | §Agent Registry (1:N Support) |
| Oversight gate lifecycle | `docs/guides/consumer-guide.md` | §Oversight Gate Lifecycle |
| Demo scenarios | `docs/guides/consumer-guide.md` | §Demo Scenarios |
| Python client library | `docs/guides/consumer-guide.md` | §Python Client Library |
| Scenario infrastructure | `docs/guides/contributor-guide.md` | §Scenario Infrastructure |
| Security architecture | `docs/guides/contributor-guide.md` | §Security Architecture |

---

## Build & Test

```bash
mvn install -DskipTests -q              # install all modules
mvn verify                               # full test suite
```

**GitHub Packages:** `server-id: github` at `https://maven.pkg.github.com/casehubio/*`

**Use `mvn` not `./mvnw`** — wrapper not configured.

**Versions:** Quarkus `3.39.3`, casehub `0.4-SNAPSHOT`. Bump together across all repos.

---

## CaseHub ↔ OpenClaw Bridge

OpenClaw bridges CaseHub to external skill ecosystems. Two modes: webhook delivery
(HTTP POST to `/hooks/agent`) and direct-call (in-process via `DirectCallBridge`).
Apps use `casehub-openclaw-casehub` for CaseHub SPI implementations.


---

## Critical Gotchas

These cause silent failures — read before making changes in the relevant area.

- **11 heartbeat-mode beans must be excluded in direct-call mode.** `casehub-openclaw-casehub` includes beans for both modes. Apps using direct-call must exclude heartbeat beans via `quarkus.arc.exclude-types`.
- **`OpenClawAgentProvider` caches ChatModel per agent.** Created once during `configureCase()`. Config changes require JVM restart.

---

## IntelliJ MCP Tools

Two servers available: `mcp__intellij__*` and `mcp__intellij-index__*`. Prefer IntelliJ over Bash for all code navigation. Check availability at session start.


---

## Writing Style Guide

Blog and diary entries: load `~/claude-workspace/writing-styles/blog-technical.md` before drafting.
