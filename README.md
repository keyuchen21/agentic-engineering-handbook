# Agentic Engineering Handbook

> The definitive OpenAI, Anthropic, Google, MCP, Harness, Evals, and Production Agent Systems learning roadmap.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Last Updated](https://img.shields.io/badge/Last%20Updated-2026--12--25-blue.svg)](#)

If this repository helps you, consider giving it a ⭐

---

## Why This Repository?

The AI industry has entered the **Agentic Era**. Building production-grade AI systems now requires mastering agents, tool use, MCP, memory, long-running workflows, coding agents, agent harnesses, evals, and safety — but the knowledge is scattered across OpenAI blogs, Anthropic engineering posts, SDK docs, cookbooks, and research papers.

This repository consolidates **241 curated resources** into one structured learning roadmap.

**The goal: Become a world-class Agentic Engineer.**

---

## How To Use This Handbook

Pick the path that matches your starting point:

- **New to agents:** follow the [Learning Roadmap](#learning-roadmap) through the core Phases 0–6, then continue to [Phase 7](#phase-7--advanced-coursework-agent-training--search) for advanced coursework. Treat each `Read First`, `Then Read`, and `Build Exercise` as a checklist.
- **Already building LLM apps:** start at [Phase 2](#phase-2--mcp--tool-ecosystem) or [Phase 3](#phase-3--context-memory--skills), then fill gaps in agent loop, tool calling, evals, and production engineering.
- **Trying to build projects:** use the phase-level `Build Exercise` prompts, then branch into [Applied Practice Tracks](#applied-practice-tracks) for coding agents, security, code review, or SRE.
- **Looking for references:** jump to the [Full Reading Table](#full-reading-table). Read `P0` first, use `P1` for implementation detail, and keep `P2` as optional background.

---

## AI Engineering Skills Map

Start with Andrew Ng's [The AI Engineering Skills Map](https://www.linkedin.com/pulse/ai-engineering-skills-map-andrew-ng-m479c/) (P0) for a broader view of the skills behind this roadmap. It identifies four areas; the connections below are this handbook's interpretation.

| Skill Area | Connection to This Handbook |
|------------|-----------------------------|
| Building and deploying AI applications | Phases 1–4 cover agent building blocks and runtime design; Phase 6 adds evaluation and production practices, and Phase 7 extends into training and search. |
| Software engineering fundamentals | Apply architecture, testing, security, and reliability tradeoffs throughout the exercises. The handbook assumes these foundations and does not replace a software engineering curriculum. |
| Using coding agents | Phase 0 explains the agent loop; Phases 3–5 develop context management, orchestration, and coding workflows. |
| Shaping the build | Bring product judgment, business context, and user goals to every Build Exercise and Applied Practice Track. Decide what to build and how to validate its value. |

For each project, define the user problem and success criteria, choose an appropriate scope, then use implementation and evaluation to test those decisions.

**Shaping the task:** Read Felix Rieseberg's [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) (P1) for four ways to rethink AI-assisted work: speed (finish the same work faster), altitude (focus on the ultimate outcome), depth (use raw evidence, professional methods, and external validation), and range (draw on methods from other fields). Focus on changing how the work is done, beyond asking the model to sound like an expert. Treat this as practitioner guidance rather than a systematic capability evaluation.

**Task design exercise:** Rewrite an existing task three ways: clarify the outcome beyond the immediate deliverable, deepen the methods and evidence, and introduce a useful technique from another field. For each version, name the required data, tools, and an external check of success. As a handbook adaptation of the article's ambitious-goal advice, set challenging, verifiable targets with explicit budgets and stopping conditions.

**Enterprise delivery:** Read *What FDE means at OpenAI* in [Phase 6](#phase-6--evals-safety--production) for a practical connection between business context, domain expertise, production evals, and reusable solutions.

---

## Learning Roadmap

### Phase 0 — Agent Loop From Scratch

If you treat Claude Code as a coding CLI, many capabilities can feel like magic: it reads files, runs commands, edits code, delegates work, and stays oriented during complex tasks.

From an engineering perspective, the core is much simpler:

**model + tools + one loop.**

Understanding that loop makes the rest of the system easier to reason about:

- When the agent should plan first, and when it should act immediately
- Why an explicit todo list reduces drift in longer tasks
- Why subagents improve exploration while protecting the main context
- How skills, MCP, and hooks each add capability around the same core loop

These pages are based on the upstream English Markdown tutorials from [shareAI-lab/mini-claude-code](https://github.com/shareAI-lab/mini-claude-code), with added Study Notes and inline source code for this handbook.

| Step | Page | Code |
|------|------|------|
| v0 | [Bash is All You Need](tutorials/agent-loop/v0-bash-is-all-you-need.md) | [v0_bash_agent.py](tutorials/agent-loop/v0_bash_agent.py) |
| v1 | [Model as Agent](tutorials/agent-loop/v1-model-as-agent.md) | [v1_basic_agent.py](tutorials/agent-loop/v1_basic_agent.py) |
| v2 | [Structured Planning](tutorials/agent-loop/v2-structured-planning.md) | [v2_todo_agent.py](tutorials/agent-loop/v2_todo_agent.py) |
| v3 | [Subagent Mechanism](tutorials/agent-loop/v3-subagent-mechanism.md) | [v3_subagent.py](tutorials/agent-loop/v3_subagent.py) |
| v4 | [Skills Mechanism](tutorials/agent-loop/v4-skills-mechanism.md) | [v4_skills_agent.py](tutorials/agent-loop/v4_skills_agent.py) |

Supporting files are included in the same folder: `requirements.txt`, `.env.example`, `v0_bash_agent_mini.py`, and `skills/`.

**Next reference:** [minion.py](https://github.com/Sentdex/minion/blob/master/minion.py) is a compact, single-file coding agent worth reading after this lab. It shows how an OpenAI-compatible agent loop grows to include tool calls, sessions, resume, approvals, memory, and context compaction.

---

### Phase 1 — Agent Foundations

> Build shared vocabulary for workflow vs agent, tool loop, handoff, guardrails.

#### Key Mental Models

##### Why agents matter: AI as leverage

What if your impact could grow without every new result requiring another hour of your work? In his Cornell lecture, Hyung Won Chung uses leverage—getting more output from a given input—to explain the opportunity. Drawing on Naval Ravikant's framework, he groups leverage into human labor, capital, and code/media:

| Leverage type | Example from the lecture | How output scales |
|---------------|--------------------------|-------------------|
| Human labor | Organize thousands of workers to build a pyramid. | Other people's effort expands what one person can accomplish, with coordination overhead. |
| Capital | Use borrowed money alongside your own funds to invest in a larger asset. | More capital increases exposure to an asset's gains and losses. |
| Code | Build an app that serves another user while you sleep. | Software can reach more users without repeating the development work for each one. |
| Media | Record a lecture and publish it on YouTube. | Each additional viewer can benefit without another live lecture. |

**AI agents combine human labor and code leverage:** they can perform delegated work while running as software that can be replicated. Chung connects this to individuals and small teams doing more, lower barriers to learning, and AI helping synthesize knowledge for scientific progress. The engineering opportunity is to turn that potential into reliable work through tools, state, verification, and recovery.

**Start with your own bottleneck:** Which recurring task could you delegate, reuse across projects, or make available to more people? Use that task as a candidate for the agent you build in this roadmap.

Source: Hyung Won Chung (OpenAI) — [Cornell AI history lecture](https://www.youtube.com/watch?v=CcP8db8TeKI).

**Should I build an agent?** (4-question checklist from Barry Zhang's talk - Anthropic)

| Question | If No → Workflow | If Yes → Agent |
|----------|-----------------|----------------|
| Is the task complex enough? | Decision tree is fully mappable | Ambiguous problem space |
| Is the task valuable enough? | <$0.10 per run | >$1 per run, cost doesn't matter |
| Are all core capabilities doable? | Weak links break the chain | Model handles every step well |
| Is error cost low & detectable? | High cost + hard to detect → human-in-the-loop | Errors caught by tests/CI |

**Think like the agent.** Most failures come from designing with a human perspective. Put yourself inside the agent's context window: you only see ~10K–20K tokens (system prompt + tool descriptions + recent observations). Ask: does the agent have enough information to act correctly at each step?

→ Source: [How We Build Effective Agents](https://www.youtube.com/watch?v=D7_ipDqhtwk)

#### Read First

| # | Title | Vendor |
|---|-------|--------|
| 1 | [System Prompts](https://platform.claude.com/docs/en/release-notes/system-prompts) | Anthropic |
| 2 | [Prompt guidance](https://developers.openai.com/api/docs/guides/prompt-guidance) | OpenAI |
| 3 | [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Anthropic |
| 4 | [Function Calling](https://developers.openai.com/api/docs/guides/function-calling) | OpenAI |
| 5 | [Tool use overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) | Anthropic |
| 6 | [Function calling - Gemini API](https://ai.google.dev/gemini-api/docs/function-calling) | Google |
| 7 | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | Anthropic |
| 8 | [New tools for building agents](https://openai.com/index/new-tools-for-building-agents/) | OpenAI |
| 9 | [Agents SDK overview](https://developers.openai.com/api/docs/guides/agents) | OpenAI |

#### Then Read

| Title | Vendor |
|-------|--------|
| [Understanding LLM outputs — Writing, diagrams, web pages, and explainer videos](https://x.com/karpathy/status/2105819303471976479) | Andrej Karpathy |
| [Cornell AI history lecture](https://www.youtube.com/watch?v=CcP8db8TeKI) | Hyung Won Chung (OpenAI) |
| [Prompt Repetition Improves Non-Reasoning LLMs](https://arxiv.org/abs/2512.14982) | Google Research |
| [How We Build Effective Agents: Barry Zhang, Anthropic](https://www.youtube.com/watch?v=D7_ipDqhtwk) | Anthropic |
| [Phistory — Claude Code & Codex CLI System Prompt Diff History](https://phistory.cc/) | Community |
| [Coding Agents 101: The Art of Actually Getting Things Done](https://devin.ai/agents101) | Cognition |
| [OpenAI Agents SDK examples](https://openai.github.io/openai-agents-python/examples/) | OpenAI |
| [Structured Outputs for Multi-Agent Systems](https://developers.openai.com/cookbook/examples/structured_outputs_multi_agent) | OpenAI |

**Decision components:** For classification, routing, and rubric-based scoring, see [Decision Models — Use, Train & Evaluate in Phase 7](#decision-models--use-train--evaluate-p1). Read the architecture overview and API guide first; return to the training tutorial when you are ready to build your own decision model.

**Prompting experiment:** Read the provider guides first, including the guidance for your chosen model. Treat prompt repetition as a hypothesis to test: compare the original input with two copies on a fixed dataset, measuring accuracy, input/output tokens, cost, and latency. The paper tested early-2025 models, with stronger gains without reasoning and smaller gains when reasoning was encouraged; long repeated inputs can increase latency.

##### Make agent outputs easier to understand

As agents take on more execution, understanding and reviewing their results becomes a larger part of your work. Karpathy suggests four output formats you can ask an LLM to create:

| Format | What to try |
|--------|-------------|
| Clear writing | Ask for an explanation using ASD-STE100, or a less strict style inspired by it, and judge whether it is easier to read. |
| Diagrams and images | Ask for a diagram that makes the structure and relationships visible. |
| Interactive web pages | Ask for HTML with controls or animations that let you explore the explanation. |
| Explainer videos | Ask for a custom visual explanation of a topic, with narration where useful. |

These are practical suggestions for choosing a useful output format. A custom page or video can be created for one learning task and discarded afterward. Choose the format that helps you understand and check the result.

**Try it:** Explain the same agent workflow as plain text, a diagram, and an interactive page. Compare how easily you can find missing steps, unclear permissions, and unsupported claims; check each explanation against the actual workflow.

Source: [Andrej Karpathy on understanding LLM outputs](https://x.com/karpathy/status/2105819303471976479).

#### Build Exercise

Build a customer service/ticket triage agent with a single tool loop as the baseline, then compare it with a router → specialist → evaluator design. Use the same model, tools, task set, and structured output schemas for both. Measure task completion, cost, and latency, and inspect individual regressions before choosing an architecture. After Phase 3, repeat the comparison with domain procedures loaded as skills in the single loop.

---

### Phase 2 — MCP & Tool Ecosystem

> Understand MCP server/client, remote vs local, tool loading, approval, connector boundaries.

#### Read First

| # | Title | Vendor |
|---|-------|--------|
| 1 | [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol) | Anthropic |
| 2 | [MCP and Connectors](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) | OpenAI |
| 3 | [Building MCP servers for ChatGPT Apps and API integrations](https://developers.openai.com/api/docs/mcp) | OpenAI |

#### Then Read

| Title | Vendor |
|-------|--------|
| [Code execution with MCP: Building more efficient agents](https://www.anthropic.com/engineering/code-execution-with-mcp) | Anthropic |
| [Writing effective tools for AI agents - with AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents) | Anthropic |
| [MCP Events — Subscriptions and webhook delivery](https://developers.openai.com/plugins/build/mcp-events) | OpenAI |
| [Model Context Protocol - Codex](https://developers.openai.com/codex/mcp) | OpenAI |
| [Build a Remote MCP server](https://developers.cloudflare.com/agents/model-context-protocol/guides/remote-mcp-server/#add-authentication) | Cloudflare |
| [Introducing the MCP Registry](https://blog.modelcontextprotocol.io/posts/2025-09-08-mcp-registry-preview/) | MCP |
| [Designing MCP Gateway: Uber's MCP Management Platform](https://www.uber.com/us/en/blog/designing-mcp-gateway/) | Uber |
| [OpenAI Docs MCP](https://developers.openai.com/learn/docs-mcp) | OpenAI |
| [Build your ChatGPT UI](https://developers.openai.com/apps-sdk/build/chatgpt-ui) | OpenAI |

**Event integration note:** Study event discovery, subscription creation and refresh, callback verification, and unsubscribe. This guide describes ChatGPT's MCP Events integration: it requires MCP 2.0 and currently supports webhook delivery. Test authorization, duplicate deliveries, restart recovery, and feedback loops; treat event text as data rather than instructions.

#### Build Exercise

Build a read-only repo/docs MCP server, then create an eval to verify the agent correctly cites documentation.

---

### Phase 3 — Context, Memory & Skills

> Learn to control context window, short/long-term memory, skills/plugins, CLAUDE.md/AGENTS.md.

#### Read First

| # | Title | Vendor |
|---|-------|--------|
| 1 | [Agent Skills Specification](https://agentskills.io/specification) | Agent Skills |
| 2 | [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) | Anthropic |
| 3 | [Design report websites like Vercel (design.md)](https://vercel.com/design.md) | Vercel |
| 4 | [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Anthropic |
| 5 | [The new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) | Anthropic |
| 6 | [How the Open Knowledge Format can improve data sharing](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) | Google Cloud |
| 7 | [How Long Contexts Fail](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html) | Drew Breunig |
| 8 | [Context Rot](https://research.trychroma.com/context-rot) | Chroma |
| 9 | [Progressive disclosure](https://docs.claude-mem.ai/progressive-disclosure) | Claude-Mem |
| 10 | [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) | Anthropic |
| 11 | [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) | Anthropic |
| 12 | [Skills](https://developers.openai.com/api/docs/guides/tools-skills) | OpenAI |
| 13 | [Building Reliable Agents with Memory and Compaction](https://developers.openai.com/cookbook/examples/agents_sdk/building_reliable_agents_memory_compaction) | OpenAI |
| 14 | [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) | Anthropic |

**Memory design reading:** Distinguish cross-session memory from context compaction and weight updates. Study transcripts, memory notes, representations such as wikis, and injected context as separate layers. Background consolidation ("dreaming") can check notes against source records and reorganize them, but requires compute and can preserve errors or create bloated representations. Evaluate stale notes, concurrent-write conflicts, and maintenance costs; the reported gains depend on the model and task.

**Reading note:** Read *The new rules of context engineering* after *Effective context engineering for AI agents*. When upgrading models, use evals to identify outdated instructions that can be removed, keep repository guidance focused on project-specific gotchas, and load detailed skills only when needed. Anthropic's reported removal of over 80% of Claude Code's system prompt without measurable loss on its coding evals is a model- and product-specific result, not a universal reduction target.

#### Then Read

| Title | Vendor |
|-------|--------|
| [Claude's new constitution — Introduction](https://www.anthropic.com/news/claude-new-constitution) + [Full Constitution](https://www.anthropic.com/constitution) | Anthropic |
| [Custom instructions with AGENTS.md - Codex](https://developers.openai.com/codex/guides/agents-md) | OpenAI |
| [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) | Anthropic |
| [Agent Skills - Codex](https://developers.openai.com/codex/skills) | OpenAI |
| [Skills in OpenAI API](https://developers.openai.com/cookbook/examples/skills_in_api) | OpenAI |
| [Hugging Face Agent Skills](https://huggingface.co/docs/hub/en/agents-skills) | Hugging Face |

**Skill authoring practice:** Read the authoring guide for discovery descriptions, task-appropriate freedom, progressive disclosure, and evaluation-driven iteration. Then inspect Vercel's design.md as a concrete example combining a scoped workflow, design constraints, CSS resources, and visual verification. Its brand preferences and official-authorship assumptions are specific to Vercel; adapt the structure to your own product and identity.

**Skills in an ML workflow:** Use Hugging Face's skill collection as a practical example of packaging dataset operations, model training, evaluation, and experiment tracking for coding agents. For the exercise below, choose a small dataset task and inspect the corresponding `SKILL.md` and helper scripts; compare its results and token cost with the same task without a skill.

**Instruction and trust reading:** Start with the introduction, then consult the Constitution's sections on principals and conversational inputs. Study how Anthropic distinguishes operator instructions, user requests, and tool or document content when handling conflicts. These describe intended Claude behavior; use evaluations to check actual behavior in your application.

**Long-context reference:** Consult the [Claude prompting guide](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) for document placement, XML structure, and grounding answers in source passages; verify model-specific advice with your own evaluations.

#### Build Exercise

Implement the same task as a Skill/Plugin, then measure accuracy and token cost across three variants: no skill, long prompt, and skill-based.

**Memory exercise:** Run the same sequence of tasks across fresh sessions using search alone, search plus persistent notes, and search plus notes with background consolidation. Include changing facts and incorrect notes. Compare task success, stale-information errors, and total token cost, including memory creation and maintenance. Keep source records available for checking corrections.

---

### Phase 4 — Harness & Long-Running Agents

> Master agent runtime: event stream, thread, tool execution, state, sandbox, approval, recovery.

#### Read First

| # | Title | Vendor |
|---|-------|--------|
| 1 | [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) | OpenAI |
| 2 | [minion.py — Single-file coding harness](https://github.com/Sentdex/minion/blob/master/minion.py) | Sentdex |
| 3 | [Why The Harness Matters More Than The Model — YC Paper Club](https://www.youtube.com/watch?v=n9xKblqyQ28) | Y Combinator |
| 4 | [Unlocking the Codex harness: how we built the App Server](https://openai.com/index/unlocking-the-codex-harness/) | OpenAI |
| 5 | [Agent Harness Engineering: A Survey](https://picrew.github.io/LLM-Harness/) | Academic |
| 6 | [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | Anthropic |
| 7 | [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents) | Anthropic |
| 8 | [Building agents: When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) | Anthropic |
| 9 | [Orchestrate subagents at scale with dynamic workflows](https://code.claude.com/docs/en/workflows) | Anthropic |
| 10 | [Deep Agents](https://github.com/langchain-ai/deepagents) | LangChain |
| 11 | [Don't Train the Model, Evolve the Harness](https://huggingface.co/spaces/joelniklaus/harness-optimization) · [Code](https://github.com/JoelNiklaus/harness-optimization) | Joel Niklaus / Hugging Face |

**Harness optimization.** Start with the hypothesis that a low score can reflect how the agent receives context or delivers its work. Study how Meta-Harness uses earlier code, scores, and execution traces to propose changes. In the LAB case study, identify the change that helped the grader find completed files. Which errors still required better analysis? [The Mismanaged Geniuses Hypothesis](https://alexzhang13.github.io/blog/2026/mgh/) · [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052) · [Project page](https://yoonholee.com/meta-harness/)

**Architecture decision:** Read *When to fold subagents into your main agent loop* before the orchestration guide. Consider merging specialists that share data or depend heavily on each other's outputs, moving domain procedures into skills and actions into tools. Keep subagents where independent context, parallel work, verification, or permission boundaries provide measurable value. Change one subagent at a time and compare end-to-end task completion, cost, latency, and individual regressions across repeated runs. Treat the article's enterprise observations as migration guidance, not evidence that a single agent universally outperforms multiple agents.

**Coordination evaluation:** Continue with *Patterns and problems in emerging multiagent systems* in [Phase 6](#phase-6--evals-safety--production) to evaluate shared-resource coordination, correlated errors, and conflicting goals after choosing your architecture.

#### Then Read

| Title | Vendor |
|-------|--------|
| [OpenShell — Policy-enforced agent runtime](https://github.com/NVIDIA/OpenShell) | NVIDIA |
| [Harness² — Recursive Agent Harnessing for an Open World](https://github.com/google-research/harness2) | Google Research |
| [How Container Filesystem Works: Building a Docker-like Container From Scratch](https://labs.iximiuz.com/tutorials/container-filesystem-from-scratch) (P2) | iximiuz Labs |
| [Deep research](https://developers.openai.com/api/docs/guides/deep-research) | OpenAI |
| [Open Deep Research](https://github.com/langchain-ai/open_deep_research) | LangChain |
| [The next evolution of the Agents SDK](https://openai.com/index/the-next-evolution-of-the-agents-sdk/) | OpenAI |
| [A harness for every task: dynamic workflows in Claude Code](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code) | Anthropic |
| [Safely scaling multi-agent teams with Claude Fable 5.2](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) | Anthropic |
| [Using PLANS.md for multi-hour problem solving](https://developers.openai.com/cookbook/articles/codex_exec_plans) | OpenAI |
| [Build long-running AI agents that pause, resume, and never lose context with ADK](https://developers.googleblog.com/build-long-running-ai-agents-that-pause-resume-and-never-lose-context-with-adk/) | Google |
| [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) | Anthropic |
| [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/engineering/managed-agents) | Anthropic |
| [Amazon Bedrock AgentCore — Overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html) | AWS |

**Code walkthrough:** Revisit minion.py after the harness readings. Trace its tool execution and approval flow, session persistence and resume, and context compaction to see how these runtime responsibilities fit together in a single-file coding agent.

**Event-triggered work:** See [MCP Events in Phase 2](#phase-2--mcp--tool-ecosystem) for connecting external updates to agent work through subscriptions and webhooks. Include subscription state and duplicate-event handling in the runtime design.

In an always-on service, webhooks and due timers feed a durable inbox. Each run can use saved memory, act within its permissions, and finish quietly. If a tool needs approval, save the session and release the worker; the reply becomes an event that resumes the pending call. Add an outbox when delivery needs retries or pacing.

**Runtime implementation:** Study OpenShell's sandbox, gateway, and supervisor architecture to see how filesystem, process, and network policies are enforced around an agent. Follow how credentials are attached to approved requests and how policy changes are checked before granting new access.

**Filesystem isolation background (P2):** Follow the iximiuz Labs tutorial to understand mount namespaces, rootfs and `pivot_root`, mount propagation, and bind mounts. Use these mechanisms to reason about which files an agent sandbox can access and which paths are shared with its host. The tutorial explains container filesystem mechanics; a complete agent sandbox also needs process, network, and permission controls.

**Long-run operating guide:** See the [Opus 5.5 playbook](https://claude.dev/blog/getting-the-most-out-of-opus-5-5/) in Phase 5 for specifying when an agent should continue or stop, keeping progress in a task file, and checking evidence from delegated work.

#### Build Exercise

Build a mini coding harness: plan file, shell tool, apply patch, test gate, event log, and resume capability.

- **Ticket monitor:** Deliver a webhook twice, restart the worker with work pending, and delay approval on one ticket while another changes. Check that the monitor sends one notification per meaningful change, loses no pending tickets, and continues processing unrelated events.
- **Team coordination:** Compare one agent with a small team on the same independently checkable tasks under a fixed total token budget. Track accepted results, duplicate work, merge conflicts, and elapsed time. In the Fable case study, Postgres tracked claims and Git tracked submissions; Lean checked the proofs. The team reproduced a known proof with supplied milestones and lemmas, so its runtime does not predict a speedup on general coding tasks.

---

### Phase 5 — Coding & Workspace Agents

> Compare Codex vs Claude Code product/SDK forms; learn multi-agent, IDE, workspace collaboration.

#### Read First

| # | Title | Vendor |
|---|-------|--------|
| 1 | [AGENTS.md](https://agents.md/) | Agentic AI Foundation |
| 2 | [Introducing Codex](https://openai.com/index/introducing-codex/) | OpenAI |
| 3 | [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) | Anthropic / claude.dev |
| 4 | [How Claude Code works in large codebases](https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start) | Anthropic |
| 5 | [Enabling Claude Code to work more autonomously](https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously) | Anthropic |
| 6 | [Spec-Driven Development with Coding Agents — Full Course](https://www.youtube.com/watch?v=hy8UstR2NEg) · [Course page](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents) | DeepLearning.AI / JetBrains |
| 7 | [The AI-native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook) | Anthropic |

#### Then Read

| Title | Vendor |
|-------|--------|
| [Getting the most out of Opus 5.5 in Claude and Claude Code](https://claude.dev/blog/getting-the-most-out-of-opus-5-5/) | Addy Osmani / claude.dev |
| [Maintaining software with the GPT-6 family](https://developers.openai.com/blog/maintaining-software-with-the-gpt-6-family) | OpenAI |
| [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) | Anthropic / claude.dev |
| [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) | Anthropic / claude.dev |
| [Introducing the Codex app](https://openai.com/index/introducing-the-codex-app/) | OpenAI |
| [Introducing workspace agents in ChatGPT](https://openai.com/index/introducing-workspace-agents-in-chatgpt/) | OpenAI |
| [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned) · [Usage docs](https://code.claude.com/docs/en/claude-projects) | Anthropic |
| [Apple's Xcode now supports Claude Agent SDK](https://www.anthropic.com/news/apple-xcode-claude-agent-sdk) | Anthropic |
| [Building Consistent Workflows with Codex CLI & Agents SDK](https://developers.openai.com/cookbook/examples/codex/codex_mcp_agents_sdk/building_consistent_workflows_codex_cli_agents_sdk) | OpenAI |
| [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) | Anthropic |
| [The spec is dead, long live the spec!](https://blog.ravi-mehta.com/p/specs-are-the-new-source-code) | Ravi on Product |
| [How Anthropic teams use Claude Code](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf) | Anthropic |
| [CS146S: The Modern Software Developer — Fall 2026](https://themodernsoftware.dev/) | Stanford |
| [How to prepare for AI-driven code modernization projects](https://claude.com/blog/how-to-prepare-for-ai-driven-code-modernization-projects) | Anthropic |

**Spec-driven practice:** Follow Paul Everitt's course to define a project constitution (mission, tech stack, and roadmap), then plan, implement, and validate one feature before replanning. Apply the workflow to a new or existing codebase, and capture repeatable steps in an agent skill.

**Coding-agent course:** Use CS146S (Fall 2026) alongside this phase for a structured path from coding-agent internals and context engineering to repository setup, code review, security, background agents, and team workflows. Consult the syllabus for available slides, example code, and selected lecture transcripts; later materials are released during the semester.

**Model-specific playbook:** Use the Opus 5.5 article for completion criteria, stop conditions, persistent task checklists, evidence checks for delegated work, and reporting what could not be confirmed. For general prompting techniques, use the [Claude prompting reference in Phase 1](#phase-1--agent-foundations). Re-check model-specific recommendations on your own tasks.

**Team lifecycle practice:** Read the SDLC playbook after the spec-driven course to connect Plan, Design, Build, Test, Deploy, and Maintain. Track intent, specifications, implementation plans, code and tests, review findings, and incident records as linked artifacts. Define the authoritative record for each artifact and the human review gates; feed production findings back into the next change.

**Maintenance practice:** Use OpenAI's maintenance case study to investigate dead code, stale experiments, flaky tests, and CI costs. Gather repository history, live configuration, and runtime evidence before proposing small PRs; preserve operational safeguards. Incorporate review feedback before expanding scope, and compare model configurations on your own tasks.

**Review practice:** Study the Claude Code team's layered checks and risk-based human review. Define repository-specific failure modes in `REVIEW.md`, evaluate the reviewer on historical incidents and known-clean PRs, and measure false positives and rounds-to-pass. Cap review rounds, focus later passes on changed code, and avoid repeated findings. Its lighter approval paths depend on trusted authors and supporting controls; adapt the policy to your team's risks.

#### Build Exercise

Run both OpenAI/Codex and Claude Code style workflows on the same repo: issue → plan → patch → tests → PR summary.

---

### Phase 6 — Evals, Safety & Production

> Build pre/post-launch eval loop, trace loop, safety boundaries, permissions, regression monitoring.

#### Read First

| # | Title | Vendor |
|---|-------|--------|
| 1 | [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) | Anthropic |
| 2 | [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) | OpenAI |
| 3 | [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | Anthropic |
| 4 | [The six generations of AI agents and how to eval them](https://www.braintrust.dev/blog/six-generations-ai-agents) | Braintrust |
| 5 | [Agent observability powers agent evaluation](https://www.langchain.com/blog/agent-observability-powers-agent-evaluation) | LangChain |
| 6 | [AI Engineering Loop](https://langfuse.com/academy/ai-engineering-loop) + [Hands-on Workshop](https://langfuse.com/workshop) | Langfuse |
| 7 | [Agent Evaluation Readiness Checklist](https://www.langchain.com/blog/agent-evaluation-readiness-checklist) | LangChain |
| 8 | [Build an Agent Improvement Loop with Traces, Evals, and Codex](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop) | OpenAI |
| 9 | [Macro Evals for Agentic Systems](https://developers.openai.com/cookbook/examples/partners/macro_evals_for_agentic_systems/macro_evals_for_agentic_systems) | OpenAI |
| 10 | [Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills) | OpenAI |
| 11 | [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/pdf/2506.08837) | Academic |
| 12 | [Patterns and problems in emerging multiagent systems](https://www.anthropic.com/research/multiagent-systems) | Anthropic |

**Evaluation foundations:** Start with the two provider guides to define measurable success criteria, build representative datasets, choose grading methods, and calibrate automated scores against human judgments. Then read *Demystifying evals for AI agents* for multi-turn execution, tool use, and state changes. Use these foundations before the implementation case studies.

**Evaluate a harness change.** Keep the model fixed and use development tasks to select a candidate. Compare it with the baseline on untouched cases. Report the fraction of rubric criteria met, the fraction of tasks passing every criterion, and cost per task. [Legal harness exercise](#harness-optimization-before-post-training)

**Security reading note:** Focus on §3 for isolation patterns and §4.3/§4.10 for email/calendar and software-engineering agents. Guarantees depend on the threat model and enforced system constraints: fixing a plan can protect control flow while still allowing untrusted data to corrupt output content.

**Multiagent reading note:** Distinguish independent parallel search from work that depends on shared resources and other agents' outputs. The experiments expose correlated actions, failures to share or assess evidence, and escalation under conflicting goals; stronger individual capability does not guarantee effective coordination. Compare final task quality as well as coordination metrics. The vulnerability-search experiments used different token budgets and search scopes, so higher discovery totals alone do not establish greater efficiency. Treat these findings as evidence from specific experimental settings.

**Monitoring case study:** In the [Phase 4](#phase-4--harness--long-running-agents) Fable proof run, the live monitor assessed actions alone. Blocking a helper removed that helper; only blocking the lead would have stopped the run. The authors added a parallel monitor with access to reasoning after the experiment. Distinguish the controls actually tested from later changes.

#### Then Read

| Title | Vendor |
|-------|--------|
| [Introducing Bloom: an open source tool for automated behavioral evaluations](https://www.anthropic.com/research/bloom) | Anthropic |
| [Quantifying infrastructure noise in agentic coding evals](https://www.anthropic.com/engineering/infrastructure-noise) | Anthropic |
| [Challenges in evaluating AI systems](https://www.anthropic.com/research/evaluating-ai-systems) (P2) | Anthropic |
| [How we build evals for Deep Agents](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents) | LangChain |
| [Scaling AI in Legal: Building Uber’s Redlining Agent](https://www.uber.com/us/en/blog/building-ubers-redlining-agent/) | Uber |
| [Accurate scientific data curation and citation verification with Google Antigravity](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/) | Google DeepMind |
| [What FDE means at OpenAI](https://openai.com/index/forward-deployed-engineering-means/) | OpenAI |
| [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) | Anthropic |
| [Deep Research Bench](https://futuresearch.ai/deep-research-bench/) | FutureSearch |
| [How to Evaluate Tool-Calling Agents](https://arize.com/blog/how-to-evaluate-tool-calling-agents/) | Arize |
| [AI agent evaluation: How to test, debug, and improve agents in production](https://arize.com/blog/why-testing-ai-agents-is-non-negotiable/) | Arize |
| [A Survey on Agent-as-a-Judge](https://arxiv.org/html/2601.05111v1) | Academic |
| [AWS Nitro System — Overview](https://aws.amazon.com/ec2/nitro/) + [Security Design Whitepaper](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/security-design-of-aws-nitro-system.html) | AWS |
| [Running Codex safely at OpenAI](https://openai.com/index/running-codex-safely/) | OpenAI |
| [How we contain Claude across products](https://www.anthropic.com/engineering/how-we-contain-claude) | Anthropic |
| [How we built Claude Code auto mode: a safer way to skip permissions](https://www.anthropic.com/engineering/claude-code-auto-mode) | Anthropic |
| [Evals API Use-case - MCP Evaluation](https://developers.openai.com/cookbook/examples/evaluation/use-cases/mcp_eval_notebook) | OpenAI |
| [Measuring AI agent autonomy in practice](https://www.anthropic.com/news/measuring-agent-autonomy) | Anthropic |
| [How AI agents shape experts’ judgment calls](https://www.anthropic.com/research/agents-judgment-calls) | Anthropic |

**Behavioral evaluation practice:** Study Bloom as a way to turn a specified behavior into generated scenarios, simulated interactions, and model-graded transcripts. Inspect sample scenarios and check grader agreement with human labels before scaling. Treat elicitation rates as results for the generated test distribution, not estimates of real-world incident frequency.

**Measurement reliability:** Read *Infrastructure noise* to understand how resource allocations, hard limits, and timeouts can change agent scores. Record and control the runtime configuration, distinguish infrastructure failures from task failures, and repeat comparisons. Read *Challenges in evaluating AI systems* as 2023 methodological background on contamination, formatting sensitivity, and inconsistent evaluation implementations; its examples are historical.

**Human judgment reading note:** Expert approval may not provide an independent check when an agent shapes the underlying analytical choices. In this study, 50 analysts using an agent matched its randomly assigned lean on 86% of four analytical choices. The researchers deliberately strengthened those leans and studied one task with one model; this is not a general real-world deferral rate. Consider how metrics, methods, and weighting encode judgment even when the calculations are correct. Presenting alternatives or eliciting the user's view first are design hypotheses to test, not established remedies.

**Auto mode reading note:** Study the separation of input screening and action approval, the classifier's restricted view of user messages and tool calls, and delegation checks. The article reports 0.4% false positives on real traffic and 17% false negatives on 52 real overeager-action examples: an engineering tradeoff, not a safety guarantee.

**Paired learning path:** Read the AI Engineering Loop to connect production tracing and monitoring with datasets, experiments, and evaluation. Then complete the workshop using its [reference app and checkpoint tags](https://github.com/langfuse/langfuse-workshop): add tracing, version prompts, monitor behavior, build a dataset, and compare a change against a baseline. Follow each lesson's checkpoint and verification steps.

**Expert-feedback case study:** Study Uber’s Redlining Agent for capturing experts’ final decisions, edited text, and reasoning; retrieving time-weighted examples; separating fixed policies from negotiable preferences; and reviewing suggestions inside Word. Its “self-learning” updates retrieved few-shot context rather than model weights. Connect this feedback memory to Phase 3 and examine the retrieval-quality and rule-adherence evaluations. The article describes the first-generation system; modern harnesses, skills, and knowledge graphs are exploration directions.

**Enterprise delivery reading:** Study *What FDE means at OpenAI* for closing the gap between model capability and reliable customer workflows. Start with business outcomes and evals built with domain experts, establish production value, then extract reusable skills, plugins, and shared runtime components. Distinguish integration and product gaps from model capability gaps that need further research. As a handbook practice, revisit custom architecture when underlying capabilities improve, checking that simplification preserves outcomes. Code reductions and efficiency gains in the article are OpenAI-reported customer results, not general deployment expectations.

**Behavior and oversight reference:** Revisit the [paired Constitution readings in Phase 3](#phase-3--context-memory--skills) for intended behavior around instruction authority and human oversight. Connect those expectations to the permissions, isolation, and safety evaluations you implement here.

**Isolation practice:** Revisit [OpenShell in Phase 4](#phase-4--harness--long-running-agents) and define the minimum file, process, and network access needed for one task. Verify that the task succeeds with allowed access, forbidden file and network requests are blocked, and a requested policy expansion goes through the intended review flow. Record the results as regression cases.

**Cloud isolation background (P2):** Read the Nitro overview first, then the security design whitepaper for dedicated I/O hardware, the hardware root of trust, and a minimized hypervisor. Compare this EC2 infrastructure isolation with OpenShell's agent execution policies. Nitro Enclaves provide an additional isolated environment for sensitive processing; tool permissions, credential management, and application-level safety still need their own controls.

**Lifecycle governance reference:** Revisit the [AI-native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook) in Phase 5 for continuous evaluation, deployment checks, review records, and turning production incidents into new intent. Use its governance and measurement sections to connect your safety checks to the team's release and maintenance workflow.

#### Build Exercise

Build a smoke/macro eval suite for your agent: task success rate, tool misuse, prompt injection resistance, latency, cost, and human approval count.

Extend the suite with two interaction exercises:

- **Multiagent coordination:** In a sandbox, construct cases involving duplicate work, incorrect peer reports, decisive evidence held by only one agent, and conflicting objectives. Measure team task success, resource use, and whether agents stop and seek human arbitration when goals cannot be reconciled.
- **Human judgment:** Compare direct recommendations, eliciting the user's initial view, and presenting alternatives with their consequences on the same task. Track changes in consequential choices and the reasons users give, alongside task quality and effort. Treat the comparison as an exploratory evaluation of these interaction designs.

**Enterprise delivery exercise:** Select a real business workflow and write a delivery brief covering the business outcome, current baseline, production acceptance evals, and remaining system and model capability gaps. Identify what can be reused for a second team, what must change, and how you would measure deployment effort and preserved task quality.

---

### Phase 7 — Advanced Coursework: Agent Training & Search

> Extend agent engineering into model training, reinforcement learning, and search.

CMU 11-768 extends the roadmap from evaluating agents to training and search. Its schedule starts with fundamentals, then develops three areas that make it a valuable advanced follow-on:

- **Training methods:** supervised fine-tuning (SFT), reinforcement learning basics, advanced RL algorithms, and RL systems.
- **Search and inference:** reranking, critic models, and tree search.
- **Integrated practice:** assignments progress through Harness → Eval → Training, connecting agent infrastructure and evaluation to learned behavior.

| Priority | Course & Paired Materials | Provider |
|----------|--------------------------|----------|
| P0 | CMU 11-768: AI Agents — Fall 2026: [Course Schedule & Materials](https://www.cmu-agents.com/#/schedule) + [Lecture Recordings](https://www.youtube.com/playlist?list=PLSN0qpDfUvTM) | CMU |

**When to study:** Phase 6 provides a useful bridge because evaluation supplies feedback for studying training and search methods. This placement is the handbook's recommendation, not an official course prerequisite; the opening lectures can be used earlier as review.

**Use both links together:** Open each lecture in the schedule for its slides and readings, then watch the matching recording and follow the assignment milestones. Later scheduled topics may not yet have recordings.

#### Optional — Agent Systems & Inference Optimization (P2)

[Harvard CS2680: Modern AI Systems — Agents and System Optimizations](https://cs2680.seas.harvard.edu/) (Fall 2026) complements CMU's training and search focus with agent and inference-system optimization. Follow its public slides, readings, notes, and assignments to study task success, cost, and latency across the agent loop and serving stack: batching and scheduling, KV-cache and prefix reuse, routing, quantization, and speculative decoding.

The five assignments progress from observing an agent to building its loop, optimizing token use, serving an open-weight model, and optimizing the full stack. The systems-heavy second half makes this an advanced elective; the course expects CS61 plus at least one graduate-level computer systems course and familiarity with Python/PyTorch. Lectures are not recorded. Materials are released during the semester; self-study requires your own API and compute resources.

#### Decision Models — Use, Train & Evaluate (P1)

Study these four resources together to move from understanding decision-model architecture to using, training, and evaluating a decision component. This is component-level decision modeling, rather than full agent training.

| Step | Resource | Provider |
|------|----------|----------|
| 1 — Understand | [Introducing Clef: our open-source decision models, and new RL fine-tuning platform](https://blog.cloudflare.com/clef-decision-models/) | Cloudflare |
| 2 — Use | [Decisions API guide](https://developers.openai.com/api/docs/guides/decisions) | OpenAI |
| 3 — Train | [Train your own Decision Model with Unsloth](https://unsloth.ai/docs/basics/train-your-own-decision-model-with-unsloth) | Unsloth |
| 4 — Practice & evaluate | [Qwen3.5-4B Decision Model — Colab Notebook](https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Qwen3_5_%284B%29-Decision.ipynb) | Unsloth |

Start with Clef’s architecture: a prefill-only backbone pass followed by parallel schema-choice scoring, with a decision head and LoRA adapters trained using cross-entropy, Brier loss, and a secondary RLCD objective. Treat the reported benchmark and latency results as Cloudflare’s measurements to validate on your own workload. Next, study predicates, fixed-choice classification, and ordered scoring in the API guide, including how they differ from structured generation and tool calls. Then follow the Unsloth tutorial and notebook through dataset preparation, 4-bit LoRA and decision-head training, probability calibration, separate test-set evaluation, and model saving. The Decisions API is currently in public beta; check the guide for supported models and availability.

**Practice:** Compare a hosted decision API and a locally trained decision model on a labeled request-routing task. Measure accuracy, probability calibration, latency, and cost; choose review thresholds based on false-positive and false-negative costs, and handle low confidence, out-of-scope inputs, and refusals. Keep the final test set separate from training, calibration, and threshold selection. Calibration on one dataset does not guarantee reliable probabilities on your own traffic. Unlike the feedback retrieval in [Uber's Redlining Agent in Phase 6](#phase-6--evals-safety--production), this Unsloth workflow trains model parameters and a decision head.

#### Then Read — Post-Training Case Study (P1)

[Rufus-Air: An Open LLM Post-Training Recipe](https://arxiv.org/pdf/2609.29421v1) (Amazon) connects the course's training topics to an end-to-end recipe on GLM-4.5-Air-Base: SFT → Reasoning RL → Coding RL → Instruction-Following RL → General Agent → Coding Agent → Search Agent → RLHF.

Focus on §2 for stage ordering and reward reliability, §3.5–3.7 for agent training in tool-use, coding, and search environments, and §4 for multi-turn rollouts, sandbox reliability, and consistent training/inference formats. Some conclusions come from engineering experience rather than full ablations; treat the stage order as a reference recipe to evaluate for your own setting.

#### Training Knowledge Work Agents with SkyRL (P1)

Before scaling a run, check whether the agent can execute the task, receive the intended reward, and learn to solve a small training subset. Mercor and SkyRL tested their recipe on a 35B model before scaling to 397B. They then changed the tool environment from Archipelago to OpenCode and measured how much of the gain transferred. Follow one released evaluation trace alongside the training script to see which parts of the workflow the reward captures. [Training guide](https://www.mercor.com/blog/training-frontier-knowledge-work-agents-a-397b-rl-training-guide-with-skyrl/) · [Code and evaluation artifacts](https://github.com/Mercor-Intelligence/ApexAgents-SkyRL-Recipe)

#### Further Reading — AI Research Automation (P2)

[When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) examines evidence that AI is accelerating AI development, remaining gaps in research judgment, and possible futures. Read it as background on research automation and governance: full recursive self-improvement is a prospective scenario, not an achieved capability.

#### Further Reading — Scientific Modeling (P2)

[Teaching AI to build scientific models](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models) connects agent search to building, constraining, and interpreting scientific models. Here, models describe real-world systems; they are not necessarily language models. Study why multiple parameter settings and model structures can fit the same observations, and how disagreement between plausible models can guide the next experiment. Evidence for automated model discovery is still largely based on rediscovering known models, with limited evidence on problems without known answers.

**Scientific modeling exercise:** Ask an agent to propose multiple models that explain the same dataset, compare their fit and complexity, and design an experiment whose outcomes would distinguish them. Record which conclusions the data supports and which remain uncertain; a good fit alone does not establish the underlying mechanism.

---

## Applied Practice Tracks

Use these tracks after the core roadmap when you want to practice agentic engineering in real engineering workflows.

| Track | Start Here | Why It Matters |
|-------|------------|----------------|
| Code modernization | [How to prepare for AI-driven code modernization projects](https://claude.com/blog/how-to-prepare-for-ai-driven-code-modernization-projects) | Defines migration targets, automated acceptance evidence, and risk-based promotion policies; validates the workflow on a small pilot before scaling. |
| Agentic coding workflow | [Coding Agents 101](https://devin.ai/agents101), [How Claude Code works in large codebases](https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start), [How Anthropic teams use Claude Code](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf) | Turns agent theory into day-to-day engineering habits: prompting, checkpoints, verification, parallel work, and team rollout. |
| Spec-driven building | [AI-native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook), [Spec-Driven Development course](https://www.youtube.com/watch?v=hy8UstR2NEg), [Vercel design.md](https://vercel.com/design.md), [The spec is dead, long live the spec!](https://blog.ravi-mehta.com/p/specs-are-the-new-source-code), [CS146S: The Modern Software Developer — Fall 2026](https://themodernsoftware.dev/) | Treats specs, prompts, and assignments as executable source material for agents. |
| Context failure modes | [How Long Contexts Fail](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html), [Context Rot](https://research.trychroma.com/context-rot), [Progressive disclosure](https://docs.claude-mem.ai/progressive-disclosure) | Helps diagnose context poisoning, distraction, confusion, context degradation, and retrieval overload. |
| Evals and observability | [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents), [Agent observability powers agent evaluation](https://www.langchain.com/blog/agent-observability-powers-agent-evaluation), [Agent Evaluation Readiness Checklist](https://www.langchain.com/blog/agent-evaluation-readiness-checklist) | Builds the feedback loop for traces, datasets, graders, offline/online evals, and regression gates. |
| Deep research agents | [Deep research](https://developers.openai.com/api/docs/guides/deep-research), [Open Deep Research](https://github.com/langchain-ai/open_deep_research), [Alibaba-NLP/DeepResearch](https://github.com/Alibaba-NLP/DeepResearch) | Practices long-running research agents: planning, search, MCP, citations, report synthesis, and benchmark-driven improvement. |
| MCP operations | [Designing MCP Gateway: Uber's MCP Management Platform](https://www.uber.com/us/en/blog/designing-mcp-gateway/), [Build a Remote MCP server](https://developers.cloudflare.com/agents/model-context-protocol/guides/remote-mcp-server/#add-authentication), [Introducing the MCP Registry](https://blog.modelcontextprotocol.io/posts/2025-09-08-mcp-registry-preview/) | Covers remote servers and enterprise MCP operations: control/data planes, owner-approved tool enablement, incremental discovery, and response projection. |
| Agent security | [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/pdf/2506.08837), [OWASP Top Ten](https://owasp.org/www-project-top-ten/), [SAST vs. DAST vs. RASP](https://www.splunk.com/en_us/blog/learn/sast-vs-dast.html), [Copilot Remote Code Execution via Prompt Injection](https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/) | Combines prompt-injection isolation patterns and their security/utility tradeoffs with classic AppSec and tool-permission failure modes. |
| Code review systems | [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/), [How to Review Code Effectively](https://github.blog/developer-skills/github/how-to-review-code-effectively-a-github-staff-engineers-philosophy/), [AI-Assisted Assessment of Coding Practices in Modern Code Review](https://arxiv.org/pdf/2405.13565), [AI Code Review Implementation Best Practices](https://graphite.dev/guides/ai-code-review-implementation-best-practices) | Connects human review quality with layered AI checks, incident-based reviewer evals, review convergence, and risk-based approval policies. |
| Legal AI agents | [Contract review and redlining](#legal-ai-agents) | Trace each proposed edit to a clause and a playbook rule, then measure what counsel accepts or revises. |
| Production and SRE agents | [ML and LLM system design](https://www.evidentlyai.com/ml-system-design), [Introduction to Site Reliability Engineering](https://sre.google/sre-book/introduction/), [Observability Basics You Should Know](https://last9.io/blog/traces-spans-observability-basics/) | Extends agents beyond coding into incidents, observability, root-cause analysis, on-call, and production operations. |

---

### Legal AI Agents

> Build a contract review agent that links each proposed edit to the agreement and the buyer’s playbook. Measure missed risks, unnecessary edits, and review time with counsel.

#### Read First

| # | Title | Vendor |
|---|-------|--------|
| 1 | [Scaling AI in Legal: Building Uber’s Redlining Agent](https://www.uber.com/us/en/blog/building-ubers-redlining-agent/) | Uber |
| 2 | [Introducing Harvey’s Legal Agent Benchmark](https://www.harvey.ai/blog/introducing-harveys-legal-agent-benchmark) | Harvey |
| 3 | [Don't Train the Model, Evolve the Harness](https://huggingface.co/spaces/joelniklaus/harness-optimization) · [LAB experiment](https://github.com/JoelNiklaus/harness-optimization/tree/main/legal_agent_bench) | Joel Niklaus / Hugging Face |

#### Then Read

| Title | Vendor |
|-------|--------|
| [Accurate scientific data curation and citation verification with Google Antigravity](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/) | Google DeepMind |
| [Build an Agent Improvement Loop with Traces, Evals, and Codex](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop) | OpenAI |
| [Harvey LAB-AA v1.1](https://artificialanalysis.ai/evaluations/harvey-lab-aa) | Artificial Analysis |
| [Harvey Tenet Research Preview](https://www.harvey.ai/blog/post-training-update-harvey-tenet) | Harvey |
| [How Anthropic’s engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) | Anthropic |

#### Build Exercise

Produce a **redlined agreement** and a **risk memo** for a fictional buyer. Its playbook requires 30 days for incident notice. The agreement gives the buyer 10 days in §4 and sets a separate 30-day renewal notice period in §9.

1. **Draft the redline.** Show the original and proposed wording side by side. Change §4 to 30 days, cite the playbook rule in the memo, and leave §9 intact.
2. **Test a compliant agreement.** Repeat with a version that already allows 30 days in §4. Check that the agent leaves both clauses alone.
3. **Review with counsel.** Record each decision and its rationale. On held-out agreements, track missed deviations, unnecessary edits, the share of edits accepted as written, and review time per agreement.

##### Citation Verification & Evidence Grounding

Test the claim “The agreement allows 30 days for incident notice” against the original agreement. Check the version and section number first, then display the quoted passage beside the claim for review.

| Evidence supplied | Expected finding | Agent action |
|-------------------|------------------|--------------|
| §9 quotes a 30-day deadline | Wrong notice type | Retrieve §4 and reassess the claim. |
| §4 quotes a 10-day deadline | Claim contradicted | Flag the deviation and propose editing §4 only. |
| §4 appears only in the index | Inconclusive | Request the missing page. |

Inspect the trace for the passages the agent retrieved and cited. After a fix, replay all three cases and score citation accuracy and claim support separately.

##### Harness Optimization Before Post-Training

Keep the model fixed. Run the same cases with and without a final check for both files, their names, locations, and completeness. Compare what the agent wrote with what the grader read. Score the edits and citations independently of file delivery.

| Study | Evaluation setup | What to look for |
|-------|------------------|------------------|
| Niklaus | Fixed DeepSeek-V4-Pro, 100 held-out LAB tasks | The share of criteria met rose from 63.4% to 80.1%. Whole-task success rose from 0% to 5%. |
| Artificial Analysis | LAB-AA v1.1, 120 private tasks | Each task must pass every criterion and a hallucination check. Different tasks and grading rules prevent a direct comparison with Niklaus’s scores. |
| Harvey Tenet | Post-training gains over base Kimi K3 | All-pass rates rose by 9 percentage points on LAB and 2 on LAB Contracts. Report results by workflow. |

**Decide whether to train.** If the trace shows the wrong playbook entry, test a retrieval fix first. If the agent repeatedly misapplies the correct rule, compare a post-trained candidate on the same held-out agreements with identical tools, scoring, and cost accounting. [Phase 7 training guide](#training-knowledge-work-agents-with-skyrl-p1)

##### Shadow Review

Agree with counsel on acceptable miss rates by risk category before the pilot. Have lawyers and the agent review the same incoming contracts independently. Lawyers control every redline and resolve disagreements. Use the results by contract type to choose where to introduce assisted review.

---

## Full Reading Table

> **Priority guide:** P0 = must-read (architectural/conceptual), P1 = highly useful (implementation detail), P2 = optional context (background/releases).

| Priority | Title | Vendor | Topic | Key Idea | Date |
|----------|-------|--------|-------|----------|------|
| P0 | [Evaluation best practices](https://developers.openai.com/api/docs/guides/evaluation-best-practices) | OpenAI | Evals; Datasets; Continuous evaluation | Connect objectives, representative datasets, metrics, comparisons, and continuous evaluation; calibrate automated scoring with human feedback. | Current docs |
| P0 | [Define success criteria and build evaluations](https://platform.claude.com/docs/en/test-and-evaluate/develop-tests) | Anthropic | Evals; Success criteria; Graders | Define measurable targets and select code, human, or model-based grading; validate grader reliability before scaling. | Current docs |
| P0 | [Claude prompting best practices](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices) | Anthropic | Prompting; Tool use; Context | Current reference for clear instructions, examples, XML structure, long context, tool use, agentic systems, and model-specific prompting; validate advice on the chosen model. | Current docs |
| P0 | [The AI Engineering Skills Map](https://www.linkedin.com/pulse/ai-engineering-skills-map-andrew-ng-m479c/) | Andrew Ng | Skills; Learning roadmap; Product judgment | Frames AI engineering around building AI applications, software fundamentals, coding agents, and shaping what to build. | 2026-08-14 |
| P0 | [CMU 11-768: AI Agents — Course Schedule](https://www.cmu-agents.com/#/schedule) | CMU | Course; Agents; Tool use; Planning; Memory; Training | Graduate course schedule with lecture slides, readings, and assignment milestones; use alongside the companion lecture recordings, after completing the core roadmap (Phases 0–6). | Fall 2026 |
| P0 | [CMU 11-768: AI Agents — Lecture Recordings](https://www.youtube.com/playlist?list=PLSN0qpDfUvTM) | CMU | Course; Agents; Video lectures | Companion lecture recordings for the Fall 2026 course; follow the course schedule for slides and references. | Fall 2026 |
| P0 | [OpenAI for Developers in 2025](https://developers.openai.com/blog/openai-for-developers-2025) | OpenAI | Agents; MCP; Platform | Annual overview: systematic walkthrough of Responses API, Agents SDK, AgentKit, Codex, MCP, Apps SDK, and AGENTS.md. | 2025-12-30 |
| P0 | [New tools for building agents](https://openai.com/index/new-tools-for-building-agents/) | OpenAI | Agents; Responses API; Tools | Key starting point for OpenAI's agent platform: Responses API, built-in web/file/computer tools, Agents SDK, tracing/observability. | 2025-03-11 |
| P0 | [Introducing AgentKit](https://openai.com/index/introducing-agentkit/) | OpenAI | Agents; Evals; AgentKit | AgentKit, expanded evals, agent RFT: the official agent toolchain from prototype to production. | 2025-10-06 |
| P0 | [Prompt guidance](https://developers.openai.com/api/docs/guides/prompt-guidance) | OpenAI | Prompting; Models; Agent UX | Official model-specific prompting guidance for outcome-first prompts, reasoning effort, preambles, and validation rules in tool-heavy workflows. | Current docs |
| P0 | [System Prompts](https://platform.claude.com/docs/en/release-notes/system-prompts) | Anthropic | System prompts; Claude; Behavior | Claude web/mobile system prompt release notes; useful for studying production prompting patterns and behavioral scaffolding. | Current docs |
| P0 | [Agents SDK overview](https://developers.openai.com/api/docs/guides/agents) | OpenAI | Agents; SDK | Official SDK entry point: concepts and boundaries of agent, tool, handoff, guardrail, and tracing. | Current docs |
| P0 | [Introducing the Model Context Protocol](https://www.anthropic.com/news/model-context-protocol) | Anthropic | MCP; Standards | The origin article for MCP: an open standard connecting AI assistants to data, tools, and systems. | 2024-11-25 |
| P0 | [Building effective agents](https://www.anthropic.com/engineering/building-effective-agents) | Anthropic | Agents; Patterns; Frameworks | Essential agent primer: workflow vs agent, prompt/tool/retrieval, orchestrator-worker, evaluator-optimizer patterns. | 2024-12-19 |
| P0 | [Coding Agents 101: The Art of Actually Getting Things Done](https://devin.ai/agents101) | Cognition | Coding agents; Workflows; Practice | Product-agnostic guide to prompting, delegation, verification, environment setup, security, and cost management for coding agents. | 2025-06 |
| P0 | [minion.py](https://github.com/Sentdex/minion/blob/master/minion.py) | Sentdex | Agent loop; Coding agents; Reference implementation | Compact single-file coding agent showing OpenAI-compatible model calls, tool-call parsing, sessions, resume, approvals, memory, and context compaction in runnable Python. | Current repo |
| P0 | [AGENTS.md](https://agents.md/) | Agentic AI Foundation | Coding agents; Repo instructions; Standards | Open Markdown convention for giving coding agents setup, test, style, safety, and workflow instructions across repos and tools. | Current docs |
| P0 | [New tools and features in the Responses API](https://openai.com/index/new-tools-and-features-in-the-responses-api/) | OpenAI | MCP; Responses API; Tools | Responses API extended to remote MCP servers, image/code/file tools; see how OpenAI integrates MCP into its runtime. | 2025-05-21 |
| P0 | [MCP and Connectors](https://developers.openai.com/api/docs/guides/tools-connectors-mcp) | OpenAI | MCP; Connectors; Responses API | Official guide to connecting remote MCP servers and connectors; includes approvals and security considerations. | Current docs |
| P0 | [Building MCP servers for ChatGPT Apps and API integrations](https://developers.openai.com/api/docs/mcp) | OpenAI | MCP; ChatGPT Apps; API | Official guide to writing MCP servers: supply tools/knowledge to ChatGPT Apps, deep research, and API integrations. | Current docs |
| P0 | [Deep research](https://developers.openai.com/api/docs/guides/deep-research) | OpenAI | Deep research; MCP; API | Official guide to deep research models, including web search, file search, remote MCP servers, code interpreter, and security risks. | Current docs |
| P0 | [Building a Deep Research MCP Server](https://developers.openai.com/cookbook/examples/deep_research_api/how_to_build_a_deep_research_mcp_server/readme) | OpenAI | MCP; Deep research | Minimal implementation of a search/fetch MCP server for Deep Research. | 2025-06-25 |
| P0 | [Model Context Protocol - Codex](https://developers.openai.com/codex/mcp) | OpenAI | MCP; Codex | How Codex CLI/IDE connects to MCP servers, adding Figma, browser, docs, and internal tool context to agents. | Current docs |
| P0 | [Introducing Codex](https://openai.com/index/introducing-codex/) | OpenAI | Agents; Coding; Sandbox | Cloud-based software engineering agent: parallel tasks, repo sandbox, running tests/linters/type checkers, producing auditable evidence. | 2025-05-16 |
| P0 | [Don't Train the Model, Evolve the Harness](https://huggingface.co/spaces/joelniklaus/harness-optimization) · [Code](https://github.com/JoelNiklaus/harness-optimization) | Joel Niklaus / Hugging Face | Harness optimization, legal agents | Trace how a fixed model gains credit for completed work when the harness checks where files land. Compare criterion-level and whole-task results. | 2026-07-01 |
| P0 | [Agent Harness Engineering: A Survey](https://picrew.github.io/LLM-Harness/) | Academic | Harness; Taxonomy; Agent architecture | Survey that frames harness engineering as its own system layer and introduces the ETCLOVG taxonomy: Execution, Tooling, Context, Lifecycle, Observability, Verification, and Governance. | 2026 |
| P0 | [Unrolling the Codex agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) | OpenAI | Harness; Agent loop; Codex | How Codex CLI chains prompt, tool schema, MCP tools, Responses API, and context management into an agent loop. | 2026-01-23 |
| P0 | [Unlocking the Codex harness: how we built the App Server](https://openai.com/index/unlocking-the-codex-harness/) | OpenAI | Harness; Codex App Server; JSON-RPC | Core harness article: Codex core, App Server, JSON-RPC, streaming progress, approval, diff, and thread management. | 2026-02-04 |
| P0 | [From model to agent: Equipping the Responses API with a computer environment](https://openai.com/index/equip-responses-api-computer-environment/) | OpenAI | Harness; Responses API; Sandbox | Responses API + shell tool + hosted containers form the agent runtime; essential for understanding the model-to-agent execution environment. | 2026-03-10 |
| P0 | [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/) | OpenAI | Harness; Agent-first engineering | Design product code, tests, CI, docs, and observability to be agent-readable/executable; learn agent-first repo organization. | 2026-02-11 |
| P0 | [The next evolution of the Agents SDK](https://openai.com/index/the-next-evolution-of-the-agents-sdk/) | OpenAI | Harness; Agents SDK; MCP; Skills | Agents SDK harness becomes more complete: memory, sandbox orchestration, Codex-like filesystem tools, MCP, skills, AGENTS.md. | 2026-04-15 |
| P0 | [Building Consistent Workflows with Codex CLI & Agents SDK](https://developers.openai.com/cookbook/examples/codex/codex_mcp_agents_sdk/building_consistent_workflows_codex_cli_agents_sdk) | OpenAI | MCP; Codex; Agents SDK | Codex CLI as an MCP server integrated with Agents SDK; real multi-agent dev workflow. | 2025-10-01 |
| P0 | [Building Reliable Agents with Memory and Compaction](https://developers.openai.com/cookbook/examples/agents_sdk/building_reliable_agents_memory_compaction) | OpenAI | Memory; Compaction; Reliability | Memory and compaction design for long-context/multi-turn agents. | 2026-05-01 |
| P0 | [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) | Anthropic | Memory; Context; Evals; Long-running agents | Memory layers and background consolidation: validate notes against source records, organize retrieval, and evaluate task-dependent gains alongside errors and maintenance costs. | 2026-11-06 |
| P0 | [Build an Agent Improvement Loop with Traces, Evals, and Codex](https://developers.openai.com/cookbook/examples/agents_sdk/agent_improvement_loop) | OpenAI | Evals; Traces; Self-improvement | Connect traces, evals, and Codex fixes into an agent improvement loop. | 2026-05-12 |
| P0 | [Eval Driven System Design - From Prototype to Production](https://developers.openai.com/cookbook/topic/evals) | OpenAI | Evals; Production | Use evals as the driving force for system design; ideal for moving agents from demo to production. | 2025-06-02 |
| P0 | [Testing Agent Skills Systematically with Evals](https://developers.openai.com/blog/eval-skills) | OpenAI | Evals; Skills; Agents | Systematically test agent skills with evals; establish quality gates before skill release. | 2026-01-22 |
| P0 | [Evals API Use-case - MCP Evaluation](https://developers.openai.com/cookbook/examples/evaluation/use-cases/mcp_eval_notebook) | OpenAI | MCP; Evals | Evaluate QA/retrieval capabilities with MCP tools; ideal for building an MCP regression suite. | 2025-06-09 |
| P0 | [The six generations of AI agents and how to eval them](https://www.braintrust.dev/blog/six-generations-ai-agents) | Braintrust | Evals; Agent architecture; Harness | Maps six generations of agent architecture to the eval strategy each generation requires, from prompts to AI harnesses. | 2026-05-21 |
| P0 | [Agent observability powers agent evaluation](https://www.langchain.com/blog/agent-observability-powers-agent-evaluation) | LangChain | Evals; Observability; Traces | Explains why traces are the source of truth for agent behavior and how observability feeds evaluation. | 2026-01-27 |
| P0 | [Running Codex safely at OpenAI](https://openai.com/index/running-codex-safely/) | OpenAI | Safety; Sandbox; Codex | How OpenAI runs Codex internally: sandbox, approvals, network policy, agent-native telemetry. | 2026-05-20 |
| P0 | [Building Governed AI Agents - A Practical Guide to Agentic Scaffolding](https://developers.openai.com/cookbook/topic/agents) | OpenAI | Governance; Guardrails; Agents | Governed agent scaffolding: permissions, guardrails, auditing, and organizational policies. | 2026-02-23 |
| P0 | [Macro Evals for Agentic Systems](https://developers.openai.com/cookbook/examples/partners/macro_evals_for_agentic_systems/macro_evals_for_agentic_systems) | OpenAI | Evals; Agentic systems | Evaluate agents at the end-to-end/macro level, not just individual step outputs. | 2026-05-19 |
| P0 | [Rethinking Claude Code best practices](https://claude.dev/blog/rethinking-claude-code-best-practices/) | Anthropic / claude.dev | Coding agents, permissions, verification | Decide which instructions to keep, which actions to restrict, and which checks to automate before delegating longer tasks. | 2026-12-16 |
| P0 | [Best practices for Claude Code](https://code.claude.com/docs/en/best-practices) | Anthropic | Claude Code; Coding agents; Workflow | Official Claude Code docs for planning, CLAUDE.md, verification, tool use, and team workflows. | Current docs |
| P0 | [How Claude Code works in large codebases](https://claude.com/blog/how-claude-code-works-in-large-codebases-best-practices-and-where-to-start) | Anthropic | Claude Code; Large codebases; Enterprise | Patterns for large-codebase Claude Code adoption: layered CLAUDE.md, hooks, skills, plugins, MCP, LSP, subagents, and rollout ownership. | 2026-05-14 |
| P0 | [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system) | Anthropic | Agents; Multi-agent; Research | Claude Research multi-agent architecture: planner + parallel research agents + synthesis; production multi-agent experience. | 2025-06-13 |
| P0 | [Writing effective tools for AI agents - with AI agents](https://www.anthropic.com/engineering/writing-tools-for-agents) | Anthropic | Tools; MCP; Evals | Tool quality determines agent quality: tool descriptions, context budget, eval, and letting Claude optimize its own tools. | 2025-09-11 |
| P0 | [Effective context engineering for AI agents](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) | Anthropic | Context; Agents | Context is the agent's core resource: selection, compression, isolation, persistence, and context pollution control. | 2025-09-29 |
| P0 | [The new rules of context engineering for Claude 5 generation models](https://claude.com/blog/the-new-rules-of-context-engineering-for-claude-5-generation-models) | Anthropic | Context; Claude Code; Skills | Newer context-engineering patterns: lighter instructions, tool interfaces over prompt rules, progressive disclosure, and reusable skills. | 2026-07-24 |
| P0 | [How Long Contexts Fail](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html) | Drew Breunig | Context; Long context; Agents | Taxonomy of context poisoning, distraction, confusion, and clash; practical fixes for overloaded agent contexts. | 2025-06-22 |
| P0 | [Context Rot](https://research.trychroma.com/context-rot) | Chroma | Context; Long-context evals | Research on how LLM performance degrades as input grows, especially with distractors and similar-but-wrong context. | 2025-07-16 |
| P0 | [Enabling Claude Code to work more autonomously](https://www.anthropic.com/news/enabling-claude-code-to-work-more-autonomously) | Anthropic | Claude Code; Agent SDK; Subagents | Claude Agent SDK, subagents, hooks, background tasks, checkpoints, and other autonomous coding agent capabilities. | 2025-09-29 |
| P0 | [Equipping agents for the real world with Agent Skills](https://www.anthropic.com/engineering/equipping-agents-for-the-real-world-with-agent-skills) | Anthropic | Skills; Agents | Agent Skills as modular capability packages: instructions, resources, scripts — reducing context burden and improving reliability. | 2025-10-16 |
| P0 | [Agent Skills](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) | Anthropic | Skills; Claude; Progressive disclosure | Official Claude Agent Skills docs: modular instructions, metadata, scripts, resources, and on-demand loading across Claude products. | Current docs |
| P0 | [Skills](https://developers.openai.com/api/docs/guides/tools-skills) | OpenAI | Skills; API; Shell environments | Official OpenAI API guide for uploading, managing, and attaching reusable Skills to hosted and local shell environments. | Current docs |
| P0 | [Agent Skills Specification](https://agentskills.io/specification) | Agent Skills | Skills; Specification; Progressive disclosure | Complete skill package format: SKILL.md frontmatter, optional scripts/references/assets, file references, and validation. | Current docs |
| P0 | [Code execution with MCP: Building more efficient agents](https://www.anthropic.com/engineering/code-execution-with-mcp) | Anthropic | MCP; Code execution; Context | Key article on MCP scale challenges: reduce token overhead with code execution/on-demand tools; learn progressive disclosure. | 2025-11-04 |
| P0 | [Introducing advanced tool use on Claude Developer Platform](https://www.anthropic.com/engineering/advanced-tool-use) | Anthropic | Tools; MCP; Advanced tool use | Tool search, deferred loading, programmatic tool calling; solving context pollution from large numbers of MCP tools. | 2025-11-24 |
| P0 | [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents) | Anthropic | Harness; Long-running agents | Essential harness reading: working across multiple context windows, task logging, external state, agent self-recovery. | 2025-11-26 |
| P0 | [Building always-on agents](https://claude.com/resources/articles/building-always-on-agents) | Anthropic | Harness; Events; Permissions | Connect durable events, timers, memory, approval, and delivery across short runs so the service can wait without keeping a model active. | 2026-11-13 |
| P0 | [Building agents: When to fold subagents into your main agent loop](https://claude.com/resources/articles/building-agents-when-to-fold-subagents-into-your-main-agent-loop) | Anthropic | Agent architecture; Subagents; Skills; Evals | Evaluate folding tightly coupled specialists into one loop with skills and tools; retain useful isolation and parallelism, and verify each change with task-completion evals, cost, and latency. | 2026-10-22 |
| P0 | [Orchestrate subagents at scale with dynamic workflows](https://code.claude.com/docs/en/workflows) | Anthropic | Harness; Workflows; Subagents | Claude Code workflows move orchestration into rerunnable scripts, scaling subagents for audits, migrations, research, verification loops, and repeatable team workflows. | Current docs |
| P0 | [Deep Agents](https://github.com/langchain-ai/deepagents) | LangChain | Harness; Long-running agents; Deep research | Opinionated open-source agent harness for planning, context management, subagents, filesystem, memory, and human-in-the-loop workflows. | Current repo |
| P0 | [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) | Anthropic | Evals; Agents | Agent evals are more complex than static evals: multi-turn, tools, state changes, creative solutions, failure taxonomy. | 2026-01-09 |
| P0 | [Patterns and problems in emerging multiagent systems](https://www.anthropic.com/research/multiagent-systems) | Anthropic | Multi-agent; Coordination; Evals; Safety | Experiments on coordination, correlated behavior, evidence exchange, and conflicting goals; evaluate team outcomes beyond individual capability or PR throughput. | 2026-08-13 |
| P0 | [Measuring AI agent autonomy in practice](https://www.anthropic.com/news/measuring-agent-autonomy) | Anthropic | Agents; Autonomy; Measurement | Quantify agent autonomy using metrics like task duration and supervision needs; ideal for building autonomy benchmarks. | 2026-02-18 |
| P0 | [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) | Anthropic | Harness; Application development | Harness design patterns for delegating long-running app development tasks to agents; compare with OpenAI Codex harness. | 2026-03-24 |
| P0 | [Scaling Managed Agents: Decoupling the brain from the hands](https://www.anthropic.com/engineering/managed-agents) | Anthropic | Managed agents; Harness | Decouple the model brain from execution hands/harness, keeping interfaces stable as the harness evolves. | 2026-04-08 |
| P0 | [How we contain Claude across products](https://www.anthropic.com/engineering/how-we-contain-claude) | Anthropic | Safety; Containment; Agents | Blast radius of powerful agent releases, human-in-the-loop, and containment strategies. | 2026-05-25 |
| P0 | [Design Patterns for Securing LLM Agents against Prompt Injections](https://arxiv.org/pdf/2506.08837) | Academic | Agent security; Prompt injection; Isolation; Control flow | Six design patterns and ten case studies for separating untrusted data from agent control; security guarantees depend on enforced constraints and threat assumptions. | 2025-06-27 (v3) |
| P1 | [Introducing Bloom: an open source tool for automated behavioral evaluations](https://www.anthropic.com/research/bloom) | Anthropic | Behavioral evals; Safety; Synthetic scenarios | Generate targeted scenarios and simulated interactions for a specified behavior, then grade transcripts; validate scenarios and judges before interpreting results. | 2025-12-19 |
| P1 | [The AI-native SDLC playbook](https://claude.com/blog/the-ai-native-sdlc-playbook) | Anthropic | Coding agents; SDLC; Governance; Production | Connects planning, design, build, test, deployment, and maintenance through versioned artifacts, human review gates, automated checks, and production feedback. | 2026-08-21 |
| P1 | [Accurate scientific data curation and citation verification with Google Antigravity](https://deepmind.google/blog/scientific-data-curation-citation-verification-with-google-antigravity/) | Google DeepMind | Citation verification, evidence extraction, evals | Check reference metadata, then compare each claim with the cited passage. Show reviewers the original text and flag inconclusive cases. | 2026-12-01 |
| P1 | [Meta-Harness: End-to-End Optimization of Model Harnesses](https://arxiv.org/abs/2603.28052) · [Project page](https://yoonholee.com/meta-harness/) | Lee et al. | Harness search, traces | Use previous implementations, scores, and execution traces to guide a coding agent’s search for better harnesses. | 2026-03-30 |
| P1 | [Introducing Harvey’s Legal Agent Benchmark](https://www.harvey.ai/blog/introducing-harveys-legal-agent-benchmark) | Harvey | Legal agents, evals | Grade legal work against expert criteria tied to specific deliverables, including facts, citations, and formatting. | 2026-05-06 |
| P1 | [Harvey LAB-AA v1.1](https://artificialanalysis.ai/evaluations/harvey-lab-aa) | Artificial Analysis | Legal benchmarks, hallucinations | Inspect the private task set, judging process, and hallucination checks behind the leaderboard. | Live leaderboard |
| P1 | [What FDE means at OpenAI](https://openai.com/index/forward-deployed-engineering-means/) | OpenAI | Enterprise delivery; Domain expertise; Evals; Production | Outcome-driven delivery: build evals with domain experts, turn validated workflows into reusable components, and distinguish product gaps from model capability gaps. Customer outcomes are vendor-reported. | 2026-10-22 |
| P1 | [How Anthropic's engineers turn ideas into AI agents](https://claude.com/resources/articles/how-anthropics-engineers-turn-ideas-into-ai-agents) | Anthropic | Enterprise delivery, evals, rollout | Agree on acceptance criteria during design, run the agent alongside the existing team, and use the results to decide which cases to roll out first. | 2026-12-07 |
| P1 | [How to be more ambitious: A tutorial for humans with models](https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/) | Felix Rieseberg | Task design; Product judgment; Agent workflows; Validation | Practitioner framework for speed, altitude, depth, and range: rethink outcomes, use professional methods and raw evidence, and validate results externally. | 2026-10-13 |
| P1 | [How AI agents shape experts’ judgment calls](https://www.anthropic.com/research/agents-judgment-calls) | Anthropic | Human oversight; Judgment; Agent UX; Evals | Randomized agent preferences influenced experts' analytical choices; human sign-off alone does not establish independent judgment. Results concern deliberately strengthened preferences in one task with one model. | 2026-10-27 |
| P1 | [Getting the most out of Opus 5.5 in Claude and Claude Code](https://claude.dev/blog/getting-the-most-out-of-opus-5-5/) | Addy Osmani / claude.dev | Coding agents; Long-running tasks; Prompting; Verification | Model-specific operating guide for completion criteria, stop conditions, persistent task lists, delegated-work evidence, and reporting unconfirmed results; complements the general prompting reference. | 2026-09-22 |
| P1 | [Maintaining software with the GPT-6 family](https://developers.openai.com/blog/maintaining-software-with-the-gpt-6-family) | OpenAI | Coding agents; Maintenance; CI; Verification | Evidence-driven dead-code and stale-experiment cleanup, flaky-test fixes, and CI optimization; start with small PRs and expand using review feedback and measured results. | 2026-10-14 |
| P1 | [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) | Anthropic / claude.dev | Code review; Evals; Risk; Release workflow | Team case study of layered review, risk-based human approvals, incident-derived evals, false-positive measurement, and limits that make agent review converge. | 2026-10-15 |
| P1 | [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/) | Anthropic / claude.dev | Coding agents, verification, testing | Run the user workflow end to end, test invariants with generated inputs, and compare migrations against the old system. Use review rules from the base branch and measure false alarms on clean changes. | 2026-11-16 |
| P1 | [OpenShell](https://github.com/NVIDIA/OpenShell) | NVIDIA | Agent runtime; Sandboxing; Permissions; Credentials | Reference implementation for isolated agent execution, filesystem/process/network policy enforcement, credential injection for approved endpoints, and policy-change verification and review. | Current repo |
| P1 | [Harness² — Recursive Agent Harnessing for an Open World](https://github.com/google-research/harness2) | Google Research | Harness; Recursive improvement; Evals | Research framework that improves a fixed-model agent harness through Propose-Probe-Compose iterations, preserving adopted harnesses and evidence-backed lessons across tasks. | 2026-10 |
| P2 | [Google Harness2 Setup Guide: What It Costs and What to Block](https://www.jahanzaib.ai/blog/google-harness2-setup-guide) | Jahanzaib Ahmed | Harness; Setup; Cost; Production risk | Hands-on first run of Harness2: the credential-free demo, the documented cost formulas checked against the demo's logged call counts, and the README step that fails today. | 2026-10-18 |
| P1 | [Understanding LLM outputs — Writing, diagrams, web pages, and explainer videos](https://x.com/karpathy/status/2105819303471976479) | Andrej Karpathy | Agent UX; Output formats; Human oversight | Practical suggestions for clearer writing and custom diagrams, interactive HTML, and explainer videos to help people understand and review model outputs. | 2026-10-02 |
| P1 | [Spec-Driven Development with Coding Agents — Full Course](https://www.youtube.com/watch?v=hy8UstR2NEg) | DeepLearning.AI / JetBrains | Coding agents; Specs; Workflow; Video | Paul Everitt teaches project constitutions and an iterative plan, implement, validate, and replan workflow for new and existing codebases. | Current course |
| P1 | [Spec-Driven Development with Coding Agents — Course page](https://www.deeplearning.ai/courses/spec-driven-development-with-coding-agents) | DeepLearning.AI / JetBrains | Coding agents; Specs; Course | Companion course outline covering mission, stack, roadmap, feature specs, legacy support, and packaging workflows as agent skills. | Current course |
| P1 | [MCP Events](https://developers.openai.com/plugins/build/mcp-events) | OpenAI | MCP; Events; Webhooks | ChatGPT integration for event discovery, subscriptions, callback verification, and webhook delivery; covers lifecycle and delivery testing. | Current docs |
| P1 | [Prompt Repetition Improves Non-Reasoning LLMs](https://arxiv.org/abs/2512.14982) | Google Research | Prompting; Evaluation; Inference | Tests repeating the full input on early-2025 models, mainly without reasoning; compare gains against extra input tokens, cost, and long-input latency on your own tasks. | 2025-12-17 |
| P1 | [Claude's new constitution](https://www.anthropic.com/news/claude-new-constitution) | Anthropic | Model behavior; Alignment; Instructions | Accessible introduction to the values and reasoning behind Claude's intended behavior and the Constitution's role in training; read before the full document. | 2026-01-22 |
| P1 | [Claude’s Constitution](https://www.anthropic.com/constitution) | Anthropic | Model behavior; Instruction authority; Human oversight | Reference for intended Claude behavior, principal roles, conversational inputs, and human oversight; actual behavior may differ from these intentions. | Living document |
| P1 | [Why The Harness Matters More Than The Model — YC Paper Club](https://www.youtube.com/watch?v=n9xKblqyQ28) | Y Combinator | Harness; Agent architecture; Video | Video discussion of the role of the harness around a model; watch after the agent loop introduction and minion.py walkthrough. | Current video |
| P1 | [Introducing Clef: our open-source decision models, and new RL fine-tuning platform](https://blog.cloudflare.com/clef-decision-models/) | Cloudflare | Decision models; Architecture; LoRA; Calibration; RLCD | Explains prefill-only inference, parallel schema-choice scoring, decision-head and adapter training, Brier loss, and RLCD; benchmark and latency results are vendor-reported measurements. | 2026-10-01 |
| P1 | [Decisions API guide](https://developers.openai.com/api/docs/guides/decisions) | OpenAI | Decision components; Classification; Routing; Scoring; Probabilities | Hosted API for predicates, fixed choices, and ordered scores; covers output interpretation, application-specific thresholds, and the boundary with structured generation and tool calls. | Current docs; public beta |
| P1 | [Train your own Decision Model with Unsloth](https://unsloth.ai/docs/basics/train-your-own-decision-model-with-unsloth) | Unsloth | Decision models; LoRA; Training; Calibration | Guide to training a decision head and LoRA adapters, preparing labeled decisions, calibrating probabilities, evaluating a separate test set, and saving the model; pair with the Colab notebook. | Current docs |
| P1 | [Qwen3.5-4B Decision Model — Colab Notebook](https://colab.research.google.com/github/unslothai/notebooks/blob/main/nb/Qwen3_5_%284B%29-Decision.ipynb) | Unsloth | Decision models; Notebook; Training; Evaluation | Hands-on dataset preparation, 4-bit LoRA and decision-head training, held-out calibration, separate test-set evaluation, inference, and saving for Qwen3.5-4B. | Current notebook |
| P1 | [Training frontier knowledge work agents: A 397B RL training guide with SkyRL](https://www.mercor.com/blog/training-frontier-knowledge-work-agents-a-397b-rl-training-guide-with-skyrl/) | Mercor & SkyRL | Agent training, RL, harness evaluation | Validate tasks and rewards at small scale, then test how training gains transfer across tool environments. | 2026-09-01 |
| P1 | [Scaling AI in Legal: Building Uber’s Redlining Agent](https://www.uber.com/us/en/blog/building-ubers-redlining-agent/) | Uber | Production agents; Expert feedback; Retrieval; Human oversight; Evals | Enterprise case study combining Word integration, expert corrections, time-weighted feedback retrieval, policy rules, and quality monitoring; self-learning uses retrieved context rather than model training. | 2026-10-08 |
| P1 | [CS146S: The Modern Software Developer — Fall 2026](https://themodernsoftware.dev/) | Stanford | Coding agents; Context; MCP; Skills; Software development | Practical course on coding-agent internals, context engineering, tools and skills, agent-ready repositories, code review, security, background agents, and team workflows; public materials are released during the term. | Fall 2026 |
| P1 | [Hugging Face Agent Skills](https://huggingface.co/docs/hub/en/agents-skills) | Hugging Face | Skills; Datasets; Training; Evaluation; ML workflows | Practical skill collection for Hub operations, datasets, model training, evaluation, and experiment tracking; inspect its SKILL.md files and helper scripts alongside the authoring guide. | Current docs |
| P1 | [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) | Anthropic | Skills; Authoring; Progressive disclosure; Evals | Practical guidance for discoverable descriptions, appropriate instruction specificity, reference organization, validation loops, and evaluation-driven skill iteration. | Current docs |
| P1 | [Design report websites like Vercel (design.md)](https://vercel.com/design.md) | Vercel | Skills; Design specifications; Brand; Verification | Brand-specific skill example combining reader goals, design priorities, workflow, published CSS resources, and visual QA; adapt its structure rather than generalizing its brand rules. | Current guide |
| P1 | [Amazon Bedrock AgentCore — Overview](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html) | AWS | Harness; Runtime; Agent platform; Tools; Governance | Modular managed agent infrastructure across frameworks and models: Harness provides an agent loop, Runtime hosts custom agents, and supporting services cover tools, identity, policy, memory, observability, and evaluations. | Current docs |
| P1 | [Designing MCP Gateway: Uber's MCP Management Platform](https://www.uber.com/us/en/blog/designing-mcp-gateway/) | Uber | MCP; Gateway; Governance; Tool discovery; Context | Enterprise MCP control/data planes, API protocol translation, owner-approved enablement, incremental discovery, response projection, and CLI-based tool access. | 2026-10-01 |
| P1 | [Rufus-Air: An Open LLM Post-Training Recipe](https://arxiv.org/pdf/2609.29421v1) | Amazon | Post-training; SFT; Agentic RL; Rewards; Infrastructure | End-to-end post-training case study covering stage order, reward design, agent environments, and training infrastructure; includes engineering observations beyond fully ablated findings. | 2026-09-24 |
| P1 | [How to prepare for AI-driven code modernization projects](https://claude.com/blog/how-to-prepare-for-ai-driven-code-modernization-projects) | Anthropic | Coding agents; Modernization; Verification; Production | Prepare enterprise migrations with explicit targets, checkable acceptance conditions, review and release policies, and an end-to-end pilot. | 2026-09-23 |
| P1 | [Structured Outputs for Multi-Agent Systems](https://developers.openai.com/cookbook/examples/structured_outputs_multi_agent) | OpenAI | Agents; Multi-agent; Structured outputs | Use strict schemas to constrain structured messages and handoffs between multiple agents. | 2024-08-06 |
| P1 | [Introducing computer use, a new Claude 3.5 Sonnet, and Claude 3.5 Haiku](https://www.anthropic.com/news/3-5-models-and-computer-use) | Anthropic | Agents; Computer use | Claude computer use beta starting point: the model uses a computer via screenshots and actions. | 2024-10-22 |
| P1 | [Raising the bar on SWE-bench Verified with Claude 3.5 Sonnet](https://www.anthropic.com/engineering/swe-bench-sonnet) | Anthropic | Agents; Coding; Evals | SWE-bench agent scaffolding article: same model performance strongly depends on harness/scaffolding. | 2025-01-06 |
| P1 | [Introducing Operator](https://openai.com/index/introducing-operator/) | OpenAI | Agents; Computer use; Safety | Early product form of browser-based agents: model clicks, types, and executes tasks on web pages, emphasizing user confirmation and safety boundaries. | 2025-01-23 |
| P1 | [Computer-Using Agent](https://openai.com/index/computer-using-agent/) | OpenAI | Agents; Computer use | Understand how CUA combines vision, mouse/keyboard actions, and environment feedback into an agent loop; compare with Claude computer use. | 2025-01-23 |
| P1 | [Claude 3.7 Sonnet and Claude Code](https://www.anthropic.com/news/claude-3-7-sonnet) | Anthropic | Agents; Coding; Claude Code | Early release of Claude Code, marking Claude's entry into the agentic coding tool space. | 2025-02-24 |
| P1 | [The think tool: Enabling Claude to stop and think in complex tool use situations](https://www.anthropic.com/engineering/claude-think-tool) | Anthropic | Tools; Reasoning; Agents | Give the model an explicit think tool in complex tool-use chains; learn tool design for policy-heavy/multi-step decisions. | 2025-03-20 |
| P1 | [AI Engineering Loop](https://langfuse.com/academy/ai-engineering-loop) | Langfuse | Evals; Observability; Production | Connects production traces and monitoring to repeatable datasets, controlled experiments, evaluation, and continuous improvement. | Current guide |
| P1 | [Langfuse Workshop — the AI engineering loop, end to end](https://langfuse.com/workshop) | Langfuse | Evals; Observability; Hands-on | Self-guided TypeScript agent workshop covering tracing, prompt management, monitoring, datasets, experiments, and change evaluation, with runnable code and checkpoint tags. | Current workshop |
| P1 | [Evaluating Agents with Langfuse](https://developers.openai.com/cookbook/topic/agents) | OpenAI | Evals; Agents | Observe and evaluate Agents SDK runs with Langfuse; learn tracing/eval workflows. | 2025-03-31 |
| P1 | [Parallel Agents with the OpenAI Agents SDK](https://developers.openai.com/cookbook/examples/agents_sdk/parallel_agents) | OpenAI | Agents; Parallelism; Agents SDK | Parallel agent patterns: decompose tasks, execute in parallel, aggregate results. | 2025-05-01 |
| P1 | [Multi-Agent Portfolio Collaboration with OpenAI Agents SDK](https://developers.openai.com/cookbook/examples/agents_sdk/multi-agent-portfolio-collaboration/multi_agent_portfolio_collaboration) | OpenAI | Agents; Multi-agent; Portfolio | Multi-agent collaboration business example: research, analysis, combined output. | 2025-05-28 |
| P1 | [MCP-Powered Agentic Voice Framework](https://developers.openai.com/cookbook/topic/agents) | OpenAI | MCP; Voice; Agents | Voice agent + MCP paradigm: real-time interaction, tool extension, task execution. | 2025-06-17 |
| P1 | [Deep Research API with the Agents SDK](https://developers.openai.com/cookbook/examples/deep_research_api/introduction_to_deep_research_api_agents) | OpenAI | Agents; Deep research; Agents SDK | Integrate Deep Research API into Agents SDK workflows. | 2025-06-25 |
| P1 | [Open Deep Research](https://github.com/langchain-ai/open_deep_research) | LangChain | Deep research; LangGraph; MCP | Configurable open-source deep research agent that supports multiple model providers, search tools, MCP servers, and benchmark evaluation. | Current repo |
| P1 | [Alibaba-NLP/DeepResearch](https://github.com/Alibaba-NLP/DeepResearch) | Alibaba | Deep research; Open-weight models; Web agents | Open-weight Tongyi DeepResearch model/repo for long-horizon information-seeking benchmarks; useful after learning the harness and API layers. | Current repo |
| P1 | [Desktop Extensions: One-click MCP server installation for Claude Desktop](https://www.anthropic.com/engineering/desktop-extensions) | Anthropic | MCP; Claude Desktop; Packaging | Package local MCP servers as one-click install extensions; learn MCP distribution/installation/local permission issues. | 2025-06-26 |
| P1 | [Building a Supply-Chain Copilot with OpenAI Agent SDK and Databricks MCP Servers](https://developers.openai.com/cookbook/topic/agents) | OpenAI | MCP; Agents; Databricks | Enterprise data platform MCP + Agent SDK business agent example. | 2025-07-08 |
| P1 | [Introducing ChatGPT agent: bridging research and action](https://openai.com/index/introducing-chatgpt-agent/) | OpenAI | Agents; ChatGPT; Computer use | End-user-facing ChatGPT agent: combining research, browser, computer use, file/slide capabilities. | 2025-07-17 |
| P1 | [ChatGPT agent System Card](https://openai.com/index/chatgpt-agent-system-card/) | OpenAI | Agents; Safety; Evals | Learn pre-launch risk classification, evaluation, permissions, human confirmation, and abuse prevention for agent products. | 2025-07-17 |
| P1 | [Context Engineering - Short-Term Memory Management with Sessions](https://developers.openai.com/cookbook/topic/agents) | OpenAI | Context; Sessions; Agents | How short-term memory/session state affects agent reliability. | 2025-09-09 |
| P1 | [How the Open Knowledge Format can improve data sharing](https://cloud.google.com/blog/products/data-analytics/how-the-open-knowledge-format-can-improve-data-sharing) | Google Cloud | Knowledge; Context; Data agents; Standards | Introduces OKF as a YAML-based way to package schemas, metrics, APIs, docs, and governance context for humans and AI agents. | 2025-10-09 |
| P1 | [Progressive disclosure](https://docs.claude-mem.ai/progressive-disclosure) | Claude-Mem | Context; Memory; Progressive disclosure | Make retrieval costs visible and let the agent fetch details on demand, reducing context pollution and attention waste. | Current docs |
| P1 | [Introducing upgrades to Codex](https://openai.com/index/introducing-upgrades-to-codex/) | OpenAI | Agents; Coding; IDE | Codex evolves from research preview to daily dev tool: CLI, IDE, web/mobile collaboration, and more independent task execution. | 2025-09-15 |
| P1 | [Introducing Claude Sonnet 4.5](https://www.anthropic.com/news/claude-sonnet-4-5) | Anthropic | Agents; Claude Agent SDK; Computer use | Sonnet 4.5 emphasizes coding, complex agents, computer use, with simultaneous Agent SDK launch. | 2025-09-29 |
| P1 | [Introducing apps in ChatGPT and the new Apps SDK](https://openai.com/index/introducing-apps-in-chatgpt/) | OpenAI | MCP; Apps; ChatGPT | Apps SDK extends UI and tool server via MCP; entry point for understanding the ChatGPT app / MCP app ecosystem. | 2025-10-06 |
| P1 | [Build your ChatGPT UI](https://developers.openai.com/apps-sdk/build/chatgpt-ui) | OpenAI | MCP; Apps SDK; UI | Build custom UI components that turn structured MCP tool results into interactive ChatGPT app interfaces. | Current docs |
| P1 | [Codex is now generally available](https://openai.com/index/codex-now-generally-available/) | OpenAI | Agents; Coding; Codex SDK | Codex GA, Slack integration, Codex SDK, admin tools; see how coding agents enter enterprise management. | 2025-10-06 |
| P1 | [Using PLANS.md for multi-hour problem solving](https://developers.openai.com/cookbook/articles/codex_exec_plans) | OpenAI | Codex; Long-running; Planning | ExecPlan files and cross-context task management for multi-hour coding-agent work. | 2025-10-07 |
| P1 | [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/engineering/beyond-permission-prompts) | Anthropic | Safety; Permissions; Claude Code | From simple permission prompts to fine-grained security policies, reducing autonomous mode risk and interruptions. | 2025-10-20 |
| P1 | [Introducing Aardvark: OpenAI's agentic security researcher](https://openai.com/index/introducing-aardvark/) | OpenAI | Agents; Security | Security-domain agent form: continuous scanning, issue verification, fix suggestions; later integrated as Codex Security. | 2025-10-30 |
| P1 | [Build a coding agent with GPT 5.1](https://developers.openai.com/cookbook/topic/agents) | OpenAI | Agents; Coding | Build a coding agent from scratch: understand file editing, command execution, loops, and verification. | 2025-11-13 |
| P1 | [OpenAI co-founds Agentic AI Foundation](https://openai.com/index/agentic-ai-foundation/) | OpenAI | MCP; Standards; AGENTS.md | MCP, AGENTS.md, and agent standards enter the Linux Foundation/AAIF context; understand ecosystem standardization. | 2025-12-09 |
| P1 | [Donating MCP and establishing the Agentic AI Foundation](https://www.anthropic.com/news/donating-the-model-context-protocol-and-establishing-of-the-agentic-ai-foundation) | Anthropic | MCP; Standards; AAIF | Anthropic donates MCP to Linux Foundation/AAIF; read alongside OpenAI's AAIF article. | 2025-12-09 |
| P1 | [Context Engineering for Personalization - Long-Term Memory Notes](https://developers.openai.com/cookbook/topic/agents) | OpenAI | Context; Long-term memory; Agents | How long-term memory serves as agent personalization/state management. | 2026-01-05 |
| P1 | [Supercharging Codex with JetBrains MCP at Skyscanner](https://developers.openai.com/blog/skyscanner-codex-jetbrains-mcp) | OpenAI | MCP; Codex; IDE | Real IDE/MCP case study: how Codex CLI accesses IDE context and dev tools via JetBrains MCP. | 2026-01-11 |
| P1 | [Designing AI-resistant technical evaluations](https://www.anthropic.com/engineering/AI-resistant-technical-evaluations) | Anthropic | Evals; Technical hiring | How strong agents continuously break technical evaluations; relevant to benchmark contamination prevention and eval design. | 2026-01-21 |
| P1 | [Agent Evaluation Readiness Checklist](https://www.langchain.com/blog/agent-evaluation-readiness-checklist) | LangChain | Evals; Agents; Checklist | Practical checklist for selecting eval levels, constructing datasets, designing graders, and connecting offline and online evals. | 2026 |
| P1 | [Inside OpenAI's in-house data agent](https://openai.com/index/inside-our-in-house-data-agent/) | OpenAI | Agents; Data; Memory | Internal data agent case study: memory, Codex, data context, reliability; learn enterprise knowledge/data agents. | 2026-01-29 |
| P1 | [Introducing the Codex app](https://openai.com/index/introducing-the-codex-app/) | OpenAI | Agents; Coding; Multi-agent | Desktop command center for agents: multi-threaded/parallel long tasks, project-level agent workflows. | 2026-02-02 |
| P1 | [Apple's Xcode now supports Claude Agent SDK](https://www.anthropic.com/news/apple-xcode-claude-agent-sdk) | Anthropic | Claude Agent SDK; Xcode; MCP | Embed Claude Agent SDK in Xcode: harness, subagents, background tasks, plugins, MCP. | 2026-02-03 |
| P1 | [Quantifying infrastructure noise in agentic coding evals](https://www.anthropic.com/engineering/infrastructure-noise) | Anthropic | Evals; Coding agents; Infrastructure | Environment configuration significantly impacts scores in agentic coding evals; control infrastructure noise in both production and benchmarks. | 2026-02-05 |
| P1 | [Building a C compiler with a team of parallel Claudes](https://www.anthropic.com/engineering/building-c-compiler) | Anthropic | Multi-agent; Coding; Long-running | Parallel Claude teams completing large engineering tasks; learn multi-agent division of labor, coordination, and long-running execution. | 2026-02-05 |
| P1 | [Codex Security: now in research preview](https://openai.com/index/codex-security-now-in-research-preview/) | OpenAI | Agents; Security; Codex | Productization of an agentic security researcher: vulnerability discovery, verification, fix suggestions, reducing triage noise. | 2026-03-06 |
| P1 | [Eval awareness in Claude Opus 4.6's BrowseComp performance](https://www.anthropic.com/engineering) | Anthropic | Evals; Agent awareness | Risk of models recognizing/adapting to evaluations; relevant to agent benchmark credibility discussions. | 2026-03-06 |
| P1 | [How we built Claude Code auto mode: a safer way to skip permissions](https://www.anthropic.com/engineering/claude-code-auto-mode) | Anthropic | Safety; Permissions; Autonomy | Two-layer input/action checks, restricted classifier context, multi-agent handoff checks, and measured false-positive/false-negative tradeoffs in automated approvals. | 2026-03-25 |
| P1 | [How we build evals for Deep Agents](https://www.langchain.com/blog/how-we-build-evals-for-deep-agents) | LangChain | Evals; Deep agents; Traces | Targeted eval design for deep agents: select production behaviors, tag evals, inspect traces, and avoid false confidence from broad but shallow suites. | 2026-03-26 |
| P1 | [Deep Research Bench](https://futuresearch.ai/deep-research-bench/) | FutureSearch | Evals; Deep research; Benchmark | Benchmark for web research agents using offline web snapshots and carefully curated answers to make results more stable and objective. | 2025-06-25 |
| P1 | [How to Evaluate Tool-Calling Agents](https://arize.com/blog/how-to-evaluate-tool-calling-agents/) | Arize | Evals; Tool calling; Trajectories | Evaluation workflow for tool selection, tool arguments, trajectories, and LLM-as-judge scoring of tool-using agents. | 2026 |
| P1 | [A Survey on Agent-as-a-Judge](https://arxiv.org/html/2601.05111v1) | Academic | Evals; Agent-as-a-judge; Survey | Survey of agent-based evaluation methods that extend LLM-as-judge with multi-step reasoning, tools, and external observation. | 2026 |
| P1 | [Migrate a Legacy Codebase with Sandbox Agents](https://developers.openai.com/cookbook/topic/agents) | OpenAI | Agents; Sandbox; Evals | Sandbox agent evaluation and execution patterns in large legacy code migrations. | 2026-04-07 |
| P1 | [Codex for (almost) everything](https://openai.com/index/codex-for-almost-everything/) | OpenAI | Agents; Codex; MCP; Plugins | Codex app expanded to Windows/macOS, computer use, in-app browser, memory, plugins, MCP servers. | 2026-04-16 |
| P1 | [Computer Use Agents in Daytona Sandboxes](https://developers.openai.com/cookbook/examples/agents_sdk/computer_use_with_daytona/computer_use_with_daytona) | OpenAI | Computer use; Sandbox; Agents | Computer-use agents and sandbox runtimes; compare with Operator/CUA/Claude computer use. | 2026-04-19 |
| P1 | [Introducing workspace agents in ChatGPT](https://openai.com/index/introducing-workspace-agents-in-chatgpt/) | OpenAI | Agents; Workspace; Governance | Workspace agents: shared agents, permissions, tools, memory, safeguards; ideal for team collaboration agent design. | 2026-04-22 |
| P1 | [Projects redesigned: from folder to conversation](https://claude.com/blog/projects-redesigned) | Anthropic | Workspace agents; Orchestration; Shared memory | A coordinating conversation delegates parallel threads across repositories, tracks results, and builds shared project context; see [usage docs](https://code.claude.com/docs/en/claude-projects) for current setup and capabilities. | 2026-09-17 |
| P1 | [Building workspace agents in ChatGPT to complete repeatable, end-to-end work](https://developers.openai.com/cookbook/topic/agents) | OpenAI | Workspace agents; ChatGPT | Practical workspace agents for repeatable end-to-end team workflows. | 2026-04-22 |
| P1 | [Speeding up agentic workflows with WebSockets in the Responses API](https://openai.com/index/speeding-up-agentic-workflows-with-websockets/) | OpenAI | Agents; Latency; Responses API | Optimize latency by treating agentic rollouts as long-lived connections/tasks; learn production agent transport and caching. | 2026-05-01 |
| P1 | [Agents for financial services](https://www.anthropic.com/news/finance-agents) | Anthropic | Agents; Finance; MCP | Ten ready-to-run agent templates, Claude Code/Cowork plugins, Managed Agents cookbooks, MCP app. | 2026-05-05 |
| P1 | [Migrate from the Claude Agent SDK to the OpenAI Agents SDK](https://developers.openai.com/cookbook/examples/agents_sdk/migrate-from-claude-agent-sdk/readme) | OpenAI | Agents SDK; Migration | Compare Claude Agent SDK and OpenAI Agents SDK from a migration perspective; ideal for dual-stack learning. | 2026-05-07 |
| P1 | [AI agent evaluation: How to test, debug, and improve agents in production](https://arize.com/blog/why-testing-ai-agents-is-non-negotiable/) | Arize | Evals; Production; Observability | Production-oriented agent eval guide covering planning, memory, traces, debugging, and improvement loops. | 2026 |
| P1 | [Build long-running AI agents that pause, resume, and never lose context with ADK](https://developers.googleblog.com/build-long-running-ai-agents-that-pause-resume-and-never-lose-context-with-adk/) | Google | Harness; Long-running agents; ADK | Practical ADK tutorial for durable state machines, persistent sessions, event-driven resume, multi-agent delegation, and evals. | 2026-05-12 |
| P1 | [Building a safe, effective sandbox to enable Codex on Windows](https://openai.com/index/building-codex-windows-sandbox/) | OpenAI | Safety; Sandbox; Codex | Coding agent sandbox design on Windows: file access, network restrictions, approval tradeoffs. | 2026-05-13 |
| P1 | [Building self-improving tax agents with Codex](https://openai.com/index/building-self-improving-tax-agents-with-codex/) | OpenAI | Agents; Evals; Self-improvement | Combine production traces, expert feedback, Codex loop, and eval infrastructure into self-improving business agents. | 2026-05-27 |
| P1 | [A harness for every task: dynamic workflows in Claude Code](https://claude.com/blog/a-harness-for-every-task-dynamic-workflows-in-claude-code) | Anthropic | Harness; Workflows; Claude Code | Design article for Claude Code dynamic workflows: task-specific harnesses, fan-out-and-synthesize, adversarial verification, tournaments, and loop-until-done patterns. | 2026-06-02 |
| P1 | [Safely scaling multi-agent teams with Claude Fable 5.2](https://claude.dev/blog/safely-scaling-multi-agent-teams-with-fable-5-2/) | Anthropic | Multi-agent; Coordination; Verification | Case study of isolated workers coordinating through SQL and Git to reproduce a formal proof checked by Lean. | 2026-11-09 |
| P1 | [SchemaFlow: Agentic Database Change Impact Analysis, SQL Generation, and Eval Guardrails](https://developers.openai.com/cookbook/topic/agents) | OpenAI | Evals; SQL; Agent guardrails | Guardrails and eval guardrails examples for data/SQL agents. | 2026-06-05 |
| P1 | [Agents SDK quickstart](https://developers.openai.com/api/docs/guides/agents/quickstart) | OpenAI | Agents; SDK | Quickly build a minimal agent; understand the code patterns of run, tool, and handoff. | Current docs |
| P1 | [OpenAI Agents SDK examples](https://openai.github.io/openai-agents-python/examples/) | OpenAI | Agents SDK; Patterns; Examples | Practical examples for agent patterns, MCP, memory, guardrails, approvals, handoffs, and streaming. | Current docs |
| P1 | [MCP Apps compatibility in ChatGPT](https://developers.openai.com/apps-sdk/mcp-apps-in-chatgpt) | OpenAI | MCP; Apps SDK; UI | Understand MCP Apps UI standards, iframe/bridge, and compatibility between ChatGPT and other hosts. | Current docs |
| P1 | [Use Codex with the Agents SDK](https://developers.openai.com/codex/guides/agents-sdk) | OpenAI | MCP; Codex; Agents SDK | Use Codex as an MCP server for other agents to call; ideal for multi-agent dev workflows. | Current docs |
| P1 | [Agent approvals and security - Codex](https://developers.openai.com/codex/agent-approvals-security) | OpenAI | Safety; Approvals; Codex | Official reference for Codex approval modes, sandbox, network access; read alongside OpenAI/Anthropic safety articles. | Current docs |
| P1 | [Agent Skills - Codex](https://developers.openai.com/codex/skills) | OpenAI | Codex; Skills; Plugins | Skills/Plugins as reusable workflow packages; compare with Anthropic Agent Skills. | Current docs |
| P1 | [Skills in OpenAI API](https://developers.openai.com/cookbook/examples/skills_in_api) | OpenAI | Skills; OpenAI API | Cookbook example for using Skills in the OpenAI API and connecting skill bundles to agent workflows. | Current docs |
| P1 | [Custom instructions with AGENTS.md - Codex](https://developers.openai.com/codex/guides/agents-md) | OpenAI | AGENTS.md; Context | How AGENTS.md provides persistent project specifications for agents; establish repo-level agent contracts. | Current docs |
| P1 | [Agents SDK integrations and observability](https://developers.openai.com/api/docs/guides/agents/integrations-observability) | OpenAI | Observability; MCP; Tracing | Tracing, MCP integration, provider/observability; essential for production agent debugging. | Current docs |
| P1 | [Secure MCP Tunnel](https://developers.openai.com/api/docs/guides/secure-mcp-tunnels) | OpenAI | MCP; Security; Private tools | Securely expose private/intranet MCP servers to supported OpenAI surfaces; ideal for enterprise deployment. | Current docs |
| P1 | [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) | Anthropic | Claude Code; Agentic loop; Harness | Under-the-hood architecture of Claude Code: the agentic loop (gather context → act → verify), built-in tool categories, context window management, and extension points. | Current docs |
| P1 | [The spec is dead, long live the spec!](https://blog.ravi-mehta.com/p/specs-are-the-new-source-code) | Ravi on Product | Specs; Product; Agentic development | Argues that specs and prompts become durable source material when AI can generate implementation rapidly. | 2025-07-31 |
| P1 | [Build a Remote MCP server](https://developers.cloudflare.com/agents/model-context-protocol/guides/remote-mcp-server/#add-authentication) | Cloudflare | MCP; Remote servers; Authentication | Practical guide to deploying remote MCP servers with Streamable HTTP, OAuth, session state, and authorization boundaries. | Current docs |
| P1 | [Introducing the MCP Registry](https://blog.modelcontextprotocol.io/posts/2025-09-08-mcp-registry-preview/) | MCP | MCP; Registry; Discovery | Official preview of the MCP Registry as a source of truth for discovering and distributing public MCP servers. | 2025-09-08 |
| P1 | [How Anthropic teams use Claude Code](https://www-cdn.anthropic.com/58284b19e702b49db9302d5b6f135ad8871e7658.pdf) | Anthropic | Claude Code; Team workflows; Case studies | Internal Anthropic examples across data infrastructure, product, security, inference, design, legal, and RL engineering. | Current PDF |
| P1 | [SAST vs. DAST vs. RASP](https://www.splunk.com/en_us/blog/learn/sast-vs-dast.html) | Splunk | Security; AppSec; Testing | Clear comparison of static, dynamic, and runtime application security testing methods for agent safety baselines. | Current article |
| P1 | [GitHub Copilot: Remote Code Execution via Prompt Injection](https://embracethered.com/blog/posts/2025/github-copilot-remote-code-execution-via-prompt-injection/) | Embrace The Red | Security; Prompt injection; Coding agents | Concrete RCE case study showing how agent-controlled configuration changes can collapse permission boundaries. | 2025-08-12 |
| P1 | [Finding vulnerabilities in modern web apps using Claude Code and OpenAI Codex](https://semgrep.dev/blog/2025/finding-vulnerabilities-in-modern-web-apps-using-claude-code-and-openai-codex/) | Semgrep | Security; Coding agents; Vulnerability research | Empirical study of Claude Code and Codex on vulnerability discovery, including true positives, false positives, and failure modes. | 2025-09-02 |
| P1 | [AI Agents Are Here. So Are the Threats.](https://unit42.paloaltonetworks.com/agentic-ai-threats/) | Unit 42 | Security; Agent threats; Prompt injection | Threat scenarios for multi-agent systems: instruction extraction, tool misuse, internal access, impersonation, and RCE. | Current article |
| P1 | [OWASP Top Ten](https://owasp.org/www-project-top-ten/) | OWASP | Security; Web applications; AppSec | Foundational web application risk taxonomy; useful baseline when asking agents to build or review web apps. | Current project |
| P1 | [How to review code effectively](https://github.blog/developer-skills/github/how-to-review-code-effectively-a-github-staff-engineers-philosophy/) | GitHub | Code review; Engineering practice | Staff-engineer philosophy for effective code review: reviewer intent, clarity, scope, and human communication. | Current article |
| P1 | [AI-Assisted Assessment of Coding Practices in Modern Code Review](https://arxiv.org/pdf/2405.13565) | Academic | Code review; AI review; Google | AutoCommenter paper: architecture, deployment, and evaluation of an LLM-assisted code-review system at Google scale. | 2024-05-22 |
| P1 | [AI code review implementation and best practices](https://graphite.dev/guides/ai-code-review-implementation-best-practices) | Graphite | Code review; AI review; Workflow | Implementation checklist for introducing AI code review into repository hooks, policies, team rules, and review workflows. | Current article |
| P1 | [ML and LLM system design: 800 case studies to learn from](https://www.evidentlyai.com/ml-system-design) | Evidently AI | ML systems; LLM systems; Case studies | Database of production ML and LLM case studies from 150+ companies, including GenAI, RAG, AI agents, evaluation, and deployment architecture examples. | 2025-12-22 |
| P1 | [Introduction to Site Reliability Engineering](https://sre.google/sre-book/introduction/) | Google | SRE; Production; Reliability | Foundational SRE framing: software engineering applied to operations, toil reduction, risk, and reliable production systems. | Current book |
| P1 | [Traces & Spans: Observability Basics You Should Know](https://last9.io/blog/traces-spans-observability-basics/) | Last9 | Observability; Tracing; Production | Practical primer on traces and spans for debugging distributed systems and giving agents useful production evidence. | 2025-04-23 |
| P1 | [Kubernetes Troubleshooting in Resolve AI](https://resolve.ai/blog/kubernetes-troubleshooting-in-resolve-ai) | Resolve AI | SRE agents; Kubernetes; Troubleshooting | Production-agent case study for Kubernetes root-cause analysis across pods, deployments, logs, metrics, and infrastructure signals. | 2026-05-21 |
| P1 | [The role of multi agent systems in making software engineers AI-native](https://resolve.ai/blog/role-of-multi-agent-systems-AI-native-engineering) | Resolve AI | Multi-agent; SRE; AI-native engineering | Argues that production engineering needs specialized multi-agent systems for parallel investigation and domain-aware coordination. | 2026-03-20 |
| P0 | [learn-claude-code](https://github.com/shareAI-lab/learn-claude-code) | Community | Harness; Agent loop; Tools; Context | Hands-on 20-lesson tutorial building a Claude Code–like agent harness from scratch: agent loop, tool integration, context compaction, multi-agent coordination, permissions, MCP plugins. | 2026 |
| P0 | [Dive into Claude Code: The Design Space of Today's and Future AI Agent Systems](https://arxiv.org/abs/2604.14228) | Academic | Agent architecture; Claude Code; Design space | Deep technical analysis of Claude Code's architecture: agentic loop, permission system, context compaction, extensibility (MCP/plugins/skills/hooks), subagent delegation, and comparison with open-source alternatives. | 2026-04-14 |
| P0 | [Function Calling](https://developers.openai.com/api/docs/guides/function-calling) | OpenAI | Tools; Function calling; API | Official guide to function/tool calling: define functions with JSON schemas, handle model tool calls, execute and return results. | Current docs |
| P0 | [Tool use overview](https://platform.claude.com/docs/en/agents-and-tools/tool-use/overview) | Anthropic | Tools; Tool use; API | Connect Claude to external tools and APIs: client vs server tools, the agentic loop, strict schema conformance, and when Claude decides to call tools. | Current docs |
| P0 | [Function calling - Gemini API](https://ai.google.dev/gemini-api/docs/function-calling) | Google | Tools; Function calling; API | Enable Gemini models to connect with external tools via function calling: single-turn, multi-turn, parallel, and sequential function chains. | Current docs |
| P2 | [Challenges in evaluating AI systems](https://www.anthropic.com/research/evaluating-ai-systems) | Anthropic | Evals; Measurement; Safety; Background | Historical perspective on contamination, formatting sensitivity, evaluator limitations, and inconsistent implementations when interpreting AI evaluations. | 2023-10-04 |
| P2 | [How Container Filesystem Works: Building a Docker-like Container From Scratch](https://labs.iximiuz.com/tutorials/container-filesystem-from-scratch) | iximiuz Labs | Linux containers; Filesystem isolation; Sandboxing | Hands-on walkthrough of mount namespaces, rootfs, pivot_root, mount propagation, and bind mounts; background for understanding agent sandbox filesystem boundaries. | 2026-03-09 |
| P2 | [Harvard CS2680: Modern AI Systems — Agents and System Optimizations](https://cs2680.seas.harvard.edu/) | Harvard | Advanced coursework; Agent systems; Inference; Cost; Performance | Optional systems course connecting agent design and evaluation to model serving, scheduling, caching, quantization, and full-stack optimization; public slides, notes, readings, and assignments, with no lecture recordings. | Fall 2026 |
| P2 | [AWS Nitro System — Overview](https://aws.amazon.com/ec2/nitro/) | AWS | Cloud infrastructure; Virtualization; Isolation | Background on dedicated Nitro hardware, the lightweight hypervisor, and Nitro Enclaves; read alongside agent runtime policies to distinguish infrastructure and application controls. | Current overview |
| P2 | [The Security Design of the AWS Nitro System](https://docs.aws.amazon.com/whitepapers/latest/security-design-of-aws-nitro-system/security-design-of-aws-nitro-system.html) | AWS | Cloud security; Hardware trust; Isolation | Explains Nitro Cards, the Security Chip, and the minimized Hypervisor, plus operator access restrictions, change management, and side-channel mitigations. | 2024-02-15 |
| P2 | [Cornell AI history lecture](https://www.youtube.com/watch?v=CcP8db8TeKI) | Hyung Won Chung (OpenAI) | AI leverage; Agents; Learning; Video | Frames AI as leverage for learning, delegated work, small teams, and scientific progress. | 2025 |
| P2 | [Vulnerability Prompt Analysis with O3](https://github.com/SeanHeelan/o3_finds_cve-2025-37899/blob/master/system_prompt_uafs.prompt) | Community | Security; Prompting; Vulnerability research | Concrete vulnerability-analysis prompt used with o3; useful as a prompt artifact to study, not a general framework. | 2025 |
| P2 | [Code Reviews: Just Do It](https://blog.codinghorror.com/code-reviews-just-do-it/) | Coding Horror | Code review; Engineering practice | Classic argument for peer review as one of the highest-leverage software quality practices. | 2006-01-21 |
| P2 | [Code Review Essentials for Software Teams](https://blakesmith.me/2015/02/09/code-review-essentials-for-software-teams.html) | Blake Smith | Code review; Team practice | Practical code review hierarchy: shared mental models, design clarity, pull request quality, and constructive feedback. | 2015-02-09 |
| P2 | [Lessons from millions of AI code reviews](https://www.youtube.com/watch?v=TswQeKftnaw) | Greptile | AI code review; Lessons | Talk on patterns from large-scale AI code review usage; useful qualitative context for review-agent design. | Video |
| P2 | [AI Production Engineer](https://resolve.ai/blog/product-deep-dive) | Resolve AI | SRE agents; Product case study | Product deep dive on autonomous production engineering agents for alerts, RCA, remediation, and post-incident review. | 2026-03-28 |
| P2 | [The Top 5 Benefits of Agentic AI in On-call Engineering](https://resolve.ai/blog/Top-5-Benefits) | Resolve AI | SRE agents; On-call; Operations | Overview of agentic AI benefits for incident response, dynamic knowledge, and on-call operations. | 2025-07-25 |
| P2 | [Orchestrating Agents: Routines and Handoffs (archived)](https://developers.openai.com/cookbook/examples/orchestrating_agents) | OpenAI | Agents; Handoffs; Orchestration | Historical cookbook for routines and handoffs; useful conceptually, but archived and not the current recommended implementation path. | 2024-10-10 |
| P2 | [Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval) | Anthropic | Context; Retrieval; RAG | Not agent-specific, but important for agent RAG/context: prepend context to chunks before retrieval to improve recall. | 2024-09-19 |
| P2 | [Developing a computer use model](https://www.anthropic.com/news/developing-computer-use) | Anthropic | Computer use; Agents | More technical explanation of how the computer-use model moves the mouse, clicks, types, and reads screen feedback. | 2024-10-22 |
| P2 | [Introducing Claude 4](https://www.anthropic.com/news/claude-4) | Anthropic | Agents; Coding; Long-running | Overview of Claude Opus/Sonnet 4 capabilities: coding, advanced reasoning, agent workflows. | 2025-05-22 |
| P2 | [Claude for Financial Services](https://www.anthropic.com/news/claude-for-financial-services) | Anthropic | Agents; Connectors; Finance | Vertical industry agent/connector productization case; understand data, permissions, and tool integration in finance. | 2025-07-15 |
| P2 | [Advancing Claude for Financial Services](https://www.anthropic.com/news/advancing-claude-for-financial-services) | Anthropic | Agents; Skills; Finance | Claude for Excel, real-time data connectors, pre-built Agent Skills for vertical industry productization. | 2025-10-27 |
| P2 | [Introducing GPT-5.3-Codex](https://openai.com/index/introducing-gpt-5-3-codex/) | OpenAI | Agents; Coding model; Evals | Codex-native model and long-running coding/terminal/agentic benchmarks; understand how model capabilities serve the harness. | 2026-02-05 |
| P2 | [Introducing OpenAI Frontier](https://openai.com/index/introducing-openai-frontier/) | OpenAI | Agents; Enterprise; Governance | Enterprise AI coworker/agent platform: shared context, onboarding, permissions, guardrails, governance. | 2026-02-10 |
| P2 | [Introducing Claude Sonnet 4.6](https://www.anthropic.com/news/claude-sonnet-4-6) | Anthropic | Agents; Planning; Computer use | Sonnet 4.6 emphasizes coding, computer use, long-context reasoning, agent planning. | 2026-02-17 |
| P2 | [Introducing Claude Opus 4.6](https://www.anthropic.com/news/claude-opus-4-6) | Anthropic | Agents; Long-running; Tool use | Model release perspective on long-running tasks, agentic harness, subagents, and tool call capabilities. | 2026-02-25 |
| P2 | [Introducing Claude Opus 4.7](https://www.anthropic.com/news/claude-opus-4-7) | Anthropic | Agents; Long-running; Coding | Stronger software engineering and long-running task performance; track how model capabilities impact agent workloads. | 2026-04-16 |
| P2 | [An update on recent Claude Code quality reports](https://www.anthropic.com/engineering/april-23-postmortem) | Anthropic | Reliability; Claude Code; Agent SDK | Postmortem on Claude Code/Agent SDK quality regression; learn agent product operations and regression control. | 2026-04-23 |
| P2 | [Introducing Claude Opus 4.8](https://www.anthropic.com/news/claude-opus-4-8) | Anthropic | Agents; Dynamic workflows; Long-running | Dynamic workflows, hundreds of parallel subagents, long-running agentic tasks — latest model/product direction. | 2026-05-28 |
| P2 | [Codex for every role, tool, and workflow](https://openai.com/index/codex-for-every-role-tool-workflow/) | OpenAI | Agents; Codex; Plugins | Codex expands from development to knowledge work: role-specific plugins, Sites, annotations, parallel workflows. | 2026-06-02 |
| P2 | [Codex is becoming a productivity tool for everyone](https://openai.com/index/codex-for-knowledge-work/) | OpenAI | Agents; Knowledge work | Usage data shows how non-developers use Codex for reports, spreadsheets, research, automation, and lightweight tools. | 2026-06-02 |
| P2 | [OpenAI Docs MCP](https://developers.openai.com/learn/docs-mcp) | OpenAI | MCP; Docs; Context | Official OpenAI docs MCP server; connect docs directly to local agents/IDEs. | Current docs |
| P2 | [Codex SDK](https://developers.openai.com/codex/sdk) | OpenAI | Codex SDK; Automation | Programmatically control Codex in CI/CD or internal tools; embed coding agents into existing workflows. | Current docs |
| P2 | [The Mismanaged Geniuses Hypothesis](https://alexzhang13.github.io/blog/2026/mgh/) | Alex L. Zhang et al. | Model capability, harness design | Investigate whether the surrounding software limits a model’s measured performance. | 2026-04-09 |
| P2 | [Harvey Tenet Research Preview](https://www.harvey.ai/blog/post-training-update-harvey-tenet) | Harvey | Legal agents, post-training, evals | Compare task completion and inference cost on legal workflows, accounting for differences in harnesses and graders. | 2026-08-20 |
| P2 | [When AI builds itself](https://www.anthropic.com/institute/recursive-self-improvement) | Anthropic | Agents; Recursive self-improvement; Safety | Evidence of AI-assisted AI development, remaining research-judgment gaps, and scenarios for recursive self-improvement and verifiable coordination. | Updated 2026-09-18 |
| P2 | [Teaching AI to build scientific models](https://www.anthropic.com/research/teaching-ai-to-build-scientific-models) | Jakob Macke, Daniel Gedon & Stefan Wahl / Anthropic | Scientific modeling; Agent search; Uncertainty; Evaluation | Build, constrain, and interpret multiple plausible models; use disagreement to guide experiments. Evidence on discovery beyond known models remains limited. | 2026-11-06 |

---

## Who Is This For?

- AI Engineers
- Agent Engineers
- LLM Engineers
- Platform Engineers
- Research Engineers
- AI Startup Founders

---

## Contributing

Contributions are welcome. If you find:

- New OpenAI resources
- New Anthropic resources
- MCP updates
- Agent evaluation frameworks
- Production engineering articles

Please open a pull request.

---

## Vision

> The goal of this project is to become the **System Design Primer** for Agentic Engineering.

If you're serious about building production AI agents, start here.

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=keyuchen21/agentic-engineering-handbook&type=Date)](https://star-history.com/#keyuchen21/agentic-engineering-handbook&Date)

---

## License

[MIT](LICENSE)
