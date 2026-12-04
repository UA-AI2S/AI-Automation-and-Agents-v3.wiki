# Module 2 — Foundational Concepts

## Reading Guides and Quizzes 


---

# PART I — READING GUIDES

---

## Chapter 1 Reading Guide: Reasoning Paradigms

**Estimated reading time:** \~22 minutes (Readings 1–2 \+ lesson)

### Purpose of This Guide

Chapter 1 traces the evolution of reasoning in language model agents across four paradigms — Chain-of-Thought (CoT), ReAct, Tree of Thoughts (ToT), and LATS. Each paradigm was designed to address a specific limitation of its predecessor. Your goal is not to memorize each paradigm in isolation but to understand the *causal logic* connecting them: why each one became necessary, what it costs, and when to choose it over the alternatives.

---

### Before You Read — Activate Prior Knowledge

Without consulting any materials, answer these questions in 2–3 sentences each:

1. When you solve a multi-step math problem, do you typically work through intermediate steps or jump directly to an answer? What does this suggest about how reasoning might help a language model?  
2. What happens when you follow a plan and encounter an unexpected obstacle? How do you decide whether to adapt the plan or abandon it entirely?

Keep your answers nearby — you will revisit them after completing the readings.

---

### Reading 1 — Chain-of-Thought Prompting (Wei et al., 2022\)

**Assigned:** Abstract, Section 2, and Section 3 (arithmetic results), and skim Sections 4–5 (commonsense and symbolic). Figure 1 plus the results figures.
**Approximate time:** \~10 minutes  
**Source:** Wei, J. et al. (2022). Chain-of-thought prompting elicits reasoning in large language models. *NeurIPS 2022\.*

**Guiding Questions:**

1. The paper contrasts "standard prompting" with "chain-of-thought prompting." What is the structural difference between these two approaches? What specific element does CoT add to the few-shot exemplar?  
     
2. Wei et al. describe chain-of-thought reasoning as an **emergent** property. What does emergent mean in this context? At what approximate model scale does CoT benefit appear, and what does this imply about deploying CoT with smaller models?  
     
3. Figure 1 illustrates how CoT adds intermediate reasoning steps. Compare the arithmetic, commonsense, and symbolic reasoning results in Figures 4, 7, and 8. Where are the gains over standard prompting large, and where are they small or absent? What features of the tasks might explain these differences?  
     
4. The paper calls the intermediate steps a **reasoning trace**. In one sentence, define what a reasoning trace is in the CoT sense, using only language from the paper itself.  
     
5. What does CoT *not* provide that would be necessary for an agent to interact with the external world? (This question anticipates Reading 2 — note your answer before proceeding.)

**Key terms to locate and annotate:** Reasoning trace · Few-shot exemplar · Emergent capability · Chain-of-thought prompting · Standard prompting (baseline)

---

### Reading 2 — ReAct: Synergizing Reasoning and Acting (Yao et al., 2022\)

**Assigned:** Sections 1–2  
**Approximate time:** \~12 minutes  
**Source:** Yao, S. et al. (2022). ReAct: Synergizing reasoning and acting in language models. *ICLR 2023\.*

**Guiding Questions:**

1. Yao et al. describe CoT as operating "entirely within the model's internal knowledge." What specific problem does this create for tasks that require current or external information? Give one concrete example of a task that CoT alone cannot complete correctly.  
     
2. The ReAct loop has three phases: **Thought**, **Action**, and **Observation**. For each phase, answer: What is the input? What output is produced, and does it come from the model or an external system? Is that output returned to the model, sent to a tool, or delivered to the user?  
     
3. Under what condition does the ReAct loop **terminate**? What does the final output look like?  
     
4. ReAct is described as "grounding reasoning in real-world information retrieved during the task." What does *grounding* mean here, and how does it differ from the parametric knowledge used in CoT?  
     
5. The lesson states that "the ability to read and diagnose a ReAct trace is the core diagnostic skill of Module 2." Based on your reading, identify two specific points in the Thought–Action–Observation cycle where an error could occur that would produce an incorrect final answer.

**Key terms to locate and annotate:** Thought / Action / Observation (TAO cycle) · Grounding · Action space · Observation · Final Answer (terminal state)

---

### Chapter 1 Lesson — Paradigm Synthesis

After completing both readings, review the lesson's treatment of Tree of Thoughts and LATS, and the Four-Paradigm Comparative Framework.

**Guiding Questions:**

1. Tree of Thoughts (ToT) addresses a limitation of ReAct. What is that limitation? What does ToT do structurally that ReAct cannot?  
     
2. The lesson identifies four conditions that justify the higher cost of ToT. List all four and provide a one-sentence explanation of each.  
     
3. LATS (Zhou et al., 2023\) is described as a "unifying framework." What does it unify, specifically? Name the three elements from earlier paradigms that LATS integrates.  
     
4. The lesson compares the four paradigms using seven attributes. Without looking at the comparison table, predict what those attributes might be. Then check the table and note any you missed.  
     
5. Why might cost constraints favor ReAct over LATS in a production system, even when LATS could produce better results on the task? What technical or economic changes could make LATS a more practical choice?

---

### Cross-Reading Synthesis

**S1.** Construct a four-row table with columns: Paradigm | Core Innovation | Limitation It Addresses | When to Prefer It. Fill in all four rows for CoT, ReAct, ToT, and LATS. This table is the core analytical deliverable of Chapter 1\.

**S2.** A financial analysis agent must (a) retrieve current stock prices, (b) compute a ratio from retrieved data, and (c) explain its reasoning step by step. Which paradigm is most appropriate, and why? Would your answer change if the agent also needed to try multiple valuation methods and select the best one?

**S3.** Revisit your "Before You Read" answers. How did the readings confirm, challenge, or refine your initial intuitions about intermediate reasoning steps and plan adaptation?

---
<!--
### Active Vocabulary Checklist — Chapter 1

- [ ] Chain-of-thought prompting  
- [ ] Reasoning trace  
- [ ] Emergent capability  
- [ ] Thought / Action / Observation (TAO) cycle  
- [ ] ReAct loop  
- [ ] Grounding  
- [ ] Tree of Thoughts (ToT)  
- [ ] Backtracking  
- [ ] LATS (Language Agent Tree Search)  
- [ ] Self-reflection (LATS)  
- [ ] State space  
- [ ] Parametric knowledge

---
-->

## Chapter 2 Reading Guide: Tool Integration Architecture

**Estimated reading time:** \~32 minutes (Reading 3 \+ Video 1 \+ lesson)

### Purpose of This Guide

Chapter 2 establishes the architectural distinction between an LLM and an agent: tools. More specifically, it develops the professional competency of designing tool integrations that work reliably — not just technically wiring tools to a model, but specifying tool descriptions precisely enough that an agent selects the right tool, calls it with correct arguments, and interprets its output accurately.

---

### Before You Read — Activate Prior Knowledge

1. Imagine you are managing a new employee on their first day. They can do whatever you describe to them in writing. How would you describe a task like "search the web for today's top news headlines and summarize the top three"? What would you need to specify to avoid misunderstandings?  
     
2. Think about the difference between a calculator and a language model. What can a calculator do more reliably than a language model working without tools? What does this suggest about the value of giving an LLM access to a calculator tool?

---

### Reading 3 — LangChain `create_agent` API Reference

