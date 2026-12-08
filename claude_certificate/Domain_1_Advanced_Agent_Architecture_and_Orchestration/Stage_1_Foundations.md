# Stage 1 — Foundations (Zero) · Domain 1

Last updated: 2026-12-08
Goal: explain what an agent is, how it runs, and when NOT to use one.

## Stage 1 Status
| # | Topic | Lesson | Exercise | Knowledge check | Mock test | Status |
|---|---|---|---|---|---|---|
| 1 | Agent Fundamentals | ✅ (detailed) | ⏳ | ⏳ | ⬜ | 🟡 In progress |
| 2 | Agent Lifecycle | 🔁 re-teach in detail | ⏳ | ⏳ | ⬜ | 🟡 In progress |
| 3 | Agent vs Workflow | 🔁 re-teach in detail | ⏳ | ⏳ | ⬜ | 🟡 In progress |
| 4 | Agentic Systems | 🔁 re-teach in detail | ⏳ | ⏳ | ⬜ | 🟡 In progress |

Stage 1 mock test: ⬜ not taken (pass mark: 80%)

---

## Topic 1 — Agent Fundamentals (full explanation, 2026-12-08)
Status: Lesson delivered (detailed version)

### 1. Start from what you already know: a plain LLM call

When you call an LLM normally, you send some text and you get text back. That's all it does. Suppose a user asks:

> "What is the status of ticket INC-4471?"

A plain LLM call **cannot answer this correctly**. The model has never seen your ticketing system. Its knowledge stopped at training time, and it has no way to look anything up. It can only write text, so the best it can do is guess, and a confident guess is a hallucination.

That gives us two problems to solve:
1. The model **can't get fresh information** (tickets, logs, databases).
2. The model **can't do anything** (restart a service, open a PR, send an email).

Tools solve both.

### 2. Step one: give the model tools

A "tool" is just a function in **your** program, such as `get_ticket(ticket_id)`. You can't hand the function itself to the model. You hand it a **description** of the function:

```json
{
  "name": "get_ticket",
  "description": "Get an IT ticket's status and details by ticket ID.",
  "input_schema": {
    "type": "object",
    "properties": { "ticket_id": { "type": "string" } },
    "required": ["ticket_id"]
  }
}
```

The model reads this description just like it reads your prompt. When it sees the question about INC-4471, it realizes: "I can't answer this myself, but there's a tool that can." Instead of writing an answer, it sends back a **request**:

```json
{
  "stop_reason": "tool_use",
  "content": [
    { "type": "text", "text": "Let me look up that ticket." },
    { "type": "tool_use",
      "id": "toolu_01A",
      "name": "get_ticket",
      "input": { "ticket_id": "INC-4471" } }
  ]
}
```

This is the most important idea in the whole topic. **Nothing has executed yet.** The model has only written a structured note saying "please call `get_ticket` with this input." `stop_reason: "tool_use"` tells your program: "I've stopped because I'm waiting for a tool result."

Next, **your program** has to:
1. Read the `tool_use` block.
2. Run the real `get_ticket("INC-4471")` function.
3. Send the result back to the model as a `tool_result`, using the **same id** (`toolu_01A`) so the model knows which request this answers:

```json
{ "role": "user",
  "content": [
    { "type": "tool_result",
      "tool_use_id": "toolu_01A",
      "content": "{\"status\": \"open\", \"issue\": \"VPN fails with error 809\"}" }
  ] }
```

Now the model has real data, and it can answer truthfully.

Why does this matter? Because **your code is the one that acts**, you stay in control. You can check permissions, ask for approval, log the call or refuse it. The model can only *ask*.

### 3. Step two: one tool call is not an agent. The loop is.

Look at what happened with INC-4471. The ticket says "VPN fails with error 809". To actually **help**, the model now needs a *second* piece of information: how to fix error 809. That calls for another tool, `search_kb`.

Suppose your program allows exactly **one** tool call and then forces an answer. The model can't make that second call. You'd have decided **in code** that this task takes one step, and you'd be wrong for this ticket.

So instead, we put the whole thing in a **loop**:

