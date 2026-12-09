## From Prompts to Pipelines: Thinking Like an Automation Designer.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/The_New_Frontier.png" width=900 alt="Infographic titled &#x27;The New Frontier: AI Agents &amp; Automation&#x27; covering the rise of agentic orchestration (multi-agent systems and agentic engineering) and localization and infrastructure trends such as local inference and modular tooling, with a tool-comparison table across orchestration, local inference, and workflow AI categories.">

## Foundational Concepts for Module (~7 min)

In Module 1, you move from prompting a model for a response to designing a workflow an agent can carry out. Three ideas carry through the course:

- **Agents can act on a goal.** A chatbot can suggest how to organize a folder. An agent with permission to use file tools can inspect the folder, plan a change, carry it out and check the result. That is the four-stage agent loop: perceive → plan → act → observe. The agent can pause for human approval when the workflow calls for it.
- **Automation tools span a spectrum.** No-code, low-code, and code-first tools suit different people and workflows. Choosing among them means weighing technical skill, risk, and organizational requirements.
- **Your own work is the starting point.** In the Workflow Audit, you map two workflows from your professional practice and assess their automation potential. You rate how clearly rules describe each workflow and how serious an error would be. The audit becomes a portfolio artifact you will use in Modules 2–5. Recording the steps and decision rules now gives you something specific to build and test later.

You’ll also get hands-on practice. In Lab A you’ll try three prompts with a model. In Lab B you’ll give an agent a file task and check what it creates. Record your starting point in a self-assessment. Revisit it in Module 5 to see how your skills have developed.

The readings introduce five ideas you’ll use throughout the course: what agents do, how automation tools differ, what AI literacy means in your work, how to break down workflows, and how to put AI to use responsibly from the start.

### Chapter 1: Redefining Intelligence — What AI Agents Actually Are

#### i. Chapter 1 Lesson (~14 min)
People often confuse AI agents with chatbots, search engines, and rule-based scripts. That confusion can lead to unrealistic expectations and poor decisions about how to automate a task. This chapter explains the differences so you can choose suitable tools and decide where human oversight is needed.

#### The four-stage agent loop

Wooldridge and Jennings (1995) — the foundational theoretical paper on intelligent agents —
define an agent as a computer system capable of autonomous action in an environment in
order to meet its design objectives. The critical word is 'autonomous': an agent acts without
continuous human direction. The LangChain Conceptual Guide operationalizes this definition in
contemporary practice through a four-stage agent loop:

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Four_Stage_Agent_Loop.png" width=800 alt="Table walking through the four stages of the agent loop (Perceive, Plan, Act, and Observe), describing what the agent does at each stage, the underlying technical mechanism, and a professional consultant analogy.">

- **Perceive:** Reads the current environment state.
- **Plan:** Decides what action to take next.
- **Act:** Executes the chosen action via a tool call.
- **Observe:** Reads the tool output and updates state.

**Goal:** Check whether an invoice has already been paid.

- **Perceive:** Read the supplied invoice details.

- **Plan:** Decide to look for a matching payment.

- **Act:** Search the payment records using a tool.

- **Observe:** Read the result and use it to choose the next step.


#### Four properties in Wooldridge and Jennings’ account of agency (1995)

* **Autonomy:** The agent operates without continuous human direction. It makes decisions based
on its own internal state and goals, not external prompts at each step.
* **Reactivity:** The agent perceives its environment and responds to changes in that environment in a timely fashion. It is not executing a fixed script.
* **Pro-activeness:** The agent does not merely react to stimuli; it exhibits goal-directed behavior,
taking initiative to achieve design objectives.
* **Social ability:** The agent can interact with other agents (and humans) using defined communication protocols. This is essential for multi-agent systems introduced in Module 4.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Critical_Distinctions.png" width=800 alt="Four examples compared below: a chatbot, a rule-based script, an API call, and a search engine."></p>

<details>
<summary>Read the four examples in the figure</summary>

