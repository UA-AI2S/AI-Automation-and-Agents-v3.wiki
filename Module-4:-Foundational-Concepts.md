## a. Chapter 1: Intro to Multi-Agent Systems

### i. Chapter 1 Lesson (~15 minutes)

**What Is a Multi-Agent System?**

A **multi-agent system (MAS)** has two or more agents that interact. In this course they cooperate on a shared task. A Researcher might gather material for an Analyst, who drafts a response for a Critic to review. Giving each agent a focused role can improve quality or reliability. You’ll test when the result is worth the extra work.

The idea predates large language models. Wooldridge and Jennings (1995) describe *social ability*, called sociability in this course. An agent can interact with other agents and potentially with people. Hutchins (1995) showed how people and the artifacts they use, such as shared records, can carry out cognitive work together. Stone and Veloso (2000) survey ways agents coordinate and communicate, including in robotics. Guo et al. (2024) examine how agents built around language models take on roles and exchange information.

**When might a team help?**

| Condition | What to test |
| :-- | :-- |
| **Context window limitation** | If the material exceeds one request, can workers handle separate sections and combine their findings without losing important connections? |
| **Task specialization** | Do different roles benefit from different expertise, prompts, or tools? Compare the team’s output with what one agent produces. |
| **Parallel execution** | Can independent subtasks run at the same time? Measure whether that saves time once the results are combined. |
| **Cross-agent quality control** | Give a second agent a specific check, such as comparing a draft with its sources. Does it catch errors a single agent’s review missed? |
| **Scale beyond single-agent capability** | As volume or complexity grows, can a team complete work that one agent struggles to finish reliably? |

### ii. Learning Resources

* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://doi.org/10.1017/S0269888900008122) ([Module 1 summary](Module-1:-Intelligent-Agents-(book-summary))). The knowledge engineering review, 10(2), 115-152.
* Stone, P., & Veloso, M. (2000). [Multiagent systems: A survey from a machine learning perspective](https://link.springer.com/article/10.1023/A:1008942012299). Autonomous Robots, 8(3), 345-383.
* Hutchins, E. (1995). [Cognition in the Wild](https://www.ida.liu.se/~nilda08/CST-papers/Hutchins.pdf). MIT press.
* Guo, T., Chen, X., Wang, Y., Chang, R., Pei, S., Chawla, N. V., ... & Zhang, X. (2024). [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680). arXiv preprint arXiv:2402.01680.

**Reading 1: Guo et al. [Large language model based multi-agents: A survey of progress and challenges](https://arxiv.org/pdf/2402.01680)**. arXiv preprint arXiv:2402.01680. (~15 minutes)

+ Read Section 3 and skim section 4 to see some applications of LLM-based multi-agent systems in the real world. Extract:
+ How do autonomous agents communicate with each other to coordinate their work?
+ How do multi-agent systems mirror or relate to the way humans collaborate to solve real-world problems?


### iii. Chapter 1 Quiz

***

## b. Chapter 2: How do agents coordinate with one another?

### i. Chapter 2 Lesson

To compare coordination patterns, trace one piece of work. Who assigns it? Who needs the result? What happens if the handoff fails?

**Pattern 1: Hierarchical Supervisor-Worker**

- **Coordination and communication:** A supervisor breaks down the task, sends assignments to workers, and combines their results.
- **Good for:** Work with clear subtasks that need a central decision or quality check.
- **Failure point:** If the supervisor assigns the wrong subtasks, the workers can do their jobs well and still miss the goal. Workers can also finish faster than the supervisor can review their results.
- **Practical example:** In LangGraph, a research supervisor can assign literature search, data analysis, and writing to specialists, then combine their results.

**Pattern 2: Peer Collaboration Network**

- **Coordination and communication:** Peers exchange findings directly with agents they are connected to. They may also read a shared task brief. No supervisor assigns every step.
- **Good for:** Open-ended work where one specialist’s discovery can change what another needs to investigate.
- **Failure point:** As more peers exchange messages, it gets harder to trace a decision. Without a way to resolve disagreements, peers may deliver conflicting conclusions.
- **Practical example:** Two AutoGen agents can discuss a research problem directly. Other AutoGen arrangements use a manager to choose the next speaker.

**Pattern 3: Role-Based Sequential Pipeline**

- **Coordination and communication:** In a basic pipeline, each role receives the previous stage’s output, does its part, and passes the result forward.
- **Good for:** Tasks with distinct stages and a clear handoff, such as moving from a design to an implementation.
- **Failure point:** An unchecked error can carry into later stages. One report waits for each stage in turn. With several reports in progress, the slowest stage can limit how often a report finishes.
- **Practical example:** MetaGPT models five roles: Product Manager → Architect → Project Manager → Engineer → QA Engineer. Later roles can also consult earlier artifacts. The guided lab includes a different variation: its Critic can send a draft back to the Analyst for up to two revisions.

**Pattern 4: Market-Mechanism Allocation**

- **Coordination and communication:** In the classic contract net, a manager announces a task. Available workers can bid, and the manager awards the task based on those bids.
- **Good for:** Tasks that call for different skills when worker availability changes from one assignment to the next.
- **Failure point:** Collecting bids adds messages and time. If the design uses one permanent broker, its failure can stall assignments. Repeated awards to the same worker can also create a backlog.
- **Practical example:** Workers handling incoming jobs can bid based on their specialty and current workload. [Smith’s contract net protocol](https://doi.org/10.1109/TC.1980.1675516)

### ii. Learning Resources

* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling.
* Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf). In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275).

**Reading 3: Hong, S., Zhuge, M., Chen, J., Zheng, X., Cheng, Y., Wang, J., ... & Schmidhuber, J. (2024, May). [MetaGPT: Meta programming for a multi-agent collaborative framework](https://proceedings.iclr.cc/paper_files/paper/2024/file/6507b115562bb0a305f1958ccc87355a-Paper-Conference.pdf)**. In International Conference on Learning Representations (Vol. 2024, pp. 23247-23275). 

+  Read Section 1: Introduction and Section 3: MetaGPT: A Meta-Programming Framework. (~20 minutes)
+ Section 3 shows how standard operating procedures (SOPs) guide each role and how agents share artifacts such as diagrams.
+ In Figure 3, follow the Architect’s design to the Project Manager. What does the Engineer receive?

### iii. Chapter 2 Quiz

***

## c. Chapter 3: The Three Orchestration Frameworks — LangGraph, AutoGen, and CrewAI

### i. Chapter 3 Lesson

Suppose the Critic sends a draft back. Where would you look to find out who receives it next? In the LangGraph lab, follow the edge in the graph. In the AutoGen reading, follow the conversation and the rule for choosing a speaker. In the CrewAI project, follow the tasks and the Python loop that runs them.

<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Three-Orchestration-Frameworks.png" width="700" alt="Three orchestration frameworks compared in the table below">

| Framework | How work moves | What you can inspect | What takes extra work |
|---|---|---|---|
| LangGraph | Nodes read shared state and return updates. Fixed or conditional edges lead to the next step. | The graph shows possible routes. Log the state and routing decision to see which path a run actually took. | You write the state definition, routing rules, and handoff checks. |
| AutoGen (Wu et al., 2024) | Agents exchange messages directly or in a group where a manager can select the next speaker. | Conversation history shows what participating agents said. | To explain why a particular agent acted, inspect the speaker-selection or termination rule as well. |
| CrewAI | Give agents roles, goals, and backstories. A sequential crew runs tasks in their listed order; a hierarchical process can delegate through a manager. | A role such as Researcher and a goal such as gathering evidence make the division of work easy to read. | In this project a Python loop decides whether to revise or finish. Log the task result and the loop’s decision to trace a handoff. |

### ii. Learning Resources

* LangChain [Multi-Agent Guide](https://docs.langchain.com/oss/python/langchain/multi-agent)
* Wu, Q., Bansal, G., Zhang, J., Wu, Y., Li, B., Zhu, E., ... & Wang, C. (2024, August). [Autogen: Enabling next-gen LLM applications via multi-agent conversations](https://openreview.net/pdf?id=BAakY1hNKS). In First conference on language modeling.
* [CrewAI Documentation](https://docs.crewai.com/)

**Reading 4:** Use the [Multi-Agent Guide](https://docs.langchain.com/oss/python/langchain/multi-agent) for patterns. For your five-operation reference sheet, use the [LangGraph Graph API overview](https://docs.langchain.com/oss/python/langgraph/graph-api). Follow graph creation, nodes, fixed edges, conditional edges, and compilation.


**Video 1: "[Fully local multi-agent systems with LangGraph](https://www.youtube.com/watch?v=4oC1ZKa9-Hs)"** - LangChain (~13 min). Watch who selects the next agent in the swarm and supervisor designs.


### iii. Chapter 3 Quiz

***

## d. Chapter 4: Coordination Failure Taxonomy — The MAST Framework

### i. Chapter 4 Lesson

When agents work together, a bad handoff can spoil the result even when each agent appears to do its job. Other failures, such as repeating a step, can also occur in a single agent. Read the trace to find where the problem began.

Cemri et al. (2025) developed the Multi-Agent System Failure Taxonomy (MAST) with six expert annotators who examined about 150 traces from five frameworks. The percentages below come from the larger analysis in Figure 1: 1,642 execution traces across seven frameworks. MAST groups 14 failure modes into three categories. A failure can affect more than one stage before, during, or after execution.

- **System Design Issues (44.2%)** — failures caused by how the system is architected: role definitions, task specifications, memory management, and termination logic.
- **Inter-Agent Misalignment (32.3%)** — failures in how agents communicate and coordinate during task execution: information sharing, clarification, and action consistency.
- **Task Verification (23.5%)** — failures in how agents validate and confirm task completion: premature stopping, incomplete checks, or incorrect acceptance of flawed outputs.

Use the tables to match a trace to a possible failure mode. The final columns suggest changes to test and identify whether they affect the workflow, the prompt, or both.

#### System Design Issues

| Failure Mode | Prevalence | Description | Possible mitigation | Type |
| :-- | :-- | :-- | :-- | :--: |
| **Step Repetition** | 15.7% | An agent repeats the same action or reasoning step multiple times without making progress, often due to missing state tracking or loop-detection logic. | Track executed actions in a state log and add a loop-detection gate that halts the agent after N identical steps. | Structural | 
| **Unaware of Termination Conditions** | 12.4% | An agent continues executing after the task is already complete, or fails to recognize when to stop — lacking explicit termination criteria in the system design. | Define explicit completion criteria in the task prompt and add a post-step check that evaluates whether the criteria have been met. | Both | 
| **Disobey Task Specification** | 11.8% | An agent deviates from its assigned task instructions, producing output that does not match what was specified — often caused by ambiguous or underspecified task prompts. | Use structured output schemas that enforce the required format; add a verification agent that rejects outputs not conforming to the spec. | Both |
| **Loss of Conversation History** | 2.8% | An agent loses access to prior context due to context window limits or faulty memory management, causing it to repeat questions or contradict earlier decisions. | Store key decisions in external memory (not just the context window) and inject a summary of prior state at each turn. | Structural |
| **Disobey Role Specification** | 1.5% | An agent acts outside its defined role boundaries — e.g., a researcher agent starts making editorial decisions — due to insufficiently constrained role definitions. | Constrain each agent's available tools and output types to its role; add a gate that rejects actions outside the agent's defined scope. | Structural | 

#### Inter-Agent Misalignment

| Failure Mode | Prevalence | Description | Possible mitigation | Type |
| :-- | :-- | :-- | :-- | :--: |
| **Reasoning-Action Mismatch** | 13.2% | An agent's stated reasoning does not match its subsequent action — it describes one plan but executes another, indicating a disconnect between the reasoning trace and the action layer. | Add a verification step that compares the agent's stated plan to its executed action and flags discrepancies before passing output downstream. | Structural | 
| **Task Derailment** | 7.4% | Agents collectively drift away from the original objective during execution, often through a chain of tangential responses that each seem locally reasonable. | Insert periodic objective-check gates that compare current output against the original task goal; halt and re-route if drift is detected. | Structural | 
| **Fail to Ask for Clarification** | 6.8% | An agent proceeds with an ambiguous or incomplete instruction rather than requesting clarification, producing output based on incorrect assumptions. | Check whether the next role has what it needs. If a report request omits the reporting period, ask which dates to cover. A low confidence score can also flag a case for review. | Both |
| **Conversation Reset** | 2.2% | An agent restarts the conversation or ignores prior exchanges, losing all accumulated context and forcing redundant work. | Persist conversation state in external memory (not just the context window) and validate continuity at each turn before allowing a response. | Structural | 
| **Ignored Other Agent's Input** | 1.9% | An agent disregards information or instructions provided by another agent, acting solely on its own reasoning without integrating collaborative input. | Ask the receiving agent to identify which finding it used and where. An acknowledgment can flag a missed handoff; compare the output with the finding to see whether the agent actually used it. | Structural |
| **Information Withholding** | 0.8% | An agent possesses information relevant to another agent's task but fails to share it, causing downstream agents to operate with incomplete context. | Design agents with explicit output schemas that mandate passing all task-relevant context forward; use shared state objects rather than message-only communication. | Structural | 

#### Task Verification

| Failure Mode | Prevalence | Description | Possible mitigation | Type |
| :-- | :-- | :-- | :-- | :--: |
| **Incorrect Verification** | 9.1% | A verifier agent accepts flawed output as correct, or rejects correct output as flawed — the verification logic itself produces wrong judgments. | For a research report, have the Critic compare a disputed claim with its cited passage and record any discrepancy. A second independent reviewer can check the judgment. If the task has a known expected result, use an executable test. | Structural |
| **No or Incomplete Verification** | 8.2% | The system produces a final output without any verification step, or the verification checks only a subset of the required criteria. | Add a mandatory verification node in the workflow graph that must pass before output is returned; verify against all criteria in a structured checklist. | Structural | 
| **Premature Termination** | 6.2% | The system declares the task complete before all required steps have been executed, often due to an agent incorrectly signaling completion. | Add a high-level objective verifier that checks whether the original goal is fully satisfied before accepting a completion signal from any sub-agent. | Structural | 

### ii. Learning Resources

**Reading 5: Cemri, M., Pan, M. Z., Yang, S., Agrawal, L. A., Chopra, B., Tiwari, R., ... & Stoica, I. (2025). [Why do multi-agent llm systems fail?](https://proceedings.neurips.cc/paper_files/paper/2025/file/b1041e52d3be19f0a9bc491657488e4a-Paper-Datasets_and_Benchmarks_Track.pdf)**. Advances in Neural Information Processing Systems, 38.
*Scope: Read Section 1 and Section 4 about the Multi-Agent System Failure Taxonomy (MAST).* <br>

### iii. Chapter 4 Quiz

***

## e. Chapter 5: Evidence-Based Benchmarking — When Does Multi-Agent Add Value?

### i. Chapter 5 Lesson

Gao et al. (2025) compared teams with single agents on coding, math, and reasoning tasks. In their tests, teams solved some problems the single agents missed. The gap narrowed with more capable models, and extra coordination could hurt performance on simple tasks. To decide whether a team helps in your setting, compare it with one agent on the same work.

**Task accuracy.** Give both systems the same tasks and score the outputs with the same rubric. Compare the scores. Is the improvement large enough to justify the extra time and tokens? One run shows what happened on that occasion. Repeat the comparison to learn whether a small difference holds up.

**Total token consumption.** Count input and output tokens across all model calls, including handoffs. If one design uses four times as many tokens for a small accuracy gain, consider what that gain is worth. To estimate a bill, use the rates for the models and token types involved.

**Wall-clock latency.** Measure the time from submitting the task to receiving the final output. With many requests, report the mean as well as P90 and P99. For example, if P90 is 12 seconds, about 90% of requests finish within 12 seconds. The slowest requests can take longer still.

**Coordination overhead.** Two calculations answer different questions:

- **Coordination share** = tokens used for handoffs and coordination ÷ all tokens used by the team. Include work such as delegating tasks, checking progress, and combining results. The course uses roughly 40% as a cue to examine handoffs. Whether to simplify depends on what those handoffs achieve.
- **Relative token cost** = (team tokens − single-agent tokens) ÷ single-agent tokens. Multiply by 100 to express the increase as a percentage. You can compute it from the two totals. To calculate coordination share, you also need the count attributable to coordination.

Report both measures when the counts are available. A team can spend a modest share on handoffs and still use several times as many tokens as one agent.

### ii. Learning Resources

- Gao, M., Li, Y., Liu, B., Yu, Y., Wang, P., Lin, C-Y., & Lai, F. (2025). [Single-agent or Multi-agent Systems? Why Not Both?](https://arxiv.org/abs/2505.18286) arXiv:2505.18286.

### iii. Chapter 5 Quiz

***

Created: 05/10/2026 (C. Lizárraga) <br>
Updated: 10/14/2026 (M. Yung)
