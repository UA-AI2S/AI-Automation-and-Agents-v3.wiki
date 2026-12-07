# Module 4.2 Reading Guides
## Multi-Agent Systems: Design, Coordination, and Evidence-Based Evaluation

These reading guides accompany the assigned sources for each chapter of Module 4. Work through the guiding questions as you read — they direct your attention to the concepts the chapter lessons, labs, and quizzes assess. Complete the extraction tasks embedded in each guide; they are the direct inputs to your lab notebook, role specification template, and framework comparison report.

---

## Reading Guide 1 — Chapter 1: Why Multi-Agent Systems Exist

**Sources covered:**
- Guo, T., et al. (2024). Large language model based multi-agents: A survey of progress and challenges. *arXiv:2402.01680*. *(Section 3 — read; Section 4 — skim)*
- Wooldridge, M., & Jennings, N. R. (1995). Intelligent agents: Theory and practice. *The Knowledge Engineering Review, 10*(2), 115–152. *(Sociability property)*
- Hutchins, E. (1995). *Cognition in the Wild*. MIT Press. *(Distributed cognition framework)*
- Stone, P., & Veloso, M. (2000). Multiagent systems: A survey from a machine learning perspective. *Autonomous Robots, 8*(3), 345–383. *(Coordination and communication taxonomy)*

**Estimated study time:** ~15 minutes (Guo et al. Section 3) + ~10 minutes (targeted sections from Wooldridge & Jennings, Hutchins, Stone & Veloso)

**Chapter connection:** These sources collectively establish why multi-agent architecture exists as a distinct engineering discipline — not as a fashionable complexity, but as a principled response to specific task properties that single agents cannot handle well. Read Guo et al. Section 3 first; use the other sources to ground its claims in foundational theory.

---

### Overview

Guo et al. (2024) define LLM-based multi-agent systems as networks of individual language models that perceive inputs, reason about tasks, and take coordinated actions on complex, decomposable problems. Their survey documents where these systems succeed, where they fail, and — critically — when a single well-designed agent is the better architectural choice. This last point is as important as the first two: the five conditions that justify multi-agent architecture are not generic virtues; they are specific task properties, each of which makes the coordination cost worthwhile.

The theoretical foundations come from three decades of prior work. Wooldridge and Jennings (1995) identified sociability — the capacity of agents to interact with one another — as one of the four defining properties of agency. Hutchins (1995) showed that complex cognitive work in human organizations is routinely distributed across individuals and artifacts, with no single participant holding all relevant information. Stone and Veloso (2000) formalized the coordination mechanisms and communication protocols that enable multi-agent systems to work as coherent wholes. Guo et al. translate these theoretical foundations into the engineering vocabulary of LLM-based systems.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Multi-agent system (MAS)** | A computational architecture in which multiple autonomous AI agents, each with distinct roles and capabilities, collaborate to accomplish tasks no single agent could handle efficiently alone |
| **Sociability** | Wooldridge & Jennings' fourth agent property: the capacity of an agent to interact with other agents using defined communication protocols — the foundational prerequisite for multi-agent coordination |
| **Distributed cognition** | Hutchins' (1995) framework: complex cognitive work is distributed across multiple actors and artifacts rather than concentrated in a single mind; a theoretical antecedent to MAS design |
| **Decomposability** | The property of a task that allows it to be divided into distinct sub-tasks that can be assigned to and executed by specialized agents independently or with managed dependencies |
| **Context window limitation** | A single agent's inability to process more information simultaneously than its context window allows — one of the five conditions that justify MAS |
| **Task specialization** | The condition where sub-tasks benefit from different expertise, prompting strategies, or tool sets — requiring specialized agents rather than a generalist |
| **Parallel execution** | The condition where independent sub-tasks can run simultaneously across multiple agents, reducing total task completion time |
| **Cross-agent quality control** | The condition where one agent generates output and a separate critic agent reviews it — a structural check-and-balance that a single agent cannot apply to its own output |
| **Coordination overhead** | The additional token cost, latency, and engineering complexity introduced by inter-agent communication — the price paid for MAS capabilities |
| **Inter-agent communication** | The mechanism by which agents exchange information, results, and instructions — ranging from shared state objects (LangGraph) to conversation messages (AutoGen) |

---

### Guiding Questions

**Section A — Guo et al. (2024): Section 3 — LLM-Based Multi-Agent Systems**

1. Guo et al. define LLM-based multi-agent systems as networks where individual language models "perceive inputs, reason about tasks, and take actions." What is the precise technical mechanism by which one LLM-based agent communicates with another? Identify the two primary communication modes described in the survey and explain when each is appropriate.

2. Section 3 identifies the conditions under which a multi-agent architecture is justified over a single-agent design. Restate each of the five conditions in the form: "When [task property], a MAS is justified because [causal mechanism]." This restatement forces you to identify not just what the condition is but why it makes MAS the appropriate choice.

3. Guo et al. note that "coordination adds cost and complexity, so it should only be considered when the task has specific requirements." What specific empirical evidence do they cite to support the claim that a poorly designed MAS can underperform a well-designed single agent? What task properties correlate most strongly with MAS underperformance?

4. Section 4 (skim) describes applications of LLM-based MAS across domains including software engineering, scientific research, and social simulation. For each domain, identify one specific task property (from the five-condition table in the chapter lesson) that makes multi-agent architecture appropriate. Do not list generic advantages — connect each application's specific structure to a specific condition.

5. Guo et al. identify agent communication as a key design decision in MAS architecture. What is the difference between a system where agents share a centralized state object and a system where agents exchange natural language messages? What are the debugging implications of each approach?

**Section B — Foundational Theory: Wooldridge & Jennings, Hutchins, Stone & Veloso**

6. Wooldridge and Jennings (1995) define sociability as the capacity to interact with other agents "using an agent communication language." In an LLM-based MAS, what serves as the agent communication language? How does this differ from the formal ACL (Agent Communication Language) frameworks of the 1995 era?

7. Hutchins (1995) argues that complex cognitive work in organizations is routinely distributed across individuals and artifacts. Identify one specific structural parallel between Hutchins' distributed cognition framework and the architecture of a LangGraph supervisor-worker system. Be precise: which component of the MAS corresponds to which element of Hutchins' model?

8. Stone and Veloso (2000) present a taxonomy of coordination mechanisms. Identify two coordination mechanisms from their taxonomy and map each to one of the four coordination architecture patterns described in Chapter 2. This mapping demonstrates that the contemporary MAS patterns are instantiations of principles established decades earlier.

---

### Critical Thinking Prompts

- Guo et al. argue that "a well-designed single agent will often outperform a poorly designed multi-agent system." What does this claim imply about the relationship between architectural choice and implementation quality? Is the five-condition justification table sufficient to determine whether MAS is warranted, or is it necessary but not sufficient?

