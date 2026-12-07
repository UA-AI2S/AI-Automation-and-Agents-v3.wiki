<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Architects-Guide-to-Agents.png" width=900>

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

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Chain-of-Thought.png" width=800>

**Paradigm 2: ReAct - Synergizing Reasoning and Acting (Yao et al., 2022)**

CoT prompting asks the model to work through intermediate steps using its learned knowledge and the information supplied in the prompt. By itself, it does not run tools. ReAct (Yao et al., 2022) adds a loop: the model reasons about what to do (Thought), requests an action (Action), and receives the result from the tool or environment (Observation). That result informs the next step.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/ReAct-Phase.png" width=800>


ReAct-style reasoning and tool-use loops are used in modern production agents, including those built with LangChain. Reading and diagnosing a ReAct trace is a core skill in Module 2. You will learn to identify faulty reasoning (Thought), an incorrect action (Act), or a misinterpreted result (Observe).

**Paradigm 3: Tree of Thoughts (Yao et al., 2023)**

A ReAct agent can change its next action after receiving feedback, but the basic loop does not keep a tree of alternative paths. Tree of Thoughts (ToT; Yao et al., 2023) adds that search structure. Each node records a partial solution. The system compares candidate next steps using a scoring rule, called a heuristic, or a model-generated assessment. It can return to an earlier node and explore another branch; this is backtracking.

>[!NOTE]
> **When Tree of Thoughts is Justified**<br>
> Exploring and evaluating several branches usually requires more model work than following one path. Inference cost means the cost of running the model; latency means the time taken to respond.
>
> Consider ToT when: (1) there are several plausible solution paths; (2) you can assess partial solutions before the task is complete; (3) backtracking is valuable because committing early to a wrong path could require substantial work to be discarded or repeated; and (4) the extra model calls and response time fit the task’s budget.
>
> Possible applications include planning, proof construction and creative tasks with several constraints. These are selection guidelines, not a guarantee that ToT will outperform a simpler approach.

**Paradigm 4: Language Agent Tree Search (Zhou et al., 2023)**

Zhou et al. (2023) proposed LATS (Language Agent Tree Search) to combine tree search with reasoning, actions and feedback. Each node records a state: the task and the action and observation history so far. Available tool results help assess candidate paths alongside the model’s own evaluations. After an unsuccessful attempt, the model can generate a self-reflection: an account of what went wrong to inform later attempts. This combines the search emphasis of ToT with the action-and-feedback loop of ReAct.
LATS can be useful for difficult tasks that benefit from exploring alternative reasoning and action paths. Exploring more branches can add model calls, state-management work and evaluation steps. Before using LATS in production, compare its answer quality, cost and response time with a simpler approach on representative tasks.

**The Four-Paradigm Comparison Attributes**

Use the seven attributes in this figure to compare architectures for a particular task:

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Four-Paradigm-Comparison-Attrbutes.png" width=800>


