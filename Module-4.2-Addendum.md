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

**Chapter connection:** The lesson gives five reasons to test a multi-agent design. Read Guo et al. Section 3 first to see how agents share work. Use the other sources to connect the engineering choices to earlier research on coordination.

---

### Overview

Guo et al. (2024) describe how LLM-based agents take on roles, communicate, and coordinate. Look for what one agent sends and what the next agent does with it. Section 2.2 compares single-agent and multi-agent systems.

The earlier readings offer three ways to examine the same workflow. Wooldridge and Jennings describe an agent’s ability to interact. Hutchins examines how people and shared artifacts support a task. Stone and Veloso examine how agents coordinate. In the lab, look for a handoff, a shared record, and a rule for deciding who acts next.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Multi-agent system (MAS)** | Two or more agents that interact. The systems in this module cooperate on a shared task. |
| **Sociability** | Wooldridge and Jennings call this social ability. An agent can interact with other agents and potentially with people. |
| **Distributed cognition** | Hutchins' (1995) framework: complex cognitive work is distributed across multiple actors and artifacts rather than concentrated in a single mind; a theoretical antecedent to MAS design |
| **Decomposability** | The property of a task that allows it to be divided into distinct sub-tasks that can be assigned to and executed by specialized agents independently or with managed dependencies |
| **Context window limitation** | A model can process only a limited amount of information in one request. |
| **Task specialization** | Subtasks can call for different expertise, prompts, or tools. |
| **Parallel execution** | The condition where independent sub-tasks can run simultaneously across multiple agents, reducing total task completion time |
| **Cross-agent quality control** | One agent checks another agent’s work against criteria such as accuracy or source support. |
| **Coordination overhead** | The additional token cost, latency, and engineering complexity introduced by inter-agent communication — the price paid for MAS capabilities |
| **Inter-agent communication** | The mechanism by which agents exchange information, results, and instructions — ranging from shared state objects (LangGraph) to conversation messages (AutoGen) |

---

### Guiding Questions

**Section A — Guo et al. (2024): Section 3 — LLM-Based Multi-Agent Systems**

1. Choose two communication structures from Guo §3.3. For each, explain how one agent’s result reaches another and when the structure would help.

2. For each of the five conditions in the chapter table, explain how a team could help and what additional coordination it would require.

3. Guo §2.2 compares single-agent and multi-agent systems. Choose an application from §4. What evidence would convince you that a team performs better than one agent on that task?

4. For software engineering, scientific research, and social simulation (§4), identify one task that fits a condition in the chapter table. Explain the connection in each case.

5. Compare two implementations: agents update a shared record, or they exchange messages directly. What would you log in each case to trace a handoff that failed?

**Section B — Foundational Theory: Wooldridge & Jennings, Hutchins, Stone & Veloso**

6. Wooldridge and Jennings discuss agent communication languages. Identify one lab handoff where the receiving agent acts on what it receives. Compare that exchange with the use of a formal agent communication language (ACL).

7. In Hutchins’ example, identify one participant and one artifact. What plays a similar role in a LangGraph supervisor-worker workflow? Where does the comparison break down?

8. Choose two coordination mechanisms from Stone and Veloso. Preview the four patterns in the Chapter 2 table. Which pattern best matches each mechanism, and why?

---

### Critical Thinking Prompts

- Suppose a well-designed single agent outperforms a team on the same task. What does that tell you about implementation quality? Explain what the five conditions help you predict and what you still need to measure.

- Hutchins' distributed cognition framework was developed to describe human organizations, not computational systems. What limitations arise when applying a human-organization framework to LLM-based MAS? Which aspects of human coordination does the framework illuminate for MAS design, and which aspects does it fail to predict?

---

## Reading Guide 2 — Chapter 2: How Do Agents Coordinate With One Another?

**Sources covered:**
- Stone, P., & Veloso, M. (2000). Multiagent systems: A survey from a machine learning perspective. *Autonomous Robots, 8*(3), 345–383. *(Section 3, organization of the survey)*
- Wu, Q., et al. (2024). AutoGen: Enabling next-gen LLM applications via multi-agent conversations. *First Conference on Language Modeling*. *(Coordination model)*
- Hong, S., et al. (2024). MetaGPT: Meta programming for a multi-agent collaborative framework. *ICLR 2024*. *(Sections 1 and 3 — role specification and pipeline architecture)*

