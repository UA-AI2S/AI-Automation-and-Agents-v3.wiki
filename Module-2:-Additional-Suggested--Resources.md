# 2.4 Additional Suggested Resources

This page complements the Module 2 lessons with reference notes and runnable code examples. It is optional, but it is the most direct bridge between the Chapter 1–3 concepts and the code you write in the Guided Lab and the Hands-On Project.

> [!NOTE]
> **Version note.** All code on this page uses LangChain 1.x and its `create_agent` function, which replaces the legacy `AgentExecutor`, `create_react_agent` and `create_tool_calling_agent` APIs. The examples were tested with `langchain` 1.4. If you find older tutorials that import `AgentExecutor` from `langchain.agents`, they will not run on current versions; see the migration table in Section 9.

<!--
**Contents**

1. Primary LLM agent reasoning paradigms
2. The ReAct loop
3. ReAct compared with Tree of Thoughts
4. The Belief–Desire–Intention (BDI) architecture
5. Functional components of a tool-calling agent in `create_agent`
6. Building a ReAct agent with `create_agent`
7. Reading the reasoning trace
8. Structured output, error handling, limits and memory
9. Migrating from `AgentExecutor` to `create_agent`
10. Further reading

---
-->

## 1. Primary LLM Agent Reasoning Paradigms

| Paradigm | Structure | Relative cost | Best suited for |
| :-- | :-- | :-- | :-- |
| **Chain-of-Thought (CoT)** | A single linear sequence of intermediate reasoning steps, using the model's learned (parametric) knowledge and information supplied in the prompt. CoT prompting itself does not call external tools. | Low: one generation per answer. | Arithmetic, symbolic and logical problems that benefit from step-by-step deduction and do not require retrieving new information during the task. |
| **ReAct (Reason + Act)** | A linear loop that interleaves reasoning (Thought) with tool use (Action) and the tool's result (Observation), repeated until the model can answer. | Moderate: one model call per loop iteration. | Multi-hop questions and workflows that need live or external information and adapt as results arrive. |
| **Tree of Thoughts (ToT)** | Generates several candidate reasoning steps at each stage, evaluates them (with a heuristic or the model itself), and searches the resulting tree with breadth-first or depth-first search, including backtracking. | High: many generations and evaluations per problem. | Problems with a large solution space, where intermediate steps can be evaluated and early mistakes are costly. |
| **Language Agent Tree Search (LATS)** | Uses Monte Carlo Tree Search (MCTS) to explore alternative reasoning and action paths. After an unsuccessful attempt, the model can reflect on what to try next. Each node represents the task input and the reasoning, actions and observations along a path so far. The search uses both model evaluations and feedback from the environment to guide exploration. | High: many model and tool calls per task, plus state management for the tree. | Tasks such as coding or web navigation where exploring alternatives and checking feedback can justify the extra cost and time. |

Cost labels are a rough guide for the basic approaches shown, not a fixed ranking. Actual cost depends on the model, tokens processed and generated, search settings and tools used.

Together, these paradigms show how linear reasoning can be extended with tool use, branching search, or both. The Chapter 1 lesson develops this progression, and the Chapter 5 lesson explains how to choose among them.

---

## 2. The ReAct Loop

ReAct (Yao et al., 2023) runs a repeated cycle of three phases:

* **Thought.** The model reviews the conversation so far, identifies what information is missing, and decides on the next step.
* **Action.** The model selects a tool and specifies its arguments.
* **Observation.** The tool runs and returns a result, which is added to the agent's context.

After each Observation, the model decides whether it has enough information. If it does, the loop ends and the agent produces its **final answer**. If not, the cycle repeats with a new Thought. A configured step limit can also end the run. If the agent hits that limit, check whether it actually finished the task.

> [!TIP]
> **One loop, three sets of names.** The ReAct paper uses Thought / Action / Observation. Some lessons shorten these to Thought / Act / Observe. In `create_agent`, an assistant message can include a written reasoning step (Thought) and a *tool call* (Action). A *tool message* contains the tool's result (Observation). A tool call may appear without a written Thought. Section 7 shows how to read these messages.

---

## 3. ReAct Compared with Tree of Thoughts

The main difference is how each paradigm explores solutions.

* **ReAct** follows one path. The agent thinks, acts, observes the result and continues. This pattern is useful in production when the next action depends on what a tool returns.
* **Tree of Thoughts** explores several paths. It branches into alternative reasoning steps, scores each branch and pursues the most promising ones, backtracking when a branch fails. The branches can be explored one at a time.