```
repeat:
    send the conversation so far to the model
    if the model asks for tools  → run them, add the results, go round again
    if the model gives an answer → stop
```

Now the model can ask for as many tools as it needs, in whatever order makes sense, and stop when it has enough. **That is the moment an LLM application becomes an agent: the model, not your code, decides which steps to take and how many.**

### 4. Watching it run: the conversation list *is* the agent's memory

One thing surprises most people: **the model remembers nothing between calls.** Every API call is independent. The agent "remembers" only because your program keeps a list called `messages` and sends the **whole list** every time.

Here's how that list grows while the agent works on INC-4471:

**Call 1.** You send:
```
[user]       "Help me resolve ticket INC-4471."
```
The model replies with a `tool_use` → `get_ticket(INC-4471)`.

**Call 2.** You send:
```
[user]       "Help me resolve ticket INC-4471."
[assistant]  tool_use get_ticket(INC-4471)              ← model's own request
[user]       tool_result: open, VPN error 809           ← your tool's answer
```
The model reads all of it, thinks "I need the fix for error 809", and replies with a `tool_use` → `search_kb("VPN error 809")`.

**Call 3.** You send:
```
[user]       "Help me resolve ticket INC-4471."
[assistant]  tool_use get_ticket(INC-4471)
[user]       tool_result: open, VPN error 809
[assistant]  tool_use search_kb("VPN error 809")
[user]       tool_result: KB-112: allow UDP 500/4500 on the firewall
```
Now the model has everything it needs. It writes the final answer, with `stop_reason: "end_turn"`:
> "Ticket INC-4471 is a VPN failure with error 809. Per KB-112, allow UDP ports 500 and 4500 on the firewall…"

Your loop sees `end_turn` and stops.

Notice three things:
- **Nobody wrote "first get the ticket, then search the KB".** The model chose that plan as it went.
- The `messages` list **is** the agent's working memory. If an item isn't in the list, the agent doesn't know it.
- Every call re-sends **the whole list**, so each step is more expensive than the one before. That matters later.

### 5. Why you must add stop conditions

In the run above, the model stopped by itself with `end_turn`. You can't *rely* on that. Here's what can go wrong:
- `search_kb` keeps returning "no results". The model keeps trying slightly different searches, 40 times.
- A tool keeps failing, and the model keeps retrying it.
- The task is impossible, and the model keeps trying anyway.

Each of these runs forever and costs money on every round. So **your program** must enforce limits the model can't override: a **maximum number of steps**, a **time limit**, and/or a **token budget**. When a limit is hit, your code stops the run and records *why* (for example "stopped: max steps reached").

**Stopping is the developer's job, not the model's.**

### 6. So what *is* an agent? Now the definition makes sense

Having built one step by step, we can name its five parts. Each one exists to solve a problem we hit along the way:

| Part | What problem it solves |
|---|---|
| **Model** | Something has to decide what to do next |
| **Tools** | The model can't fetch data or take actions by itself |
| **Context** (the `messages` list) | The model remembers nothing between calls |
| **Loop** | The number of steps isn't known in advance |
| **Goal + stop conditions** | The run has to end, successfully or safely |

**An agent = a model that repeatedly chooses and calls tools, seeing each result, until it reaches a goal or hits a limit.**

### 7. The complete code, explained