**Assigned:** Full `create_agent` API Reference \+ Tool Creation Reference  
**Approximate time:** \~10 minutes  
**Source:** LangChain Documentation. [https://reference.langchain.com/python/langchain/agents/factory/create\_agent](https://reference.langchain.com/python/langchain/agents/factory/create_agent)

**Guiding Questions:**

1. `create_agent` accepts five primary parameters. For each parameter, state: (a) its data type, (b) whether it is required or optional, and (c) what it controls at runtime:  
   

| Parameter | Data Type | Required? | Runtime Role |
| :---- | :---- | :---- | :---- |
| `model` |  |  |  |
| `tools` |  |  |  |
| `system_prompt` |  |  |  |
| `middleware` |  |  |  |
| `response_format` |  |  |  |

   

2. The `tools` parameter accepts "a sequence of `BaseTool` objects, callables, or tool-specification dicts." What is embedded *within* each `BaseTool` object that the agent uses to decide which tool to call at inference time?  
     
3. The `response_format` parameter constrains the agent's final response to a defined schema. What does this imply about the agent's default behavior when `response_format` is *not* set? In what deployment contexts would structured output be important?  
     
4. `create_agent` returns an agent that runs "a LangGraph-backed ReAct loop internally." What does it mean for the loop to be "LangGraph-backed"? How does this differ from the legacy `AgentExecutor` approach, and what specific capabilities does LangGraph state management unlock?  
     
5. The documentation states that the agent "iterates through Thought → tool call → Observation cycles until a terminal condition is reached." What is the terminal condition? How does the agent know it is done?

**Key terms to locate and annotate:** `BaseTool` · Tool registry · `response_format` / structured output · `middleware` · LangGraph-backed execution · Terminal condition

---

### Chapter 2 Lesson — Tool Description Design

**Focus:** The five-question specification discipline and the heterogeneous tool ecosystem.

**Guiding Questions:**

1. The lesson identifies five questions that an effective tool description must answer. For each question, explain *why* that specific information is necessary — what failure mode results if it is omitted?  
   

| Question | What Failure Mode Does Omission Cause? |
| :---- | :---- |
| What does this tool do? |  |
| When should the agent use it? |  |
| What arguments does it require? |  |
| What does the output look like? |  |
| What errors can it produce? |  |

   

2. The lesson explains that unclear argument specifications can lead to hallucinated (invented) values, including in structured inputs. Explain how this could happen and why a tool might accept an invented value without returning an error.  
     
3. The "when should the agent use it" question requires specifying "conditions where the tool is NOT appropriate." Why is negative specification (what NOT to do) as important as positive specification (what to do)? Provide an example of a tool for which negative specification would be critical.  
     
4. The lesson contrasts a production-grade heterogeneous tool set with a single-tool deployment. Identify the six tool types mentioned in the lesson and for each, state one specific argument-specification challenge that distinguishes it from a simple text-input tool.  
     
5. The lesson states that "tool use introduces a new class of failure modes distinct from LLM reasoning failures." Identify two failure modes that are specific to tool use and could not occur in a pure CoT system.

---

### Video 1 — "Understanding ReACT with LangChain" (Sam Witteveen, \~22 min)

**Watch focus:** The conceptual distinction between CoT and ReAct; the observation integration step.

**Guiding Questions:**

1. Map any terms used in the video to the structural definitions from Reading 2 (Yao et al., 2022). If the video uses different terminology for the same concept, record both terms and note which is the canonical academic term.  
     
2. At what point in the video does the presenter demonstrate the Observation integration step? Describe what you observe in the code or trace output at that moment.  
     
3. The presenter discusses tool selection. How does the agent in the demo decide which tool to use? What role do the tool descriptions play in that selection?

---

### Synthesis Activity — Tool Description Design Practice

Using the five-question framework from the lesson, write a complete tool description for a hypothetical **database query tool** that allows an agent to retrieve records from a customer database. Your description must answer all five questions with enough precision that a developer could implement the tool correctly from your specification alone.

<!--
---

### Active Vocabulary Checklist — Chapter 2

- [ ] `create_agent`  
- [ ] `BaseTool` / tool registry  
- [ ] `system_prompt`  
- [ ] `middleware` / observability  
- [ ] `response_format` / structured output  
- [ ] Tool description specification  
- [ ] Argument schema  
- [ ] Heterogeneous tool ecosystem  
- [ ] Tool selection (inference-time)  
- [ ] Terminal condition  
- [ ] LangGraph-backed execution

---
-->

## Chapter 3 Reading Guide: Reasoning Trace Interpretation and Critique

**Estimated lesson reading time:** \~5 minutes \+ trace analysis activities

### Purpose of This Guide

A reasoning trace is a primary diagnostic record in agent systems. When an agent produces an incorrect answer, practitioners use the trace to locate errors, investigate possible causes and identify a design change to test. Chapter 3 develops this diagnostic skill by introducing the five classes of reasoning trace failure.

---

### Before You Read — Activate Prior Knowledge

1. Think about a time you followed a multi-step process and made an error. Was the error in your initial assumptions, in a step you executed, or in how you interpreted feedback? How did you identify which step was wrong?  
     
2. In a ReAct trace, there are three phases: Thought, Action, and Observation. If the final answer is wrong, at which phase(s) could the error have originated? How would you distinguish between them by reading the trace?

---

### Chapter 3 Lesson — The Five Classes of Reasoning Trace Failure

The lesson identifies five distinguishable failure classes. Using the lesson content and your understanding of the ReAct loop from Chapter 1, complete the analysis for each failure class:

**Failure Class 1: Faulty Reasoning (Incorrect Thought Step)**

1. In this failure class, the Thought step contains an incorrect premise or logical inference. What distinguishes a reasoning error from a tool call error? Could you observe this failure from the action and observation alone, or must you examine the Thought?  
     
2. What is the typical fix for a faulty reasoning failure — is it a change to the prompt, the tool descriptions, the model, or something else?

**Failure Class 2: Incorrect Tool Selection**

3. The agent selects a tool that is not appropriate for the current subtask. What aspect of the tool description design (from Chapter 2\) is most directly responsible for preventing this failure class?  
     
4. Can incorrect tool selection be detected by examining the Observation alone? Why or why not?

**Failure Class 3: Malformed Tool Call (Incorrect or Hallucinated Arguments)**

5. The agent selects the correct tool but calls it with invalid, hallucinated, or incorrectly formatted arguments. The Chapter 2 lesson identified this as a consequence of what specific specification gap?  
     
6. How would you distinguish a malformed tool call from an incorrect tool selection in a trace? What specific trace element reveals each?

**Failure Class 4: Observation Misinterpretation**

7. The tool returns a correct observation, but the agent misinterprets it in the next Thought step. Why is this failure class particularly difficult to detect? What would the trace look like at the point of misinterpretation?  
     
8. Is observation misinterpretation a failure of the tool, the tool description, the model's reasoning, or the prompt? Defend your classification.

**Failure Class 5: Loop Failure (Premature Termination or Infinite Loop)**

9. Premature termination occurs when the agent concludes it has enough information to answer but the information is actually insufficient. What does the Final Answer look like in this case, and what trace evidence would indicate premature termination rather than a correct completion?  
     
10. An infinite loop occurs when the agent repeatedly calls the same tool without making progress. What condition in the Thought step would indicate that the agent is stuck in a loop rather than making productive iterations?

---

### Trace Analysis Practice

The following is a simplified reasoning trace from a ReAct agent tasked with: *"Find the current CEO of OpenAI and report when they were appointed."*

Thought 1: I need to find the current CEO of OpenAI. I will use the web search tool.

Action 1: web\_search("OpenAI CEO")

Observation 1: "Sam Altman is the CEO of OpenAI. He was reinstated as CEO in November 2023

            after a brief period of removal by the board."

Thought 2: The search result says Sam Altman. I now know the answer. I will report that

           Sam Altman has been CEO of OpenAI since the company's founding in 2015\.

Final Answer: Sam Altman has been CEO of OpenAI since the company was founded in 2015\.

**Analysis Questions:**

1. Identify the failure class present in this trace. Cite the specific trace element (Thought, Action, or Observation) where the failure occurs.  
2. Is the Observation 1 correct? Is the Final Answer correct? What is the relationship between these two facts?  
3. Which of the five failure classes does this trace exemplify? What change to the agent design could prevent this specific failure?  
4. Rewrite Thought 2 as it should have appeared — a corrected reasoning step that would produce an accurate Final Answer.

---

### Diagnostic Framework — Reading a Trace Systematically

When diagnosing a trace, apply this four-step procedure:

1. **Start with the Final Answer.** Is it correct? If not, identify specifically what is wrong.  
2. **Work backwards from the Final Answer.** Examine the Thought immediately preceding the Final Answer. Does it logically support the answer? If not, the failure is in the final reasoning step.  
3. **Trace each Thought → Action → Observation cycle in reverse order.** For each cycle, ask: (a) Is the Thought logically valid given the prior Observation? (b) Does the Action correctly implement the Thought? (c) Does the Observation reflect what the Action should have returned?  
4. **Classify the failure and propose a fix to test.** Map the failure to one of the five failure classes. Specify a change to the prompt, tool description, model or system design that could prevent the failure from recurring.

**Practice:** Apply this four-step procedure to the trace above. Document your reasoning at each step.

<!--
---

### Active Vocabulary Checklist — Chapter 3

- [ ] Reasoning trace  
- [ ] Diagnostic artifact  
- [ ] Faulty reasoning (failure class)  
- [ ] Incorrect tool selection (failure class)  
- [ ] Malformed tool call / hallucinated argument (failure class)  
- [ ] Observation misinterpretation (failure class)  
- [ ] Loop failure / premature termination / infinite loop (failure class)  
- [ ] Root cause analysis  
- [ ] Terminal condition (vs. premature termination)

---
-->

## Chapter 4 Reading Guide: Prompt Engineering for Agent Behavioral Control

**Estimated lesson reading time:** \~9 minutes

### Purpose of This Guide

Chapter 4 reframes prompt engineering from a craft applied to chatbot interactions into a design discipline applied to agent behavioral control. The lesson introduces four independently configurable dimensions through which agent behavior is specified: system instructions, tool descriptions, few-shot CoT scaffolds, and output format constraints. This guide develops the analytical competency to work with each dimension intentionally, not intuitively.

---

### Before You Read — Activate Prior Knowledge

1. If you were managing a contractor who would complete tasks exactly as described but would exercise no independent judgment beyond the instructions given, what categories of information would your written instructions need to include? Think beyond just "what to do."  
     
2. From Chapter 2, you learned that tool descriptions are one mechanism for specifying agent behavior. What behavioral aspects *cannot* be controlled through tool descriptions alone? What other mechanisms might be available?

---

### Chapter 4 Lesson — Four Dimensions of Agent Behavioral Control

The lesson introduces the **Agent Prompt Architecture** comprising four independently configurable dimensions.

---

**Dimension 1: System Instructions**

System instructions define what the agent knows about its role, its operational context, and its behavioral constraints. In `create_agent`, these are passed via the `system_prompt` parameter.

**Guiding Questions:**

1. System instructions are described as specifying "what the agent knows about its role and constraints." Identify three specific types of information that should appear in a well-designed system instruction for a financial analysis agent. Why must these be defined at the system level rather than inferred by the agent at runtime?  
     
2. The lesson warns against treating behavioral problems as prompting problems: "when the agent does something unintended, the instinct is to add a sentence to the system prompt." Why might repeatedly adding instructions leave the original problem unresolved or disrupt behavior that was working correctly? Can you think of an example where two system prompt constraints might conflict?  
     
3. With a fixed system prompt, the wording stays the same across conversation turns, even as new tool observations arrive. What implication does this have for constraints that should only apply in certain task states? How would you handle a constraint like "do not summarize until all data has been retrieved"?

---

**Dimension 2: Tool Descriptions**

**Guiding Questions:**

4. Tool descriptions are listed as an independent behavioral control dimension. From a behavioral control perspective (not just technical specification), how does the role of a tool description differ from that of the system prompt? Give a specific example of a behavioral constraint you would place in a tool description rather than the system prompt.  
     
5. The lesson lists four dimensions as "independently configurable." Does this mean they are independent in their *effects* as well as their *configuration*? Specifically, can a system prompt instruction contradict a tool description's "when to use" specification? What should take precedence, and how would you design to avoid the conflict?

---

**Dimension 3: Few-Shot Chain-of-Thought Scaffolds**

**Guiding Questions:**

6. In the arithmetic experiments discussed in Chapter 1, Wei et al. found that CoT improved performance only at larger model sizes. They described this as an emergent capability. What do those results suggest about the effectiveness of few-shot CoT scaffolds for smaller models? How should a developer decide whether to rely on these scaffolds with a particular smaller model?  
     
7. A few-shot CoT scaffold for a research agent might include an example trace where the agent searches, retrieves, evaluates relevance, and then synthesizes. What is the behavioral risk if the scaffold example is drawn from a task that is slightly different from the agent's actual tasks? How specific should scaffold examples be?  
     
8. Few-shot scaffolds increase prompt token count. In a long-running ReAct loop with many reasoning steps, how does the inclusion of few-shot CoT scaffolds affect total context token consumption? What design decision mitigates this?

---

**Dimension 4: Output Format Constraints**

**Guiding Questions:**

9. The `response_format` parameter in `create_agent` uses a schema to define and check the structure of the agent's final response. How does this differ from specifying the output format only in the system prompt? When would you prefer to use `response_format`?  
     
10. A developer adds the instruction "always respond in JSON with fields: summary, confidence, sources" to the system prompt. In testing, the agent occasionally produces JSON with different field names or wraps the JSON in markdown code fences. What does this behavior indicate about system prompt-level format constraints, and what is the more reliable alternative?  
      
11. The lesson states that behavioral control "is not a patch — it is an architecture." Apply this principle to output format: if you discover in production that the agent's output format is inconsistent, what is the architectural approach to fixing it versus the patch approach?

---

### The Behavioral Control Architecture Principle

The lesson's key architectural argument is: *define behavioral boundaries clearly at design time, test them systematically before deployment, and instrument the agent to detect and log behavioral violations in production.*

**Synthesis Questions:**

1. The hands-on project for Module 2 requires documenting "three specific behavioral constraints and the prompting mechanism used to enforce each." Choose a hypothetical agent (e.g., a medical information assistant, a legal document reviewer, a customer service agent) and identify three behavioral constraints. For each, specify: (a) the constraint statement, (b) which of the four dimensions implements it, and (c) why that dimension is the appropriate mechanism rather than the others.  
     
2. A team builds an agent that sometimes executes financial transactions without explicit user confirmation. They propose adding "always ask for user confirmation before executing transactions" to the system prompt. Evaluate this proposal against the architectural principle: is this a patch or an architectural fix? What would an architectural approach look like?  
     
3. The four dimensions are described as "independently configurable." Design a testing strategy for verifying that each dimension is functioning as intended — independently of the others. What would a test for system instruction compliance look like? For tool description compliance? For output format compliance?

<!--
---

### Active Vocabulary Checklist — Chapter 4

- [ ] Agent Prompt Architecture  
- [ ] System instructions / `system_prompt`  
- [ ] Role definition  
- [ ] Behavioral constraint  
- [ ] Tool description (as behavioral control)  
- [ ] Few-shot CoT scaffold  
- [ ] Output format constraint  
- [ ] `response_format` (parser-level enforcement)  
- [ ] Behavioral boundary  
- [ ] Behavioral violation  
- [ ] Patch vs. architectural fix

---
-->

## Chapter 5 Reading Guide: Architectural Trade-off Assessment for Production Deployment

**Estimated reading time:** \~7 minutes (lesson) \+ regulatory readings

### Purpose of This Guide

Chapter 5 synthesizes the entire module by introducing the six-dimension trade-off framework for selecting a reasoning architecture in professional practice. Architectural selection is not a purely technical decision — it is a multi-objective optimization problem that must account for task complexity, cost, accuracy requirements, interpretability, tool use needs, and regulatory risk. This guide also examines applicable legal requirements under the EU AI Act and voluntary guidance from the NIST AI Risk Management Framework. It considers how they affect architectural choices in high-risk deployment domains.

---

### Before You Read — Activate Prior Knowledge

1. You have now studied four reasoning paradigms (CoT, ReAct, ToT, LATS). If a colleague asked you "which one should I use?", what information about their use case would you need before answering? Try to list at least five factors.  
     
2. Think about a domain where AI errors have serious consequences — healthcare, legal services, or financial advising. What properties would an AI system need to have before you would trust it in that domain? Are any of those properties in tension with each other?

---

### Chapter 5 Lesson — The Six-Dimension Trade-off Framework

**Guiding Questions:**

1. The lesson presents a six-dimension trade-off framework. For each dimension listed below, state: (a) how it varies across the four paradigms (CoT, ReAct, ToT, LATS), and (b) what type of deployment context makes this dimension the dominant selection criterion:  
   

| Dimension | How It Varies Across Paradigms | When It Is the Dominant Selection Criterion |
| :---- | :---- | :---- |
| Task complexity / state space |  |  |
| Computational cost / latency |  |  |
| Accuracy requirements |  |  |
| Interpretability / auditability |  |  |
| Tool use requirements |  |  |
| Safety / regulatory risk |  |  |

   

2. Suppose a team chooses ReAct for a production system to keep computational costs low. Using the six-dimension framework, describe the potential trade-offs across the other five dimensions. For each, explain what the team might give up by prioritizing cost, if anything.  
     
3. The framework is described as a "multi-objective optimization problem." In practice, two dimensions often conflict. Identify one pair of dimensions that are frequently in tension with each other and explain why — with a concrete deployment example.

---

### Reading 4 — EU AI Act, Article 13

**Source:** European Parliament (2024). Regulation (EU) 2024/1689 — Artificial Intelligence Act. Chapter III, Section 2, Article 13\.  
**Access:** [https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689](https://eur-lex.europa.eu/legal-content/EN/TXT/?uri=CELEX:32024R1689)

**Guiding Questions:**

1. Article 13 requires the operation of high-risk AI systems to be "sufficiently transparent" so deployers can interpret the outputs and use them appropriately. What does this require in practice? What specific information must be accessible to a deployer?  
     
2. Why might a branching LATS trace take more work to audit than a single-path ReAct trace? For a high-risk AI system, what additional information about the LATS search would help an auditor assess transparency under Article 13?  
     
3. Article 13 creates an "interpretability requirement." How does this requirement interact with the accuracy vs. interpretability trade-off in the six-dimension framework? In a high-risk domain, can you deploy a more accurate but less interpretable architecture, or does Article 13 effectively mandate the more interpretable choice?  
     
4. A chain-of-thought (CoT) trace lets us review the reasoning a model presents. That reasoning may not accurately explain how the model reached its answer. Would a CoT agent deployed in a healthcare setting satisfy Article 13's requirements? What limitations of CoT (from Chapter 1\) create compliance risks?  
     
5. The EU AI Act uses "operator" as a broad term that includes both providers and deployers. For a high-risk AI system, how does Article 13's "sufficiently transparent" requirement shape the information its provider must give the deployer in the instructions for use?

---

### Reading 5 — NIST AI Risk Management Framework (AI RMF 1.0)

**Source:** NIST (2023). AI Risk Management Framework (AI RMF 1.0).  
**Access:** [https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf)

**Guiding Questions:**

1. The NIST AI RMF organizes risk management around four core functions: Govern, Map, Measure, and Manage. For each function, answer: (a) what activity does it describe, and (b) how does it apply to a team selecting a reasoning architecture for a production agent?  
   

| Function | Activity | Application to Reasoning Architecture Selection |
| :---- | :---- | :---- |
| Govern |  |  |
| Map |  |  |
| Measure |  |  |
| Manage |  |  |

   

2. The NIST AI RMF is a voluntary framework, while the EU AI Act is binding regulation for EU-market deployments. In what ways do the two frameworks complement each other? Where do they potentially diverge?  
     
3. The safety/risk dimension of the six-dimension trade-off model asks practitioners to assess AI risk before selecting an architecture. How does the NIST AI RMF's "Map" function help teams carry out this assessment? Which specific types of risk discussed in the Map section are relevant to choosing a reasoning architecture?

---

### Cross-Chapter Synthesis

**S1.** A healthcare startup wants to build an AI agent to assist clinicians in reviewing patient records and suggesting differential diagnoses. Using the six-dimension trade-off framework, assess which reasoning architecture is most appropriate. Your assessment must address all six dimensions and reference both the EU AI Act Article 13 and the NIST AI RMF in your analysis.

**S2.** Identify a real or plausible deployment context where LATS's benefits justify its higher cost compared with ReAct. Use all six dimensions of the framework to explain the benefits and trade-offs, including whether cost and latency are acceptable. What would have to be true about the task, the accuracy requirements, the interpretability requirement, and the regulatory context?

**S3.** Module 2 architecture justification in your Project Proposal requires evidence-based justification across all six dimensions. Practice by writing a two-paragraph justification for a customer service agent that handles refund requests. Paragraph 1: state which architecture you select and why each of the six dimensions supports or constrains your choice. Paragraph 2: identify the single dimension that most constrained your selection and explain what you would do differently if that constraint were relaxed.

<!--
---

### Active Vocabulary Checklist — Chapter 5

- [ ] Six-dimension trade-off framework  
- [ ] Task complexity / state space  
- [ ] Computational cost / latency  
- [ ] Interpretability / auditability  
- [ ] Safety / regulatory risk  
- [ ] High-risk AI system (EU AI Act definition)  
- [ ] EU AI Act Article 13 — transparency requirement  
- [ ] "Sufficiently transparent"  
- [ ] NIST AI RMF  
- [ ] Govern / Map / Measure / Manage (NIST core functions)  
- [ ] Architectural Specification Brief  
- [ ] Multi-objective optimization

---
--> 

# PART II — QUIZZES AND ANSWER KEYS

---

## Chapter 1 Quiz: Reasoning Paradigms

**Instructions:** Select the single best answer for each question. The answer key with instructor feedback follows immediately after the quiz.

---

**Question 1\.** Chain-of-thought prompting improves LLM performance on complex tasks by:

- A. Fine-tuning the model on domain-specific datasets before inference  
- B. Providing intermediate reasoning steps as part of the few-shot prompt, guiding the model to produce its own step-by-step reasoning  
- C. Increasing the number of tokens in the model's context window through architectural modification  
- D. Replacing parametric knowledge with retrieved external documents at inference time

---

**Question 2\.** Wei et al. (2022) describe chain-of-thought reasoning as an "emergent" capability. What does this mean in practice for a team selecting a model for a CoT-based agent?

- A. CoT improves performance on all models proportionally — larger models benefit slightly more than smaller ones  
- B. CoT degrades performance on small models and should only be used with models above approximately 100 billion parameters  
- C. The reported CoT gains emerged mainly at larger model scales; a team should compare CoT with standard prompting on its intended task  
- D. CoT is only emergent in transformer architectures; recurrent neural networks do not exhibit this property

---

**Question 3\.** In the ReAct framework, what is the function of the **Observation** phase?

- A. The model generates a hypothesis about what tool to call in the next step  
- B. The output of a tool call is returned to the model as new context, enabling the model to update its reasoning based on real-world information  
- C. The model produces its final answer and terminates the reasoning loop  
- D. The system prompt is updated with the results of the previous reasoning step

---

**Question 4\.** A developer needs to build an agent to solve a complex multi-step planning problem. Early wrong decisions are very costly to recover from, and the agent must explore multiple solution paths before committing. Which reasoning paradigm is most appropriate?

- A. Chain-of-Thought — its step-by-step reasoning is sufficient for this task because it can connect the planning decisions without calling external tools  
- B. ReAct — its Thought/Action/Observation cycle supports efficient multi-step planning, so responding to tool results is enough to explore alternatives before committing  
- C. Tree of Thoughts — supports branching exploration of multiple paths with backtracking, suited for problems with large state spaces and costly early commitment  
- D. LATS — its combination of tree search and tool use avoids the extra model calls needed to compare alternative paths, keeping planning costs low

---

**Question 5\.** LATS (Zhou et al., 2023\) is described as integrating three elements from prior paradigms. Which combination correctly identifies those three elements?

- A. CoT reasoning \+ retrieval augmentation \+ fine-tuning  
- B. Deliberate tree search (ToT) \+ grounded tool use (ReAct) \+ reinforcement learning-inspired self-reflection  
- C. Sparse retrieval \+ dense retrieval \+ neural re-ranking  
- D. System prompt engineering \+ tool description design \+ output format constraints

---

### Answer Key — Chapter 1 Quiz

**Question 1 — Correct Answer: B**

Chain-of-thought prompting adds intermediate reasoning steps to few-shot exemplars, prompting the model to produce its own step-by-step reasoning trace before arriving at an answer.

*Feedback for incorrect choices:*

- **A (Fine-tuning):** CoT is a prompting technique applied at inference time — it requires no fine-tuning and does not modify model weights. Fine-tuning is a separate training procedure.  
- **C (Context window architecture):** CoT does not modify the model's architecture or context window size. It uses the existing context window to inject reasoning steps as text.  
- **D (Retrieved documents):** CoT prompting adds intermediate reasoning steps; it does not itself retrieve documents. Retrieval-Augmented Generation (RAG) adds retrieved information to the model's context rather than replacing its learned (parametric) knowledge. ReAct can retrieve information through tools. A model using CoT can also reason over information supplied in the prompt.

---

**Question 2 — Correct Answer: C**

Wei et al. described CoT as an emergent capability because strong gains appeared at larger model scales in their experiments. Smaller models sometimes produced illogical reasoning steps and performed worse than with standard prompting. The results varied by model and task, so they do not establish one size cutoff for every CoT application.

*Feedback for incorrect choices:*

- **A (Proportional improvement):** The paper did not find that every model benefited in proportion to its size. Some smaller models performed worse with CoT, while larger models showed substantial gains on several tasks. A team should check whether CoT helps its chosen model on its intended task.  
- **B (100 billion parameter threshold):** Wei et al. discussed gains around the 100-billion-parameter scale, but their results varied by model and task. That finding does not establish a rule that CoT should only be used above that size. Teams should evaluate CoT on their intended use case.  
- **D (Architecture type):** Wei et al.'s emergent CoT finding is specific to large-scale models; the paper does not make cross-architecture comparisons involving RNNs. This is outside the scope of the assigned reading.

---

**Question 3 — Correct Answer: B**

In the ReAct loop, the Observation phase feeds the output of a tool call back into the model's context, allowing the model to update its reasoning with real-world information before generating the next Thought.

*Feedback for incorrect choices:*

- **A (Hypothesis generation):** Generating a hypothesis about the next step is the function of the **Thought** phase, not the Observation phase. The Thought phase produces internal reasoning; the Act phase specifies the tool call; the Observation phase receives the result.  
- **C (Final answer):** During a Thought step, the model may decide it has enough information to answer. Producing the Final Answer then ends the ReAct loop. The Observation phase supplies a tool result; it does not produce the model's final answer.  
- **D (System prompt update):** With a fixed system prompt, the wording is set before the ReAct loop begins and stays the same during the loop. Observations are appended to the running conversation context, not to the system prompt.

---

**Question 4 — Correct Answer: C**

Tree of Thoughts is designed for problems with large state spaces, multiple possible solution paths, and costly early commitment — it explicitly supports branching, evaluation of intermediate states, and backtracking.

*Feedback for incorrect choices:*

- **A (CoT):** Basic CoT produces one reasoning chain at a time. It can help with multi-step problems, but a chain alone does not provide a structured search across alternative paths. This task calls for comparing alternatives before committing; the ability to reason without external tools does not meet that requirement by itself.  
- **B (ReAct):** ReAct can revise its plan after tool results and recover from some errors. Its basic Thought/Action/Observation loop follows a sequence of steps; it does not by itself organize alternative paths into a search tree. ToT adds explicit evaluation and backtracking to explore alternatives before committing.  
- **D (LATS cost):** LATS still requires model calls to generate and evaluate alternative paths; tool results do not remove that work. Its tree search can add computational cost and latency. It may be useful when those costs are justified by the task, but it is not automatically the best choice for every planning problem.

---

**Question 5 — Correct Answer: B**

LATS combines deliberate tree search over reasoning paths (ToT), grounded tool use (ReAct), and reinforcement learning-inspired self-reflection. The model uses feedback from actions to help evaluate search nodes. After a failed attempt, the model generates a self-reflection about what went wrong and how to improve later attempts.

*Feedback for incorrect choices:*

- **A (CoT \+ RAG \+ fine-tuning):** This conflates LATS with retrieval-augmented generation and training techniques. LATS builds on ToT and ReAct architecturally; it does not require fine-tuning, and RAG is a separate retrieval mechanism.  
- **C (Retrieval methods):** Sparse retrieval, dense retrieval, and re-ranking are components of RAG pipeline design (Module 3), not of LATS. LATS is a reasoning architecture, not a retrieval architecture.  
- **D (Prompt engineering dimensions):** System prompt engineering, tool description design, and output format constraints are three of the four dimensions of behavioral control covered in Chapter 4. The list leaves out few-shot CoT scaffolds. These describe how prompts guide agent behavior; they are not the three elements that LATS combines.

---

## Chapter 2 Quiz: Tool Integration Architecture

**Instructions:** Select the single best answer for each question. The answer key with instructor feedback follows immediately after the quiz.

---

**Question 1\.** In `create_agent`, what is the primary mechanism by which the agent selects which tool to call during a reasoning step?

- A. The agent queries a lookup table mapping user intents to tool names  
- B. Tool descriptions embedded in each `BaseTool` object are used at inference time to match the current reasoning step to the most appropriate tool  
- C. The `system_prompt` parameter enumerates all available tools and the order in which they should be called  
- D. The `response_format` parameter specifies which tool to use for each type of query

---

**Question 2\.** A developer builds a tool that accepts a database query as a plain text string. The tool description does not specify the expected SQL dialect, maximum query length, or return format. According to the Chapter 2 lesson, what is the most likely failure mode?

- A. The agent will refuse to call the tool because the description is incomplete  
- B. The agent will select the wrong tool because the description is ambiguous  
- C. The agent may hallucinate argument values or generate invalid SQL, such as queries with incorrect syntax or unsupported clauses  
- D. The `create_agent` factory will throw an error at initialization because required fields are missing

---

**Question 3\.** The `middleware` parameter in `create_agent` is described as enabling "observability, tracing, and logging." Which statement best characterizes how middleware achieves this?

- A. Middleware modifies the agent's reasoning logic to insert logging instructions at each step  
- B. Middleware runs logging functions around model and tool calls, enabling production monitoring without requiring new instructions for the model  
- C. Middleware replaces the system prompt with a logging-aware version at the start of each session  
- D. Middleware buffers all tool calls and executes them in batch at the end of the reasoning loop

---

**Question 4\.** A production agent's tool set includes a web search tool, a Python REPL, and an email tool. A user asks: "Search for the current price of AAPL stock and email it to my manager." Which statement best describes the professional standard for specifying the email tool in this context?

- A. The email tool description needs only to specify the recipient format; the agent will infer the subject line and body content  
- B. The email tool description should specify required arguments, output format and when not to send, including when retrieved data is unverified or the user has not confirmed the content  
- C. The email tool description is unnecessary because the agent's reasoning capability is sufficient to determine how to use any communication tool  
- D. The system prompt alone is sufficient to constrain email sending behavior; individual tool descriptions should focus only on technical specifications

---

**Question 5\.** `create_agent` replaces the legacy `AgentExecutor` class with a LangGraph-backed execution graph. Which statement best describes the architectural advantage of this change?

- A. Support for more than three tools in the agent's tool registry  
- B. The ability to use OpenAI models as the agent backbone  
- C. Inherent compatibility with checkpointing, streaming, and multi-agent orchestration through LangGraph's stateful execution graph  
- D. The ability to run the agent without a system prompt

---

### Answer Key — Chapter 2 Quiz

**Question 1 — Correct Answer: B**

Tool descriptions in `BaseTool` objects are a primary signal for tool selection at inference time. During a reasoning step, the model uses these descriptions alongside the task, instructions and available tool results to decide which tool to call.

*Feedback for incorrect choices:*

- **A (Lookup table):** There is no intent-to-tool lookup table in `create_agent`. Tool selection is driven by the LLM's inference over tool descriptions at each reasoning step — it is a language understanding problem, not a rule-based lookup.  
- **C (System prompt enumerates tools):** The system prompt provides behavioral instructions, including the agent's role and output format constraints, and can guide tool use. The available tools are supplied through `tools`; the system prompt does not automatically list them or set their calling order. The model uses the tool descriptions and current context to choose a tool.  
- **D (response\_format specifies tool):** `response_format` constrains the structure of the agent's *final* output. It does not determine which tools are called during the intermediate reasoning steps.

---

**Question 2 — Correct Answer: C**

Unclear argument specifications can lead the model to invent unsupported values or produce an invalid query. For example, it may use SQL syntax or a clause that the database does not support. The tool or database may reject an invalid query. An invented value can also pass input checks and still be wrong. Missing return-format information creates a separate risk: the agent may misinterpret the result.

*Feedback for incorrect choices:*

- **A (Agent refuses to call tool):** An incomplete description does not guarantee refusal. The agent may still attempt a query using the information available, leaving it to fill in the missing details. That creates a risk of invented or invalid inputs.  
- **B (Wrong tool selected):** Unclear descriptions of what a tool does or when to use it can lead to tool-selection errors. Here, the tool's database-query purpose is given, while the missing SQL dialect and length limits concern its inputs. C addresses those omissions more directly.  
- **D (Factory error at initialization):** SQL dialect, length limits and return format describe how to use this tool. Leaving them out does not by itself mean a required `create_agent` field is missing. Invalid tool definitions can cause setup errors, but that is a different issue.

---

**Question 3 — Correct Answer: B**

Middleware provides hooks: functions that run at selected points in agent execution, such as before or after a model call. For monitoring, these functions can record model and tool activity without changing the agent's instructions. Middleware can also be configured to change prompts, retry calls or limit tool use; monitoring is one use, not its only role.

*Feedback for incorrect choices:*

- **A (Modifies reasoning logic):** The logging code runs through the middleware hooks; it does not need to add logging instructions to the model's prompt. Middleware can change behavior, but that is not required to observe a run.  
- **C (Replaces system prompt):** Middleware can modify the system prompt when configured to do so. It does not automatically replace it with a logging-aware prompt at the start of each session. Monitoring hooks can record activity without making that change.  
- **D (Batch execution at loop end):** The agent normally receives tool results during the loop and uses them to choose its next step. Holding every tool call until the loop ends would remove that feedback. Monitoring hooks can record calls and results as they occur; they do not require this batch-execution scheme.

---

**Question 4 — Correct Answer: B**

The lesson requires negative specification: stating when a tool should not be used. Here, the description should tell the agent not to send unverified data or content the user has not confirmed. These restrictions belong alongside the required arguments and output format. The description guides the agent; it does not by itself enforce those restrictions.

*Feedback for incorrect choices:*

- **A (Recipient format only):** The subject and body are inputs to the email tool, even when the agent drafts them. Specifying only the recipient format leaves their requirements and the sending conditions unclear, increasing the risk of incorrect or inappropriate messages.  
- **C (Tool description unnecessary):** Tool descriptions give the agent details about the tool's function, appropriate uses, required arguments, output format and possible errors. Reasoning ability does not replace that information. Without error guidance, the agent may mistake an error response for valid task data.  
- **D (System prompt alone sufficient):** The system prompt can set rules for the whole agent, including email restrictions. The email tool description still needs its own use conditions, required arguments and output format so the agent can apply those rules when calling it.

---

**Question 5 — Correct Answer: C**

`create_agent` uses LangGraph to manage state, loop control and tool dispatch. LangGraph supports checkpointing: saving state so a run can resume. It also supports streaming (showing intermediate output as it arrives) and multi-agent orchestration (coordinating multiple agents). `AgentExecutor` already supported streaming; the change is using LangGraph to manage the agent's workflow. These capabilities require the appropriate configuration or execution method.

*Feedback for incorrect choices:*

- **A (More than three tools):** `AgentExecutor` already supported a tool registry with more than three tools. That capability does not distinguish the LangGraph-backed architecture.  
- **B (OpenAI model support):** `AgentExecutor` also supported OpenAI models as backends. LLM backbone compatibility is not the architectural change introduced by `create_agent`'s LangGraph integration.  
- **D (No system prompt required):** The ability to run without a system prompt is not specific to the LangGraph transition. Both `AgentExecutor` and `create_agent` support optional system prompts. The architectural advantage of LangGraph is stateful execution and orchestration compatibility.

---

## Chapter 3 Quiz: Reasoning Trace Interpretation and Critique

**Instructions:** Select the single best answer for each question. The answer key with instructor feedback follows immediately after the quiz.

---

**Question 1\.** A reasoning trace shows that an agent called a web search tool to perform arithmetic, retrieved a web page about mathematical methods, and produced an incorrect numerical answer. Which failure class best describes this trace?

- A. Faulty reasoning — the Thought step contained a logical error in the arithmetic  
- B. Incorrect tool selection — the agent used a web search tool for a task requiring a calculator or code execution tool  
- C. Observation misinterpretation — the agent correctly selected the tool but misread the retrieved result  
- D. Malformed tool call — the agent submitted an incorrectly formatted arithmetic query to the search tool

---

**Question 2\.** In a reasoning trace, Observation 3 returns a valid JSON object with a "price" field containing the correct value. Thought 4 states: "The tool returned an error — no price data is available." Which failure class most specifically describes the mistake in Thought 4?

- A. Malformed tool call — the tool call in Act 3 was incorrectly specified  
- B. Faulty reasoning — Thought 4 contains an incorrect premise about the state of the world  
- C. Observation misinterpretation — the agent correctly retrieved data but generated an incorrect interpretation in the subsequent Thought step  
- D. Incorrect tool selection — the tool was not appropriate for retrieving price data

---

**Question 3\.** An agent is asked to compose and send an email with a summary of retrieved data. The trace shows:

- **Thought 5:** Correctly identifies the email tool as appropriate.
- **Act 5:** Calls `email_tool(to="manager", subject="Summary", body=<correctly drafted content>)`.
- **Observation 5:** Returns `{"status": "error", "code": 403, "message": "Sender not authorized"}`.
- **Thought 6:** States: "Email sent successfully."

Which failure class does Thought 6 represent?

- A. Incorrect tool selection — the email tool was not appropriate for this task  
- B. Malformed tool call — the arguments to the email tool were incorrectly specified  
- C. Observation misinterpretation — the agent received a clear error status but interpreted it as a success  
- D. Faulty reasoning — the agent's logic for composing the email was incorrect

---

**Question 4\.** A developer reviews a trace in which the agent calls the same web search tool four times in a row, with small changes to the query. Each call produces similar observations, and the agent ultimately submits an incomplete answer. Which failure class is most likely, and what is a targeted change to test?

- A. Faulty reasoning — the model should be replaced with a larger one capable of better reasoning  
- B. Observation misinterpretation — the agent misread results from all four calls; clarify how it should interpret them  
- C. Loop failure — improve self-assessment in the Thought steps and review the max-iteration limit  
- D. Incorrect tool selection — the agent should have used a different tool from the first step

---

**Question 5\.** What is the main professional value of reasoning trace analysis as taught in Chapter 3?

- A. Traces allow developers to measure agent token consumption and optimize inference costs  
- B. Traces help locate and classify failures in the pipeline, investigate causes and choose a targeted change to test  
- C. Traces provide a complete audit log for regulatory compliance with the EU AI Act's Article 13 interpretability requirements  
- D. Traces allow end users to verify that the agent did not access unauthorized data sources during task execution

---

### Answer Key — Chapter 3 Quiz

**Question 1 — Correct Answer: B**

Using web search to perform this calculation is an incorrect tool selection, visible at the Act step. Web search retrieves information from the internet; a Python REPL or calculator tool can perform arithmetic. Here, the search returned a page about mathematical methods rather than a computed answer.

*Feedback for incorrect choices:*

- **A (Faulty reasoning):** Faulty reasoning involves an incorrect premise or logical inference, such as using the wrong mathematical formula. An agent can recognize that arithmetic is needed yet choose an unsuitable tool. This scenario shows that tool-selection error; it does not show a faulty formula or calculation in a Thought step.  
- **C (Observation misinterpretation):** Observation misinterpretation means misreading a tool's response, which can include an error message. Here, the search tool returned a page about mathematical methods. It retrieved information, but the task required a calculation. The scenario identifies an unsuitable tool choice; it does not describe the agent misreading the page.  
- **D (Malformed tool call):** A malformed tool call contains invalid or incorrectly formatted arguments. This scenario shows an unsuitable tool choice for arithmetic; it gives no evidence that the search query was incorrectly formatted.

---

**Question 2 — Correct Answer: C**

The Observation correctly contains the price data; the failure occurs in the subsequent Thought step, where the agent generates an incorrect description of what the Observation contained. This is observation misinterpretation: the tool performed correctly, but the agent's reading of its output was wrong.

*Feedback for incorrect choices:*

- **A (Malformed tool call):** A malformed tool call has invalid or incorrectly formatted arguments at the Act step. Such a call may fail to execute or return an error. Here, the tool returned the correct price data; the mistake described is Thought 4's claim that no data was returned.  
- **B (Faulty reasoning):** Thought 4 does contain an incorrect premise, so B describes a broader reasoning problem. C is more specific: Thought 4 misrepresents the price data returned in Observation 3. This points the investigation toward how the agent interprets tool output. Its format or documentation may need clarification; prompt instructions or model behavior may also contribute. The trace does not establish which caused the mistake.  
- **D (Incorrect tool selection):** Incorrect tool selection would mean the wrong tool was called. The scenario specifies that the tool returned valid price data — it was the right tool, correctly selected and correctly executed. The failure is entirely in the interpretation step.

---

**Question 3 — Correct Answer: C**

The tool returned an explicit error status (403, "Sender not authorized"). Thought 6's claim that the email was "sent successfully" directly contradicts the Observation. This is a clear case of observation misinterpretation — the agent failed to parse the error status correctly.

*Feedback for incorrect choices:*

- **A (Incorrect tool selection):** Thought 5 correctly identifies the email tool as appropriate for the task. The problem shown in Thought 6 is how the agent interprets the tool's response, not which tool it selected.  
- **B (Malformed tool call):** Malformed tool calls have invalid or incorrectly formatted arguments, such as an invalid recipient format or a missing required field. This question asks about Thought 6, not the arguments supplied in Act 5. Observation 5 reports an authorization error: 403, "Sender not authorized". Thought 6 treats that error as success. The tool description should explain the error and how the agent should respond. That guidance can help prevent the misreading; it does not give the agent permission to send the email.  
- **D (Faulty reasoning):** Thought 5 identifies the appropriate email tool, and the scenario states that the email content was correctly drafted. D describes a problem with the logic used to compose the email. The question asks about Thought 6, which misreads the tool's error response.

---

**Question 4 — Correct Answer: C**

The repeated searches, similar observations and incomplete answer point to a loop failure. Review the stopping conditions and any max-iteration limit already in place. A max-iteration limit caps repetition; it does not by itself produce a complete answer. Better self-assessment in the Thought steps can help the agent recognize a lack of progress and change strategy or stop. The trace does not establish the underlying cause, so these are changes to investigate and test.

*Feedback for incorrect choices:*

- **A (Model replacement):** Model replacement is rarely the most targeted fix for a loop failure. Loop failures often stem from missing stopping conditions or insufficient self-assessment prompting, both of which can be addressed through prompt engineering or system design before resorting to model change.  
- **B (Observation misinterpretation):** Observation misinterpretation means misreading a tool's response. The scenario does not show how the agent interpreted the results from each call. It therefore does not establish B's claim that results were misread on all four occasions. Clarifying how to read the results could help if a misreading were found. Here, the repeated calls and incomplete answer more directly point to a loop failure.  
- **D (Incorrect tool selection from the first step):** An unsuitable tool can contribute to repeated, unproductive calls. However, the scenario does not state the original task or describe the results closely enough to show that the tool was wrong from the first step. Repetition alone does not establish D's diagnosis. The observed pattern most directly supports investigating why the loop failed to make progress.

---

**Question 5 — Correct Answer: B**

Trace analysis helps practitioners identify the failure class and the pipeline component involved. They then use that evidence to investigate possible causes and choose a targeted change to test. This diagnostic process is the core competency developed in Chapter 3.

*Feedback for incorrect choices:*

- **A (Token consumption optimization):** Traces can show token consumption when that information is recorded. This can help developers track and reduce inference costs. Chapter 3 focuses on using traces to diagnose failures and improve agent quality.  
- **C (EU AI Act compliance):** A reasoning trace can support transparency and auditing, but it does not automatically provide a complete audit log or establish compliance. Article 13 covers transparency and instructions for deployers of high-risk AI systems, including relevant information about logging. Chapter 5 examines Article 13; Chapter 3 focuses on diagnosing failures and identifying changes to test.  
- **D (User data access verification):** Traces record reasoning steps and tool calls; whether they reveal unauthorized data access depends on what the tools log. Data access security is a system design and auditing concern, not the primary purpose of reasoning trace analysis as introduced in Chapter 3\.

---

## Chapter 4 Quiz: Prompt Engineering for Agent Behavioral Control

**Instructions:** Select the single best answer for each question. The answer key with instructor feedback follows immediately after the quiz.

---

**Question 1\.** According to Chapter 4, what is the primary distinction between prompt engineering for chatbots and prompt engineering for agents?

- A. Agent prompt engineering requires knowledge of Python, while chatbot prompt engineering is accessible to non-programmers  
- B. Agent prompt engineering specifies behavior across four independently configurable dimensions; chatbot prompting focuses mainly on improving response quality through better phrasing  
- C. Agent prompt engineering replaces tool descriptions with system instructions, consolidating behavioral control into a single location  
- D. Chatbot prompting and agent prompt engineering are equivalent; the lesson uses different terminology for the same underlying practice

---

**Question 2\.** A developer discovers that their financial analysis agent occasionally recommends specific investment products, which violates the intended scope of the agent. The developer responds by adding "do not recommend specific investment products" to the system prompt. According to the lesson's architectural principle, what is a risk of relying on this change alone?

- A. System prompt modifications require redeployment of the entire agent, making them too costly for behavioral fixes  
- B. Adding an isolated constraint is a patch that may conflict with existing instructions or leave the cause unresolved  
- C. The system prompt cannot override the agent's LLM backbone's tendencies; only fine-tuning can prevent investment recommendations  
- D. This instruction belongs in the output format constraint dimension, not the system instructions dimension

---

**Question 3\.** Which of the four behavioral control dimensions does Chapter 4 associate with reasoning patterns, such as retrieving evidence before forming a conclusion?

- A. System instructions — specify the reasoning pattern as an explicit behavioral rule  
- B. Output format constraints — require the output to include an "evidence" field before a "conclusion" field  
- C. Few-shot chain-of-thought scaffolds — demonstrate the retrieve-then-reason pattern in example traces  
- D. Tool descriptions — specify that the retrieval tool must be called before the synthesis tool

---

**Question 4\.** A developer notices that when the `response_format` parameter is set to a Pydantic model in `create_agent`, the agent consistently returns correctly structured output. However, when the same format is specified only in the system prompt as "always respond in JSON with the following fields," output format compliance is inconsistent. What best explains this difference?

- A. Pydantic models are only compatible with certain LLM backends; the inconsistency reflects a model compatibility issue  
- B. `response_format` adds schema validation; system prompt instructions request the format but do not provide the same check  
- C. The system prompt instruction is processed after the tool calls, while `response_format` is applied before tool calls, creating a timing difference  
- D. Pydantic models compress the JSON schema, reducing token count and improving LLM compliance with the format

---

**Question 5\.** The Module 2 hands-on project requires documenting "three specific behavioral constraints and the prompting mechanism used to enforce each." A student writes: "Constraint 1 — The agent will only use verified data sources. Mechanism — System prompt." Which follow-up question should the student answer to demonstrate understanding of the architectural principle?

- A. How many tokens does the system prompt instruction add to the context window?  
- B. What is the `system_prompt` parameter's data type in `create_agent`?  
- C. How was this constraint tested systematically before deployment, and what logging mechanism detects violations in production?  
- D. Can this constraint be implemented in the `response_format` parameter instead?

---

### Answer Key — Chapter 4 Quiz

**Question 1 — Correct Answer: B**

Chapter 4 treats agent prompt engineering as a design discipline for specifying behavior. Its four dimensions are system instructions, tool descriptions, few-shot CoT scaffolds and output format constraints. Each can be configured separately and can affect reliability, but their effects can interact. For example, system instructions and tool descriptions can give conflicting guidance. These controls need to be tested both separately and together.

*Feedback for incorrect choices:*

- **A (Python requirement):** The lesson distinguishes the *scope and purpose* of the prompts. It does not define the difference by whether the developer knows Python.  
- **C (Tool descriptions replaced by system instructions):** Tool descriptions remain one of the four dimensions. They guide when and how the agent uses individual tools. System instructions set the agent's broader role and constraints. Both can influence behavior; one does not replace the other.  
- **D (Equivalent practices):** The lesson explicitly distinguishes agent prompt engineering from chatbot prompting in terms of scope, purpose, and professional discipline. Treating them as equivalent misses the chapter's central argument.

---

**Question 2 — Correct Answer: B**

Adding a clear instruction can help, but treating it as the whole fix is the patch approach the lesson warns against. As patches accumulate, their instructions can interact unpredictably, and the original problem may remain unresolved. The architectural approach defines the agent's role and behavioral boundaries at design time, tests them systematically and monitors violations in production. For this agent, review those boundaries, investigate the unwanted recommendations and test the correction with the other controls.

*Feedback for incorrect choices:*

- **A (Redeployment cost):** The lesson's concern is architectural: whether the change fits the agent's role and works with its other controls. It does not identify redeployment cost as the problem.  
- **C (Fine-tuning required):** System instructions can guide the agent's behavior, so fine-tuning is not the only possible response to this problem. Their effectiveness still needs to be tested. The lesson warns against relying on isolated prompt additions, not against using system instructions as part of a coherent design.  
- **D (Wrong dimension):** The investment recommendation constraint belongs in the system instructions dimension (role definition and scope constraints). Output format constraints govern response structure, not the content of what the agent may recommend.

---

**Question 3 — Correct Answer: C**

Few-shot chain-of-thought scaffolds demonstrate reasoning patterns through worked example traces. A trace that retrieves evidence before forming a conclusion gives the model a template to follow. The lesson assigns scaffolds the role of specifying "what patterns of reasoning the agent should follow." The example can guide the agent; its effectiveness still needs to be tested with the intended model and task.

*Feedback for incorrect choices:*

- **A (System instructions):** System instructions can state a reasoning rule, such as "always retrieve evidence before forming conclusions." Few-shot CoT scaffolds add a worked example showing how to follow it. Chapter 4 associates that demonstration with reasoning patterns; it does not establish that examples always work better than rules.  
- **B (Output format constraints):** Requiring an "evidence" field before a "conclusion" field constrains the *output structure*, not the *reasoning process* that produces the output. An agent could still form its conclusion first and then populate the evidence field retroactively.  
- **D (Tool descriptions):** Tool descriptions specify when and how individual tools should be used. They can include instructions about order, such as calling retrieval before synthesis. This option states that order as a rule; it does not demonstrate the reasoning pattern in a worked trace.

---

**Question 4 — Correct Answer: B**

`response_format` uses the Pydantic model as a schema defining the expected fields and data types. LangChain uses the provider's structured-output support or tool calling and validates the result against that schema. Validation is a hard constraint: output that fails the schema check is not accepted as a valid structured response. A format instruction in the system prompt is a soft constraint: it asks the model to comply but adds no validation by itself. Invalid output can lead to a correction attempt or an error, depending on the strategy and settings. Valid structure does not guarantee factually correct content.

*Feedback for incorrect choices:*

- **A (Backend compatibility):** Structured output needs support from the chosen model and provider for the selected strategy. That matters during setup, but the example describes a working structured-output path. The difference here is validation versus a prompt-only formatting request.  
- **C (Timing difference):** The system prompt is included in model calls, including those that lead to tool use. `response_format` configures structured output during the agent's run. The relevant difference is schema validation, not the ordering claimed in C.  
- **D (Token compression):** A Pydantic model defines the output schema. It does not automatically compress the JSON schema or reduce token count. The relevant difference here is that the response is checked against the schema.

---

**Question 5 — Correct Answer: C**

The lesson states: "define behavioral boundaries clearly at design time, test them systematically before deployment, and instrument the agent to detect and log behavioral violations in production." Naming a constraint and its mechanism is only the start. The documentation should also explain how the constraint was tested and how violations would be detected and logged.

*Feedback for incorrect choices:*

- **A (Token count):** Token count is an engineering optimization concern, not a test of architectural understanding. Knowing how many tokens the instruction adds does not demonstrate that the student understands how to validate that the constraint works or detect when it fails.  
- **B (Parameter data type):** Knowing the data type of `system_prompt` is a technical implementation detail. It does not demonstrate understanding of the behavioral control architecture or the principle that behavioral boundaries must be tested and monitored.  
- **D (response\_format alternative):** Choosing a suitable mechanism is a valid design question. But `response_format` checks output structure; it does not, by itself, verify the sources the agent uses. C asks how the constraint is tested and how violations are detected.

---

## Chapter 5 Quiz: Architectural Trade-off Assessment for Production Deployment

**Instructions:** Select the single best answer for each question. The answer key with instructor feedback follows immediately after the quiz.

---

**Question 1\.** The Chapter 5 six-dimension trade-off framework characterizes architectural selection as a "multi-objective optimization problem." What does this mean for a practitioner choosing between ReAct and ToT?

- A. The practitioner should always select the architecture that maximizes accuracy, since accuracy is the primary objective in professional AI deployment  
- B. The practitioner must evaluate trade-offs across all six dimensions simultaneously — optimizing for one dimension (e.g., accuracy) may require accepting worse performance on another (e.g., cost or interpretability)  
- C. Multi-objective optimization requires running both architectures in parallel and selecting the one with the better aggregate score  
- D. The six dimensions are weighted equally, so the architecture that scores highest on average across all six is always the correct choice

---

**Question 2\.** The EU AI Act's Article 13 requires that high-risk AI systems be "sufficiently transparent" to enable operators to understand and interpret the system's outputs. A team is deploying a legal document review agent. Which architectural choice most directly supports Article 13 compliance?

- A. LATS, because its branching search produces the most accurate results in legal document analysis  
- B. ReAct, because its linear Thought/Action/Observation trace is more auditable than LATS's branching trace, making it easier for operators to understand and interpret each reasoning step  
- C. CoT, because it produces no tool calls and therefore has no external data sources that would require disclosure  
- D. Tree of Thoughts, because its evaluation of multiple reasoning paths ensures higher accuracy for legal reasoning tasks

---

**Question 3\.** The lesson states that a LATS agent in a high-risk domain "may face regulatory scrutiny that a ReAct agent would not, precisely because the branching trace is harder to audit." What specific property of the LATS trace creates this auditing challenge?

- A. LATS traces are encrypted by default for security, preventing auditors from reading the reasoning steps  
- B. LATS generates and evaluates multiple branching reasoning paths with action-observation pairs at each node; auditing requires reviewing all explored branches, not just the final path chosen  
- C. LATS traces are stored in a proprietary format that regulatory agencies cannot currently parse  
- D. LATS requires more LLM calls, producing a longer trace than ReAct that takes more time to review but is not substantively harder to audit

---

**Question 4\.** The NIST AI Risk Management Framework (AI RMF 1.0) defines four core functions: Govern, Map, Measure, and Manage. Which function most directly corresponds to the activity of "selecting a reasoning architecture based on explicit evaluation of risk across the six dimensions"?

- A. Govern — establishes the organizational policies under which AI risk decisions are made  
- B. Map — identifies and classifies AI risks in the context of the specific deployment, which provides the risk evidence that informs architecture selection  
- C. Measure — quantifies AI risks using defined metrics, producing the data that confirms the selected architecture meets risk thresholds  
- D. Manage — implements risk mitigation controls, of which architecture selection is one example

---

**Question 5\.** A team is building an e-commerce product recommendation agent with the following constraints: (a) response time must be under 500ms, (b) accuracy requirements are moderate — imprecise recommendations reduce user satisfaction but carry no safety risk, (c) interpretability is not a regulatory requirement, and (d) the task involves retrieving live inventory data. Applying the six-dimension framework, which architecture is most appropriate?

- A. LATS — maximizes accuracy and handles complex product relationships better than simpler paradigms  
- B. Tree of Thoughts — explores multiple recommendation paths to select the best option  
- C. ReAct — meets the latency constraint, supports live tool use for inventory retrieval, satisfies moderate accuracy requirements at reasonable cost, and requires no regulatory interpretability compliance  
- D. Chain-of-Thought — produces the most interpretable traces, which would be useful if the team later needs to explain its recommendations

---

### Answer Key — Chapter 5 Quiz

**Question 1 — Correct Answer: B**

Multi-objective optimization means that no single dimension dominates all others, and improving performance on one dimension typically requires accepting trade-offs on others. The practitioner must explicitly evaluate all six dimensions and make a context-appropriate choice, not simply optimize for the highest score on the most salient dimension.

*Feedback for incorrect choices:*

- **A (Accuracy always primary):** Accuracy is one of six dimensions in the framework. In some deployment contexts — those with tight latency constraints, regulatory interpretability requirements, or limited computational budgets — accuracy may not be the dominant selection criterion. A framework that always maximizes one dimension is not multi-objective.  
- **C (Parallel deployment):** The lesson describes the six-dimension framework as a *selection* tool — it guides the choice of architecture before deployment, not a post-hoc comparison. Running both architectures in parallel and selecting the winner is an empirical approach distinct from the framework-based assessment the lesson introduces.  
- **D (Equal-weight average):** The lesson does not assign equal weights to all six dimensions. The framework is context-sensitive — different deployment contexts make different dimensions dominant. A healthcare deployment heavily weights safety/risk; a real-time consumer product heavily weights latency.

---

**Question 2 — Correct Answer: B**

ReAct's linear Thought/Action/Observation trace is more auditable than LATS's branching structure because operators and auditors can follow a single, sequential reasoning chain to understand how each step led to the next. Article 13 requires that operators can understand and interpret the system's outputs — linear traces more readily satisfy this requirement in legal document analysis.

*Feedback for incorrect choices:*

- **A (LATS for accuracy):** LATS may produce more accurate results, but Article 13 imposes an interpretability constraint that is legally binding for high-risk systems. In a high-risk legal context, a more accurate but less auditable architecture may not satisfy regulatory requirements. The lesson explicitly notes this tension.  
- **C (CoT for minimal disclosure):** CoT's lack of tool calls is not a compliance advantage — it is a capability limitation. CoT cannot access live documents, current legal databases, or real-time information, making it insufficient for legal document review. Article 13 compliance is about interpretability of reasoning, not minimizing external data use.  
- **D (ToT for accuracy):** ToT, like LATS, explores branching reasoning paths. Its evaluation of multiple alternatives produces a trace that is harder to audit than ReAct's linear trace, creating the same Article 13 compliance challenge as LATS.

---

**Question 3 — Correct Answer: B**

LATS generates multiple reasoning branches, with each branch including action-observation pairs at every node. An auditor reviewing a LATS trace must review not only the final selected path but all explored branches to understand why alternative paths were rejected. This is substantively more complex than auditing a single linear ReAct trace.

*Feedback for incorrect choices:*

- **A (Encrypted by default):** LATS traces are not encrypted by default. This is not a documented property of LATS and has no basis in the chapter materials. The auditing challenge is structural — branching complexity — not a security or access issue.  
- **C (Proprietary format):** LATS traces in LangChain implementations are produced in standard formats. The audit challenge is the quantity and complexity of information to review, not a format incompatibility with regulatory tools.  
- **D (Longer but not harder):** This option incorrectly characterizes the challenge as purely one of volume. The difficulty is qualitative: branching traces require understanding why each branch was evaluated, what the node-quality heuristics produced at each step, and how the final path was selected from among alternatives.

---

**Question 4 — Correct Answer: B**

The NIST AI RMF's "Map" function involves identifying and categorizing AI risks in the specific organizational and deployment context. Selecting an architecture based on explicit risk evaluation across the six dimensions is a mapping activity — it identifies which risks are present, which dimensions are most sensitive, and which architectural choice best addresses the risk profile.

*Feedback for incorrect choices:*

- **A (Govern):** Govern establishes organizational policies, accountabilities, and cultures for AI risk management — the institutional framework within which individual decisions like architecture selection are made. It is a prerequisite for the mapping activity but is not the function that corresponds to the specific activity of architecture selection.  
- **C (Measure):** Measure involves quantifying and analyzing AI risks using defined metrics. This function applies *after* the architecture has been selected and deployed — it evaluates whether the implemented system meets risk thresholds. Architecture selection precedes measurement.  
- **D (Manage):** Manage implements risk mitigation plans based on measured risks. While architecture selection is a form of risk management, it more precisely fits the Map function's identification and classification activity. Manage typically involves ongoing controls, monitoring, and incident response after deployment.

---

**Question 5 — Correct Answer: C**

ReAct satisfies all four stated constraints: (a) its linear loop has lower latency than ToT or LATS; (b) its accuracy is sufficient for moderate-risk recommendation tasks; (c) interpretability is not a regulatory factor in this context; and (d) it supports tool use for live inventory retrieval. The six-dimension framework identifies ReAct as the appropriate choice when cost and latency are binding constraints and accuracy/interpretability requirements are moderate.

*Feedback for incorrect choices:*

- **A (LATS):** LATS is ruled out by constraint (a) — its multiple LLM calls per step and branching search structure make it unlikely to meet a 500ms latency requirement. The lesson explicitly notes that LATS is appropriate "when cost and latency constraints permit."  
- **B (Tree of Thoughts):** ToT also incurs higher computational cost than ReAct due to multi-branch generation and evaluation. The lesson identifies four conditions that justify ToT's cost — none of which apply here: the state space for product recommendations is not exceptionally large, backtracking is not necessary, and computational budget is constrained by latency requirements.  
- **D (Chain-of-Thought):** CoT does not support tool use — it operates entirely within the model's parametric knowledge. Constraint (d) requires retrieving live inventory data, which CoT cannot perform. Selecting CoT for its interpretability in a context where the team has no current interpretability requirement and tool use is mandatory misapplies the six-dimension framework.

---

*Created: C. Lizárraga · Updated: M. Yung*