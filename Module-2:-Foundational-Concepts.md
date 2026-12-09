<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Architects-Guide-to-Agents.png" width=900 alt="Four reasoning approaches, tool descriptions, diagnostic traces and production trade-offs."></p>

The poster shows four approaches to the same design choice. Its dollar signs suggest how much work each approach can take. The best fit depends on the task.

<details>
<summary>Read the illustrated guide as text</summary>

A curved arrow connects a single reasoning path to a search with several branches. Read it from left to right:

- **Chain-of-Thought (CoT).** Two thought bubbles lead to a light bulb. The model works through one line of reasoning using what it learned during training and what the prompt supplies.
- **ReAct.** Follow the loop: Thought -> Act -> Observe -> Thought. A tool returns a result. The model can use it to change its next action. Modern production agents use this pattern.
- **Tree of Thoughts (ToT).** Thought bubbles branch toward a target. A red X marks a path the search drops (pruning). A curved arrow returns to an earlier step to try another path (backtracking). That helps when a wrong early choice would take substantial work to undo.
- **Language Agent Tree Search (LATS).** Database, web and API icons feed information into a branching search. The system uses model evaluations and available tool results to choose paths. After an unsuccessful attempt, the model can reflect on what to try next.

The **handshake** represents a tool description. It tells the model what the tool does, when to request it, what inputs it accepts and what results or errors to expect. Good descriptions reduce tool-call mistakes. The executor still needs to check the inputs.

The **magnifying glass** represents a trace. A final answer may hide a wrong tool choice or a misread result. Inspect the recorded steps, calls and results to locate the problem. Generated reasoning text alone cannot establish how the model reached an answer.

The **scales** weigh operating cost and response time against accuracy and transparency. One reasoning path usually takes less work than repeated calls or a branching search. Measure the trade-offs on your task and meet any transparency requirements that apply.

</details>

# 2. Foundational Concepts

Now that we know what agents are, we move on to the next question: how do modern LLM-based agents
actually reason and act? 

The Module 2 readings introduce five interconnected frameworks that
form the technical and analytical vocabulary of contemporary LLM-based agent design.
These frameworks address:
+ How agents reason (Chain-of-Thought, ReAct, Tree of Thoughts, LATS)
+ How they act through tools (`create_agent` architecture)
+ How their reasoning can be interpreted and critiqued (trace analysis)
+ How their behavior can be shaped through language (prompt engineering)
+ How competing architectural choices are evaluated for production deployment (trade-off assessment)

## a. Chapter 1: The Four Agent Reasoning Paradigms

### i. Chapter 1 Lesson (~18 min)

The four reasoning paradigms address different needs. Chain-of-Thought produces intermediate reasoning steps. ReAct combines reasoning with actions and their results. Tree of Thoughts explores alternative reasoning paths, while LATS combines tree search with actions and feedback. Compare these features with the task’s needs; the more complex approach is not always the better fit.

**Paradigm 1: Chain-of-Thought Prompting (Wei et al., 2022)**

Wei et al. (2022) studied Chain-of-Thought prompting: showing models examples with intermediate reasoning steps before the answer. They found substantial gains on complex tasks involving arithmetic, commonsense reasoning and symbolic manipulation. In their arithmetic experiments, the largest gains generally appeared in larger models. Some smaller models also improved on particular tasks. The authors described this pattern as an emergent capability. Their results do not establish one size threshold for every model or task. Test whether the approach improves the answers you need.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Chain-of-Thought.png" width=800 alt="Chain-of-Thought prompting, worked examples, strengths and limits."></p>

<details>
<summary>Read the Chain-of-Thought figure as text</summary>

| Feature | What it means in practice |
|---|---|
| Core mechanism | Generate intermediate reasoning steps along one path before giving an answer. The model can use its learned knowledge and information supplied in the prompt. |
| Prompting approach | **Few-shot:** show a few worked examples with the steps and the answer. **Zero-shot:** ask for the steps without giving a worked example. |
| Strength | Intermediate steps can improve results on multi-step arithmetic, commonsense and symbolic reasoning tasks. Following one chain often takes less work than searching several paths. |
| Limitation | Basic CoT has no built-in search-tree backtracking. An early error can carry forward into later steps. |
| When to use it | Consider it for a problem with a checkable answer, such as a calculation. Check the answer even if the steps sound convincing. |