**The trade-off.** Basic ReAct avoids the extra work of searching multiple branches. It can revise its plan after tool results, but an early wrong assumption may still carry through to the final answer. ToT evaluates alternative reasoning paths and can backtrack, but a single problem may take dozens of model calls. The number depends on how many branches the search explores and how far it follows them.

LATS combines branching search with tool use and self-reflection. It uses both model evaluations and feedback from the environment to guide the search. These steps add work. Actual cost and response time depend on the task, model, number of steps, search settings and tools used.

---

## 4. The Belief–Desire–Intention (BDI) Architecture

The BDI architecture is a classic model from agent research that describes an agent's decision-making in terms of three mental states:

* **Beliefs.** Information the agent treats as true about its environment, such as a retrieved record showing that a task is in progress. This information may be incomplete or wrong.
* **Desires.** Outcomes the agent would like to achieve, such as giving the user an accurate task-status report. The user's request and system prompt can supply objectives, but the agent may have several objectives that cannot all be met.
* **Intentions.** The specific plans and action sequences the agent commits to carrying out to pursue its objectives. For example, checking the task's current status with a tool before reporting back.

BDI is useful as a lens for analyzing modern agents. In `create_agent`, the message history (Section 5) records the conversation, including tool calls and results. Information in that history, the prompt and the model's learned knowledge can inform its beliefs. The user's request and system prompt can supply objectives (desires). Selected tool calls can express steps in a committed plan (intentions). These examples use BDI vocabulary; they do not establish that the agent implements a formal BDI architecture.

---

## 5. Functional Components of a Tool-Calling Agent in `create_agent`

A tool-calling agent can be described by four functional components. The table shows how each one is realized in `create_agent`.

| Component | Role | In `create_agent` |
| :-- | :-- | :-- |
| **Model (LLM backbone)** | Interprets the request, reasons, and decides which tool to call or when to answer. | The `model` argument: a chat model instance or a provider string such as `"openai:gpt-4o-mini"`. The model must support tool calling. |
| **Tool registry** | The set of available tools, each with a name, a description and an argument schema that tell the model what it can do. | The `tools` argument: functions decorated with `@tool`, `BaseTool` objects, or tool schemas. The docstring becomes the tool description. |
| **Tool executor** | Runs the tool the model selected, with the arguments the model generated, and returns the result. | Built in. The agent's tool node executes each tool call and adds the result to the conversation as a `ToolMessage`. |
| **Memory** | Keeps track of the conversation, tool calls and observations so the model has context at each step. | The agent's **state** includes a `messages` list that provides short-term memory within a run. A `checkpointer` saves that state so later invocations with the same conversation identifier (`thread_id`) can continue the conversation (Section 8.3). |

**Information flow during one task**

1. The user's message, together with the system prompt and any earlier messages in the state, is sent to the model.
2. The model reads the available tool descriptions and either answers directly or returns one or more **tool calls**: structured requests containing a tool name and arguments.
3. The tool executor runs each requested tool and appends the result to the state as a tool message.
4. The updated message list is sent back to the model, which evaluates the new information.
5. The loop repeats until the model returns a message with no tool calls. That message is the final answer.

Because the model returns tool calls as structured data rather than as text, `create_agent` does not need a separate output parser to turn the model's text into a tool call, and there is no `agent_scratchpad` placeholder in the prompt. The message list itself is the scratchpad.

---

## 6. Building a ReAct Agent with `create_agent`

The example below builds a project-assistant agent with two tools. Both use fixed sample data: `get_task_status` looks up a sample task, while `search_docs` returns the same passage for every query.

Notice how much of the specification work is in the tool docstrings. Chapter 2's five-question discipline covers:

1. What the tool does.
2. When to use it and when not to.
3. Its arguments.
4. Its output.
5. Its error states.

The task tool documents `NOT_FOUND` for a missing task. The simplified search example does not demonstrate a failed search. Section 8.2 introduces tool-error handling.

```python
# pip install -U langchain langchain-openai
from langchain.agents import create_agent
from langchain.tools import tool

@tool
def get_task_status(task_id: str) -> str:
    """Look up the current status of a project task.

    Use this tool when the user asks about the progress, owner, or due date
    of a specific task. Do not use it for questions about documentation.

    Args:
        task_id: The task identifier, for example "task1".

    Returns:
        A one-line status string, or "NOT_FOUND" if the task does not exist.
    """
    statuses = {"task1": "In progress (owner: Ana, due Oct 15)"}
    return statuses.get(task_id, "NOT_FOUND")

@tool
def search_docs(query: str) -> str:
    """Simulate a search of the project documentation using a fixed sample passage.

    Use this tool for questions about procedures, definitions, or policies.
    Do not use it to check the status of a task.

    Args:
        query: A short plain-English search phrase (3-10 words).

    Returns:
        The same one-line sample passage for every query. This example
        does not search a document collection.
    """
    return "Tasks move from 'In progress' to 'Review' when the owner opens a pull request."

agent = create_agent(
    model="openai:gpt-4o-mini",          # any chat model that supports tool calling
    tools=[get_task_status, search_docs],
    system_prompt=(
        "You are a project assistant. Use the tools to answer questions about "
        "project tasks and documentation. If a tool returns NOT_FOUND, say so; "
        "do not guess."
    ),
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "What's the status of task1?"}]}
)
print(result["messages"][-1].content)
```