```python
import anthropic, json

client = anthropic.Anthropic()

# --- The tool descriptions the model will read -------------------------
TOOLS = [
    {
        "name": "get_ticket",
        "description": "Get an IT ticket's status and details by ticket ID.",
        "input_schema": {
            "type": "object",
            "properties": {"ticket_id": {"type": "string"}},
            "required": ["ticket_id"],
            "additionalProperties": False,
        },
        "strict": True,   # the model's input must match this schema exactly
    },
    {
        "name": "search_kb",
        "description": "Search the knowledge base for fix instructions.",
        "input_schema": {
            "type": "object",
            "properties": {"query": {"type": "string"}},
            "required": ["query"],
            "additionalProperties": False,
        },
        "strict": True,
    },
]

# --- The real functions: YOUR code, not the model ------------------------
def run_tool(name, args):
    if name == "get_ticket":
        return json.dumps({"id": args["ticket_id"], "status": "open",
                           "issue": "VPN fails with error 809"})
    if name == "search_kb":
        return "KB-112: Error 809 → allow UDP 500/4500 on the firewall."
    raise ValueError(f"unknown tool {name}")

# --- The agent loop -------------------------------------------------------
messages = [{"role": "user", "content": "Help me resolve ticket INC-4471."}]
MAX_STEPS = 10                                    # stop condition owned by us

for step in range(MAX_STEPS):
    response = client.messages.create(
        model="claude-opus-5-5",
        max_tokens=16000,
        system="You are an IT helpdesk agent. Use tools to find facts; never guess.",
        tools=TOOLS,
        messages=messages,                        # the WHOLE history, every time
    )
    # Keep the model's full reply in the history, unchanged
    messages.append({"role": "assistant", "content": response.content})

    if response.stop_reason != "tool_use":        # the model is done (or cut off)
        break

    results = []
    for block in response.content:
        if block.type == "tool_use":
            print(f"[step {step}] {block.name}({block.input})")
            try:
                out, err = run_tool(block.name, block.input), False
            except Exception as e:
                out, err = f"Tool failed: {e}", True     # tell the model it failed
            results.append({"type": "tool_result",
                            "tool_use_id": block.id,     # must match the request
                            "content": out,
                            "is_error": err})
    messages.append({"role": "user", "content": results})   # all results together
else:
    print("Stopped: hit MAX_STEPS")

print(next((b.text for b in response.content if b.type == "text"), ""))
```

What each part does, and why:
- **`messages=messages` on every call.** This is the memory from section 4. Forget it and the agent has amnesia.
- **`messages.append({"role": "assistant", "content": response.content})`.** We store the model's *whole* reply exactly as it came back. The reply can contain several kinds of blocks (text, tool requests, and on newer models thinking blocks), and the API expects them back unchanged on the next call. If you store only the text, the `tool_use` blocks are lost and the next call fails, because your `tool_result` points at a request that no longer exists.
- **`if response.stop_reason != "tool_use": break`.** If the model isn't asking for a tool, the loop ends. Usually the reason is `end_turn` (finished). It could also be `max_tokens` (the answer was cut off) or `refusal` (the model declined), and production code should handle those separately.
- **The `for block in response.content` loop.** The model can ask for **several tools in one reply** (for example, look up two tickets at once). We run all of them.
- **`is_error: True`.** If a tool crashes, we still send a result and mark it as an error. The model can then adapt: try another tool, or tell the user. If we sent nothing back, the conversation would be broken.
- **One user message holding all the results.** When the model asks for several tools at once, all the answers go back together in one message. Splitting them across messages teaches the model to stop making parallel calls.
- **`strict: True`.** This forces the model's tool input to match your schema exactly, so your function never receives malformed arguments.
- **`for ... else` with `MAX_STEPS`.** The `else` runs only if the loop finished all its rounds without a `break`. That means the agent never finished, so we report that it stopped on the limit.

A shortcut exists: the Anthropic SDK has a **Tool Runner** that writes this loop for you. Learn the manual version first. You need it whenever you want approvals, custom logging or special control flow, and the exam expects you to understand what the loop does.

### 8. What changes in production (Senior Engineer view)

**Cost grows faster than you'd expect.** Every call re-sends the whole history. Say the system prompt and tools are about 1,500 tokens and each step adds about 1,000 tokens of tool calls and results:
- Step 1 sends ~2,500 tokens. Step 5 sends ~6,500. Step 10 sends ~11,500.
- A 10-step run sends about **70,000 input tokens in total**, while a single call would send about 2,500.

That's why runaway loops are expensive, and why **prompt caching** matters: the unchanged start of the conversation is cached and costs much less to re-send.

**Things fail, and the agent has to survive it.** APIs time out and tools throw errors. Report each error as an `is_error` result so the model can react, and put retries with backoff inside the tool itself.

