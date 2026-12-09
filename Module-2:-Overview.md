## Agent Reasoning Architectures and Tool Integration
**Time:** 8 hours

<!-- <p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/BuildingAIAutomationPipelines.png" width=900> -->

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/LLM_Agent_Reasoning_Paradigms_Comparison.png" width=900 alt="Comparison of a single reasoning chain, a tool-use loop and two branching searches."></p>

The four columns show different ways to solve a task. The cost symbols illustrate the extra work that calls and branches can add. Chapter 1 explains when each approach helps.

<details>
<summary>Read the four approaches as text</summary>

- **Chain-of-Thought.** The model generates intermediate steps along one path. It can draw on training and facts in the prompt. The gains from prompting depend on the model and the task.
- **ReAct.** The model requests a tool, receives an observation and uses it to choose the next step. A search can retrieve newer information if the tool has access to it.
- **Tree of Thoughts.** The system generates possible next steps, evaluates them and can return to an earlier branch to try another path.
- **Language Agent Tree Search.** The system explores alternative reasoning and action paths. Tool results, model evaluations and reflections on earlier attempts guide the search.

</details>

***

<p><b>Presentation slides:</b> <a href="https://docs.google.com/presentation/d/18iMJ_qKCkkiBZctg-Wx29b581gopU789gvLgZqUpWQA/edit?usp=sharing"><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Module2_Intro.png" width=600 alt="Open the Module 2 presentation slides on reasoning and tools"></a></p>

***
## a. Introduction (~2 min)

Module 2 builds on Module 1 by showing how an agent actually reasons and acts. You will move from ideas to practical tools, learning how different reasoning approaches work and how agents use tools in real workflows.

The module introduces core concepts such as prompt design, reasoning traces, and architectural trade-offs. You will read about major reasoning paradigms, build a multi-tool agent in LangChain, and learn how to evaluate whether a design is appropriate for a real-world task.


## b. Topics Covered (~1 min)

* **Reasoning paradigms**: Compare Chain-of-Thought, ReAct, Tree of Thoughts, and LATS (Language Agent Tree Search).
* **ReAct loop**: Understand the Thought → Action → Observation cycle.
* **Tool integration**: Learn how agents connect to tools through LangChain.
* **Prompt design**: See how instructions and examples shape agent behavior.
* **Trace evaluation**: Practice reading reasoning traces and spotting failures.

## c. Learning Objectives (~1 min)

+ **Compare** major agent reasoning paradigms.
+ **Explain** the ReAct loop and tool-calling process.
+ **Build** a multi-tool agent in LangChain.
+ **Evaluate** reasoning traces using a structured rubric.
+ **Choose** an appropriate agent design for a real task.

## d. Module 2 Checklist (~2 min)

| Chapter | Type | Time | Primary LOs | Deliverable |
| :--: | :-- | :-- | :-- | :-- |
| **1** | The Four Agent Reasoning Paradigms | 0.5 hrs | LO 1 | Chapter 1 Quiz |
| **2** | Tool Integration Architecture | 0.5 hrs | LO 2 | Chapter 2 Quiz |
| **3** | Evaluating an Agent Reasoning Trace | 0.5 hrs | LO 4 | Chapter 3 Quiz |
| **4** | Prompt Engineering for Agents | 1.0 hr | LO 3 | Chapter 4 Quiz |
| **5** | Architectural Trade-off Assessment | 1.0 hr | LO 5 | Chapter 5 Quiz |
| **Lab** | Guided Lab Exercise | 2.0 hrs | LO 2, 3 | Colab Notebook + Agent Instruction Log |
| **Project** | Hands-On Project | 2.0 hrs | LO 3, 4 | Add your own tool |
| **Discussion** | Project Proposal and Peer Review | 0.5 hr | LO 5 | Discussion post and two peer replies |


## e. Grade Weight Summary

| Grade Weight Summary |
| :-- |
| Chapter Quizzes (Units 1–5): 100% of the module grade (20% each) |
| Discussion Post + Peer Reply: required for the certificate. Graded for completion. Give meaningful feedback to your classmates. |