**What changed from the legacy approach**

* There is no separate executor object. `create_agent` returns a runnable agent that contains the loop.
* The system prompt is a plain string passed as `system_prompt`. There is no prompt template with `{input}` and `{agent_scratchpad}` placeholders.
* The agent's input and output are a dictionary with a `messages` list, not `{"input": ...}` and `{"output": ...}`. The final answer is the last message.

To use a local Ollama model instead of OpenAI, without paying for a model API:

1. Install `langchain-ollama` in the Python environment running this example.
2. Install and start Ollama on the computer that will run the model. In that computer's terminal, run `ollama pull llama3.2` to download the model.
3. Add `from langchain_ollama import ChatOllama` to the imports above.
4. In `create_agent`, replace `model="openai:gpt-4o-mini"` with `model=ChatOllama(model="llama3.2")`.

Choose a model that supports tool calling. If you use a different model, download it and use the same name in `ChatOllama`.

The model setting above assumes Python and Ollama run on the same computer. If Python runs in hosted Colab while Ollama runs on your computer, Colab needs network access to your Ollama server. Also set `ChatOllama`'s `base_url` to that server's reachable address.

---

## 7. Reading the Reasoning Trace

In the legacy `AgentExecutor`, `verbose=True` printed intermediate execution logs. With `create_agent`, inspect `result["messages"]` to follow the user's request, model responses, tool calls and tool results. The code below adds familiar ReAct labels: `ACTION` includes the tool name and its arguments (Action Input), `OBSERVATION` shows the tool result, and `FINAL` shows the final answer.

Here, `THOUGHT` labels model content returned alongside a tool call. That content may include a written reasoning step. A tool call can also appear without it. These messages help you diagnose failures, but they do not guarantee a complete or faithful record of the model's internal reasoning.

```python
for msg in result["messages"]:
    if msg.type == "human":
        print(f"USER:        {msg.content}")
    elif msg.type == "ai" and msg.tool_calls:
        if msg.content:                                  # optional model content
            print(f"THOUGHT:     {msg.content}")
        for call in msg.tool_calls:
            print(f"ACTION:      {call['name']}({call['args']})")
    elif msg.type == "tool":
        print(f"OBSERVATION: {msg.content}")
    elif msg.type == "ai":
        print(f"FINAL:       {msg.content}")
```

Illustrative output with a written Thought (actual output may differ):

```text
USER:        What's the status of task1?
THOUGHT:     I need the status of task1, so I'll check the task tracker.
ACTION:      get_task_status({'task_id': 'task1'})
OBSERVATION: In progress (owner: Ana, due Oct 15)
FINAL:       task1 is in progress, owned by Ana and due October 15.
```

To watch the loop as it runs, stream the agent's updates. In the code below, `node` identifies which part of the agent produced each update:

- `model`: tool calls (Actions), any accompanying written Thought, or the final answer.
- `tools`: tool results (Observations).

```python
for step in agent.stream(
    {"messages": [{"role": "user", "content": "What's the status of task1?"}]},
    stream_mode="updates",
):
    for node, update in step.items():
        if update is None:
            continue
        for message in update.get("messages", []):
            print(f"Source: {node}")
            message.pretty_print()
```

> [!IMPORTANT]
> **The Thought may be empty.** With native tool calling, many models return a tool call without any accompanying reasoning text. For Chapter 3 trace analysis, you can ask for a written Thought by adding this sentence to the system prompt in Section 6.
>
> *"Before each tool call, state in one sentence what you need and why."*
>
> Check the tool name and its arguments against the user’s request. If the model includes a written Thought, check whether the tool call also matches what the model said it needed.
>
> In production, a tracing tool such as LangSmith can show what each model or tool call received, what it returned, and how long it took. LangSmith can also estimate model costs from token counts and pricing.

When a run goes wrong, use its trace to check for the five failure classes from Chapter 3:

- **Faulty reasoning:** If a written Thought is available, check its assumptions and whether its conclusion follows from the evidence.
- **Incorrect tool selection:** Check the tool call’s `name` to see whether the agent chose a tool suited to the task at that step.
- **Malformed tool call:** If the agent chose the right tool, check its `args` for missing arguments, wrong or invented values, and formatting errors.
- **Observation misinterpretation:** Compare the tool’s result with the assistant’s next message to see whether the assistant misread it.
- **Loop failure:** Look for repeated calls that make no progress, or a final answer given before the agent had enough information.

---

## 8. Structured Output, Error Handling, Limits and Memory

### 8.1 Structured output

The project assistant can return a task report alongside its message history. The Pydantic model `TaskReport` defines the report’s format. It requires a task ID, the status from the tracker, and a confidence rating of `Low`, `Medium`, or `High` for how current that status is.

In the example, `ToolStrategy(TaskReport)` gives the model a tool for submitting its final report. By default, if the report fails the format check, LangChain asks the model to correct it. The last line prints the validated report from `result["structured_response"]`.

You can also use `ProviderStrategy` if the provider supports structured output directly. To let LangChain choose the strategy, pass `response_format=TaskReport`.

```python
from typing import Literal
from pydantic import BaseModel, Field
from langchain.agents.structured_output import ToolStrategy

class TaskReport(BaseModel):
    """Structured answer about a project task."""
    task_id: str = Field(description="The task identifier that was looked up")
    status: str = Field(description="Current status as reported by the tracker")
    confidence: Literal["Low", "Medium", "High"] = Field(
        description="Confidence that the status is current"
    )

agent = create_agent(
    model="openai:gpt-4o-mini",
    tools=[get_task_status, search_docs],
    system_prompt="You are a project assistant.",
    response_format=ToolStrategy(TaskReport),
)

result = agent.invoke({"messages": [{"role": "user", "content": "Status of task1?"}]})
print(result["structured_response"])
# task_id='task1' status='In progress' confidence='High'
```

Requiring a confidence rating is one example of what Chapter 4 calls *output format constraints*. If you ask for the rating only in the system prompt, the model may leave it out. Here, `response_format` tells LangChain to check the report against `TaskReport`, so a report missing the rating fails validation.

### 8.2 Error handling and loop limits

**Middleware** is code that can monitor the agent’s model and tool calls or change what happens during a call. For example, it can log a call, retry it, stop the run, or pause for human approval.

In the example below, a custom wrapper runs the tool and catches errors. If the model calls `divide` with zero as the divisor, the wrapper returns a structured error message (`ToolMessage`) to the model. The message names the tool, describes the error, and suggests checking the arguments. Two built-in limits allow up to five tool calls and up to ten model calls per run.

```python
import json
from langchain.agents.middleware import (
    wrap_tool_call, ToolCallLimitMiddleware, ModelCallLimitMiddleware,
)
from langchain_core.messages import ToolMessage

@wrap_tool_call
def structured_tool_errors(request, handler):
    """Return a structured error to the agent instead of a raw traceback."""
    try:
        return handler(request)
    except Exception as e:
        return ToolMessage(
            content=json.dumps({
                "status": "error",
                "tool": request.tool_call["name"],
                "message": str(e),
                "recommendation": "Check the arguments or try a different tool.",
            }),
            tool_call_id=request.tool_call["id"],
        )

@tool
def divide(a: float, b: float) -> float:
    """Divide a by b. Use for arithmetic only. Raises an error if b is 0."""
    return a / b

agent = create_agent(
    model="openai:gpt-4o-mini",
    tools=[divide],
    middleware=[
        structured_tool_errors,
        ToolCallLimitMiddleware(run_limit=5),     # at most 5 tool calls per run
        ModelCallLimitMiddleware(run_limit=10),   # at most 10 model calls per run
    ],
)

result = agent.invoke(
    {"messages": [{"role": "user", "content": "What is 1/0?"}]},
    config={"recursion_limit": 25},               # hard stop on total graph steps
)
```

In this example, the tool limiter blocks a sixth tool call and returns an error message to the model, and the model can still respond. If the run needs an eleventh model call, the model limiter ends the run.

The older `AgentExecutor` used `max_iterations` to limit its loop. Here, `recursion_limit=25` sets a limit on steps across the whole graph. In a simple loop, a model step followed by a tool step uses two steps. Allow extra steps for middleware and the final response. If the graph exceeds its limit, LangGraph raises `GraphRecursionError`.

These limits prevent the agent from repeating steps indefinitely, addressing *loop failure* in Chapter 3. The wrapper tells the model what went wrong when a tool fails, addressing the *undocumented error* problem in Chapter 2.