**You can't debug what you didn't record.** The same question can take a different path on different runs. Log every step: what the model asked for, the tool input, the result, the tokens used and how long it took. When a user says "the agent did something weird", those logs are your only evidence. (This is Domain 3: observability.)

**The context window has a limit.** After many steps, the tool results can fill it up. Strategies such as clearing old tool results or summarizing the history (compaction) come later, in Stage 3: Context Engineering.

### 9. Should this even be an agent? (Architect view)

An agent buys flexibility: it handles cases you never coded for. It pays for that with cost, latency and predictability. So the architect's first question is always: **do the steps really need to be decided at run time?**

- "Every new hire gets an account, a laptop ticket and a welcome email." The steps never change. Write a **workflow** (fixed code that may use the LLM inside steps). An agent here is wasted money and new risk.
- "Investigate why this VPN fails." Every case is different. An **agent** is justified.

When you do build an agent, design what it's allowed to do:
- **Least privilege:** give it only the tools it needs. A diagnosis agent gets read-only tools (`get_ticket`, `read_logs`) and no `delete_vm`.
- **Approval for dangerous actions:** if it has `restart_service`, your `run_tool` code pauses and asks a human first. The model can request the action, but a human allows it.
- **Its own identity and an audit trail:** the agent runs under its own service identity (for example an Azure Managed Identity), and every tool call is logged with who triggered the run.

### 10. How the exam tests this (Certification view)

The exam mostly checks whether you understand **who does what** and **when an agent is the right choice**. The usual traps:

1. **"The model executes the tool."** Wrong. The model only *requests* a tool call. Your application executes it and returns the result. If an answer choice says the LLM "calls the API directly", be suspicious.
2. **"Any LLM that uses a tool is an agent."** Wrong. One fixed tool call inside code-controlled logic is a workflow step. What makes an agent is a **loop in which the model chooses the next step**.
3. **"The agent will stop when it's done, so no limits are needed."** Wrong. Stop conditions (max steps, time, budget) are the developer's responsibility.
4. **"Use an agent for this fixed, compliance-heavy process."** Usually wrong. Known steps, audits or a need for predictability point to a **workflow**.
5. **Message mechanics:** a `tool_result` must reference the matching `tool_use_id`. All results from one turn go back in **one** message. A failed tool still returns a result, marked `is_error`.

### 11. Check yourself
Try to answer without looking back:
1. In your own words, why can't a plain LLM call answer "what's the status of INC-4471?"
2. When the model "uses a tool", what exactly does it send, and what does your program do with it?
3. Why does the agent need a loop rather than a single tool call? Use the INC-4471 story.
4. Where does the agent's memory live, and why does every step cost more than the last?
5. Name a task where building an agent is the **wrong** choice, and explain why.

---

## Topic 2 — Agent Lifecycle (2026-12-08)
Status: Lesson delivered

### Level 1 — Beginner
Analogy: an IT support ticket. **Assigned → understood → planned → worked → checked → closed** (or **escalated**, or **timed out**).

An agent has **two** lifecycles. Keep them separate:

| Lifecycle | Scope | Stages |
|---|---|---|
| **Runtime lifecycle** | One run (one task) | Initialize → Perceive → Plan → Act → Observe → Evaluate → Terminate → Persist & clean up |
| **Operational lifecycle** | The agent as a product | Design → Build → Evaluate → Deploy → Monitor → Version/Update → Retire |

Runtime lifecycle as a state machine:

```
 INIT ──► RUNNING ⇄ (Plan → Act → Observe → Evaluate)
             │            │
             │            ├──► WAITING_FOR_HUMAN (approval) ──► RUNNING / CANCELLED
             │
             ├──► SUCCEEDED   (goal reached)
             ├──► FAILED      (unrecoverable error)
             ├──► STOPPED     (budget / max steps / timeout hit)
             └──► ESCALATED   (handed to a human)
                     │
                     ▼
              PERSIST & CLEANUP (save memory, logs, release resources)
```