</details>

**Paradigm 2: ReAct - Synergizing Reasoning and Acting (Yao et al., 2022)**

CoT prompting asks the model to work through intermediate steps using its learned knowledge and the information supplied in the prompt. By itself, it does not run tools. ReAct (Yao et al., 2022) adds a loop: the model reasons about what to do (Thought), requests an action (Action), and receives the result from the tool or environment (Observation). That result informs the next step.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/ReAct-Phase.png" width=800 alt="Thought, Act and Observe in a classic ReAct trace."></p>

<details>
<summary>Read the three phases as text</summary>

| Phase | What happens |
|---|---|
| Thought | The model describes what it knows, what it still needs and what to try next. No tool runs during this step. |
| Act | The model requests a tool and supplies its arguments. For example, a search needs a query and a calculator needs an expression. |
| Observe | The tool or environment returns a result. It becomes input for the next Thought, so the agent can act again or give a final answer. |

</details>


> #### Why this matters
>
> ReAct-style reasoning and tool-use loops are used in modern production agents, including those built with LangChain. Reading and diagnosing a ReAct trace is a core skill in Module 2. You will learn to identify faulty reasoning (Thought), an incorrect action (Act), or a misinterpreted result (Observe).

**Paradigm 3: Tree of Thoughts (Yao et al., 2023)**

A ReAct agent can change its next action after receiving feedback, but the basic loop does not keep a tree of alternative paths. Tree of Thoughts (ToT; Yao et al., 2023) adds that search structure. Each node records a partial solution. The system compares candidate next steps using a scoring rule, called a heuristic, or a model-generated assessment. It can return to an earlier node and explore another branch; this is backtracking.

>[!NOTE]
> **When Tree of Thoughts is Justified**<br>
> Exploring and evaluating several branches usually requires more model work than following one path. Inference cost is the cost of running the model. Latency is the time it takes to respond. The number of candidate next steps from a partial solution is the *branching factor*. Exploring more candidates or searching more deeply usually takes more model work.
>
> Consider ToT when: (1) there are several plausible solution paths; (2) you can assess partial solutions before the task is complete; (3) backtracking is valuable because committing early to a wrong path could require substantial work to be discarded or repeated; and (4) the extra model calls and response time fit the task’s budget.
>
> Possible applications include planning, proof construction and creative tasks with several constraints. These are selection guidelines, not a guarantee that ToT will outperform a simpler approach.

**Paradigm 4: Language Agent Tree Search (Zhou et al., 2023)**

Zhou et al. (2023) proposed LATS (Language Agent Tree Search) to combine tree search with reasoning, actions and feedback. Each node records a state: the task and the action and observation history so far. Available tool results help assess candidate paths alongside the model’s own evaluations. After an unsuccessful attempt, the model can generate a self-reflection: an account of what went wrong to inform later attempts. This combines the search emphasis of ToT with the action-and-feedback loop of ReAct.
LATS can be useful for difficult tasks that benefit from exploring alternative reasoning and action paths. Exploring more branches can add model calls, state-management work and evaluation steps. Before using LATS in production, compare its answer quality, cost and response time with a simpler approach on representative tasks.

**The Four-Paradigm Comparison Attributes**

Use the seven attributes in this figure to compare architectures for a particular task:

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Four-Paradigm-Comparison-Attrbutes.png" width=800 alt="Seven attributes for comparing CoT, ReAct, ToT and LATS."></p>

Read the ratings as rough guides. For example, a tool result can help a ReAct agent check a claim, but the agent can still misread the result.

<details>
<summary>Read the seven-attribute comparison as a table</summary>

