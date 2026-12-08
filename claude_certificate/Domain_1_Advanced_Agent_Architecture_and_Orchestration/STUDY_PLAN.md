# Study Plan — Domain 1 — Advanced Agent Architecture and Orchestration

Last updated: 2026-12-08

Legend: ✅ done · 🟡 in progress · ⬜ not started
Assessment format: MCQs, Scenarios, Architecture Reviews

Each topic: lesson (Levels 1–5) → exercise → knowledge check → mock test (pass ≥ 80%) → done.

## Stage 1 — Foundations (Zero) → [Stage_1_Foundations.md](Stage_1_Foundations.md)
Goal: explain what an agent is, how it runs, and when NOT to use one.
- 🟡 1. Agent Fundamentals (lesson ✅) — model + tools + context + loop + stop rule; tool_use / tool_result; stop_reason
- 🟡 2. Agent Lifecycle (lesson ✅) — init → plan → act → observe → finish/fail; state, checkpoints, termination, cleanup
- 🟡 3. Agent vs Workflow (lesson ✅) — prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer vs autonomous agents; the autonomy ladder
- 🟡 4. Agentic Systems (lesson ✅) — mixing workflow and agent segments in one system; where autonomy belongs

## Stage 2 — Reasoning Patterns → [Stage_2_Reasoning_Patterns.md](Stage_2_Reasoning_Patterns.md)
Goal: choose the right reasoning loop for a task.
- ⬜ 5. ReAct — interleaved Reason + Act + Observe; the default agent loop
- ⬜ 6. Plan and Execute — plan first, then run the steps; re-planning on failure
- ⬜ 7. Reflection — the agent critiques its own output before finalizing
- ⬜ 8. Self-Correction — detect errors from tool feedback/tests and retry; when it fails
- ⬜ 9. Tree of Thoughts — branching and evaluating several reasoning paths; cost vs quality

## Stage 3 — State and Context → [Stage_3_State_and_Context.md](Stage_3_State_and_Context.md)
Goal: control what the agent knows and remembers.
- ⬜ 10. Memory Systems — short-term (context), long-term (vector/DB/file memory), episodic vs semantic memory
- ⬜ 11. Context Engineering — what goes into the context window: system prompt, tool descriptions, retrieval, trimming, compaction, caching
- ⬜ 🧪 Lab 1: Research Agent (ReAct + web/KB tools + memory + citations)

## Stage 4 — Multi-Agent Orchestration (Advanced) → [Stage_4_Multi_Agent_Orchestration.md](Stage_4_Multi_Agent_Orchestration.md)
Goal: split work across agents and keep it coordinated.
- ⬜ 12. Multi-Agent Systems — why/when to split; costs of coordination
- ⬜ 13. Supervisor Pattern — one orchestrator delegates to specialist workers
- ⬜ 14. Swarm Pattern — peer agents hand off to each other without a central boss
- ⬜ 15. Hierarchical Agents — supervisors of supervisors; large task trees
- ⬜ 16. Agent Communication — message passing, shared state, handoff contracts, A2A-style protocols
- ⬜ 🧪 Lab 2: Coding Agent (plan → edit → test → self-correct)

## Stage 5 — Protocols and Frameworks → [Stage_5_Protocols_and_Frameworks.md](Stage_5_Protocols_and_Frameworks.md)
Goal: connect agents to tools and build them with real frameworks.
- ⬜ 17. MCP — Model Context Protocol: servers, clients, tools/resources/prompts, transport, security
- ⬜ 18. LangGraph — graphs, nodes, edges, state, checkpoints, human-in-the-loop interrupts
- ⬜ 🧪 Lab 3: AI Security Agent (MCP tools, least privilege, approval gates)

## Stage 6 — Enterprise Architecture (Architect level) → [Stage_6_Enterprise_Architecture.md](Stage_6_Enterprise_Architecture.md)
Goal: design, govern and justify agent systems in an architecture review.
- ⬜ 19. Agent Governance — identity, permissions, approvals, audit, policy, versioning
- ⬜ 20. Agent Design Patterns — choosing and combining all patterns above; anti-patterns
- ⬜ 🧪 Lab 4: DevSecOps Agent (multi-agent pipeline with governance)

## Domain 1 Final Assessment
- ⬜ Domain mock exam: MCQs + scenarios + 1 architecture review
