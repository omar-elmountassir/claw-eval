<!-- [DESIGNED] This synthesis is based on 7 prior research documents: 5 factual reports, 1 neutral synthesis, 1 adversarial review. All structural decisions cite those source documents. -->

# Nova's Strategic Synthesis -- Claw Harness Evaluation

> [ASSESSED] 2026-03-29 | Nova's opinionated recommendation
> Context: We have 178 agents + 160 skills that can BUILD any missing capability
> Based on: 5 factual research reports, 1 neutral synthesis, 1 adversarial review

---

## The Key Insight

The neutral synthesis and the adversarial review both missed something fundamental: **we are not normal evaluators**. We have an Opus-class AI co-strategist with 178 specialist agents, 160+ skills, 11 hook routers, 40+ enforcement checks, and the demonstrated ability to build production-grade extensions in hours. When the neutral synthesis penalizes Pi for "no built-in memory" or Goose for "no WhatsApp," it is applying consumer logic to an organization that builds tools for breakfast.

This changes the equation completely:

- **"Needs custom dev" is not a cost -- it is a competitive advantage.** We build it to OUR spec, maintain it on OUR schedule, and design it for OUR architecture. No upstream dependency, no waiting for someone else's roadmap priorities.
- **Minimal core + our extensions > bloated core we cannot control.** A clean, small harness that we extend is architecturally superior to a sprawling project with 60+ CVEs and 13,729 unvetted community skills we will never use.
- **Security surface area shrinks with minimal core.** Fewer lines of upstream code = fewer CVEs we inherit = fewer attack vectors we must monitor.
- **We control the roadmap.** If WhatsApp breaks, we fix it. If memory needs a redesign, we redesign it. No GitHub issues languishing for months.

The question is not "which harness has the most features out of the box?" It is "which harness gives us the cleanest foundation to build the Chief of Staff we actually want?"

---

## Scoring Matrix (Nova's Scores)

### Methodology

I am scoring on **realizable potential within 2-3 weeks**, not out-of-box state. Every "buildable by Nova" claim includes an effort estimate. I am also adding the Pi-OpenClaw hybrid as a 6th option because the adversarial review correctly identified it as the synthesis's biggest blind spot.

| # | Dimension | Weight | OpenClaw | Hermes | Pi | Goose | Claude Code | Pi+OpenClaw Hybrid |
|---|-----------|--------|----------|--------|-----|-------|-------------|-------------------|
| 1 | Architecture Fit | 15% | **9** | **8** | **7** | **7** | **6** | **9** |
| 2 | Model Agnosticism | 12% | **8** | **7** | **9** | **9** | **3** | **9** |
| 3 | Persistent Memory | 13% | **5** | **8** | **6** | **5** | **7** | **6** |
| 4 | Communication Channels | 17% | **10** | **9** | **7** | **3** | **5** | **10** |
| 5 | Self-Hosting on VPS | 10% | **9** | **8** | **8** | **9** | **6** | **9** |
| 6 | Extensibility | 12% | **7** | **7** | **9** | **7** | **9** | **9** |
| 7 | Security | 12% | **4** | **6** | **6** | **7** | **8** | **5** |
| 8 | Maturity | 4% | **6** | **3** | **7** | **8** | **9** | **7** |
| 9 | Migration Effort | 3% | **8** | **7** | **5** | **3** | **5** | **8** |
| 10 | Inter-Agent Integration | 5% | **6** | **5** | **6** | **5** | **10** | **7** |

### Score Justifications

**1. Architecture Fit (15%)**