**Estimated study time:** ~20 minutes (Hong et al. Sections 1 and 3) + ~15 minutes (Stone & Veloso Section 3) + ~15 minutes (Wu et al. coordination model sections)

**Chapter connection:** Read Hong et al. first. Its software team provides an example for Phase 1 of the Guided Lab, where you specify roles and handoffs. Compare that workflow with coordination in the other two readings.

---

### Overview

When you choose among the four patterns, consider who has the information to act, which steps depend on each other, and what can still run if a handoff fails. Use Figure 3 in Hong et al. to follow a design through MetaGPT’s five roles. Section 3.2 shows how a shared message pool lets an agent consult earlier work. In Phase 1 of the Guided Lab, specify each role’s responsibility, input, output, and handoff condition.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Hierarchical Supervisor-Worker** | Coordination pattern where a central supervisor holds full task context, decomposes the task, delegates to specialized workers, and synthesizes their outputs; centralized authority, top-down communication |
| **Peer Collaboration Network** | Coordination pattern where agents communicate horizontally with no central coordinator; global behavior emerges from collective interaction; used in AutoGen's conversation model |
| **Role-Based Sequential Pipeline** | In the basic pattern, each stage sends its output to the next. Some implementations also give later stages access to earlier artifacts. |
| **Market-Mechanism Allocation** | Workers can compete for new assignments by bidding. A manager uses the bids to allocate each task. |
| **Input-output interface** | The precise specification of what data format an agent receives as input and produces as output — the contract between adjacent pipeline stages |
| **Handoff condition** | The criterion that determines when an agent's task is complete and its output ready to pass to the next agent — must be concrete and evaluable, not subjective |
| **Bottleneck** | A structural failure point in hierarchical patterns where the supervisor's processing speed or decomposition quality limits the entire system's throughput and correctness |
| **Emergent behavior** | Behavior in peer collaboration networks that is not specified in any individual agent's design but arises from the collective interaction of agents — difficult to predict and debug |
| **Contract net protocol** | In Smith’s protocol, a manager announces a task, receives bids, and awards the work. |
| **Role specification** | A description of a role’s responsibility, inputs, outputs, handoff condition, and likely failure modes. Use these fields in Phase 1 of the Guided Lab. |

---

### Guiding Questions

**Section A — Hong et al. (2024): MetaGPT, Sections 1 and 3**

1. What work does MetaGPT assign the Architect? Which artifacts does that role receive and produce? What could go wrong if the model writes outside its assigned role?

2. Pick a handoff between two MetaGPT roles. What does the receiving role expect to find in the output? Give an example of what the team can check about the format and what it must still check about the content.

3. Follow one artifact through Figure 3. Which role produces it, and which role depends on it? Where does the shared message pool give a later role access to earlier work?

4. Hong et al. evaluate MetaGPT on software engineering benchmarks. What specific task properties of software engineering make the role-based sequential pipeline the appropriate coordination pattern? Would a peer collaboration network be a better choice for the same task — why or why not?

5. The MetaGPT paper describes a "shared message pool" that stores all agents' outputs for cross-reference. How does this shared message pool differ from the strict one-directional pipeline described in the chapter lesson's Pattern 3 definition? Does this make MetaGPT a hybrid of two patterns?

**Section B — Stone & Veloso (2000): Section 3, Organization of the Survey**

6. In Section 3, Stone and Veloso organize systems by differences among agents and by whether they communicate. Choose two course patterns. In each, what information does one agent need from another before it can act?