### ii. Learning Resources
* Wei, J., Wang, X., Schuurmans, D., Bosma, M., Xia, F., Chi, E., ... & Zhou, D. (2022). [Chain-of-thought prompting elicits reasoning in large language models](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf). Advances in neural information processing systems, 35, 24824-24837.
* Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2022). [ReAct: Synergizing reasoning and acting in language models](https://arxiv.org/pdf/2210.03629). arXiv preprint arXiv:2210.03629.
* Yao, S., Yu, D., Zhao, J., Shafran, I., Griffiths, T., Cao, Y., & Narasimhan, K. (2023). [Tree of thoughts: Deliberate problem solving with large language models](https://proceedings.neurips.cc/paper_files/paper/2023/file/271db9922b8d1f4dd7aaef84ed5ac703-Paper-Conference.pdf). Advances in neural information processing systems, 36, 11809-11822.
* Zhou, A., Yan, K., Shlapentokh-Rothman, M., Wang, H., & Wang, Y. X. (2023). [Language agent tree search unifies reasoning acting and planning in language models](https://arxiv.org/pdf/2310.04406). arXiv preprint arXiv:2310.04406

**Reading 1 — Chain of Thought Prompting [~ 10 min]**
* Wei, J. et al. (2022). [Chain-of-thought prompting elicits reasoning in large language
models](https://proceedings.neurips.cc/paper_files/paper/2022/file/9d5609613524ecf4f15af0f7b31abca4-Paper-Conference.pdf). NeurIPS 2022. 
  * Read: Abstract + Section 2 (Chain-of-Thought Prompting) and Figure 1. You may skim Section 4 (Experimental Setup) but are not required to read it in full.
  * Extract: What is a reasoning trace in the CoT sense? What does CoT add to
standard few-shot prompting? What task class shows the largest CoT benefit, and
why?

**Reading 2 — ReAct: Reason + Act [~ 12 min]**
* Yao, S. et al. (2022). [ReAct: Synergizing reasoning and acting in language models](https://arxiv.org/pdf/2210.03629).
ICLR 2023. 
   * Read: Sections 1 and 2 (Introduction + ReAct: Synergizing Reasoning and Acting). 
   * Extract: How does ReAct differ structurally from CoT? What is the Thought/Action/Observation cycle? When does the loop terminate?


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

The agent runs a loop: call the model -> run any requested tools -> return the results to the model -> repeat or finish. The written Thought and Action labels in classic ReAct examples need not appear in this trace. LangGraph manages state, loop control and tool dispatch. It also supports streaming, checkpointing and multi-agent orchestration when those features are configured.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/create_agent_Architecture.png" width=800>

**Tool Description Design - The Specification Discipline**

Tool descriptions are the contract between the agent and the tool ecosystem. An effective tool
description answers five questions precisely:
* **What does this tool do?** State the tool's function in one sentence using active verbs and
concrete output types. Example: 'Searches the web and returns the top-5 result snippets for a
given query string.'
* **When should the agent use it?** Specify when the tool is appropriate and explicitly state when it is not. This helps reduce incorrect tool selection.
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

#### Patterns of reasoning trace failure

Use the figure to locate a possible failure. More than one cause can produce the same symptom. Check the messages before choosing a fix.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Reasoning-Trace-Failures.png" width=800>

The figure and Reading Guide 3 group failures differently. The guide combines premature termination and an infinite loop under *loop failure*. For tool failures, check both the tool name and its arguments. An invented tool name and an invented argument value point to different fixes. Both the figure and the guide ask you to check the reasoning and how the agent interpreted the tool result.

### ii. Learning Materials

* Yao, S., Zhao, J., Yu, D., Du, N., Shafran, I., Narasimhan, K., & Cao, Y. (2022). [ReAct: Synergizing reasoning and acting in language models](https://arxiv.org/pdf/2210.03629). arXiv preprint arXiv:2210.03629.
* LangChain [`create_agent`](https://reference.langchain.com/python/langchain/agents/factory/create_agent) verbose trace output.
* Zhou, A., Yan, K., Shlapentokh-Rothman, M., Wang, H., & Wang, Y. X. (2023). [Language agent tree search unifies reasoning acting and planning in language models](https://arxiv.org/pdf/2310.04406). arXiv preprint arXiv:2310.04406.


[Chapter 3 reading guide](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-3-reading-guide-reasoning-trace-interpretation-and-critique)

### iii. [Chapter 3 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-3-quiz-reasoning-trace-interpretation-and-critique)


## d. Chapter 4: Prompt Engineering for Agent Behavioral Control

### i. Chapter 4 Lesson (~9 min)

For agents, prompt engineering is not the craft of writing better chatbot prompts. It is a design
discipline for specifying agent behavior across four dimensions: what the agent knows about its
role and constraints (system instructions), what tools the agent can use and how (tool
descriptions), what patterns of reasoning the agent should follow (few-shot CoT scaffolds), and
what format the agent's outputs must conform to (output format constraints). You can configure each dimension separately. They interact when the agent runs. For example, the system instructions and the tool description can both influence whether the model requests a search.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Agent-Prompt-Architecture.png" width=800>

>[!NOTE]
> **BEHAVIORAL CONTROL IS NOT A PATCH - IT IS AN ARCHITECTURE** <br>
> A common error in agent development is to treat behavioral problems as prompting problems:
> when the agent does something unintended, the instinct is to add a sentence to the system
> prompt. This approach accumulates fragile constraints that interact unpredictably. Treat behavioral control as part of the agent's architecture. Define behavioral boundaries clearly at design time and test them systematically before deployment. Add monitoring to detect and log behavioral violations in production. In the Add Your Own Tool project, test when the agent should use your new tool, avoid it, or choose between it and an existing tool.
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

Article 13 of the EU AI Act requires sufficient transparency for deployers of high-risk AI systems to interpret their outputs and use them appropriately. A branching LATS trace may take more work to explain than a single ReAct path. The architecture alone does not determine compliance.

### ii. Learning Resources

**Reading 4 - EU AI Act, Article 13**
*European Parliament (2024). [Regulation (EU) 2024/1689 — Artificial Intelligence Act](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689). Read Chapter III, Section 2, Article 13 (Transparency and provision of information to deployers). Focus on what deployers need to know to interpret the system’s outputs and use them appropriately.
**Reading 5 - NIST AI RMF**
* National Institute of Standards and Technology (2023). [AI Risk Management Framework (AI RMF 1.0)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf). The U.S. federal framework for identifying, measuring, and managing AI risk across the system lifecycle — maps directly onto the safety/risk dimension of Chapter 5's six-dimension trade-off model.

[Chapter 5 reading guide](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-5-reading-guide-architectural-trade-off-assessment-for-production-deployment)

### iii. [Chapter 5 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-2.2-Addendum#chapter-5-quiz-architectural-trade-off-assessment-for-production-deployment)


****

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 08/03/2026 (M. Yung)