- Hutchins' distributed cognition framework was developed to describe human organizations, not computational systems. What limitations arise when applying a human-organization framework to LLM-based MAS? Which aspects of human coordination does the framework illuminate for MAS design, and which aspects does it fail to predict?

---

## Reading Guide 2 — Chapter 2: How Do Agents Coordinate With One Another?

**Sources covered:**
- Stone, P., & Veloso, M. (2000). Multiagent systems: A survey from a machine learning perspective. *Autonomous Robots, 8*(3), 345–383. *(Section 3 — coordination mechanisms)*
- Wu, Q., et al. (2024). AutoGen: Enabling next-gen LLM applications via multi-agent conversations. *First Conference on Language Modeling*. *(Coordination model)*
- Hong, S., et al. (2024). MetaGPT: Meta programming for a multi-agent collaborative framework. *ICLR 2024*. *(Sections 1 and 3 — role specification and pipeline architecture)*

**Estimated study time:** ~20 minutes (Hong et al. Sections 1 and 3) + ~15 minutes (Stone & Veloso Section 3) + ~15 minutes (Wu et al. coordination model sections)

**Chapter connection:** Hong et al.'s MetaGPT paper is Reading 3 — the primary source for this chapter. It provides a concrete instantiation of the role-based sequential pipeline pattern that directly informs your the Guided Lab (Phase 1, role specification). Read it first; then use Stone & Veloso to situate the four patterns in classical MAS theory.

---

### Overview

The four coordination architecture patterns — Hierarchical Supervisor-Worker, Peer Collaboration Network, Role-Based Sequential Pipeline, and Market-Mechanism Allocation — are not stylistic choices. Each embeds specific assumptions about task decomposability, information flow, and failure tolerance. The wrong pattern for a task structure produces coordination failures that cannot be remediated by prompt engineering; they require architectural redesign. Hong et al.'s MetaGPT provides the defining implementation of the role-based sequential pipeline: a system where agents represent structured professional roles (product manager → architect → engineer → tester), each with precisely defined input-output interfaces. This design principle — role clarity, interface specification, handoff conditions — is the operational core of your the Guided Lab (Phase 1, role specification).

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Hierarchical Supervisor-Worker** | Coordination pattern where a central supervisor holds full task context, decomposes the task, delegates to specialized workers, and synthesizes their outputs; centralized authority, top-down communication |
| **Peer Collaboration Network** | Coordination pattern where agents communicate horizontally with no central coordinator; global behavior emerges from collective interaction; used in AutoGen's conversation model |
| **Role-Based Sequential Pipeline** | Coordination pattern where each agent receives the prior agent's output as input and passes its own output forward; one-directional communication; used in MetaGPT |
| **Market-Mechanism Allocation** | Coordination pattern where tasks are posted to a shared queue and worker agents claim tasks based on capability and load; a broker mediates assignment; highest coordination overhead |
| **Input-output interface** | The precise specification of what data format an agent receives as input and produces as output — the contract between adjacent pipeline stages |
| **Handoff condition** | The criterion that determines when an agent's task is complete and its output ready to pass to the next agent — must be concrete and evaluable, not subjective |
| **Bottleneck** | A structural failure point in hierarchical patterns where the supervisor's processing speed or decomposition quality limits the entire system's throughput and correctness |
| **Emergent behavior** | Behavior in peer collaboration networks that is not specified in any individual agent's design but arises from the collective interaction of agents — difficult to predict and debug |
| **Contract net protocol** | A classical MAS coordination mechanism (Stone & Veloso) in which tasks are advertised and agents bid for them — the theoretical precursor to the market-mechanism allocation pattern |
| **Role specification** | The complete definition of an agent's responsibility, input format, output format, handoff condition, and position-specific failure modes — the design artifact that MetaGPT and the Guided Lab (Phase 1, role specification) both require |

---

### Guiding Questions

**Section A — Hong et al. (2024): MetaGPT — Sections 1–2**

1. MetaGPT defines agents as representing structured professional roles. What is the precise technical mechanism by which MetaGPT enforces role boundaries — preventing, for example, the architect agent from performing the work assigned to the engineer agent? How does this enforcement mechanism differ from relying on prompt instructions alone?

2. Each MetaGPT role has a defined input format and output format (a "schema"). Why does Hong et al. argue that specifying these schemas is necessary for reliable pipeline execution? What class of coordination failure occurs when input-output schemas are left implicit?

3. MetaGPT's pipeline flows from product manager → architect → engineer → tester. Map this sequence onto the Role-Based Sequential Pipeline pattern from the chapter lesson: identify which pattern properties (one-directional communication, sequential dependency, stage-level failure propagation) are instantiated in each stage transition of MetaGPT's design.

4. Hong et al. evaluate MetaGPT on software engineering benchmarks. What specific task properties of software engineering make the role-based sequential pipeline the appropriate coordination pattern? Would a peer collaboration network be a better choice for the same task — why or why not?

5. The MetaGPT paper describes a "shared message pool" that stores all agents' outputs for cross-reference. How does this shared message pool differ from the strict one-directional pipeline described in the chapter lesson's Pattern 3 definition? Does this make MetaGPT a hybrid of two patterns?

**Section B — Stone & Veloso (2000): Section 3 — Coordination Mechanisms**