7. In [Smith’s contract net](https://doi.org/10.1109/TC.1980.1675516), a manager announces a task and chooses among bids. What should workers include so the manager can compare bids? How might the time or cost of collecting them affect your design?

8. Compare the four patterns in terms of dependencies. For each, name one dependency and explain which work could continue if it were unavailable. How might that affect reliability as the system grows?

**Section C — Wu et al. (2024): AutoGen's Coordination Model**

9. Compare two agents exchanging messages directly with Wu et al.’s group chat, where a manager can select the next speaker. Who controls each turn? Which course pattern best describes each arrangement, and why?

10. AutoGen's termination condition is defined as a function applied to incoming messages (e.g., `is_termination_msg=lambda x: 'APPROVED' in x.get('content', '')`). What coordination risk does this termination mechanism introduce if the 'APPROVED' string appears in a context that does not represent genuine task completion?

---

### Critical Thinking Prompts

- Describe a task where a supervisor becomes a bottleneck and peers could coordinate directly. Which handoff causes the delay? Explain what changing the instructions might improve and what would require changing who can talk to whom.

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

The three frameworks make different parts of a workflow visible. LangGraph shows nodes and routes. The AutoGen reading shows agents exchanging messages. CrewAI names each role, goal, and task. To explain a failure in any of them, trace what one agent produced and what the next one actually received. Phase 2 of the Guided Lab puts this into practice with handoff logs.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **StateGraph** | A LangGraph builder for connecting nodes that read and update state. |
| **TypedDict state schema** | In the lab, a Python TypedDict names the fields held in state. Declaring a field does not check its value at runtime. |
| **add_node()** | LangGraph API call that registers an agent function as a named node in the StateGraph |
| **add_edge()** | Connects a source node to a fixed destination. |
| **add_conditional_edges()** | Registers a routing function. Its result selects the next destination. |
| **compile()** | LangGraph API call that validates the graph structure and returns an executable application object |
| **AssistantAgent** | AutoGen's primary agent class; an LLM-backed agent with a defined system message; communicates via natural language messages |
| **UserProxyAgent** | AutoGen's human-proxy agent class; manages termination conditions and may initiate conversations or relay human input |
| **Conversation history** | AutoGen's implicit state model; context is maintained as a growing list of message objects rather than a typed state schema |
| **Process.sequential** | Runs the crew’s tasks in their listed order. Each task has an assigned agent. In the project, a Python loop outside the crew controls revisions. |
| **Observability** | The degree to which a framework exposes the internal state and communication trace of a running multi-agent system — critical for debugging and audit |
| **Conditional edge routing** | A LangGraph mechanism where a Python function inspects the current state and returns a string key that maps to the next node — enabling dynamic, state-dependent control flow |

---

### Guiding Questions

**Section A — LangGraph Documentation: Multi-Agent Architectures and Multi-Agent Supervisor**

1. Trace one state field from a supervisor to a worker. Who writes it, who reads it, and what should the workflow do if the field is empty?

2. Compare a fixed edge with a conditional edge. In the lab, which Critic outcomes lead to another Analyst draft, and which end the run? Explain how the revision count affects that decision.

3. The Multi-Agent Supervisor documentation describes a supervisor-worker pattern. In this pattern, the supervisor node calls an LLM to determine which worker to invoke next. What is the specific risk of letting the LLM decide routing, compared to implementing routing as a deterministic Python function? Under what conditions is LLM-based routing justified despite this risk?

4. LangGraph's `compile()` step validates graph structure before execution. What categories of structural errors does compilation catch at graph-definition time that would otherwise only fail at runtime? Why does catching errors at compile time (rather than runtime) matter for production deployments?

5. Construct your five-API cheat sheet based on the documentation: for each of the five core LangGraph API calls (StateGraph, add_node, add_edge, add_conditional_edges, compile), write: the API call syntax, what it does, one parameter that requires careful attention, and one common error associated with it.

**Section B — AutoGen (Wu et al., 2024): Sections 1–3**

6. In Wu et al.’s example, what does the UserProxyAgent do, and when can it involve a person? Compare its role with the AssistantAgent’s role in the same conversation.

7. Follow a handoff in the AutoGen conversation and in the LangGraph example. Which messages or state fields does the receiving agent see? What would you inspect in each system if an expected detail were missing?

8. Compare a chat that stops when a message contains APPROVED with the lab’s rule for the Critic’s first nonblank line. How would each handle “NOT APPROVED”? Which message or value would you inspect to explain the result?

**Section C: Handoff logging (course exercise; Guo et al. provide background)**

9. The final report is missing evidence. Which entries in your lab log would help you tell whether the Researcher supplied the evidence and whether the Analyst received it? What would you still need to inspect?

**Section D: CrewAI processes**

10. CrewAI's abstraction model allows agent roles and goals to be specified in natural language (e.g., `role='Researcher'`, `goal='Gather and summarize relevant information'`). What does this level of abstraction make difficult to control precisely, and what does it make easier? Under what deployment context would CrewAI's natural-language specification be preferable to LangGraph's explicit Python-based routing?

---

### Critical Thinking Prompts

- The Project requires you to compare LangGraph and CrewAI on four dimensions: implementation verbosity, observability, customization flexibility, and developer experience. Which of these four dimensions is most important for a production deployment in a regulated enterprise context (e.g., healthcare, finance), and what evidence from the documentation supports your ranking?

- LangGraph's compilation step validates graph structure but cannot validate the semantic correctness of agent behavior — it cannot check whether a supervisor LLM will actually route correctly, or whether a specialist agent will produce output in the expected format. What does this limitation imply about the adequacy of unit testing for LangGraph systems? What additional testing methodology is required?

---

## Reading Guide 4 — Chapter 4: Coordination Failure Taxonomy — The MAST Framework

**Sources covered:**
- Cemri, M., et al. (2025). Why do multi-agent LLM systems fail? *Advances in Neural Information Processing Systems, 38*. *(Sections 1 and 4 — MAST taxonomy)*
- Wooldridge, M., & Jennings, N. R. (1995). Intelligent agents: Theory and practice. *(Coordination and cooperation sections)*
- Stone, P., & Veloso, M. (2000). Multiagent systems: A survey from a machine learning perspective. *(Section 3, organization of the survey)*
- Wu, Q., et al. (2024). AutoGen. *(Failure analysis sections)*

**Estimated study time:** ~20 minutes (Cemri et al. Sections 1 and 4) + ~15 minutes (targeted sections from Wooldridge & Jennings, Stone & Veloso)

**Chapter connection:** Reading 5 introduces the terms for your peer discussion. For the workflow you propose, identify at least two MAST failure modes and describe a structural mitigation for each. If you also suggest a change to the prompt, explain what could still go wrong.

---

### Overview

Cemri et al. group 14 observed failure modes under system design, inter-agent misalignment, and task verification. Use the trace to tell them apart. For example, a Critic might skip a check entirely or perform the check and reach the wrong conclusion. Those failures call for different fixes. A prompt can specify what to check. A workflow can require the Critic to record its evidence before the draft moves on.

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

**Section A — Cemri et al. (2025): Sections 1 and 4 — MAST Taxonomy**

1. Cemri et al. organize MAST failures into three categories: system design issues, inter-agent misalignment, and task verification failures. For each category, identify the pipeline design phase at which preventive interventions are most effective — design time, implementation time, or runtime — and justify your answer.

2. Choose one failure mode. When could you prevent it, and when could you detect it? What might clearer instructions improve? What could the workflow check?

3. Compare a system that omits a check with one that performs the check incorrectly. Give one example of each. What evidence would help you distinguish them?

4. Read the summary in Section 1. How did the authors develop MAST and check whether annotators applied its labels consistently? Sections 3.1 and 3.2 give more detail. What would you still need to check before using those labels in a different system?

5. An Analyst changes the draft after each rejection. The workflow checks for approval but never checks how many revisions have finished. Which failure mode best explains why execution continues? Where would you enforce a stop?

**Section B — Classical Theory: Wooldridge & Jennings and Stone & Veloso**

6. Wooldridge and Jennings (1995) define cooperation as "agents acting together to achieve a shared goal" and coordination as "managing the interdependencies among agents' activities." In a supervisor-worker LangGraph system, provide one concrete example of a cooperation failure (agents not working toward the shared goal) and one coordination failure (interdependencies not managed correctly). Are these the same failure?

7. Stone and Veloso (2000) describe the "joint intentions" problem: for agents to coordinate effectively, they must share not just goals but also a model of each other's intentions and capabilities. How does this problem manifest as an inter-agent misalignment failure in an LLM-based MAS? Specifically, what happens when two agents have different implicit assumptions about the format of the handoff output?

8. Choose a failure mode that could make a final report inconsistent. Which handoff would you examine, and what would count as evidence? Explain how individually plausible actions could lead to an incoherent team result.

---

### Critical Thinking Prompts

- The MAST taxonomy classifies 14 failure modes, but a given execution failure may exhibit characteristics of multiple categories simultaneously. Design a concrete MAS failure scenario that implicates all three MAST categories simultaneously, and describe the minimal set of structural interventions required to address all three simultaneously.

- The chapter lesson states that diagnosing coordination failures requires reading the execution log rather than the agent prompts or configuration. What specific information in the execution log allows a practitioner to distinguish a system design issue (Category 1) from an inter-agent misalignment (Category 2) when both produce similar observable symptoms (e.g., incorrect final output)?

---

## Reading Guide 5 — Chapter 5: Evidence-Based Benchmarking — When Does Multi-Agent Add Value?

**Sources covered:**
- Gao, M., et al. (2025). Single-agent or Multi-agent Systems? Why Not Both? arXiv:2505.18286.
- Optional: Wu et al. (2024) AutoGen and Hong et al. (2024) MetaGPT, evaluation sections, as examples of published benchmarking.

**Estimated study time:** ~25 minutes (Gao et al.) + optional  ~15 minutes

**Chapter connection:** The four-dimension evaluation in this chapter is applied in the Project's single-agent baseline. Read Gao et al. before running the baseline.

---

### Overview

Gao et al. compared teams and single agents on specific benchmarks. A team’s advantage varied with the task and the underlying model. Use four measures from the lesson to interpret a comparison: task accuracy, total tokens, elapsed time, and coordination overhead. Keep the two token calculations separate.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Coordination share** | Tokens spent on agent-to-agent communication (delegating, checking in, combining results) ÷ total tokens used | 
|  **Relative token cost** | (Multi-agent total tokens − single-agent total tokens) ÷ single-agent total tokens |
| **Task accuracy rubric** | A defined scoring scale (1–5 in Module 4) for evaluating output quality: 1=incorrect/hallucinated; 2=partially correct; 3=correct but incomplete; 4=complete; 5=complete, well-structured, and evidence-grounded |
| **Wall-clock latency** | The elapsed time from first agent invocation to final response delivery — includes all inter-agent communication, LLM inference calls, and state transitions |
| **Single-agent ReAct baseline** | A single advanced ReAct agent using the same underlying LLM as the multi-agent pipeline — the controlled comparison condition for benchmarking MAS value |
| **Qualified recommendation** | An evidence-based conclusion that states whether MAS is warranted for the tested task class, cites specific metric values, acknowledges limiting conditions, and specifies threshold values that would change the recommendation |
| **Selection bias in benchmarks** | A result from tasks that divide neatly into stages may give a misleading picture of performance on tasks that require a different kind of reasoning. |
| **Coordination overhead breakeven** | The task accuracy improvement at which the coordination overhead ratio is justified; if MAS accuracy > single-agent accuracy by less than [threshold], the coordination cost is not worthwhile |

---

### Guiding Questions

**Section A: Gao et al. and the course benchmark**

1. Gao et al. report that the multi-agent advantage narrows as LLMs improve. What does this imply for a benchmark run once on a current model? How might the result change with a weaker or stronger model?
2. The paper finds multi-agent systems can underperform single agents on simple tasks. Which of the five justification conditions from Chapter 1 would you check first, and why?
3. Why must the single-agent baseline use the same model and topic as the multi-agent system? What would the comparison measure if it did not?
4. Use the team and single-agent token totals to calculate relative token cost. What additional count would you need for coordination share? Explain how each measure could affect your recommendation.
5. Write one qualified recommendation and one "both have merits" hedge for the same result. Identify the three elements the recommendation contains that the hedge lacks.



**Section B: Interpreting published comparisons (Hong et al., optional example)**

6. Hong et al. report code-generation results on HumanEval and MBPP. What do these tests check? What would you measure before relying on a similar workflow for another task?

7. What can you learn by comparing MetaGPT with another team, such as ChatDev? What would you need to hold fixed to attribute a difference to a particular design choice?

**Section C: Course questions on benchmark design**

8. Suppose a benchmark includes only tasks that divide neatly into subtasks. What other tasks would you add to test whether a team’s advantage holds?

9. The chapter lesson specifies that the Project (qualified recommendation) requires a specific, evidence-based recommendation — not a 'both approaches have merits' conclusion." What is the analytical difference between a qualified recommendation and a hedge? Write one example of each for the following result: multi-agent pipeline scores 4.1/5 accuracy vs. single agent's 3.8/5 accuracy, with a coordination overhead ratio of 280%.

10. Alongside relative token cost, what would you measure about latency, answer quality, and the work needed to maintain the system? Explain which matters most for the task you chose.

---

### Critical Thinking Prompts

- Consider a result from tasks chosen because they divide neatly into stages. What evidence would persuade you that the result applies to a task in your workplace?

- What can one run of each system tell you? Identify another task and a reason to repeat a task. What evidence would you need before acting on a small difference in scores?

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

**Question 1.** A project manager wants a one-page briefing based on one short memo. It fits in the model’s context window, and the task calls for no independent review. Which design would you try first?

A. Assign a specialist to each topic in the memo before combining their responses.

B. Assign one agent to each writing stage to keep drafting and editing separate.

C. Start with one agent to draft and review the briefing from the supplied memo.

D. Measure the context window first and use its size to choose how many agents to deploy.

---

**Question 2.** Wooldridge and Jennings call the ability to interact with others social ability, or sociability. Which observation shows that two agents coordinated on a shared task?

A. A writer follows a stored set of instructions to prepare its draft.

B. A researcher queries an external database and displays the result.

C. A writer answers a reader’s question in clear, fluent language.

D. A researcher shares a finding and a writer uses it in the draft.

---

**Question 3.** A team is reviewing 500 papers that together exceed the available context window. Each paper can be summarized and its claims extracted independently. Synthesis begins after extraction. Which two conditions best fit this design?

A. Context window limitation and parallel execution.

B. Scale beyond one agent’s capacity and cross-agent quality control.

C. Context window limitation and task specialization.

D. Task specialization and cross-agent quality control.

---

**Question 4.** In a LangGraph supervisor-worker system, which example best illustrates Hutchins’ idea that cognitive work can be distributed across people and the artifacts they use?

A. Workers enter findings in a shared record that the supervisor consults to assemble the result.

B. The supervisor’s model represents information across the parameters it uses to draft a plan.

C. A routing function selects the next node by reading a condition in the program.

D. The computer schedules work on several processors while the supervisor runs.

---

**Question 5.** A single ReAct agent achieves 92% accuracy. A four-agent team achieves 94% on the same test and uses 340% more tokens. What else would help you decide whether to use the team?

A. Treat the additional tokens as messages between agents and optimize only their handoffs.

B. Weigh the value of the accuracy gain against token costs and the response time the task allows.

C. Estimate the token budget from the team’s accuracy and select the design with the higher score.

D. Compare the percentage increase in tokens directly with the percentage-point gain in accuracy.

---

## Chapter 2 Quiz — How Do Agents Coordinate With One Another?

*Based on Reading Guide 2: Hong et al. (2024) MetaGPT, Stone & Veloso (2000), Wu et al. (2024) AutoGen*

---

**Question 1.** A team must produce a weekly market report. Data collection, cleaning, analysis, and drafting must happen in that order, and each stage's output is a well-defined table or text that the next stage consumes. Which coordination pattern fits best, and what is its main failure point?

A. Role-Based Sequential Pipeline. A cleaning error can carry into analysis and drafting.

B. Hierarchical Supervisor-Worker. A supervisor can become a bottleneck when combining findings.

C. Peer Collaboration Network. Specialists may submit conflicting interpretations of the market data.

D. Market-Mechanism Allocation. Waiting for bids can delay the start of each assignment.

---

**Question 2.** A developer suggests letting each MetaGPT role choose its own output format. What does an explicit input-output schema let the team agree on before a run and check during it?

A. Decide whether each reported finding is accurate by checking its field type.

B. Infer the handoff format from earlier examples and accept outputs that appear similar.

C. Choose which role acts next by counting how many fields the output contains.

D. Define the fields each stage expects and validate the output at the handoff.

---

**Question 3.** A dispatcher assigns each incoming task using specialties that workers registered at startup. How would assignment differ under the classic contract net?

A. Workers would claim jobs from a queue in the order they became available.

B. The dispatcher would rotate assignments among workers with matching specialties.

C. Workers could bid on each new task, and the manager would choose among the bids.

D. The dispatcher would use the stored profiles to rank the workers for each job.

---

**Question 4.** Three peer agents develop a strategic plan. Each can revise its recommendation after reading the others’ findings. Which risk should the team address when combining the recommendations?

A. A fixed sequence can leave the last stage waiting for the first to finish.

B. Peers can produce conflicting recommendations without a rule for resolving disagreements.

C. A central supervisor can become overwhelmed by requests to assign the next step.

D. Broadcasting every message can fill the context even when only two peers need it.

---



**Question 5.** A design passed to a MetaGPT engineer contains an error. How can the engineer check the original requirements, and what must the system manage as more artifacts accumulate?

A. Ask the previous role to recall the requirements and track the length of its answer.

B. Consult earlier artifacts in the shared message pool and select the messages relevant to the task.

C. Wait for a human to review every handoff and track the time spent awaiting approval.

D. Count the revisions to the design and stop checking once the configured limit is reached.

---

## Chapter 3 Quiz — The Three Orchestration Frameworks: LangGraph, AutoGen, and CrewAI

*Based on Reading Guide 3: LangGraph Documentation, Wu et al. (2024) AutoGen, Guo et al. (2024), CrewAI Documentation, LangChain Video*

---

**Question 1.** A supervisor finishes without writing a subtask. The worker reads state.get("subtask"), receives None, and passes on an empty result. Which change addresses the handoff?

A. Check for a usable subtask before starting the worker and route missing work to an error handler.

B. Compile the graph again after the supervisor completes each assignment.

C. Ask the worker to infer its assignment when it receives an empty value.

D. Give the worker more time before it reads the supervisor’s result.

---

**Question 2.** The Critic has returned a verdict. Why does the guided lab use a conditional edge after the Critic?

A. A fixed edge would start every possible draft revision at the same time.

B. The graph has several agents, each of which must have a separate incoming route.

C. The next step depends on the verdict and how many revisions have already finished.

D. The graph includes a cycle, so each edge in the cycle must be conditional.

---

**Question 3.** A tested pipeline produces an inaccurate report on a new topic. What can a handoff log tell you that the final report alone cannot?

A. How to bound storage and latency without measuring the logging process.

B. Whether every factual claim is supported without consulting the underlying evidence.

C. Whether the final answer would satisfy the criteria for any future input.

D. Where the first unexpected result appeared and what the next agent received.

---

**Question 4.** The team wants to see the revision rule in the workflow graph and trace each handoff. Which design exposes that rule directly?

A. CrewAI with agents whose role descriptions mention the revision limit.

B. Either framework with a logger that records only the final report.

C. CrewAI with a sequential task list ordered by when each role first acts.

D. LangGraph with a conditional edge that reads the verdict and revision count.

---

**Question 5.** In the supervisor example, the same state sometimes sends work to different specialists. The team already knows the selection rule. How can it make routing repeatable?

A. Catch unknown specialist names and ask the routing model to choose again.

B. Implement the selection rule in a Python function that reads the relevant state fields.

C. Use a faster model for routing and record the time taken by each choice.

D. Cache the last model response and reuse it whenever the user asks a similar question.

---

## Chapter 4 Quiz — Coordination Failure Taxonomy

*Based on Reading Guide 4: Cemri et al. (2025) MAST, Wooldridge & Jennings (1995), Stone & Veloso (2000)*

---

**Question 1.** In the Researcher → Analyst → Critic workflow, the Critic compares a reported number with its source and records a match. The numbers actually differ. Which diagnosis and change best fit?

A. Reasoning-Action Mismatch. Compare the Critic’s written plan with the steps it took.

B. Incorrect Verification. Check the two values side by side and record any discrepancy.

C. Ignored Other Agent’s Input. Require an acknowledgment when the Critic receives the source.

D. Disobey Task Specification. Require the Analyst to put all numbers in a standard format.

---

**Question 2.** The Critic keeps rejecting a draft. The Analyst makes a different change each time. The workflow checks only for approval. Which diagnosis and change best fit?

A. Unaware of Termination Conditions. Count completed revisions and stop at the limit.

B. Disobey Role Specification. Restrict which tools the Critic can use during review.

C. Step Repetition. Detect identical edits to the draft and interrupt repeated work.

D. Loss of Conversation History. Restore prior drafts before the Analyst edits again.

---

**Question 3.** What does the MAST study by Cemri et al. (2025) tell us about possible failures in a new multi-agent system?

A. The reported proportions let us predict the most likely failure before seeing a trace.

B. The framework name determines which of the three categories applies to a trace.

C. The observed patterns give us a starting point. A new system may reveal others.

D. A matching frequency in the new system would establish that the cause is the same.

---

**Question 4.** The Analyst posts a plan: “I will focus on the three key findings from the research.” Its draft then covers five unrelated topics. Which diagnosis and check most directly match this trace?

A. Disobey Task Specification. Validate the format of the Analyst’s document.

B. Information Withholding. Require the Researcher to list every source it used.

C. Task Derailment. Track changes in the team’s objective across several handoffs.

D. Reasoning-Action Mismatch. Compare the Analyst’s stated plan with its draft.

---

**Question 5.** A pipeline completes a research task successfully, but the researcher agent continues executing — generating additional summaries, re-querying sources, and appending redundant content to the output. Which MAST failure mode is this, and what is the correct mitigation?

A. Premature Termination. Check the original objective before accepting completion.

B. Task Derailment. Check whether each new action still addresses the original objective.

C. Unaware of Termination Conditions. Specify when the task is complete and check after each step.

D. Step Repetition. Detect when an action repeats without advancing the task.

---

## Chapter 5 Quiz — Evidence-Based Benchmarking: When Does Multi-Agent Add Value?

*Based on Reading Guide 5: Gao et al. (2025); Wu et al. and Hong et al. provide optional benchmark examples*

---

**Question 1.** The team scores 4.2/5, uses 18,400 tokens, and takes 47 seconds. A single ReAct agent scores 3.9/5, uses 4,200 tokens, and takes 12 seconds. What is the relative token cost, and what do the results tell you?

A. 77% more tokens for a gain of 0.3 points. Use the team’s total as the denominator.

B. 438% more tokens for a gain of 0.3 points. Use the ratio of team tokens to baseline tokens.

C. 292% more tokens for a gain of 0.3 points. Use the increase in elapsed time.

D. 338% more tokens for a gain of 0.3 points. Weigh that gain against the added cost and time.

---

**Question 2.** A team performs well on coding tasks that split into stages. What should you check before using this result to choose a system for another task?

A. Whether the published team produced a longer answer than the single agent.

B. Whether both tasks can use the programming language used for the benchmark.

C. Whether the new task has similar dependencies and benefits from the same handoffs.

D. Whether the same organization published the benchmarks for both tasks.

---

**Question 3.** A student's evaluation report concludes: "The multi-agent pipeline scored 4.1 vs. 3.8 for single-agent, but used more tokens and time. Both approaches have trade-offs depending on context." What is wrong with this as a formal recommendation?

A. It needs a fuller description of the trade-offs before the reader can compare the two systems.

B. It needs a coordination-share estimate calculated from the two reported accuracy scores.

C. It needs a longer discussion of the two designs before it can report the scores.

D. It needs a decision, the conditions for that decision, and a result that would change it.

---

**Question 4.** MetaGPT is compared with both a single agent and another multi-agent system, ChatDev. What does the team-to-team comparison establish?

A. It establishes that the benchmark works equally well for tasks outside software engineering.

B. It shows how MetaGPT performed against another team on the tested task.

C. It identifies which individual handoff produced the difference between the teams.

D. It increases the number of repeated measurements for the original single-agent baseline.

---

**Question 5.** A service classifies 10,000 documents a day. One agent achieves 91% accuracy. A team achieves 93% and uses 180% more tokens than the single agent. Which recommendation fits these results?

A. Compare the value of avoided errors with cost and latency, and test whether one agent can close the gap.

B. Postpone any recommendation until both systems have completed exactly thirty benchmark trials.

C. Reject the team because its 180% increase exceeds the course’s 40% coordination-share cue.

D. Adopt the team once the score reaches 93%, using daily volume as evidence of savings.

---


Created: 07/23/2026 (C. Lizarraga) <br>
Updated: 10/14/2024 (C. Lizárraga)