| System in this example | What it does |
|---|---|
| Single-turn chatbot without tools | Replies to the prompt. It has no memory across turns and cannot check a payment record or act on the reply. |
| Rule-based script | Follows the steps and branches someone wrote in advance. The rules determine what happens when a payment record is missing. |
| One API call | Sends one request to another system and receives a response. An agent can use that response to choose its next action. |
| Search engine | Retrieves results for a query. The person or agent using it decides whether those results answer the question and what to do next. |

</details>

> #### Why this matters
>
> In the invoice example, a script can run the same lookup every time. An agent can use the result to decide what to do next. When you design either system, decide which records it can access, how you will check its work, and when a person should approve an action.

#### ii. Learning Resources

* [LangChain - What are Agents?](https://docs.langchain.com/oss/python/langchain/agents)
* Wooldridge, M., & Jennings, N. R. (1995). [Intelligent agents: Theory and practice](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1:-Intelligent-Agents-(book-summary)). The knowledge engineering review, 10(2), 115-152.
* [Video 1: "What are Agents?"](https://www.youtube.com/watch?v=F8NKVhkZZWI) - IBM Technology

[**👁️‍🗨️ Reading Guide Chapter 1 - Redefining Intelligence, what AI agents actually are**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1.2-Addendum#reading-guide-1--chapter-1-redefining-intelligence--what-ai-agents-actually-are)

#### iii. [👁️‍🗨️ Chapter 1 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1.2-Addendum#chapter-1-quiz--redefining-intelligence-what-ai-agents-actually-are)
***

### Chapter 2: The Automation Ecosystem — Three Paradigms, One Spectrum

#### i. Chapter 2 Lesson (~10 min)
Automation tools differ in how much technical skill they require and how much you can customize them. Choosing a tool that does not fit your workflow can waste time and money, put data at risk, or leave your team unable to maintain it.

### Three Automation Paradigms:
- No-code: connect ready-made steps through a visual interface.
- Low-code: build most of a workflow with visual tools and ready-made steps, adding code when customization is needed.
- Code-first: build the workflow mainly by writing code.

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Automation_Tools.png" width=800 alt="Comparison of no-code, low-code, and code-first approaches by tools, users, setup effort, flexibility, cost, data governance, and workflow fit. All three data governance cells read: Depends on where the workflow runs and which services it uses."></p>

**Two Critical Observations Emerge From The Comparison.** 

First, the paradigms are not hierarchically ranked. No-code is not inferior to code-first; each is appropriate in different contexts. A seasoned
AI engineer who builds a no-code workflow for a repetitive administrative process is exercising
professional judgment, not laziness. 

Second, check **data governance** for all three approaches. For each column in the figure, check where the workflow runs and which services receive its data. Your team can host an n8n workflow on its own server and still send invoice details to an outside service through an API. For **data sovereignty**, check which jurisdictions’ laws apply to the data along that route. If a vendor processes sensitive data, your organization may need a data processing agreement to meet its regulatory obligations.


#### ii. Learning Resources 

* Long, D., & Magerko, B. (2020, April). [What is AI literacy? Competencies and design considerations](https://dl.acm.org/doi/pdf/10.1145/3313831.3376727). In Proceedings of the 2020 CHI conference on human factors in computing systems (pp. 1-16).
* Ng, D. T. K., Leung, J. K. L., Chu, S. K. W., & Qiao, M. S. (2021). [Conceptualizing AI literacy: An exploratory review](https://www.sciencedirect.com/science/article/pii/S2666920X21000357). Computers and Education: Artificial Intelligence, 2, 100041.

[**👁️‍🗨️ Reading Guide Chapter 2 - Automation Landscape Overview**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1.2-Addendum#reading-guide-4--chapter-2-the-automation-ecosystem--three-paradigms-one-spectrum)

#### iii. [👁️‍🗨️ Chapter 2 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1.2-Addendum#chapter-2-quiz--the-automation-ecosystem-three-paradigms-one-spectrum)

***

### Chapter 3: AI Literacy as a New Professional Imperative

#### i Chapter 3 Lesson

Ng, Leung, Chu, and Qiao (2021) reviewed the AI literacy literature and identified the four aspects shown below.
Long and Magerko (2020) complement this with seventeen specific AI literacy competencies,
organized into five families. Together, these frameworks articulate what it means to be literate in AI —
not merely to use AI tools, but to understand, evaluate, and create with them.

**Four aspects of AI literacy**

[Ng et al. (2021, Table 4)](https://doi.org/10.1016/j.caeai.2021.100041) identified these four aspects of AI literacy. The examples below show how each appears in this course.

**Know and understand AI**

Understand the concepts, capabilities, and limitations of AI systems. Study the agent loop and the properties of autonomous agents. Connect these ideas to what LLMs can and cannot do without tools.

Module 1: agent reading and video, glossary, and concept quiz.

**Use and apply AI**

Use AI tools to complete real work. In the guided labs, run a language model and give an agent a structured task. Inspect what it does and what it produces.

Module 1: guided labs. Follow the tool instructions for your chosen lab route.

**Evaluate and create AI**

Evaluate AI outputs, compare automation approaches, and identify possible failures. Creation means designing original AI-enabled solutions for real problems. In Module 1, assess workflows using the two-dimensional matrix, justify your ratings, and write specifications that support later automation.

Module 1: Workflow Audit and Paradigm Selection Reflection. Agent building continues in later labs.

**AI ethics**

Consider who could benefit or be harmed by an AI system. Check fairness, privacy, and who is accountable for decisions. Apply these checks when learning about, using, evaluating, and creating AI.

Module 1: ethics questions in Reading Guide 3 and consequence-severity assessment in the Workflow Audit.

<details>
<summary>See how the original course diagram grouped the activities</summary>

The diagram shows evaluation and creation in separate boxes. Ng et al. group them together and include ethics as the fourth aspect. For the current lab tools, follow the [Module 1 Activities instructions](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1:-Activities).

<p><img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Four_PIllars_AI_Literacy.png" width="800" alt="Original course diagram connecting knowing AI to the reading, using AI to the labs, evaluating AI to the workflow audit and creating with AI to later modules."></p>

</details>

Long and Magerko (2020) describe AI literacy as more than knowing how to operate AI tools. It includes recognizing when a system uses AI and considering the ethical and social effects of its decisions. This course also asks you to explain AI concepts accurately to non-specialists. For example, you should be able to explain a tool’s limitations to a colleague before they rely on it. That is why the course develops technical implementation alongside communication and evidence-based reasoning.

#### ii. Learning Resources

* Long, D., & Magerko, B. (2020, April). [What is AI literacy? Competencies and design considerations](https://dl.acm.org/doi/pdf/10.1145/3313831.3376727). In Proceedings of the 2020 CHI conference on human factors in computing systems (pp. 1-16).
* Ng, D. T. K., Leung, J. K. L., Chu, S. K. W., & Qiao, M. S. (2021). [Conceptualizing AI literacy: An exploratory review](https://www.sciencedirect.com/science/article/pii/S2666920X21000357). Computers and Education: Artificial Intelligence, 2, 100041.

[**👁️‍🗨️ Reading Guide Chapter 3 - AI Literacy**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1.2-Addendum#reading-guide-3--chapter-3-ai-literacy-as-a-new-professional-imperative) - Ng et al. (2021): AI Literacy Framework

#### iii. [👁️‍🗨️ Chapter 3 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1.2-Addendum#chapter-3-quiz--ai-literacy-as-a-new-professional-imperative)

***

### Chapter 4: Workflow Thinking as a Professional Competency

#### i. Chapter 4 Lesson

Jeannette Wing (2006) argues that computational thinking is a skill for everyone, like reading and arithmetic, not just for computer scientists. It includes breaking problems into smaller parts, recognizing patterns, and identifying the details that matter to a solution. In this chapter, you will use the **Workflow Decomposition Framework** to map a work process. You will then use the **Two-Dimensional Automation Assessment** to consider which steps can follow clear rules and what could happen if they go wrong.

**The Workflow Decomposition Framework**

<img src="https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/blob/main/images/Workflow_Automation_Components.png" alt="The six workflow components are described in the table below" width="800">

Use these six components to map a workflow for automation: Trigger, Sequential Steps, Tools and Resources, Conditional Branches, Error Handling, and Output.

| Component | Definition | Why It Matters for Automation |
|---|---|---|
| Trigger | The specific event that starts the workflow, such as a received email, a scheduled time, a form submission, or a file upload. | An agent needs a clearly defined trigger. Otherwise, it may start at the wrong time or fail to start when needed. |
| Sequential Steps | The actions in a workflow, in order. Each step must be atomic (one distinct action) and unambiguous. The Workflow Audit Project requires at least four steps. | An agent needs a clear description of what to do at each step. Ambiguous instructions can lead it to take the wrong action. |
| Tools and Resources | The systems, files, APIs, and data sources used at each step. The names must be specific: for example, 'Google Sheets API', not 'spreadsheet'. | Specific system and resource names help the designer identify the tools and access an agent needs. A vague label such as "spreadsheet" leaves those requirements unclear. |
| Conditional Branches | Decision points where the workflow follows different paths depending on whether a condition is met. These branches use if/then logic. | Conditional branches specify which action an agent should take when a condition is met or not met. Missing branches can cause incorrect results without a warning. |
| Error Handling | The fallback logic that defines what happens when a step fails, returns unexpected output, or times out. | An agent used in day-to-day work needs a defined response to failures. Depending on the problem, it may retry a step or stop and alert a person. |
| Output | The workflow's final deliverable, with its file format, destination, recipient, and content type specified precisely. | An agent needs a clearly defined output and stopping rules (termination conditions). Without clear stopping rules, it may stop too soon or keep trying when it cannot complete the task. |

**The Two-Dimensional Automation Assessment Framework**

This framework assesses two independent dimensions of a workflow: how fully its steps can be specified as rules and how serious an error could be.

**Dimension 1 — Rule-Based Specification (1–5 scale)**

How fully can this workflow be specified as a set of rules that apply consistently, without human judgment, across all expected inputs?

- A score of 5 means every step has a deterministic rule.
- A score of 1 means every step requires human judgment that cannot be codified.
- Higher scores indicate higher automation potential.

**Dimension 2 — Consequence Severity of Errors (1–5 scale, inverse)**

If an automated step produces an incorrect output, how severe are the consequences?

- A score of 1 means errors are immediately visible, easily corrected, and costless (low severity = high automation potential).
- A score of 5 means errors are irreversible, legally significant, or harmful to people (high severity = lower automation potential regardless of rule-based specification).

**INTERPRETING THE OUTPUT**

The framework produces two ratings, which the project combines into an automation-potential score. A workflow can be highly rule-based and high-stakes. This combination does not rule out automation, but it mandates human-oversight checkpoints, extensive testing, and explicit approval gates before the agent takes any irreversible action.

**Shared vocabulary**

These terms will be used throughout the course:

- **Rule-based:** steps follow rules that specify what to do for the expected inputs.
- **High-stakes:** an error could have serious consequences.
- **Reversibility:** how easily an action or result can be undone or corrected.
- **Blast radius:** how far an error's effects could spread, including the people, records, and later steps affected.

#### ii. Learning Resources

* Merrill, M. D. (2002). [First principles of instruction](https://link.springer.com/content/pdf/10.1007/bf02505024.pdf). Educational technology research and development, 50(3), 43-59
* Wiggins, G. P., & McTighe, J. (2005). [Understanding by design](https://pdfs.semanticscholar.org/03e8/20730a873e7f44dbb1f64e4f047b9b321460.pdf). Ascd
* Wing, J. M. (2006). [Computational thinking](https://dl.acm.org/doi/pdf/10.1145/1118178.1118215). Communications of the ACM, 49(3), 33-35

[**👁️‍🗨️  Reading Guide Chapter 4 - Workflow thinking**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1.2-Addendum#reading-guide-2--chapter-4-workflow-thinking-as-a-professional-competency) (Wing on computational thinking and the two agent readings listed in the guide).


#### iii. [👁️‍🗨️ Chapter 4 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1.2-Addendum#chapter-4-quiz--workflow-thinking-as-a-professional-competency)

***

### Chapter 5: Responsible AI — From Principle to Practice, Starting Now

#### i. Chapter 5 Lesson

Module 1 treats responsible deployment as part of assessing a workflow for automation, not as a separate ethics topic. The consequence severity dimension asks how serious the harm could be if an automation makes an error. The NIST AI Risk Management Framework (2023) and the AI4People ethical principles (Floridi et al., 2018) provide the governance concepts and ethical principles we will use throughout the course.

**NIST AI RISK MANAGEMENT FRAMEWORK (2023)**

The NIST AI RMF 1.0 identifies four core functions for managing risk throughout an AI system's lifecycle: Govern, Map, Measure, and Manage. This module introduces Map: understanding where and how an AI system will be used, what risks it could create, and who could be affected. The Workflow Audit Project gives you practice with this work. You identify two workflows, assess their rule-based specification and consequence severity, and document what could happen if automation makes an error.

>[!NOTE] 
> FOUNDATIONAL PRINCIPLE <br>
> 'The AI did it' is never a complete ethical or legal answer. When an AI agent takes an action, such as sending an email, modifying a file, charging a payment or contacting a person, a human being or organization is accountable for that action. The agent is a tool; the designer, deployer, and
> operator of that tool bear the accountability. This principle will be reinforced in every module
> and constitutes the foundational ethical commitment of the course.

Floridi et al.'s (2018) AI4People framework articulates five ethical principles for AI systems that
professional practitioners should be able to identify and apply: 
* beneficence (AI should benefit people), 
* non-maleficence (AI should not harm people), 
* autonomy (AI should preserve human agency), 
* justice (AI's benefits and risks should be equitably distributed), and 
* explicability (affected parties should be able to understand AI decisions and identify who is accountable for them).

These principles guide design decisions for production AI systems. For example, requiring a person to approve an email before an agent sends it is an oversight mechanism that can help catch harmful errors. Other decisions concern error handling, permission scoping (limiting what the system can access or do), and audit logging (recording its actions for later review).



#### ii. Learning Resources

* Tabassi, E. (2023). [Artificial intelligence risk management framework (AI RMF 1.0)](https://doi.org/10.6028/NIST.AI.100-1) (NIST AI 100-1). National Institute of Standards and Technology.
* Floridi, L., Cowls, J., Beltrametti, M., Chatila, R., Chazerand, P., Dignum, V., ... & Vayena, E. (2018). [AI4People—An ethical framework for a good AI society: Opportunities, risks, principles, and recommendations](https://link.springer.com/content/pdf/10.1007/s11023-018-9482-5.pdf). Minds and machines, 28(4), 689-707.

[**👁️‍🗨️ Reading Guide Chapter 5 - Responsible AI**](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1.2-Addendum#reading-guide-5--chapter-5-responsible-ai--from-principle-to-practice-starting-now)

#### iii. [👁️‍🗨️ Chapter 5 Quiz](https://github.com/UA-AI2S/AI-Automation-and-Agents-v3/wiki/Module-1.2-Addendum#chapter-5-quiz--responsible-ai-from-principle-to-practice-starting-now)

***

Created: 04/20/2026 (C. Lizarraga) <br>
Update: 07/21/2026 (M. Yung)







