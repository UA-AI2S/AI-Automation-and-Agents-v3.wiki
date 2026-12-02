# A: Module 1.2 Reading Guides
## From Prompts to Pipelines: Thinking Like an Automation Designer

These reading guides are designed to accompany the assigned sources for each chapter of Module 1. Work through the guiding questions as you read. They focus your attention on the concepts the chapter lesson and quizzes will assess.

---

## Reading Guide 1 — Chapter 1: Redefining Intelligence — What AI Agents Actually Are

**Sources covered:**
- Wooldridge, M., & Jennings, N. R. (1995). Intelligent agents: Theory and practice. *The Knowledge Engineering Review, 10*(2), 115–152.
- LangChain Conceptual Guide: What are Agents?
- Video: "What are Agents?" — IBM Technology

**Estimated study time:** ~40 minutes (readings) + ~15 minutes (video)

**Chapter connection:** These three sources together bridge the foundational theoretical definition of an agent (Wooldridge & Jennings) with its contemporary engineering implementation (LangChain) and a practitioner-accessible overview (IBM video). First, find the paper’s definition of weak agency and its four properties. Use the Key Terms table as you read. Then identify those properties in the LangChain example.

---

### Overview

Wooldridge and Jennings (1995) is the canonical theoretical treatment of intelligent agents. Written before the modern deep-learning era, it nonetheless defines properties that remain the standard analytical vocabulary for evaluating whether a system qualifies as a "true" agent: autonomy, reactivity, pro-activeness, and social ability. The LangChain Conceptual Guide operationalizes these properties for contemporary LLM-based agent systems, grounding them in the four-stage agent loop (perceive → plan → act → observe) that every automation framework in this course implements. The IBM Technology video serves as a visual synthesis of both sources, suitable for review after reading.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Intelligent agent** | A computer system capable of autonomous action in an environment to meet its design objectives (Wooldridge & Jennings, 1995) |
| **Autonomy** | The agent operates without continuous human direction, making decisions from its own internal state |
| **Reactivity** | The agent perceives its environment and responds to changes in a timely fashion. It is not executing a fixed script |
| **Pro-activeness** | The agent exhibits goal-directed behavior, taking initiative rather than merely reacting to stimuli |
| **Social ability** | The agent can interact with other agents and humans using defined communication protocols |
| **Agent loop** | The four-stage cycle: Perceive → Plan → Act → Observe, which underlies every automated agent system |
| **ReAct pattern** | Reasoning and Acting — a prompting pattern in which the agent alternates between Thought, Action, and Observation steps |
| **Tool** | An external capability (API, database query, file operation) that an agent can invoke during the Act stage |
| **Environment** | The external context an agent perceives and acts upon — includes files, databases, APIs, and other agents |
| **BDI model** | Beliefs–Desires–Intentions — a theoretical model for reasoning about agent internal states (Wooldridge & Jennings) |

---

### Guiding Questions

**Section A — Wooldridge & Jennings (1995)**

1. Wooldridge and Jennings distinguish between a "weak notion" and a "strong notion" of agency. What additional properties characterize the strong notion, and why does the course adopt the weak notion as its working definition?

2. The paper defines reactivity as responding to changes "in a timely fashion." Why is the phrase "in a timely fashion" analytically significant? What would distinguish a reactive agent from one that is simply reading from a static input?

3. Pro-activeness requires that the agent take initiative to meet its design objectives, not merely respond to stimuli. Identify one scenario in an organizational workflow where this distinction would matter practically.

4. Social ability is defined as the capacity to interact using "agent communication languages." Why does this property become especially important in multi-agent systems (a topic introduced in Module 4)?

5. The authors argue that the term "agent" is overloaded — applied to systems that do not meet all four weak-notion properties. Identify two examples of systems that are commonly called "agents" in commercial contexts but would fail Wooldridge and Jennings' weak-notion criteria.

**Section B — LangChain Conceptual Guide: What are Agents?**

6. The LangChain guide describes the agent loop as: Perceive → Plan → Act → Observe. For each of the four agent properties, explain whether the invoice example demonstrates it. Point to the stage or stages that support your answer. If a property is not shown, describe what additional behavior would demonstrate it.

7. In the LangChain framework, what distinguishes a "tool call" from an ordinary function call in a conventional program? What property of the agent determines when and whether a tool is invoked?

8. The Conceptual Guide describes the LLM as the "reasoning engine" of the agent. What specific capability of the LLM enables the Plan stage of the loop? What does this imply about the role of prompt design in agent behavior?

9. The ReAct pattern structures agent reasoning as alternating Thought → Action → Observation cycles. What would happen if the Observation stage were omitted — that is, if the agent acted but received no feedback on the result?

**Section C — IBM Technology Video: "What are Agents?"**

10. Compare the video’s explanation of agents with the four properties described by Wooldridge and Jennings. Identify one point of agreement and one important difference. Explain whether that difference changes what someone should expect an agent to do. Cite the paper and a specific moment in the video.

11. The video distinguishes agents from chatbots and from APIs. Summarize the video's explanation of each distinction in one sentence each. Then evaluate: are these distinctions sufficient for a professional making architectural decisions, or do they omit critical nuance?

---

### Critical Thinking Prompts

- The agent loop (perceive → plan → act → observe) is structurally similar to the Plan-Do-Check-Act (PDCA) cycle used in organizational quality management. What does this structural parallel suggest about the generalizability of agent-based thinking beyond AI systems?

- A large language model without tool access cannot take actions in the world — it can only produce text. What does this imply about the relationship between LLMs and agents? Is a standalone LLM an agent by Wooldridge and Jennings' definition?

---

## Reading Guide 2 — Chapter 4: Workflow Thinking as a Professional Competency

> **Note on sequence:** Reading Guide 2 accompanies Chapter 4. It connects the readings below to workflow decomposition in the Workflow Audit Project. Read Wing's (2006) essay on computational thinking and a short excerpt from Wooldridge (1999). Revisit the Wooldridge & Jennings (1995) reading used in Chapter 1 for Question 8.