| Stage | What happens |
|---|---|
| Initialize | Load config: system prompt, tools, permissions, budgets, agent version, memory |
| Perceive | Receive the goal plus relevant context |
| Plan / Reason | The model decides the next step |
| Act | A tool call (executed by your code) |
| Observe | The tool result goes back into the context |
| Evaluate | Done? Making progress? Within budget? |
| Terminate | One explicit end state, with a reason |
| Persist & clean up | Save results and memory, write the audit log, close connections |

### Level 2 — Developer
The run's **state** must be explicit and **saved after every step (checkpointing)**, so a crashed run can resume.

```python
import json, time, uuid
from enum import Enum

class Status(str, Enum):
    RUNNING = "running"; WAITING_FOR_HUMAN = "waiting_for_human"
    SUCCEEDED = "succeeded"; FAILED = "failed"; STOPPED = "stopped"

class AgentRun:
    def __init__(self, goal, agent_version="helpdesk-agent@1.3.0",
                 max_steps=10, max_seconds=120):
        self.run_id = str(uuid.uuid4())
        self.agent_version = agent_version        # pin the version per run
        self.messages = [{"role": "user", "content": goal}]
        self.status, self.step, self.reason = Status.RUNNING, 0, None
        self.max_steps, self.deadline = max_steps, time.time() + max_seconds
        self.done_tool_calls = set()              # for idempotent resume

    def check_limits(self):                       # the Evaluate stage
        if self.step >= self.max_steps:
            self.finish(Status.STOPPED, "max_steps reached")
        elif time.time() > self.deadline:
            self.finish(Status.STOPPED, "timeout")

    def finish(self, status, reason):             # the Terminate stage
        self.status, self.reason = status, reason

    def checkpoint(self, path):                   # save after EVERY step
        with open(path, "w") as f:
            json.dump({"run_id": self.run_id, "version": self.agent_version,
                       "status": self.status, "step": self.step,
                       "reason": self.reason, "messages": self.messages,
                       "done_tool_calls": list(self.done_tool_calls)},
                      f, default=lambda o: o.model_dump())   # SDK blocks → dict
```

In the loop from Topic 1:
- Call `run.check_limits()` before each model call.
- Add each `tool_use.id` to `run.done_tool_calls` after the tool runs.
- Call `run.checkpoint(...)` at the end of each step.
- When the model returns `end_turn`, call `run.finish(Status.SUCCEEDED, "goal reached")`.

### Level 3 — Senior Engineer
| Failure | What goes wrong | Fix |
|---|---|---|
| Crash mid-run | All work lost | Checkpoint every step; resume from the last checkpoint |
| **Resume repeats an action** | The service is restarted twice, the customer is charged twice | **Idempotent tools**: idempotency key = `tool_use.id`; skip calls already in `done_tool_calls` |
| Stuck loop | The same tool is called with the same input again and again | Detect repeats (hash of name + input) → STOP or ESCALATE |
| Silent end | Run ends with no recorded reason | Every end state carries a reason |
| Waiting forever for approval | The run hangs | Approval timeout → CANCELLED or ESCALATED |
| Resource leaks | Sandboxes and connections left open | Cleanup in `finally`, whatever the end state |

### Level 4 — Architect
- Long or approval-heavy runs need a **durable execution** layer: Azure Durable Functions, the LangGraph checkpointer, or a managed agent platform whose sessions keep state.
- **Version pinning:** each run records the agent version (prompt + tools + model). A new version must not change runs that are already in progress.
- **Operational lifecycle gates:** no deploy without passing evals (Domain 5); monitor in production (Domain 3); retire old versions on purpose.
- **Audit:** the lifecycle record (run_id, version, steps, end state, reason) is your compliance evidence.

### Level 5 — Certification Perspective
- Trap: "the run ends when the model stops talking". The developer defines **explicit** end states and records why each run ended.
- Trap: resuming without idempotency → **duplicate side effects**. Expect this in scenario questions.
- Trap: mixing up the **runtime** lifecycle (one run) with the **operational** lifecycle (deploy, version, retire).
- WAITING_FOR_HUMAN is a normal, designed state, not an error.
- A scenario that says "the agent crashed at step 7 and re-ran steps 1–7" points to two missing pieces: checkpointing and idempotent tools.