### 8.3 Memory across turns

By default, each `invoke` call starts with only the messages you pass in. To let the agent remember earlier turns of a conversation, add a **checkpointer** and identify the conversation with a `thread_id`:

```python
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent(
    model="openai:gpt-4o-mini",
    tools=[get_task_status, search_docs],
    checkpointer=InMemorySaver(),
)

config = {"configurable": {"thread_id": "session-1"}}
agent.invoke({"messages": [{"role": "user", "content": "My name is Maria."}]}, config=config)
result = agent.invoke({"messages": [{"role": "user", "content": "What is my name?"}]}, config=config)
print(result["messages"][-1].content)   # the agent can answer from the earlier turn
```

`InMemorySaver` keeps memory only while the program runs. Production systems use a database-backed checkpointer. Longer-term memory and retrieval are covered in Module 3.

---

## 9. Migrating from `AgentExecutor` to `create_agent`

Use this table when you meet legacy code in tutorials, videos, or older notebooks.

| Legacy (`AgentExecutor`) | Current (`create_agent`) |
| :-- | :-- |
| `from langchain.agents import AgentExecutor, create_tool_calling_agent` (or `create_react_agent`) | `from langchain.agents import create_agent` |
| Two steps: build an agent, then wrap it in `AgentExecutor(agent=..., tools=...)` | One step: `agent = create_agent(model=..., tools=...)` |
| `PromptTemplate` or `ChatPromptTemplate` with `{input}` and `{agent_scratchpad}` | `system_prompt="..."`; the message list replaces the scratchpad |
| `Tool(name=..., func=..., description=...)` from `langchain.tools` | `@tool` decorator with a docstring, from `langchain.tools` |
| Text output parsed for `Action:` / `Action Input:` | Native tool calls returned by the model as structured data |
| `executor.invoke({"input": "..."})` → `result["output"]` | `agent.invoke({"messages": [...]})` → `result["messages"][-1].content` |
| `verbose=True` | Inspect or `stream` the message list; use tracing tools such as LangSmith |
| `max_iterations=5` | `config={"recursion_limit": ...}` and/or call-limit middleware |
| `handle_parsing_errors=True` | Usually unnecessary with native tool calls; handle tool errors with `wrap_tool_call` middleware |
| `memory=ConversationBufferMemory(...)` | `checkpointer=InMemorySaver()` plus a `thread_id` |
| Output format requested in the prompt | `response_format=` with a Pydantic schema |

If you must run legacy code unchanged, the old classes are available in the separate `langchain-classic` package. New work in this course should use `create_agent`.

---

## 10. Further Reading

* LangChain Documentation — [Agents](https://docs.langchain.com/oss/python/langchain/agents): the main guide to `create_agent`.
* LangChain Documentation — [`create_agent` API reference](https://reference.langchain.com/python/langchain/agents/factory/create_agent).
* LangChain Documentation — [Tools](https://docs.langchain.com/oss/python/langchain/tools).
* LangChain Documentation — [Middleware overview](https://docs.langchain.com/oss/python/langchain/middleware/overview) and [built-in middleware](https://docs.langchain.com/oss/python/langchain/middleware/built-in).
* LangChain Documentation — [Structured output](https://docs.langchain.com/oss/python/langchain/structured-output).
* LangChain Documentation — [Short-term memory](https://docs.langchain.com/oss/python/langchain/short-term-memory).
* LangChain Documentation — [Streaming](https://docs.langchain.com/oss/python/langchain/streaming).
* LangChain Documentation — [LangChain v1 migration guide](https://docs.langchain.com/oss/python/migrate/langchain-v1).
* Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2023). [ReAct: Synergizing reasoning and acting in language models](https://arxiv.org/pdf/2210.03629). *International Conference on Learning Representations (ICLR 2023).*
* Rao, A. S., & Georgeff, M. P. (1995). [BDI agents: From theory to practice](https://cdn.aaai.org/ICMAS/1995/ICMAS95-042.pdf). *Proceedings of the First International Conference on Multi-Agent Systems (ICMAS-95)*, 312–319.
* Rao, A. S. (1996, January). [AgentSpeak (L): BDI agents speak out in a logical computable language. In European workshop on modelling autonomous agents in a multi-agent world](https://link.springer.com/chapter/10.1007/BFb0031845) (pp. 42-55). Berlin, Heidelberg: Springer Berlin Heidelberg.
***

Created: 05/09/2026 (C. Lizárraga) <br>
Updated: 09/30/2026 (C. Lizárraga)