6. Stone and Veloso define coordination as "the process by which an agent reasons about its local actions and the anticipated actions of others." How does this definition apply differently to the four coordination patterns? For which pattern is coordination most implicit (agents do not need to model others' actions explicitly), and for which is it most explicit?

7. The contract net protocol (Stone & Veloso) involves task advertisement, agent bidding, and broker assignment. How does the market-mechanism allocation pattern in modern LLM-based MAS implement or depart from the classical contract net protocol? What practical constraints of LLM-based agents (token cost, latency, no formal bidding language) modify its implementation?

8. Stone and Veloso distinguish between tightly coupled and loosely coupled multi-agent systems. Map each of the four coordination patterns onto this dimension: which patterns are tightly coupled, which are loosely coupled, and what implications does coupling level have for fault tolerance and system scalability?

**Section C — Wu et al. (2024): AutoGen's Coordination Model**

9. AutoGen's coordination model uses conversational message exchange rather than a structured state schema. What coordination pattern does this most closely resemble — hierarchical, peer collaboration, sequential pipeline, or market-mechanism? Justify your answer by mapping AutoGen's architecture to the pattern's defining properties.

10. AutoGen's termination condition is defined as a function applied to incoming messages (e.g., `is_termination_msg=lambda x: 'APPROVED' in x.get('content', '')`). What coordination risk does this termination mechanism introduce if the 'APPROVED' string appears in a context that does not represent genuine task completion?

---

### Critical Thinking Prompts

- The chapter lesson states that choosing the wrong coordination pattern "produces coordination failures that cannot be remediated by prompt engineering." Construct a concrete scenario where a practitioner applies the Hierarchical Supervisor-Worker pattern to a task that actually requires a Peer Collaboration Network, and describe the specific coordination failure that would result and why prompt revision cannot fix it.

- MetaGPT's role-based sequential pipeline was designed for software engineering tasks. Identify a professional workflow from your own domain where the same pattern would be appropriate, and one where it would be inappropriate, explaining the specific task-structure property that makes the pattern fit or fail in each case.

---

## Reading Guide 3 — Chapter 3: The Three Orchestration Frameworks — LangGraph, AutoGen, and CrewAI

**Sources covered:**
- LangChain Multi-Agent Guide (https://docs.langchain.com/oss/python/langchain/multi-agent).
- Wu, Q., et al. (2024). AutoGen: Enabling next-gen LLM applications via multi-agent conversations. *First Conference on Language Modeling*. *(Sections 1–3)*
- Guo, T., et al. (2024). Large language model based multi-agents: A survey of progress and challenges. *(Framework observability and debugging critique)*
- CrewAI Documentation
- Video 1: "Fully local multi-agent systems with LangGraph" — LangChain (~13 min)

**Estimated study time:** ~20 minutes (LangGraph docs — full read) + ~15 minutes (AutoGen Sections 1–3) + ~13 minutes (Video 1)

**Chapter connection:** The LangGraph documentation is the primary implementation reference for the Guided Lab (Phase 2, logging step). Read it before the lab, not concurrently. Construct your five-API cheat sheet (StateGraph, add_node, add_edge, add_conditional_edges, compile) while reading — it is your most practical lab resource. Read the CrewAI Documentation (Agent, Task, Crew, Process) before the Project."


---

### Overview

The three frameworks — LangGraph, AutoGen, and CrewAI — embody different design philosophies about the fundamental architecture of multi-agent coordination. LangGraph externalizes state into a typed, shared schema and routes agent execution through a compiled graph with explicit conditional edges. AutoGen treats coordination as a conversation between agents, with routing determined by message content and termination conditions. CrewAI abstracts coordination behind natural-language role and goal definitions, trading implementation flexibility for development speed. These are not equivalent tools with different syntax — they reflect different tradeoffs between observability, customizability, and developer accessibility.

Guo et al. (2024) provide a critical lens: high-level framework abstractions can obscure coordination dynamics and make debugging difficult when systems fail. Their recommendation — full execution logging at every agent invocation, message pass, and state transition — directly motivates the structured logging requirement in the Guided Lab (Phase 2, logging step) and the execution log analysis in Peer Discussion.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **StateGraph** | LangGraph's primary API object; a directed graph where nodes are agent functions and edges define execution flow; state is a shared TypedDict passed through all nodes |
| **TypedDict state schema** | LangGraph's mechanism for defining the shared state object — a typed Python dictionary whose fields are explicitly declared; every node reads from and writes to this shared object |
| **add_node()** | LangGraph API call that registers an agent function as a named node in the StateGraph |
| **add_edge()** | LangGraph API call that creates a deterministic directed edge between two nodes — always routes from source to target |
| **add_conditional_edges()** | LangGraph API call that creates a routing function — a Python function that inspects the current state and returns a string key indicating the next node |
| **compile()** | LangGraph API call that validates the graph structure and returns an executable application object |
| **AssistantAgent** | AutoGen's primary agent class; an LLM-backed agent with a defined system message; communicates via natural language messages |
| **UserProxyAgent** | AutoGen's human-proxy agent class; manages termination conditions and may initiate conversations or relay human input |
| **Conversation history** | AutoGen's implicit state model; context is maintained as a growing list of message objects rather than a typed state schema |
| **Process.sequential** | CrewAI's execution mode in which agents execute in a fixed order; equivalent to the role-based sequential pipeline pattern |
| **Observability** | The degree to which a framework exposes the internal state and communication trace of a running multi-agent system — critical for debugging and audit |
| **Conditional edge routing** | A LangGraph mechanism where a Python function inspects the current state and returns a string key that maps to the next node — enabling dynamic, state-dependent control flow |

---

### Guiding Questions

**Section A — LangGraph Documentation: Multi-Agent Architectures and Multi-Agent Supervisor**

1. LangGraph's documentation describes the StateGraph as the central architectural unit. What is the precise role of the state schema in LangGraph's execution model — what does it enable that would be impossible without a typed, shared state object? Trace the state object's lifecycle through a two-node supervisor-worker graph from graph initialization to final response.

2. The documentation distinguishes between `add_edge()` (deterministic) and `add_conditional_edges()` (dynamic). Provide a concrete example of a routing decision in a multi-agent system that requires conditional routing rather than deterministic routing, and explain why the conditional edge is architecturally necessary rather than a convenience.

3. The Multi-Agent Supervisor documentation describes a supervisor-worker pattern. In this pattern, the supervisor node calls an LLM to determine which worker to invoke next. What is the specific risk of letting the LLM decide routing, compared to implementing routing as a deterministic Python function? Under what conditions is LLM-based routing justified despite this risk?

4. LangGraph's `compile()` step validates graph structure before execution. What categories of structural errors does compilation catch at graph-definition time that would otherwise only fail at runtime? Why does catching errors at compile time (rather than runtime) matter for production deployments?

5. Construct your five-API cheat sheet based on the documentation: for each of the five core LangGraph API calls (StateGraph, add_node, add_edge, add_conditional_edges, compile), write: the API call syntax, what it does, one parameter that requires careful attention, and one common error associated with it.

**Section B — AutoGen (Wu et al., 2024): Sections 1–3**

6. AutoGen's architecture uses AssistantAgent and UserProxyAgent as its two primary agent types. What is the functional role of the UserProxyAgent in a pure automation context (human_input_mode='NEVER')? If there is no human in the loop, what does the UserProxyAgent actually do in the coordination sequence?

7. AutoGen maintains coordination through conversation history — a growing list of message objects shared across agents. Compare this to LangGraph's typed StateGraph: what does AutoGen's conversation model make easier for the developer, and what does LangGraph's explicit state schema make easier? For which framework is debugging a mid-execution routing failure easier, and why?

8. AutoGen's termination condition is implemented as a lambda function applied to incoming messages. What is the engineering trade-off between termination-by-message-content (AutoGen's approach) and termination-by-state-field (LangGraph's approach)? Which approach is more robust to unexpected agent outputs that accidentally trigger or fail to trigger termination?

**Section C — Guo et al. (2024): Framework Observability Critique**

9. Guo et al. recommend that "production deployments instrument multi-agent systems with full execution logging — recording every agent invocation, every message passed, and every state transition." What specific class of coordination failure is invisible without this logging? Give one concrete example of a failure that a developer would not be able to diagnose from the final output alone but would be immediately identifiable in a full execution log.

10. CrewAI's abstraction model allows agent roles and goals to be specified in natural language (e.g., `role='Researcher'`, `goal='Gather and summarize relevant information'`). What does this level of abstraction make difficult to control precisely, and what does it make easier? Under what deployment context would CrewAI's natural-language specification be preferable to LangGraph's explicit Python-based routing?

---

### Critical Thinking Prompts

- The Project requires you to compare LangGraph and CrewAI on four dimensions: implementation verbosity, observability, customization flexibility, and developer experience. Which of these four dimensions is most important for a production deployment in a regulated enterprise context (e.g., healthcare, finance), and what evidence from the documentation supports your ranking?

- LangGraph's compilation step validates graph structure but cannot validate the semantic correctness of agent behavior — it cannot check whether a supervisor LLM will actually route correctly, or whether a specialist agent will produce output in the expected format. What does this limitation imply about the adequacy of unit testing for LangGraph systems? What additional testing methodology is required?

---

## Reading Guide 4 — Chapter 4: Coordination Failure Taxonomy — The MAST Framework

**Sources covered:**
- Cemri, M., et al. (2026). Why do multi-agent LLM systems fail? *Advances in Neural Information Processing Systems, 38*. *(Sections 1 and 4 — MAST taxonomy)*
- Wooldridge, M., & Jennings, N. R. (1995). Intelligent agents: Theory and practice. *(Coordination and cooperation sections)*
- Stone, P., & Veloso, M. (2000). Multiagent systems: A survey from a machine learning perspective. *(Section 3 — coordination mechanisms)*
- Wu, Q., et al. (2024). AutoGen. *(Failure analysis sections)*

**Estimated study time:** ~20 minutes (Cemri et al. Sections 1 and 4) + ~15 minutes (targeted sections from Wooldridge & Jennings, Stone & Veloso)

**Chapter connection:** Cemri et al. (2026) is Reading 4 — the primary source for this chapter. Their MAST (Multi-Agent System Failure Taxonomy) framework is the diagnostic instrument you will apply in the Peer Discussion (failure-mode analysis) task. Read Sections 1 and 4 carefully; the 14 failure modes and 3 categories are the vocabulary your diagnosis report must use.

---

### Overview

Cemri et al. (2026) introduce MAST (Multi-Agent System Failure Taxonomy) to address a systematic gap in the MAS literature: most work describes what multi-agent systems can do, but few papers systematically classify how and why they fail. MAST organizes 14 unique failure modes into three categories: (i) system design issues — failures arising from flawed architectural choices; (ii) inter-agent misalignment — failures arising from miscommunication or conflicting objectives between agents; and (iii) task verification failures — failures in the mechanisms that check whether sub-tasks were completed correctly before handoff. Many failures are caused by the architecture, such as missing termination logic, a poorly specified role, or a verification step that was never added. Structural fixes enforce a correction. Prompt-level fixes, such as adding completion criteria to a task prompt, can reduce a failure's likelihood but do not guarantee it will not occur.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **MAST** | Multi-Agent System Failure Taxonomy: a systematic classification of 14 failure modes organized into 3 categories |
| **System design issue (44.2%)** | Step Repetition, Unaware of Termination Conditions, Disobey Task Specification, Loss of Conversation History, Disobey Role Specification |
| **Inter-agent misalignment (32.3%)** | Reasoning-Action Mismatch, Task Derailment, Fail to Ask for Clarification, Conversation Reset, Ignored Other Agent's Input, Information Withholding |
| **Task verification failure (23.5%)** | Incorrect Verification, No or Incomplete Verification, Premature Termination |
| **Architectural cause** | The structural property of the coordination design (routing logic, state schema, termination condition, agent role boundary) that is the root cause of a coordination failure — distinct from prompt quality or model capability |
| **Structural intervention** | A change to routing logic, state schema, termination conditions, or agent role boundaries |
| **Prompt-level intervention** | A change to agent instructions. It can reduce but not guarantee the removal of a failure.|
| **Execution log** | Structured record of every agent invocation, state transition, and message: the primary diagnostic evidence |

---

### Guiding Questions

**Section A — Cemri et al. (2026): Sections 1 and 4 — MAST Taxonomy**

1. Cemri et al. organize MAST failures into three categories: system design issues, inter-agent misalignment, and task verification failures. For each category, identify the pipeline design phase at which preventive interventions are most effective — design time, implementation time, or runtime — and justify your answer.

2. The chapter lesson emphasizes that coordination failures "require architectural intervention" and "cannot be fixed by prompt engineering." Using the MAST taxonomy's three categories, explain why this claim holds for each category. For which category is the boundary between a "prompt fix" and a "structural fix" most ambiguous, and why?

3. MAST identifies task verification failures as a distinct category. What specific mechanism is missing when a task verification failure occurs — what should the architecture provide that it does not? Design one concrete structural mechanism that would prevent a task verification failure in a sequential three-stage pipeline.

4. Section 4 of Cemri et al. describes the MAST-Data methodology — a systematic approach to classifying execution failures using the 14-mode taxonomy. What evidence does the paper provide for the claim that these 14 modes cover a comprehensive range of real-world MAS failures? What methodology was used to validate the taxonomy's coverage?

5. Cemri et al. distinguish "system design issues" from "inter-agent misalignment." A critic keeps rejecting the analyst's output, so the pipeline never ends. Which MAST mode and category fit best (consider Step Repetition vs. Unaware of Termination Conditions), and what is the structural fix?

**Section B — Classical Theory: Wooldridge & Jennings and Stone & Veloso**

6. Wooldridge and Jennings (1995) define cooperation as "agents acting together to achieve a shared goal" and coordination as "managing the interdependencies among agents' activities." In a supervisor-worker LangGraph system, provide one concrete example of a cooperation failure (agents not working toward the shared goal) and one coordination failure (interdependencies not managed correctly). Are these the same failure?

7. Stone and Veloso (2000) describe the "joint intentions" problem: for agents to coordinate effectively, they must share not just goals but also a model of each other's intentions and capabilities. How does this problem manifest as an inter-agent misalignment failure in an LLM-based MAS? Specifically, what happens when two agents have different implicit assumptions about the format of the handoff output?

8. Stone and Veloso identify "coherence" — the global behavior of the system appearing consistent and coordinated from an outside observer — as a key MAS property. What specific MAST failure mode most directly threatens system coherence, and what structural mechanism (from LangGraph's API) most directly enforces it?

---

### Critical Thinking Prompts

- The MAST taxonomy classifies 14 failure modes, but a given execution failure may exhibit characteristics of multiple categories simultaneously. Design a concrete MAS failure scenario that implicates all three MAST categories simultaneously, and describe the minimal set of structural interventions required to address all three simultaneously.

- The chapter lesson states that diagnosing coordination failures requires reading the execution log rather than the agent prompts or configuration. What specific information in the execution log allows a practitioner to distinguish a system design issue (Category 1) from an inter-agent misalignment (Category 2) when both produce similar observable symptoms (e.g., incorrect final output)?

---

## Reading Guide 5 — Chapter 5: Evidence-Based Benchmarking — When Does Multi-Agent Add Value?

**Sources covered:**
- Gao, M., et al. (2025). Single-agent or Multi-agent Systems? Why Not Both? arXiv:2505.18286. (Reading 5)
- Optional: Wu et al. (2024) AutoGen and Hong et al. (2024) MetaGPT, evaluation sections, as examples of published benchmarking.

**Estimated study time:** ~25 minutes (Gao et al.) + optional  ~15 minutes

**Chapter connection:** The four-dimension evaluation in this chapter is applied in the Project's single-agent baseline. Read Gao et al. before running the baseline.

---

### Overview

Chapter 5 asks an empirical question: for a given task, does a multi-agent system produce better outcomes than a single agent, and at what cost? Gao et al. find that multi-agent systems can solve tasks single agents cannot, that the gap narrows as models improve, and that on simple tasks multi-agent systems can underperform. Evaluation covers task accuracy, total token consumption, wall-clock latency (mean, P90, P99), and coordination overhead (coordination share and relative token cost, defined in the lesson).

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Coordination share** | Tokens spent on agent-to-agent communication (delegating, checking in, combining results) ÷ total tokens used | 
|  **Relative token cost** | Multi-agent total tokens − single-agent total tokens) ÷ single-agent total tokens |
| **Task accuracy rubric** | A defined scoring scale (1–5 in Module 4) for evaluating output quality: 1=incorrect/hallucinated; 2=partially correct; 3=correct but incomplete; 4=complete; 5=complete, well-structured, and evidence-grounded |
| **Wall-clock latency** | The elapsed time from first agent invocation to final response delivery — includes all inter-agent communication, LLM inference calls, and state transitions |
| **Single-agent ReAct baseline** | A single advanced ReAct agent using the same underlying LLM as the multi-agent pipeline — the controlled comparison condition for benchmarking MAS value |
| **Qualified recommendation** | An evidence-based conclusion that states whether MAS is warranted for the tested task class, cites specific metric values, acknowledges limiting conditions, and specifies threshold values that would change the recommendation |
| **Selection bias in benchmarks** | Guo et al.'s critique: MAS evaluations tend to be conducted on tasks specifically chosen because they decompose well into sub-tasks — producing results that overstate MAS generalizability |
| **Coordination overhead breakeven** | The task accuracy improvement at which the coordination overhead ratio is justified; if MAS accuracy > single-agent accuracy by less than [threshold], the coordination cost is not worthwhile |

---

### Guiding Questions

**Section A**

1. Gao et al. report that the multi-agent advantage narrows as LLMs improve. What does this imply for a benchmark run once on a current model? How might the result change with a weaker or stronger model?
2. The paper finds multi-agent systems can underperform single agents on simple tasks. Which of the five justification conditions from Chapter 1 would you check first, and why?
3. Why must the single-agent baseline use the same model and topic as the multi-agent system? What would the comparison measure if it did not?
4. Using your Project results, compute coordination share and relative token cost. Which one changes your recommendation more, and why?
5. Write one qualified recommendation and one "both have merits" hedge for the same result. Identify the three elements the recommendation contains that the hedge lacks.



**Section B — Hong et al. (2024): MetaGPT Evaluation and Benchmarking Methodology**

4. MetaGPT is evaluated on HumanEval and SWE-bench — established software engineering benchmarks. Why does the choice of evaluation benchmark affect the generalizability of conclusions about MAS value? What property of HumanEval and SWE-bench specifically favors a sequential pipeline architecture?

5. MetaGPT's evaluation compares its multi-agent pipeline against single-agent GPT-4 and against other MAS frameworks (e.g., ChatDev). What is the methodological advantage of comparing against other MAS frameworks, beyond comparing only against a single-agent baseline?

**Section C — Guo et al. (2024): Critical Evaluation Methodology**

6. Guo et al. identify "selection bias" as a common problem in published MAS evaluations: benchmark tasks are chosen because they decompose well into sub-tasks, producing results that favor multi-agent architectures. Describe one concrete strategy for designing a benchmark that is resistant to this selection bias. What properties should the benchmark task set include to ensure that the evaluation is genuinely diagnostic?

7. The chapter lesson specifies that the Project (qualified recommendation) requires a specific, evidence-based recommendation — not a 'both approaches have merits' conclusion." What is the analytical difference between a qualified recommendation and a hedge? Write one example of each for the following result: multi-agent pipeline scores 4.1/5 accuracy vs. single agent's 3.8/5 accuracy, with a coordination overhead ratio of 280%.

8. The coordination overhead ratio measures the token cost of coordination relative to the single-agent baseline. What additional cost dimensions are not captured by the coordination overhead ratio but are relevant to a production deployment decision? Name at least two and explain how they would be measured.

---

### Critical Thinking Prompts

- Guo et al.'s critique of selection bias implies that most published results showing MAS outperforming single agents should be interpreted with caution. Does this mean that practitioners should default to single-agent architectures unless there is overwhelming empirical evidence for MAS? Or does the five-condition justification table (Chapter 1) provide sufficient non-empirical grounds for MAS selection in certain cases?

- The Project (baseline table) benchmark uses a single task instance run once for each configuration. What are the statistical limitations of a single-instance benchmark? What sample size and experimental design would be required to produce conclusions with sufficient statistical power to support a production deployment recommendation?

---
---

# Module 4.2 Chapter Quizzes
## Multi-Agent Systems: Design, Coordination, and Evidence-Based Evaluation

Submit your answers in D2L Brightspace. Your instructor controls when feedback is released. See the [Module 4 grading summary](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-4:-Overview#e-grade-weight-summary) for the published weights.

Each quiz has **5 questions**. Two attempts are permitted; your best score is retained.

---

## Chapter 1 Quiz — Why Multi-Agent Systems Exist

*Based on Reading Guide 1: Guo et al. (2024), Wooldridge & Jennings (1995), Hutchins (1995), Stone & Veloso (2000)*

---

**Question 1.** Guo et al. (2024) define LLM-based multi-agent systems as networks of agents that "perceive inputs, reason about tasks, and take actions" on complex, decomposable problems. A project manager asks whether to use a multi-agent system for drafting a one-page executive briefing. Which analysis most correctly applies Guo et al.'s framework?

A. A multi-agent system is appropriate because LLMs work best when their roles are divided — a researcher, a writer, and an editor are always better than a single generalist.

B. A multi-agent system is likely not justified for this task: a one-page briefing does not exceed a single agent's context window, does not require parallel execution, and can be drafted and critiqued within a single advanced agent's ReAct loop — coordination overhead would add latency and token cost with no measurable quality benefit.

C. A multi-agent system is appropriate because the briefing involves multiple domains of knowledge, which justifies task specialization even for short documents.

D. The decision cannot be made without knowing the underlying LLM's context window size, since context window capacity is the primary criterion for MAS selection.

---

**Question 2.** Wooldridge and Jennings (1995) identify sociability as one of the four defining properties of an intelligent agent. In an LLM-based multi-agent system, which mechanism most directly implements sociability?

A. The agent's ability to generate fluent natural language responses to user queries — a prerequisite for communicating with humans and other agents.

B. The agent's capacity to exchange structured messages, shared state updates, or tool call results with other agents in the system, enabling coordinated action toward a shared objective.

C. The agent's access to the internet and external APIs, which allows it to gather information on behalf of the multi-agent system.

D. The agent's instruction-following capability — the ability to execute tasks specified by a supervisor agent without requiring clarification.

---

**Question 3.** A research team needs to analyze 500 scientific papers for a literature review. Each paper must be read, summarized, and have its key claims extracted before cross-paper synthesis. Which pair of conditions from the chapter's five-condition table most directly justifies a multi-agent architecture here?

A. Task specialization and cross-agent quality control. 

B. Context window limitation and parallel execution. The corpus far exceeds any single context window, and per-paper extraction is independent, so subsets can be processed concurrently before synthesis. 

C. Scale beyond single-agent capability only, because 500 papers is simply a large workload. 

D. Context window limitation only, because parallelism is a convenience rather than a justification.


---

**Question 4.** Hutchins (1995) argues in *Cognition in the Wild* that complex cognitive work in human organizations is routinely distributed across individuals and artifacts, with no single participant holding all relevant information. Which structural property of a LangGraph supervisor-worker system most directly instantiates Hutchins' distributed cognition model?

A. The supervisor agent uses an LLM to reason, which distributes cognition across the LLM's billions of parameters — a form of distributed representation analogous to distributed organizational knowledge.

B. The shared state schema distributes information across all agents — no single agent holds the full task context simultaneously; the supervisor holds decomposition results, each worker holds only its sub-task, and the final response is assembled from all agents' contributions.

C. The LangGraph framework itself distributes computation across multiple CPU cores during graph compilation, paralleling how human organizations distribute physical labor.

D. The conditional edge routing function distributes decision-making between the supervisor agent and the Python runtime — a form of human-machine cognitive distribution.

---

**Question 5.** Guo et al. (2024) state that "coordination adds cost and complexity, so it should only be considered when the task has specific requirements that a single agent cannot handle well." A practitioner implements a four-agent system for a task that a single ReAct agent handles with 92% accuracy. The multi-agent system achieves 94% accuracy but requires 340% more tokens. Which response most correctly applies Guo et al.'s framework to this result?

A. The multi-agent system is clearly superior because it achieves higher accuracy, and accuracy is the primary criterion for production deployment.

B. The result is ambiguous and requires additional context: the 2-percentage-point accuracy gain must be evaluated against the deployment context's cost sensitivity, latency requirements, and whether the accuracy gain exceeds the threshold that justifies 340% coordination overhead in this specific use case.

C. The multi-agent system should be rejected because any coordination overhead ratio above 100% is economically unjustifiable in professional deployment.

D. The multi-agent system is clearly inferior because the 340% token increase exceeds the 2-point accuracy gain on any reasonable cost-benefit metric.

---

## Chapter 2 Quiz — How Do Agents Coordinate With One Another?

*Based on Reading Guide 2: Hong et al. (2024) MetaGPT, Stone & Veloso (2000), Wu et al. (2024) AutoGen*

---

Question 1. A team must produce a weekly market report. Data collection, cleaning, analysis, and drafting must happen in that order, and each stage's output is a well-defined table or text that the next stage consumes. Which coordination pattern fits best, and what is its main failure point?

A. Peer Collaboration Network. It is flexible, but outputs can contradict each other. 

B. Role-Based Sequential Pipeline. The stages depend on each other in a fixed order. A failure at any stage propagates forward. 

C. Market-Mechanism Allocation. It scales best, but the broker is a single point of failure. 

D. Hierarchical Supervisor-Worker. It is the only pattern that supports centralized quality control.

---

**Question 2.** Hong et al. (2024) describe MetaGPT's design principle of defining explicit input-output schemas for each agent role. A practitioner argues: "If we use capable LLMs, we don't need to specify schemas — the agents will figure out the format from context." Which response most precisely refutes this argument using Hong et al.'s framework?

A. Capable LLMs are inconsistent in their output formats across runs, making implicit schemas unreliable regardless of model capability.

B. Schema specification is not about LLM capability — it is about making inter-agent interfaces explicit and deterministic so that structural failures (parsing errors, format mismatches) are detectable at design time rather than discovered as silent runtime failures that corrupt downstream stages.

C. Schemas are required by the LangGraph API — add_conditional_edges() cannot route correctly without typed schema fields to inspect.

D. The practitioner is correct — with GPT-4 class models, implicit schemas are sufficient for most production use cases; explicit schemas are only necessary for smaller, less capable models.

---

**Question 3.** Stone and Veloso (2000) describe the contract net protocol as a coordination mechanism where tasks are advertised, agents bid for them, and a broker assigns them. The Market-Mechanism Allocation pattern in modern LLM-based MAS is described as "inspired by the contract net protocol." Which statement correctly identifies the most significant departure of modern LLM-based market-mechanism systems from the classical contract net protocol?

A. Modern systems use LLMs instead of rule-based agents, so the bidding logic is now probabilistic rather than deterministic — LLMs cannot provide formal bid values.

B. Modern systems typically lack a formal bidding language and structured bid evaluation mechanism; instead, task assignment is often based on capability declarations (system prompts) rather than dynamic, per-task competitive bids — eliminating the competitive allocation property that defines the classical protocol.

C. Modern systems run on cloud infrastructure rather than distributed robotics systems, which changes the latency profile but not the fundamental coordination mechanism.

D. Modern systems do not use a broker — the task queue is managed by the orchestration framework's scheduler, which assigns tasks randomly rather than based on agent capabilities.

---

**Question 4.** The chapter lesson states that the Peer Collaboration Network pattern is appropriate for "tasks where interdependencies are complex, non-linear, or not fully known at design time." A practitioner is designing a system to coordinate three LLM agents working on an open-ended strategic planning problem where the agents' conclusions may influence each other's reasoning. Which specific failure risk of the Peer Collaboration Network pattern must the practitioner address before deployment?

A. Sequential bottleneck — if one agent produces output faster than others, the pipeline will be rate-limited by the slowest agent, requiring load balancing.

B. Supervisor overload — without a central coordinator, no agent can decompose the task effectively, producing agents that work on overlapping sub-problems.

C. Emergent contradictory outputs — without explicit conflict resolution mechanisms, agents in a peer network may reach conclusions that contradict each other, and no architectural component exists to arbitrate; the system may present conflicting recommendations without a synthesis mechanism.

D. Context window saturation — peer collaboration networks share all messages across all agents, rapidly filling each agent's context window and degrading performance.

---



**Question 5.** Hong et al.'s MetaGPT evaluation shows that the role-based sequential pipeline produces higher-quality software artifacts than single-agent GPT-4 on HumanEval benchmarks. The chapter lesson warns that the sequential pipeline's specific failure point is "a failure at any stage propagates forward and may corrupt all subsequent stages." Which structural mechanism does Hong et al.'s MetaGPT implement to mitigate this propagation risk, and what is its limitation?

A. MetaGPT uses LLM self-correction at each stage — before passing output to the next agent, each agent is instructed to verify its own output for errors; the limitation is that self-correction is unreliable for logical errors that the generating agent cannot detect in its own reasoning.

B. MetaGPT uses a shared message pool that stores all agents' outputs, allowing downstream agents to reference any prior stage's output directly — mitigating some propagation failures by giving downstream agents access to the original upstream output, not only the immediately preceding stage's processed output; the limitation is that this creates a departure from strict sequential pipeline architecture and introduces the need to manage message pool growth.

C. MetaGPT uses human-in-the-loop checkpoints at each stage transition — a human reviewer approves each stage's output before it is passed forward; the limitation is that this eliminates the automation benefit that makes MAS valuable.

D. MetaGPT caps the number of revision cycles at each stage; the limitation is that the cap may stop the pipeline before a correctable error is fixed.


---

## Chapter 3 Quiz — The Three Orchestration Frameworks: LangGraph, AutoGen, and CrewAI

*Based on Reading Guide 3: LangGraph Documentation, Wu et al. (2024) AutoGen, Guo et al. (2024), CrewAI Documentation, LangChain Video*

---

**Question 1.** In a LangGraph supervisor-worker system, the supervisor node sometimes returns without writing a value to state["subtask"]. The worker node reads state.get("subtask") and, when it gets None, silently produces an empty result that is passed on. What is the architectural cause, and what is the structural fix?

A. The worker's prompt does not tell it how to handle None. Add that instruction. 

B. The state schema has no guarantee that the field is populated, and no node validates it before use. Declare the field in the schema, give it an explicit default, and add a validation check (or a conditional edge to an error handler) before the worker runs. 

C. compile() sometimes fails to pass state between nodes. Re-run compile(). 

D. The worker starts before the supervisor finishes. Add a delay.

---

**Question 2.** The LangGraph documentation distinguishes between `add_edge()` (deterministic routing) and `add_conditional_edges()` (dynamic routing). A practitioner building the the Guided Lab (Phase 2, logging step) system must route to either the specialist node or END depending on whether the specialist has completed its task. Which statement correctly explains why `add_conditional_edges()` is architecturally necessary rather than merely convenient for this routing decision?

A. `add_conditional_edges()` is required by the LangGraph API whenever a graph has more than two nodes — it is a structural requirement, not a design choice.

B. The routing decision depends on the runtime value of a state field (`state['specialist_output']`) that is only known after the supervisor node has executed — a deterministic edge cannot inspect runtime state, so conditional routing is architecturally required for any decision that depends on state values produced during execution.

C. `add_conditional_edges()` is more efficient than `add_edge()` because it avoids unnecessary node invocations — a deterministic edge would always invoke both the specialist and END nodes, doubling the execution cost.

D. The LangGraph compiler cannot validate `add_edge()` routing for graphs with cycles, so `add_conditional_edges()` must be used whenever the graph contains a loop back to an earlier node.

---

**Question 3.** Guo et al. (2024) recommend that "production deployments instrument multi-agent systems with full execution logging — recording every agent invocation, every message passed, and every state transition." A developer argues that logging adds latency and storage overhead that is not justified for a well-tested system. Which counter-argument most precisely applies Guo et al.'s recommendation?

A. Logging is required by enterprise compliance standards, making it a regulatory requirement rather than an optional engineering choice.

B. Even a well-tested system will encounter input distributions at runtime that differ from its test cases; execution logs are the only mechanism that allows a developer to diagnose whether an observed output failure arose from a coordination failure (an architectural issue) or a generation failure (a model capability issue) — without logs, these two failure types are indistinguishable from the final output alone.

C. Logging overhead is negligible for LLM-based systems because LLM inference latency dominates total execution time; the marginal cost of writing log entries is imperceptible relative to the inference calls.

D. Guo et al. recommend logging because multi-agent systems are inherently unreliable, so practitioners should always expect failures and treat logging as a mandatory incident response mechanism.

---

**Question 4.** A team must choose between CrewAI and LangGraph for a pipeline whose revision loop must be capped and whose every handoff must be logged for later review. Which assessment best applies the observability and customization dimensions?

A. CrewAI, because its role/goal definitions are easier to read and therefore easier to audit. 

B. LangGraph, because its explicit state schema and conditional edges let you log every state transition and enforce the revision cap in routing logic. CrewAI's higher-level abstractions give less direct control over, and visibility into, this flow unless you add custom logging. 

C. They are equivalent, since both can call Python's logging module. 

D. CrewAI, because it needs fewer lines of code and verbosity is the most important criterion.

---

**Question 5.** The LangChain video demonstrates two multi-agent architectures — swarm and supervisor — using LangGraph with Ollama. The supervisor architecture uses a routing LLM call to decide which specialist to invoke next. What is the specific architectural risk of using an LLM to make routing decisions, and what is the most robust structural mitigation?

A. LLM-based routing is slow because it requires an additional inference call per routing decision; the mitigation is to cache routing decisions for repeated queries to avoid redundant inference.

B. LLM-based routing is non-deterministic: the same state may produce different routing decisions across runs depending on the LLM's sampling behavior, making system behavior difficult to reproduce, test, and audit; the most robust mitigation is to implement routing as a deterministic Python function that inspects typed state fields rather than delegating the decision to an LLM — or to constrain the routing LLM to structured output (e.g., a JSON object with a `next_agent` field) and validate its output before acting on it.

C. LLM-based routing may route to agents that do not exist in the StateGraph, causing a KeyError at runtime; the mitigation is to add a try-except block around the routing function call.

D. LLM-based routing requires a more capable and expensive model than the specialist agents, increasing the cost of the supervisor node disproportionately; the mitigation is to use a smaller, faster model for routing decisions only.

---

## Chapter 4 Quiz — Coordination Failure Taxonomy

*Based on Reading Guide 4: Cemri et al. (2026) MAST, Wooldridge & Jennings (1995), Stone & Veloso (2000)*

---

**Question 1.** In a three-role pipeline (Researcher → Analyst → Critic), the critic approves analyst outputs even when they contain factual errors contradicting the research. Which MAST failure mode is this, and what is the correct mitigation?

A. "Ignored Other Agent's Input" — require the critic to explicitly reference the researcher's output in its evaluation.

B. "Incorrect Verification" — use multiple independent verifiers and require verification against a structured checklist that cross-references analyst claims against the research output.

C. "Disobey Task Specification" — use structured output schemas that enforce the required verification format.

D. "Reasoning-Action Mismatch" — add a step comparing the critic's stated plan to its executed action.

---

**Question 2.** A pipeline enters an infinite revision loop. The critic never approves the analyst's output. A practitioner proposes telling the critic to "be less strict" in its prompt. Which diagnosis and fix are correct?

A. Step Repetition. Remove the critic. 

B. Unaware of Termination Conditions. The routing logic has no exit other than approval. Add a revision_count state field and a hard stop in the routing function (for example, end after two revisions). A prompt change may lower the rejection rate but cannot guarantee termination. 

C. Loss of Conversation History. Add external memory. 

D. Disobey Role Specification. Narrow the critic's tools.

---

**Question 3.** Cemri et al. (2026) studied 150 interaction traces across six frameworks. Which statement best describes the MAST taxonomy's scope?

A. MAST covers all possible MAS failure modes exhaustively.

B. MAST's 14 failure modes were derived from systematic analysis of observed failures across multiple frameworks; the taxonomy is validated for coverage within that dataset but may not capture failure modes in future architectures.

C. MAST applies only to LangGraph-based systems.

D. MAST's three categories map one-to-one to the three frameworks (LangGraph, AutoGen, CrewAI).

---

**Question 4.** An analyst agent states in its reasoning trace: "I will focus on the three key findings from the research." It then produces output covering five unrelated topics. Under MAST, which failure mode is this, and what mitigation addresses it?

A. "Task Derailment" — insert periodic objective-check gates that compare output against the original task goal.

B. "Reasoning-Action Mismatch" — add a verification step that compares the agent's stated plan to its executed action and flags discrepancies before passing output downstream.

C. "Disobey Task Specification" — use structured output schemas that enforce the required format.

D. "Information Withholding" — design agents with explicit output schemas that mandate passing all relevant context forward.

---

**Question 5.** A pipeline completes a research task successfully, but the researcher agent continues executing — generating additional summaries, re-querying sources, and appending redundant content to the output. Which MAST failure mode is this, and what is the correct mitigation?

A. "Step Repetition" — track executed actions in a state log and halt after N identical steps.

B. "Premature Termination" — add a high-level objective verifier that checks whether the goal is satisfied.

C. "Unaware of Termination Conditions" — define explicit completion criteria in the task prompt and add a post-step check that evaluates whether those criteria have been met.

D. "Task Derailment" — insert objective-check gates to prevent drift from the original goal.

---

## Chapter 5 Quiz — Evidence-Based Benchmarking: When Does Multi-Agent Add Value?

*Based on Reading Guide 5: Wu et al. (2024) AutoGen, Hong et al. (2024) MetaGPT*

---

**Question 1.** A benchmark produces: Multi-agent pipeline — accuracy 4.2/5, tokens 18,400, latency 47s. Single ReAct agent — accuracy 3.9/5, tokens 4,200, latency 12s. What is the coordination overhead ratio, and how should it be interpreted?

A. (18,400 − 4,200) / 4,200 = 338%. The pipeline used 338% more tokens for a 7.7% accuracy gain. Whether this is justified depends on the deployment context — how much accuracy is worth relative to cost.

B. 18,400 / 4,200 = 438%. The pipeline used 4.38× more tokens, so it is always too expensive unless accuracy is the only criterion.

C. (4.2 − 3.9) / 4.2 = 7.1%. This measures accuracy improvement, not token overhead.

D. 47 / 12 = 3.9. Latency ratio is the correct metric because users care about speed more than cost.

---

**Question 2.** Wu et al.'s AutoGen paper shows MAS outperforms single-agent GPT-4 on code generation. What is the main limitation when generalizing these results to other tasks?

A. The results are invalid because Microsoft published the paper, creating a conflict of interest.

B. Code generation naturally decomposes into stages (spec → design → code → test) with clean handoffs between stages. Tasks that require holistic reasoning rather than decomposition may not show the same MAS advantage.

C. The evaluation is biased because single-agent GPT-4 is weaker than the multi-agent ensemble.

D. All published MAS benchmarks are unreliable, so practitioners must always run their own evaluations.

---

**Question 3.** A student's evaluation report concludes: "The multi-agent pipeline scored 4.1 vs. 3.8 for single-agent, but used more tokens and time. Both approaches have trade-offs depending on context." What is wrong with this as a formal recommendation?

A. Nothing — acknowledging trade-offs is a balanced, professional recommendation.

B. It describes trade-offs but never makes a decision. A formal recommendation must commit to a position (e.g., "MAS is warranted for this task class when [conditions]"), specify the boundary conditions under which that position holds, and state what would change it.

C. It fails to calculate the coordination overhead ratio, which is required before making any recommendation.

D. It needs to be longer — at least 300 words of analysis.

---

**Question 4.** MetaGPT benchmarks against both single-agent GPT-4 and another MAS framework (ChatDev). Why is comparing against another MAS framework valuable?

A. Conference reviewers require at least two baselines for publication.

B. It distinguishes "MAS is better than single-agent" from "this specific MAS design is better than other MAS designs." If MetaGPT outperforms ChatDev, the advantage is attributable to MetaGPT's specific architectural choices, not just multi-agent coordination in general.

C. It validates that the benchmark task is suitable for multi-agent systems.

D. More experimental conditions increase statistical power.

---

**Question 5.** A practitioner benchmarks a document classification system (10,000 docs/day): single-agent 91% accuracy, multi-agent 93%, coordination overhead 180%. Which recommendation is most appropriate?

A. MAS is warranted — 2-point accuracy gain always justifies overhead for enterprise use.

B. MAS is not warranted — 180% overhead exceeds the 40% threshold, so the architecture should be simplified.

C. MAS may be warranted if the 2-point accuracy gain translates to enough business value to justify the token cost at 10,000 docs/day. Calculate cost-per-classification, check latency requirements, and test whether single-agent prompt optimization could close the accuracy gap before committing to MAS.

D. The benchmark is insufficient — at least 30 trials are needed before any recommendation is possible.

---


Created: 07/23/2026 (C. Lizarraga) <br>
Updated: 10/14/2024 (C. Lizárraga)