---

## Topic 3 — Agent vs Workflow (2026-12-08)
Status: Lesson delivered

### Level 1 — Beginner
- **Workflow = recipe.** The steps are written down in advance, in code. The LLM does work *inside* the steps.
- **Agent = chef.** The chef knows the goal, tastes the dish as it cooks, and decides the next step.
- One-line test: **who decides the next step?** Code → workflow. Model → agent.

### Level 2 — Developer: the 5 workflow patterns
| Pattern | How it works | Use when | Example |
|---|---|---|---|
| **Prompt chaining** | Step 1 output → step 2 input (with checks between steps) | The task splits into fixed sequential steps | Draft a policy → check its tone → translate it |
| **Routing** | Classify the input → send it to a specialist handler | Inputs fall into distinct types | Ticket → {network, access, hardware} handler |
| **Parallelization** | (a) *Sectioning*: independent parts run in parallel. (b) *Voting*: the same task run N times, results combined | Speed, or confidence through several opinions | (a) Review code for security and style at once. (b) 3 votes on "is this content unsafe?" |
| **Orchestrator–workers** | An LLM breaks the task into subtasks **at run time**, workers do them, results are merged | You can't know the subtasks in advance | Change N files for one feature request |
| **Evaluator–optimizer** | A generator writes, an evaluator critiques, repeat until it passes | There are clear quality criteria and iterating improves results | Write a KQL query → evaluator checks it → refine |

Routing example (code controls the path):

```python
import anthropic
client = anthropic.Anthropic()

HANDLERS = {
    "network":  lambda t: f"[network team] {t}",
    "access":   lambda t: f"[IAM team] {t}",
    "hardware": lambda t: f"[desk-side team] {t}",
}

def route(ticket: str) -> str:
    resp = client.messages.create(
        model="claude-opus-5-5", max_tokens=256,
        system="Classify the IT ticket. Reply with exactly one word: "
               "network, access, or hardware.",
        messages=[{"role": "user", "content": ticket}],
    )
    label = resp.content[-1].text.strip().lower()
    return HANDLERS.get(label, lambda t: f"[human triage] {t}")(ticket)  # safe fallback

print(route("VPN keeps dropping with error 809"))
```

The LLM only **classifies**. The **code** decides where the ticket goes, and unknown labels fall back to a human.

### Level 3 — Senior Engineer: the tradeoffs
| | Workflow | Agent |
|---|---|---|
| Predictability | High: same path every time | Low: the path varies |
| Cost and latency | Known and bounded | Varies, often higher |
| Testing | Test each step separately | Needs scenario evals |
| Debugging | Easy: you know which step failed | Hard: needs traces |
| Flexibility | Low: new cases need new code | High: handles new cases |
| Main failure mode | Breaks on unexpected input | Loops, drifts, takes wrong actions |

### Level 4 — Architect: the decision framework
Ask four questions. If the answer to **any** is "no", stay at a simpler level:
1. **Complexity:** are the steps hard to know in advance?
2. **Value:** does the outcome justify the extra cost and latency?
3. **Viability:** can the model do this kind of task well?
4. **Cost of error:** can mistakes be caught and undone (tests, review, rollback)?

The autonomy ladder: **single call → workflow (one of the 5 patterns) → agent → multi-agent.** Start at the bottom and climb only when you have evidence you need to.

### Level 5 — Certification Perspective
- Trap: **orchestrator–workers is a workflow pattern**, even though an LLM chooses the subtasks. The overall flow (split → work → merge) is fixed in code.
- Trap: evaluator–optimizer (a **separate** evaluator, a workflow pattern) vs Reflection (the agent critiques **itself**, Stage 2).
- Trap: parallelization has two forms. **Sectioning** = different parts at once. **Voting** = the same task several times.
- Trap: "more autonomy = better". The exam rewards **the simplest solution that works**.
- Keywords: "known steps", "compliance", "predictable", "auditable" → workflow. "Open-ended", "unknown number of steps", "investigate" → agent.

---