| Attribute | Chain-of-Thought | ReAct | Tree of Thoughts | LATS |
|---|---|---|---|---|
| Reasoning structure | One chain of intermediate steps | One sequence of reasoning, actions and results | A tree of candidate reasoning paths | A tree of candidate reasoning and action paths |
| Tool use | None in basic CoT. The prompt can supply facts. | Requests tools and receives observations | Basic ToT evaluates candidates without external tools | Uses available tool results to help evaluate paths |
| Backtracking | No search tree. An early error can carry forward. | Can change the next action after feedback. The basic loop has no search tree. | Can return to an earlier node | Can revisit a node and explore a different action |
| Computational cost | Usually low for one path | Often moderate. Each additional call adds work. | Often high. Wider or deeper searches evaluate more candidates. | Often high. Multiple branches may require both model and tool calls. |
| Best problem type | Checkable, multi-step reasoning with enough information in the prompt | Tasks that need outside information and a next step based on the result | Problems with several plausible paths and a way to assess partial solutions | Complex planning that benefits from outside information during the search |
| Hallucination risk | No built-in external check on factual claims | Observations can ground an answer, but the agent may misread them | An internal evaluation can favor a path with a false claim | Tool feedback can help, but bad results or model judgments can mislead the search |
| Interpretability | One chain to read | Calls and results can be checked in order | A reviewer may need to compare several branches | A reviewer may need both the branch history and the tool evidence |

A readable trace helps a reviewer inspect the recorded steps. It cannot guarantee a faithful explanation of the model’s internal reasoning. Review effort also depends on the task and how the trace is presented.

</details>