**Sources covered:**
- Wing, J. M. (2006). Computational thinking. *Communications of the ACM, 49*(3), 33–35.
- Wooldridge, M. (1999). *Intelligent Agents.* For Questions 6–7, read the environment-property discussion in [Section 1.2, PDF pages 6–7](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/mas99.pdf#page=6). Stop before Section 1.2.1, “Examples of Agents.”
- Wooldridge, M., & Jennings, N. R. (1995). *Intelligent agents: Theory and practice.* For Question 8, re-read [Section 1.1.1, “A Weak Notion of Agency,” p. 116](https://www.cs.ox.ac.uk/people/michael.wooldridge/pubs/ker95.pdf#page=2) of Reading 2.

**Estimated study time:** ~20 minutes (Wing) + ~20 minutes (Wooldridge's environment-property excerpt and the Wooldridge & Jennings re-read)

**Chapter connection:** Wing's essay explains why computational thinking is useful beyond programming. This chapter applies that idea to workflow decomposition. Wooldridge & Jennings describe agents that perceive and act in an environment. The course connects those ideas to workflow triggers (what starts a process) and outputs (what it produces).

---

### Overview

The Workflow Decomposition Framework applies computational thinking to familiar work. Mapping a workflow involves breaking it into steps, finding patterns that can become reusable rules, and choosing which details to include. For example, an invoice workflow map describes how invoices arrive, how duplicates are checked, and what information goes to accounting. The framework is this course's application of ideas from Wing (2006) and Wooldridge & Jennings (1995).

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **Computational thinking** | Using ideas from computer science to solve problems, design systems, and understand human behavior (Wing, 2006). In this course, that includes breaking workflows into steps and deciding which details to include. |
| **Decomposition** | Breaking a complex process into smaller steps that can be described separately. |
| **Abstraction** | Leaving out irrelevant details to focus on the essential structure of a problem. |
| **Pattern recognition** | Identifying similarities across problems so you can develop reusable rules. For example, different forms may all need a check that every required field is filled in. |
| **Trigger** | The event or condition that starts a workflow, such as a form submission or a scheduled time. |
| **Conditional branch** | A point where the next action depends on a condition: for example, if a form is incomplete, return it; otherwise, send it for review. |
| **Blast radius** | The scope of downstream consequences if an automated step produces an incorrect output |
| **Rule-based specification** | A description of rules that specify what to do for each expected input or condition. These rules are deterministic: given the same inputs, they specify the same action. |
| **Reversibility** | The degree to which the output of a workflow step can be undone or corrected after execution |
| **Automation potential** | A workflow's suitability for automation, assessed using its rule-based specification score and consequence severity score. |

---

### Guiding Questions

**Section A — Wing (2006): Computational Thinking**

1. In a later definition, Cuny, Snyder, and Wing describe computational thinking as "the thought processes involved in formulating problems and their solutions so that the solutions are represented in a form that can be effectively carried out by an information-processing agent" (as cited in [Wing, 2010, p. 1](https://www.cs.cmu.edu/~CompThink/resources/TheLinkWing.pdf)). Why is the phrase "information-processing agent" significant for this course? What does it imply about the relationship between workflow documentation and agent design?

2. Wing argues that computational thinking is "a fundamental skill for everyone, not just for computer scientists." What specific habits of mind does she claim constitute computational thinking? Identify three of them and explain how each applies to the task of documenting a professional workflow.

3. Wing (2006) discusses using abstraction to manage complexity. What is the difference between appropriate abstraction and inappropriate simplification? Give one example of inappropriate simplification in a workflow specification and one example of appropriate abstraction.

4. The essay was written in 2006, before modern LLMs. Which of Wing's claims about computational thinking appear most durable in an era where LLMs can generate code and automate reasoning tasks? Which claims, if any, require revision in light of current AI capabilities? Consider the reliability of the LLM's output and the human judgment needed to use it.

5. Wing states that computational thinking involves "thinking recursively." A recursive process calls itself to handle a smaller version of the same task. For example, a process can list a folder's files, call itself for each subfolder, and combine the results. For a folder with no subfolders, it returns that folder's file list without another call. This is the **base case**. What would a recursive workflow structure look like, and what challenges would it pose for the Workflow Decomposition Framework used in Module 1? Consider how to represent the self-calls and the base case.

**Section B — Agent Environments and Workflow Triggers**

6. Wooldridge (1999), drawing on Russell and Norvig, describes five pairs of environment properties. For this question, use four: accessible vs. inaccessible, deterministic vs. non-deterministic, episodic vs. non-episodic, and static vs. dynamic. Map each pair onto a property of a professional workflow. Which properties matter most for its rule-based dimension in the Module 1 two-dimensional assessment, and why?

7. Identify one professional workflow whose environment is inaccessible, non-deterministic, non-episodic, and dynamic. Explain how these properties complicate automation. Would it score low on the rule-based dimension of the Module 1 two-dimensional assessment? Justify your answer by considering whether clear rules cover its expected inputs and conditions, or whether some steps require human judgment.

8. Wooldridge and Jennings (1995) describe agents perceiving and responding to their environment. In this course's Workflow Mapping Template, the "trigger" field identifies the event or condition that starts a workflow. Why is it important to specify the trigger precisely rather than loosely? What happens to automation reliability if the trigger condition is ambiguous?

---

### Critical Thinking Prompts

- The Workflow Audit Project requires a workflow map that someone unfamiliar with your job can follow to produce the same output without asking for clarification. How does this requirement relate to Wing's concept of abstraction? What level of abstraction is too high, and what level is too low? Consider which details are needed to carry out the workflow and check its output, and which do not affect the result.

- Wing (2006) describes computational thinking as a way to solve problems, not just to program computers. What does this imply about the order in which a professional should approach a new automation project? What should come before the first tool is touched?

---

## Reading Guide 3 — Chapter 3: AI Literacy as a New Professional Imperative

**Sources covered:**
- Ng, D. T. K., Leung, J. K. L., Chu, S. K. W., & Qiao, M. S. (2021). Conceptualizing AI literacy: An exploratory review. *Computers and Education: Artificial Intelligence, 2*, 100041.
- Long, D., & Magerko, B. (2020, April). What is AI literacy? Competencies and design considerations. *Proceedings of the 2020 CHI Conference on Human Factors in Computing Systems* (pp. 1–16).

**Estimated study time:** ~35 minutes (Ng et al.) + ~30 minutes (Long & Magerko)

**Chapter connection:** These two papers together construct the professional competency model that underlies this course's learning objectives. Ng et al. (2021) provides the four-pillar framework; Long and Magerko (2020) provides the 17-competency taxonomy. Both papers inform the course's argument that AI literacy is a multi-domain professional imperative, not a purely technical credential.

---

### Overview

Ng et al. (2021) conducted a systematic review of the AI literacy literature and synthesized a four-pillar model: (1) Know and understand AI, (2) Use and apply AI, (3) Evaluate and create AI, and (4) AI ethics. Ng et al. connect the first three aspects to Bloom’s taxonomy, a framework for describing levels of thinking. In this course, ethical questions should guide learning and practice from the start. Long and Magerko (2020) complement this with seventeen specific competencies organized into five families, grounded in empirical research and design practice. Together, these frameworks answer the question: what does it mean to be professionally literate in AI, as distinct from merely being able to use AI tools?

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **AI literacy** | A set of competencies that enables individuals to critically evaluate AI technologies, communicate and collaborate with AI, and use AI as a tool online, at home, and in the workplace (Long & Magerko, 2020) |
| **Four-pillar model** | Ng et al.’s four aspects: Know & Understand AI -> Use & Apply AI -> Evaluate & Create AI. AI Ethics applies throughout. |
| **Competency family** | A group of related competencies. Long & Magerko organize their framework around five themes: What is AI?; What can AI do?; How does AI work?; How should AI be used?; How do people perceive AI? |
| **Critical thinking about AI** | The capacity to evaluate AI systems' outputs, limitations, and societal impacts — not merely to operate them |
| **Algorithmic bias** | Systematic error in AI output that arises from biased training data, flawed design choices, or non-representative evaluation |
| **Explainability** | The degree to which an AI system's decisions can be understood and communicated to affected stakeholders |
| **Human-AI collaboration** | People and AI systems working together, with human judgment guiding how AI capabilities are used for the task. |
| **Data literacy** | The ability to read, work with, analyze, and communicate with data. These skills support AI literacy, especially when judging the data used to train or evaluate a model. |

---

### Guiding Questions

**Section A — Ng et al. (2021): Conceptualizing AI Literacy**

1. Ng et al. connect the first three aspects of AI literacy to levels of thinking in Bloom’s taxonomy. Why does the "Know and Understand AI" pillar logically precede the "Use and Apply AI" pillar? What happens when practitioners skip the foundational pillar and go directly to tool use?

2. Using Ng et al.’s discussion of AI ethics, explain how fairness or privacy should shape both using an AI tool and evaluating its outputs. Give one workplace example.

3. Ng et al. distinguish AI literacy from digital literacy and data literacy, arguing that AI literacy requires domain-specific competencies not captured by existing frameworks. What specific properties of AI systems necessitate a distinct literacy framework?

4. Compare AI literacy learning in K-12 education with graduate-level professional learning. Which aspects of Ng et al.’s framework would you emphasize for each group, and why? Consider learners’ prior knowledge, learning goals, and responsibilities when using AI.

5. Ng et al. note that AI literacy research is still emerging and that the field lacks consensus on assessment instruments. What are the implications of this gap for a course that attempts to assess AI literacy competencies?

**Section B — Long & Magerko (2020): What is AI Literacy?**

6. Long and Magerko identify 17 AI literacy competencies organized into five families. Which competency family most directly maps onto what this course calls "workflow thinking"? Justify your answer by citing specific competencies.

7. The paper distinguishes between competencies that involve understanding AI (conceptual) and competencies that involve using AI (operational). Why does Long and Magerko argue that both are necessary for genuine literacy, rather than operational competency alone?

8. Long and Magerko include "Recognizing AI" as a core competency — the ability to identify when and how AI is embedded in systems encountered in daily life. Why is this competency professionally significant in contexts where AI is embedded in commercial products and enterprise software?

9. Choose one of Long and Magerko’s design considerations. What does it suggest a person needs to know or be able to do to be AI literate? Explain how this differs from focusing only on how AI works or on rules for using it.

10. Both papers were published before the widespread public availability of large language model interfaces (2022–2023). Identify two competencies from Long and Magerko's framework that have become significantly more important since then, and explain why.

---

### Critical Thinking Prompts

- Using Long and Magerko’s definition of AI literacy, compare entering a formula in a spreadsheet with asking an AI tool to summarize a report. What must you check in each case? Explain how AI collaboration changes the judgments you make about accuracy and appropriate use.

- Based on the Module 1 learning objectives, which aspects of Ng et al.’s framework does this module emphasize? Use actions from the objectives to explain your answer. How could ethical concerns affect those actions?

---

## Reading Guide 4 — Chapter 2: The Automation Ecosystem — Three Paradigms, One Spectrum

> **Note on sequence:** Reading Guide 4 accompanies Chapter 2 because Reading 4 (Automation Landscape Overview) is the primary source for this chapter. The AI literacy papers (Long & Magerko; Ng et al.) appear in the Chapter 2 resource list as contextual background for evaluating paradigm choices; they are covered in depth in Reading Guide 3.

**Sources covered:**
- Reading 4: Automation Landscape Overview *(internal course reading)*
- Long, D., & Magerko, B. (2020) and Ng et al. (2021) *(as contextual framework for paradigm evaluation — see Reading Guide 3 for full treatment)*

**Estimated study time:** ~30 minutes (Automation Landscape Overview) + ~10 minutes (review of AI literacy frameworks as evaluative lens)

**Chapter connection:** This reading establishes the structural vocabulary for the automation paradigm taxonomy that you will apply throughout the course — particularly in the Workflow Audit Project's paradigm selection step.

---

### Overview

The Automation Landscape Overview maps three paradigms (no-code, low-code, and code-first) across six comparison dimensions: technical skill requirement, system flexibility, development speed, cost at scale, data governance risk, and maintenance burden. Understanding where each paradigm sits on these dimensions, and why, is the analytical foundation for justified paradigm selection. A key course argument is that paradigm selection is a professional judgment call driven by workflow properties, not a personal preference.

Use the AI literacy frameworks (Long & Magerko; Ng et al.) to assess each option against your workflow, your team’s skills, and your organization’s requirements.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **No-code** | Connect ready-made steps through a visual interface. For example, build an n8n workflow using ready-made steps without writing code. |
| **Low-code** | Build most of a workflow with visual tools and ready-made steps, adding code when customization is needed. For example, add a custom Python step to a visual workflow. |
| **Code-first** | Build the workflow mainly by writing code. Libraries and frameworks can supply reusable components. For example, write a Python workflow using LangChain. |
| **Data governance** | The policies, controls, and accountability structures governing how data is stored, accessed, transmitted, and used within an automation system |
| **Vendor lock-in** | Dependency on a proprietary platform's architecture, data formats, or APIs that constrains migration to alternative tools |
| **Scalability** | A system's capacity to handle increasing task volume without proportional increases in cost or engineering effort |
| **Orchestration** | Coordinating multiple agents, tools, or workflow steps to execute a complex process — the domain of low-code and code-first frameworks |
| **Self-hosted** | Running an automation tool on infrastructure your organization controls, without relying on the tool provider to host it. The workflow can still use external services when needed. |
| **Paradigm selection criteria** | The workflow and organizational properties that justify choosing one automation paradigm over another |

These labels describe how a workflow is built. No-code avoids writing code, but users still need to understand the workflow and configure its steps. Low-code requires programming skills for custom steps; code-first requires them to build and maintain the workflow. Flexibility depends on the tool and implementation. Data governance depends on where the system runs, which services receive data, and how access and data use are controlled.

---

### Guiding Questions

**Section A — Automation Landscape Overview**

1. The reading presents the three paradigms as positions on a single spectrum defined by two axes: required technical skill and system flexibility. Why are these two axes correlated rather than independent? Identify one scenario in which a team might need high flexibility but also has low technical skill — how should a practitioner handle this constraint?

2. Data governance is described as the most commonly underweighted factor in paradigm selection. Under what conditions could no-code automation introduce higher data governance risk than code-first automation for the same workflow? Consider where the workflow runs, which third parties receive data, and who controls access.

3. The reading argues that no-code is not inferior to code-first — each is appropriate in different contexts. Construct one concrete example where a no-code solution is strictly preferable to a code-first solution, and justify your reasoning using at least two paradigm comparison dimensions.

4. Frameworks such as LangChain and CrewAI can be self-hosted or connected to local models. These options can support data governance. What specific organizational conditions must be met for self-hosting to be a realistic option?

5. The reading distinguishes between the visual abstraction layer of n8n and the programmatic abstraction layer of LangChain. What does each abstraction layer make easy, and what does each abstraction layer make difficult or impossible?

6. Cost at scale is listed as a paradigm comparison dimension. How does task-based cloud pricing affect the cost of no-code automation as workflow execution volume grows? What information would you need to determine whether a low-code or code-first approach becomes less expensive, and at what volume? Include usage charges, hosting costs, and staff time for development and maintenance.

**Section B — AI Literacy as a Lens for Paradigm Evaluation**

7. Using Long and Magerko's (2020) competency framework as a lens: which AI literacy competencies are most critical for a practitioner who must select between automation paradigms for an organizational workflow? Name at least two specific competencies and explain their relevance.

8. Ng et al.'s (2021) four-pillar model places "Evaluate and Create AI" above "Use and Apply AI." How does this hierarchy apply to paradigm selection — in what sense is selecting a paradigm an evaluative act rather than merely an operational one?

---

### Critical Thinking Prompts

- The no-code/low-code/code-first taxonomy implies that technical skill level is the primary differentiator. Is this the most important differentiator from a professional practice standpoint, or would a different primary axis (e.g., organizational risk tolerance, team size, workflow change frequency) produce a more useful taxonomy?

- An organization's automation tooling choices tend to persist longer than expected because of migration costs, team familiarity, and technical debt. What does this imply about the professional responsibility of the practitioner who makes the initial paradigm selection recommendation?

---

## Reading Guide 5 — Chapter 5: Responsible AI — From Principle to Practice, Starting Now

**Sources covered:**
- National Institute of Standards and Technology. (2023). *Artificial Intelligence Risk Management Framework (AI RMF 1.0)*. NIST AI 100-1.
- Floridi, L., Cowls, J., Beltrametti, M., Chatila, R., et al. (2018). AI4People — An ethical framework for a good AI society: Opportunities, risks, principles, and recommendations. *Minds and Machines, 28*(4), 689–707.

**Estimated study time:** ~40 minutes (NIST AI RMF — selected sections) + ~30 minutes (Floridi et al.)

**Chapter connection:** These two sources provide the formal governance vocabulary and ethical principles that frame every subsequent design decision in the course. The NIST AI RMF is a practice-oriented risk management tool. Floridi et al. provide an ethical foundation for understanding and evaluating those practices.

**NIST AI RMF 1.0:**
- Read Section 3, *AI Risks and Trustworthiness*, in full.
- Read the introduction to Section 5, *AI RMF Core*.
- For Govern (5.1), Measure (5.3), and Manage (5.4), read the introductory text before each category table.
- Read Map (5.2) in detail, including its category and subcategory table.

**Floridi et al.:** Read the paper in full.

---

### Overview

The NIST AI Risk Management Framework (AI RMF 1.0, 2023) is a voluntary framework for managing AI risks. It describes four core functions: Govern, Map, Measure, and Manage, along with seven characteristics of trustworthy AI.

Organizations use Map to identify an AI system's context, risks, and affected stakeholders before deployment. They revisit this assessment throughout the system's lifecycle. The Workflow Audit Project applies part of Map: you document workflows and assess the consequences of automation errors.

Floridi et al.'s AI4People framework draws on international AI ethics guidance to identify five principles: beneficence, non-maleficence, autonomy, justice, and explicability. In this course, we use these principles as design constraints, not just statements of intent. They guide specific architectural and governance decisions.

---

### Key Terms and Concepts

| Term | Working Definition |
|---|---|
| **AI RMF** | NIST Artificial Intelligence Risk Management Framework — a voluntary framework for managing AI-related risks across the system lifecycle |
| **Govern** | The NIST AI RMF function that establishes organizational policies, accountability structures, and culture for AI risk management |
| **Map** | The NIST AI RMF function that identifies the AI system's context, risks, stakeholders, and potential impacts before deployment. Organizations revisit this assessment throughout the system's lifecycle. |
| **Measure** | The NIST AI RMF function that analyzes and assesses identified risks using quantitative and qualitative methods |
| **Manage** | The NIST AI RMF function that implements risk treatment plans, monitors outcomes, and responds to emerging risks |
| **Trustworthy AI** | NIST's seven characteristics: (1) valid and reliable; (2) safe; (3) secure and resilient; (4) accountable and transparent; (5) explainable and interpretable; (6) privacy-enhanced; and (7) fair with harmful bias managed |
| **Beneficence** | AI should benefit people and society (Floridi et al.) |
| **Non-maleficence** | AI should not harm people — "do not harm" as a design constraint (Floridi et al.) |
| **Autonomy** | AI should preserve and enhance human agency, not diminish it (Floridi et al.) |
| **Justice** | AI's benefits and risks should be equitably distributed across populations (Floridi et al.) |
| **Explicability** | In Floridi et al.'s framework, affected parties should be able to understand AI decisions (intelligibility) and identify who is accountable for them (accountability). |
| **Human-in-the-loop** | A design pattern in which a human reviews or approves an agent's proposed action before it is executed |
| **Accountability** | Being answerable for an AI system's actions and outcomes. Responsibilities depend on each person's or organization's role. Legal liability depends on the applicable law and the facts of the case. |

---

### Guiding Questions

**Section A — NIST AI RMF 1.0 (2023)**

1. The NIST AI RMF distinguishes between four core functions: Govern, Map, Measure, Manage. These are presented as complementary and iterative, not sequential stages. What does this non-sequential structure imply about how organizations should integrate AI risk management into existing workflows?

2. The Map function involves identifying an AI system's context, risks, and affected stakeholders. How does the Module 1 Workflow Audit Project apply parts of the Map function? Identify specific workflow audit fields and explain how they relate to Map activities.

3. The NIST AI RMF lists seven characteristics of trustworthy AI. Select three of these characteristics and explain how each translates into a specific design decision for an automated workflow (e.g., what would "reliable" require of a workflow that sends invoices to vendors?).

4. The framework is described as voluntary for most organizations. What are the practical incentives for organizations to adopt a voluntary standard, and what are the risks of non-adoption specifically in the context of deploying AI agents in business processes?

5. The NIST AI RMF was released in January 2023. Which aspects, if any, do you expect will need the most significant revision over the next five years? Base your answer on developments in AI and the risks they create. Explain whether the framework already addresses those risks and, if not, whether it needs revision or clearer guidance on applying it.

**Section B — Floridi et al. (2018): AI4People**

6. Floridi et al. synthesize five ethical principles for AI. For each principle, identify the specific policy documents and ethical traditions the authors draw on. The authors build on existing ethical frameworks rather than treating AI ethics as entirely new. Why does this choice matter to how they develop their framework?

7. Non-maleficence means "do not harm." Here, distributed causality means that harm can result from decisions and actions spread across people, organizations, and the AI system. If an AI agent's error harms a user, how should moral responsibility be assessed across the developer, the deploying organization, and the AI system itself? Distinguish causing harm from being morally responsible for it. Consider what the people and organizations involved controlled, could reasonably have known, and could have done to prevent harm.

8. The principle of autonomy in AI4People refers to preserving human autonomy — not the autonomy of the AI system. How does this distinguish AI4People's use of "autonomy" from Wooldridge and Jennings' use of the same term? Why might this terminological overlap cause confusion in professional practice?

9. Floridi et al. describe explicability as combining intelligibility and accountability. Affected parties should be able to understand AI decisions and identify who is accountable for them. How does explicability enable the other four ethical principles? What becomes harder to assess when a system's decisions cannot be explained or it is unclear who is accountable for them?

10. The paper was published in 2018. The AI4People project involved consultation across civil society, industry, and government. Evaluate the principle of justice as defined by Floridi et al. in light of AI developments since 2018. Examples include large language models, automated hiring tools, and predictive policing. Consider the principle's aims: correcting past injustices such as unfair discrimination, sharing AI's benefits, and preventing new harms, including damage to social support systems. Does the principle still provide useful guidance? Explain whether anything needs to be added to the principle itself or clarified in how it is applied.

---

### Critical Thinking Prompts

- The course's foundational ethical principle is: "The AI did it is never a complete ethical or legal answer." Map this principle onto Floridi et al.'s five principles. Which principle most directly grounds this claim? Which of the NIST AI RMF's four functions most directly implements it?

- Chapter 4's two-dimensional automation assessment uses Dimension 2 (consequence severity) as a risk management tool. It asks how serious the consequences of an automation error could be. How does this put non-maleficence into practice? Is assessing consequence severity enough for an ethical assessment, or are the other four AI4People principles also needed?

****
****

# B. Module 1.2 Chapter Quizzes
## From Prompts to Pipelines: Thinking Like an Automation Designer

These quizzes are self-evaluating. For each question, select your answer, then read the feedback section immediately below. Feedback is provided for every option, including why incorrect options are wrong, so you can diagnose your reasoning, not just check your answer.

Each quiz has **5 questions**. Two attempts are permitted; your best score is retained.

---

## Chapter 1 Quiz — Redefining Intelligence: What AI Agents Actually Are

*Based on Reading Guide 1: Wooldridge & Jennings (1995), LangChain Conceptual Guide, IBM Technology Video*

---

**Question 1.** Wooldridge and Jennings (1995) define four properties that constitute a "weakly" intelligent agent. A scheduled script completes the same steps even when an input file changes or a tool reports an error. Which agent property would let it notice and respond to those changes?

A. Social ability — the script cannot interact with other agents using communication protocols.

B. Reactivity — the script does not respond to changes in its environment; it executes the same fixed sequence regardless of environmental state.

C. Pro-activeness — the script is triggered externally and therefore cannot take initiative toward its own design objectives.

D. Autonomy — the script requires continuous human scheduling to operate and cannot act independently.

> **Correct Answer: B**
>
> ✅ **B is correct.** A rule-based script follows a predetermined sequence and does not sense or respond to changes in environmental conditions — it executes the same steps whether or not the environment has changed relevantly. Wooldridge and Jennings define reactivity as the capacity to perceive the environment and respond to changes "in a timely fashion." A script that ignores environmental state violates this property, regardless of how sophisticated its fixed logic is.
>
> ❌ **A is incorrect.** Social ability means communicating with people or other agents. The question asks which property lets a system notice changed input or a tool error and respond. That property is reactivity (B). We are not told whether this script can communicate with anyone.
>
> ❌ **C is partially correct but imprecise.** Pro-activeness involves goal-directed initiative, and a script does not exhibit it in the full sense. However, the more precise violation in the description is reactivity: the script does not respond to environmental changes, period. A script could theoretically be triggered by an environmental event (making it superficially reactive) while still following a fixed sequence once triggered. The question specifies a "fixed sequence regardless of state," which targets reactivity directly.
>
> ❌ **D is incorrect as the best answer.** Autonomy refers to operating without continuous human direction during execution — not merely without a human scheduling trigger. Many scripts run without human intervention once initiated. The scheduling mechanism does not itself violate autonomy; the fixed, environment-ignoring execution sequence is the more salient failure point.

---

**Question 2.** In the LangChain Conceptual Guide's four-stage agent loop, what is the primary function of the **Observe** stage?

A. To evaluate whether the agent's overall goal has been achieved and terminate the loop if so.

B. To update the agent's context window with the result of the previous action, enabling the agent to plan the next step with current information.

C. To log the agent's actions to an external audit trail for compliance and monitoring purposes.

D. To retrieve relevant background information from the agent's memory store before the next Plan stage.

> **Correct Answer: B**
>
> ✅ **B is correct.** The Observe stage feeds the result of the completed tool call or action back into the agent's context window. This updated context is what the LLM uses as input to the next Plan stage. Without Observation, the agent would plan each successive step using only its original context — it would be blind to what its prior actions actually produced, making multi-step task completion unreliable. The loop's effectiveness depends entirely on this feedback mechanism.
>
> ❌ **A is partially true but incomplete as the primary function.** Termination evaluation does occur during or after Observation — the agent determines whether the goal is met. But the primary mechanical function of the Observe stage is the context update (B), from which goal-completion evaluation derives. Describing Observation as primarily a termination check misses the broader role it plays in every iteration, not just the final one.
>
> ❌ **C is incorrect.** Audit logging is an infrastructure concern in production deployment, not a function of the Observe stage in the conceptual agent loop. The LangChain guide does not define Observe as a logging step. Logging may be implemented alongside Observation but is architecturally distinct.
>
> ❌ **D is incorrect.** Memory retrieval is architecturally associated with the Perceive stage (gathering initial context) or may occur during the Plan stage when the agent queries its memory store. The Observe stage specifically handles the return value of the action just executed — it is forward-feeding into the next cycle, not backward-looking into long-term memory.

---

**Question 3.** A product team describes their new software as an "AI agent" because it uses a large language model to answer customer service questions in a chat window. Applying Wooldridge and Jennings' framework, which statement best characterizes this system?

A. It qualifies as a full agent because it uses an LLM, which satisfies the autonomy and reactivity properties by design.

B. It likely fails the pro-activeness property: without a mechanism to initiate actions toward goals, it functions as a reactive chatbot that responds to prompts rather than pursuing objectives.

C. It qualifies as an agent if and only if it can escalate a case to a human supervisor, because that demonstrates social ability.

D. The question cannot be answered without knowing whether the LLM was fine-tuned on domain-specific data.

> **Correct Answer: B**
>
> ✅ **B is correct.** A chat interface that generates responses to user prompts satisfies reactivity (it responds to input) but does not exhibit pro-activeness — it takes no goal-directed initiative without a user prompt. It also likely lacks meaningful autonomy if it cannot take actions in the world beyond generating text. This system is accurately described as a chatbot, not an agent in the Wooldridge and Jennings sense. The commercial use of "AI agent" in product marketing is precisely the terminological overloading the authors warn against.
>
> ❌ **A is incorrect.** Using an LLM does not automatically satisfy any of the four agent properties. The LLM is a component; whether the system built around it satisfies autonomy, reactivity, pro-activeness, and social ability depends on the system's architecture, not the model it incorporates. Many LLM-based chatbots are not agents.
>
> ❌ **C is incorrect.** Social ability includes interacting with other agents and, in some cases, humans through defined communication protocols. Escalating a case to a human may demonstrate that property, depending on how the interaction works. But social ability alone does not establish autonomy, reactivity, and pro-activeness. C treats one property as enough to classify the system as an agent.
>
> ❌ **D is incorrect.** Fine-tuning concerns the quality of the LLM's outputs, not the architectural properties that determine agent status. Whether the model is fine-tuned has no bearing on whether the surrounding system exhibits autonomy, reactivity, pro-activeness, or social ability.

---

**Question 4.** The ReAct (Reasoning and Acting) pattern structures agent reasoning as alternating Thought → Action → Observation cycles. What cognitive function does the **Thought** step perform that is not performed by a conventional function call in a deterministic program?

A. It converts natural language input into structured API parameters.

B. It selects which tool to invoke and generates the rationale for that selection based on the current context, enabling flexible, context-sensitive control flow.

C. It verifies that the previous action completed without error before proceeding to the next step.

D. It retrieves relevant examples from the agent's few-shot example library to improve output quality.

> **Correct Answer: B**
>
> ✅ **B is correct.** In a deterministic program, the control flow (which function to call next) is specified statically by the programmer. In ReAct, the Thought step uses the LLM to reason about the current situation, including the goal, prior observations, and available tools, and dynamically select the most appropriate next action. This is qualitatively different from a function call: the control flow is generated at runtime by the model's reasoning, not pre-specified by code. This is what enables agents to handle novel situations that the programmer did not anticipate.
>
> ❌ **A is incorrect.** Converting natural language to structured parameters is part of how the agent invokes a tool (a parsing or templating function), not what the Thought step does. Parameter extraction may occur as part of the Action step, but the Thought step's function is reasoning about what action to take, not formatting that action's inputs.
>
> ❌ **C is incorrect.** The Observation step provides the tool’s result, including any reported error. The next Thought step can use that result to assess what happened and decide what to do next. Ordinary programs can also check whether an action succeeded, so that check alone does not distinguish ReAct. B is correct because it describes the model using the current context to choose the next tool and explain why.
>
> ❌ **D is incorrect.** Few-shot example retrieval is an optional technique for improving LLM performance but is not what defines or characterizes the Thought step in the ReAct pattern. The Thought step can operate with or without retrieved examples; its defining feature is dynamic reasoning about the current context to select the next action.

---

**Question 5.** A colleague argues: "We should use an AI agent for this workflow because agents are always more powerful than scripts." Which response best applies Wooldridge and Jennings' framework to evaluate this claim?

A. The colleague is correct: agents are definitionally more capable than scripts because they can use tools, while scripts cannot.

B. The claim is false: scripts are always preferable because they are deterministic and auditable, whereas agents introduce unpredictable behavior.

C. The claim is imprecise: "more powerful" depends on the workflow's environmental properties. For deterministic, fully rule-specifiable workflows, a script may be preferable; for dynamic, partially observable environments, an agent architecture is more appropriate.

D. The colleague is right if the agent uses a sufficiently large language model: the model’s greater capacity makes the agent a better choice than a script.

> **Correct Answer: C**
>
> ✅ **C is correct.** Wooldridge and Jennings' framework implies that agent properties, especially reactivity and pro-activeness, are most valuable in environments that are dynamic, partially observable, and non-deterministic. For workflows that are fully deterministic and can be completely specified in advance, a script is often more appropriate: it is predictable, auditable, and carries no additional overhead. This maps directly onto the Module 1 Workflow Decomposition Framework's distinction between rule-based and non-rule-based workflows. The choice between agent and script is a professional judgment, not a categorical hierarchy.
>
> ❌ **A is incorrect.** The ability to call tools is an architectural feature, not a guarantee of superiority. Scripts can also call APIs and external services. The relevant distinction is whether the system responds to environmental changes and takes goal-directed initiative — not merely whether it can invoke external functions.
>
> ❌ **B is incorrect.** This is an overcorrection. Agents are the appropriate architecture for a wide class of professionally important workflows — particularly those involving unstructured input, dynamic conditions, or multi-step reasoning that cannot be fully pre-specified. Dismissing agents in favor of scripts in all cases ignores the substantial class of problems for which scripted automation is inadequate.
>
> ❌ **D is incorrect.** Model size alone does not tell us whether a workflow needs an agent. The choice depends on what the system can observe, how predictable the workflow is, and what its goals require. A script can collect figures from several spreadsheets, calculate totals, and email a monthly report using fixed rules. Neither a larger model nor a longer workflow makes an agent the better choice by itself.

---

## Chapter 2 Quiz — The Automation Ecosystem: Three Paradigms, One Spectrum

*Based on Reading Guide 4: Automation Landscape Overview*

---

**Question 1.** An organization needs to automate a workflow in which invoice PDFs received by email are parsed, key fields are extracted, a payment authorization status is checked against an internal database, and an approval or rejection notification is sent to the submitting vendor. Which statement best justifies selecting a **low-code** framework over a no-code platform for this workflow?

A. Low-code is always more appropriate for financial workflows because financial data is too sensitive for no-code platforms.

B. The workflow requires orchestrating multiple heterogeneous systems (email, PDF parsing, internal database, notification) and conditional routing logic that exceeds what most no-code visual builders support without custom scripting.

C. Low-code frameworks cost less per execution than no-code platforms, making them economically superior for any workflow that runs more than once per day.

D. No-code platforms cannot connect to internal databases, so any workflow requiring a database lookup requires a low-code or code-first approach.

> **Correct Answer: B**
>
> ✅ **B is correct.** Low-code frameworks are appropriate when a workflow requires orchestrating multiple heterogeneous systems and applying conditional logic that cannot be expressed within the constraint model of a visual no-code builder. The invoice workflow described involves: parsing unstructured PDF content (non-trivial data extraction), querying an internal database (requiring custom API integration or direct DB connection), and routing output conditionally. These requirements push beyond what most no-code tools handle reliably without workarounds. B correctly uses workflow properties, not categorical preferences, to justify the paradigm selection.
>
> ❌ **A is incorrect.** Financial sensitivity is a data governance concern, not a paradigm selection criterion in isolation. Data governance issues affect all three paradigms differently (no-code introduces vendor server transmission risk; self-hosted low-code eliminates it), but this concern does not categorically exclude no-code — self-hosted n8n, for example, may satisfy data governance requirements for financial workflows. The paradigm choice should be grounded in the specific data handling architecture, not a blanket rule.
>
> ❌ **C is incorrect.** Cost at scale is a legitimate paradigm comparison dimension, but the breakeven point depends on execution volume, platform pricing, and maintenance costs. "More than once per day" is not a meaningful threshold. Cost is one factor in a multi-criteria paradigm selection decision, not a decision rule by itself.
>
> ❌ **D is incorrect.** Many no-code platforms do support database integrations through native connectors (e.g., n8n has PostgreSQL, MySQL, and MongoDB nodes). The limitation is not categorical exclusion from database connectivity but rather the complexity of the conditional logic and heterogeneity of the system landscape, which is captured by option B.

---

**Question 2.** A data science team at a mid-sized enterprise builds a no-code workflow using a third-party cloud automation platform to route weekly performance report data from their analytics tool to a shared Slack channel. The organization has approved Slack for sharing these reports, but it has not reviewed the automation vendor. The security team later raises a compliance concern. What is the most likely source of that concern?

A. No-code platforms use visual builders that are not compatible with enterprise security standards.

B. The performance report data is routed through the automation vendor's cloud servers, potentially outside the organization's data processing agreements and regulatory jurisdiction.

C. Slack is an external communication platform that violates internal data residency requirements.

D. No-code workflows cannot be audited, which violates most enterprise compliance frameworks.

> **Correct Answer: B**
>
> ✅ **B is correct.** The primary data governance risk of cloud-hosted no-code platforms is that organizational data, including potentially sensitive performance metrics, is transmitted to and processed on the vendor's servers. Unless a Data Processing Agreement (DPA) is in place and the vendor's server locations comply with applicable data residency regulations (e.g., GDPR, HIPAA, SOC 2), this transmission may constitute a compliance violation. This is the most commonly underweighted factor in paradigm selection, as the Automation Landscape Overview explicitly notes.
>
> ❌ **A is incorrect.** Visual builders are interface design choices, not a security vulnerability in themselves. Enterprise-grade no-code platforms are widely used in regulated industries and are compatible with security standards — the concern is data handling, not the interface paradigm.
>
> ❌ **C is incorrect** in this scenario because the organization has approved Slack for sharing these reports. The data governance concern is the automation vendor’s processing of the data on its cloud servers. The organization has not yet reviewed those arrangements.
>
> ❌ **D is incorrect.** No-code workflows can be audited — most enterprise no-code platforms provide execution logs. The auditability gap is a relative concern compared to code-first approaches (where every decision is in version-controlled code), but it is not a categorical audit impossibility. The more pressing compliance issue is data transmission, not auditability.

---

**Question 3.** The Automation Landscape Overview states that "the paradigms are not hierarchically ranked." What is the most rigorous professional interpretation of this claim?

A. The three paradigms are equivalent in capability, so practitioners should choose based solely on personal preference.

B. Paradigm selection should be determined by matching the workflow's technical requirements, organizational context, and data governance constraints to the paradigm's comparison profile — not by treating code-first as the "gold standard."

C. No-code tools have become as capable as code-first approaches due to recent platform improvements, eliminating the historical capability gap.

D. Organizations should maintain proficiency in all three paradigms simultaneously to remain flexible, regardless of the specific requirements of any given workflow.

> **Correct Answer: B**
>
> ✅ **B is correct.** The claim that paradigms are not hierarchically ranked means that professional judgment, informed by workflow properties, team capabilities, and organizational context, determines the appropriate paradigm. A seasoned AI engineer who selects a no-code tool for a repetitive, low-complexity administrative workflow is not compromising quality; they are demonstrating appropriate tool selection. The reverse is equally true: deploying a code-first custom agent for a simple notification workflow that n8n would handle reliably is engineering overreach. The paradigm taxonomy is a decision framework, not a capability hierarchy.
>
> ❌ **A is incorrect.** The claim does not mean the paradigms are equivalent in capability — they clearly differ across the six comparison dimensions. "Not hierarchically ranked" refers to the absence of a universal superiority ordering, not to the absence of meaningful capability differences. Personal preference is an inappropriate primary selection criterion.
>
> ❌ **C is incorrect.** Recent platform improvements in no-code tools have expanded their capabilities, but the structural trade-offs described in the overview remain: no-code tools still sacrifice flexibility for accessibility, still carry higher data governance risk in cloud-hosted deployments, and still become cost-inefficient at high execution volumes relative to code-first alternatives. The capability gap has narrowed in some dimensions but has not been eliminated.
>
> ❌ **D is incorrect.** Organizational capability investment is a relevant workforce development consideration, but it does not follow from the "not hierarchically ranked" claim. The point of the claim is about selection criteria for specific workflows, not about team capability breadth. Additionally, maintaining proficiency in all paradigms simultaneously is a resource-intensive aspiration that most organizations calibrate based on their actual workflow portfolio.

---

**Question 4.** An independent researcher with strong Python skills wants to automate a literature review. The workflow must fetch papers from multiple academic APIs, extract key concepts using an LLM, and write structured summaries to a local database. The researcher wants to build and maintain the workflow in Python while reusing existing LLM integrations. Which approach best meets these requirements, and why?

A. No-code with n8n: configure the workflow using visual nodes for API calls, LLM extraction and database writes.

B. Code-first with LangChain: write the workflow in Python, reusing its LLM integrations alongside custom API and database code.

C. Code-first without an LLM framework: write the workflow in Python and implement the LLM integration layer yourself.

D. Low-code: build the workflow visually, adding Python steps where the API calls or database writes need customization.

> **Correct Answer: B**
>
> ✅ **B is correct.** This approach meets both stated priorities: maintaining the workflow in Python and reusing existing LLM integrations. LangChain supplies reusable components for working with models, while the researcher writes the API and database logic in Python. It is code-first because the workflow is built mainly through code. Reusing framework components does not make it low-code.
>
> ❌ **A is not the best fit for the stated requirements.** A visual no-code workflow could support parts or all of this task, depending on its nodes and connections. B better fits the researcher's stated intention to build and maintain the workflow in Python. Data governance and hosting still need checking, but a local output database does not, by itself, require every processing step to run locally.
>
> ❌ **C is not the best fit for the stated requirements.** It keeps the workflow in Python, but proposes implementing the LLM integration layer instead of reusing existing integrations. B matches both priorities. Code-first development can use frameworks; it does not require rebuilding every component.
>
> ❌ **D is not the best fit for the stated requirements.** Low-code combines visual workflow construction with code for customization. That can be useful, but adding Python steps to a visual workflow is different from maintaining the workflow itself in Python. B fits the development approach specified here.

---

**Question 5.** According to the Automation Landscape Overview, what is the primary technical reason that code-first automation provides "absolute data governance" in a way that no-code platforms cannot guarantee?

A. Code-first automation uses encryption algorithms that no-code platforms do not support.

B. Code-first automation can be deployed on private infrastructure with local models, ensuring that data never leaves the organization's controlled environment.

C. Code-first automation is subject to stricter regulatory oversight, which forces developers to implement data governance controls.

D. Code-first automation produces human-readable code that can be independently audited, whereas no-code platform logic is proprietary and cannot be inspected.

> **Correct Answer: B**
>
> ✅ **B is correct.** The data governance advantage of code-first automation is architectural: the entire system, including the AI model, the orchestration logic, and the data processing, can be deployed on the organization's private infrastructure. When a local open-weight model (e.g., via Ollama) handles LLM inference and all computation runs on privately controlled servers, data never transits to third-party vendor systems. This is categorically different from a cloud-hosted no-code platform, where the vendor processes the data by design. No encryption scheme can eliminate the governance risk of third-party data processing, because the third party possesses the decrypted data during processing.
>
> ❌ **A is incorrect.** Encryption is a data protection technique available to all paradigms, not a code-first exclusive. Cloud-hosted no-code platforms also use TLS encryption in transit and encryption at rest. The governance issue is not about encryption but about who controls the computational environment where data is processed.
>
> ❌ **C is incorrect.** Code-first automation is not subject to categorically different regulatory oversight than no-code automation. Regulatory requirements apply to the data and the business process, not the tooling paradigm. If anything, the regulatory burden of demonstrating compliance may be higher for code-first because the organization owns the full system and cannot rely on vendor compliance certifications.
>
> ❌ **D is partially true but not the primary reason for "absolute data governance."** Auditability through human-readable code is a genuine advantage of code-first automation for compliance purposes, but it addresses transparency, not data residency. An auditable system can still transmit data to third-party servers. The governance advantage identified in the Automation Landscape Overview is specifically about data residency and computational control, not code readability.

---

## Chapter 3 Quiz — AI Literacy as a New Professional Imperative

*Based on Reading Guide 3: Ng et al. (2021) and Long & Magerko (2020)*

---

**Question 1.** Which statement best explains why Ng et al. (2021) treat knowing and understanding AI as a foundation for using, evaluating, and creating with it?

A. The framework requires learners to pass a knowledge test before they are allowed to use AI tools.

B. Understanding AI’s capabilities and limits supports choosing appropriate uses, evaluating results, and creating AI-based solutions.

C. Studying AI concepts first builds confidence because conceptual material is easier to learn than practical skills.

D. The framework follows a regulatory requirement for practitioners to demonstrate AI knowledge before deploying AI systems at work.

> **Correct Answer: B**
>
> ✅ **B is correct.** Using, evaluating, and creating with AI draw on understanding what it can and cannot do. For example, an AI summary may omit important details. Understanding that limitation helps you decide when to use summaries, check them against the source, and build review into an AI workflow. This relationship does not make ethics a final stage.
>
> ❌ **A is incorrect.** Ng et al. describe how AI literacy skills support one another, not a rule that learners must pass a test before using tools. Foundational knowledge supports responsible tool use; it is not a permission requirement in this framework.
>
> ❌ **C is incorrect.** The framework connects skills by how they build on one another, not by how easy the material is to learn. Conceptual topics are not necessarily easier than hands-on activities.
>
> ❌ **D is incorrect.** Ng et al. developed the framework from a review of AI literacy research, not from a regulatory training requirement. B explains how understanding AI supports using, evaluating, and creating with it.

---

**Question 2.** Long and Magerko (2020) identify “Recognizing AI” as a core AI literacy competency. In a graduate professional context, which option best explains its value across workplace systems?

A. It helps researchers examine how authors used AI in a publication and consider the implications for academic integrity.

B. It enables practitioners to make informed decisions about data handling, accountability, and oversight in systems where AI components may not be visible or explicitly disclosed.

C. It helps customer-service teams tell customers when they are interacting with an AI system rather than a human worker.

D. It enables practitioners to avoid using AI tools that have not been certified by institutional review processes.

> **Correct Answer: B**
>
> ✅ **B is correct.** AI can be built into familiar workplace software without being obvious. Recognizing its role helps staff check what data it uses and who reviews its outputs. For example, if an AI-generated schedule overlooks an employee’s availability, staff need to know who can correct it. Recognition alone does not show that a system is reliable or approved.
>
> ❌ **A is incorrect.** This is a relevant research application, but B explains the broader role of recognition in workplace oversight. Recognition does not by itself prove that a particular text was AI-generated.
>
> ❌ **C is incorrect.** This is one customer-service application. B explains why recognition matters across systems, including those that do not use a conversational interface.
>
> ❌ **D is incorrect.** Recognizing AI does not establish whether a tool has passed an institutional review. That requires checking the organization’s approval information.

---

**Question 3.** Ng et al. (2021) and Long & Magerko (2020) describe AI literacy as more than technical skill. Which example best shows that broader literacy?

A. The ability to write a Python function that sends a request to a large language model and processes its response.

B. The ability to fine-tune a pre-trained language model using examples from a particular field.

C. The ability to identify which groups a proposed AI hiring-screening system is most likely to harm and explain why this is a matter of justice.

D. The ability to configure an n8n workflow that uses AI to identify an email’s purpose and route it.

> **Correct Answer: C**
>
> ✅ **C is correct.** This is sociotechnical literacy: understanding both how a system works and how it affects people. In hiring, that includes asking which groups could be disadvantaged, whose interests shape the system, and whether it reinforces existing inequalities. These questions connect with Long and Magerko’s discussion of ethics and Ng et al.’s AI Ethics aspect. Technical skills can help investigate the effects, but judging whether they are fair also requires ethical reasoning.
>
> ❌ **A is incorrect.** This option describes writing code to request and process a model’s response. It does not describe judging the consequences of using that response.
>
> ❌ **B is incorrect.** This option describes adapting a model for a particular field. It does not describe checking whether the adaptation introduces or increases bias, or judging who could be harmed.
>
> ❌ **D is incorrect.** This option describes configuring email routing, not judging its effects on people. For example, could routing errors cause some people’s requests to be overlooked?

---

**Question 4.** Apply Ng et al.’s (2021) AI literacy framework to a system that learns from data. Which feature most directly calls for AI-specific understanding alongside digital literacy and data literacy?

A. AI systems are more expensive to operate than traditional software, requiring practitioners to understand cost-benefit analysis in a new domain.

B. The system’s outputs depend on patterns learned from training data. Users need to judge how reliable those outputs are, especially with unfamiliar tasks or data.

C. AI systems are developed by specialized research teams whose internal methods are not accessible to ordinary practitioners, requiring a specific literacy for interfacing with vendor products.

D. AI systems are regulated differently than traditional software, necessitating a separate compliance literacy framework.

> **Correct Answer: B**
>
> ✅ **B is correct.** A model trained to sort one department’s requests may struggle with another department’s terminology. The training distribution describes the kinds of examples the model learns from and how common they are. When workplace data differs substantially from those examples, the model may make more errors. Users need to check how well it performs on the tasks and data they actually have.
>
> ❌ **A is incorrect.** Cost-benefit analysis matters when adopting any technology. A higher operating cost would not explain why users need to understand how a model learns from data.
>
> ❌ **C is incorrect.** Limited access to a vendor’s methods is not unique to AI. Even when a model’s methods are public, users still need to understand the limits of what it learned.
>
> ❌ **D is incorrect.** Regulations can affect how AI is used, but they do not explain the learned behavior described in B. The NIST AI RMF, introduced in Chapter 5, is a voluntary framework for managing AI risks, not a regulation.

---

**Question 5.** Long and Magerko (2020) include the ability to “communicate and collaborate effectively with AI” in their definition of AI literacy. How does this differ from prompting an LLM effectively?

A. It does not differ — effective prompting is the operational definition of communicating with AI.

B. Effective prompting is one part of AI collaboration. Broader skills include understanding a tool’s capabilities and limits, checking its outputs and any explanations, and deciding when not to use it. They also include communicating AI-generated results accurately to non-specialists.

C. Communicating with AI refers specifically to using natural language APIs, whereas prompting is a technique applied to chat interfaces — they address different technical contexts.

D. The ability to communicate with AI is a metacognitive competency about understanding one's own thought processes when using AI tools, rather than the interpersonal communication skills implied by the word "communicate."

> **Correct Answer: B**
>
> ✅ **B is correct.** Long and Magerko describe AI literacy as including both collaboration and critical evaluation. In this course, that means judging whether AI is suitable for a task, checking results, and explaining their limitations to others. For example, a clear prompt may produce a policy summary that leaves out an important exception. You need to compare the summary with the policy before passing it on. An AI-generated explanation does not replace that check.
>
> ❌ **A is incorrect.** Prompting is part of communication with AI, not the whole competency. Clear instructions alone do not establish whether an answer is accurate or whether AI is suitable for the task.
>
> ❌ **C is incorrect.** You can send prompts through either a chat interface or an API. The broader competency concerns how you use and evaluate the results, not which interface carries the prompt.
>
> ❌ **D is incorrect.** Metacognition means reflecting on your own thinking. That can help when using AI, but D leaves out the broader skills in B, including evaluating outputs and communicating results to others.

---

## Chapter 4 Quiz — Workflow Thinking as a Professional Competency

*Based on Reading Guide 2: Wing (2006) and Wooldridge & Jennings (1995)*

---

**Question 1.** Jeannette Wing (2006) discusses abstraction as part of computational thinking. In the Module 1 Workflow Decomposition Framework, which activity best demonstrates abstraction?

A. Listing every click and keyboard shortcut required to complete a workflow step, so that the specification is unambiguous.

B. Identifying the logical input, transformation, and output of each workflow step while omitting implementation-specific details that would change if the tool were replaced.

C. Drawing a flowchart of all decision points in the workflow using BPMN (Business Process Model and Notation).

D. Timing each workflow step to establish a baseline for measuring automation's return on investment (ROI).

> **Correct Answer: B**
>
> ✅ **B is correct.** Wing (2006) discusses abstraction as a way to focus on relevant aspects of a problem. B identifies a step's input, what the step does, and its output without tying that logic to a particular tool. For example, checking invoice numbers for duplicates describes the task without specifying which spreadsheet buttons to click. The task's logic can stay the same even when the tool-specific instructions change.
>
> ❌ **A is incorrect.** Click-by-click instructions describe how to use a particular tool. They can help someone carry out the task, but may need updating if the interface or tool changes. B is a better example of abstraction because it separates the step's logic from those tool-specific instructions.
>
> ❌ **C is incorrect.** BPMN is a standard for modeling business processes. A BPMN diagram can express abstraction, but using the notation alone does not show which details are essential. B is the better answer because it explicitly separates a step's logic from tool-specific details.
>
> ❌ **D is incorrect.** Timing steps provides a baseline for assessing automation's return on investment (ROI). Timing alone does not identify a step's essential logic. B demonstrates abstraction by separating that logic from tool-specific details.

---

**Question 2.** In the Module 1 Two-Dimensional Automation Assessment Framework, a workflow step scores **5 on Dimension 1 (Rule-Based Specification)**. What does this score mean? What does it tell you about the step's contribution to automation potential?

A. The step can be specified by deterministic rules for every expected input. The rules specify the same action for the same input, without case-by-case human judgment. This maximizes the step's contribution to automation potential on Dimension 1.

B. The step follows rules for most expected inputs, but some still require case-by-case human judgment. This gives the step the highest contribution to automation potential on Dimension 1 because most inputs are covered.

C. The score indicates high consequence severity: an error could cause serious harm or be irreversible. These consequences reduce the step's contribution to automation potential.

D. The score indicates that the step is repetitive and time-consuming. This gives it the highest contribution to automation potential on Dimension 1 because automation could reduce staff workload.

> **Correct Answer: A**
>
> ✅ **A is correct.** A score of 5 means the step can be specified by deterministic rules for every expected input, without case-by-case human judgment. This is the highest contribution to automation potential on Dimension 1. For example, checking whether an invoice number appears more than once in column A uses the same yes/no rule each time. The rating does not guarantee that the automation will work correctly or that errors would be harmless.
>
> ❌ **B is incorrect.** A score of 5 means deterministic rules can specify what to do for every expected input, not just most. B still requires case-by-case human judgment for some expected inputs, so it does not qualify for the highest rating on Dimension 1.
>
> ❌ **C is incorrect.** C describes Consequence Severity (Dimension 2), not Rule-Based Specification (Dimension 1). A fully rule-based step can still have severe consequences if it goes wrong, but its Dimension 1 score does not tell us how serious an error would be.
>
> ❌ **D is incorrect.** Repetition and time spent can make a step worth examining for automation. Dimension 1 measures how fully the step can be specified by rules, not how much staff time automation might save.

---

**Question 3.** A workflow scores **5 on Dimension 1 (Rule-Based Specification)** and **5 on Dimension 2 (Consequence Severity)**. What does the Two-Dimensional Assessment Framework require for this workflow?

A. High consequence severity always rules out automation, regardless of how rule-based the workflow is.

B. The workflow can be automated immediately because the high rule-based score eliminates the risk implied by the high consequence severity.

C. Automation may be feasible, but it requires human-oversight checkpoints, extensive testing, and explicit approval gates before any irreversible action is taken.

D. The workflow should be redesigned to reduce consequence severity before any automation decision is made.

> **Correct Answer: C**
>
> ✅ **C is correct.** The framework produces a two-dimensional profile, not a single go/no-go score. The steps can be specified by rules, but errors could still have serious consequences. Automation is not ruled out, but it requires human-oversight checkpoints, extensive testing, and explicit approval gates before any irreversible action. Ongoing monitoring is also needed to detect problems during use. The ratings alone do not establish that an implementation is feasible or ready to use.
>
> ❌ **A is incorrect.** The framework does not treat high consequence severity as an automatic ban on automation. Instead, it requires human-oversight checkpoints, extensive testing, and explicit approval gates before any irreversible action.
>
> ❌ **B is incorrect.** Having a rule for every step does not guarantee correct results. For example, an incorrect recipient address could cause an automation to send a confidential document to the wrong person. Consequence Severity measures how serious an error would be, not how likely it is. A high Rule-Based Specification score therefore does not cancel the high severity rating or justify immediate automation.
>
> ❌ **D is incorrect.** Redesign may help reduce consequence severity, but these ratings alone do not show that it should come before any automation decision. C states the framework's required safeguards: human-oversight checkpoints, extensive testing, and explicit approval gates before any irreversible action. Redesign can be considered alongside these safeguards.

---

**Question 4.** Wing (2006) states that computational thinking involves "thinking recursively." In the context of the Workflow Decomposition Framework, which scenario best illustrates recursive workflow structure?

A. A process lists a folder's files, calls itself for each subfolder, and combines the results. For a folder with no subfolders, it returns that folder's file list without another call.

B. A process uses a loop to apply the same steps to each file in a fixed list, stopping when every file has been processed.

C. A workflow that must be re-run manually if it produces an error, because automation failure returns control to the human operator.

D. A workflow in which the same tool (e.g., an LLM) is used at multiple steps for different purposes.

> **Correct Answer: A**
>
> ✅ **A is correct.** The process calls itself for each subfolder to carry out a smaller version of the same task. This is the **recursive case**. A folder with no subfolders is the **base case**: that call returns its file list without calling itself again. The number of calls depends on the folder structure. In the Workflow Decomposition Framework, the specification needs to show both cases and how the returned file lists are combined.
>
> ❌ **B is incorrect.** B describes **iteration**: a loop repeats the same steps for each file in a fixed list. A stopping condition alone does not make a process recursive. Unlike A, B does not describe the process calling itself.
>
> ❌ **C is incorrect.** Here, a person starts a new run of the workflow after an error. This is **human-in-the-loop** error recovery, not a case of the workflow calling itself.
>
> ❌ **D is incorrect.** Using the same tool at multiple steps is tool reuse, not recursive structure. D does not describe a process calling itself.

---

**Question 5.** According to Wing (2006), computational thinking is "a fundamental skill for everyone, not just for computer scientists." A professional will commission automated workflows and be one of their main users, but does not plan to write code. What does Wing's claim most directly imply for this professional?

A. Non-technical professionals do not need computational thinking skills because they can rely on AI engineers to translate their requirements into technical specifications.

B. Non-technical professionals must learn to program in at least one language to participate meaningfully in automation design.

C. Non-technical professionals can contribute to automation design by decomposing their own workflows into precise, unambiguous specifications, even when technical implementers write the code.

D. Non-technical professionals should define only the desired business outcome and leave the workflow's steps and decision rules entirely to technical implementers.

> **Correct Answer: C**
>
> ✅ **C is correct.** Wing's claim applies to professionals who commission automated workflows, not just those who build them. Decomposition, abstraction, and pattern recognition help professionals turn knowledge of their work into precise, unambiguous specifications. Those specifications guide what an implementer, human or AI, builds. For example, an invoice-review specification should state what counts as a duplicate and what to do when information is missing. If these rules are unclear, an automation can follow the wrong process, creating rework and undermining trust. The Workflow Audit Project in Module 1 is designed to develop this capability.
>
> ❌ **A is incorrect.** Wing's claim still applies when an engineer translates requirements into technical specifications. Professionals need computational thinking to make their domain knowledge explicit: how the work is done, including its rules and exceptions. Decomposition helps them turn that knowledge into clear steps and decision rules. Without that input, an implementer may build on assumptions that do not match the actual workflow.
>
> ❌ **B is incorrect.** Wing distinguishes computational thinking from programming. Professionals can use decomposition, abstraction, pattern recognition, and algorithmic thinking to describe a workflow without writing code. B incorrectly makes programming a requirement for meaningful participation in automation design.
>
> ❌ **D is incorrect.** Stating only the desired business outcome does not specify the workflow's steps and decision rules. For example, "automate my invoice review process" leaves important questions unanswered. It does not define a valid invoice, explain what happens when a field is missing, or say what counts as a duplicate. Wing's claim implies that professionals should help specify this logic, even when technical implementers write the code.

---

## Chapter 5 Quiz — Responsible AI: From Principle to Practice, Starting Now

*Based on Reading Guide 5: NIST AI RMF 1.0 (2023) and Floridi et al. (2018)*

---

**Question 1.** The NIST AI Risk Management Framework defines four core functions: Govern, Map, Measure, Manage. Which function does the Module 1 Workflow Audit Project most directly enact, and why?

A. Govern — because producing the Workflow Audit requires students to establish their personal accountability framework for AI use.

B. Measure — because the two-dimensional automation assessment produces quantitative scores that characterize workflow risk.

C. Map — because the Workflow Audit examines the context, risk profiles, and stakeholder impacts of specific workflows being considered for AI automation before deployment decisions.

D. Manage — because completing the Workflow Audit is itself a management action that controls which workflows are considered for automation.

> **Correct Answer: C**
>
> ✅ **C is correct.** Map builds an understanding of an AI system's context, risks, and potential impacts on stakeholders. In the Workflow Audit, you describe three real workflows, assess their rule-based specification and consequence severity, and document possible consequences of automation errors, including who could be affected. This is a foundational Map exercise, not a complete application of the function. The mapping and assessment inform the project's later tool recommendation and any future implementation.
>
> The ratings overlap with Measure, but Map best fits the project's focus on understanding candidate workflows and their risks. Map informs Measure and Manage. All four functions are connected and iterative, not a fixed sequence. Organizations revisit Map as systems and their contexts change.
>
> ❌ **A is incorrect.** Govern covers organizational policies, accountability structures, and a culture of managing AI risk. Individuals help carry out this work. Personal accountability is a course value, but the Workflow Audit does not ask you to establish the personal accountability framework described in A. It asks you to describe workflows and assess automation risks, which makes Map the better match.
>
> ❌ **B is partially correct but is the weaker answer.** Measure analyzes and assesses identified risks using quantitative or qualitative methods and metrics. The project's scores overlap with that work. But the question asks about the project as a whole. Its main focus is describing candidate workflows, establishing their context, and identifying potential risks and stakeholder impacts, which makes Map the better answer. Map helps determine what to measure. Results from Measure can lead you to revisit Map, so the functions are iterative rather than a fixed sequence.
>
> ❌ **D is not the best answer.** Manage includes deciding how to respond to risks, implementing risk-treatment plans, and monitoring outcomes. It also includes deciding whether development or deployment should proceed, so it is not limited to deployed systems. Calling the audit a "management action" is too general to justify D. The audit can inform management decisions, but its main focus is understanding candidate workflows, their context, and their risks. That makes Map the better answer.

---

**Question 2.** In Floridi et al.'s (2018) AI4People framework, explicability combines intelligibility and accountability. Which statement best explains how explicability enables the other four ethical principles?

A. Explicability is more important than the other four principles and should be prioritized when they conflict.

B. Understanding a system's decisions and identifying who is accountable enable people to assess whether it is beneficial, non-harmful, autonomy-preserving, and just.

C. Explicability is a legal requirement in most jurisdictions that governs AI deployment, making it the foundational compliance concern from which other requirements follow.

D. Explicability is the principle most requested by end users of AI systems, so satisfying it first increases user acceptance of AI and thereby enables the other principles to be implemented.

> **Correct Answer: B**
>
> ✅ **B is correct.** Floridi et al. describe explicability as combining intelligibility and accountability. Understanding a system's decisions enables people to assess its benefits (beneficence) and harms (non-maleficence). It also helps them assess whether the system preserves human choice (autonomy) and distributes benefits and harms fairly (justice). Accountability means the people and organizations developing and deploying the system must answer for its consequences.
>
> Explicability enables evaluation of the other principles; it does not override them. A harmful outcome may be visible before its cause is understood. Understanding why it happened and who is accountable helps people investigate and address it.
>
> ❌ **A is incorrect.** Floridi et al. describe explicability as enabling the other principles. That does not mean it takes priority when they conflict. Even when a decision is understandable and someone is accountable for it, the decision can still cause harm or be unfair.
>
> ❌ **C is incorrect.** C treats explicability as a legal requirement from which other requirements follow. Floridi et al.'s argument is philosophical and ethical: intelligibility and accountability enable people to evaluate the other four principles. This enabling role does not depend on explicability's legal status.
>
> ❌ **D is incorrect.** D bases explicability's enabling role on user demand and acceptance. Floridi et al. instead argue that intelligibility and accountability enable people to evaluate the other four principles. A system can be popular and still cause harm or treat people unfairly.

---

**Question 3.** An AI agent is deployed to process loan applications and automatically rejects applications from applicants whose addresses fall in specific postal codes. The system was not deliberately designed to discriminate by geography, but the historical training data reflects discriminatory lending patterns. Which Floridi et al. principle is most directly violated, and what is the most appropriate design response?

A. Non-maleficence is violated. The appropriate response is to shut down the system immediately until the training data is replaced.

B. Justice is violated because the system reinforces historical discrimination in who receives credit and who is rejected. The response should address ongoing harm, audit the training data and decisions, and use fairness metrics to check for unequal effects across groups. Human review should include affected applications, not only those near the approval cutoff.

C. Autonomy is violated, because applicants cannot appeal the automated decision or choose a human reviewer.

D. Beneficence is violated, because the system is not producing net benefit to society. The appropriate response is to add a human loan officer to review all decisions.

> **Correct Answer: B**
>
> ✅ **B is correct.** Justice concerns how benefits and risks are distributed. Here, access to credit reflects historical discrimination rather than creditworthiness, even though the designers did not intend to discriminate. Postal codes can indirectly reflect race, so the audit should check which groups are disadvantaged.
>
> The response should address ongoing harm and audit the training data and decisions. Fairness metrics help compare outcomes across groups. Disparate impact testing examines whether a seemingly neutral rule disproportionately harms a protected group. Explainability tools help identify which inputs drive rejections. Human-in-the-loop review should include affected applications, not only those near the approval cutoff. Pausing automated rejections may be necessary while the discriminatory behavior is investigated and corrected.
>
> These steps support non-maleficence (reducing harm) and explicability (understanding decisions and identifying who is accountable).
>
> ❌ **A is not the best answer.** Non-maleficence means AI should not harm people, so discriminatory rejections violate it too. Pausing automated rejections may be necessary to prevent further harm. But replacing training data alone does not show that the discriminatory pattern has been corrected. Justice is the more direct answer because the scenario concerns unfair access to credit across groups.
>
> ❌ **C is not the best answer.** Autonomy concerns human choice and control over decisions. Being unable to appeal or choose human review could raise autonomy concerns, but the scenario does not say whether those options are available. The stated problem is discriminatory access to credit, which most directly concerns justice.
>
> ❌ **D is not the best answer.** Beneficence means AI should benefit people and society. Justice more directly addresses the unfair distribution of access to credit in this scenario. A human loan officer may help, but adding a reviewer does not by itself correct biased training data or ensure fair decisions. Reviewers can also repeat discriminatory patterns.

---

**Question 4.** The course establishes the following foundational principle: "The AI did it is never a complete ethical or legal answer." Which of the following scenarios most precisely illustrates the professional accountability implication of this principle?

A. An AI agent autonomously sends a legally binding contract amendment to a client without human review. When the amendment contains an error that causes financial loss, the deploying organization bears accountability for the agent's action.

B. An AI model produces an incorrect medical diagnosis that a physician relies on without verification. The AI developer is solely responsible for the medical error.

C. An AI writing tool generates a plagiarized passage that a student submits as their own work. The AI provider is responsible for the academic integrity violation.

D. An AI agent recommends a suboptimal investment strategy. Because the recommendation was clearly labeled as AI-generated, the organization bears no liability.

> **Correct Answer: A**
>
> ✅ **A is correct.** This scenario precisely illustrates the accountability principle: an agent took an autonomous action with real-world legal and financial consequences, and the deploying organization bears accountability for the result. That organization chose to deploy an agent with permission to send binding documents without human review. The agent is a tool; the design decision to give it that permission scope, without a human approval gate, is a decision made by humans who are accountable for its consequences. This directly instantiates the principle: "The agent is a tool; the designer, deployer, and operator bear the accountability."
>
> ❌ **B is incorrect** as the best illustration. Physician reliance on an AI diagnostic tool is a shared accountability situation: the AI developer bears responsibility for the accuracy and disclosed limitations of the tool; the physician bears professional responsibility for the clinical decision, which includes verifying AI recommendations. Describing the AI developer as "solely responsible" misrepresents the distributed accountability structure the course principle addresses.
>
> ❌ **C is incorrect.** The student who submits plagiarized work bears primary accountability for the academic integrity violation, regardless of how the text was generated. The AI provider may bear some responsibility for generating the content without appropriate safeguards, but the course principle most precisely applies to organizations deploying agents with action authority — not to AI tool providers whose tools are misused by users.
>
> ❌ **D is incorrect.** Labeling a recommendation as "AI-generated" reduces, but does not eliminate, organizational liability. Disclosure is a necessary component of explainability (Floridi et al.) and transparency, but it does not transfer full responsibility to the user. Organizations that deploy AI recommendation systems in financial contexts remain subject to fiduciary and regulatory obligations regardless of disclosure labels.

---

**Question 5.** The NIST AI RMF identifies seven characteristics of trustworthy AI. A team is deploying an automated workflow that selects prospective clients, generates personalized outreach emails, and sends them on the organization's behalf. It handles personal contact data. Which combination of characteristics most directly addresses fair recipient selection, personal-data use, and responsibility for the messages, and why?

A. Valid and reliable; explainable and interpretable — because the workflow should generate and send emails consistently as intended. People should understand how it works and what its outputs mean in context.

B. Accountable and transparent; privacy-enhanced; fair with harmful bias managed — because the organization remains responsible for emails sent on its behalf. Using personal contact data raises privacy concerns, and recipient selection could unfairly exclude or over-target particular groups.

C. Safe; explainable and interpretable — because the workflow should avoid causing harm through its emails. People should understand how it works and what its outputs mean in context.

D. Secure and resilient; valid and reliable — because the workflow should prevent unauthorized access and recover from disruptions. It should generate and send emails consistently as intended.

> **Correct Answer: B**
>
> ✅ **B is correct.** Its three characteristic groups address the concerns named in the question:
>
> - **Fairness:** Recipient selection could unfairly exclude or over-target particular groups. If the workflow uses machine-learning scores, those scores may reflect demographic biases.
>
> - **Privacy:** The workflow processes personal contact data. Data-protection laws such as the EU's General Data Protection Regulation (GDPR) or California Consumer Privacy Act (CCPA) may apply, depending on the organization and its activities.
>
> - **Accountability and transparency:** The organization, not the AI, remains accountable for misleading, incorrect, or inappropriate emails sent on its behalf. Information about recipient selection and sent messages supports transparency and review.
>
> The other characteristics still matter. A, C, and D do not address all three stated concerns as directly as B.
>
> ❌ **A is not the best answer.** Validity and reliability concern whether the workflow fulfills its intended purpose and performs consistently, not just whether it stays online. Explainability and interpretability help people understand how it selects recipients and generates messages, and what its outputs mean in context.
>
> That understanding can support fairness and accountability checks. But it does not by itself ensure fair selection, protect personal data, or establish responsibility for messages. B addresses these three concerns more directly.
>
> ❌ **C is not the best answer.** Safety includes preventing harm caused by the workflow's emails. Explainability helps people understand how the workflow works. Interpretability concerns what its outputs mean in context, not simply whether the emails are easy to read.
>
> These characteristics can help the team assess risks, but they do not replace attention to fair recipient selection, personal-data use, and responsibility for messages. B addresses those three concerns more directly.
>
> ❌ **D is not the best answer.** Security helps prevent unauthorized access, while resilience helps the workflow recover from disruptions. Validity and reliability concern whether it fulfills its intended purpose and performs consistently.
>
> These characteristics are important, including for protecting contact data. But a secure, reliable workflow could still use that data inappropriately or select recipients unfairly. These characteristics also do not establish who is responsible for its messages. B addresses those concerns more directly.

---


**Created: 07/23/2026 (C. Lizárraga)*