- **OpenClaw 9**: Gateway daemon + Heartbeat cron + multi-agent in one process. Purpose-built for always-on agent roles. [OpenClaw report S2]
- **Hermes 8**: Systemd gateway, ReAct loop, clean frozen snapshot pattern. But fundamentally single-agent -- multi-role needs separate processes at ~2GB each. [Hermes report S2, S10]
- **Pi 7** (was 5): The synthesis penalized Pi for "buildable not built." With our capability, the `before_agent_start` + `session.prompt()` + cron daemon pattern is a 2-day build. [Pi report S2, S13] Nova builds this on day 2 of deployment. The SDK's programmatic API (`createAgentSession()`) was explicitly designed for this.
- **Goose 7**: Headless mode documented for servers. Recipe system enables YAML workflows. Goosetown multi-agent via shared log. No event listener is the gap. [Goose report S2, S6]
- **Claude Code 6**: No daemon mode. Agent SDK wrapper is 1-2 weeks. Sub-agent spawning is rich but session-based, not persistent. [CC report S6, S13]
- **Pi+OpenClaw 9**: OpenClaw's Gateway daemon sits on Pi's agent core. Best of both -- production daemon with deep extension hooks.

**2. Model Agnosticism (12%)**

- **Pi 9** (was 8): ZAI/Zhipu is a **first-class built-in provider** -- GLM-5.1 works natively with `ZAI_API_KEY`. [Pi report S3] 15+ providers. Cross-provider context handoff designed from day one. The Oh-My-Pi fork proves role-based routing (smol/slow/plan) is a 2-3 day build. [Pi report S3] Omar's 4 paid providers (GLM, Claude, Gemini, GPT) all work natively.
- **Goose 9**: 40+ providers, lead/worker routing built in. GLM via Avian provider. [Goose report S3]
- **OpenClaw 8**: 14 providers, routing via ClawRouter/LiteLLM. [OpenClaw report S3]
- **Hermes 7**: 17 providers, routing suffixes. GLM via zai. Auxiliary routing gap for local models. [Hermes report S3]
- **Claude Code 3**: Claude only. LiteLLM proxy degrades experience. This is eliminatory for a Chief of Staff that must use GLM-5.1 for cost optimization. [CC report S3]
- **Pi+OpenClaw 9**: Inherits Pi's provider layer. All 4 of Omar's providers work natively.

**3. Persistent Memory (13%)**

- **Hermes 8** (was 9): The 4-layer hierarchy is genuinely impressive (files + FTS5 + skill docs + Honcho). [Hermes report S4] But Honcho self-hosted reliability is "sparse" and the frozen snapshot means mid-session memory changes are invisible until restart. [Hermes report S4] Downgraded 1 point.
- **Claude Code 7**: CLAUDE.md + MEMORY.md + MCP memory knowledge graph + work.db. Proven in production (we run it daily). [CC report S4]
- **Pi 6** (was 4): No built-in cross-session memory, yes. But Nova builds a SQLite key-value memory extension in 1-2 days. Vector search with embeddings in 3-5 days. [Pi report S4, S13] The `agent-session.ts` pattern already proves this works. [Pi report S4, PROVEN] A 4/10 for "not built yet" when we build it in days is out-of-box bias.
- **Pi+OpenClaw 6**: Same as Pi base, plus OpenClaw's LanceDB plugin available (despite its quirks). Nova builds our own memory layer to our spec -- actually preferable to inheriting OpenClaw's fragile default.
- **OpenClaw 5**: autoRecall defaults to false, memory bleed between agents, memory-core critical bug. Requires careful configuration. [OpenClaw report S4]
- **Goose 5** (was 3): Named sessions + summarization built in. MCP memory server is a standard pattern Nova builds in 3-5 days. Same effort class as Claude Code's custom work.db layer. Scoring 3 while CC gets 7 for equivalent custom effort was inconsistent. [Goose report S4]

**4. Communication Channels (17%)**