### ii. Learning Resources
* Wei, J., Wang, X., Schuurmans, D., Bosma, M., Xia, F., Chi, E., ... & Zhou, D. (2022). [Chain-of-thought prompting elicits reasoning in large language models](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf). Advances in neural information processing systems, 35, 24824-24837.
* Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2022). [ReAct: Synergizing reasoning and acting in language models](https://arxiv.org/pdf/2210.03629). arXiv preprint arXiv:2210.03629.
* Yao, S., Yu, D., Zhao, J., Shafran, I., Griffiths, T., Cao, Y., & Narasimhan, K. (2023). [Tree of thoughts: Deliberate problem solving with large language models](https://proceedings.neurips.cc/paper_files/paper/2023/file/271db9922b8d1f4dd7aaef84ed5ac703-Paper-Conference.pdf). Advances in neural information processing systems, 36, 11809-11822.
* Zhou, A., Yan, K., Shlapentokh-Rothman, M., Wang, H., & Wang, Y. X. (2023). [Language agent tree search unifies reasoning acting and planning in language models](https://arxiv.org/pdf/2310.04406). arXiv preprint arXiv:2310.04406

**Reading 1 — Chain of Thought Prompting [~ 10 min]**
* Wei, J. et al. (2022). [Chain-of-thought prompting elicits reasoning in large language
models](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf). NeurIPS 2022. 
  * Read the abstract, Section 2, Figure 1 and the arithmetic results in Section 3.2. Section 3.1 (experimental setup) is optional. For the guide’s comparison, skim Sections 4 and 5 and use the results in Figures 4, 7 and 8.
  * Extract: What is a reasoning trace in the CoT sense? What does CoT add to standard few-shot prompting? In Section 3.2, how do the reported benefits differ between more complex, multi-step problems and simpler problems? Use one comparison from the paper and explain how intermediate steps could help with that task.

**Reading 2 — ReAct: Reason + Act [~ 12 min]**
* Yao, S. et al. (2022). [ReAct: Synergizing reasoning and acting in language models](https://arxiv.org/pdf/2210.03629).
ICLR 2023. 
   * Read: Sections 1 and 2 (Introduction + ReAct: Synergizing Reasoning and Acting). 
   * Extract: How does ReAct differ structurally from CoT? What is the Thought/Action/Observation cycle? How does the question-answering example in Figure 1 finish? Section 3.1 describes its actions in more detail.


[Chapter 1 reading guide](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-1-reading-guide-reasoning-paradigms)

### iii. [Chapter 1 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-1-quiz-reasoning-paradigms)


## b. Chapter 2: Tool Integration Architecture

### i. Chapter 2 Lesson (~14 min)

Tools connect an LLM-based agent to external systems. The LLM selects tools, and the surrounding software executes the tool calls. Without tools, the model can use what it learned during training and information supplied in its input, but it cannot access external systems on its own.

An agent with tools can retrieve live information, execute code, write to databases, send communications, and interact with APIs. However, tool integration also introduces failures in tool selection, inputs, execution and interpretation of results. Diagnosing these failures requires checking tool calls and results as well as the model’s reasoning.

**The `create_agent` Factory (LangChain)**

LangChain’s `create_agent` is the recommended function for building new agents, including ReAct agents that use multiple tools. It is a factory function: it takes configuration values, called parameters, and returns a compiled agent ready to run. LangGraph manages the execution steps and state: the information carried between steps.

The practical lab uses `create_agent`. This lesson focuses on five `create_agent` parameters:

* **`model`** — a chat model instance (e.g., `ChatOpenAI`, `ChatAnthropic`) or a model identifier string. This is the LLM backbone that drives all reasoning steps.
* **`tools`** — the tools available to the agent. These can be `BaseTool` objects (LangChain tool objects), callables (such as Python functions), or dictionaries that specify supported provider tools. Together, they form the agent’s tool registry. The model uses tool descriptions to choose which tool to request when generating a response.
* **`system_prompt`** — optional instructions supplied as a text string or a `SystemMessage` (LangChain’s message type for system instructions). They are included when the agent calls the model and define its role, requested output format, and ethical boundaries. These instructions guide the model; enforcing limits on its actions also requires permissions and checks in the surrounding software.
* **`middleware`** — an optional list of `AgentMiddleware` objects that monitor or control how the agent runs. They can record model and tool calls for observability, tracing, and logging in production. They can also change behavior, for example by updating prompts, retrying failed calls, or limiting tool use.
* **`response_format`** — an optional schema or structured-output strategy for the final response. A schema defines expected fields and data types, such as a text summary and a numeric cost. The schema may use a Pydantic model, another supported Python type, or a JSON Schema dictionary wrapped in a strategy such as `ToolStrategy`. LangChain can use the provider’s structured-output support or tool calling to produce a result stored in `structured_response`. A valid structure does not guarantee correct content.

The agent follows this loop:

Call the model -> run any requested tools -> return their results to the model -> repeat or finish.

In a typical tool-calling run, the loop finishes when the model returns a final response without requesting another tool. The written Thought and Action labels in classic ReAct examples need not appear in this trace.

LangGraph manages the agent’s state, the loop and tool dispatch. With the appropriate setup, it supports checkpointing (saving state so a run can resume), streaming (showing output as it arrives) and multi-agent orchestration (coordinating agents).

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/create_agent_Architecture.png" width=800 alt="Five parts of a tool-calling agent built with create_agent."></p>

<details>
<summary>Read the architecture figure as text</summary>

| Part shown | What it does |
|---|---|
| Model (labeled “Agent (the LLM)” in the figure) | Chooses whether to answer or request a tool. The full agent also includes the software that carries out the request. |
| Tool descriptions | Give each tool’s purpose and accepted arguments. Clear descriptions help the model choose. Reliability also depends on the model, the context and input checks. |
| Tool executor | Dispatches the request to the named tool. Its result returns to the conversation as a tool message. Check required arguments before performing the action. |
| Message state | Keeps the messages available at the next step, including earlier calls and results. The model also receives its configured system instructions. |
| Middleware and conditional routing | Routing determines whether to run tools, call the model again or finish. Middleware can monitor a step or enforce a limit on calls. |

</details>

**Tool Description Design - The Specification Discipline**

Tool descriptions are the contract between the agent and the tool ecosystem. An effective tool
description answers five questions precisely:
* **What does this tool do?** State the tool's function in one sentence using active verbs and
concrete output types. Example: 'Searches the web and returns the top-5 result snippets for a
given query string.'
* **When should the agent use it?** State when the tool is useful and when the agent should avoid it. For example, web search can find a published formula, while a calculator can evaluate it. Setting that boundary can help the agent choose the right tool.
* **What arguments does it require?** List every argument with its type, format, and any constraints. Unclear specifications can lead to hallucinated (invented) values or formatting errors, including in structured inputs such as JSON objects. For example, a date argument might require `YYYY-MM-DD`, not “next Tuesday.”
* **What does the output look like?** Describe the output format so the agent can parse it
correctly. If the tool returns JSON, describe the schema. If it returns plain text, describe its
structure.
* **What errors can it produce?** List the error states the tool may return and what the agent should do for each one. Without this guidance, the agent may mistake an error response for valid task data and continue without recognizing the failure.

>[!NOTE]
> **THE HETEROGENEOUS TOOL ECOSYSTEM** <br>
> A production agent can use a **heterogeneous tool set**, meaning a mix of different tool types. Examples include:
>
> - Web search retrieves live information.
> - A Python REPL (interactive Python interpreter) executes code and returns output.
> - A database tool reads and writes structured data.
> - A file tool reads and writes documents.
> - An email tool sends communications.
> - A calendar tool reads and modifies schedule data.
>
> Each tool type has distinct description requirements, argument schemas, error modes, and risk profiles. In Module 2’s Guided Labs, you practice designing a multi-tool agent with clear tool descriptions. These descriptions help the agent select the right tool for each subtask.


### ii. Learning Resources

* LangChain Documentation - [`create_agent` API Reference](https://reference.langchain.com/python/langchain/agents/factory/create_agent).
* LangChain Documentation - [Tool Creation Reference](https://docs.langchain.com/oss/python/langchain/tools).
* Brown, T., Mann, B., Ryder, N., Subbiah, M., Kaplan, J. D., Dhariwal, P., ... & Amodei, D. (2020). [Language models are few-shot learners](https://proceedings.neurips.cc/paper_files/paper/2020/file/1457c0d6bfcb4967418bfb8ac142f64a-Paper.pdf). Advances in neural information processing systems, 33, 1877-1901

**Reading 3 — LangChain `create_agent` [~10 min]**
* LangChain Documentation: [`create_agent` API Reference and Tool Creation
Reference](https://reference.langchain.com/python/langchain/agents/factory/create_agent).
   * Read the entire `create_agent` API Reference section. Pay particular attention to: the role of the `tools` parameter in constructing the tool registry, how tool descriptions embedded in `BaseTool` objects are used for selection at inference time, and how `response_format` constrains the agent's output.

* **Video 2 — "[Understanding ReACT with LangChain](https://www.youtube.com/watch?v=Eug2clsLtFs)"** - Sam Witteveen (~22 min)
   * Watch focus: the conceptual distinction between CoT and ReAct and the observation integration step.
   * As you watch, map what you see in the video to the structural definitions from Reading 2. If the video uses a different term for the same concept, note both.

[Chapter 2 reading guide](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-2-reading-guide-tool-integration-architecture)

### iii. [Chapter 2 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-2-quiz-tool-integration-architecture)


## c. Chapter 3: Reasoning Trace Interpretation and Critique

### i. Chapter 3 Lesson (~5 min)

A reasoning trace records an agent’s activity during a task: the model output made available by the system, tool calls and tool results. In the ReAct examples used here, it also includes generated `Thought:` text. This is not a complete record of the model’s internal reasoning.

In production, traces help practitioners locate failures, investigate possible causes and decide what change to test. For example, a trace can show that the agent called the wrong tool or misread its result.

To investigate after a run ends, keep a record that connects its model outputs, tool calls, arguments, results and errors. Console output can disappear when a session ends. Limit access to the records and protect sensitive values.

#### Patterns of reasoning trace failure

Use the figure to locate a possible failure. Several failures can occur in one trace, and different causes can produce the same symptom. Check the messages before choosing a fix.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Reasoning-Trace-Failures.png" width="800" alt="Five reasoning trace failures, with symptoms and possible fixes. A text version follows."></p>

<details>
<summary>Read the five failure patterns as text</summary>

| Failure class | What you might see in the trace | A change to test |
|---|---|---|
| Hallucinated tool call | The agent invents a tool name or supplies an invalid argument to a real tool. The executor returns an error or an unexpected result. | Clarify the tool’s name, purpose and accepted arguments. If two tools are easy to confuse, give an example of when to avoid each one. |
| Premature termination | After a successful call, the agent treats partial information as a complete answer. | State what a complete answer must contain and when the agent should stop. |
| Observation misinterpretation | The tool returns a valid result, but the agent reads the wrong field, misreads a number or treats an error message as data. | Document the returned fields. For a complex result, show the agent how to read it. |
| Infinite loop | Calls repeat with the same or similar inputs. The results leave the same question unresolved. | Add a stopping rule for repeated calls and tell the agent what to do if the tool cannot resolve the question. |
| Logical gap in the reasoning chain | A false premise, an invalid inference or a result attributed to the wrong call affects the next tool choice or its arguments. | Give a worked example of sound reasoning for this task. For a complex task, compare a more capable model or a search strategy such as ToT or LATS. |

</details>

The figure and Reading Guide 3 group failures differently. The guide combines premature termination and an infinite loop under *loop failure*. For tool failures, check both the tool name and its arguments. An invented tool name and an invented argument value point to different fixes. For example, if an agent says a lookup confirmed a price, check whether the returned record actually contained a price. A missing price leaves the claim unsupported. The trace alone cannot tell you where that number came from.

### ii. Learning Materials

* Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2022). [ReAct: Synergizing reasoning and acting in language models](https://arxiv.org/pdf/2210.03629). arXiv preprint arXiv:2210.03629.
* LangChain [`create_agent`](https://reference.langchain.com/python/langchain/agents/factory/create_agent) verbose trace output.
* Zhou, A., Yan, K., Shlapentokh-Rothman, M., Wang, H., & Wang, Y. X. (2023). [Language agent tree search unifies reasoning acting and planning in language models](https://arxiv.org/pdf/2310.04406). arXiv preprint arXiv:2310.04406.


[Chapter 3 reading guide](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-3-reading-guide-reasoning-trace-interpretation-and-critique)

### iii. [Chapter 3 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-3-quiz-reasoning-trace-interpretation-and-critique)


## d. Chapter 4: Prompt Engineering for Agent Behavioral Control

### i. Chapter 4 Lesson (~9 min)

Prompt engineering for agents extends beyond phrasing a chatbot request. An agent can take several actions, so the developer needs to specify how it should behave at each step. Chapter 4 uses four dimensions:

- **System instructions** define the agent’s role and constraints.
- **Tool descriptions** tell the model when to request a tool and what arguments to send.
- **Few-shot CoT scaffolds** use worked examples to show the reasoning pattern to follow. A ReAct example can include a tool action and its Observation before the next Thought.
- **Output format constraints** specify the structure of the answer.

You can configure each dimension separately. They interact when the agent runs. For example, the system instructions and the tool description can both influence whether the model requests a search.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Agent-Prompt-Architecture.png" width=800 alt="Four ways to shape an agent’s behavior, from its instructions to its output format."></p>

The figure combines examples from different agent designs. In the lab, you pass tools to `create_agent` separately from the system instructions.

<details>
<summary>Read the four prompt dimensions as text</summary>

| Dimension | What the developer can specify |
|---|---|
| System instructions | State the agent’s role, tasks outside its scope, what it should always do and what it must never do. Enforce action limits with tool permissions and checks. |
| Tool descriptions | Explain when to choose each tool, the inputs it accepts and what it returns. Placement depends on the implementation. If two tools overlap, test whether changing their order affects the choice. |
| Few-shot examples | Show a worked task, including when to use a tool, read its result and finish. Brown et al. (2020) found that examples helped GPT-3 on many tasks. The gain varied with the task. |
| Output format | Specify the fields a reader or program needs, such as a JSON field named `result`. In the lab’s `create_agent` setup, tool requests are structured. The agent does not need a text parser to recognize a printed `Action:` label. |

</details>

>[!NOTE]
> **BEHAVIORAL CONTROL IS NOT A PATCH - IT IS AN ARCHITECTURE** <br>
> A common error in agent development is to treat behavioral problems as prompting problems:
> when the agent does something unintended, the instinct is to add a sentence to the system
> prompt. An added instruction can conflict with an earlier one or disrupt behavior that was working. Test both the problem you meant to fix and the behavior you want to keep. Treat behavioral control as part of the agent's architecture. Define behavioral boundaries clearly at design time and test them systematically before deployment. Add monitoring to detect and log behavioral violations in production. In the Add Your Own Tool project, test when the agent should use your new tool, avoid it, or choose between it and an existing tool.
> Compare how changing the tool description affects tool selection.


### ii. Learning Materials

* Brown, T., Mann, B., Ryder, N., Subbiah, M., Kaplan, J. D., Dhariwal, P., ... & Amodei, D. (2020). [Language models are few-shot learners](https://proceedings.neurips.cc/paper_files/paper/2020/file/1457c0d6bfcb4967418bfb8ac142f64a-Paper.pdf). Advances in neural information processing systems, 33, 1877-1901
* Wei, J., Wang, X., Schuurmans, D., Bosma, M., Xia, F., Chi, E., ... & Zhou, D. (2022). [Chain-of-thought prompting elicits reasoning in large language models](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf). Advances in neural information processing systems, 35, 24824-24837.
* LangChain [`create_agent`](https://reference.langchain.com/python/langchain/agents/factory/create_agent) `system_prompt` parameter design.

[Chapter 4 reading guide](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-4-reading-guide-prompt-engineering-for-agent-behavioral-control)

### iii. [Chapter 4 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-4-quiz-prompt-engineering-for-agent-behavioral-control)


## Chapter 5: Architectural Trade-off Assessment for Production Deployment

### i. Chapter 5 Lesson (~7 min)

Choosing a reasoning architecture involves trade-offs. In your Project Proposal, use the six criteria from the [Chapter 5 reading guide](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-5-lesson--the-six-dimension-trade-off-framework) to explain why the architecture fits your task.

1. Task complexity / state space
2. Computational cost / latency
3. Accuracy requirements
4. Interpretability / auditability
5. Tool use requirements
6. Safety / regulatory risk

The diagram offers another perspective on putting an architecture into production. It includes scalability and organizational integration. Use the six criteria above when writing your assignment.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Six-Dimensions-Trade-Off_Assessment.png" alt="Production trade-offs: latency, cost per inference, reliability and error rate, scalability, interpretability and explainability, and organizational integration." width=800></p>

<details>
<summary>Read the production comparison as text</summary>

| Production consideration | What to check in your deployment |
|---|---|
| Latency | How long can the user wait? Extra tool calls or branches can add time. Compare a real-time request with a batch job. |
| Cost per inference | Estimate cost per request at your expected volume. Count model calls, tool calls and the branches you actually explore. |
| Reliability and error rate | What kinds of mistakes matter here? Try the same cases with a single path and with branching or backtracking. Compare the errors and the added cost. |
| Scalability | How many requests must the system handle at once? Check what each run stores and for how long. A ReAct agent can also keep conversation state, as the checkpointer example shows. |
| Interpretability and explainability | What evidence will a reviewer need? A ReAct trace shows a sequence of actions. A tree search can also record alternative paths. |
| Organizational integration | Who can access the data and tools? Who will maintain the system and monitor it when something goes wrong? |

</details>

Article 13 of the EU AI Act requires sufficient transparency for deployers of high-risk AI systems to interpret their outputs and use them appropriately. A branching LATS trace may take more work to explain than a single ReAct path. Article 13 sets that transparency requirement without prescribing CoT, ReAct or another reasoning architecture.

### ii. Learning Resources

**Reading 4 - EU AI Act, Article 13**
*European Parliament (2024). [Regulation (EU) 2024/1689 — Artificial Intelligence Act](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689). Read Chapter III, Section 2, Article 13 (Transparency and provision of information to deployers). Focus on what deployers need to know to interpret the system’s outputs and use them appropriately.
**Reading 5 - NIST AI RMF**
* National Institute of Standards and Technology (2023). [AI Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf). The U.S. federal framework for identifying, measuring, and managing AI risk across the system lifecycle maps directly onto the safety/risk dimension of Chapter 5's six-dimension trade-off model.

[Chapter 5 reading guide](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-5-reading-guide-architectural-trade-off-assessment-for-production-deployment)

### iii. [Chapter 5 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-5-quiz-architectural-trade-off-assessment-for-production-deployment)


****

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 08/03/2026 (M. Yung)