## Topic 4 — Agentic Systems (2026-12-08)
Status: Lesson delivered

### Level 1 — Beginner
- **Agentic system** is the umbrella term for any system where LLMs drive part of the work. Workflows **and** agents both count.
- Analogy: a hospital. Admission, billing and discharge follow fixed processes (workflow). The doctor's diagnosis adapts to each patient (agent). The hospital is the **system**, and it contains both.
- Real production systems are almost always **hybrid**.

### Level 2 — Developer: building a hybrid
Pattern: a **deterministic shell around an agentic core.**

```
[Intake: code] → [Route: workflow] → [Investigate: AGENT, bounded]
     → [Validate output: code + schema] → [Approve: human] → [Execute: code] → [Notify: code]
```

```python
def handle_incident(alert: dict):
    ticket = create_ticket(alert)                     # deterministic
    team = route(alert["summary"])                    # workflow (routing)

    finding = run_agent(                              # agentic core (Topic 1 loop)
        goal=f"Investigate root cause: {alert['summary']}",
        tools=[read_logs, query_metrics, search_kb],  # READ-ONLY tools only
        max_steps=8,
    )

    report = validate(finding, schema=RootCauseReport)   # check at the boundary
    if report is None:
        return escalate_to_human(ticket, "agent output invalid")

    if request_approval(team, report.proposed_fix):  # human gate
        apply_fix(report.proposed_fix)                # deterministic, audited
    notify(team, report)
```

The agent **investigates** and **proposes** a fix. Code and humans **decide** and **execute** it.

### Level 3 — Senior Engineer
- **Bound the agent node:** limited steps and budget, scoped tools, a timeout.
- **Validate at the boundary:** agent output must match a schema before deterministic code uses it.
- **Contain failures:** when the agent fails, fall back to a human or a simpler path. Never fail silently.
- **Observe the seams:** trace the handoffs between workflow and agent steps. That's where bugs hide.

### Level 4 — Architect: where autonomy belongs
Place autonomy using two dimensions:

| | Low blast radius | High blast radius |
|---|---|---|
| **High ambiguity** | ✅ Agent (investigate, research, draft) | ⚠️ Agent proposes → human approves → code executes |
| **Low ambiguity** | Workflow or plain code | Deterministic code with approvals |

- Blast radius = how much damage a wrong action causes (deleting production resources = high; reading logs = low).
- Put governance at the boundaries: identity, permissions, approval gates, audit logs.
- Build the system out of components: each workflow step and agent node can be versioned, tested and replaced separately.

### Level 5 — Certification Perspective
- Trap: "agentic system" ≠ "agent". The term covers workflows and agents together.
- The best exam answer is usually **hybrid**: deterministic control around irreversible actions, agents only where there is real ambiguity.
- Trap: letting agent output flow straight into production actions. The correct design validates it and adds an approval gate.
- Keywords: "the agent should not directly…", "regulated", "production change" → the agent proposes, then code or a human executes.

---

## Stage 1 Exercise
1. **(Topic 1)** Run the Topic 1 agent loop. Add a `restart_service` tool that needs human approval.
2. **(Topic 2)** Add `AgentRun` to that loop: checkpoint after every step, then kill the script at step 2 and resume it. Make sure `restart_service` does **not** run twice.
3. **(Topic 3)** Change the routing example: add a 4th category, `security`, and make a security ticket always go to a human.
4. **(Topic 4)** Draw (on paper or in text) a hybrid design for "a new critical CVE alert arrives". Mark which boxes are **code**, **workflow**, **agent** and **human**.

## Stage 1 Knowledge Check (answer in your own words)
1. What are the five parts of an agent? Who executes the tools?
2. Name the runtime lifecycle stages. Why do resumed runs need idempotent tools?
3. Name the 5 workflow patterns. Why is orchestrator–workers still a workflow?
4. What is the one-line test for agent vs workflow?
5. What is an agentic system? Where should autonomy go, and where shouldn't it?

## Stage 1 Mock Test Log
| Date | Score | Pass? | Weak topics |
|---|---|---|---|
| — | — | — | — |