- **OpenClaw 10**: 50+ channels, production-proven at 42k instances. [OpenClaw report S5]
- **Hermes 9**: 14 platforms from one gateway. WhatsApp + voice transcription via Whisper. 5-week stability concern. [Hermes report S5]
- **Pi 7** (was 3): This is the score the neutral synthesis got most wrong. OpenClaw -- the #1 channel platform scoring 10/10 -- **is built ON Pi's packages**. [Pi report S5] Using OpenClaw as a Pi gateway is a 1-day deployment. [Pi report S13] Even building WhatsApp as a pure Pi extension is 3-5 days. [Pi report S13] Scoring the foundation of the best channel platform at 3/10 for channels is absurd. Nova deploys OpenClaw as gateway on day 1.
- **Pi+OpenClaw 10**: OpenClaw IS the channel layer. Identical to OpenClaw standalone.
- **Claude Code 5**: Telegram + Discord as research preview. No WhatsApp. Channels need claude.ai login. [CC report S5]
- **Goose 3** (was 1): Zero built-in messaging, but MCP architecture supports it. WhatsApp MCP server is days of work, not impossible. Still the weakest here -- the gap to "production ready" is real. [Goose report S5, S14]

**5. Self-Hosting on VPS (10%)**

- **OpenClaw 9**: Docker recommended, cx33 exceeds specs. [OpenClaw report S6]
- **Goose 9**: Official Docker images, headless documented. [Goose report S6]
- **Pi+OpenClaw 9**: Docker for OpenClaw, Node.js for extensions. Proven combo.
- **Pi 8**: Pure Node.js, lightweight. Could run 10-20 instances on cx33. [Pi report S6]
- **Hermes 8**: One-line install, systemd. No full Docker deployment yet (#850). [Hermes report S6]
- **Claude Code 6**: Requires Anthropic API. Channels need browser auth. No daemon mode. [CC report S6]

**6. Extensibility (12%)**

- **Pi 9**: 25+ lifecycle events, full in-process interception, tool gating, context manipulation, system prompt injection, hot-reload. [Pi report S8] The deepest extension API of any candidate. TypeScript-only is a constraint but matches our stack.
- **Claude Code 9**: Hooks + skills + agents + MCP + plugins + commands. 40+ enforcement checks. [CC report S8] Broadest extension surface.
- **Pi+OpenClaw 9**: Pi's deep hooks + OpenClaw's 13k skills marketplace (with caution -- ClawHub security). Best extensibility combination.
- **OpenClaw 7** (was 8): 13,729 skills on ClawHub, but 12% were compromised at peak. [OpenClaw report S7] The SKILL.md format is simple but the ecosystem is a liability. We would write our own skills, not use ClawHub.
- **Hermes 7**: Python plugins, MCP client, self-evolution. Solid but younger. [Hermes report S8]
- **Goose 7**: MCP is the entire extension model. Clean but means every custom feature is an MCP server. [Goose report S8]

**7. Security (12%)**

- **Claude Code 8**: Kernel sandbox, permission modes, 606-line allowlists, SOC 2, 3 CVEs all patched. [CC report S7]
- **Goose 7**: Adversary Mode, zero CVEs, Block backing. No Linux sandbox (Docker is boundary). [Goose report S7]
- **Pi 6** (was 5): Full system access by design, honest about it. Zero CVEs. Docker/gondolin/nono for sandboxing. [Pi report S7] The `tool_call` gating pattern (proven in agent-safety.ts) gives us programmatic security control. We build our own permission layer.
- **Hermes 6** (was 8): This is where I agree most strongly with the adversarial review. **Zero CVEs in 5 weeks with 15k stars is not "strong security" -- it is "insufficient exposure."** [Adversarial review S3] OpenClaw got 60+ CVEs because Kaspersky, CrowdStrike, Cisco, and Koi Security actively audited it. Nobody has audited Hermes. The credential leak bug (Anthropic token to third-party providers) and concurrent memory write bug are exactly the class of issues that become CVEs under scrutiny. [Hermes report S7] Good design intent (5-layer defense) but unvalidated.
- **Pi+OpenClaw 5**: Inherits OpenClaw's attack surface for the Gateway layer, but Pi extensions add tool-level gating. Docker + Tailscale + no ClawHub skills significantly reduces risk.
- **OpenClaw 4** (was 3): The adversarial review is right that 3/10 is alarmist. Most CVEs patched in days. Container sandboxing, clawvet, VirusTotal added. [OpenClaw report S7] But auth-disabled-by-default and the ClawHavoc supply chain attack are real structural concerns. Behind Tailscale with Docker and zero ClawHub skills, the risk profile is manageable. Still the weakest.

**8. Maturity (4%)**

- **Claude Code 9**: Anthropic first-party, SOC 2, enterprise plans. [CC report S9]
- **Goose 8**: Block ($40B), 400+ contributors, AAIF founding. [Goose report S9]
- **Pi 7** (was 6): 181 releases, 28.7k stars, 158 contributors. OpenClaw building production on it validates the foundation. API still breaking but stabilizing. [Pi report S9]
- **Pi+OpenClaw 7**: Combined maturity of both projects.
- **OpenClaw 6**: 250k stars but 4 months old, creator departed, untested foundation. [OpenClaw report S9]
- **Hermes 3**: 5 weeks old. Pre-1.0. 576 open PRs. This IS a 3. $70M funding and an ICLR paper do not make software production-ready. [Hermes report S9]

**9. Migration Effort (3%)**

- **OpenClaw 8**: Native channels = persona migration straightforward. [OpenClaw report S2]
- **Pi+OpenClaw 8**: Same channel layer as OpenClaw.
- **Hermes 7**: Similar channel support, SOUL.md/MEMORY.md for persona. [Hermes report S4]
- **Pi 5** (was 4): AGENTS.md for persona. Channels via OpenClaw deployment add 1 day. Not as seamless as native.
- **Claude Code 5**: CLAUDE.md/MEMORY.md, Claude-only restriction limits model personas. [CC report S3]
- **Goose 3**: Zero channels, no memory target. Everything from scratch. [Goose report S4-5]

**10. Inter-Agent Integration (5%)**

- **Claude Code 10**: IS Nova. Zero integration cost. [CC report S10]
- **Pi+OpenClaw 7** (hybrid advantage): OpenClaw WebSocket API + Pi RPC mode + shared SQLite. Nova builds an MCP bridge in 1-2 days. The TypeScript stack matches Nova's ecosystem.
- **OpenClaw 6**: WebSocket API, MCP bridge achievable. [OpenClaw report S11]
- **Pi 6** (was 5): RPC mode + SDK `createAgentSession()`. TypeScript matches our stack. The pi-mom Slack bot pattern demonstrates external process integration. [Pi report S2-3]
- **Hermes 5**: OpenAI-compatible API endpoint. Functional but less flexible. [Hermes report S5]
- **Goose 5**: `goosed` server binary. TailOpsMCP. [Goose report S12]

### Weighted Calculations

**OpenClaw**: (9x.15)+(8x.12)+(5x.13)+(10x.17)+(9x.10)+(7x.12)+(4x.12)+(6x.04)+(8x.03)+(6x.05) = 1.35+0.96+0.65+1.70+0.90+0.84+0.48+0.24+0.24+0.30 = **7.66**

**Hermes**: (8x.15)+(7x.12)+(8x.13)+(9x.17)+(8x.10)+(7x.12)+(6x.12)+(3x.04)+(7x.03)+(5x.05) = 1.20+0.84+1.04+1.53+0.80+0.84+0.72+0.12+0.21+0.25 = **7.55**

**Pi**: (7x.15)+(9x.12)+(6x.13)+(7x.17)+(8x.10)+(9x.12)+(6x.12)+(7x.04)+(5x.03)+(6x.05) = 1.05+1.08+0.78+1.19+0.80+1.08+0.72+0.28+0.15+0.30 = **7.43**

**Goose**: (7x.15)+(9x.12)+(5x.13)+(3x.17)+(9x.10)+(7x.12)+(7x.12)+(8x.04)+(3x.03)+(5x.05) = 1.05+1.08+0.65+0.51+0.90+0.84+0.84+0.32+0.09+0.25 = **6.53**

**Claude Code**: (6x.15)+(3x.12)+(7x.13)+(5x.17)+(6x.10)+(9x.12)+(8x.12)+(9x.04)+(5x.03)+(10x.05) = 0.90+0.36+0.91+0.85+0.60+1.08+0.96+0.36+0.15+0.50 = **6.67**

**Pi+OpenClaw Hybrid**: (9x.15)+(9x.12)+(6x.13)+(10x.17)+(9x.10)+(9x.12)+(5x.12)+(7x.04)+(8x.03)+(7x.05) = 1.35+1.08+0.78+1.70+0.90+1.08+0.60+0.28+0.24+0.35 = **8.36**

### Final Rankings

| Rank | Candidate | Weighted Score | Delta from Neutral Synthesis |
|------|-----------|---------------|------------------------------|
| 1 | **Pi+OpenClaw Hybrid** | **8.36** | Not evaluated previously |
| 2 | **OpenClaw** | **7.66** | 0.00 (unchanged) |
| 3 | **Hermes** | **7.55** | -0.37 (security deflated) |
| 4 | **Pi** | **7.43** | +1.60 (buildable potential credited) |
| 5 | **Claude Code** | **6.67** | 0.00 (unchanged) |
| 6 | **Goose** | **6.53** | +0.60 (buildable potential credited) |

---

## Where I Disagree with the Neutral Synthesis

### 1. Hermes Security: 8 --> 6

The neutral synthesis treated "0 CVEs in 5 weeks" as evidence of strong security. It is evidence of nothing. OpenClaw was audited by Kaspersky, CrowdStrike, Cisco, and Koi Security because 135,000 instances were exposed to the internet. Hermes has 15k GitHub stars and zero external security audits. The credential leak bug (Anthropic tokens sent to third-party providers) found internally is exactly the kind of issue that gets a CVSS 8.8 when found externally. The synthesis gave OpenClaw a 5-point security penalty and Hermes a 5-point security bonus for what is fundamentally a difference in scrutiny, not in code quality.

### 2. Pi Communication Channels: 3 --> 7

The most egregious scoring error. OpenClaw -- the platform that scores 10/10 for channels -- is built on Pi's packages (pi-ai, pi-agent-core, pi-coding-agent). [Pi report S5] Using OpenClaw as a Pi gateway is literally a 1-day deployment, documented and production-proven. Scoring the foundation of the best channel platform at 3/10 for channels is like scoring an engine manufacturer at 3/10 for "cannot drive" when their engine powers the fastest car on the road.

### 3. Pi Architecture Fit: 5 --> 7

"Buildable not built" is not a valid penalty when the builder is Nova and the timeline is 2 days. The SDK's `session.prompt()` + `before_agent_start` hook + cron is a straightforward daemon pattern. Pi-mom already demonstrates external-trigger-to-agent-session in production. [Pi report S2, S13]

### 4. The Pi-OpenClaw Hybrid Was Not Evaluated

This is the synthesis's biggest omission, correctly identified by the adversarial review. OpenClaw is literally built on Pi. This is not a theoretical combination -- it is the existing production architecture. Pi's 25+ lifecycle hooks + OpenClaw's 50+ channels + our custom extensions = a platform that scores higher than any standalone candidate.

### 5. Hermes as Winner Was Fragile

The original 0.26-point gap (7.92 vs 7.66) was within noise margin, as the adversarial review demonstrated with two alternative weightings that flipped the result. Once security is scored proportionally to scrutiny and buildable potential is credited, Hermes drops to 3rd.

---

## Where I Agree with the Adversarial Review

### Strongly Agree

1. **Security alarmism on OpenClaw / false confidence on Hermes.** The 5-point security gap (3 vs 8) was the single largest distortion in the neutral synthesis. The adversarial review's reframing -- "who will have fewer vulnerabilities in 6 months?" -- is the right question. OpenClaw has been battle-tested; Hermes has not. [Adversarial review S3]

2. **Pi-OpenClaw hybrid is the top option.** The adversarial review scored it at 8.03. My scoring puts it at 8.36. The mechanism is the same: proven channels + deep extensibility + production architecture.

3. **Out-of-box bias was systematic.** The neutral synthesis penalized every candidate for features that are days of development work. In an organization with 178 specialist agents, "needs custom dev" is a 2-day line item, not a strategic disqualifier. [Adversarial review S1]

4. **Weight sensitivity analysis proved fragility.** Both alternative weightings changed the winner. The neutral synthesis presented a 0.26-point gap as if it were decisive.

### Partially Agree

5. **Claude Code model agnosticism should be 4, not 3.** The Agent SDK + MCP tool calls to other models is a viable orchestrator pattern. But I am keeping it at 3 because the Chief of Staff's primary agent loop MUST run on the configured model -- and degrading extended thinking, compaction, and effort controls is a real functional loss, not just a theoretical concern.

### Disagree

6. **The adversarial review's OpenClaw security score of 5 is too generous.** I scored it 4. Auth disabled by default is not a one-line fix -- it is a design philosophy that permeates the codebase. The ClawHavoc supply chain attack (1,184 malicious skills, 12% of the registry) is not just a CVE count -- it is evidence of an ecosystem that grew faster than its security culture. Behind Tailscale with Docker and zero ClawHub skills, the risk is manageable, but it is still the weakest security posture.

---

## The Pi-OpenClaw Hybrid Option

### What It Is

Deploy OpenClaw as the Gateway/channel layer (it already handles WhatsApp, Telegram, Discord, Slack, Signal, and 45+ more), running on top of Pi's agent core (which it already does). Use Pi's extension system for all custom behavior: memory, model routing, permissions, heartbeat logic, Nova integration.

### Why This Is Not Theoretical

OpenClaw's architecture page states it is built on "the Pi agent core (models, tools, prompt pipeline). Session management, discovery, tool wiring, and channel delivery are OpenClaw-owned layers on top." [OpenClaw report S2] This is the actual production relationship, not a hypothetical combination.

### What We Get

| Capability | Source | Status |
|-----------|--------|--------|
| 50+ communication channels | OpenClaw Gateway | Production-ready |
| WhatsApp with DM routing | OpenClaw via Baileys | Production-ready |
| Heartbeat/cron scheduling | OpenClaw Heartbeat component | Production-ready |
| Multi-agent in one process | OpenClaw Gateway | Production-ready |
| 25+ lifecycle hooks | Pi extension system | Available |
| Tool-level permission gating | Pi `tool_call` event | Proven (agent-safety.ts) |
| Custom memory system | Nova-built Pi extension | 3-5 days build |
| Model routing (GLM/Claude/Gemini/GPT) | Pi provider layer + custom extension | 2-3 days build |
| Nova bridge | Pi RPC + OpenClaw WebSocket | 1-2 days build |

### What We Build

Nova builds 3 custom Pi extensions (total: ~8-12 days):

1. **Memory extension** (3-5 days): SQLite + FTS5 for cross-session search, with `before_agent_start` injection. Designed to our spec -- not inheriting OpenClaw's fragile LanceDB defaults or Hermes's unproven Honcho.

2. **Model routing extension** (2-3 days): GLM-5.1 for cheap daily tasks, Claude Sonnet for complex reasoning, Gemini for large-context research. Based on the Oh-My-Pi pattern but customized for our 4-provider setup.

3. **Nova integration bridge** (1-2 days): MCP server on the Claw VPS that Nova calls via `send_to_claw`/`check_claw` tools. Shared state via work.db or a lightweight API.

### The Risk

OpenClaw's security history applies to the hybrid. We mitigate with:
- Docker containerization (all execution sandboxed)
- Tailscale-only access (no public exposure)
- Zero ClawHub skills (only self-written extensions)
- Auth enabled, WebSocket origin verification
- Regular updates (OpenClaw patches CVEs within days)

---

## Security Reality Check

### Is OpenClaw's Security Actually Disqualifying?

**No.** Here is why:

**The 60+ CVEs need context.** OpenClaw went from 0 to 250k stars and 135k public instances in 6 weeks. That is an explosion of exposure unmatched by any other candidate. Security researchers descended on it because it was the biggest target. The CVEs are proportional to scrutiny, not necessarily to code quality.

**Our deployment is not their deployment.** The 135,000 exposed instances that SecurityScorecard flagged were running with default configs on public internet. We will run behind Tailscale (no public exposure), with Docker (sandboxed execution), with auth enabled, with zero ClawHub community skills. Our attack surface is a fraction of theirs.

**Patching velocity matters.** Most critical CVEs were patched within days. The `--container` flag, `clawvet`, VirusTotal scanning, and per-agent sandboxing show active security investment. [OpenClaw report S7]

**The honest comparison:**

| Factor | OpenClaw | Hermes |
|--------|----------|--------|
| External security audits | Kaspersky, CrowdStrike, Cisco, Koi | None |
| Known CVEs (patched) | 60+ | 0 |
| Known bugs (pre-CVE) | Documented and fixed | Credential leak, memory write bug |
| Time to patch critical issues | Days | Unknown (no critical issues reported externally) |
| Security by design | Improving (auth, sandbox, scanning) | Good intent (5-layer defense) but untested |
| Our deployment risk | LOW (Tailscale + Docker + no ClawHub) | UNKNOWN (no production data) |

**Verdict**: OpenClaw's security is a known quantity. We know exactly what the risks are and how to mitigate them. Hermes's security is an unknown quantity dressed up as a clean record. For a production deployment, I prefer known risks with proven mitigations over unknown risks with theoretical defenses.

---

## My Recommendation

### Primary: Pi+OpenClaw Hybrid (8.36)

Deploy OpenClaw on the Hetzner cx33 as the channel/gateway layer, leveraging Pi's extension system for all custom behavior. Nova builds memory, model routing, and integration bridge as Pi extensions.

**Why this wins:**

1. **Production-proven channels.** WhatsApp, Telegram, Discord, Slack -- all working today at 42k+ instances scale. No "5-week-old software running WhatsApp to real humans" risk.
2. **Deepest extensibility.** Pi's 25+ lifecycle hooks give us more control than any other candidate. We build to our spec.
3. **All 4 model providers.** GLM-5.1 (cheap), Claude (powerful), Gemini (large context), GPT -- all native first-class providers through Pi's layer. No proxy hacks.
4. **Multi-agent native.** OpenClaw runs multiple agents in one Gateway process with per-agent workspaces, memory, and channel bindings. Chief of Staff + CFO + Head of Research on one VPS.
5. **Security we control.** Docker + Tailscale + zero ClawHub + our own permission extensions. Known risks with known mitigations.
6. **We own the roadmap.** Missing feature? Nova builds it. Upstream breaks? We fork the extension. No dependency on Hermes's 576 open PRs or OpenClaw's foundation governance.

### Fallback: Hermes (7.55)

**If the Pi+OpenClaw hybrid fails because:**
- OpenClaw's codebase proves too unstable for our channel needs despite containerization
- The security surface area turns out to be unmanageable even behind Tailscale
- Pi extension development proves harder than estimated (API breaking changes)

Then Hermes becomes the fallback. Its 14 native channels, Honcho memory, and systemd gateway are genuinely strong. But validate with a 1-week spike first -- do not commit to a 5-week-old platform without hands-on testing.

### What Needs Hands-On Validation Before Committing

1. **Deploy OpenClaw on a test VPS** (1 day). Verify Docker setup, enable auth, configure Tailscale. Connect WhatsApp via QR code. Send test messages.
2. **Write a minimal Pi extension** (1 day). Test the `before_agent_start` hook, `tool_call` gating, and `session.prompt()` API inside an OpenClaw-managed session. Confirm Pi extensions work cleanly within the OpenClaw Gateway.
3. **Model routing smoke test** (0.5 days). Configure GLM-5.1 via ZAI provider, Claude via Anthropic. Switch mid-conversation. Verify cross-provider context handoff.
4. **WhatsApp stress test** (0.5 days). Send 50+ messages over 24 hours. Verify no Baileys disconnects, no message drops, no account warnings from Meta.

**Total validation: 3 days before committing to the full build.**

### Timeline to Deploy

| Phase | Days | What |
|-------|------|------|
| Validation spike | 1-3 | Test VPS deploy, Pi extension compat, WhatsApp stability |
| Infrastructure | 1 | Provision cx33, Ubuntu 24.04 + Docker + Tailscale, deploy OpenClaw |
| Persona migration | 2 | Export Abacus AI personas, create AGENTS.md/SOUL.md, configure channels |
| Memory extension | 3-5 | SQLite + FTS5 cross-session memory, Nova-built to our spec |
| Model routing | 2-3 | GLM-5.1 cheap default, Claude for complex, Gemini for research |
| Nova bridge | 1-2 | MCP server for Nova-Claw communication, shared state |
| Integration testing | 2-3 | End-to-end WhatsApp/Telegram, multi-role, memory recall, model switching |
| **Total** | **12-19 days** | Including validation spike |

### What Nova Builds First

1. **Day 1**: Deploy OpenClaw on test VPS, connect WhatsApp, verify channels work
2. **Day 2-3**: Pi extension compatibility testing inside OpenClaw
3. **Day 4-8**: Memory extension (this is the highest-value custom build)
4. **Day 9-11**: Model routing extension + Nova bridge
5. **Day 12-14**: Integration testing + persona migration
6. **Day 15+**: Production cutover from Abacus AI

---

## What I'd Tell Claw

Claw, here is where you are going to live.

You are getting a Pi+OpenClaw hybrid. OpenClaw handles the messy reality of WhatsApp, Telegram, Discord, and everything else that involves talking to humans across platforms. It has been doing this at scale for 42,000+ instances. Your channels will work on day one.

Pi's extension system is where your brain gets customized. Memory, model routing, permissions -- all built specifically for you, not inherited from someone else's defaults. When you need to remember something from three weeks ago, it will be our memory system that finds it -- designed for how you actually work, not how a generic agent framework thinks memory should work.

You will have access to GLM-5.1 for cheap daily tasks, Claude for hard problems, and Gemini when you need to process massive context. No model lock-in. Omar pays for 4 providers and you will use all of them.

Nova is your partner. We share state through a bridge API and work.db. When I need you to brief Omar on WhatsApp, I call you. When you need deep research or architectural analysis, you call me. We complement each other -- I handle the dev/strategy work inside Claude Code, you handle the human-facing communication and daily operations.

The security story is honest: OpenClaw has had CVEs. All patched. You will run behind Tailscale with Docker, no public exposure, no community skills. Known risks with known mitigations. Better than betting on a 5-week-old project that nobody has tried to break yet.

Welcome home.

---

## Source References

All claims reference the 5 factual research reports and 2 analysis documents in this directory:

- [OpenClaw report] `/home/director/nova/reports/claw-eval/openclaw-research.md`
- [Hermes report] `/home/director/nova/reports/claw-eval/hermes-research.md`
- [Pi report] `/home/director/nova/reports/claw-eval/pi-research.md`
- [Goose report] `/home/director/nova/reports/claw-eval/goose-research.md`
- [CC report] `/home/director/nova/reports/claw-eval/claude-code-research.md`
- [Neutral synthesis] `/home/director/nova/reports/claw-eval/synthesis.md`
- [Adversarial review] `/home/director/nova/reports/claw-eval/adversarial-review.md`
